# I/O in Zig master (0.18.0-dev): `std.Io`, files, stdio, processes, time, randomness, concurrency, networking

Everything that can block or is nondeterministic (files, sockets, stdio, clocks, sleep,
entropy, child processes, mutexes, futures) goes through an `std.Io` value. Pass `io: std.Io`
as a parameter (by value; it is two pointers) or store it in a context struct. `main`
creates it; libraries accept it. Tests use `std.testing.io`.

All snippets here were compiled and run on 0.18.0-dev.1399. Verify anything else with
`bin/zigdoc std.Io.<Name>` in this skill's directory.

## main ("juicy main")

```zig
const std = @import("std");
const Io = std.Io;

pub fn main(init: std.process.Init) !void {
    const io = init.io;                       // default Io (Io.Threaded)
    const gpa = init.gpa;                     // general purpose; leak-checked in debug/safe
    const arena = init.arena.allocator();     // lives until exit; never free individually
    const args = try init.minimal.args.toSlice(arena); // []const [:0]const u8, args[0] = program
    const home = init.environ_map.get("HOME");          // ?[]const u8
    _ = .{ io, gpa, args, home };
}
```

- `main` may take nothing, `std.process.Init`, or `std.process.Init.Minimal`
  (`.args: process.Args`, `.environ: process.Environ`; you build your own Io).
- Return type: `void`, `!void`, `u8`, `!u8`. A returned error prints an error return trace, exit 1.
- Args without allocating: `var it = init.minimal.args.iterate(); _ = it.skip(); while (it.next()) |arg| {...}`
  (POSIX; use `iterateAllocator(gpa)` + `deinit()` for portable code, or `toSlice(arena)`).
- Env: `init.environ_map` (`*process.Environ.Map`: `get`, `contains`, `put`, `keys()`, `values()`).
  Args and env reach the rest of the program only through `init`: pass the values or the map down.
- `std.process.fatal(fmt, args)` logs and exits 1; `std.process.exit(code)`.
- No `main`-provided Io (library code, tools, quick scripts):
  ```zig
  var threaded: Io.Threaded = .init_single_threaded;   // no task concurrency
  const io = threaded.io();
  // or with a thread pool for async/concurrent:
  var threaded: Io.Threaded = .init(gpa, .{});
  defer threaded.deinit();
  const io = threaded.io();
  ```
  Prefer taking `io` as a parameter over constructing one.

## stdout / stderr / stdin

```zig
var stdout_buffer: [4096]u8 = undefined;
var stdout_writer: Io.File.Writer = .init(.stdout(), io, &stdout_buffer);
const stdout = &stdout_writer.interface;          // *Io.Writer
try stdout.print("{s}: {d}\n", .{ name, n });
try stdout.flush();                              // ALWAYS flush buffered writers

try Io.File.stdout().writeStreamingAll(io, "unbuffered\n");   // one-shot, no buffer

var stderr_buffer: [256]u8 = undefined;
var stderr_writer = Io.File.stderr().writer(io, &stderr_buffer);
try stderr_writer.interface.print("warn: {s}\n", .{msg});
try stderr_writer.interface.flush();

std.debug.print("debug {d}\n", .{x});  // unbuffered stderr, ignores errors; for debugging only
std.log.info("message {s}", .{s});     // stderr with level prefix; see std_options.log_level

// stdin, line by line
var stdin_buffer: [4096]u8 = undefined;
var stdin_reader = Io.File.stdin().reader(io, &stdin_buffer);
while (stdin_reader.interface.takeDelimiter('\n')) |maybe_line| {
    const line = maybe_line orelse break;        // null = end of stream
    _ = line;                                    // valid until the next read
} else |err| switch (err) {
    error.StreamTooLong => return error.LineTooLong, // line longer than the buffer
    error.ReadFailed => return stdin_reader.err.?,   // real error lives in .err
}
```

- `File.writer(io, buf)` / `File.reader(io, buf)` (positional, fall back to streaming);
  `writerStreaming`/`readerStreaming` for pipes/ttys if you want to skip the probe.
