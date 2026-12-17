---
name: zig
description: Reference for Zig master (0.18.0-dev), with std.Io, unmanaged containers, bitpack structs, partial operator precedence, the root_module build API and the translate-c package, so code targets the current compiler rather than remembered APIs. Load before reading, writing, reviewing or building any .zig, build.zig or build.zig.zon file.
disable-model-invocation: true
---

# Zig master 0.18.0-dev

Remembered Zig is usually wrong for this compiler: the I/O interface, file system, time,
randomness, containers, formatting, build API, C translation, container layout (`bitpack`) and
operator precedence are all as described here. Write code for the installed compiler and check
every API you are not certain of against the source.

`$Z` below is this skill's directory, the folder holding this file.

## First steps

1. `zig version`. This skill was written against `0.18.0-dev.1399+c621b773a`; when the installed
   version differs, trust the installed std over this skill.
2. Treat the installed std as the source of truth (`zig env` shows `std_dir`; often
   `/usr/lib/zig/std`). Before using any std name you have not verified in this session, look it
   up (next section). Never guess names from memory.
3. Compile early and often: `zig build` / `zig build test` / `zig test file.zig` /
   `zig ast-check file.zig`. Run `zig fmt` on every file you touch (it rewrites `packed` to
   `bitpack` and `@intFromEnum`/`@enumFromInt` to `@backingInt`/`@fromBackingInt`).
4. New project: `zig init` (generates a valid fingerprint and the canonical templates).

## Looking things up (in this order)

```sh
$Z/bin/zigdoc std.Io.Dir.createFileAtomic      # signature + doc comment (follows @import/aliases)
$Z/bin/zigdoc std.Io.File                       # a type/namespace: doc, fields, all pub members
$Z/bin/zigdoc std.ArrayList.append              # resolves type-returning fns (ArrayList -> array_list.Aligned)
$Z/bin/zigdoc -s '^readFileAlloc$'              # search pub decl names across std -> file:line: name: signature
$Z/bin/zigdoc -i -a -s 'Io\.Dir\..*walk'        # -a: match the qualified name; -i: case-insensitive
grep -n 'openFile' $Z/reference/std-decls.txt   # same data, pre-generated (29k decls)
```
1. `zigdoc NAME` for anything you know the dotted name of; `zigdoc -s REGEX` when you only know part.
2. `reference/std-map.md`: topic -> std file -> key names (files, stdio, readers/writers, formatting,
   time, random, processes/env, networking, concurrency, allocators, containers, json, compress,
   crypto, testing, build steps, translate-c). Read it when you don't know where something lives.
3. Language questions: `grep -i TOPIC $Z/reference/langref-index.txt` -> read that line range of
   `reference/langref-master.txt` (full master language reference, incl. precedence, style guide,
   builtins, grammar).
4. Porting code written for 0.16/0.17: `removed.md`, then `grep -i TOPIC $Z/reference/release-notes-index.txt` -> `reference/release-notes-0.1{6,7}.txt` at that line.
5. Last resort: `grep -rn 'pub fn name' <std_dir>` and read the code (std is readable;
   tests next to the code show usage). `zig env` shows paths. Regenerate the decl list after a
   Zig upgrade: `$Z/bin/zigdoc --gen-decls > $Z/reference/std-decls.txt`.

## Topic files (read the one you need before writing that kind of code)

