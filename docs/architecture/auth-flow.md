# Authentication

auth_service issues two tokens. Blob_storage checks the access token itself, so auth_service isn't on the path of every request. This page shows the flows that matter: login, login with MFA, refresh with rotation, reuse revocation and page reload.

For why it works this way, see [ADR 0004](../decisions/0004-jwt-with-rotating-refresh-tokens.md). For endpoint details, see the [Auth API reference](../api/auth.md).

## The two tokens

| | Access token | Refresh token |
| --- | --- | --- |
| What it is | JWT signed with Ed25519 (`alg: EdDSA`) | 32 random bytes, base64url |
| Lifetime | 15 minutes | 14 days, replaced on every refresh |
| Stored by the client | Only in memory, in a closure in Blob_frontend's `lib/api.ts` | `refresh_token` cookie: `HttpOnly`, `SameSite=Strict`, `Path=/`, `Secure` unless `COOKIE_SECURE=false` |
| Stored by auth_service | Nothing | SHA-256 hash in the `refresh_tokens` table (SQLite), with expiry and `revoked_at` |
| Sent as | `Authorization: Bearer <token>` | The cookie, sent by the browser automatically |
| Checked by | Every service, locally, against the public key | auth_service only |

Access token claims: `sub` (user id), `iss` (`AUTH_ISSUER`), `aud` (`AUTH_AUDIENCE`, a list: `blob_storage,todos_service` by default), `iat`, `exp`, and `amr`: how the user signed in, `["pwd"]` or `["pwd", "otp"]` after a second factor.

JavaScript can't read the refresh cookie, and the access token is never written to `localStorage`, so a script injected into the page can't steal a long-lived credential.

## Login

```mermaid
sequenceDiagram
    autonumber
    participant B as Browser (lib/api.ts)
    participant P as Blob_frontend + gateway
    participant A as auth_service
    participant DB as SQLite

    B->>P: POST /api/auth/login { email, password }
    P->>A: POST /login
    Note over A: Rate limit: 20/min per client IP
    A->>DB: find user by email (lowercased)
    Note over A: Bun.password.verify.<br/>Unknown email is checked against a dummy hash,<br/>so both failures take the same time
    alt bad credentials
        A-->>B: 401 { error: "Invalid email or password" }
    else ok
        A->>DB: insert sha256(refresh token), expires in 14 days
        A-->>P: 200 { accessToken }<br/>Set-Cookie: refresh_token (HttpOnly, SameSite=Strict)
        P-->>B: 200 (Set-Cookie passed through unchanged)
        Note over B: Keep accessToken in memory.<br/>The browser stores the cookie for the app's own host
        B->>P: GET /api/auth/me (Bearer)
        P->>A: GET /me
        A-->>B: 200 { id, email }
    end
```

Signing up is `POST /api/auth/register`, which emails a link to confirm the address. The link opens `/verify-email#token=…` in the app, which posts the token to `POST /api/auth/verify-email`. Until then, login answers `403 email_not_verified` after the password check ([ADR 0013](../decisions/0013-email-verification.md)).

**Forgot password.** The sign-in page links to `/forgot-password`, which posts the address to `POST /api/auth/password/forgot`. The answer is always `202`, so it can't be used to find accounts. For an account, auth_service emails `/reset-password#token=…`; the token is random, stored hashed, works once and expires after an hour. The app reads it from the fragment (so it never reaches a server log), asks for the new password and posts both to `POST /api/auth/password/reset`. That checks the sign-up password rules, then in one transaction sets the password, uses up the link, revokes every refresh token of the user, clears the login backoff and confirms the address. MFA stays on, and a sign-in that passed the password step before the reset can't finish its code step.

