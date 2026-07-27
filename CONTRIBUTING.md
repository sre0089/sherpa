# Contributing

Sherpa welcomes focused changes that keep the CLI reliable, deterministic, and easy to integrate.

## Before opening a pull request

```sh
cmake --build --preset dev
ctest --preset dev --output-on-failure
```

Run the smallest additional checks that cover your change. Behavior changes require tests.

## What to include

- A concise description of the user-visible behavior or internal contract being changed.
- Tests or fixtures for new indexing, querying, packaging, API, plugin, or editor behavior.
- Documentation updates when commands, JSON contracts, public APIs, release behavior, or limitations
  change.

## Architecture changes

Architecture, database compatibility, and public-format changes require an architecture decision
record under `docs/adr/`. Public contracts should remain deliberate and versioned:

- CLI JSON output: see `docs/query-json.md`.
- Graph export: see `docs/graph-export.md`.
- Public C++ API: see `docs/public-api.md`.
- Plugin API: see `docs/plugin-api.md`.
- Editor protocol: see `docs/editor-integration.md`.

## Development notes

Sherpa is a C++20 modular monolith built with CMake and vcpkg. Keep changes small, deterministic,
cross-platform, and explicit about uncertainty. Avoid reading SQLite directly from integrations;
use the CLI JSON, graph export, editor server, or public C++ API instead.
