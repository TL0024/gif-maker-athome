# Security policy

## Supported versions

Security fixes are applied to the latest release and the current `main` branch. Update to the newest release before reporting a problem that may already have been corrected.

## Reporting a vulnerability

Please use GitHub's private vulnerability-reporting feature for this repository. Include the affected version, impact, reproduction steps, and a minimal proof of concept when practical. Do not open a public issue for an undisclosed vulnerability.

Allow time to reproduce and correct the issue before public disclosure. Reports about third-party media availability, a source website's access policy, or media copyright are not application security vulnerabilities.

## Security boundaries

GIFmakerAthome is a local application. Its web interface binds to `127.0.0.1`, uses a random port and per-run request token, and rejects URL imports that resolve to loopback or private-network addresses. Imported and generated media remain in app-owned temporary directories until downloaded or cleared.

Every export removes inherited metadata and non-video streams. Nevertheless, treat imported media as untrusted, keep GIFmakerAthome and its dependencies current, and retrieve media only from sources you trust and are authorized to use.

## Automated checks

CodeQL scans Python and browser JavaScript on pull requests to `main`. Dependabot checks Python packages and GitHub Actions weekly. Tagged releases run `security-check.ps1` and the test suite before building the Windows executable. The script checks dependency consistency, minimum versions, known vulnerabilities, Python security patterns, formatting, linting, types, and workflow security.
