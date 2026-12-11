# 0010. End-to-end tests in their own repo, with a scenario dashboard

## Status

Accepted, 2026-12-11.

## Context

Each service tests itself with `bun test` ([ADR 0008](0008-repo-per-service.md)). Those tests mock the other services, so nothing checks the system as a user sees it: a frontend message key renamed without updating the UI, a status code changed in auth_service that the frontend no longer maps to an error, a gateway prefix that stops forwarding a header. These break only when someone tries the app by hand.

We wanted:

- tests that run the real services together, through the browser and the API, as business scenarios a non-developer can follow,
- one place to see which scenarios currently work, with evidence (steps, screenshots, video) when one doesn't,
- no change to how the service repos are built or run.

## Decision

A new repo, **Blob_e2e**, holds a [Playwright](https://playwright.dev) suite and a results dashboard.

- It starts the four services from their own checkouts and their own `compose.yaml`, with only small test overrides (a 1 MiB upload limit). What it tests is what developers run.
- Tests are grouped into business scenarios by tag (`@account`, `@files`, `@security`, `@i18n`), and each step is a `test.step` titled in business language.
- Elements are found by role and by the frontend's own translation files, never by CSS classes, so styling changes don't break tests and every locale is checked against its real text.
- A static dashboard is built from Playwright's JSON report after every run: one card per scenario, the steps of each test, and the error, screenshots, video and trace of failures. It needs no server, so it works as a CI artifact.
- CI runs the suite on Blob_e2e PRs, on `main`, nightly against every service's `main`, and by hand against any service branch.

See [End-to-end tests](../testing/end-to-end.md).

## Consequences

Good:

- A break between services shows up within a day (nightly), or before merging when the E2E workflow is started by hand with the service branch.
- The dashboard answers "does sign-up / upload / MFA work right now?" without reading logs.
- Service repos stay unchanged and their CI stays fast.

Bad:

- A change in a service that the tests rely on (a message key, a status code, a port) needs a second PR in Blob_e2e. Until both merge, the nightly run is red. [Contributing](../contributing.md#when-to-update-these-docs) lists which changes need it.
- Service PRs aren't checked automatically yet: someone has to start the workflow by hand.
- A full run builds four images and takes several minutes of CI time.
- All browser tests share one client address, and auth_service allows 20 sign-in attempts a minute per client. Test setup has to avoid the browser for sign-ins, and full runs need a minute between them.

## Alternatives considered

- **Tests inside Blob_frontend**: closest to the UI, but the frontend repo would have to start auth, storage and the gateway, and it would own tests for flows that are mostly other services' behaviour.
- **An API-only script** like `Blob_storage/scripts/e2e.ts`: fast, but it misses the frontend, translations, the refresh cookie and the browser-side upload limit, which are where cross-repo breaks show up.
- **Cypress**: similar, but Playwright handles downloads, several browser contexts (two users at once) and `window.confirm` without plugins, and has a JSON reporter we could build the dashboard from.
- **Playwright's own HTML report only**: good for developers and still uploaded, but it lists files and tests, not business scenarios, and needs a server to show traces.
