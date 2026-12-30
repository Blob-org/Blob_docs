# Contributing

The system is seven repos (five services and stacks, the end-to-end tests, plus these docs). They share one set of PR rules, one log format and one Docker network. This page covers the rules, how to add a service, and when to update these docs.

## PR rules

`main` is protected in every repo except Blob_e2e: changes reach it only through a pull request, and the required checks must pass. Blob_e2e is private, and GitHub's free plan has no branch protection for private repos, so there the same rules are kept by convention.

| Rule | Example |
| --- | --- |
| Branch named `<type>/<issue number>-short-slug`: type is `feat`, `fix`, `docs` or `chore`; the slug is lowercase letters, digits and hyphens | `feat/12-refresh-rotation`, `docs/5-api-operations` |
| At least one type label: `feature`, `enhancement`, `bug` or `documentation`. None of `wontfix`, `invalid`, `duplicate`. | `documentation` |
| References an **open issue** (not a PR) | `Closes #12` in the description, `#12` in the title, or the number in the branch name |

Pick the label from what the diff does:

| Change | Label | Branch type |
| --- | --- | --- |
| New capability | `feature` | `feat` |
| Improves existing behaviour, refactor, tooling | `enhancement` | `feat` or `chore` |
| Fixes broken behaviour | `bug` | `fix` |
| Only README or docs | `documentation` | `docs` |

## The four required checks

