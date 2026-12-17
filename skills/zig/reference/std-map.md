# std-map: topic -> source file -> key names (Zig 0.18.0-dev.1399)

Paths are relative to the std directory (`zig env` shows `std_dir`; often `/usr/lib/zig/std`).
Get exact signatures with `bin/zigdoc <dotted.name>`; search names with `bin/zigdoc -s <regex>`.

A file named `TitleCase.zig` is itself a struct type (e.g. `Io/Dir.zig` is `std.Io.Dir`).

## I/O core
| Topic | File | Key names |
|---|---|---|
| Io interface, clocks, sleep, futures, sync | `Io.zig` | `Io`, `Io.Clock` (`.real/.awake/.boot`), `Io.Timestamp`, `Io.Duration`, `Io.Timeout`, `Io.Clock.Timestamp`, `io.sleep`, `io.async`, `io.concurrent`, `Io.Future`, `Io.Group`, `Io.Select`, `Io.Batch`, `Io.Mutex`, `Io.Condition`, `Io.Event`, `Io.Queue`, `io.random`, `io.randomSecure`, `io.checkCancel`, `io.recancel`, `io.swapCancelProtection`, `Io.Cancelable`, `Io.Limit`, `io.lockStderr`, `Io.failing` |
| Io implementations | `Io/Threaded.zig` (default), `Io/Uring.zig`, `Io/Kqueue.zig`, `Io/Dispatch.zig`, `Io/fiber.zig` | `Io.Threaded.init(gpa, .{})`, `.init_single_threaded`, `.io()`, `.deinit()` |
| Other sync | `Io/RwLock.zig`, `Io/Semaphore.zig` | `Io.RwLock`, `Io.Semaphore` |
| Writer interface | `Io/Writer.zig` | `Writer.print`, `writeAll`, `writeByte`, `flush`, `Writer.fixed`, `Writer.Allocating`, `Writer.Discarding`, `sendFileAll`, `printValue` (format spec docs above `print`) |
| Reader interface | `Io/Reader.zig`, `Io/Reader/Limited.zig` | `Reader.fixed`, `takeDelimiter`, `takeDelimiterExclusive`, `take`, `takeByte`, `takeInt`, `peek`, `toss`, `allocRemaining`, `readSliceAll`, `stream`, `limited` |
| Terminal colors | `Io/Terminal.zig` | `Io.Terminal`, `Terminal.Mode`, `Terminal.Style` |

## Files, dirs, stdio
| Topic | File | Key names |
|---|---|---|
| Directories, file-system ops | `Io/Dir.zig` | `Dir.cwd()`, `openDir`, `openFile`, `createFile`, `createFileAtomic`, `readFile`, `readFileAlloc`, `writeFile`, `createDir`, `createDirPath`, `createDirPathOpen`, `deleteFile`, `deleteDir`, `deleteTree`, `rename` (io last), `copyFile` (io last), `updateFile`, `statFile`, `access`, `iterate`, `walk`/`walkSelectively` (`deinit(io)`), `symLink`, `readLink`, `realPathFileAlloc`, `*Absolute` |
| Files, stdio | `Io/File.zig` | `File.stdout()/stderr()/stdin()`, `close`, `stat`, `length`, `setLength`, `writer`, `reader`, `writerStreaming`, `readerStreaming`, `writeStreamingAll`, `readPositional`, `writePositionalAll`, `lock`, `isTty`, `Permissions`, `Kind`, `Stat` |
| Buffered file writer/reader | `Io/File/Writer.zig`, `Io/File/Reader.zig` | `File.Writer.init`, `.interface`, `.flush`, `.err`, `seekTo`; `File.Reader.init`, `.interface`, `getSize`, `seekTo`, `.err` |
| Atomic files | `Io/File/Atomic.zig` | `File.Atomic`, `replace`, `link`, `deinit` |
| Memory-mapped / multi-pipe read | `Io/File/MemoryMap.zig`, `Io/File/MultiReader.zig` | `File.createMemoryMap`, `File.MultiReader` |
| Paths | `fs/path.zig` (`fs.zig` only re-exports path + limits) | `std.fs.path.join`, `basename`, `dirname`, `extension`, `stem`, `resolve`, `relative`, `isAbsolute`, `sep` |

