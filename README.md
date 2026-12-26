# ArchUnitZig - Architecture Testing

<div align="center" name="top">
  <img align="center" src="assets/logo-rounded.png" width="150" height="150" alt="ArchUnitZig Logo">

<!-- spacer -->
<p></p>

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT) [![Build & tests](https://img.shields.io/github/actions/workflow/status/dragonsec-ai/ArchUnitZig/ci.yml?branch=main&label=build%20%26%20tests)](https://github.com/dragonsec-ai/ArchUnitZig/actions/workflows/ci.yml) [![GitHub release](https://img.shields.io/github/v/release/dragonsec-ai/ArchUnitZig)](https://github.com/dragonsec-ai/ArchUnitZig/releases)

</div>

Enforce architecture rules in Zig projects. ArchUnitZig turns a Zig project into a dependency graph
and lets you enforce architecture as ordinary `zig test` tests. Check dependency directions between
files and named layers, detect import cycles, keep slices in line with a PlantUML diagram, restrict
external modules and set thresholds on Zig-native metrics. Rules are lazy values: constructing a
fluent chain performs no I/O; checking it returns structured violations or integrates with Zig's
test runner. Your `build.zig` is never executed: dependencies come from literal `@import`,
`@embedFile` and `@cInclude` calls, parsed with Zig's AST.

The stable `v1.0.0` release targets exactly Zig 0.16.0. Its public surface ships file rules,
named layers, slices and PlantUML diagrams, Zig-native metrics, graph reports, native test helpers,
explicit per-check logging, and low-level extraction/projection data.

_Inspired by the amazing ArchUnit library but we are not affiliated with ArchUnit._

[Quickstart](#-5-min-quickstart) • [Setup](#-setup) • [Demo](#-demo) • [Use Cases](#-use-cases) • [Features](#-features) • [Error Messages](#-informative-error-messages) • [Limitations](#-limitations) • [Contributing](#-contributing) • [Documentation](https://dragonsec-ai.github.io/ArchUnitZig/)

## ⚡ 5 min Quickstart

### Installation

Use the immutable `v1.0.0` archive rather than a mutable branch. The canonical Zig package hash,
copy-paste `build.zig.zon` dependency, release limitations, and rollback procedure are recorded in
the [version-specific release record](release/v1.0.0.md).

<!-- readme-test:install -->
```console
zig fetch --save-exact=archunit https://github.com/dragonsec-ai/ArchUnitZig/archive/refs/tags/v1.0.0.tar.gz
```

The explicit `archunit` name in `--save-exact=archunit` is the key used by `b.dependency` below.
Add an architecture test module to `build.zig` and expose only ArchUnitZig's public module to it:

<!-- readme-test:build-wiring -->
```zig
const std = @import("std");

pub fn build(b: *std.Build) void {
    const target = b.standardTargetOptions(.{});
    const optimize = b.standardOptimizeOption(.{});
    const archunit = b.dependency("archunit", .{ .target = target, .optimize = optimize });

    const architecture = b.createModule(.{
        .root_source_file = b.path("test/architecture.zig"),
        .target = target,
        .optimize = optimize,
    });
    architecture.addImport("archunit", archunit.module("archunit"));
    const architecture_tests = b.addTest(.{ .root_module = architecture });
    const run_architecture_tests = b.addRunArtifact(architecture_tests);
    run_architecture_tests.setCwd(b.path("."));

    const format = b.addFmt(.{ .paths = &.{ "build.zig", "build.zig.zon", "src", "test" }, .check = true });
    const test_step = b.step("test", "Run formatting and architecture tests");
    test_step.dependOn(&format.step);
    test_step.dependOn(&run_architecture_tests.step);
}
```

### Add a first test

Now create `test/architecture.zig`. The body of this first rule is roughly ten lines because every
owned builder stage is released explicitly:

<!-- readme-test:first-test -->
```zig
const std = @import("std");
const archunit = @import("archunit");

test "production files have no cycles" {
    var files = try archunit.files(std.testing.allocator, .{});
    defer files.deinit();
    var production = try files.inPath(&.{ .{ .glob = "src/*.zig" }, .{ .glob = "src/**/*.zig" } });
    defer production.deinit();
    var should = try production.should();
    defer should.deinit();
    var rule = try should.haveNoCycles();
    defer rule.deinit(std.testing.allocator);
    try archunit.expectPasses(&rule, .init(.init(std.testing.allocator, std.testing.io)));
}
```

### Run it

Run it with `zig build test`. This exact setup is also the repository's offline README-consumer
fixture, so the dependency wiring and first test compile on every ArchUnitZig test run.

## Architecture rules

Add these two points to an "Architecture rules" section of your project's `AGENTS.md` (or
`CLAUDE.md`, ...), so coding agents know about the rules before they write code:

- Architecture tests (ArchUnitZig) in `test/architecture.zig` record deliberate design decisions, such as which folders may depend on which. They run with the normal test suite (`zig build test`).
- If one fails, change the code to satisfy it. Change, skip or loosen a rule only if your task includes that.

Adapt the path and the command to your project.

## 🚐 Setup

Rules run inside ordinary Zig `test` blocks, so no extra runner is needed. The
[Quickstart](#-5-min-quickstart) wiring adds them to `zig build test`.

### Run rules in `zig test`

Use `expectPasses` for ordinary tests. `expectPasses` distinguishes architecture disagreement from
analysis failure. A rule disagreement becomes `error.ArchitectureViolation`; parser, filesystem,
allocation, and invalid-option errors keep their own error identities and diagnostic context.
`assertAllPass` combines heterogeneous owned `Checkable` rules without losing the rule sentence
associated with each violation.

### Ownership and allocators

Builders own copied locators, pattern programs, names, and policy data. The examples use
`std.testing.allocator`; applications may supply any allocator. Call `deinit()` on scopes and mood
stages, and `deinit(allocator)` on terminal rules, violation lists, snapshots, rendered buffers, and
test results whose API accepts the check allocator. Inputs such as `CheckOptions` slices, callbacks,
logging sinks, and callback contexts are borrowed only for the documented operation or builder
lifetime. Do not shallow-copy an owned builder; use its `clone` or another fluent method.

### Structured results for adapters and custom runners

Use `rule.check`, `ViolationFactory`, and `ResultFactory` when an adapter or custom runner needs
structured facts and deterministic presentation. This example renders a deliberate failure:

<!-- readme-test:testing-example -->
```zig
const std = @import("std");
const archunit = @import("archunit");

pub fn renderedFailure() !archunit.TestResult {
    var files = try archunit.files(std.testing.allocator, .{});
    defer files.deinit();
    var service = try files.inFile(&.{"src/service/root.zig"});
    defer service.deinit();
    var should_not = try service.shouldNot();
    defer should_not.deinit();
    var dependency = try should_not.dependOnFiles();
    defer dependency.deinit();
    var rule = try dependency.inFile(&.{"src/domain/root.zig"});
    defer rule.deinit(std.testing.allocator);
    var violations = try rule.check(.init(std.testing.allocator, std.testing.io));
    defer violations.deinit(std.testing.allocator);
    const sentence = try rule.description(std.testing.allocator);
    defer std.testing.allocator.free(sentence);
    return archunit.ResultFactory.fromViolations(
        std.testing.allocator,
        violations.items(),
        sentence,
        .{ .color = .{ .mode = .never } },
    );
}

test "testing support renders a concrete failure" {
    var result = try renderedFailure();
    defer result.deinit(std.testing.allocator);
    try std.testing.expect(!result.passed);
    try std.testing.expect(std.mem.indexOf(u8, result.message, "src/service/root.zig:1:16") != null);
}
```

The rendered message is shown under [Informative Error Messages](#-informative-error-messages).

## 🎬 Demo

https://github.com/user-attachments/assets/08ac8243-10ce-4c5c-b636-be443296c201

## 🐹 Use Cases

Common architecture styles map onto ArchUnitZig rules like this:

**Layered architecture:** define named layers with `projectLayers`, then allowlist the layers each
one may use with `mayOnlyDependOnLayers` or blocklist some with `mayNotDependOnLayers`.

**Clean or hexagonal architecture:** keep the domain free of infrastructure imports with a file rule
built from `shouldNot` and `dependOnFiles`, and restrict the external modules it may import with
`dependOnExternalModules`.

**Feature slices:** derive one slice per feature folder with `projectSlices`, forbid unwanted slice
dependencies with `containDependency`, or check the slices against a PlantUML diagram with
`adhereToDiagram`.

**Cycle-free code:** select the production files and require `haveNoCycles`, as in the
[Quickstart](#-5-min-quickstart).

**Multi-package workspaces:** analyze several `build.zig.zon` packages in one graph with
`ExtractionOptions.workspace.mode`; see
[Zig workspaces and nested packages](#zig-workspaces-and-nested-packages).

**Architecture documentation:** render the dependency graph as DOT, Mermaid, D2, CSV, JSON, or
offline HTML, or export slices as PlantUML.

## 🏢 Used By

Organizations whose public repositories use the ArchUnit family of libraries:

- **Neo4j Labs** (ArchUnitTS): [neo4j-labs/nams-plugins](https://github.com/neo4j-labs/nams-plugins)
- **ICTU** (ArchUnitPython): [ICTU/quality-time](https://github.com/ICTU/quality-time)
- **GRAIL lab, Université Laval** (ArchUnitPython): [GRAAL-Research/deepparse](https://github.com/GRAAL-Research/deepparse)
- **Intealth** (ArchUnitTS): [intealth-mda/axc](https://github.com/intealth-mda/axc)
- **agridata.ch** (ArchUnitTS): [agridata-ch/frontend](https://github.com/agridata-ch/frontend)
- **Hikari Systems** (ArchUnitRust): [Hikari-Systems/payment-data-service](https://github.com/Hikari-Systems/payment-data-service)

See the [full list in the ArchUnitTS README](https://github.com/LukasNiessen/ArchUnitTS#-used-by).

_Not exhaustive: based only on public GitHub repositories, compiled in December 2026. A listing does not imply endorsement. To be added or removed, please open an issue._

## 🐣 Features

This is an overview of what you can do with ArchUnitZig. Read a chain left to right: source → scope
→ mood → predicate → optional dependency object → terminal. For example, `project files, in path
"src/api/**", should depend on files, in path "src/service/**"`.

Each example below is a complete source file compiled and executed against the README consumer
fixture. They import only `archunit`, never repository internals. The
[documentation site](https://dragonsec-ai.github.io/ArchUnitZig/) has a page for each module, and
the [compiler-generated API reference](https://dragonsec-ai.github.io/ArchUnitZig/api/) documents
the public `archunit` module.

### Files

File rules select concrete project-relative paths. Dependency predicates are direct unless a
projection API explicitly says otherwise.

<!-- readme-test:files-example -->
```zig
const std = @import("std");
const archunit = @import("archunit");

test "API files depend on service files" {
    var files = try archunit.files(std.testing.allocator, .{});
    defer files.deinit();
    var api = try files.inPath(&.{.{ .glob = "src/api/**" }});
    defer api.deinit();
    var should = try api.should();
    defer should.deinit();
    var dependency = try should.dependOnFiles();
    defer dependency.deinit();
    var rule = try dependency.inPath(&.{.{ .glob = "src/service/**" }});
    defer rule.deinit(std.testing.allocator);
    try archunit.expectPasses(&rule, .init(.init(std.testing.allocator, std.testing.io)));
}
```

Other shipped file terminals cover forbidden dependencies, external-module allow/block lists,
filename/folder/path matching, elementary cycles, and allocator-aware custom file predicates.

### Layers

Layer definitions have ordered ownership when patterns overlap. Same-layer dependencies are
implicit; allowlists name the other layers a source may read. Enable
`strict_unassigned_dependencies` when every connected graph endpoint must belong to a layer.

<!-- readme-test:layers-example -->
```zig
const std = @import("std");
const archunit = @import("archunit");

test "service may depend only on domain" {
    var architecture = try archunit.projectLayers(std.testing.allocator, .{});
    defer architecture.deinit(std.testing.allocator);
    var domain_stage = try architecture.layer("domain");
    defer domain_stage.deinit();
    var with_domain = try domain_stage.definedBy(.{ .glob = "src/domain/**" });
    defer with_domain.deinit(std.testing.allocator);
    var service_stage = try with_domain.layer("service");
    defer service_stage.deinit();
    var with_service = try service_stage.definedBy(.{ .glob = "src/service/**" });
    defer with_service.deinit(std.testing.allocator);
    var policy_stage = try with_service.whereLayer("service");
    defer policy_stage.deinit();
    var rule = try policy_stage.mayOnlyDependOnLayers(&.{"domain"});
    defer rule.deinit(std.testing.allocator);
    try archunit.expectPasses(&rule, .init(.init(std.testing.allocator, std.testing.io)));
}
```

`mayNotDependOnLayers` is the blocklist form. Every named source layer needs a policy to be checked.

### Slices

A slice is one label projected from a path capture, an explicit regex capture group, deterministic
file suffixes, or identity. Rules compare direct projected dependencies; PlantUML adherence and
export use the same projection.

<!-- readme-test:slices-example -->
```zig
const std = @import("std");
const archunit = @import("archunit");

test "API does not bypass service" {
    var project = try archunit.projectSlices(std.testing.allocator, .{});
    defer project.deinit();
    var slices = try project.definedByRegex("^src/([^/]+)/");
    defer slices.deinit();
    var should_not = try slices.shouldNot();
    defer should_not.deinit();
    var rule = try should_not.containDependency("api", "domain");
    defer rule.deinit(std.testing.allocator);
    try archunit.expectPasses(&rule, .init(.init(std.testing.allocator, std.testing.io)));
}
```

The shipped diagram API is `adhereToDiagram`, `adhereToDiagramInFile`, `toPlantUml`, and
`exportAsPlantUml`, with explicit orphan/external-slice options.

### Metrics

Metrics describe Zig files, declarations, and containers. They do not rename object-oriented class
metrics. Thresholds preserve integer types and reject non-finite floating values.

<!-- readme-test:metrics-example -->
```zig
const std = @import("std");
const archunit = @import("archunit");

test "source files stay small" {
    var project = try archunit.metrics(std.testing.allocator, .{});
    defer project.deinit();
    var source = try project.inPath(&.{.{ .glob = "src/**/*.zig" }});
    defer source.deinit();
    var counts = try source.count();
    defer counts.deinit();
    var functions = try counts.functions();
    defer functions.deinit();
    var rule = try functions.shouldBeBelowOrEqual(2);
    defer rule.deinit(std.testing.allocator);
    try archunit.expectPasses(&rule, .init(.init(std.testing.allocator, std.testing.io)));
}
```

Count selections include Zig declarations, tests, functions, variables, constants, fields,
containers, imports, statements, tokens, and source lines. File scopes also ship afferent/efferent
coupling, instability, coupling factor, custom scalar metrics, owned report data, and offline HTML
export.

### Graph reports

Graph builders can focus, traverse dependencies/dependents, collapse labels, include external or
self dependencies, return owned snapshots, and render DOT, Mermaid, D2, CSV, JSON, or offline HTML.

<!-- readme-test:graph-example -->
```zig
const std = @import("std");
const archunit = @import("archunit");

test "render the project graph as Mermaid" {
    var graph = try archunit.projectGraph(std.testing.allocator, .{});
    defer graph.deinit();
    const mermaid = try graph.toMermaid(.init(std.testing.allocator, std.testing.io));
    defer std.testing.allocator.free(mermaid);
    try std.testing.expect(std.mem.indexOf(u8, mermaid, "src/api/root.zig") != null);
}
```

Rendering allocates a buffer owned by the check allocator; export methods write only to the explicit
path and `std.Io` supplied by the caller.

## 🔎 Pattern Matching System

Each selector names what it matches:

- **`withName`** matches the filename, for example `root.zig` in `src/service/root.zig`.
- **`inFolder`** matches the path without its filename, for example `src/service`.
- **`inPath`** matches the full normalized project path, for example `src/service/root.zig`.
- **`inFile`** chooses exact paths instead of patterns.

Metric scopes add `forDeclarationsMatching` and `forContainersMatching` for Zig declarations and
containers. Layers are defined with `definedBy` or `definedByFolder`, slices with `definedBy`,
`definedByRegex`, or `definedByFileSuffixes`.

A pattern is either `.{ .glob = "..." }` or `.{ .regex = "..." }`. Globs are anchored to the whole
candidate and case-sensitive: `*` stays within one path segment, `**` crosses segments, `?` matches
exactly one Unicode scalar inside a segment, and `[abc]` matches one character from a class.
Separators in patterns and paths normalize to `/`. Regular expressions are an explicit escape hatch
and match partially unless you anchor them.

Patterns in one selector call are OR alternatives; repeated selector calls are AND clauses.
`except` qualifies the immediately preceding selector. `exceptTargeted` names another target
explicitly. A subject selector matching no files fails with `EmptyTestViolation` unless
`CheckOptions.allow_empty_tests` is explicitly enabled. The
[Grammar & patterns](https://dragonsec-ai.github.io/ArchUnitZig/grammar-patterns/) guide has the
details.

## 🦎 Zig Dependency Classification

ArchUnitZig parses valid Zig with Zig's AST, extracts literal dependency builtins, resolves what can
be resolved without executing `build.zig`, and retains target class, availability, import kind, and
source locations as separate facts.

| Zig reference | Graph treatment |
| --- | --- |
| Relative `@import("x.zig")` | Resolved project file is internal; missing and outside-project targets remain visible with their availability. |
| Relative `@import("x.zon")` | Project-owned data dependency; no synthetic Zig self-node is invented for the ZON file. |
| Named `@import("domain")` | Internal only when the selected `CompilationUnitOverride` maps it to a project root; package mappings and unresolved aliases remain external. |
| `@import("std")`, `@import("builtin")` | Compiler-class external modules with distinct import kinds. |
| `@import("root")` | Resolves to the selected compilation unit's root; without that context it remains an unresolved compiler alias. |
| `@embedFile("asset")` | Resource-class dependency; a resolved in-project asset remains project-owned. |
| `@cImport` / `@cInclude` | C-header-class evidence while Zig 0.16 still supports the deprecated form. |
| Import inside `test` | Included by default as a real test consumer; set `include_test_imports = false` for a production-only graph. |
| Import inside `comptime` | An ordinary `comptime` outside a `test` declaration remains production compile-time coupling. |

`CompilationUnitOverride` values model each library, executable, test, or other root and its exact
module alias table. Multiple roots may map the same alias differently. Unknown aliases do not
silently disappear. Strict parsing rejects malformed source and non-literal operands; permissive
parsing returns owned syntax diagnostics and no partial edges from a rejected file.

### Project-level `.archignore`

An optional `.archignore` at the located project root adds exclusions to every architecture scan.
It uses the same case-sensitive ArchUnit glob syntax as `ExtractionOptions.exclusions`: `*` stays
within one path segment, `**` crosses segments, `/pattern` is rooted, a pattern without a separator
matches a basename at any depth, and `\` is accepted as a path separator. Blank lines and full-line
`#` comments are ignored. Inline comments and gitignore negation are not supported; a line beginning
with `!` fails with `InvalidPattern` instead of silently behaving like a different language.

Only the root file is read. Nested `.archignore` files have no effect, and all three exclusion
sources are additive: the file cannot re-include a built-in cache/vendor/output directory or a path
excluded explicitly through `CheckOptions`. The cache identity includes the normalized root-file
path, its presence, and a SHA-256 fingerprint of its exact bytes, so edits invalidate cached graphs.

### Zig workspaces and nested packages

`ExtractionOptions.workspace.mode` selects one of three scopes: the located package (the compatible
default), an explicit borrowed list of `WorkspacePackage` values, or every `build.zig.zon` package
discovered below the located repository root. Explicit packages provide an `id` and root-relative
`path`. Discovered ids are their normalized manifest-directory paths, with `.` naming a root
package. Cache, VCS, output, documentation, dependency, symlink, and reparse-point trees are never
entered during discovery.

Workspace graph identifiers are `package_id::package-relative/path`, so `api::src/main.zig` and
`worker::src/main.zig` cannot collapse. The single-package mode retains ordinary `src/main.zig`
identifiers. Workspace `CompilationUnitOverride` values set `package_id`; a project-origin module
mapping without its own `package_id` resolves inside that unit's package, while an explicit target
package models a local cross-package alias. `root` always resolves in the selected unit's package.

The workspace-root `.archignore` matches physical repository-relative paths, each selected package's
own `.archignore` matches package-relative paths, and `ExtractionOptions.exclusions` matches qualified
workspace identifiers. All are additive. Workspace cache keys include the selected mode/list and the
resolved package identities, canonical paths, manifest fingerprints, and ignore fingerprints.

## 📢 Informative Error Messages

When a rule fails, the result states the rule as a sentence and lists every violation with its
evidence. The deliberate disagreement in the `renderedFailure` example under
[Setup](#structured-results-for-adapters-and-custom-runners) renders this plain-text result:

<!-- readme-test:failure-output -->
```text
Architecture rule failed with 1 violation:

1. File dependency violation
   Rule: project files, in file "src/service/root.zig", should not depend on files, in file "src/domain/root.zig"
   File: src/service/root.zig
   Reason: depends on forbidden internal files
   Imports:
     - src/service/root.zig:1:16 -> src/domain/root.zig [zig_file]
```

Colour is applied only at result assembly. `.never` is deterministic; `.auto` requires a declared
ANSI-capable terminal.

Architecture disagreements are data-only `Violation` values. Invalid selectors/options are user
errors, while parsing, allocation, I/O, and violated internal invariants are technical errors with
an owned `ErrorContext` diagnostic. Paths are normalized to project-relative `/` identifiers in
public graph and report data.

## 📝 Debug Logging & Configuration

`CheckOptions` carries the allocator, `std.Io`, working directory, empty-test policy, cache control,
logging, and one `ExtractionOptions` value. Extraction options cover exclusions, workspace scope,
strictness, resource/C-header inclusion, test-import inclusion, compilation-unit mappings, and the
currently explicit-only build-graph mode. Every field that changes a graph participates in its
cache key.

Logging is disabled by default. A check can borrow an ordinary writer, structured `LogSink`, and/or
file sink with explicit output directory and prefix. Levels are `debug`, `info`, `warn`, and
`.@"error"`; logging failures propagate, and no process-global stdout/stderr logger is configured.

### Detailed inspection and highlighted output

Choose `debug` for the fullest inspection: cache decisions, discovered files and dependencies,
selected files, graph report nodes and edges, and measured built-in and custom metric values,
including passing subjects. Higher levels keep the transcript compact: `info` shows lifecycle,
extraction and exports, `warn` shows violations, and `.@"error"` shows failed operations.
`include_progress`, `include_metrics`, and `include_violations` independently filter event families.
Inspection uses existing results and calls each custom calculation/predicate only once.

<!-- readme-test:logging-example -->
```zig
const std = @import("std");
const archunit = @import("archunit");

test "inspect a rule with explicit verbosity and highlighted output" {
    var files = try archunit.files(std.testing.allocator, .{});
    defer files.deinit();
    var service = try files.inFile(&.{"src/service/root.zig"});
    defer service.deinit();
    var should = try service.should();
    defer should.deinit();
    var rule = try should.haveName(.{ .glob = "root.zig" });
    defer rule.deinit(std.testing.allocator);

    var output: std.Io.Writer.Allocating = .init(std.testing.allocator);
    defer output.deinit();
    var options = archunit.CheckOptions.init(std.testing.allocator, std.testing.io);
    options.logging = .{
        .level = .debug,
        .writer = &output.writer,
        .writer_color = true,
    };
    var violations = try rule.check(options);
    defer violations.deinit(std.testing.allocator);
    try std.testing.expect(violations.passes());
    try std.testing.expect(std.mem.indexOf(u8, output.written(), "selected file: src/service/root.zig") != null);
}
```

`writer_color = true` enables cyan debug, green info, yellow warning, and red error records.
It is opt-in: ordinary writers remain plain by default, and file/structured sinks always remain
plain. A generic writer has no terminal identity: the host supplies terminal and environment
policy and should leave `writer_color` false for CI, files, redirected output, or `NO_COLOR`. A writer is borrowed only while the operation runs. To save a transcript, set
`.file = .{ .output_directory = "architecture-logs", .mode = .append }`; the logger creates a
UTC-timestamped file. Use `.logger` with `LogSink` to route structured events to your application.

The numbered failure formatter above includes selectors, source locations, dependency evidence,
cycles and metric values. Set its `.color.mode` to `.always` for highlighted failures, `.never`
for plain CI text, or `.auto` with an explicit terminal context. Log verbosity and failure
formatting are independent and do not change the returned violations. Configured sink errors
continue to propagate; logging is disabled unless explicitly requested.

## 🔲 Core Modules

ArchUnitZig has the following core modules. Domain modules depend on `common` but not on one
another, and nothing inside the library imports the public facade `src/root.zig`.

| Module | What it covers | Source |
| --- | --- | --- |
| **Files** | File rules: names, locations, dependencies, external modules, cycles, custom predicates | [`src/files/`](src/files/) |
| **Layers** | Named-layer policies | [`src/layers/`](src/layers/) |
| **Slices** | Slice projections, slice dependency rules, PlantUML diagrams | [`src/slices/`](src/slices/) |
| **Metrics** | Zig structural and dependency metrics, thresholds, reports | [`src/metrics/`](src/metrics/) |
| **Graph** | Graph snapshots and renderers | [`src/graph/`](src/graph/) |
| **Testing** | Result formatting and `std.testing` helpers | [`src/testing/`](src/testing/) |
| **Common** | Extraction, projection, pattern matching, violation data, errors, check options, logging | [`src/common/`](src/common/) |

## 🕵️ Technical Deep Dive

ArchUnitZig follows the shared ArchUnit pipeline: source → extract → project → assert → report.
Extraction is the only stage that understands Zig syntax, module roots, and the build model.
Projection reshapes the raw edges into files, layers, slices, or report nodes, and assertions are
pure functions that return data-only violations. [docs/architecture.md](docs/architecture.md)
describes the architecture and its executable dogfood rules, and
[docs/decisions.md](docs/decisions.md) records the Zig-specific design decisions.

### ArchUnitZig uses ArchUnitZig

`test/dogfood.zig` checks this repository through the public `archunit` package on every
`zig build test`: `common` depends only on itself, Zig `std`, and the approved `regex` backend; the
domain modules stay independent; no production file imports the facade; and the production code
has no cycles.

## 🚧 Limitations

| Area | Current contract |
| --- | --- |
| Zig version | Exactly Zig 0.16.x APIs are targeted; other Zig versions are not supported until explicitly tested. |
| Releases | Tags are immutable and follow semantic versioning: a breaking public API change needs a new major version. Pin the archive URL and package hash of the version you use. |
| Build discovery | ArchUnitZig does not execute or claim to understand arbitrary `build.zig`; named modules need explicit compilation-unit mappings. |
| Dynamic dependencies | Only literal `@import`, `@embedFile`, and `@cInclude` operands are dependency facts. Non-literal operands are parser diagnostics, not guessed names. |
| Package internals | Package-origin modules remain external. ArchUnitZig does not recursively analyze fetched dependency source as part of the current project. |
| Language model | There are no class/interface rules, LCOM, abstractness, main-sequence distance, or class-oriented zone metrics. |
| Visibility | Zig declaration visibility is not treated as abstractness or an architecture layer. |
| Slice vocabulary | Only the projection, dependency, PlantUML, and export methods documented above are shipped; sibling-only slice methods are not implied. |
| Filesystem traversal | Symlinks/reparse points are not followed, nested marked Zig projects are boundaries, cache/VCS/output/docs/dependency trees are excluded by default, and only the project-root `.archignore` is loaded. |
| Concurrency | Graph cache instances are unsynchronized; the process-wide cache is mutex-protected, but caller-owned writers and sinks need their own coordination if shared. |

## 🦊 Contributing

We highly appreciate contributions. [Contributing](CONTRIBUTING.md) describes the contribution and
quality workflow: one issue, one conventionally named branch, and one pull request at a time. The
issue tracker is the backlog; the [ordered roadmap](docs/roadmap.md) records the delivery order up
to the first release.

For repository development, run `zig fmt --check build.zig build.zig.zon src` and `zig build test`.
The test build compiles the standalone README consumer and every fenced example without requiring
Python. Run `zig build docs` after guide, example, public API, or theme changes; it first runs that
consumer chain, then builds and validates the guide and compiler API docs.

`test/readme.zig` compares every fenced block in this file with the code, command, or output it
documents and pins the number of fenced blocks, so a new or changed README example needs a matching
change under `test/`.

## 💟 Community

### Contributors

<a href="https://github.com/dragonsec-ai/ArchUnitZig/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=dragonsec-ai/ArchUnitZig" alt="ArchUnitZig contributors" />
</a>

### Questions

Found a bug? Want to discuss features?

- Submit an [issue on GitHub](https://github.com/dragonsec-ai/ArchUnitZig/issues)
- Read the [documentation](https://dragonsec-ai.github.io/ArchUnitZig/)

If ArchUnitZig helps your project, please consider:

- Starring the repository 💚
- Suggesting new features 💭
- Contributing code or documentation ⌨️

## 📄 License

This project is under the [MIT](LICENSE) license.

---

<p align="center">
  <a href="#top"><strong>Go Back to Top</strong></a>
</p>
