# Project State

Last verified: 2026-07-27

This file is the concise handoff between development sessions. The repository and linked detailed
documentation remain authoritative. Update this file after every completed milestone or major work
session.

## Current milestone

- Milestone 16, packaging and release hardening, is complete.
- Release automation and packaging are implemented on `main`.
- Version `0.1.2` is published through GitHub Releases, `sre0089/homebrew-tap`, and the
  `sherpa-code` PyPI distribution.
- Clean PyPI and Homebrew installations have been verified.
- Public repository polish is complete: README, installation docs, usage docs, contribution/support
  docs, issue templates, package descriptions, and CLI help text reflect the published tool state.
- The next proposed milestone is Milestone 17, LLM and assistant integration. It is not approved.

## Repository status

- Repository: `https://github.com/sre0089/sherpa`
- Active branch: `main`
- State baseline before repository-polish commits: `5410e11` (`docs: complete milestone 16`)
- This handoff records five public repository polish commits on `main`.
- License: MIT

## Completed features

- C++20 modular-monolith foundation using CMake and vcpkg.
- Cross-platform CI for Ubuntu, macOS, and Windows/MSVC.
- Deterministic scanning of supported C, C++, Python, and Python stub extensions.
- Pinned tree-sitter C/C++/Python extraction of symbols, includes/imports, calls, source ranges,
  signatures, and diagnostics behind one frontend facade.
- Repository-module-qualified Python symbols, conservative local absolute/relative import
  resolution, and language-family call isolation for mixed repositories.
- SQLite schema migrations through version 4.
- Evidence-bearing `defines`, `calls`, and `includes` relationships with resolution, confidence,
  provenance, and ranked ambiguity candidates.
- Read-only callers and callees queries.
- Evidence-bounded transitive impact analysis.
- Certainty-first directed call-path queries.
- Deterministic, versioned graph JSON export with atomic file replacement.
- Grouped `query symbol`, `query file`, `query callers`, and `query callees` commands.
- Version-1 query JSON success/error contract with stable exit statuses.
- Exact symbol disambiguation by qualified/short name, displayed signature, and definition file.
- Atomic incremental indexing:
  - unchanged files reuse cached parser output;
  - added and modified files are parsed;
  - deleted files leave the new snapshot;
  - relationships are rebuilt from complete raw analyses;
  - failed persistence preserves the prior active snapshot.
- Index phase/count metrics and an optional CSV benchmark executable.
- Version-1 public C++ API through `sherpa::api::Client`, covering indexing, symbol/file queries,
  callers/callees, impact analysis, directed paths, and graph export without exposing storage,
  parser, CLI, or presentation internals.
- Installable headers and static library with exported `Sherpa::Sherpa` CMake target,
  `find_package(Sherpa CONFIG REQUIRED)` support, build-tree and installed-package consumer tests,
  and CLI orchestration through the public facade.
- Version-1 in-process plugin API with explicit registration, validated stable IDs, exact API
  compatibility, shared ownership, deterministic before/after operation hooks, and failure errors
  that distinguish whether core work completed.
- Installed `sherpa-server` process with version-1 JSON-RPC over byte-exact `Content-Length`
  framing, one-workspace ownership, serial operations, request cancellation, stable error mapping,
  and all existing indexing/query/graph capabilities.
- Dependency-free VS Code extension foundation with configurable server/database paths, cancellable
  workspace indexing, status inspection, symbol queries, and Node-to-server integration coverage.
- Tag-validated GitHub release automation for Linux x86-64, macOS arm64/x86-64, and Windows
  x86-64, with deterministic native archives, platform wheels, SHA-256 checksums, and GitHub build
  provenance.
- Generated binary Homebrew formula and separate protected publishing workflows for
  `sre0089/homebrew-tap` and the `sherpa-code` PyPI distribution.
- Public `0.1.2` native archives and platform wheels with verified checksums and provenance.

## Latest relevant commits

- `205e163` — polish public contribution surface, issue templates, support/security docs, VS Code
  metadata, and index help text.
- `3f532c2` — add practical indexing, querying, and graph-export examples.
- `676d9eb` — refresh installation, release, and PyPI package guidance for the published channels.
- `ab38bac` — improve the repository landing page for public users.
- `5410e11` — complete Milestone 16 project-state handoff.
- `26b49b3` — record the public `0.1.2` release and publication verification state.
- `15d1bf4` — preserve validated versions in cross-shell archive generation and add regression
  coverage.
- `292fc79` — align Sherpa and static vcpkg MSVC runtime linkage.
- `28aa040` — make Windows release artifacts self-contained and add installed-release CI coverage.
- `ba770e6` — update project state after the Milestone 16 packaging foundation.
- `46f08f2` — deterministic native archives, platform wheels, release/publisher workflows,
  provenance, installation/release docs, ADR, and packaging tests.
