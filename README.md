# Workflows

[![Pipeline](https://github.com/grabreu/workflows/actions/workflows/pipeline.yml/badge.svg?branch=main)](https://github.com/grabreu/workflows/actions/workflows/pipeline.yml)
[![License](https://img.shields.io/github/license/grabreu/workflows)](LICENSE)

Reusable GitHub Actions workflows for my projects.

Docs: [`adr`](docs/adr).

## Available workflows

| Workflow                        | What                                                         |
| ------------------------------- | ------------------------------------------------------------ |
| `dotnet-build.yml`              | Restore, format check, build and test of a .NET solution     |
| `dotnet-build-sonar.yml`        | Format check, build, test coverage and SonarQube analysis    |
| `python-build.yml`              | Format check, lint, type check and test of a uv project      |
| `python-build-sonar.yml`        | Format check, lint, type check, coverage and SonarQube       |
| `node-build.yml`                | Install and run the `check` script of a pnpm project         |
| `ghcr-push.yml`                 | Build a Docker image and push it to GHCR                     |
| `ef-bundle.yml`                 | Build an EF Core migration bundle and upload it              |
| `azuresql-migrate.yml`          | Apply a migration bundle to an Azure SQL database            |
| `aca-deploy.yml`                | Update an Azure Container App to a new image                 |
| `aca-job-deploy.yml`            | Update an Azure Container Apps job to a new image            |
| `cloudflare-workers-deploy.yml` | Run the `deploy` script of a Cloudflare Workers project      |
| `terraform-check.yml`           | Format check, init and validate of a Terraform configuration |

## Usage

Call a workflow from a job, pinned to a commit SHA:

```yaml
jobs:
  build:
    name: Build
    uses: grabreu/workflows/.github/workflows/dotnet-build.yml@<commit-sha>
    with:
      working-directory: apps/api
```

## License

Licensed under the [MIT License](LICENSE).
