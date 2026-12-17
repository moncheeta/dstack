# Testing in Zig master (0.18.0-dev)

```zig
const std = @import("std");
const testing = std.testing;

test "descriptive name" {
    const gpa = testing.allocator;        // leak-checked; a leak fails the test
    const io = testing.io;                // Io for tests (files, sleep, async, ...)
    var list: std.ArrayList(u8) = .empty;
    defer list.deinit(gpa);
    try list.appendSlice(gpa, "ab");
    try testing.expectEqualStrings("ab", list.items);
    _ = io;
}

test add { // doctest: named after a decl, shown in docs
    try testing.expectEqual(5, add(2, 3)); // expected first; actual coerced to its type
}
```

- Run: `zig test file.zig` (`--test-filter name`, `-lc`, `-O safe`), or `zig build test`
  (`--summary all`, `--test-timeout 1s`). `zig build` has no built-in test filter: `-Dtest-filter=...`
  works only if build.zig declares that option and passes it to `addTest(.{ .filters = ... })` (build.md).
- A test fails by returning an error; `return error.SkipZigTest;` skips.
- Assertions: `expect(bool)`, `expectEqual(expected, actual)`, `expectEqualStrings`,
  `expectEqualSlices(T, a, b)`, `expectEqualDeep` (follows slices/pointers), `expectError(error.X, expr)`,
  `expectApproxEqAbs/Rel`, `expectFmt("text", "{f}", .{v})`, `expectStringStartsWith/EndsWith`,
  `expectEqualSentinel`.
- Files: `var tmp = testing.tmpDir(.{}); defer tmp.cleanup();` then use `tmp.dir` with `testing.io`.
- Allocation failure: `try testing.checkAllAllocationFailures(testing.allocator, func, .{extra_args})`
  where `func(gpa, extra...) !void` (re-runs failing each allocation in turn; catches errdefer bugs).
  Single point: `var fa: testing.FailingAllocator = .init(testing.allocator, .{ .fail_index = 0 });`.
- Discover tests in other files: tests are only collected from files reachable from the root that
  are actually referenced. Add `test { _ = @import("other.zig"); }` or
  `test { std.testing.refAllDecls(@This()); }` in the root.
- `@import("builtin").is_test` is true in test builds. `std.testing.io`/`allocator` are compile
  errors outside tests.
- Fuzzing: `test "fuzz" { try testing.fuzz({}, testOne, .{}); }` with
  `fn testOne(ctx: void, smith: *testing.Smith) !void` (see the `zig init` template); run
  `zig build test --fuzz`.
- Expect output of a run step in build.zig: `run.expectStdOutEqual("...")`, `run.expectExitCode(0)`.
- Debug printing inside tests: `std.debug.print` (stderr). Logs at `.warn`+ are shown;
  `testing.log_level = .debug;` to see more.