## Processes, args, environment
| Topic | File | Key names |
|---|---|---|
| main / Init, spawn, run, exit | `process.zig` | `process.Init` (`gpa`, `io`, `arena`, `minimal`, `environ_map`, `preopens`), `Init.Minimal`, `spawn`, `run`, `replace`, `exit`, `fatal`, `cleanExit`, `currentPath(Alloc)`, `setCurrentDir`, `executablePath(Alloc)`, `getUserInfo`, `totalSystemMemory`, `lockMemory` |
| Child process | `process/Child.zig` | `Child` (`stdin/stdout/stderr: ?File`), `wait`, `kill`, `Term` (`eql(.success)`, `{f}`) |
| Args | `process/Args.zig` | `Args.iterate`, `iterateAllocator`, `toSlice(arena)`, `Iterator.next/skip` |
| Environment | `process/Environ.zig` | `Environ`, `Environ.Map` (`get`, `put`, `contains`, `keys`, `values`), `createMap`, `getPosix`, `getAlloc` |
| Program entry, gpa selection | `start.zig` | `callMain` (shows how Init is built) |

## Networking
| Topic | File | Key names |
|---|---|---|
| TCP/UDP/Unix sockets | `Io/net.zig` | `net.IpAddress` (`.parse`, `.resolve`, `.listen`, `.connect`, `.bind`), `Ip4Address.loopback`, `Server.accept`, `Stream` (`reader`, `writer`, `close`), `Socket` (`send`, `receive`), `UnixAddress` |
| DNS / hostnames | `Io/net/HostName.zig` | `HostName.init`, `connect`, `lookup`, `fromUri` |
| HTTP | `http/Client.zig`, `http/Server.zig`, `http.zig` | `http.Client{ .allocator, .io }`, `request`, `fetch`; `http.Server` |
| URI | `Uri.zig` | `Uri.parse` |
| TLS | `crypto/tls/Client.zig` | `crypto.tls.Client` |

## Concurrency (beyond Io)
| Topic | File | Key names |
|---|---|---|
| OS threads | `Thread.zig` | `Thread.spawn(.{}, f, args)`, `join`, `detach`, `getCpuCount`, `sleep`-free (use `io.sleep`) |
| Atomics | `atomic.zig` | `atomic.Value(T)` (`.init`, `load`, `store`, `fetchAdd`, `cmpxchgWeak`) |
| Progress bars | `Progress.zig` | `std.Progress.start`, `Node` |

## Memory and allocators
| Topic | File | Key names |
|---|---|---|
| Allocator interface | `mem/Allocator.zig` | `Allocator.alloc/free/create/destroy/dupe/dupeSentinel/realloc/resize/remap/print/printSentinel`, `Allocator.Error`, `Allocator.failing` |
| Allocators | `heap.zig`, `heap/*.zig` | `heap.page_allocator`, `c_allocator`, `smp_allocator`, `SafeAllocator`, `ArenaAllocator`, `FixedBufferAllocator`, `BufferFirstAllocator`, `MemoryPool`, `memory_pool` |
| Byte/slice utilities | `mem.zig` | `mem.eql`, `find*`, `cut*`, `split*`, `tokenize*`, `trim*`, `startsWith`, `endsWith`, `span`, `sliceTo`, `concat`, `join`, `replaceOwned`, `count`, `readInt`, `writeInt`, `asBytes`, `bytesAsSlice`, `sort`, `print`, `Alignment` |

## Containers
| Topic | File | Key names |
|---|---|---|
| ArrayList | `array_list.zig` (+ `std.zig` alias) | `std.ArrayList(T)` (= `array_list.Aligned(T, null)`), `.empty`, `initCapacity`, `initBuffer`, `append`, `appendSlice`, `appendBounded`, `print`, `pop`, `last`, `toOwnedSlice`, `deinit`, `lockPointers` |
| Hash maps | `hash_map.zig` | `AutoHashMapUnmanaged`, `StringHashMapUnmanaged`, `HashMapUnmanaged`, `getOrPut`, `put`, `get`, `fetchRemove`, `iterator` |
| Ordered (array) hash maps | `array_hash_map.zig` | `array_hash_map.Auto`, `.String`, `.Custom`, `keys()`, `values()` |
| Deque | `deque.zig` | `std.Deque(T)` `.empty`, `pushBack/pushFront/popBack/popFront/front/back` |
| Priority queues | `priority_queue.zig`, `priority_dequeue.zig` | `PriorityQueue(T, Ctx, lessThan)` `.empty`, `push`, `pop`, `peek`; `PriorityDequeue` `popMin/popMax` |
| Struct-of-arrays | `multi_array_list.zig` | `MultiArrayList(T)` `.empty`, `append`, `items(.field)`, `slice()`, `lockPointers` |
| Linked lists | `SinglyLinkedList.zig`, `DoublyLinkedList.zig` | intrusive `Node`, `prepend`, `append`, `popFirst`, `popLast` |
| Bit sets, enum maps | `bit_set.zig`, `enums.zig` | `bit_set.Integer`, `Array`, `Static`, `Dynamic`; `EnumArray`, `EnumMap`, `EnumSet` |
| Static string map | `static_string_map.zig` | `StaticStringMap(V).initComptime(.{...})`, `get` |
| Others | `buf_map.zig`, `buf_set.zig`, `treap.zig`, `BitStack.zig` | `BufMap`, `BufSet`, `Treap`, `BitStack` |