- The concrete `File.Writer`/`File.Reader` hold the state; use `&x.interface` (`*Io.Writer` /
  `*Io.Reader`) everywhere else. Do not copy the struct after taking `&interface`.
- Interface errors are `error.WriteFailed` / `error.ReadFailed`; the underlying error is in
  `file_writer.err` / `file_reader.err` (an optional).
- Generic code takes `w: *std.Io.Writer` and returns `std.Io.Writer.Error!void`, or
  `r: *std.Io.Reader`. Do not use `anytype` writers.

## Io.Writer and Io.Reader (the interfaces)

Writer: `print`, `writeAll`, `writeByte`, `splatByteAll(b, n)`, `writeInt(T, v, .little)`,
`printInt`, `flush`, `buffered()`, `Writer.fixed(&buf)` (writes into a buffer; `error.WriteFailed`
when full), `Writer.Allocating` (growable; `.init(gpa)`, `.writer`, `.written()`, `toOwnedSlice()`,
`deinit()`), `Writer.Discarding`, `sendFileAll(&file_reader, .unlimited)` (fd-to-fd copy).

Reader: `takeDelimiter(c) !?[]u8` (excludes delimiter, null at EOF), `takeDelimiterExclusive`,
`takeDelimiterInclusive`, `take(n)`, `takeByte`, `readAllocAll(gpa, n)` (exactly n), `readAllocShort`, `takeInt(T, .big)`, `takeStruct(T, endian)`,
`peek(n)`, `toss(n)`, `discardAll(n)`, `readSliceAll(buf)`, `readSliceShort(buf)`,
`allocRemaining(gpa, .limited(n))`, `appendRemaining`, `stream(w, limit)`, `streamRemaining(w)`,
`Reader.fixed(bytes)` (read from memory), `reader.limited(limit, buf)`.

```zig
var r: std.Io.Reader = .fixed("a,b\nc");
_ = (try r.takeDelimiter('\n')).?;   // "a,b"
var aw: std.Io.Writer.Allocating = .init(gpa);
defer aw.deinit();
try aw.writer.print("{d}", .{42});
const text = aw.written();
```

`Io.Limit`: `.unlimited`, `.nothing`, `.limited(n)`; readFileAlloc/allocRemaining require one.

## Files and directories (`std.Io.Dir`, `std.Io.File`)

```zig
const cwd = Io.Dir.cwd();                          // do not close
try cwd.createDirPath(io, "out/sub");              // mkdir -p
var dir = try cwd.openDir(io, "out", .{ .iterate = true });
defer dir.close(io);

{ // create/truncate and write
    const file = try dir.createFile(io, "data.txt", .{});   // .{ .exclusive = true, .read = true, .truncate = false, .permissions = ... }
    defer file.close(io);
    var buf: [4096]u8 = undefined;
    var fw = file.writer(io, &buf);
    try fw.interface.print("line {d}\n", .{1});
    try fw.interface.flush();
}
try dir.writeFile(io, .{ .sub_path = "small.txt", .data = "tiny\n" });

const contents = try dir.readFileAlloc(io, "data.txt", gpa, .limited(16 << 20)); // error.StreamTooLong past limit
defer gpa.free(contents);
var small_buf: [64]u8 = undefined;
const small = try dir.readFile(io, "small.txt", &small_buf);  // reads into buffer

{ // read through a buffered reader
    const file = try dir.openFile(io, "data.txt", .{});    // .{ .mode = .read_write }
    defer file.close(io);
    var buf: [4096]u8 = undefined;
    var fr = file.reader(io, &buf);
    while (try fr.interface.takeDelimiter('\n')) |line| _ = line;
}

{ // atomic replace: temp file, then rename over the target
    var atomic = try dir.createFileAtomic(io, "config.txt", .{ .replace = true, .make_path = true });
    defer atomic.deinit(io);                       // always, even after replace()
    var buf: [1024]u8 = undefined;
    var fw = atomic.file.writer(io, &buf);
    try fw.interface.writeAll("key=value\n");
    try fw.flush();
    try atomic.replace(io);                        // or .replace = false + atomic.link(io) (fails if exists)
}

const st = try dir.statFile(io, "config.txt", .{});    // st.size, st.kind, st.mtime (Io.Timestamp), st.permissions
var it = dir.iterate();                                // needs .iterate = true on open
while (try it.next(io)) |entry| _ = .{ entry.name, entry.kind };
var walker = try dir.walk(gpa);                        // recursive; walkSelectively + enter() to prune
defer walker.deinit(io);                               // takes io (both walkers)
while (try walker.next(io)) |e| _ = e.path;

try dir.rename("a.txt", dir, "b.txt", io);             // NOTE: io is LAST for rename/renamePreserve/copyFile
try dir.copyFile("b.txt", dir, "sub/c.txt", io, .{});
try dir.deleteFile(io, "b.txt");
try cwd.deleteTree(io, "out");
_ = dir.openFile(io, "nope", .{}) catch |err| switch (err) {
    error.FileNotFound => {},
    else => |e| return e,
};
```

