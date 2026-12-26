# Changelog

All notable changes to ArchUnitZig are recorded here. Versions follow semantic versioning; 1.0.0 is
the first stable release.

## [1.0.0] - 2026-12-26

First stable release for Zig 0.16.0.

- The public API now follows semantic versioning: a breaking change needs a new major version.
- The library code is the same as 0.0.2; existing 0.0.2 users upgrade by switching the archive URL
  and package hash.
- Release archives, install instructions and the documentation site now live under
  `dragonsec-ai/ArchUnitZig`.
- Continue to support exactly Zig 0.16.0.

## [0.0.2] - 2026-09-30

- Add opt-in debug inspection of discovered files, dependency edges, selected files and graph reports.
- Log passing built-in and custom metric values without re-running callbacks.
- Add explicit ANSI severity highlighting for writer logs; file and structured records stay plain.
- Document verbosity, sinks and formatted failures with an executable README example.
- Preserve quiet defaults, graph/rule results and existing sink-error propagation.
- Continue to support exactly Zig 0.16.0.

## [0.0.1] - 2026-08-24

First honest preview release for Zig 0.16.0.

### Added

- AST-backed extraction for Zig, ZON, embedded resources, C imports, named modules, compilation
  roots, nested packages, and explicit/discovered workspaces.
- Fluent file, layer, slice, metric, dependency, cycle, and graph-report rules with structured
  violations and `std.testing` integration.
- Deterministic caches, `.archignore`, logging, six graph/report renderers, executable README
  examples, end-to-end fixtures, and architecture dogfood tests.
- Cross-platform Debug CI, ReleaseSafe documentation/formatting gates, hosted performance budgets,
  and an immutable tag-release workflow with a fresh external-consumer smoke test.

### Compatibility

- Supported toolchain: exactly Zig 0.16.0.
- License: MIT; the regex dependency retains its separately documented Apache-2.0/BSD notices.
- Public APIs are preview quality and may change before a stable release.

[0.0.1]: https://github.com/dragonsec-ai/ArchUnitZig/releases/tag/v0.0.1

[0.0.2]: https://github.com/dragonsec-ai/ArchUnitZig/releases/tag/v0.0.2

[1.0.0]: https://github.com/dragonsec-ai/ArchUnitZig/releases/tag/v1.0.0
