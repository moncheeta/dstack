# Zig style (langref "Style Guide" + std conventions)

Source of truth: `grep -n 'Style Guide' reference/langref-index.txt` -> read that range of
`reference/langref-master.txt`. Always finish with `zig fmt` (it also rewrites `packed` to
`bitpack` and `@intFromEnum` to `@backingInt`).

## Naming

| Thing | Case | Examples |
|---|---|---|
| Types, type aliases | TitleCase | `XmlParser`, `const Point = struct {...}` |
| Functions returning `type` | TitleCase | `fn ArrayList(comptime T: type) type`, `ShortList` |
| Other callables (functions, methods, fn-pointer consts) | camelCase | `readU32Be`, `functionName`, `const functionAlias = functionName;` |
| Variables, constants, params, fields | snake_case | `const_name`, `global_var`, `param_name`, `field_name` |
| Namespaces (structs with 0 fields, never instantiated) | snake_case | `const json = struct { ... };` |
| Files with top-level fields (file is a type) | TitleCase.zig | `TypeName.zig`, then `const TypeName = @This();` |
| Other files and all directories | snake_case | `file_name.zig`, `dir_name/` |
| Error names | TitleCase | `error.FileNotFound` |
| Enum fields / union tags | snake_case | `.read_only`, `.not_ok` |

- Acronyms are words: `XmlParser`, `readU32Be`, `HttpClient`, `xml_document` (not `XMLParser`).
- Established external names (`ENOENT`, C symbols) keep their spelling.
- Fully-qualified names should not stutter: `json.Value`, not `json.JsonValue`; `std.Io.File.Writer`,
  not `FileWriter` inside `File`.
- Avoid content-free words in type names: `Value`, `Data`, `Context`, `Manager`, `State`, and
  `utils`/`misc`/initials namespaces. Put helpers at the root of the module that needs them.
- No underscore prefixes (`_private`) to fake privacy; there are no private fields. Document
  invariants; use `@"..."` for keyword clashes.
- Verbose names at outer scopes, short names in small inner scopes. Concepts as single words
  composed together (std's `find`, `cut`, `Pos`, `Last`, `Scalar`: `findScalarLast`).

## Layout

- 4-space indent, braces on the same line, line length ~100.
- Lists longer than 2 items (args, struct literals, params, array literals): one per line with a
  trailing comma; `zig fmt` keeps that layout. Without the trailing comma it collapses to one line.
- `zig fmt` is the formatter; never hand-align. `zig fmt --check .` in CI; `// zig fmt: off/on` rarely.

## Doc comments

- `///` before a decl, `//!` at the top of a file/container for module docs.
- Omit what the name already says. Duplicating docs across similar functions is fine (helps tools).
- Use **assume** for invariants whose violation is unchecked illegal behavior, **assert** for
  invariants whose violation is safety-checked illegal behavior.
- State ownership/lifetime: "Caller owns the returned memory", "Invalidated by the next call to ...",
  "Asserts `buf.len >= n`".
- Doctests: `test functionName { ... }` documents usage of `functionName`.

## Idioms the std itself follows

- Container types: `pub const empty: Self = .{...}` / `pub const init` (value) / `pub fn init(...)`,
  `pub fn deinit(self: *Self, gpa: Allocator) void` ending with `self.* = undefined;`.
- Allocator and Io are explicit parameters (`gpa` for general purpose, `arena` for arenas, `io`).
- Options structs with defaults for >2 optional settings: `fn open(path: []const u8, options: OpenOptions)`,
  called as `open(p, .{ .mode = .read_write })`.
- Return small explicit error sets; name them `FooError`.
- Prefer `const` everywhere; `var` only when mutated (unused `var` is a compile error).
- Unused locals/params are errors: discard with `_ = x;` only when genuinely unused.
- Order in a file: imports may go at the bottom or top (std does both); keep `const std = @import("std");` first in new code.