Other `Dir`: `access`, `createDir`, `createDirPathOpen`, `deleteDir`, `symLink`, `readLink`,
`realPathFileAlloc`, `setPermissions`, `updateFile`, `*Absolute` variants (`openFileAbsolute(io, path, opts)`).
Other `File`: `stat`, `length`, `setLength`, `sync`, `lock`/`unlock`, `isTty`,
`readPositional`/`writePositional`, `writeStreamingAll`, `createMemoryMap`.
Paths: `std.fs.path` (`join(gpa, &.{a, b})`, `basename`, `dirname`, `extension`, `resolve`); `std.fs`
holds only `path` and limits. Current dir path: `std.process.currentPathAlloc(io, gpa)`.
Executable path: `std.process.executablePathAlloc(io, gpa)`.

## Child processes (`std.process`)

```zig
// Run to completion and capture output.
const result = try std.process.run(gpa, io, .{ .argv = &.{ "git", "status" } }); // .cwd, .environ_map, .stdout_limit, .timeout
defer gpa.free(result.stdout);
defer gpa.free(result.stderr);
if (!result.term.eql(.success)) std.log.err("{f}", .{result.term}); // Term: .exited / .signal / .stopped / .unknown; .success = .{ .exited = 0 }

// Spawn with pipes.
var child = try std.process.spawn(io, .{ .argv = &.{"cat"}, .stdin = .pipe, .stdout = .pipe }); // .inherit/.ignore/.pipe/.close/.{ .file = f }
defer child.kill(io);                  // idempotent; no-op after wait
try child.stdin.?.writeStreamingAll(io, "ping");
child.stdin.?.close(io);
child.stdin = null;
var buf: [4096]u8 = undefined;
var r = child.stdout.?.reader(io, &buf);
const out = try r.interface.allocRemaining(gpa, .limited(1 << 20));
defer gpa.free(out);
const term = try child.wait(io);
```
Replace the current process: `std.process.replace(io, .{ .argv = argv })` (returns an error on failure).

## Time, clocks, sleep

```zig
const start: Io.Timestamp = .now(io, .awake);        // monotonic
try io.sleep(.fromMilliseconds(250), .awake);         // Io.Duration + Io.Clock
const elapsed: Io.Duration = start.untilNow(io, .awake);
std.log.info("took {f}", .{elapsed});                 // Duration has format(): "1.5s", "250ms"
const unix_s = Io.Clock.real.now(io).toSeconds();     // wall clock; also toMilliseconds/toNanoseconds
const deadline: Io.Clock.Timestamp = .fromNow(io, .{ .raw = .fromSeconds(1), .clock = .awake });
try deadline.wait(io);
```
Clocks: `.real` (wall), `.awake` (monotonic, excludes suspend), `.boot`, `.cpu_process`, `.cpu_thread`.
`Io.Duration.fromNanoseconds/fromMicroseconds/fromMilliseconds/fromSeconds`, `.toMilliseconds()` etc.
`Io.Timeout` = `.none | .{ .duration = Clock.Duration } | .{ .deadline = Clock.Timestamp }` (used by
`process.run`, `connect`, queues). Unit constants: `std.time.ns_per_ms` etc.; calendar math: `std.time.epoch`.

