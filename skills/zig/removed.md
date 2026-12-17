# Names that look right but don't exist (Zig master 0.18.0-dev.1399)

Left: what to write. Right: the stale form to avoid; each is a compile error or a deprecated
alias on the installed compiler.

## Language

| Write | Not |
|---|---|
| `bitpack struct(uN)`, `bitpack union(uN)` | `packed struct`, `packed union` |
| `layout == .@"bitpack"` (`std.lang.Type.ContainerLayout`) | `.@"packed"`, `.bitpack` |
| `(a << 2) \| b`, `(a \| b) & c`, `x orelse (y + 1)`, `a or (b and c)`, `(a / b) % c` | `a << 2 \| b`, `a \| b & c`, `x orelse y + 1`, `a or b and c`, `a / b % c` |
| translate-c package module `@import("c")` (c-interop.md) | `@cImport`, `@cInclude` |
| `@Int(.unsigned, n)`, `@Tuple(&.{...})`, `@Struct`, `@Union`, `@Enum`, `@Pointer`, `@Fn`, `@EnumLiteral()` | `@Type(...)`, `std.meta.Int`, `std.meta.Tuple` |
| `info.field_names`, `.field_types`, `.field_attrs`, `.decl_names` | `info.fields`, `info.decls`, `field.name`, `field.type` |
| `const a: [n]u8 = @splat(0);` | `[_]u8{0} ** n` |
| `inner() catch \|err\| { log(err); return err; }` | `errdefer \|err\| ...` |
| `{}` | `void{}` |
| `u0` | `i0` |
| `pub const x = other.x;` | `usingnamespace` |
| `io.async(f, args)`, `future.await(io)` | `async`, `await`, `suspend` keywords |
| `callconv(.c)` | `callconv(.C)` |
| `@backingInt(e)`, `@fromBackingInt(i)` | `@intFromEnum`, `@enumFromInt` |
| `@trunc(f)`, `@round`, `@floor`, `@ceil` (int result type) | `@intFromFloat` |
| `@ptrCast` to `*align(1) const T`, or an `extern union` | `@bitCast` of an `extern struct` |
| return by value or allocate | `return &local_var;` |
| `enum(c_int)`, `bitpack struct(u8)` in `export`/`extern` | implicit-backing enums/bitpack types there |
| `usize` + `@intFromPtr`/`@ptrFromInt` in bitpack types | pointer fields in bitpack types |
| coerce the vector to an array, then `a[i]` | runtime index `v[i]` |

## std namespaces and I/O

| Write | Not |
|---|---|
| `std.lang.X` (`Type`, `Optimize`, `Endian`, `CallingConvention`) | `std.builtin.X` |
| `std.lang.Optimize` `.debug/.safe/.fast/.small` | `std.builtin.OptimizeMode`, `.Debug/.ReleaseSafe/.ReleaseFast/.ReleaseSmall` |
| `builtin.target.os/.cpu/.abi/.ofmt` | `builtin.os/.cpu/.abi/.object_format` |
| `std.Io.File.stdout()/stderr()/stdin()` + `.writer(io, &buf)` | `std.io`, `std.io.getStdOut()`, `getStdErr`, `std.Io.getStdOut` |
| `*std.Io.Writer`, `*std.Io.Reader`, `Writer.Discarding` | `GenericWriter`, `AnyWriter`, `GenericReader`, `AnyReader`, `anytype` writers, `counting_writer`, `null_writer` |
| `std.Io.Reader.fixed(bytes)`, `std.Io.Writer.fixed(buf)` | `std.io.fixedBufferStream` |
| `std.Io.Dir.cwd()`, `std.Io.File`, `std.Io.Dir` (calls take `io`) | `std.fs.cwd()`, `std.fs.File`, `std.fs.Dir` |
| `createDir(io, p, perms)`, `createDirPath(io, p)`, `createDirPathOpen` | `makeDir`, `makePath`, `makeOpenPath` |
| `createFileAtomic(io, p, .{ .replace = true })` + `replace(io)` | `atomicFile` + `finish()` |
| `dir.readFileAlloc(io, p, gpa, .limited(max))`, `r.interface.allocRemaining(gpa, .limited(max))` | `file.readToEndAlloc`, `dir.readFileAlloc(gpa, path, max)` |
| `writeStreamingAll(io, bytes)`, `readStreaming`, `readPositional`, `File.Reader.seekTo`, `length(io)` | `file.writeAll/read/write/pread/seekTo/getEndPos` |
| `std.process.executablePath(Alloc)`, `currentPath(Alloc)`, `setCurrentDir` | `std.fs.selfExePath*`, `std.process.getCwd*`, `Dir.setAsCwd` |
| `io.sleep(.fromMilliseconds(n), .awake)` | `std.time.sleep`, `std.Thread.sleep` |
| `Io.Timestamp.now(io, .awake)`, `.untilNow(io, .awake)`, `Io.Clock.real.now(io).toSeconds()` | `std.time.Timer`, `Instant`, `timestamp()`, `milliTimestamp()`, `nanoTimestamp()` |
| `print("{f}", .{Io.Duration.fromNanoseconds(ns)})` | `"{D}"` |
| `io.random(&buf)`, `io.randomSecure(&buf)`, `std.Random.IoSource{ .io = io }` | `std.crypto.random`, `std.posix.getrandom` |
| `init.minimal.args.toSlice(arena)`, `.iterate()` | `std.process.argsAlloc`, `argsWithAllocator`, `std.os.argv` |
| `init.environ_map.get("NAME")` | `std.process.getEnvVarOwned`, `std.posix.getenv`, `std.os.environ` |
| `std.process.spawn(io, .{ .argv = argv })`, `std.process.run(gpa, io, .{ .argv = argv })` | `std.process.Child.init(argv, gpa)`, `Child.run` |
| `std.process.replace(io, .{ .argv = argv })` | `std.process.execv` |
| `term.eql(.success)` (`Term.success` = `.{ .exited = 0 }`) | `term.success()` |
| `walker.deinit(io)` | `walker.deinit()` |
| `readAllocAll(gpa, n)`, `readAllocShort` | `reader.readAlloc` |
| your own syslog constants (`const LOG_ERR = 3;`) | `std.posix.LOG.*` |
| `std.os.linux.iovec` with `std.os.linux.*` calls | `std.posix.iovec` there (it is `std.c.iovec` when linking libc) |
| `Io.Mutex/Condition/RwLock/Semaphore/Event`, `Io.Group`, `io.async` | `std.Thread.Mutex/Condition/RwLock/Semaphore/ResetEvent/WaitGroup/Pool`, `std.once` |
| `std.Io.net.*` (calls take `io`) | `std.net.*` |

