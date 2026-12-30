# Security checklist

What the system already does to protect users and data, and what's still needed before it runs anywhere but a laptop. Each status was checked against the code on each repo's `main`. When you close a "To do", change it here in the same PR.

## Accounts and tokens

| Item | Status | Where |
| --- | --- | --- |
| Passwords hashed with `Bun.password` (Argon2id), 8–256 characters | Done | auth_service `src/routes.ts` |
| Login takes the same time whether or not the email exists, and returns the same `401` | Done | auth_service `src/routes.ts` (`dummyHash`) |
| Sign-up refuses passwords found in known data breaches (Have I Been Pwned range API; only a 5-character SHA-1 prefix leaves the service). If the API doesn't answer in 2 s, sign-up goes ahead | Done | auth_service `src/pwned.ts` (`PWNED_PASSWORDS`, default `on`; needs outbound HTTPS to `api.pwnedpasswords.com`) |
| Access token is a short-lived (15 min) EdDSA JWT with `iss`, `aud`, `exp`, checked by each service | Done | auth_service `src/routes.ts`, Blob_storage `src/auth.ts` |
| Access token kept in memory only, never in `localStorage` | Done | Blob_frontend `lib/api.ts` |
| Refresh token in an `HttpOnly`, `SameSite=Strict` cookie, `Secure` by default | Done | auth_service `src/routes.ts`. Local compose sets `COOKIE_SECURE=false` for http. |
| Refresh tokens stored only as SHA-256 hashes | Done | auth_service `src/routes.ts`, `src/db.ts` |
| Refresh token rotated on every `/refresh`; reusing an old one revokes all the user's sessions | Done | auth_service `src/routes.ts`. [Runbook](../runbooks/refresh-token-reuse.md). |
| Browser calls the API on its own origin, so no cross-site cookies or CORS | Done | Blob_frontend `next.config.ts`. [ADR 0001](../decisions/0001-same-origin-api-proxy.md). |
| Optional two-factor authentication (TOTP) with one-time recovery codes; access tokens say how the user signed in (`amr`) | Done | auth_service `src/mfa.ts`, `src/routes.ts`. [ADR 0009](../decisions/0009-totp-mfa.md). |
| TOTP secrets encrypted (AES-256-GCM) and recovery codes stored as HMAC-SHA-256, keyed from `MFA_ENCRYPTION_KEY` | Done | auth_service `src/mfa.ts` |
| Each TOTP and recovery code works once; the step between password and code expires in 5 minutes and allows 5 wrong codes | Done | auth_service `src/routes.ts`, `src/db.ts` |
| Every service checks the token audience, so the step-two `mfaToken` isn't accepted as an access token | Done | auth_service `src/routes.ts` (`authenticate`), Blob_storage `src/auth.ts` |
| MFA required for everyone, or for sensitive actions (services checking `amr`) | To do | Optional per user today |
| Tokens carry a `kid`, and the JWKS endpoint publishes the public key with it | Done | auth_service `src/keys.ts`, `/.well-known/jwks.json` |
| Key rotation: JWKS serves only one key, so access tokens signed with the old key fail (`401`) until the client refreshes | To do | auth_service `src/keys.ts`, `src/routes.ts`. [Runbook](../runbooks/rotate-jwt-key.md). |
| JWT private key and MFA key in AWS Secrets Manager or SSM Parameter Store, not a `.env` file, with a backup of the MFA key | To do | auth_service `AUTH_PRIVATE_KEY`, `MFA_ENCRYPTION_KEY` |
| `COOKIE_SECURE=true` in every deployed environment (needs TLS) | To do | auth_service compose / deployment config |

## Abuse and exposure

| Item | Status | Where |
| --- | --- | --- |
| Per-IP rate limit at the gateway (`RATE_LIMIT`, 300/min) | Done | Blob_api_gateway `src/rateLimit.ts`, `src/proxy.ts` |
| Register, login, the MFA code step and MFA enable/disable limited to 20/min per IP | Done | auth_service `src/rateLimit.ts`, `src/routes.ts` |
| Per-account login backoff: after 5 wrong passwords for an address, `429 login_backoff` for 30 s, doubling up to 15 min, whatever IP the guesses come from. Stored in SQLite, unknown addresses counted the same way | Done | auth_service `src/db.ts` (`beginLoginAttempt`), `src/routes.ts`. Anyone who knows an address can keep it locked; no admin unlock yet |
| Rate limits shared between instances (Redis) if a service is scaled out | To do | Both `src/rateLimit.ts` files are in memory |
| Client IP taken from `X-Forwarded-For` only when the connecting address is a trusted proxy (`TRUST_PROXY`: `true` for private addresses, or a list of addresses and CIDRs) | Done | Blob_api_gateway `src/proxy.ts`, auth_service `src/routes.ts`. [ADR 0005](../decisions/0005-trust-proxy.md). |
| TLS in front: a reverse proxy or load balancer terminating HTTPS for Blob_frontend | To do | Deployment |
| Only the frontend reachable: don't publish 8080, 4000, 3000 or 9090 | To do | Every `compose.yaml` publishes its port for local debugging |
| Grafana with a login, or not exposed at all | To do | Blob_observability `compose.yaml` (anonymous admin, dev only) |
| Security headers on the frontend (CSP, HSTS, `X-Content-Type-Options`, `frame-ancestors`) | To do | Blob_frontend `next.config.ts` has no `headers()` |
| CORS allows only `CORS_ORIGIN` | Done | Gateway `src/proxy.ts`, auth_service and Blob_storage `src/routes.ts` |
| Containers run as a non-root user | Done | `USER bun` in auth_service, Blob_storage and Blob_api_gateway; `USER node` in Blob_frontend |

