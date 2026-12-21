# GitHub workflows

| Trigger | Workflow | What runs |
| --- | --- | --- |
| Pull request targeting `main` | [CodeQL](../.github/workflows/codeql.yml) | Both the Python and JavaScript/TypeScript analyses must pass before merging. |
| Version tag such as `v1.2.0` | [Release Windows executable](../.github/workflows/release.yml) | Run `security-check.ps1` and pytest on Python 3.14, build the Windows executable, and publish it with its SHA-256 checksum. |

Run the [local checks and tests](../CONTRIBUTING.md#validate-a-change) before opening a pull request. Ordinary pushes to `main` do not run either workflow.

## Workflow permissions

Both workflows pin external actions to commit SHAs, disable persistent checkout credentials, and set job timeouts. CodeQL can upload security results. Only the release workflow can write repository contents.

## Dependency maintenance

Dependabot checks Python packages and GitHub Actions weekly and groups updates by ecosystem.
