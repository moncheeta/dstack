# Formatting, strings and parsing (Zig master, 0.18.0-dev)

## Where formatting happens

| Goal | Call |
|---|---|
| To any writer | `try w.print(fmt, args)` (`w: *std.Io.Writer`) |
| Allocate a string | `try gpa.print(fmt, args)` -> `[]u8` (`gpa.printSentinel(fmt, args, 0)` for `[:0]u8`) |
| Into a fixed buffer | `try std.mem.print(&buf, fmt, args)` -> slice of buf (`error.NoSpaceLeft`) |
| Append to a byte list | `try list.print(gpa, fmt, args)` (`std.ArrayList(u8)`) |
| Comptime string | `std.fmt.comptimePrint(fmt, args)` |
| Count bytes | `std.fmt.count(fmt, args)` |
| Debug output | `std.debug.print(fmt, args)` (stderr, unbuffered) |
| Logging | `std.log.info/warn/err/debug(fmt, args)`, `const log = std.log.scoped(.my_module);` |

The format string must be comptime-known; argument tuple `.{}`; unused or missing args are
compile errors.

## Placeholder syntax `{[arg][specifier]:[fill][alignment][width].[precision]}`

| Spec | Meaning |
|---|---|
| `{}` | default formatting for ints, floats, bools, enums (`.name`), errors, structs/unions (field dump) |
| `{d}` | decimal number (ints, floats, enums -> backing int) |
| `{s}` | string: `[]const u8`, `*const [N]u8`, `[*:0]const u8` |
| `{t}` | tag name of enum / tagged union, error name (preferred over `@tagName` in format args) |
| `{f}` | call the value's `format` method (REQUIRED to invoke custom formatting) |
| `{any}` | default formatting for anything (slices of non-u8, nested types) |
| `{x}` `{X}` | hex for ints, floats, or byte slices/arrays (`{x}` on `&digest` -> hex string) |
| `{b}` `{o}` | binary / octal |
| `{e}` | float scientific |
| `{c}` | byte as ASCII char; `{u}` u21 codepoint as UTF-8 |
| `{?}` / `{?d}` / `{?s}` | optional: payload or `null` |
| `{!}` / `{!d}` | error union: payload or error |
| `{*}` | pointer address |
| `{B}` `{Bi}` | byte size, SI (2.048kB) / IEC (2KiB) |
| `{q}` | double-quoted escaped string; `{qf}` quoted output of `format` |
| `{b64}` | base64 of bytes |
| `{d:>5}` `{d:0>8}` `{s:<10}` `{d:^7}` | width / fill / alignment |
| `{d:.2}` | float precision |
| `{[name]s}` with `.{ .name = x }`; `{0}` `{1}` positional; `{{` `}}` literal braces |

Slices other than u8 need `{any}`; printing a `[]const u8` with `{}` is a compile error
("cannot format slice without a specifier").

## Custom format methods

```zig
const Point = struct {
    x: i32,
    y: i32,

    pub fn format(p: Point, w: *std.Io.Writer) std.Io.Writer.Error!void {
        try w.print("({d}, {d})", .{ p.x, p.y });
    }
};
// use: try w.print("{f}", .{p});   std.testing.expectFmt("(1, 2)", "{f}", .{p})
```
- Exactly this signature: `(self, *std.Io.Writer) std.Io.Writer.Error!void`. A `format` with any
  other signature is silently ignored, and `{}` dumps the fields.
- `{f}` is required to call it; `{}` on a struct prints its fields even if it has `format`.
- Alternate formats: add `pub fn formatHex(p: Point, w: *std.Io.Writer) ...` and print with
  `std.fmt.alt(p, .formatHex)`; or wrap data with `std.fmt.Alt(Data, func)`.
- Number-like types can implement `formatNumber(self, w, options: std.fmt.Number)` to support `{d}`/`{x}`.
- `std.Io.Duration` has `format` (`{f}` -> "1.5s").

## std.mem string helpers (names use "find", "cut")

```zig
const k, const v = std.mem.cutScalar(u8, "key=value", '=').?;   // split at first '='
_ = std.mem.cut(u8, hay, "::");          // ?struct { before, after }; cutLast, cutScalarLast
_ = std.mem.cutPrefix(u8, s, "--");      // ?[]const u8 without the prefix; cutSuffix
_ = std.mem.findScalar(u8, s, '=');      // ?usize; findScalarLast, findScalarSentinel
_ = std.mem.find(u8, s, "needle");       // ?usize; findLast, findPos, findAny
_ = std.mem.eql(u8, a, b);
_ = std.mem.startsWith(u8, s, "pre");    // endsWith
_ = std.mem.trim(u8, s, " \t\r\n");      // trimStart, trimEnd
var it = std.mem.splitScalar(u8, "a,b,,c", ',');   // yields empty fields; splitSequence, splitAny
var tok = std.mem.tokenizeScalar(u8, "  a  b ", ' '); // skips empty; tokenizeAny, tokenizeSequence
while (it.next()) |part| _ = part;
_ = std.mem.count(u8, s, "ab");
_ = std.mem.replaceOwned(u8, gpa, s, "a", "b");
_ = std.mem.span(c_string_ptr);          // [*:0]const u8 -> [:0]const u8
_ = std.mem.sliceTo(&buf, 0);
_ = std.mem.asBytes(&value);             // *[N]u8 view; bytesAsValue, bytesToValue, sliceAsBytes
std.mem.sort(u8, &array, {}, std.sort.asc(u8));   // also std.sort.pdq, std.sort.block
_ = std.mem.readInt(u32, bytes[0..4], .little);   // writeInt
_ = std.mem.concat(gpa, u8, &.{ a, b });  // join(gpa, ", ", parts)
```
ASCII: `std.ascii.toLower`, `isDigit`, `eqlIgnoreCase`, `findIgnoreCase`.
UTF-8: `std.unicode.Utf8View.init(s)` -> `.iterator()` -> `nextCodepoint()`, `utf8Decode`, `utf8Encode`;
UTF-16 into a list: `utf16LeToUtf8ArrayList(gpa, &list, s)` (`std.ArrayList(u8)`).

## Parsing

```zig
const n = try std.fmt.parseInt(u32, "42", 10);     // base 0 = auto-detect 0x/0o/0b; error.InvalidCharacter / .Overflow
const u = try std.fmt.parseUnsigned(u8, "ff", 16);
const f = try std.fmt.parseFloat(f64, "1.5");
const e = std.meta.stringToEnum(Mode, "fast") orelse return error.BadMode;
const bytes = try std.fmt.hexToBytes(&out_buf, "deadbeef");
const hex = std.fmt.bytesToHex(digest, .lower);    // [N*2]u8
```
JSON: `std.json.parseFromSlice(T, gpa, text, .{})` -> `Parsed(T)` (`.value`, `deinit()`),
`parseFromSliceLeaky` with an arena, `std.json.Scanner` (+ `Scanner.Diagnostics` for line/column), `std.json.Value` for dynamic (`.array` is an unmanaged
`std.ArrayList(Value)`: `append(gpa, v)`); write with
`std.json.Stringify.value(v, .{ .whitespace = .indent_2 }, w)` / `Stringify.valueAlloc(gpa, v, .{})`
or `{f}` with `std.json.fmt(v, .{})`. ZON: `@import("x.zon")` at comptime, or
`std.zon.parse.fromSlice(T, .{ .gpa = gpa, .arena = arena, .source = src, .diagnostics = &diag })`
(see `zigdoc std.zon.parse`).