| File | Read when |
|---|---|
| `io.md` | main/Init, args, env, stdout/stderr/stdin, Io.Writer/Reader, files & dirs, atomic writes, child processes, clocks/sleep, randomness, async/Group/Mutex/Queue/cancelation, networking |
| `memory.md` | choosing allocators, ownership, ArrayList, hash maps, Deque/PriorityQueue/MultiArrayList/lists/bitsets, implementing interfaces |
| `formatting.md` | print/format specifiers (`{f}` `{t}` `{any}`...), custom `format` methods, allocPrint replacements, std.mem string helpers, parsing ints/floats/enums, JSON, ZON |
| `language.md` | operator precedence (parentheses), decl literals & result locations, casts (`@backingInt`, `@trunc`), slices, control flow, error-set design, comptime/generics, `@Int`/`@Struct`, struct-of-arrays `@typeInfo`, bitpack/extern, std_options, panic handler |
| `build.md` | build.zig / build.zig.zon: modules, exe/lib/test, options, C sources, system libs, run steps, codegen, install, dependencies, `zig fetch`, CLI flags |
| `c-interop.md` | any C header or library: translate-c package (exact working zon/build.zig), wayland-scanner, externs, C pointers/strings, callbacks |
| `testing.md` | tests, `std.testing.*`, leak checks, allocation-failure testing, tmpDir, fuzzing |
| `style.md` | naming, file names, layout, doc comments, std conventions |
| `removed.md` | write -> not lookup: names that look right but don't exist; check it whenever you write something from memory or old code fails to compile |

## Core idioms (all compiled on 0.18.0-dev.1399)

```zig
const std = @import("std");
const Io = std.Io;

pub fn main(init: std.process.Init) !void {
    const io = init.io;                    // pass io to everything that does I/O
    const gpa = init.gpa;                  // leak-checked general purpose allocator
    const args = try init.minimal.args.toSlice(init.arena.allocator());

    var stdout_buffer: [4096]u8 = undefined;
    var stdout_writer: Io.File.Writer = .init(.stdout(), io, &stdout_buffer);
    const stdout = &stdout_writer.interface;          // *std.Io.Writer

    var names: std.ArrayList([]const u8) = .empty;     // unmanaged: gpa per call
    defer names.deinit(gpa);
    for (args[1..]) |arg| try names.append(gpa, arg);

    const data = try Io.Dir.cwd().readFileAlloc(io, "input.txt", gpa, .limited(1 << 20));
    defer gpa.free(data);

    const msg = try gpa.print("{d} args, {d} bytes", .{ names.items.len, data.len });
    defer gpa.free(msg);
    try stdout.print("{s}\n", .{msg});
    try stdout.flush();                    // buffered writers must be flushed
}
```

- Io is explicit: files (`Io.Dir`/`Io.File`), stdio, sleep (`io.sleep(.fromMilliseconds(n), .awake)`),
  time (`Io.Timestamp.now(io, .awake)`, `Io.Clock.real.now(io)`), entropy (`io.random(&buf)`),
  processes (`std.process.spawn/run(…, io, …)`), sockets (`std.Io.net`), locks (`Io.Mutex`),
  tasks (`io.async`, `io.concurrent`, `Io.Group`). Functions that need it take `io: std.Io`;
  tests use `std.testing.io`; without main: `var t: Io.Threaded = .init_single_threaded; const io = t.io();`.
- Readers/writers are the concrete `File.Writer`/`File.Reader` + `&x.interface`; APIs take
  `*std.Io.Writer` / `*std.Io.Reader`; errors are `WriteFailed`/`ReadFailed` with the cause in `.err`.
- Containers are unmanaged: `.empty` + allocator per call + `deinit(gpa)`. Use decl literals:
  `var x: T = .empty;`, `const c: Config = .default;`, `var a: std.heap.ArenaAllocator = .init(gpa);`.
- Formatting: `{f}` calls `format(self, w: *std.Io.Writer) std.Io.Writer.Error!void`; `{t}` tag/error
  names; `{s}` strings; `{any}` other slices; allocate a string with `gpa.print(...)`, fill a
  buffer with `std.mem.print(&buf, ...)`.
- Operators: mixing `<<`/`>>` with `&`/`|`/`^` or `+`, different bitwise ops, `orelse`/`catch` with
  arithmetic/comparison/`and`/`or`, `and` with `or`, or `%` with `*`/`/`/`%` is a compile error:
  parenthesize (`(hi << 16) | lo`, `opt orelse (n + 1)`, `a or (b and c)`, `(a / b) % c`). The error's
  note shows the grouping that keeps existing code's meaning.
