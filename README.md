# workflows

[![License](https://img.shields.io/github/license/grabreu/workflows)](LICENSE)

Reusable GitHub Actions workflows for my projects.

Decisions are recorded in [`docs/adr`](docs/adr).

## Workflows

| Workflow           | What                                                     | Inputs              |
| ------------------ | -------------------------------------------------------- | ------------------- |
| `dotnet-build.yml` | Restore, format check, build and test of a .NET solution | `working-directory` |

`dotnet-build.yml` reads the SDK version from `global.json` in the working directory.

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
