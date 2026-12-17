# The Zig language (master, 0.18.0-dev): idioms that matter

Grep `reference/langref-index.txt` for any topic, then read that line range of
`reference/langref-master.txt`. Everything below compiles on 0.18.0-dev.1399.

## Operator precedence is partial: parenthesize mixed operators

Only some operator pairs have a precedence; mixing any other pair is a parse error
(`ambiguous operator precedence with operators ... << ... | ...; use parentheses to disambiguate`).

```zig
const word = (hi << 16) | lo;            // shifts with & | ^
const low = (x >> 4) & 0xf;
const masked = a & (b >> 1);
const sum_shift = (a + b) << 1;          // shifts with + - (and +% etc.)
const shift_sum = a << (b + 1);
const twice = (a << 1) << 2;             // shift chains
const flags = (a | b) & mask;            // different bitwise ops
const n = opt orelse (default + 1);      // orelse/catch with arithmetic, compare, and/or
const same = (opt orelse b) == 1;
const ok = (maybe orelse false) and ready;
const v = res catch (b + 1);
const take = a or (b and c);             // and with or
const r = (i / w) % h;                   // % with * / %
const q = (i % w) * 3;
```
No parentheses needed: arithmetic `1 + 2 * 3 - 4 / 2`, `a * b / 2`, `a + b % 3`, comparisons after
arithmetic or bitwise (`a & m == 0`, `a + 1 == b`), `and`/`or` over comparisons (`x == y and y == z`),
a chain of one operator (`a & b & c`, `a ^ b ^ c`, `a or b or c`, `x orelse y orelse z`), prefix
operators (`~a & b`, `try f() orelse 1`). Full rules: langref "Precedence".

The error's note (`... this was evaluated as (... << ...) | ...`) shows the grouping that keeps an
existing expression's meaning; add exactly those parentheses. `a | b & c` groups as `(a | b) & c`
there, left to right, not as in C. Each run reports only the first such error in a file, and
`zig fmt`/`zig ast-check` stop at it too: fix and rerun.

## Result location semantics and decl literals

The type annotation flows into the initializer ("result type"), so write the type once, on the
left, and use anonymous literals / decl literals on the right:

```zig
const Config = struct {
    retries: u8,
    verbose: bool,

    pub const default: Config = .{ .retries = 3, .verbose = false };  // named default value
    pub fn init(retries: u8) Config {
        return .{ .retries = retries, .verbose = false };
    }
};

const a: Config = .default;               // decl literal: Config.default
const b: Config = .init(5);               // decl literal call: Config.init(5)
var list: std.ArrayList(u8) = .empty;     // std containers expose `.empty`
var arena: std.heap.ArenaAllocator = .init(gpa);
var mutex: std.Io.Mutex = .init;
const zeros: [16]u8 = @splat(0);
const s: S = .{ .x = @intCast(big) };     // casts take their target from the result type
return .{ .ptr = p, .len = n };           // return type is the result type
```

- Prefer `const x: T = .init(...)` over `const x = T.init(...)`. Decl literals also work as
  switch prong items, but not in `==` on enums (`e == .alias` fails with `no field named 'alias'`).
- Default field values only for fields whose default can never break an invariant; otherwise
  provide a named `pub const default` / `init` (langref "Faulty Default Field Values").
- Result locations write directly into the destination: `arr = .{ arr[1], arr[0] }` does NOT swap.
- `const v = .{ 1, 2 };` without a type makes an anonymous tuple; give a type when you mean a struct.

## Integers, floats, casts

- Casting builtins infer the destination: `@intCast`, `@truncate`, `@floatCast`, `@floatFromInt`,
  `@ptrCast`, `@alignCast`, `@bitCast`, `@enumFromInt`-replacement `@fromBackingInt`. Use `@as(T, x)`
  when no result type exists.
- Float -> int: `@trunc(f)`, `@round`, `@floor`, `@ceil` with an integer result type
  (`const i: u8 = @round(x);`).
- Small ints coerce to floats implicitly when exact (`u24 -> f32`, `u53 -> f64`).
- Enum/bitpack <-> int: `@backingInt(e)` and `@fromBackingInt(int)` (exact backing type; use
  `@intCast` inside if needed).
- `@bitCast` reinterprets the *logical* bits (endian-independent) of ints, floats, bools, enums,
  bitpack types and arrays/vectors of those; not extern structs. For memory type-punning use `@ptrCast` (e.g. `const p: *align(1) const u16 = @ptrCast(&bytes);`) or an extern union.