- `a57c451` — update project state after successful Milestone 15 CI.
- `44fdbc6` — Python scanning/extraction, local import resolution, mixed-language isolation, pinned
  grammar packaging, ADR, docs, and tests.
- `c4116c8` — update project state after successful Milestone 14 CI.
- `af6c69b` — tolerate Windows/CMake CRLF translation in server framing.
- `518a57e` — editor server, versioned protocol, VS Code extension, ADR, docs, and tests.
- `f80e55d` — versioned plugin registry, operation hooks, failure semantics, docs, ADR, and tests.
- `1d46576` — make installed-package consumer tests correct for multi-config generators.
- `e288fab` — make public API selector tests portable under strict GCC warnings.
- `a4cdc9b` — public C++ API facade, package export, documentation, ADR, and consumer coverage.
- `e60b13c` — atomic incremental indexing, schema v4, metrics, tests, and benchmark tooling.

## Open bugs

- No open GitHub issues were present when this file was verified.
- No known failing local tests or CI jobs.
- The immutable `v0.1.0` tag has no release because its Windows package check failed. The
  superseded GitHub-only `v0.1.1` release has a malformed Windows archive filename; neither
  version was published to Homebrew or PyPI. Use `0.1.2`.
- Documented analysis and scalability limitations below are known constraints, not currently tracked
  bug reports.

## Next priorities

1. Define the exact Milestone 17 LLM and assistant integration scope.
2. Wait for explicit approval before implementation.
3. Preserve local-first behavior, evidence and uncertainty, versioned public contracts, and
   provider-neutral boundaries.

## Key design decisions

- Sherpa is a modular monolith with explicit scanner, parser, analysis, application, storage,
  domain, CLI, and presentation responsibilities.
- Results preserve uncertainty instead of guessing: resolved, ambiguous, and unresolved
  relationships remain distinguishable and evidence-bearing.
- SQLite is an internal cache, not a public integration contract.
- Graph/query JSON formats are explicitly versioned and deterministic.
- Public-facing documentation should present Sherpa as an installable tool first; milestone and
  internal handoff details stay in project-state and roadmap documentation.
- Query readers open completed indexes read-only.
- Symbol selection is exact and deterministic; ambiguity requires explicit disambiguation.
- Confirmed dependency paths take precedence over possible paths.
- Incremental indexing reuses parser output but globally rebuilds relationships for cross-file
  correctness.
- Index publication and graph-file export use atomic replacement.
- The supported C++ entry point is `sherpa::api::Client`; infrastructure and application services
  remain internal.
- Public API version 1 carries a source-compatibility policy within the `0.x` line; no stable binary
  ABI is promised. Package consumers use the exported `Sherpa::Sherpa` CMake target.
- Plugin API version 1 is explicitly registered and observational. Hooks run in registration order
  and cannot mutate requests, results, persistence, or graph ordering.
- Plugins are linked into the host; shared-library discovery and a stable plugin ABI are deferred.
- Plugin phases are fail-fast. Before-hook failures prevent core work; after-hook failures report
  that core work already completed.
- Editor integrations use a separate `sherpa-server` process with independently versioned JSON-RPC
  over stdio; SQLite and C++ internals remain hidden.
- One server owns one workspace and serializes core operations while reading cancellations
  concurrently. Active parser/SQLite work is not forcibly interrupted, so cancelled indexing may
  still publish an atomic snapshot.
- The initial VS Code integration is command-driven and dependency-free; it does not claim LSP
  compatibility.
- Python qualified names begin with their repository-relative module and use `::` for lexical
  scopes. Python imports reuse existing dependency records and graph contracts.
- C and C++ share one call-resolution family; Python is isolated unless future explicit
  cross-language evidence is introduced.
- Python support reuses schema v4 and version-1 public/query/graph/editor contracts.
- Semantic-version tags must exactly match the CMake version and changelog. GitHub releases are the
  attested source of truth; Homebrew and PyPI publication are separate manual approvals.
- PyPI uses the `sherpa-code` distribution name and platform wheels containing thin Python
  launchers plus native executables. It does not expose a Python API.

Detailed decisions are recorded in [`docs/adr/`](docs/adr/), currently ADRs 0001–0013.

## Known technical debt and limitations

- Analysis is syntactic. Sherpa does not preprocess or compile code and lacks compiler-accurate
  types, overload resolution, templates, macros, conditionals, linkage, and virtual dispatch.
- Member-call and include resolution is intentionally conservative; external/system includes can
  remain unresolved.
- Python analysis does not model import aliases, installed modules, environment-dependent paths,
  namespace-package configuration, decorators, inferred receiver types, monkey patching, or
  runtime dispatch. Attribute calls are conservatively name-based.