## Randomness

```zig
var bytes: [32]u8 = undefined;
io.random(&bytes);                 // CSPRNG, may keep state in process memory
try io.randomSecure(&bytes);       // always fresh OS entropy; error.EntropyUnavailable possible

const src: std.Random.IoSource = .{ .io = io };
const rng = src.interface();       // std.Random
const die = rng.intRangeAtMost(u8, 1, 6);

var seed: u64 = undefined;
io.random(std.mem.asBytes(&seed));
var prng: std.Random.DefaultPrng = .init(seed);   // fast, reproducible
const r = prng.random();
r.shuffle(u8, &items);
_ = r.float(f64);
```

## Concurrency: Future, Group, Mutex, Queue, Event, cancelation

```zig
fn work(io: Io, n: u32) Io.Cancelable!u32 {
    try io.sleep(.fromMilliseconds(1), .awake);
    return n * 2;
}

var a = io.async(work, .{ io, 1 });            // may run inline; always succeeds
defer _ = a.cancel(io) catch {};               // releases the task on early return
var b = io.async(work, .{ io, 2 });
defer _ = b.cancel(io) catch {};
const sum = try a.await(io) + try b.await(io); // await/cancel are idempotent

// Must really run in parallel (e.g. a producer feeding a queue you read)?
var f = try io.concurrent(work, .{ io, 3 });    // error.ConcurrencyUnavailable possible
defer _ = f.cancel(io) catch {};

// Many tasks sharing a lifetime:
var group: Io.Group = .init;
defer group.cancel(io);
for (items) |item| group.async(io, process, .{ io, item }); // fn must return Cancelable!void-coercible
try group.await(io);
```
- If the task returns a resource: `defer if (f.cancel(io)) |res| res.deinit() else |_| {};`
- Sync primitives (use these, not `std.Thread.*`): `Io.Mutex` (`.init`, `lock(io)` is cancelable,
  `lockUncancelable`, `unlock(io)`), `Io.Condition`, `Io.RwLock`, `Io.Semaphore`, `Io.Event`
  (`.unset`, `set(io)`, `wait(io)`, `isSet()`), `Io.Queue(T)` (`.init(&buf)`, `putOne(io, v)`,
  `getOne(io)`, `close(io)`; `error.Closed`), `Io.Select(U)`, `Io.Batch` (low-level operations).
  Lock-free `std.atomic.Value(T)` needs no Io.
- `error.Canceled` is in most Io error sets: propagate it. To ignore it you must
  `io.recancel()`; to make a region uncancelable use `io.swapCancelProtection(.blocked)`.
  Long CPU loops can poll `try io.checkCancel()`.
- Raw OS threads: `std.Thread.spawn(.{}, f, .{args})`, `join()`. Pools and sync primitives are
  `Io.Group`, `Io.Mutex`, `Io.Condition`, `Io.Event`, ... .

## Networking (`std.Io.net`)

```zig
const net = std.Io.net;
const addr: net.IpAddress = .{ .ip4 = .loopback(8080) };   // or try .parse("127.0.0.1", 8080)
var server = try addr.listen(io, .{ .reuse_address = true });
defer server.deinit(io);
const conn = try server.accept(io);                        // net.Stream
defer conn.close(io);
var wbuf: [1024]u8 = undefined;
var w = conn.writer(io, &wbuf);
try w.interface.writeAll("hello\n");
try w.interface.flush();

const stream = try addr.connect(io, .{ .mode = .stream });  // .timeout = ...
defer stream.close(io);
var rbuf: [1024]u8 = undefined;
var r = stream.reader(io, &rbuf);
const line = try r.interface.takeDelimiter('\n');
```
DNS: `net.HostName` (`.init("example.com")`, `connect`), `IpAddress.resolve(io, text, port)`.
UDP: `addr.bind(io, .{ .mode = .dgram })` -> `Socket.send/receive`. HTTP: `std.http.Client{ .allocator = gpa, .io = io }`.
