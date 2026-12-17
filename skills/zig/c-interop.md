# C interop in Zig master (0.18.0-dev)

C headers are translated by the build system into a module you `@import("c")` (there is no
`@cImport` builtin). Preferred: the official translate-c package. Fallback: the deprecated
built-in `b.addTranslateC`. For a handful of symbols, just declare them with `extern fn`.

## 1. translate-c package (preferred; verified on this machine)

```sh
zig fetch --save git+https://codeberg.org/ziglang/translate-c#aa861fb31197e7b7c1c241caeb91c8c51511a2c0
```
which gives (verified with 0.18.0-dev.1399):
```zig
.dependencies = .{
    .translate_c = .{
        .url = "git+https://codeberg.org/ziglang/translate-c#aa861fb31197e7b7c1c241caeb91c8c51511a2c0",
        .hash = "translate_c-3.0.0-dev-Q_BUWmpoBwBvhQvsSTdkHmGQXWUJE21yoai3HxlzabaX",
    },
},
```
translate-c's main branch follows zig master and can outrun the installed compiler (its tip,
414fdcf, fails with `no field named 'package' in struct 'Build'`). If you fetch a newer commit,
build once; on that error pin a commit no newer than the installed zig.
It pulls a transitive `aro` package. First build needs network (~10 s compile of translate-c);
afterwards the tarballs in `~/.cache/zig/p/` make it work offline (verified by building a fresh
copy whose URL pointed at an unresolvable host).

build.zig (verified: stdio + zlib + wayland-client + a wayland-scanner generated protocol):
```zig
const std = @import("std");
const Translator = @import("translate_c").Translator;

pub fn build(b: *std.Build) void {
    const target = b.standardTargetOptions(.{});
    const optimize = b.standardOptimizeOption(.{});
    const translate_c = b.dependency("translate_c", .{});

    // Generate Wayland protocol glue with wayland-scanner.
    const xdg_shell_xml: std.Build.LazyPath = .{
        .cwd_relative = "/usr/share/wayland-protocols/stable/xdg-shell/xdg-shell.xml",
    };
    const gen_header = b.addSystemCommand(&.{ "wayland-scanner", "client-header" });
    gen_header.addFileArg(xdg_shell_xml);
    const xdg_shell_h = gen_header.addOutputFileArg2("xdg-shell-client-protocol.h", .{});
    const gen_code = b.addSystemCommand(&.{ "wayland-scanner", "private-code" });
    gen_code.addFileArg(xdg_shell_xml);
    const xdg_shell_c = gen_code.addOutputFileArg2("xdg-shell-protocol.c", .{});

    // One header that includes everything you need, translated into module "c".
    const c_header = b.addWriteFiles().add("c.h",
        \\#include <stdio.h>
        \\#include <zlib.h>
        \\#include <wayland-client.h>
        \\#include "xdg-shell-client-protocol.h"
        \\
    );
    const t: Translator = .init(translate_c, .{
        .c_source_file = c_header,          // or b.path("src/c.h")
        .target = target,
        .optimize = optimize,
        .link_system_libs = &.{             // links them AND exposes their headers (pkg-config)
            .{ .name = "z" },
            .{ .name = "wayland-client" },
        },
    });
    t.addIncludePath(xdg_shell_h.dirname()); // include path for translation and for t.mod

    const exe = b.addExecutable(.{
        .name = "app",
        .root_module = b.createModule(.{
            .root_source_file = b.path("src/main.zig"),
            .target = target,
            .optimize = optimize,
            .link_libc = true,
            .imports = &.{.{ .name = "c", .module = t.mod }},
        }),
    });
    exe.root_module.addCSourceFile(.{ .file = xdg_shell_c });
    exe.root_module.addIncludePath(xdg_shell_h.dirname());
    b.installArtifact(exe);
}
```
```zig
const c = @import("c");
_ = c.printf("zlib %s\n", c.zlibVersion());
const display = c.wl_display_connect(null) orelse return error.NoDisplay;
defer c.wl_display_disconnect(display);
_ = c.xdg_wm_base_interface.name;
```
`Translator.Options`: `c_source_file`, `target`, `optimize`, `name`, `link_libc` (default true),
`link_system_libs`, `warnings` (.ignore/.show/.error), `module_libs`, `pub_static`, `func_bodies`,
`keep_macro_literals`, `default_init`, `strict_flex_arrays`, `char_signedness`, `libc_file`, `extra_args`.
Methods: `linkLibrary(lib_artifact)` (links + its installed headers), `addObject`, `addIncludePath`,
`addSystemIncludePath`, `addConfigHeader`, `defineCMacro(name, value)`. Fields: `mod` (the module),
`output_file` (generated .zig LazyPath), `run` (the Run step). Package source and README after
fetching: `./zig-pkg/translate_c-*/` (see `build/Translator.zig`).

To find a translated name: build once, then grep the generated file:
`grep -n 'NAME' .zig-cache/o/*/<name>.zig` (newest one). Macros that are not simple constants
become functions or are dropped; enum constants are plain `c_int` consts.

## 2. Built-in Step.TranslateC (deprecated; no dependency needed)

```zig
const tc = b.addTranslateC(.{
    .root_source_file = b.addWriteFiles().add("c.h", "#include <zlib.h>\n"),
    .target = target,
    .optimize = optimize,
});
const c_mod = tc.createModule();
c_mod.linkSystemLibrary("z", .{});
// .imports = &.{.{ .name = "c", .module = c_mod }}
```
Compiles on 0.18.0-dev.1399 (verified); use only when fetching is impossible.

## 3. Hand-written externs (few symbols, no translation)

```zig
extern fn c_add(a: c_int, b: c_int) c_int;              // from a C file added with addCSourceFile
extern "c" fn write(fd: c_int, buf: [*]const u8, n: usize) isize;
extern fn zlibVersion() [*:0]const u8;                   // + module.linkSystemLibrary("z", .{})
```
Quick one-off: `zig translate-c header.h -lc -I... > c.zig` and commit the file (must use the
same `-target` you build for).

## Types and conversions

- C types: `c_int`, `c_uint`, `c_long`, `c_char`, `c_longdouble`, `usize` for `size_t`, `anyopaque`
  for `void`. Pointers from translate-c are `[*c]T`; convert immediately: `ptr.?` / `orelse`, slice
  with `ptr[0..len]`, C string `std.mem.span(cstr)` -> `[:0]const u8`.
- Passing Zig strings to C: literals are already `[*:0]const u8`; runtime strings need a sentinel:
  `const z = try gpa.dupeSentinel(u8, s, 0);` or `std.mem.printSentinel(&buf, "{s}", .{s}, 0)`.
- Callbacks: `fn cb(data: ?*anyopaque) callconv(.c) void { const self: *T = @ptrCast(@alignCast(data)); }`.
- Structs passed by value/pointer to C must be `extern struct`; enums need `enum(c_int)`;
  bitpack types need explicit backing ints.
- `std.posix.iovec` is `std.c.iovec` when linking libc, a different type from `std.os.linux.iovec`;
  use the iovec of the API you call (`std.os.linux.readv` takes `std.os.linux.iovec`).
- Export to C: `export fn add(a: i32, b: i32) i32`, or `@export(&f, .{ .name = "f" })`;
  build with `b.addLibrary(.{ .linkage = .dynamic, ... })` and ship a hand-written header.
- `std.c` has libc bindings (`std.c.printf`, `std.c.malloc`, errno helpers) when linking libc.
- Variadic: `extern fn printf(fmt: [*:0]const u8, ...) c_int;`; define with `@cVaStart/@cVaArg/@cVaEnd`.