Guessing is slowed down twice: 20 attempts a minute per IP, and per email address, after 5 wrong passwords in a row, a lock of 30 seconds that doubles with each further wrong password up to 15 minutes (`429 login_backoff`). Sign-up refuses passwords that appear in known data breaches (`400 password_breached`, checked with the Have I Been Pwned range API). See [Rate limits](../api/index.md#rate-limits).

## Login with MFA

Users can turn on two-factor authentication with an authenticator app ([ADR 0009](../decisions/0009-totp-mfa.md)). For them, the password step starts no session. It returns a short-lived `mfaToken` instead, and a second request exchanges it plus a code for the normal tokens.

```mermaid
sequenceDiagram
    autonumber
    participant B as Browser (lib/api.ts)
    participant P as Blob_frontend + gateway
    participant A as auth_service
    participant DB as SQLite

    B->>P: POST /api/auth/login { email, password }
    P->>A: POST /login
    Note over A: Password checked as above.<br/>totp_enabled_at is set
    A-->>B: 200 { mfaRequired: true, mfaToken }<br/>no cookie
    Note over B: Show the code step
    B->>P: POST /api/auth/login/mfa { mfaToken, code }
    P->>A: POST /login/mfa
    Note over A: mfaToken: signature, aud "mfa", not expired (5 min),<br/>fewer than 5 wrong codes, not used yet
    alt 6-digit code
        A->>DB: decrypt totp_secret (AES-GCM, MFA_ENCRYPTION_KEY)
        Note over A: Code matches the previous, current or next 30 s step
        A->>DB: totp_last_step = step, only if it is newer (no replay)
    else recovery code
        A->>DB: mark the code with this HMAC as used, only if unused
    end
    alt wrong or already used
        A-->>B: 401 { error: "Invalid code" }
    else mfaToken expired, used up or 5 wrong codes
        A-->>B: 401 { error, restart: true }
        Note over B: Back to the password step
    else ok
        A->>DB: insert sha256(refresh token), mfa = 1
        A-->>B: 200 { accessToken (amr: pwd, otp) }<br/>Set-Cookie: refresh_token
    end
```

Notes:

- The `mfaToken` is signed with the same key as access tokens, but its audience is `mfa`. Every service, auth_service's own `/me` included, checks for its own audience, so it rejects the `mfaToken`.
- Refreshing keeps the session's `amr`: the refresh token row records whether the session was opened with a second factor.
- Setup is two calls: `POST /mfa/setup` returns a secret and an `otpauth://` link (shown as a QR code), and `POST /mfa/enable` turns MFA on after one correct code and returns 10 recovery codes, once. Turning it off needs the password and a code.
- A user who lost both the app and the recovery codes is reset by an admin: [MFA lockout](../runbooks/mfa-lockout.md).

## How Blob_storage checks an access token

Blob_storage never calls auth_service per request. It uses `jose`'s `createRemoteJWKSet`, which fetches the public keys once and caches them:

| Check | Value | Set by |
| --- | --- | --- |
| Where the keys come from | `$AUTH_ISSUER/.well-known/jwks.json` | `AUTH_JWKS_URL` (compose: `http://auth:4000/.well-known/jwks.json`) |
| Algorithm | `EdDSA` only | Code |
| `iss` | `http://localhost:4000` | `AUTH_ISSUER` |
| `aud` | must include `blob_storage` | `AUTH_AUDIENCE` |
| `exp` | not in the past | Token |
| `sub` | present; becomes the file owner | Token |

In Docker, tokens name `http://localhost:4000` as issuer because that's where you log in, but Blob_storage fetches the keys from `http://auth:4000` over the shared network. That's why `AUTH_ISSUER` and `AUTH_JWKS_URL` are separate.

A failed check returns `401 { error: "Unauthorized" }`. The reason (`missing`, `malformed`, `expired`, `invalid signature`, `wrong audience`, `invalid claims` or `key fetch failed`) only goes to the log, as `auth failed`.

## Refresh with rotation

When an access token expires, the next call gets `401`. The client swaps the refresh cookie for a new access token and retries once. Each refresh also replaces the refresh token.

```mermaid
sequenceDiagram
    autonumber
    participant B as Browser (lib/api.ts)
    participant P as Blob_frontend + gateway
    participant BS as Blob_storage
    participant A as auth_service
    participant DB as SQLite

    B->>P: GET /api/blob/files (expired Bearer)
    P->>BS: GET /files
    BS-->>B: 401 { error: "Unauthorized" }
    B->>P: POST /api/auth/refresh<br/>Cookie: refresh_token=R1
    P->>A: POST /refresh
    A->>DB: find sha256(R1)
    Note over A: Found, not revoked, not expired
    A->>DB: set revoked_at on R1
    A->>DB: insert sha256(R2), expires in 14 days
    A-->>B: 200 { accessToken: new }<br/>Set-Cookie: refresh_token=R2
    B->>P: GET /api/blob/files (new Bearer), the retry
    P->>BS: GET /files
    BS-->>B: 200 { files: [...] }
```

If the refresh fails, the client drops its access token and the app sends the user to `/login`.

### Concurrent refreshes share one request

The files page can fire several calls at once, and they can all get `401` together. If each one called `/refresh` with the same cookie, the first would rotate it and the others would replay a now-revoked token, which logs the user out everywhere (next section).

So `lib/api.ts` keeps one in-flight refresh promise. Every caller that needs a refresh while one is running waits for the same promise:

```ts
refreshing ??= (async () => { /* POST /api/auth/refresh */ })();
return refreshing;
```

## Reuse revocation

A refresh token that has already been rotated out should never be seen again. If it is, someone probably copied it. auth_service then revokes every session of that user.

```mermaid
sequenceDiagram
    autonumber
    participant X as Attacker
    participant U as User's browser
    participant A as auth_service
    participant DB as SQLite

    Note over X,U: Both hold R1 (for example, a stolen cookie)
    U->>A: POST /refresh, Cookie: R1
    A->>DB: revoke R1, insert R2
    A-->>U: 200, Set-Cookie: R2
    X->>A: POST /refresh, Cookie: R1
    A->>DB: find sha256(R1): revoked_at is set
    A->>DB: revoke ALL refresh tokens of this user
    Note over A: Log warn "refresh token reuse detected" { userId }
    A-->>X: 401 { error: "Not logged in" }, cookie cleared
    U->>A: POST /refresh, Cookie: R2 (later)
    A->>DB: R2 is revoked too
    A-->>U: 401: the user signs in again
```

Notes:

- It works whichever side refreshes first. Either way the second use of `R1` revokes everything.
- Access tokens already issued stay valid until they expire (at most 15 minutes). They aren't tracked server side.
- Logout also sets `revoked_at`. Replaying a logged-out cookie counts as reuse too.
- The **Refresh token reuse** panel on the Grafana dashboard should stay at 0. If it doesn't, follow the [Refresh token reuse](../runbooks/refresh-token-reuse.md) runbook.

Other refresh failures don't revoke anything. They return `401` and clear the cookie, and are logged as `refresh rejected` with `reason` `no_cookie`, `unknown_token` or `expired`.

## Page reload

A reload wipes the in-memory access token, but the cookie survives. Before showing anything, `AuthProvider` (`app/providers.tsx`) tries to swap the cookie for a token.

```mermaid
sequenceDiagram
    autonumber
    participant B as Browser (AuthProvider)
    participant P as Blob_frontend + gateway
    participant A as auth_service

    Note over B: state = loading, access token = null
    B->>P: POST /api/auth/refresh, Cookie: refresh_token
    P->>A: POST /refresh
    alt cookie valid
        A-->>B: 200 { accessToken }, Set-Cookie: rotated token
        B->>P: GET /api/auth/me (Bearer)
        P->>A: GET /me
        A-->>B: 200 { id, email }
        Note over B: state = signedIn
    else no cookie, expired or revoked
        A-->>B: 401
        Note over B: state = signedOut, show /login
    end
```

Because the reload path also goes through the shared refresh promise, it is safe if something else triggers a refresh at the same moment.

## Logout

`POST /api/auth/logout` revokes the current refresh token, clears the cookie and returns `204`. The client drops its access token. Other sessions of the same user (other browsers) stay signed in.

## Signing key

| | |
| --- | --- |
| Private key | `AUTH_PRIVATE_KEY` in auth_service's `.env`, a JSON private JWK with a `kid`. Generate it with `bun run gen-key >> .env`. |
| Public key | `GET /.well-known/jwks.json` on auth_service, cached by clients (`Cache-Control: public, max-age=300`). |
| Rotation | Only one key at a time today. See [Rotate the JWT key](../runbooks/rotate-jwt-key.md). |

## MFA key

`MFA_ENCRYPTION_KEY` (32 random bytes, base64url) encrypts the stored TOTP secrets and keys the recovery-code hashes. Generate it with `bun run gen-mfa-key >> .env`; auth_service won't start without it. It's as sensitive as the signing key, and losing it locks out every MFA user: see [MFA lockout](../runbooks/mfa-lockout.md#if-mfa_encryption_key-was-lost).
