# AGENTS.md

Guidelines for AI coding agents working in this repository.
Humans: see [README.md](README.md).

## Project context

Reusable GitHub Actions workflows for my projects.

| Path                | What               | Stack          |
| ------------------- | ------------------ | -------------- |
| `.github/workflows` | Reusable workflows | GitHub Actions |
| `docs/adr`          | Decision records   | Markdown       |

## Before you start

1. Read the [README.md](README.md).
2. Check `.github/workflows` for a workflow that already covers the need.
3. Check `docs/adr` for decisions related to your change.

## Ground rules

- **Language:** all code, comments, docs, commit messages and PR descriptions in English.
- **Secrets:** never commit secrets, subscription IDs or tokens.
- **Dependencies:** do not add new actions without a clear reason stated in the PR; pin every action to a commit SHA.
- **Compatibility:** renaming a workflow or changing its inputs, secrets or job names affects every repository that calls it.
- **Decisions:** add an ADR for a new pattern.

## Do not

- Push directly to `main`, force-push, or rewrite history.
- Edit accepted ADRs. Supersede them with a new ADR instead.

## Verifying changes

CI runs actionlint and zizmor on every change to `.github/workflows`. After renaming or deleting a workflow, check that the `uses:` references in the calling repositories still resolve.

## Conventions

- Commits: [Conventional Commits](https://www.conventionalcommits.org) with the area as scope, e.g. `docs(api): update readme`.
- Branches: `<type>/<short-description>`, e.g. `docs/update-readme`.
- Docs: update the relevant README when behavior, commands or configuration change.
