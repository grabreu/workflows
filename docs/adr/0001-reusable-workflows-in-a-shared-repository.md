# 0001. Reusable workflows in a shared repository

- **Status:** accepted
- **Date:** 2026-12-09

## Context

Each repository kept its workflows inline, so the same build, image push and deploy steps were copied from one repository to the next. More projects are coming, and private ones will need a different registry (ACR instead of GHCR).

## Decision

Keep the reusable workflows in this repository, one file per `<technology>-<action>.yml`. Each project repository keeps only its callers: triggers, path filters, concurrency and permissions. Callers pin the reusable workflow to a commit SHA; there are no version tags.

## Consequences

- A fix to a shared step is made once.
- A change reaches a repository only when its SHA is bumped.
- Renaming a workflow or changing its inputs, secrets or job names breaks every caller until it is updated.
- TODO: confirm that Dependabot bumps the pinned SHA in the callers.
- TODO: confirm that the callers' Actions settings allow `grabreu/workflows`.