- Division: signed runtime `/` is not allowed; use `@divTrunc`, `@divFloor`, `@divCeil`, `@divExact`,
  `@rem`, `@mod`. Wrapping `+% -% *%`, saturating `+| -| *| <<|`, checked `@addWithOverflow` (tuple
  `.{ result, u1 }`) or `std.math.add(T, a, b)` (error.Overflow).
- `std.math.maxInt(T)`, `minInt`, `@min`, `@max` (variadic), `@abs` (returns unsigned), `std.math.clamp`.
- The zero-bit integer is `u0`; the void value is `{}`.

## Arrays, slices, pointers

- `[N]T` array, `[]T` slice, `*T` single, `[*]T` many, `*[N]T` pointer-to-array, `[:0]u8` sentinel
  slice, `[*:0]const u8` C string. Strings are `[]const u8`; literals are `*const [N:0]u8`.
- Fill: `const a: [N]T = @splat(v);`. Concatenation `++` (comptime).
- Slice by length: `buf[start..][0..len]` (yields `*[len]T` when len is comptime-known).
- A comptime-length slice can be dereferenced to an array or coerced to an array pointer.
- `for (a, b, 0..) |x, y, i|` iterates in lockstep (lengths must match); `for (&arr) |*p|` to mutate.
- Returning a pointer to a local (`return &x`) is a compile error.
- Vectors: `@Vector(4, f32)`, `@splat`, `@reduce(.Add, v)`, `@shuffle`, `@select`, `v.len`, `v1 ++ v2`
  (`@Vector(4, i32) ++ @Vector(4, i32)` is `@Vector(8, i32)`); coerce to an array to index with a
  runtime index. `@splat` to a scalar type returns the value (`const x: u32 = @splat(5);`).

## Control flow

- `if`/`while`/`for`/`switch` are expressions. Optionals: `if (opt) |v|`, `while (it.next()) |x|`,
  `opt orelse default`, `opt.?`. Error unions: `if (r) |v| ... else |err| switch (err) {...}`.
- Labeled blocks: `const x = blk: { ...; break :blk value; };`.
- Labeled `switch` with `continue :label next_value` for state machines and dispatch loops.
- `switch` on tagged unions captures payloads `|v|` / `|*v|` and the tag `|v, tag|` in every
  prong; `inline else => |v, tag|` generates one prong per field (comptime tag).
- Non-exhaustive enums `enum(u8) { a, b, _ }` with a `_ =>` prong.
- `defer` runs at scope exit; `errdefer` only when the scope exits with an error. `errdefer` has
  no capture: to act on the error, move the work into an inner function and `catch |err|` in a wrapper.

## Errors: design and handling

```zig
pub const ParseError = error{ InvalidChar, Overflow };
pub const LoadError = ParseError || std.mem.Allocator.Error || std.Io.File.OpenError;

fn parseDigit(c: u8) ParseError!u4 {
    return switch (c) {
        '0'...'9' => @intCast(c - '0'),
        else => error.InvalidChar,
    };
}

fn load(gpa: std.mem.Allocator, text: []const u8) LoadError![]u4 {
    const out = try gpa.alloc(u4, text.len);
    errdefer gpa.free(out);
    for (text, out) |c, *d| d.* = try parseDigit(c);
    return out;
}

const v = parseDigit(c) catch |err| switch (err) {
    error.InvalidChar => 0,
    error.Overflow => return err,        // or `else => |e| return e`
};
```
- Public/library functions: explicit, small error sets (documented, stable, needed for recursion and
  function pointers). Inferred `!T` is fine for private helpers and `main`.
- Merge with `||`; switch exhaustively; `else => |e| return e` narrows. Don't use `anyerror` in APIs.
- Errors are not exceptions: no payload. Return diagnostics through an out-parameter
  (`diag: *Diagnostics`) when callers need details.
- `catch unreachable` only when failure is truly impossible (asserts in safe modes).
- `std.Io.Writer.Error`/`Reader.Error` are just `WriteFailed`/`ReadFailed`; get the cause from the
  concrete writer's/reader's `.err`. Propagate `error.Canceled`.
- Test errors with `try std.testing.expectError(error.X, f())`.

## comptime and generics

