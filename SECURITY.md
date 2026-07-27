# Security policy

Please report security issues privately through GitHub's security advisory feature rather than a
public issue.

Sherpa treats indexed repositories as untrusted input. It does not execute indexed code or project
build scripts.

## Scope

Security reports are most useful when they affect one of Sherpa's supported surfaces:

- the `sherpa` CLI;
- the `sherpa-server` editor process;
- release artifacts, package-manager distribution, or provenance;
- public C++ API or plugin API behavior;
- parser, scanner, or SQLite handling of untrusted repositories.

Please include the affected version, operating system, reproduction steps, and any relevant input
repository or minimized fixture.

## Current signing status

Release artifacts include GitHub build provenance and `SHA256SUMS`. Sherpa does not yet apply Apple
Developer ID or Windows Authenticode signatures.