## Targets

| Write | Not |
|---|---|
| `std.zig.target.linuxTriple(gpa, arch, os_tag, abi)`, `hurdTuple(gpa, arch, abi)` | `std.Target.linuxTriple`, `hurdTuple` |
| `resolveTargetQuery(io, arena, query, &diags)`, `std.zig.resolveTargetQueryOrFatal(io, arena, query)` | `resolveTargetQuery(io, query)` |
| `isAarch64`, `isMips`, `isRiscv`, `isPowerpc`, `isSparc`, `isLoongarch`, `isSpirv` | `isAARCH64`, `isMIPS`, `isRISCV`, `isPowerPC`, `isSPARC`, `isLoongArch`, `isSpirV` |
| the BSD tags you mean | `os_tag.isBSD()` |
| `.aarch64be`, `-target aarch64be-linux` | `.aarch64_be` |
| `.android` | `.androideabi` |
| `.gnu`, `.gnusf`, `.musl`, `.sf`, `.none`, `.gnun32`, `.n32` | `.gnueabihf`, `.gnueabi`, `.musleabihf`, `.eabi`, `.eabihf`, `.gnuabi64`, `.abin32` |
| `Abi.Float.hard64` | `Abi.Float.hard` |

## Allocators, containers, formatting

| Write | Not |
|---|---|
| `init.gpa`, `std.heap.SafeAllocator.init(std.heap.page_allocator, .{})` | `std.heap.GeneralPurposeAllocator` |
| `std.heap.SafeAllocator` | `std.heap.DebugAllocator`, `std.heap.Check` |
| `ArenaAllocator`, `SafeAllocator`, `smp_allocator` (thread-safe) | `std.heap.ThreadSafeAllocator` |
| `std.heap.BufferFirstAllocator.init(&buf, gpa)` | `std.heap.stackFallback`, `StackFallbackAllocator` |
| `var list: std.ArrayList(T) = .empty;` `list.append(gpa, x)` | `std.ArrayList(T).init(gpa)`, `list.append(x)` |
| `std.ArrayList(T)`, `std.array_list.Aligned(T, a)` | `std.ArrayListUnmanaged`, `ArrayListAligned`, `ArrayListAlignedUnmanaged`, `array_list.Managed` |
| `list.last()` | `getLast()`, `getLastOrNull()` |
| `std.ArrayList(T).initBuffer(&buf)` + `appendBounded` | `std.BoundedArray` |
| `std.ArrayList`, `MemoryPool` | `std.SegmentedList` |
| `std.array_hash_map.Auto/String/Custom` | `std.AutoArrayHashMap`, `StringArrayHashMap`, `ArrayHashMap`, `AutoArrayHashMapUnmanaged` |
| `.empty`, `initContext(ctx)`, `push(gpa, x)`, `pop()` (PriorityQueue) | `PriorityQueue.init(gpa, ctx)`, `add`, `remove`, `removeOrNull` |
| `std.bit_set.Dynamic/Integer/Static`, `.empty`/`.full` | `DynamicBitSet`, `IntegerBitSet`, `StaticBitSet`, `.initEmpty()`, `.initFull()` |
| `std.BitStack.Unmanaged` | `std.BitStackUnmanaged` |
| `Value.array.append(gpa, v)` (std.json) | `append(v)` |
| `std.unicode.utf16LeToUtf8ArrayList(gpa, &list, s)` | `utf16LeToUtf8ArrayList(&managed_list, s)` |
| `Mutable.gcd(gpa, x, y)` (std.math.big.int) | `gcd(x, y, &limbs)` |
| `gpa.print(...)` | `std.fmt.allocPrint` |
| `std.mem.print(&buf, ...)`, `std.mem.printSentinel(&buf, ..., 0)` | `std.fmt.bufPrint`, `bufPrintZ` |
| `w.print(...)`, `std.fmt.Options`, `std.fmt.Alt` | `std.fmt.format`, `std.fmt.FormatOptions`, `std.fmt.Formatter` |
| `pub fn format(self, w: *std.Io.Writer) std.Io.Writer.Error!void` | `format(self, comptime fmt, options, writer: anytype)` (silently ignored) |
| `{f}` for a custom `format` | `{}` (prints raw fields) |
| `{t}` | `{s}` with `@tagName(x)` |
| `std.mem.find*`, `findLast*` | `std.mem.indexOf*`, `lastIndexOf*` |
| `@memcpy`, `@memmove`, `@memset` | `std.mem.copy`, `std.mem.set` |
| `containsAtLeastScalar(T, s, elem, min)` | `containsAtLeastScalar(T, s, min, elem)` |
| `std.ascii.findIgnoreCase` | `std.ascii.indexOfIgnoreCase` |
| `allocator.dupeSentinel(u8, s, 0)` | `allocator.dupeZ` |
| `@typeInfo(T).@"struct".field_names/...` | `std.meta.fieldNames/fieldInfo/fieldTypes` |
| `std.zon.parse.fromSlice(T, .{ .gpa, .arena, .source, .diagnostics = &diag })` | `fromSlice(T, gpa, src, &diag, .{})` |