| Check | Workflow | Passes when |
| --- | --- | --- |
| **pr-checks / labels** | `pr-checks.yml` | The PR has a type label and no blocking one. Re-runs when labels change. |
| **pr-checks / issue** | `pr-checks.yml` (a step in Blob_infra's `reusable-pr-checks.yml`) | A `#N` in the title or description, or the branch's number, is an open issue. Re-runs when the description is edited. |
| **branch-name / branch-name** | `branch-name.yml` | The branch matches the pattern below. A branch can't be renamed on an open PR: push to a new branch and open a new PR. |
| The repo's CI job | `ci.yml` | See below. |

`pr-checks.yml`, `branch-name.yml`, `security.yml` and `static-analysis.yml` in each repo only call the shared versions in [Blob_infra](https://github.com/Blob-org/Blob_infra#shared-workflows), pinned by commit SHA with the release in a comment (`@<sha> # v1.1.0`). To change a check, change it there and tag a release; Dependabot then opens a PR in each repo to move the pin, on its weekly run once the release is 14 days old (its cooldown). For an urgent fix, update the pins by hand. A called job's check name has the caller's job in front, which is why the names above read `pr-checks / labels`.

The branch-name pattern:

```text
^(feat|fix|docs|chore)/[0-9]+-[a-z0-9][a-z0-9-]*$
```

| Repo | CI job | What it runs |
| --- | --- | --- |
| Blob_auth, Blob_api_gateway | **Lint, typecheck, test** | `bunx biome ci .`, `bun run typecheck`, `bun test` |
| Blob_frontend | **Lint, typecheck, test** | The same, plus `bun run build` |
| Blob_storage | **Lint, typecheck, test** | The same as Blob_auth. Runs on PRs and pushes to `main` only. |
| Blob_observability | **Validate, smoke test** | `scripts/validate.sh`, then `scripts/smoke.sh --down` (starts the stack and checks a log line reaches Loki) |
| Blob_docs | **Build** | `./scripts/fetch-openapi.sh`, `mkdocs build --strict`, markdownlint |
| Blob_e2e | **Lint, typecheck, test** | `bunx biome ci .`, `bun run typecheck`, `bun run test` (the dashboard and script unit tests), `bunx playwright test --list`, and the review-gate hook tests |

Every repo also runs **static analysis** (`static-analysis.yml`): Semgrep's security rules, and actionlint, shellcheck, hadolint and Trivy misconfiguration checks for the files it has. [What runs where, and how to accept a finding](https://github.com/Blob-org/Blob_infra#what-static-analysis-runs-where).

Blob_e2e also runs **E2E** (`e2e.yml`) on every Blob_e2e PR: it starts all four services and runs the whole Playwright suite. Treat it as advisory: a red run can come from a service's `main` rather than the PR. See [End-to-end tests](testing/end-to-end.md).

!!! note "Blob_storage has three, not four"
    Blob_storage has no `branch-name.yml` and its pre-push hook doesn't check the branch name, so only labels, issue and CI apply there. Name the branch the same way anyway.

### Local hooks

The five Bun repos (Blob_auth, Blob_storage, Blob_api_gateway, Blob_frontend, Blob_e2e) use Husky. On commit, `lint-staged` runs Biome on the staged files. On push, the hook runs `bun run typecheck && bun test` (`bun run test` in Blob_e2e), and, except in Blob_storage, rejects a badly named branch first. Don't skip them with `--no-verify`: CI runs the same checks. Blob_observability and Blob_docs have no hooks: run their checks yourself before pushing.

```bash
bun run lint:fix && bun run typecheck && bun test        # Bun repos (Blob_e2e: bun run test)
./scripts/validate.sh                                    # Blob_observability
./scripts/fetch-openapi.sh && mkdocs build --strict && npx markdownlint-cli2 "docs/**/*.md"   # Blob_docs
```

### The ship-pr skill

Every repo has `.claude/skills/ship-pr/SKILL.md`. With Claude Code, say "ship this" or "open a PR" and it:

1. finds or creates the issue,
2. picks the label from the diff,
3. creates or renames the branch to `<type>/<issue>-slug`,
4. commits with `Closes #N`,
5. pushes and opens the PR,
6. watches the checks and fixes failures, including labels or issue references on an existing PR.

It follows the same rules as this page, so the PR passes on the first try.

## Adding a service

A new service has to fit into five things: the log contract, the compose setup, the gateway, the log stack and the end-to-end tests. Use Blob_storage or Blob_auth as the template.

### 1. Follow the log contract

One JSON object per line on stdout. Copy `src/log.ts` from an existing service.

| Field | Rule |
| --- | --- |
| `time` | ISO 8601 |
| `level` | `debug`, `info`, `warn` or `error`, filtered by `LOG_LEVEL` (default `info`) |
| `service` | A short name, for example `"todos"` |
| `message` | A fixed, lowercase event name such as `file uploaded`. Data goes in fields, never in the message. |
| `requestId` | On every line written while handling a request. Take `X-Request-Id` if it matches `^[A-Za-z0-9._-]{1,128}$`, otherwise generate a UUID. Return it in the `X-Request-Id` response header, on errors too. |

- Write one access line per request with message `request` and fields `method`, `route` (the route **pattern**, never the URL), `status`, `ms`, and `userId` when authenticated. The dashboard's request, error and latency panels read exactly these.
- Never log the `Authorization` header, cookies, passwords, tokens, query strings, presigned URLs or keys. Mask emails.

See [Logging and request ids](architecture/logging.md) for the full contract.

### 2. Compose: name, network, labels, log rotation

```yaml
# compose.yaml in the new repo
name: todos-service              # the compose project: becomes the `project` label

services:
  todos:                         # the compose service: becomes the `container` label
    build: .
    ports:
      - "5000:5000"              # local debugging only
    environment:
      LOG_LEVEL: info
      AUTH_ISSUER: http://localhost:4000
      AUTH_JWKS_URL: http://auth:4000/.well-known/jwks.json
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"
    networks:
      - blob-storage

networks:
  blob-storage:
    external: true               # created by auth_service's stack
```

Alloy reads labels from Docker Compose, so the `name:` and the service name matter. Run the container as a non-root user (`USER bun` in the Dockerfile).

If the service accepts access tokens, verify them against auth_service's JWKS (see Blob_storage's `src/auth.ts`) and add its audience to auth_service's `AUTH_AUDIENCE`.

### 3. Route it through the gateway

In Blob_api_gateway:

- add the prefix to `upstreams` in `src/app.ts`, for example `"/api/todos": env.TODOS_URL ?? "http://localhost:5000"`,
- set `TODOS_URL: http://todos:5000` in its `compose.yaml`,
- add a test in `src/app.test.ts` and a row to its README.

The gateway strips the prefix, so the service serves `/items`, not `/api/todos/items`. Blob_frontend needs no change: it forwards all of `/api/*`.

### 4. Add it to the log stack

In Blob_observability:

- add the compose project name to the `keep` regex in `alloy/config.alloy`: `"auth-service|blob-service|api-gateway|blob-frontend|todos-service"`,
- add the container name to the dashboard's **Service** variable in `grafana/dashboards/blob-system.json` (both `query` and `allValue`),
- run `./scripts/validate.sh`.

### 5. Add it to the end-to-end tests

In Blob_infra:

- in `stack/env.sh`, add a `<NAME>_DIR` default (`$REPOS_ROOT/<Repo>`), the service in `SERVICES` (after auth, which creates the network) and in `service_dir`, and add its health URL to `stack/up.sh`.

Then in Blob_e2e:

- add its folder to `SERVICE_DIRS` in `tests/support/env.ts` and to `metadata.services` in `playwright.config.ts`, so the dashboard shows which commit was tested,
- add a checkout of its repo to `.github/workflows/e2e.yml`, with a `<name>_ref` input,
- write tests for the business flows it adds, with a scenario tag and `test.step`s; see [Adding a scenario](testing/end-to-end.md#adding-a-scenario).

### 6. Document it

Open a PR here with the new architecture details, an `openapi.yaml` fetch line in `scripts/fetch-openapi.sh`, a reference page, and the nav entry in `mkdocs.yml`.

## When to update these docs

The service READMEs cover how to run and change one repo. This site covers what spans repos. When a PR in a service repo changes one of these, open a matching PR here:

| You changed | Update |
| --- | --- |
| An endpoint, a request or response field, a status code | `openapi.yaml` in the service repo (the reference pages pick it up), and [Using the API](api/index.md) if the walkthrough or error table changes |
| A port, prefix, env var or default | [Getting started](getting-started.md), [Using the API](api/index.md), the architecture page it belongs to |
| A log event, field or the log contract | [Logging and request ids](architecture/logging.md), and the [Observability](operations/observability.md) recipes and alerts |
| A dashboard panel or the Alloy config | [Observability](operations/observability.md) |
| A security control, done or added | The [security checklist](operations/security.md) |
| S3 settings or the IAM policy | [Running on AWS](operations/aws.md) |
| A design decision | A new ADR in `docs/decisions/`. Don't rewrite an accepted one: supersede it. |
| How something fails or is fixed | The matching runbook in `docs/runbooks/` |
| PR rules, checks or hooks | This page |
| A frontend message key, role or flow; a status code, error `code` or port the end-to-end tests check | A matching PR in Blob_e2e; see [When a service change needs a test change](testing/end-to-end.md#when-a-service-change-needs-a-test-change) |

Reference the service PR in the docs PR, and keep the docs PR to facts that are true on `main` once both merge.
