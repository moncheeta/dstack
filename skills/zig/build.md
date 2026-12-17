# Build system (Zig master, 0.18.0-dev): build.zig, build.zig.zon, packages

Start new projects with `zig init` (writes build.zig, build.zig.zon with a valid `.fingerprint`,
src/main.zig, src/root.zig); read `init/build.zig` in the Zig lib directory (`zig env`) for the canonical commented template.
Look up any step API with `zigdoc std.Build.<...>` (e.g. `zigdoc std.Build.Step.Run`).

## Canonical build.zig (verified on 0.18.0-dev.1399: exe + library module + options + C + system lib + tests)

```zig
const std = @import("std");

pub fn build(b: *std.Build) void {
    const target = b.standardTargetOptions(.{});      // -Dtarget=x86_64-linux-musl
    const optimize = b.standardOptimizeOption(.{});   // -Doptimize=debug|safe|fast|small, or --release=fast

    const greeting = b.option([]const u8, "greeting", "Greeting text") orelse "hello";
    const options = b.addOptions();                    // comptime values -> @import("build_options")
    options.addOption([]const u8, "greeting", greeting);

    // Public module (dependents get it via dep.module("proj1")); createModule for private ones.
    const mod = b.addModule("proj1", .{
        .root_source_file = b.path("src/root.zig"),
        .target = target,
        .optimize = optimize,
    });

    const exe = b.addExecutable(.{
        .name = "proj1",
        .root_module = b.createModule(.{
            .root_source_file = b.path("src/main.zig"),
            .target = target,
            .optimize = optimize,
            .link_libc = true,
            .imports = &.{.{ .name = "proj1", .module = mod }},
        }),
    });
    exe.root_module.addOptions("build_options", options);
    exe.root_module.addCSourceFile(.{ .file = b.path("csrc/add.c"), .flags = &.{"-std=c11"} });
    exe.root_module.addIncludePath(b.path("csrc"));
    exe.root_module.linkSystemLibrary("z", .{});       // pkg-config used by default
    b.installArtifact(exe);                            // zig-out/bin/proj1

    const run_cmd = b.addRunArtifact(exe);
    run_cmd.step.dependOn(b.getInstallStep());
    run_cmd.addPassthruArgs();                         // `zig build run -- a b`
    b.step("run", "Run the app").dependOn(&run_cmd.step);

    // `zig build test -Dtest-filter=x`: a declared option, compiled into the test binary.
    const test_filters = b.option([]const []const u8, "test-filter", "Skip tests that do not match") orelse &.{};
    const mod_tests = b.addTest(.{ .root_module = mod, .filters = test_filters });
    const exe_tests = b.addTest(.{ .root_module = exe.root_module, .filters = test_filters });
    const test_step = b.step("test", "Run tests");
    test_step.dependOn(&b.addRunArtifact(mod_tests).step);
    test_step.dependOn(&b.addRunArtifact(exe_tests).step);

    b.step("check", "Compile without installing").dependOn(&exe.step);
}
```

Rules:
- Every compile artifact takes `.root_module = b.createModule(.{...})`. Target, optimize,
  `link_libc`, `imports`, `single_threaded`, `strip`, `pic`, `sanitize_c`, etc. live on the
  module (`std.Build.Module.CreateOptions`), not on `addExecutable`. Linking, C sources and
  include paths are module methods: `exe.root_module.linkSystemLibrary(...)`, `.addCSourceFile(...)`.
- `b.addLibrary(.{ .name, .linkage = .static | .dynamic, .root_module, .version })`,
  `b.addObject(.{ .name, .root_module })`.
- Link: `module.linkLibrary(lib_artifact)`, `module.addObject(obj)`, `module.linkSystemLibrary(name, .{ .preferred_link_mode = .static, .use_pkg_config = .no })`,
  `module.linkFramework`. C/C++: `addCSourceFile(.{ .file, .flags })`,
  `addCSourceFiles(.{ .root = b.path("csrc"), .files = &.{"a.c", "b.c"}, .flags = &.{} })`,
  `addIncludePath`, `addSystemIncludePath`, `addLibraryPath`, `addRPath`, `addCMacro("NAME", "1")`,
  `link_libcpp = true`. Install C headers: `lib.installHeader(b.path("include/x.h"), "x.h")`.
- `link_libc` on a module: leave it unset unless it must be false; an explicit `.link_libc = false`
  module inside a compilation that links libc fails (`modules have conflicting values for link_libc`).
- Module graph: `.imports = &.{ .{ .name = "x", .module = m } }` or `mod.addImport("x", m)`;
  `mod.addAnonymousImport("name", .{ .root_source_file = lazy_path })` for generated files.
- `b.path("rel")` for package-relative files (LazyPath). Absolute/system paths:
  `.{ .cwd_relative = "/usr/share/..." }`. `lazy_path.dirname()`, `lazy_path.path(b, "sub")`.
  The package root is `b.root` (a `Cache.Path`: `b.root.toString(b.allocator)`).
  The install prefix isn't known while configuring, so a generated file can't embed it (a `.pc`
  file says `prefix=${pcfiledir}/../..`).
- Optimize enum is `std.lang.Optimize` = `.debug/.safe/.fast/.small`; on the CLI
  `-Doptimize=fast` or `--release=fast`.
- Host tools: `.target = b.graph.host`.
- Tests: `b.addTest` only compiles; wrap in `b.addRunArtifact` to run. One test binary per module.

## Run steps, code generation, files

