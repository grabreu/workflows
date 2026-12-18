# workflows

[![pipeline](https://github.com/grabreu/workflows/actions/workflows/pipeline.yml/badge.svg?branch=main)](https://github.com/grabreu/workflows/actions/workflows/pipeline.yml)
[![License](https://img.shields.io/github/license/grabreu/workflows)](LICENSE)

Reusable GitHub Actions workflows for my projects.

Docs: [`adr`](docs/adr).

## Workflows

| Workflow               | What                                                         | Inputs                                                                        |
| ---------------------- | ------------------------------------------------------------ | ----------------------------------------------------------------------------- |
| `dotnet-build.yml`     | Restore, format check, build and test of a .NET solution     | `working-directory`                                                           |
| `ghcr-push.yml`        | Build a Docker image and push it to GHCR                     | `working-directory`, `image`                                                  |
| `ef-bundle.yml`        | Build an EF Core migration bundle and upload it              | `working-directory`, `project`, `startup-project`, `context`, `artifact-name` |
| `azuresql-migrate.yml` | Apply a migration bundle to an Azure SQL database            | `environment`, `artifact-name`, `server`, `database`                          |
| `aca-deploy.yml`       | Update an Azure Container App to a new image                 | `environment`, `app-name`, `resource-group`, `image`                          |
| `terraform-check.yml`  | Format check, init and validate of a Terraform configuration | `working-directory`, `terraform-version`                                      |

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
