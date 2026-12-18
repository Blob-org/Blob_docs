# End-to-end tests

Each service repo tests its own code with `bun test`. Nothing there checks that the services still work **together**: that the frontend's sign-up reaches auth_service through the gateway, that a file uploaded in the browser downloads with the same bytes, or that a translated error still shows up. [Blob_e2e](https://github.com/Blob-org/Blob_e2e) does that. It is a private repo, so ask for access if the link gives a 404. It starts the four services from their own repos, drives them with [Playwright](https://playwright.dev) through business scenarios, and builds a dashboard that shows which scenarios work. Why it's a separate repo is in [ADR 0010](../decisions/0010-e2e-tests-in-own-repo.md).

The commands and file layout are in the [Blob_e2e README](https://github.com/Blob-org/Blob_e2e#readme). This page covers what the suite checks across repos, how to read its results, and when a service change needs a test there.

## What runs

```mermaid
flowchart LR
    pw["Playwright<br/>(Chromium)"]
    subgraph stack["The four service stacks, from their own compose.yaml"]
        frontend["Blob_frontend :5173"]
        gateway["Blob_api_gateway :8080"]
        auth["auth_service :4000"]
        blob["Blob_storage :3000<br/>+ S3Mock :9090"]
    end
    pw -- "@ui tests: the app in a browser" --> frontend
    pw -- "@api tests, and test setup" --> gateway
    pw -- "test setup: new accounts, sign-ins" --> auth
    frontend --> gateway
    gateway --> auth
    gateway --> blob
    pw -. "downloads via presigned link" .-> blob
```

Blob_e2e's `stack/up.sh` runs [Blob_infra's](https://github.com/Blob-org/Blob_infra#run-the-whole-system) `stack/up.sh`, which starts each service with `docker compose up --build --wait` from that service's checkout, in the usual order (auth first, because its stack creates the `blob-storage` network). Blob_e2e passes it two small overrides from its own `stack/` folder: a 1 MiB upload limit for Blob_storage and the frontend's build, so the size-limit tests don't push 25 MB around. If `Blob_auth/.env` doesn't exist yet, it also writes throwaway signing keys there (and leaves the file in place). Nothing else differs from [Getting started](../getting-started.md).

## Business scenarios

Every test carries a scenario tag and `@ui` (drives the browser) or `@api` (calls the API through the gateway). Each step of a test is a `test.step` with a business-language title, such as "Upload invoice.pdf", and those titles are what the dashboard shows.

| Scenario | Tag | What it proves | Services involved |
| --- | --- | --- | --- |
| Account lifecycle | `@account` | Sign up, confirm the email from the link (read from auth's log, `MAIL_TRANSPORT=log`), sign-in refused before that; sign in, stay signed in after a reload, sign out; a wrong password and a taken email are refused with the right message; deleting the account signs the user out for good and erases their files | frontend, gateway, auth, storage (erase) |
| File workflow | `@files` | Upload, download the same bytes (sha256 and filename match), delete; a file over the limit is refused in the browser and by storage (413) | frontend, gateway, auth (JWKS), storage, S3 |
| Security & MFA | `@security` | Turn on TOTP, a wrong code is refused, the right code signs in, turn it off; one user can't download or delete another's file (404); repeated wrong passwords hit the rate limit (429) | frontend, gateway, auth, storage |
| Language switch | `@i18n` | The sign-in page in en, es, de, fr and sr; the choice survives a reload; errors appear in the chosen language | frontend, auth |

The tests find elements the way a user does: by role and by the visible text from Blob_frontend's `messages/<locale>.json`. Restyling the app doesn't break them; renaming a button's message key, changing its role, or removing a translation does.

## Results: the dashboard

Every run builds a dashboard from Playwright's JSON report: one self-contained page, so it opens straight from a downloaded artifact.

- **Overview:** one card per scenario, marked **working**, **broken**, **flaky** (failed, then passed on retry) or **not run**, with its test count and time, and the commit of each service that was tested.
- **Per test:** its business steps, each marked passed or failed, with the time it took.
- **On failure:** the error, and the screenshot, video and Playwright trace of each failed attempt.

Where to find it:

| Run | Where |
| --- | --- |
| A CI run | The run's page: a summary table at the top, and the `e2e-dashboard` artifact (the page) and `e2e-playwright-report` artifact (Playwright's report, plus the services' logs when the run failed) |
| The latest run on `main` | Not published yet. Blob_e2e is private, so GitHub Pages needs a paid plan, and the published page would be public. Once that's settled: Settings → Pages → Source: GitHub Actions, and the repository variable `PUBLISH_DASHBOARD` set to `true`. Runs started by hand never publish, because they may test service branches. |
| Locally | `bun run dashboard:build`, then `bun run dashboard` (<http://localhost:4173>) |

When a scenario is broken, see [E2E run failed](../runbooks/e2e-failed.md).

## When it runs

| Trigger | Tests |
| --- | --- |
| A PR or a push to `main` in Blob_e2e | Every service's `main` |
| Nightly | Every service's `main`, so a merge in any service repo is covered within a day |
| By hand: Actions → **E2E** → Run workflow | `main`, or the branch, tag or commit you enter in `auth_ref`, `storage_ref`, `gateway_ref` or `frontend_ref` |

The service repos don't run it on their own PRs yet. To check a service PR before merging, start the workflow by hand with its branch. Do this for any PR that changes something in the table below.

## When a service change needs a test change

The suite tests other repos' behaviour, so some service changes need a matching Blob_e2e PR, or the nightly run turns red:

| You changed | In Blob_e2e |
| --- | --- |
| A message key, an element's role or label, or a page's flow in Blob_frontend | The page object `tests/support/app.ts` |
| A new locale in Blob_frontend | `LOCALES` in `tests/support/messages.ts`, and the language tests pick it up |
| A status code, error `code` or response field the tests check | `tests/api/*.spec.ts` and `tests/support/api.ts` |
| A port, a health route, or what a stack needs to start (a new required env var or key) | Blob_infra's `stack/up.sh` and `stack/env.sh`; here, `tests/support/env.ts` |
| auth_service's rate limit (20 per minute per client) or how it reads the client IP ([ADR 0005](../decisions/0005-trust-proxy.md)) | `tests/support/api.ts` and `tests/ui/rate-limit.spec.ts` |
| A new business flow | A new test with a scenario tag, see [Adding a scenario](#adding-a-scenario) |

Merge the service PR and the Blob_e2e PR close together, and run the E2E workflow by hand with the service branch first.

## Running it locally

Clone Blob_e2e and Blob_infra next to the service repos, as in [Getting started](../getting-started.md#clone-the-repos), then follow its README (`bun run stack:up`, `bun run e2e`).

!!! warning "It takes over your local stacks"
    The suite starts the services under their own compose project names and ports, so `stack:up` rebuilds and replaces any stacks you already run, with the 1 MiB upload limit. `stack:down` runs `docker compose down --volumes`, which **deletes auth_service's `auth-data` volume**: every local account is gone. Run your normal stacks again afterwards with [Getting started](../getting-started.md#2-start-the-stacks-in-order).

!!! note "Wait a minute between full runs"
    Every browser test reaches auth_service as the same client, and the rate-limit test uses up the sign-in allowance on purpose. A second run straight after it fails with "Too many attempts". Test setup (new accounts, sign-ins before a test) goes through `tests/support/api.ts` with a new client address each time, so it doesn't use the allowance.

The rate-limit test is a Playwright **teardown** project: it always runs after the scenarios, even when one of them failed, so a broken scenario never hides it. To run only one scenario, add `--no-deps`, which also leaves out the rate-limit teardown: `bunx playwright test --grep @files --no-deps`.

## Adding a scenario

The steps are in the Blob_e2e README. In short: put the test under `tests/ui/` or `tests/api/` with a scenario tag, write each business step as `test.step`, use the `account` or `signedIn` fixtures, and do setup through `tests/support/api.ts`. A new scenario also needs an entry in `SCENARIOS` in `dashboard/model.ts`, or its tests show under "Other checks".
