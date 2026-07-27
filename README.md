# Sherpa

Sherpa is a local-first codebase intelligence CLI for C, C++, and Python repositories. It indexes
source code into an evidence-backed graph of files, symbols, calls, includes/imports, and parser
diagnostics, then answers questions from that local index.

Sherpa is designed for tools and developers that need deterministic, inspectable code intelligence
without sending source code to a hosted service.

## Install

```sh
# macOS or Linux through Homebrew
brew install sre0089/tap/sherpa

# Python package manager install for the CLI
pipx install sherpa-code
```

The PyPI distribution is named `sherpa-code` because `sherpa` belongs to an unrelated project. It
still installs the `sherpa` and `sherpa-server` commands.

Native archives for Linux x86-64, macOS arm64/x86-64, and Windows x86-64 are attached to each
GitHub release. See [Installation](docs/installation.md) for verification, archive installs, and
source builds.

## Quickstart

```sh
cd /path/to/repository
sherpa index .

sherpa query symbol main
sherpa query file src/main.cpp
sherpa query callers qualified::symbol
sherpa query callees qualified::symbol
sherpa impact src/main.cpp
sherpa path caller::symbol callee::symbol
sherpa export graph.json
```

Queries use the current directory as the repository by default. Use `--repo <path>` to query a
different indexed repository, `--database <path>` to use an explicit SQLite index, and
`--format json` for machine-readable output.

## What Sherpa can answer

- “Where is this symbol defined?”
- “What functions call this function?”
- “What does this function call?”
- “What files or symbols may be impacted by changing this file?”
- “Is there a directed call path from one function to another?”
- “Can I export a deterministic graph for another tool?”

Sherpa records confidence, source locations, and provenance for relationships. Ambiguous or
unresolved references are preserved instead of guessed away.

## Supported languages

Sherpa currently indexes:

- C and C++: `.c`, `.cc`, `.cpp`, `.cxx`, `.h`, `.hh`, `.hpp`, `.hxx`, `.inc`
- Python: `.py`, `.pyi`

Analysis is syntax-based. Sherpa does not run compilers, preprocessors, interpreters, or build
systems. See [Analysis limitations](docs/limitations.md) for the exact boundary.

## Integrations

- The CLI provides text and versioned JSON output. See [Querying](docs/querying.md) and
  [Query JSON](docs/query-json.md).
- `sherpa export` writes a deterministic graph JSON document. See [Graph export](docs/graph-export.md).
- C++20 consumers can embed Sherpa through `sherpa::api::Client`. See
  [Public C++ API](docs/public-api.md).
- Hosts can register explicitly linked observer plugins. See [Plugin API](docs/plugin-api.md).
- Editors can launch `sherpa-server` over JSON-RPC. See
  [Editor integration](docs/editor-integration.md) and the initial [VS Code extension](editors/vscode/).

## Build from source

Prerequisites: a C++20 compiler, CMake 3.25+, Ninja, and vcpkg.

```sh
cmake --preset dev -DCMAKE_TOOLCHAIN_FILE="$VCPKG_ROOT/scripts/buildsystems/vcpkg.cmake"
cmake --build --preset dev
ctest --preset dev
```

## Project status

Current release: `0.1.2`.

Sherpa is pre-1.0 and actively developed, but the current CLI, JSON output, public C++ API,
plugin API, editor protocol, and release channels are documented and versioned. User-facing changes
are tracked in [CHANGELOG.md](CHANGELOG.md).

## License

Sherpa is available under the [MIT License](LICENSE).