## Strings, formatting, parsing, data formats
| Topic | File | Key names |
|---|---|---|
| Formatting, parsing numbers | `fmt.zig` | `fmt.parseInt`, `parseUnsigned`, `parseFloat`, `comptimePrint`, `count`, `alt`, `Alt`, `bytesToHex`, `hexToBytes`, `Options`, `Number`; allocating/buffer printing is `Allocator.print` / `mem.print` |
| ASCII / Unicode | `ascii.zig`, `unicode.zig` | `ascii.toLower`, `isDigit`, `eqlIgnoreCase`, `findIgnoreCase`; `unicode.Utf8View`, `utf8Decode`, `utf8Encode`, `utf8ToUtf16LeAlloc` |
| JSON | `json.zig`, `json/static.zig`, `json/Stringify.zig`, `json/dynamic.zig`, `json/Scanner.zig` | `json.parseFromSlice`, `parseFromSliceLeaky`, `Parsed`, `Value` (`.array` unmanaged), `Stringify.value`, `Stringify.valueAlloc`, `json.fmt`, `Scanner`, `Scanner.Diagnostics` |
| ZON | `zon.zig`, `zon/parse.zig`, `zon/Serializer.zig` | `zon.parse.fromSlice(T, .{ .gpa, .arena, .source, .diagnostics })`, `updateFromSlice`, `zon.stringify` |
| Base64 | `base64.zig` | `base64.standard.Encoder.encode(dest, src)`, `.Encoder.calcSize(n)`, `.Decoder.decode`, `url_safe` (field values; look up types `base64.Base64Encoder`/`Base64Decoder`) |
| Logging | `log.zig` | `log.info/warn/err/debug`, `log.scoped(.x)`, `Level`, `defaultLog`; options via `std_options` |
| Debug | `debug.zig` | `debug.print`, `assert`, `panic`, `FullPanic`, `dumpCurrentStackTrace`, `captureCurrentStackTrace`, `SafetyLock` |
| Math | `math.zig`, `math/` | `math.maxInt`, `minInt`, `add`, `mul`, `clamp`, `order`, `Order`, `pow`, `sqrt`, `log2_int`, `big.int` (`Mutable.gcd(gpa, x, y)`) |
| Sorting / searching | `sort.zig`, `sort/pdq.zig`, `sort/block.zig` | `mem.sort`, `sort.pdq`, `sort.block`, `sort.insertion`, `sort.asc/desc`, `binarySearch`, `lowerBound`, `partitionPoint` |
| Time constants, calendar | `time.zig`, `time/epoch.zig` | `time.ns_per_ms`, `s_per_day`, `epoch.EpochSeconds` (clocks live in `Io`) |
| Randomness | `Random.zig`, `Random/*.zig` | `Random` interface, `Random.IoSource`, `DefaultPrng` (Xoshiro256), `DefaultCsprng` (ChaCha), `intRangeAtMost`, `float`, `shuffle`, `uintLessThan` |
| Hashing (non-crypto) | `hash.zig`, `hash/*.zig` | `hash.Wyhash`, `Crc32`, `crc`, `Fnv1a_64`, `XxHash64`, `autoHash` |
| Crypto | `crypto.zig`, `crypto/*.zig` | `crypto.hash.sha2.Sha256` (`hash`, `init/update/final`), `hash.Blake3`, `auth.hmac`, `aead.aes_gcm`, `aead.chacha_poly`, `sign.Ed25519`, `dh.X25519`, `pwhash.argon2`, `kdf.hkdf`, `timing_safe.eql`, `tls`, `Certificate` |
| Compression | `compress.zig`, `compress/flate.zig`, `compress/flate/Compress.zig`, `compress/flate/Decompress.zig`, `compress/zstd.zig`, `compress/xz.zig`, `compress/lzma.zig` | `flate.Compress.init(w, &buf, .gzip/.zlib/.raw, .default)`, `.writer`, `finish()`; `flate.Decompress.init(r, .gzip, &buf)`, `.reader`; `zstd.Decompress`; `flate.max_window_len` |
| Archives | `tar.zig`, `zip.zig` | `tar.extract`, `tar.Iterator`, `zip.extract` |

