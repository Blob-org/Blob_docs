# E2E run failed

## Symptoms

- The **E2E** workflow in Blob_e2e is red: on a PR, on `main`, on the nightly run, or on a run started by hand with a service branch.
- The run's summary table shows a scenario as **Broken** (❌) or **Flaky** (⚠️), or says "The run itself failed".

See [End-to-end tests](../testing/end-to-end.md) for what each scenario covers.

!!! tip "Find the request in Grafana"
    Locally, with Blob_observability up, a failed test's requests are in the logs like any other. Every API response has an `X-Request-Id`; the Playwright trace shows it in the request's response headers. Paste it into the dashboard's **Request id** box. In CI, the logs are in the artifact instead (step 3).

## Check

1. **Which step failed?** Open the run's page. If the summary says "The run itself failed", or no table appears, the stack didn't start or a spec didn't load: go to step 3. Otherwise download the `e2e-dashboard` artifact, open `index.html`, and expand the broken test. The failing step is marked ✕, with the error, screenshot and video below it.

2. **Is it the test or the service?** Compare the commits on the dashboard's header (one per service) with the last green run.
    - Only Blob_e2e changed: the test is wrong. Fix it in the PR.
    - A service changed: read that merge's diff for the thing the step checks (a message key, a status code, an element's role, a port).

3. **Did a service fail to start?** The `e2e-playwright-report` artifact has `stack/logs/<service>.log` when the run failed. Look for the first `error` line, or a missing env var:

    ```bash
    grep -m5 '"level":"error"' stack/logs/*.log
    ```

    Locally, reproduce with `bun run stack:up` in Blob_e2e; it waits for each service's health URL and stops at the first one that doesn't come up.

4. **Is it the rate limit?** An error mentioning "Too many attempts" or `rate_limited` in a test other than the rate-limit one means the browser's sign-in allowance (20 a minute) ran out. Usually that's retries of other failing tests, or a second local run started within a minute.

5. **Is it flaky?** A ⚠️ test failed once and passed on retry. Open its first attempt in the dashboard: the steps and error shown are from the failed attempt.

## Fix

| Found | Fix |
| --- | --- |
| A service changed a message key, role, status, field or port the tests use | A Blob_e2e PR that follows the change; see [When a service change needs a test change](../testing/end-to-end.md#when-a-service-change-needs-a-test-change). Or revert the service change if it was a mistake. |
| A real bug: the scenario really is broken | Fix it in the service. The dashboard's screenshot and steps go in the issue. |
| A service didn't start | Fix its compose file or env, then check whether `stack/up.sh` in Blob_infra needs the same change (for example a new required key). |
| "Too many attempts" in unrelated tests | Fix the first failing test, the rest follow. Locally, wait a minute and run again. |
| Flaky | Find the race in the failed attempt's trace (a missing `await expect(...)` before acting, or depending on timing) and fix it. Don't add retries or sleeps. |

Re-run the workflow (Actions → E2E → Run workflow, with the same refs) to confirm.

## Prevent

- Before merging a service PR that changes UI text, roles, statuses or ports, start the E2E workflow with that branch in `auth_ref`, `storage_ref`, `gateway_ref` or `frontend_ref`.
- Do test setup through `tests/support/api.ts`, never the UI, so tests don't use up the shared sign-in allowance.
- Find elements by role and `app.t("<message key>")`, not by CSS classes or hard-coded English text.
