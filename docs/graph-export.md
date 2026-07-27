# Graph export

Sherpa's graph export is the public, versioned interchange format for repository graph data.

## Command

```sh
sherpa export graph.json --repo /path/to/repository
```

`--repo` defaults to the current directory. `--database` selects an explicit index file. The output
path is required. Existing files are rejected unless `--force` is provided.

Typical automation flow:

```sh
cd /path/to/repository
sherpa index .
sherpa export graph.json --force
```

The exported file is intended for code browsers, review tools, documentation generators,
assistant-context pipelines, and other consumers that need a repository-wide graph without reading
Sherpa's internal SQLite database.

## Contract

Version 1 exports:

- `schema_version`
- generator metadata
- a logical repository root of `"."`
- file and definition-symbol nodes
- `defines`, `calls`, and `includes` edges
- relationship evidence, confidence, provenance, and ranked ambiguity candidates

File paths are repository-relative. Nodes and edges use opaque identifiers derived from stable graph
facts so consumers do not depend on SQLite row ids or host-specific absolute paths.

## Determinism

For an unchanged index, export bytes are deterministic:

- file paths remain repository-relative;
- nodes and edges are sorted by stable ids;
- ambiguous candidates retain stable rank ordering;
- the CLI writes to a temporary sibling file and renames on success.

This makes exported graphs suitable for diffing, caching, and reproducible downstream processing.

## Compatibility

The JSON schema for version 1 is defined in [graph-export-schema-v1.json](graph-export-schema-v1.json).
Future breaking changes require a schema-version increment rather than silent contract drift.
