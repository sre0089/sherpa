# Sherpa

Sherpa is a local-first codebase intelligence CLI for C, C++, and Python repositories. It indexes
source code into an evidence-backed graph of files, symbols, calls, includes/imports, and parser
diagnostics, then answers questions from that local index.

Sherpa is designed for tools and developers that need deterministic, inspectable code intelligence
without sending source code to a hosted service.

![Sherpa indexes three C++ files, traces the same call in both directions and reuses all three files on the next pass.](docs/quickstart.gif)

[Run the example](#quickstart) · [Inspect the call site](tests/fixtures/basic_cpp/src/main.cpp#L5) · [Read the indexing design](docs/indexing.md)

<details>
<summary>How the index connects a call to its definition</summary>

```mermaid
flowchart LR
  A[Scan and fingerprint] --> B{File changed?}
  B -->|New or changed| C[Parse with tree-sitter]
  B -->|Unchanged| D[Reuse cached analysis]
  C --> E[Resolve relationships]
  D --> E
  E --> F[(SQLite snapshot)]
  F --> G[CLI queries]
```

In the [three-file fixture](tests/fixtures/basic_cpp), both queries follow the same edge.
The location in the result points to the call, while the method body lives in a different file.

```mermaid
flowchart LR
  A["main · main.cpp:3"] -->|"calls at main.cpp:5"| B["Calculator::add · calculator.cpp:3"]
```

To replay the last two steps after the quickstart, stay in the fixture directory:

```sh
sherpa query callers Calculator::add
sherpa index .
```

The animation replays selected output from Sherpa 0.1.2 with a fresh index.
The unchanged pass reports `Parsed: 0, reused: 3`. Sherpa still scans the files and
rebuilds relationships. A low-confidence resolution is a lead to inspect in the source.

</details>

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
git clone https://github.com/sre0089/sherpa.git
cd sherpa/tests/fixtures/basic_cpp
sherpa index .
sherpa query callees main
```

The fixture's `main` calls one method. Sherpa shows the source of that call:

```text
Callees of main (src/main.cpp:3)
  Calculator::add [resolved, low] at src/main.cpp:5:10
```

To explore your own codebase, run `sherpa index .` from its root.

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
plugin API, editor protocol, and release channels are documented and versioned. Release notes are on
[GitHub Releases](https://github.com/sre0089/sherpa/releases).

## License

Sherpa is available under the [MIT License](LICENSE).