- Bit-exact layout: `bitpack struct(u8) { ... }` / `bitpack union`; reflection `.layout == .@"bitpack"`.
- Casts take their type from the result location: `const n: u8 = @intCast(x);`,
  `const i: u32 = @round(f);`, `@backingInt(e)` / `@fromBackingInt(i)` for enums and bitpack structs.
- Errors: explicit error sets for public APIs (`const Error = error{...} || std.mem.Allocator.Error;`),
  `try`, `catch |err| switch (err) {...}`, `errdefer` right after each acquisition, propagate `error.Canceled`.
- C: no `@cImport`; translate headers in build.zig with the translate-c package (c-interop.md).
- Build: everything hangs off `root_module = b.createModule(.{ .root_source_file, .target, .optimize, .imports, .link_libc })`;
  `run_cmd.addPassthruArgs()`; `b.addLibrary(.{ .linkage = ... })`; optimize names `.debug/.safe/.fast/.small`.

## Never write (top offenders; removed.md maps each to the current name)

`packed struct`, `packed union`, `.@"packed"` · unparenthesized mixed operators (`a << 2 | b`,
`x orelse y + 1`, `a or b and c`, `a / b % c`) · `term.success()` · `walker.deinit()` ·
`std.ArrayListUnmanaged` · `reader.readAlloc` · `std.posix.LOG` · `std.Target.linuxTriple` ·
`zig build --fetch=all` · `@cImport`, `@cInclude` · `@Type(...)` · `std.meta.Int` · `x ** n` ·
`errdefer |err|` · `void{}` · `@typeInfo(T).@"struct".fields` · `@intFromEnum`, `@enumFromInt`,
`@intFromFloat` · `std.builtin` · `.Debug`, `.ReleaseFast` · `std.io`, `getStdOut()`, `GenericWriter`,
`AnyWriter`, `anytype` writers, `fixedBufferStream` · `std.fs.cwd()`, `std.fs.File`, `makePath`,
`atomicFile`, `readToEndAlloc` · `std.time.sleep`, `std.time.Timer`, `milliTimestamp` ·
`std.crypto.random` · `std.process.argsAlloc`, `getEnvVarOwned`, `Child.init`, `Child.run` ·
`std.Thread.Mutex`, `Pool`, `ResetEvent`, `WaitGroup` · `std.net` · `std.heap.GeneralPurposeAllocator`,
`DebugAllocator` · `std.ArrayList(T).init(gpa)`, `AutoArrayHashMap` · `std.fmt.allocPrint`, `bufPrint`,
`format(self, comptime fmt, options, writer)`, `{}` for a custom format · `std.mem.indexOf*`,
`std.mem.copy` · `.root_source_file` on `addExecutable`, `addStaticLibrary`, `exe.linkLibC()`,
`b.args`, `addOutputFileArg`, `b.addTranslateC` · `callconv(.C)` · `usingnamespace`, `async`/`await` keywords.

## Style essentials (style.md for more)

- Names: `TitleCase` types and type-returning functions; `camelCase` other functions;
  `snake_case` variables, constants, fields, params, and namespaces (0-field structs).
  Files: `TitleCase.zig` if the file has top-level fields (it is a type), else `snake_case.zig`;
  directories `snake_case`. Acronyms are words (`XmlParser`, `readU32Be`).
- No redundant names (`json.Value`, not `json.JsonValue`); avoid `Value`, `Data`, `Context`,
  `Manager`, `State`, `utils`, `misc` in names; no `_underscore` privacy.
- 4-space indent, ~100 columns, trailing comma on multi-line lists so `zig fmt` keeps one item per line.
- `///` doc comments state ownership and invariants; say **assume** for unchecked illegal
  behavior and **assert** for safety-checked; omit what the name already says. `//!` for file docs.
- Always run `zig fmt` (or `zig fmt --check .`) before finishing.
