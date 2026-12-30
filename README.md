# Blob_docs

Documentation for the whole Blob storage system: how the services fit together, why they were built this way, and what to do when something breaks. Published at **https://blob-org.github.io/blob_docs/**.

| Repo | What it is |
| --- | --- |
| [Blob_auth](https://github.com/Blob-org/Blob_auth) | Sign-up, login, JWT access tokens, refresh cookies |
| [Blob_storage](https://github.com/Blob-org/Blob_storage) | Upload, list and download files in S3 |
| [Blob_api_gateway](https://github.com/Blob-org/Blob_api_gateway) | Single entry point: routing, rate limits, request ids |
| [Blob_frontend](https://github.com/Blob-org/Blob_frontend) | Next.js web app |
| [Blob_observability](https://github.com/Blob-org/Blob_observability) | Loki + Grafana log stack for local development |
| [Blob_e2e](https://github.com/Blob-org/Blob_e2e) | Playwright end-to-end tests and the business-scenario dashboard (private) |

## What goes where

- **A repo's README** covers how to run, test and change that repo.
- **This site** covers everything that spans repos: architecture, decisions (ADRs), runbooks, the API reference, operations and contributing rules. It links to the READMEs instead of copying them.

When a change in a service repo affects an endpoint, env var, port, flow or decision, open a matching PR here.

## Preview locally

```bash
python3 -m venv .venv && . .venv/bin/activate
pip install -r requirements.txt
./scripts/fetch-openapi.sh     # copies openapi.yaml from auth_service and Blob_storage main
mkdocs serve                   # http://127.0.0.1:8000, reloads on save
```

## Writing pages

- Pages live in `docs/`. The navigation is set in `mkdocs.yml`, so add new pages there too.
- Diagrams are Mermaid code blocks (`` ```mermaid ``), so they're text and reviewable in PRs.
- Callouts use admonitions: `!!! note`, `!!! warning`, `!!! tip`.
- **ADRs** (`docs/decisions/NNNN-title.md`) have the sections Status, Context, Decision and Consequences. Don't rewrite an accepted ADR: add a new one that supersedes it.
- **Runbooks** (`docs/runbooks/`) have the sections Symptoms, Check, Fix and Prevent, with copy-pasteable commands.
- The API reference is generated: `docs/api/specs/` is fetched, not committed. To change an endpoint, change `openapi.yaml` in the service repo.

## Checks

| Command | What it does |
| --- | --- |
| `mkdocs build --strict` | Builds the site. Broken links, missing pages and nav errors fail it. |
| `npx markdownlint-cli2 "docs/**/*.md"` | Markdown style. Config in `.markdownlint.yaml`. |

CI runs both on every push. `pages.yml` publishes the site on every push to `main` and weekly, so the API reference picks up specs merged in the service repos.

**Security** (`.github/workflows/security.yml`, on every PR, on push to `main` and weekly): gitleaks checks the whole git history for secrets, and CodeQL analyses the TypeScript (the `.claude/hooks` scripts) and the workflow files, through the shared workflow in Blob_infra. Findings appear under the repo's **Security → Code scanning**. Dependabot (`.github/dependabot.yml`) opens weekly update PRs for `requirements.txt` and the GitHub Actions. It skips releases younger than 14 days.

**Static analysis** (`.github/workflows/static-analysis.yml`, on every PR and on push to `main`): Semgrep's security rules, plus actionlint, shellcheck, hadolint and Trivy misconfiguration checks for whichever workflows, scripts and Dockerfiles the repo has. What each covers and how to accept a finding: [Blob_infra](https://github.com/Blob-org/Blob_infra#what-static-analysis-runs-where).

## PR rules

The branch-name, PR, security and static-analysis checks are shared: each workflow here calls its version in [Blob_infra](https://github.com/Blob-org/Blob_infra#shared-workflows) pinned by commit SHA (Dependabot proposes a new release on its weekly run once it is 14 days old), so a check is changed there, not here. In branch protection they are named `pr-checks / labels`, `pr-checks / issue` and `branch-name / branch-name`.

Same as the service repos: branches are named `<feat|fix|docs|chore>/<issue number>-short-slug`, and a PR needs a type label (`feature`, `enhancement`, `bug`, `documentation`) and a reference to an open issue. With Claude Code, "ship this" uses the `ship-pr` skill in `.claude/skills/`.
