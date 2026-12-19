# CI pipelines

Generated from `.github/workflows/` on `main`; the workflow files are the source of truth. Standards: `~/projects/docs/standards/ci-pipelines.md` and `runners.md`.

## Workflows

| File | Triggers | Notes |
|---|---|---|
| `ci.yml` | push (main), pull_request, workflow_dispatch |  |

## Jobs

| Workflow | Job | Runner | Timeout (min) |
|---|---|---|---|
| `ci.yml` | Format, vet, test | hosted (`ubuntu-latest`) | 15 |
| `ci.yml` | govulncheck | hosted (`ubuntu-latest`) | 10 |
| `ci.yml` | gitleaks | hosted (`ubuntu-latest`) | 10 |

## Runners

This repository is public: every job runs on GitHub-hosted runners. The homelab pools never run public repositories.

## Rules

- Every action is pinned by commit SHA (version in a comment); Dependabot keeps them current.
- Token permissions are restricted (workflow-level or per job).
- Every job has `timeout-minutes`.
- Every workflow has a `concurrency` group (PR runs cancel when superseded; publishing is never cancelled).