## Files and S3

| Item | Status | Where |
| --- | --- | --- |
| Owner isolation: files are stored under `files/<owner>/`, and someone else's id gives `404`, not `403` | Done | Blob_storage `src/storage.ts` (`fileKey`), `src/routes.ts` |
| Upload size limit (`MAX_UPLOAD_BYTES`, 25 MB) | Done | Blob_storage `src/app.ts`, `src/routes.ts` |
| Storage quota per user (`MAX_USER_BYTES`, 10 GiB): stored files plus open multipart uploads | Done | Blob_storage `src/uploads.ts`, `src/routes.ts`, `src/metadata.ts` (Blob_storage #50) |
| Email confirmed before the first sign-in, so the quota can't be multiplied with made-up addresses ([ADR 0013](../decisions/0013-email-verification.md)) | Done | auth_service `/register`, `/verify-email`, `src/mail.ts` |
| SES out of the sandbox, sending from a verified domain with DKIM | To do | [Running on AWS](aws.md#7-sending-email-with-ses) |
| Blocking throwaway mailbox domains, or a CAPTCHA on sign-up | To do | auth_service `/register` |
| Downloads by presigned URL that expires (`DOWNLOAD_URL_TTL`, 300 s); the bucket stays private | Done | Blob_storage `src/routes.ts`, README "S3 setup" |
| Downloads served as `Content-Disposition: attachment`, so a file never renders as a page | Done | Blob_storage `src/routes.ts` |
| Content type checked from the file's bytes, not trusted from the client | To do | Blob_storage `src/routes.ts` stores `file.type` as sent |
| Least-privilege IAM policy: object and multipart actions on `files/*` only, ListBucket only for prefix `files/*`, no bucket settings | Done | Blob_storage README "S3 setup", [Running on AWS](aws.md) |
| An IAM role (ECS task role or instance profile) instead of long-lived access keys | To do | Deployment. [Rotate S3 keys](../runbooks/rotate-s3-keys.md) until then. |
| S3 encryption setting reviewed (SSE-S3 by default, or SSE-KMS) and versioning on | To do | Bucket settings |
| Block Public Access on the bucket | Done | Blob_storage README "S3 setup" (step 1) |

## Secrets and logs

| Item | Status | Where |
| --- | --- | --- |
| `.env` git-ignored | Done | `.gitignore` in auth_service and Blob_storage, the two repos that read one |
| Never logged: `Authorization`, cookies, passwords, tokens, query strings, presigned URLs, private keys | Done | `src/log.ts` callers in each service. [Logging](../architecture/logging.md). |
| Emails masked in logs (`m***@example.com`) | Done | auth_service `maskEmail` in `src/routes.ts` |
| Request ids validated (`^[A-Za-z0-9._-]{1,128}$`), so clients can't inject text into logs | Done | Gateway `src/proxy.ts`, both services |
| A real vulnerability-reporting policy | To do | Blob_storage `SECURITY.md` is still GitHub's template |

## Supply chain and CI

| Item | Status | Where |
| --- | --- | --- |
| Lockfiles installed with `--frozen-lockfile`; base images pinned to a version | Done | Every `Dockerfile` and `ci.yml` |
| Dependabot for Bun, Docker, pip, compose and GitHub Actions, skipping releases younger than 14 days | Done | `.github/dependabot.yml` in every repo |
| CodeQL code scanning (TypeScript and the workflow files), on PRs, `main` and weekly | Done | `security.yml` in every repo, calling the shared workflow in Blob_infra. Findings: each repo's **Security → Code scanning**. |
| Semgrep security rules (TypeScript, workflows, Dockerfiles, compose, Terraform) | Done | `static-analysis.yml` in every repo, calling the shared workflow in Blob_infra. Includes Blob_e2e, where CodeQL is skipped because the repo is private. |
| actionlint, shellcheck, hadolint and Trivy misconfiguration checks | Done | The same `static-analysis.yml`. Accepted findings carry their reason in a comment. |
| Unhandled promises and unused code fail the lint and typecheck | Done | `biome.json` and `tsconfig.json` in every repo with TypeScript of its own |
| gitleaks secret scanning of the whole git history | Done | `security.yml` in every repo |
| `bun audit` fails on moderate or worse advisories | Done | `security.yml` in the four service repos. One dev-only advisory with no fix yet is ignored, with the reason given. |
| Trivy scan of each Docker image fails on fixable HIGH or CRITICAL issues | Done | `security.yml` in the four service repos. Base images moved to `oven/bun:1.4.4-alpine`, and npm/yarn removed from the frontend's Node runtime. |
| SBOM (CycloneDX) attached to every release | Done | `release.yml` in the four service repos |
| Actions pinned to commit SHAs, scanner binaries pinned by hash | Done | Every workflow; Semgrep fails on an unpinned action. Dependabot keeps the action pins current. Scanner versions are bumped by hand in Blob_infra. |
| Security checks required before merging | To do | Add `static-analysis / semgrep`, `static-analysis / config-lint`, and the `security / …` jobs to the branch protection rules once they've run green |
| `main` protected; PRs need passing checks | Done | Branch protection. See [Contributing](../contributing.md). |
