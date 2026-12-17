# Allocators and containers (Zig master, 0.18.0-dev)

There is no global allocator. Anything that allocates takes `gpa: std.mem.Allocator` (or an
`arena`) as a parameter; containers do not store it. Document ownership ("caller owns returned
memory") and pair every allocation with `defer`/`errdefer` cleanup right after it.

## Choosing an allocator

| Situation | Use |
|---|---|
| Application code | `init.gpa` from `main(init: std.process.Init)` (SafeAllocator in debug/safe, leak report at exit; `c_allocator` with libc or `smp_allocator` in fast/small) |
| Lives until exit / CLI one-shot | `init.arena.allocator()` (thread-safe; never free individually) |
| Per-request / per-frame scratch | `var arena: std.heap.ArenaAllocator = .init(gpa); defer arena.deinit();` then `arena.allocator()`; `_ = arena.reset(.retain_capacity);` between cycles |
| Libraries | accept `std.mem.Allocator`, never pick one |
| Bounded size known up front | `var fba: std.heap.FixedBufferAllocator = .init(&buf); fba.allocator()` |
| Small-buffer optimization | `var bfa: std.heap.BufferFirstAllocator = .init(&stack_buf, gpa); bfa.allocator()` |
| Tests | `std.testing.allocator` (fails test on leak), `std.testing.FailingAllocator`, `std.testing.checkAllAllocationFailures` |
| Many objects of one type | `std.heap.MemoryPool(T)`: `.empty`, `create(gpa)`, `destroy(ptr)`, `deinit(gpa)` |
| Manual GPA without juicy main | `var safe: std.heap.SafeAllocator = .init(std.heap.page_allocator, .{}); defer _ = safe.deinit(); const gpa = safe.allocator();` (`deinit` returns leak count) |
| Raw | `std.heap.page_allocator`, `std.heap.c_allocator` (needs libc), `std.heap.smp_allocator` |

Allocator API: `alloc(T, n)`, `free(slice)`, `create(T)`, `destroy(ptr)`, `dupe(T, slice)`,
`dupeSentinel`, `realloc`, `resize`, `remap`, `alignedAlloc(T, .of(T)/alignment, n)`,
`allocSentinel(T, n, 0)`, `print(fmt, args) ![]u8` (allocating format), `printSentinel`.

```zig
fn concat(gpa: std.mem.Allocator, a: []const u8, b: []const u8) ![]u8 { // caller owns result
    const out = try gpa.alloc(u8, a.len + b.len);
    @memcpy(out[0..a.len], a);
    @memcpy(out[a.len..], b);
    return out;
}

fn load(gpa: std.mem.Allocator) !*Thing {
    const thing = try gpa.create(Thing);
    errdefer gpa.destroy(thing);        // only runs if a later step fails
    thing.* = try Thing.init(gpa);
    return thing;
}
```

## ArrayList (unmanaged; the only flavor you should write)

```zig
var list: std.ArrayList(u32) = .empty;
defer list.deinit(gpa);
try list.append(gpa, 1);
try list.appendSlice(gpa, &.{ 2, 3 });
try list.ensureUnusedCapacity(gpa, 10);
list.appendAssumeCapacity(4);
const last = list.last();            // ?T
const popped = list.pop();           // ?T
for (list.items) |x| _ = x;          // .items is the live slice; invalidated by growth
_ = list.orderedRemove(0);
_ = list.swapRemove(0);
try list.insert(gpa, 0, 9);
list.clearRetainingCapacity();
const owned = try list.toOwnedSlice(gpa); // list becomes empty; caller frees owned

var text: std.ArrayList(u8) = .empty;     // string builder
defer text.deinit(gpa);
try text.print(gpa, "{d}-{s}", .{ 7, "x" });

var buffer: [8]u32 = undefined;           // fixed capacity, no allocator
var bounded: std.ArrayList(u32) = .initBuffer(&buffer);
try bounded.appendBounded(1);             // error.OutOfMemory when full
```
`std.ArrayList(T)` is unmanaged: it never stores an allocator. Custom alignment:
`std.array_list.Aligned(T, .of(U))`. To write into a list through a `*Io.Writer`, use
`std.Io.Writer.Allocating` (`.fromArrayList(gpa, &list)` / `.toArrayList()`).

## Hash maps

```zig
var map: std.AutoHashMapUnmanaged(u32, []const u8) = .empty;
defer map.deinit(gpa);
try map.put(gpa, 1, "one");
const gop = try map.getOrPut(gpa, 2);
if (!gop.found_existing) gop.value_ptr.* = "two";
_ = map.get(2);                       // ?V
_ = map.contains(1);
_ = map.remove(1);
var it = map.iterator();
while (it.next()) |e| _ = .{ e.key_ptr.*, e.value_ptr.* };

var by_name: std.StringHashMapUnmanaged(u32) = .empty;  // keys NOT copied: dupe them if needed
var set: std.AutoHashMapUnmanaged(u8, void) = .empty;   // set: value type void, put(gpa, k, {})

var ordered: std.array_hash_map.Auto(u32, u32) = .empty; // insertion-ordered, keys()/values() slices
defer ordered.deinit(gpa);
try ordered.put(gpa, 5, 50);
for (ordered.keys(), ordered.values()) |k, v| _ = .{ k, v };
```
Ordered maps: `std.array_hash_map.Auto`, `.String`, `.Custom` (unmanaged). Hash maps: the
`...Unmanaged` + `.empty` form (managed `std.AutoHashMap(K, V).init(gpa)` exists; don't write it).
Comptime string tables: `std.StaticStringMap(V).initComptime(.{ .{ "a", 1 } })`.

## Other containers

- `std.Deque(T)`: `.empty`, `pushBack(gpa, x)`, `pushFront`, `popFront()`, `popBack()`, `front()`, `deinit(gpa)`.
- `std.PriorityQueue(T, Context, lessThanFn)`: `.empty`, `push(gpa, x)`, `pop()`, `peek()`, `deinit(gpa)`
  (`fn lessThan(ctx: void, a: T, b: T) std.math.Order`). `std.PriorityDequeue`: `popMin`/`popMax`.
- `std.MultiArrayList(S)` (struct-of-arrays): `.empty`, `append(gpa, s)`, `items(.field)`, `slice()`, `deinit(gpa)`.
- `std.SinglyLinkedList` / `std.DoublyLinkedList`: intrusive; embed `node: std.DoublyLinkedList.Node`
  in your struct and use `@fieldParentPtr("node", node_ptr)`. `popLast` (not `pop`).
- Bit sets: `std.bit_set.Integer(n)`, `.Array(T, n)`, `.Static(n)` (`.empty` / `.full`),
  `std.bit_set.Dynamic` (unmanaged). Enum keyed: `std.EnumArray`, `std.EnumMap`, `std.EnumSet` (`.empty`/`.full`).
- `std.BufMap`/`std.BufSet` (owning string maps), `std.Treap`, `std.BitStack` (unmanaged: `std.BitStack.Unmanaged`).
- `std.MultiArrayList` has the same `lockPointers`/`unlockPointers` debug lock as ArrayList.

Pointers into containers (`list.items`, `value_ptr`) are invalidated by any operation that may
grow/rehash. ArrayList has a debug pointer-stability lock (`lockPointers`/`unlockPointers`).

## Interfaces you implement

`std.mem.Allocator` (ptr + vtable: `alloc`, `resize`, `remap`, `free`), `std.Io.Writer`
(vtable `drain`, optional `sendFile`, `flush`, `rebase`, plus a buffer), `std.Io.Reader`
(vtable `stream`, `discard`, `readVec`, `rebase`), `std.Random` (`std.Random.init(ptr, fillFn)`).
The common pattern: concrete struct holding an `interface: Interface` field; the vtable functions
recover the outer struct with `@fieldParentPtr("interface", iface_ptr)`.