```zig
// Host tool built and run at build time; its output imported as a module.
const gen_exe = b.addExecutable(.{ .name = "gen", .root_module = b.createModule(.{
    .root_source_file = b.path("tools/gen.zig"), .target = b.graph.host, .optimize = .debug,
}) });
const gen_run = b.addRunArtifact(gen_exe);
const generated = gen_run.addOutputFileArg2("generated.zig", .{});   // tool receives a path argv
exe.root_module.addAnonymousImport("generated", .{ .root_source_file = generated });
const log = gen_run.captureStdOut(.{});                                // LazyPath of stdout

// System program:
const cmd = b.addSystemCommand(&.{ "wayland-scanner", "client-header" });
cmd.addFileArg(xml_lazy_path);                                         // input (tracked for caching)
const header = cmd.addOutputFileArg2("xdg-shell-client-protocol.h", .{});
exe.root_module.addIncludePath(header.dirname());

const wf = b.addWriteFiles();                                          // generated files
const cfg = wf.add("config.txt", "x=1\n");
b.getInstallStep().dependOn(&b.addInstallFile(cfg, "share/config.txt").step);
b.installFile("README.md", "share/doc/README.md");
```
Run step API (current names): `addArg`, `addArgs`, `addFileArg`, `addFileArg2(lp, .{ .prefix, .suffix })`,
`addOutputFileArg2(name, .{ .prefix = "-o" })`, `addOutputDirectoryArg2`, `addDirectoryArg2`,
`addArtifactArg2`, `addFileContentArg2`, `addDepFileOutputArg2`, `addPassthruArgs`,
`captureStdOut(.{})`, `captureStdErr(.{})`, `expectStdOutEqual`, `expectExitCode`, `setCwd`,
`setEnvironmentVariable`, `addFileInput`. Argument helpers that take options are the `...2` forms.
Programs that may have different names: `b.findProgramLazy(.{ .names = &.{ "python3", "python" } })`
(LazyPath; use with `b.addRunFile(lp)`; keeps the config cache pure); `b.findProgram` poisons the configure cache. If build.zig logic reads a file, declare it with
`b.dependOnFileContents(lp)`. `b.addTempFiles()` / `b.tmpPath()` for scratch dirs. `b.addFmt(.{ .paths = b.pathList(&.{"src", "build.zig"}), .check = true })`.

## build.zig.zon and dependencies

```zig
.{
    .name = .myproj,                       // enum literal, not a string
    .version = "0.1.0",
    .fingerprint = 0x9d8f11e3660c5ff5,     // generated; never invent one (zig build prints the right value)
    .minimum_zig_version = "0.18.0-dev.1399+c621b773a",   // what `zig init` writes
    .dependencies = .{
        .translate_c = .{ .url = "git+https://codeberg.org/ziglang/translate-c#<commit>", .hash = "translate_c-3.0.0-dev-..." },
        .mylib = .{ .path = "../mylib" },  // local package
        .big = .{ .url = "...", .hash = "...", .lazy = true },
    },
    .paths = .{ "build.zig", "build.zig.zon", "src" },
}
```
- Add dependencies with `zig fetch --save <url>` (or `--save=name`); `git+https://host/repo#ref`
  pins the commit. Don't hand-write hashes.
- Packages are fetched into `./zig-pkg/<hash>/` (project-local; usually gitignored) and cached as
  tarballs in `~/.cache/zig/p/`. Once cached, builds work offline. `zig build --fetch` prefetches
  everything, lazy deps included, then exits.
  `--fork=../local-checkout` overrides a package by name+fingerprint; `--pkg-path`/`ZIG_LOCAL_PKG_DIR`
  relocate zig-pkg; `--system <dir>` disables fetching.
- In build.zig: `const dep = b.dependency("mylib", .{ .target = target, .optimize = optimize });`
  then `dep.module("name")`, `dep.artifact("name")`, `dep.path("sub")`, `dep.namedLazyPath("x")`.
  Lazy: `const dep = try b.dependencyLazy(...)` inside a `!void` build fn, or
  `if (b.dependencyStep(step, "big", .{})) |dep| {...}` (null until fetched; `b.declareDependency(name)` /
  `declareDependencyStep` only mark it needed).
- The whole tree must agree: two packages with the same fingerprint and version but different
  hashes fail (`contradictory hash for package with fingerprint ...`; `zig build --print-tree`).
  Bump `.version` whenever a package's contents change.
- Import a dependency's build.zig helpers: `@import("translate_c")` (the dependency name) at the top of build.zig.

## CLI

`zig build` (install), `zig build run -- args`, `zig build test --summary all`,
`zig build test -Dtest-filter=name` (only with the option declared as above), `zig build --release=fast`, `-Dtarget=aarch64-linux-musl`,
`--watch` (+ `-fincremental`), `--error-style minimal`, `--test-timeout 500ms`, `-l` list steps,
`--fuzz`, `-p prefix`, `--verbose`. `zig init --minimal` writes only build.zig.zon (plus a stub
build.zig if none exists). Direct: `zig build-exe f.zig -O fast -lc`, `zig test f.zig`
(`--test-filter`), `zig run f.zig -- args`, `zig fmt`, `zig ast-check f.zig`, `zig env`,
`zig translate-c h.h -lc`, `zig cc`/`zig c++`, `zig objdump`, `zig targets`, `zig std` (docs server).

Target triples: `aarch64be-linux`, `arm-linux-gnu`, `arm-linux-musl`, `arm-linux-android`
(`zig targets` lists every arch/os/abi). In code: `std.zig.target.linuxTriple(gpa, arch, os_tag, abi)`,
`std.zig.system.resolveTargetQuery(io, arena, query, &diags)` with
`var diags: std.zig.system.ResolveTargetDiagnostics = .none;` (`catch |err| diags.fatal(&query, err)`),
or `std.zig.resolveTargetQueryOrFatal(io, arena, query)`; arch predicates `isAarch64`, `isRiscv`, ...;
float ABI `Abi.Float` is `soft, hard32, hard64`.