## Build system

| Write | Not |
|---|---|
| `.root_module = b.createModule(.{ .root_source_file, .target, .optimize })` | `.root_source_file`/`.target`/`.optimize` on `addExecutable` |
| `b.addLibrary(.{ .linkage = .static/.dynamic, .root_module })` | `b.addStaticLibrary`, `b.addSharedLibrary` |
| `.link_libc = true` on the module; `exe.root_module.linkSystemLibrary(name, .{})`, `addCSourceFile`, `addIncludePath` | `exe.linkLibC()`, `exe.linkSystemLibrary`, `exe.addCSourceFile`, `exe.addIncludePath` |
| `run_cmd.addPassthruArgs();` | `if (b.args) \|args\| run_cmd.addArgs(args);` |
| `addOutputFileArg2(name, .{ .prefix = "-o" })`, `addArtifactArg2`, `addDirectoryArg2` | `addOutputFileArg`, `addPrefixedOutputFileArg`, `addArtifactArg`, `addDirectoryArg`, `addPrefixed*` |
| translate-c package `Translator` | `b.addTranslateC` |
| `b.root` | `b.build_root` |
| `b.addTempFiles()`, `b.tmpPath()` | `b.makeTempPath()`, `addRemoveDirTree` |
| `b.dependencyLazy(name, args)`, `b.dependencyStep(step, name, args)` | `b.lazyDependency` |
| `"{f}"` with a `LazyPath` | `LazyPath.getDisplayName()` |
| leave `link_libc` unset on library modules | `.link_libc = false` on a module inside a libc-linking compilation |
| declared `b.option([]const []const u8, "test-filter", ...)` passed to `addTest(.{ .filters })` | `-Dtest-filter` without the option, `zig build --test-filter` |
| `zig build --fetch` | `zig build --fetch=all` |
| `.name = .myproj` + generated `.fingerprint` (build.zig.zon) | `.name = "myproj"`, no `.fingerprint` |
| `-Doptimize=fast`, `--release=fast` | `-Doptimize=ReleaseFast` |