## Language support, targets, OS
| Topic | File | Key names |
|---|---|---|
| Language types | `lang.zig` | `lang.Type` (struct-of-arrays reflection), `Optimize`, `Endian`, `Signedness`, `CallingConvention`, `AtomicOrder`, `SourceLocation`, `StackTrace` |
| Reflection helpers | `meta.zig` | `meta.Tag`, `activeTag`, `fieldIndex`, `stringToEnum`, `ArgsTuple`, `BackingInt`, `Elem`, `eql`, `declarations` |
| Targets | `Target.zig`, `Target/Query.zig`, `zig/target.zig`, `zig/system.zig` | `Target`, `Target.Query.parse`, `builtin.target`, `Target.Cpu.Arch` (`isAarch64`, `isRiscv`, ...), `zig.target.linuxTriple`, `hurdTuple`, `zig.system.resolveTargetQuery(io, arena, query, &diags)` |
| OS / libc bindings | `posix.zig`, `os/linux.zig`, `os/windows.zig`, `c.zig` | `posix.system` (raw), `std.c.*` (libc), `os.linux.*` syscalls (with `os.linux.iovec`) |
| Dynamic libraries | `dynamic_library.zig` | `DynLib.open`, `lookup` |
| Testing | `testing.zig`, `testing/FailingAllocator.zig`, `testing/Smith.zig` | `testing.allocator`, `testing.io`, `expect*`, `tmpDir`, `checkAllAllocationFailures`, `FailingAllocator`, `refAllDecls`, `fuzz` |
| Zig tooling | `zig.zig`, `zig/Ast.zig`, `zig/Parse.zig` | `zig.Ast.parse`, `zig.fmtString`, `zig.Subsystem` |

## Build system
| Topic | File | Key names |
|---|---|---|
| Build graph API | `Build.zig` | `standardTargetOptions`, `standardOptimizeOption`, `option`, `addExecutable`, `addLibrary`, `addObject`, `addTest`, `createModule`, `addModule`, `addOptions`, `addRunArtifact`, `addSystemCommand`, `addRunFile`, `addWriteFiles`, `addTempFiles`, `addInstallFile`, `installArtifact`, `installFile`, `installDirectory`, `step`, `path`, `pathList`, `dependency`, `dependencyLazy`, `dependencyStep`, `declareDependency`, `findProgramLazy`, `dependOnFileContents`, `graph.host`, `LazyPath` (`dirname`, `path`), `Dependency` (`module`, `artifact`, `path`, `namedLazyPath`) |
| Modules | `Build/Module.zig` | `Module.CreateOptions` (`root_source_file`, `target`, `optimize`, `imports`, `link_libc`, ...), `addImport`, `addAnonymousImport`, `addOptions`, `linkSystemLibrary`, `linkLibrary`, `addCSourceFile(s)`, `addIncludePath`, `addObject`, `addCMacro` |
| Compile step | `Build/Step/Compile.zig` | `root_module`, `installHeader`, `getEmittedBin`, `getEmittedDocs`, `setLinkerScript` |
| Run step | `Build/Step/Run.zig` | `addArg(s)`, `addFileArg(2)`, `addOutputFileArg2`, `addOutputDirectoryArg2`, `addDirectoryArg2`, `addArtifactArg2`, `addPassthruArgs`, `captureStdOut`, `expectStdOutEqual`, `expectExitCode`, `setCwd`, `setEnvironmentVariable` |
| Other steps | `Build/Step/{Options,WriteFile,InstallFile,InstallDir,InstallArtifact,ConfigHeader,Fmt,FindProgram,ObjCopy,CheckFile,UpdateSourceFiles,Fail}.zig` | `Options.addOption`, `WriteFile.add/addCopyFile/getDirectory`, `ConfigHeader`, `Fmt.Options` |
| C translation | package `translate_c` (`zig-pkg/translate_c-*/build/Translator.zig`); fallback `Build/Step/TranslateC.zig` (deprecated) | `Translator.init`, `.mod`; `b.addTranslateC`, `createModule` |
| Project templates | `<zig lib dir>/init/` | `build.zig`, `build.zig.zon`, `src/main.zig`, `src/root.zig` |
| Build runner internals | `<zig lib dir>/compiler/` | configurer/maker, `test_runner.zig` |
