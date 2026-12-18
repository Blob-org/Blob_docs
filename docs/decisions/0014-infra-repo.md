# 0014. An infra repo beside the service repos

## Status

Accepted, 2026-12-18.

## Context

[ADR 0008](0008-repo-per-service.md) gave each service its own repo and named three costs: cross-service changes need several PRs, shared code is copied and drifts, and the big picture is in no single repo. By December 2026 the last two showed up outside the services' code:

- **Running the whole system.** Each service has its own `compose.yaml`. Auth creates the shared `blob-storage` network and the others join it, so the start order matters. Only `Blob_e2e/stack/up.sh` knew that order, as test tooling.
- **Copied CI.** `branch-name.yml`, `pr-checks.yml`, `security.yml` and `scripts/check-issue.ts` were near-identical copies in six or seven repos, and had already started to drift (pinned and unpinned actions, an escaping fix in only one copy).
- **Cloud setup by hand.** S3 bucket rules came from a one-off script, and SES, the S3 IAM policy and `TRUST_PROXY` were README steps. Nothing deploys yet, and production will run on Kubernetes (EKS) with Postgres on RDS and Kafka on MSK.

## Decision

A new public repo, **Blob_infra**, holds what runs the system as a whole. Services keep their code, tests, `Dockerfile`, own `compose.yaml`, `ci.yml` and `release.yml`.

It grows in phases, each only when it's needed:

1. **Stack and shared CI** (now). `stack/up.sh`, `down.sh` and `logs.sh` start the whole system from each repo's own compose file, with Blob_observability as an option. Reusable workflows replace the copied branch-name, PR and security checks; every repo calls them pinned to a tag (`@v1`).
2. **Cloud resources** (before the first deploy). Terraform for EKS, RDS, MSK, the S3 bucket rules, IAM and SES, with remote state and GitHub OIDC to AWS instead of stored keys. Releases push images to a registry.
3. **Deploy config** (with the first environment). A Helm chart per service and values for staging and prod.

The repo is public because the service repos are: a public repo can't call a workflow in a private one. No secret values are committed; environments only name them.

## Consequences

Good:

- One command starts the whole system, for development and for Blob_e2e alike.
- A fix to a shared check is made once and reaches every repo when it is tagged.
- Infrastructure changes are reviewed and repeatable, and production credentials end up in one place.
- Each service still builds, tests and releases on its own: ADR 0008 stands.

Bad:

- One more repo to keep current, and a new env var or port can need a service PR plus an infra PR.
- A bad shared workflow breaks every repo that moves to its tag. Callers pin a tag, and `v1` moves only after the change passed here.
- Check names change to `<caller job> / <job>`, so each repo's required checks must be updated when it switches.

## Alternatives considered

- **Monorepo**: rejected in ADR 0008, and nothing here needs one.
- **Infra folders in each service repo**: keeps the copies and still leaves the whole-system view nowhere.
- **Shared workflows only, in an org `.github` repo**: solves the copies but not the stack or the cloud setup, which would need a second repo anyway.
