# Changelog

All notable user-facing changes are recorded here. Sherpa follows semantic versioning while it is
pre-1.0: minor releases may include deliberate source-level API changes documented in release
notes, while patch releases preserve the current public API version.

## [Unreleased]

### Changed

- Refresh the public repository landing page, installation docs, and usage examples now that
  Homebrew and PyPI distribution are live.
- Add GitHub issue templates, support guidance, and clearer contributor/security documentation.
- Update user-facing CLI and VS Code descriptions to include Python support.

## [0.1.2] - 2026-07-04

### Fixed

- Preserve the semantic version in Windows native archive filenames by reading the validated
  release version without shell-specific expansion.
- Reject malformed native archive versions before artifacts can be uploaded.

## [0.1.1] - 2026-07-04

### Fixed

- Build Windows release artifacts with static vcpkg dependencies so installed executables run
  outside the build tree.
- Add an installed Windows release smoke test to normal cross-platform CI.

## [0.1.0] - 2026-07-02

### Added

- Local C, C++, and Python repository indexing with tree-sitter.
- Evidence-bearing definitions, calls, includes/imports, diagnostics, and uncertainty.
- Symbol, file, callers, callees, impact, directed-path, and deterministic graph queries.
- Atomic schema-v4 incremental indexing with parser-output reuse and timing metrics.
- Versioned public C++ API, in-process plugin observers, JSON-RPC editor server, and VS Code
  integration foundation.
- Tag-driven native release archives, checksums, provenance, Homebrew formula generation, and
  `sherpa-code` Python wheel packaging.

[Unreleased]: https://github.com/sre0089/sherpa/compare/v0.1.2...HEAD
[0.1.2]: https://github.com/sre0089/sherpa/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/sre0089/sherpa/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/sre0089/sherpa/releases/tag/v0.1.0
