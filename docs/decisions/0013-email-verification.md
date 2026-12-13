# 0013. Confirm the email address before the first sign-in, with Amazon SES

## Status

Accepted, 2026-12-13.

## Context

Since Blob_storage #50 every user has a storage quota (`MAX_USER_BYTES`, 10 GiB). Sign-up needed nothing but an address that looked valid, so a script could create any number of accounts and multiply the quota, at our cost on S3 (OWASP API4 and API6, from the [security review](../operations/security.md)). Unconfirmed addresses also mean a typo locks a user out of an account nobody can recover.

[ADR 0009](0009-totp-mfa.md) avoided email delivery because it needs a paid provider. The bucket is already on AWS, so Amazon SES is the provider with the least new setup.

## Decision

- `POST /register` creates the account and emails a link to `<APP_URL>/verify-email#token=…`. The token is 32 random bytes; only its SHA-256 is stored. It works once, and only the latest link sent to a user works. Every link, resent ones included, expires 24 hours after sign-up.
- The token is in the URL **fragment**, so it never reaches a server log, the Next.js proxy or a `Referer` header. Blob_frontend's `/verify-email` page reads it, posts it to `POST /verify-email` and clears it from the address bar.
- `POST /login` refuses an unconfirmed account with `403 email_not_verified` (or `403 verification_expired` once its 24 hours are over), only **after** the password check, so the answer reveals nothing a wrong password wouldn't.
- `POST /verify-email/resend` always answers `202`, sends a new link only to an unconfirmed account within its 24 hours, at most once a minute and 5 emails per sign-up, so it can't be used to flood an inbox.
- An unconfirmed sign-up past its 24 hours gives up the address: signing up again with it deletes the old account. So someone who signs up with another person's address can't hold it for longer than that.
- Accounts that existed before this change count as confirmed (migration 003 sets `email_verified_at` to their creation time).
- auth_service sends with the SES v2 API (`MAIL_TRANSPORT=ses`, `MAIL_FROM`, `SES_REGION`). `MAIL_TRANSPORT=log` writes the email, link included, to the log instead. That is for local development and the e2e suite, which reads the link from the auth container's log. The Docker image sets `NODE_ENV=production`, where `MAIL_TRANSPORT` has to be set explicitly, so a deploy can't fall back to `log` by accident.

## Consequences

Good:

- One mailbox per account: the quota can't be multiplied with made-up addresses.
- Users can't lock themselves out with a mistyped address.
- No new service to run; SES bills per email.

Bad:

- Sign-up depends on SES. If sending fails, the account is created anyway (`emailSent: false`) and the user can ask for a resend; the `verification email failed` log line says why.
- New SES accounts are in the sandbox and can only send to verified addresses. Production access has to be requested before real users sign up ([Running on AWS](../operations/aws.md#7-sending-email-with-ses)).
- Throwaway mailbox services still work. Blocking them, or a CAPTCHA, would be a later step.
- The emails are in English only for now.
- The link confirms the account of whoever signed up, not of whoever clicks. Someone could sign up with your address and a password they know, and if you click the link anyway, they hold a confirmed account on it. The email says not to click it if you didn't sign up. A password reset (none exists yet) or a "this wasn't me" link would close this.
- Unconfirmed accounts made with throwaway addresses stay in the `users` table until someone signs up with the same address. A periodic cleanup would be a later step.

## Alternatives considered

- **CAPTCHA on sign-up**: stops scripts but not one person with many addresses, and adds a third-party script to the page.
- **SMTP (any provider)**: more portable, but needs SMTP credentials to manage; SES uses the AWS credentials the services already have.
- **Verify before upload instead of before sign-in**: lets people look around first, but every service would need to check a claim, and the quota would still apply to unconfirmed accounts.