- `.pyi` symbols are syntax-level definitions; repositories containing matching `.py` and `.pyi`
  modules can produce deliberate ambiguity.
- Incremental scans still read and fingerprint every supported file, rebuild all relationships, and
  write a complete replacement snapshot.
- Query services load immutable graph snapshots into memory; large-repository scaling has not yet
  been characterized.
- The public API currently exposes concrete result/domain types and a static library; binary ABI
  stability, shared-library symbol visibility, and deprecation tooling are not yet provided.
- Plugins are in-process observers only. There is no dynamic discovery, stable plugin ABI,
  isolation, parser registration, CLI command contribution, or request/result transformation.
- The editor protocol has coarse cancellation only. The VS Code extension has no LSP navigation,
  unsaved-buffer analysis, source diagnostic publication, multi-root ownership, or marketplace
  package.
- No network API or LLM integration exists yet.
- No committed large-repository performance baseline, fuzzing, sanitizer matrix, or long-running
  stress suite exists.
- GitHub Actions currently warns that the pinned `lukka/run-vcpkg` action targets deprecated
  Node.js 20, although the workflow is still successful under GitHub's forced Node.js 24 runtime.
- Linux release artifacts currently require glibc 2.35 or newer, and macOS wheels target macOS 15
  or newer.
- Release artifacts have GitHub build provenance but no Apple Developer ID or Windows
  Authenticode signatures.

See [`docs/limitations.md`](docs/limitations.md) and
[`docs/database-format.md`](docs/database-format.md) for detailed constraints.

## Performance notes

- Unchanged files skip tree-sitter parsing by reusing schema-v4 cached symbols, includes, call
  sites, and diagnostics.
- Relationships are always rebuilt to prevent stale cross-file resolution.
- CLI indexing reports scan, cache-load, parse, relationship, persistence, and total timings.
- `SHERPA_BUILD_BENCHMARKS=ON` builds `sherpa_index_benchmark`, which emits CSV for one full and
  repeated unchanged indexes.
- Small-fixture verification confirms unchanged runs parse zero files; a representative
  large-repository baseline has not been recorded.

## Testing and CI status

- Local verification: `cmake --build --preset dev` and
  `ctest --preset dev --output-on-failure` passed 91/91 tests on 2026-07-27.
- Coverage includes unit, integration, CLI, migration, ambiguity, deterministic output,
  incremental reuse, deletion, relationship re-resolution, rollback behavior, public API behavior,
  plugin registration/order/failure semantics, build-tree consumption, and installed-package
  consumption. Python coverage includes scanning, symbols/signatures, calls, imports, diagnostics,
  stubs, mixed-language isolation, incremental cache reuse, CLI JSON, and editor-server queries.
  Server framing/lifecycle/cancellation, process execution, Node transport, and Node-to-server
  integration are also covered. Release coverage includes version/changelog validation, exact
  formula checksums, wheel staging, sorted checksums, and byte-reproducible tar/zip archives.
- Latest feature CI: GitHub Actions run
  [`#42`](https://github.com/sre0089/sherpa/actions/runs/28700528103) completed successfully for:
  - `ubuntu-latest`
  - `macos-latest`
  - `windows-2022`
- Windows CI also configures, builds, installs, and executes the static release tree.
- GitHub release run
  [`v0.1.2`](https://github.com/sre0089/sherpa/actions/runs/28715867223) built and validated all
  four native archives and platform wheels, checksums, and provenance.
- `Publish PyPI` run
  [`#1`](https://github.com/sre0089/sherpa/actions/runs/28716070226) and `Publish Homebrew` run
  [`#1`](https://github.com/sre0089/sherpa/actions/runs/28716070624) completed successfully.
- A clean isolated PyPI install selected the macOS arm64 wheel and returned `0.1.2` from
  `sherpa --version`.
- `brew install sre0089/tap/sherpa` and `brew test sre0089/tap/sherpa` succeeded on macOS arm64;
  the installed command returned `0.1.2`.
- Final handoff CI run
  [`#43`](https://github.com/sre0089/sherpa/actions/runs/28716275812) completed successfully on
  Ubuntu, macOS, and Windows.
- Repository-polish CI run
  [`#45`](https://github.com/sre0089/sherpa/actions/runs/30314825682) completed successfully on
  Ubuntu, macOS, and Windows.
- The optional benchmark target builds locally but is not part of the default CI matrix.

## Milestone roadmap

The roadmap is provisional; approve and complete one milestone at a time.

12. Public API foundation — complete.
13. Plugin and extensibility model — complete.
14. Editor/VS Code integration foundation — complete.
15. Additional language support — complete (Python).
16. Packaging and release hardening for GitHub, Homebrew, and PyPI — complete (`0.1.2`).
17. LLM and assistant integration.