```zig
fn Stack(comptime T: type) type {          // type-returning function: TitleCase
    return struct {
        items: std.ArrayList(T),

        const Self = @This();
        pub const empty: Self = .{ .items = .empty };

        pub fn deinit(self: *Self, gpa: std.mem.Allocator) void {
            self.items.deinit(gpa);
            self.* = undefined;
        }
        pub fn push(self: *Self, gpa: std.mem.Allocator, v: T) std.mem.Allocator.Error!void {
            try self.items.append(gpa, v);
        }
        pub fn pop(self: *Self) ?T {
            return self.items.pop();
        }
    };
}
var s: Stack(i32) = .empty;
```
- `comptime T: type` params for generics; `anytype` for duck typing (use sparingly; prefer concrete
  interfaces like `*std.Io.Writer`, `std.mem.Allocator`, `std.Random`).
- Type creation: `@Int(.unsigned, 10)`, `@Tuple(&.{ u8, bool })`, `@Struct(layout, BackingInt, names, types, attrs)`,
  `@Union`, `@Enum`, `@Pointer`, `@Fn`, `@EnumLiteral()`, `@Vector`. Use `&@splat(.{})` for default attributes.
- Reflection is struct-of-arrays: `const info = @typeInfo(T).@"struct";` then
  `info.field_names`, `info.field_types`, `info.field_attrs`, `info.decl_names`; enums have
  `field_names`/`field_values`; unions `field_names`/`field_types`/`tag_type`. There is no `.fields`.
  ```zig
  inline for (info.field_names, info.field_types) |name, FT| { _ = @field(value, name); _ = FT; }
  ```
- `@hasDecl` sees only `pub` decls. Also: `@hasField`, `@field(x, "name")`, `@FieldType(T, "f")`,
  `@typeName`, `@TypeOf`, `@This()`, `std.meta.Tag(U)`, `std.meta.activeTag(u)`, `std.meta.fieldIndex`,
  `std.meta.stringToEnum`, `std.meta.ArgsTuple`. Field lists come from `@typeInfo` directly.
- `inline for`/`inline while`/`inline else` unroll at comptime; use only when needed for
  comptime-known values or proven speed. `@setEvalBranchQuota(n)` for heavy comptime loops.
- `comptime { ... }` blocks for static assertions: `comptime std.debug.assert(@sizeOf(T) == 8);`.

## Containers and layout

- `struct` (no layout guarantee), `extern struct` (C ABI), `bitpack struct(uN)` (bit-exact; give
  the backing int when it crosses ABI/extern boundaries; no pointers inside bitpack types).
  `packed` is a reserved word, not a usable identifier.
- `union(enum)` tagged unions; `bitpack union(uN)` fields must all have the same bit size.
- Reflection: `@typeInfo(T).@"struct".layout` is `.auto`, `.@"extern"` or `.@"bitpack"` (`std.lang.Type.ContainerLayout`;
  `bitpack` is a keyword, so quote it; `.bitpack` is a parse error).
  ```zig
  fn isBitpack(comptime T: type) bool {
      return switch (@typeInfo(T)) {
          .@"struct" => |s| s.layout == .@"bitpack",
          else => false,
      };
  }
  ```
- Enums used in extern/export contexts need an explicit tag type `enum(c_int)`.
- `opaque {}` for C handles; `*Opaque` pointers.
- Files are structs: a file with top-level fields is a type (`TitleCase.zig`, `const Self = @This();`).
- Methods are just namespaced functions; `self: *T` to mutate, `self: T` / `*const T` to read.
- `@fieldParentPtr("field", ptr)` recovers the parent from an embedded field (intrusive lists, interfaces).

## Program-level declarations (root file)

```zig
pub const std_options: std.Options = .{
    .log_level = .info,
    .logFn = myLogFn,                  // fn (comptime std.log.Level, comptime @EnumLiteral(), comptime []const u8, anytype) void
};
pub const panic = std.debug.FullPanic(myPanic);   // fn (msg: []const u8, first_trace_addr: ?usize) noreturn
```
`@import("builtin")`: `builtin.mode` (`.debug/.safe/.fast/.small`, `std.lang.Optimize`),
`builtin.target.os.tag`, `builtin.target.cpu.arch`, `builtin.is_test`, `builtin.single_threaded`,
`builtin.link_libc`, `builtin.target.abi`, `builtin.target.ofmt`.
Language types live in `std.lang` (`std.lang.Endian`, `std.lang.Type`, `std.lang.Optimize`,
`std.lang.CallingConvention`).

## Inline assembly

Clobbers are a struct: `: .{ .rcx = true, .r11 = true, .memory = true }`. Output `[ret] "={rax}" (-> usize)`.
