# resources.md — the sources we teach from

Checked 2026-12-08 with `curl -s -o /dev/null -w '%{http_code}' -L <url>`.
All return 200 unless noted.

## Target: Intel x86-64

**The plan is Intel-specific on purpose.** Timing work (A13, A15, C1, C12) is
done on an Intel server. This laptop is the scratchpad for everything else.

Semantics are identical on both: the ISA, the ABI, flags, encoding and every
syscall. Only two things differ — instruction *timings*, and a short list of
vendor-only features. So A00-A12 and all of Part B are learned anywhere;
A13 and A15 are measured on Intel.

**This laptop, measured 2026-12-08** (`lscpu`, `clang -### -march=native`,
`/proc/cpuinfo`, `command -v`):
- **AMD Ryzen 5 5500U, Zen 2** — `clang` resolves `-march=native` to `znver2`.
- clang **23.1.5** ← the compiler we use. binutils `as` 2.47. gcc 16.2.1 (unused).
- Absent here, present on the Intel box: `erms`, `la57`, `user_shstk`, `ibt`,
  `waitpkg`, AVX-512. `cx16` present. Single NUMA node, 12 CPUs, 7269 MB.
- L3 is **two 4 MiB slices**, not 8 MiB shared (`lscpu -C`). Cross-slice thread
  pairs behave differently — matters for false-sharing work done here.
- `pdep` / `pext` are **microcoded on Zen 2**, ~100x slower than Intel. Correct
  results, wrong lesson if timed here. Time them on the Intel box.
- **Never quote a cycle count measured on this laptop as an Intel number.**

### Tool install (one command)
```
sudo pacman -S --needed perf ltrace valgrind bpftrace checksec benchmark bpf
```
`gdb`, `liburing`, `elfutils`, `numactl` already present. `nanobench` is not in
the repos: header-only, fetch from R67 if wanted. `perf` 7.3.7 vs kernel 7.3.6
warns about the minor mismatch and works.

## Tier 1 — the law (the CPU and the ABI)

| # | What it is | Where |
|---|---|---|
| R1 | **Intel SDM** — Vol. 1 basic architecture, Vol. 2 every instruction, Vol. 3 system programming. The final word on x86-64 semantics. | https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html |
| R2 | **felixcloutier.com/x86** — the SDM Vol. 2 instruction pages as fast HTML. Same text, searchable. Use for daily lookups, cite R1 for anything subtle. | https://www.felixcloutier.com/x86/ |
| R3 | **AMD64 APM Vol. 3** — second opinion on instruction encoding; often clearer prose than Intel. (AMD's site blocks `curl`; open in a browser.) | https://www.amd.com/en/search/documentation/hub.html |
| R4 | **System V AMD64 psABI** — which register holds argument 1, who saves `rbx`, how the stack is aligned, how structs are passed. Without this, hand-written assembly cannot call C++ or be called by it. | https://gitlab.com/x86-psABIs/x86-64-ABI |
| R5 | **ELF specification** — what an object file and an executable actually contain. | https://refspecs.linuxfoundation.org/elf/elf.pdf  and `man 5 elf` |

## Tier 2 — the tools (what our commands actually do)

| # | What it is | Where |
|---|---|---|
| R6 | **GNU `as` manual, current** — the assembler language we write: directives, labels, `.intel_syntax`, sections. (The 1998 GAS 2.9.1 manual is ~30 years stale: never cite it.) | https://sourceware.org/binutils/docs/as/ |
| R8 | **Clang User's Manual** — `-S`, `-masm=intel`, `-fno-asynchronous-unwind-tables`, the integrated assembler. Clang's assembler eats **GAS** syntax, so R6 still applies when we build with clang. | https://clang.llvm.org/docs/UsersManual.html |
| R9 | **GNU `ld` manual** — linker scripts, symbols, entry point, why `_start` and not `main`. | https://sourceware.org/binutils/docs/ld/ |
| R10 | **GDB manual** — `layout asm`, `info registers`, `x/16xb`, `stepi`. The only honest way to see what an instruction did. | https://sourceware.org/gdb/current/onlinedocs/gdb.html/ |
| R11 | **Compiler Explorer** — paste C++, see assembly, diff two compilers. Mirrors our `clang++ -S -masm=intel`. | https://godbolt.org/ |
| R12 | **Extended asm (inline assembly)** — constraints, clobbers. GCC's doc; clang implements the same syntax. | https://gcc.gnu.org/onlinedocs/gcc/Extended-Asm.html |

## Tier 3 — the kernel boundary (how a program talks to Linux)

| # | What it is | Where |
|---|---|---|
| R13 | **`man 2 syscall`** — the calling convention for `syscall`: `rax` = number, args in `rdi rsi rdx r10 r8 r9`, `rcx` and `r11` destroyed. This is the hello-world you forgot. | https://man7.org/linux/man-pages/man2/syscall.2.html |
| R14 | **x86-64 syscall numbers** — the kernel's own `syscall_64.tbl` is authoritative; filippo.io is a convenient third-party mirror. | https://github.com/torvalds/linux/blob/master/arch/x86/entry/syscalls/syscall_64.tbl · https://filippo.io/linux-syscall-table/ |
| R15 | **Kernel x86-64 memory layout** — where the stack, heap and code live. | https://www.kernel.org/doc/html/latest/arch/x86/x86_64/mm.html |

## Tier 4 — performance (why the compiler beats us)

| # | What it is | Where |
|---|---|---|
| R16 | **Agner Fog's manuals + instruction tables** — latency, throughput, ports, per microarchitecture. The reference for "why is this slower". | https://www.agner.org/optimize/ |
| R17 | **uops.info** — measured latency and port use per instruction, machine-checked. | https://uops.info/ |
| R18 | **uiCA** — predicts cycles for a basic block. | https://www.uops.info/uiCA.html |
| R19 | **llvm-mca** — the same idea, offline, ships with LLVM: `llvm-mca -mcpu=native file.s`. | https://llvm.org/docs/CommandGuide/llvm-mca.html |
| R20 | **Intel Intrinsics Guide** — when we move to SSE/AVX. | https://www.intel.com/content/www/us/en/docs/intrinsics-guide/index.html |

## Tier 5 — teaching texts (read these first, verify against Tier 1)

| # | What it is | Where |
|---|---|---|
| R21 | **Intel 80386 Programmer's Reference** — old, but the clearest explanation of segmentation, protection and addressing modes ever written. | https://pdos.csail.mit.edu/6.828/2018/readings/i386/toc.htm |
| R22 | Stanford CS107 x86-64 guide — short, Linux, 64-bit, correct. | https://web.stanford.edu/class/cs107/guide/x86-64.html |

## Books (not links — buy or borrow)

- **Computer Systems: A Programmer's Perspective**, Bryant & O'Hallaron, 3rd ed. Chapter 3 is the best single chapter on x86-64 ever printed.
- **Low-Level Programming**, Igor Zhirkov — x86-64, Linux, assembly then C, uses the real toolchain.
- **Modern X86 Assembly Language Programming**, Daniel Kusswurm — SSE/AVX depth.

## Tier 6 — Linux systems programming (sockets, processes, memory)

Checked 2026-12-08, all 200.

| # | What it is | Where |
|---|---|---|
| R24 | **Linux man-pages, section 2** — the syscall reference. One page per call: arguments, return, every errno. | https://man7.org/linux/man-pages/ |
| R25 | `man 2 socket` + `man 7 socket` — socket creation and the socket layer. | https://man7.org/linux/man-pages/man2/socket.2.html · https://man7.org/linux/man-pages/man7/socket.7.html |
| R26 | `man 7 tcp` and `man 7 ip` — options, states, `TCP_NODELAY`, `SO_REUSEADDR`. | https://man7.org/linux/man-pages/man7/tcp.7.html · https://man7.org/linux/man-pages/man7/ip.7.html |
| R27 | **Beej's Guide to Network Programming** — the teaching text for sockets. Read it, then confirm each call in R25/R26. | https://beej.us/guide/bgnet/html/ |
| R28 | `man 7 epoll` — readiness notification, level vs edge triggered. | https://man7.org/linux/man-pages/man7/epoll.7.html |
| R29 | **Lord of the io_uring** — the modern async interface, with `man 2 io_uring_setup`. | https://unixism.net/loti/ · https://man7.org/linux/man-pages/man2/io_uring_setup.2.html |
| R30 | `man 2 mmap`, `man 2 clone`, `man 7 signal` — memory maps, process/thread creation, signal delivery. | https://man7.org/linux/man-pages/man2/mmap.2.html · https://man7.org/linux/man-pages/man2/clone.2.html · https://man7.org/linux/man-pages/man7/signal.7.html |
| R31 | `man 7 futex` and `man 7 pthreads` — how a lock actually blocks. | https://man7.org/linux/man-pages/man7/futex.7.html · https://man7.org/linux/man-pages/man7/pthreads.7.html |
| R32 | `man 8 ld.so` + Drepper, *How To Write Shared Libraries* — dynamic linking, PLT/GOT, symbol interposition. | https://man7.org/linux/man-pages/man8/ld.so.8.html · https://www.akkadia.org/drepper/dsohowto.pdf |
| R33 | `man 7 vdso` — why `gettimeofday` is not a real syscall. | https://man7.org/linux/man-pages/man7/vdso.7.html |
| R34 | **cppreference `memory_order`** + Preshing on acquire/release — the memory model the `lock`-prefixed instructions implement. | https://en.cppreference.com/w/cpp/atomic/memory_order · https://preshing.com/20120913/acquire-and-release-semantics/ |

Books for Tier 6:
- **The Linux Programming Interface**, Michael Kerrisk — the man-pages author. The book for R24-R31.
- **UNIX Network Programming Vol. 1**, Stevens — sockets in full depth.

## Tier 7 — memory, C++ lowering, numbers, tooling, security

Checked 2026-12-08, all 200.

| # | What it is | Where |
|---|---|---|
| R35 | **Drepper, *What Every Programmer Should Know About Memory*** — caches, associativity, TLB, NUMA, prefetch. The source for the memory hierarchy. | https://www.akkadia.org/drepper/cpumemory.pdf |
| R36 | Kernel transparent-huge-pages doc — page sizes in practice. | https://www.kernel.org/doc/html/latest/admin-guide/mm/transhuge.html |
| R37 | **Itanium C++ ABI** — name mangling, vtable layout, object layout. This is the ABI clang implements. | https://itanium-cxx-abi.github.io/cxx-abi/abi.html |
| R38 | Itanium C++ ABI: exception handling — how `throw` unwinds, and what `.cfi_*` is for. | https://itanium-cxx-abi.github.io/cxx-abi/abi-eh.html |
| R39 | **Goldberg, *What Every Computer Scientist Should Know About Floating-Point*** — IEEE-754 in full. | https://docs.oracle.com/cd/E19957-01/806-3568/ncg_goldberg.html |
| R40 | cppreference, implicit conversions — integer promotion and the usual arithmetic conversions, i.e. the signed/unsigned traps. | https://en.cppreference.com/w/cpp/language/implicit_conversion |
| R41 | **binutils manual** — `objdump` `readelf` `nm` `strings` `size` `addr2line`, flag by flag. | https://sourceware.org/binutils/docs/binutils/ |
| R42 | **Sanitizers** — ASan, UBSan, TSan. Clang's own docs. | https://clang.llvm.org/docs/AddressSanitizer.html · https://clang.llvm.org/docs/UndefinedBehaviorSanitizer.html · https://clang.llvm.org/docs/ThreadSanitizer.html |
| R43 | `man 1 ltrace` — library calls made. **Not installed here.** (Valgrind dropped: superseded by R42 and also absent.) | https://man7.org/linux/man-pages/man1/ltrace.1.html |
| R44 | bpftrace reference — trace syscalls and kernel events live. **Not installed here.** | https://github.com/bpftrace/bpftrace/blob/master/man/adoc/bpftrace.adoc |
| R45 | **LLVM IR LangRef** — the layer between C++ and assembly. Read when "why did clang do that" needs an answer above the instruction level. | https://llvm.org/docs/LangRef.html |
| R46 | Hardening: RELRO explained, and clang's CFI doc. Stack canaries, NX, ASLR, PIE. | https://www.redhat.com/en/blog/hardening-elf-binaries-using-relocation-read-only-relro · https://clang.llvm.org/docs/ControlFlowIntegrity.html |

## Tier 8 — encoding, optimisation, the memory model, the rest

Checked 2026-12-08, all 200 unless noted.

| # | What it is | Where |
|---|---|---|
| R47 | **ref.x86asm.net** — the opcode maps and encoding reference: REX, ModRM, SIB, VEX, EVEX. The source for A-0 and project C8. Nothing else does this job. | http://ref.x86asm.net/ |
| R48 | **Intel Optimization Reference Manual** — *separate from the SDM* and the real authority for A13 and A15: microarchitecture, ports, cache behaviour, the official optimisation rules. | https://www.intel.com/content/www/us/en/content-details/671488/intel-64-and-ia-32-architectures-optimization-reference-manual-volume-1.html |
| R49 | **kernel `memory-barriers.txt`** — the clearest prose on barriers that exists. | https://www.kernel.org/doc/Documentation/memory-barriers.txt |
| R50 | **Sewell et al., *x86-TSO*** — the formal model behind "x86 is TSO". Read it before claiming anything about reordering. | https://www.cl.cam.ac.uk/~pes20/weakmemory/cacm.pdf |
| R51 | **McKenney, *Is Parallel Programming Hard?*** (perfbook, free) — RCU, hazard pointers, seqlock, epoch reclamation. Covers B6b almost by itself. | https://mirrors.edge.kernel.org/pub/linux/kernel/people/paulmck/perfbook/perfbook.html |
| R52 | **LLVM Atomics** — how clang lowers each `memory_order` to x86 instructions. The missing link between R34 and A12. | https://llvm.org/docs/Atomics.html |
| R53 | `man 2 sched_setaffinity` + `man 7 sched` — pinning and policies. Required reading before any benchmark. | https://man7.org/linux/man-pages/man2/sched_setaffinity.2.html · https://man7.org/linux/man-pages/man7/sched.7.html |
| R54 | `man 2 membarrier` — asymmetric fast paths. | https://man7.org/linux/man-pages/man2/membarrier.2.html |
| R55 | `man 2 ptrace` — how a debugger works. Prerequisite for writing one. | https://man7.org/linux/man-pages/man2/ptrace.2.html |
| R56 | Isolation and privilege: `man 7 namespaces`, `man 7 cgroups`, `man 2 seccomp`, `man 7 capabilities`. | https://man7.org/linux/man-pages/man7/namespaces.7.html · https://man7.org/linux/man-pages/man7/cgroups.7.html · https://man7.org/linux/man-pages/man2/seccomp.2.html · https://man7.org/linux/man-pages/man7/capabilities.7.html |
| R57 | `man 7 inotify`, `man 7 packet` — file events, raw sockets. | https://man7.org/linux/man-pages/man7/inotify.7.html · https://man7.org/linux/man-pages/man7/packet.7.html |
| R58 | `man 3 getauxval` — auxv, and how `_start` gets argc, argv, envp. | https://man7.org/linux/man-pages/man3/getauxval.3.html |
| R59 | **Kernel 5-level paging** and **shadow stacks** — the correct 64-bit sources. Use these for A14 and A17, never R21 (R21 is a 32-bit manual with no PML4). | https://www.kernel.org/doc/html/latest/arch/x86/x86_64/5level-paging.html · https://www.kernel.org/doc/html/latest/arch/x86/shstk.html |
| R60 | **liburing** — how io_uring is actually used. | https://github.com/axboe/liburing |
| R61 | **RFC 9293 (TCP)** and **RFC 9112 (HTTP/1.1)** — the specs behind projects C5 and C6. | https://www.rfc-editor.org/rfc/rfc9293.html · https://www.rfc-editor.org/rfc/rfc9112.html |
| R62 | **musl libc source** — small enough to read; the honest answer to "what does the libc wrapper do". (Its site blocks `curl`; open in a browser.) | https://musl.libc.org/ |
| R63 | Lock-free practice: rigtorp's SPSC ring, 1024cores on lock-free algorithms. | https://rigtorp.se/ringbuffer/ · https://www.1024cores.net/home/lock-free-algorithms |
| R64 | **easyperf.net** + **perf-ninja** exercises + Travis Downs' blog — applied microarchitecture, with drills. | https://easyperf.net/notes/ · https://github.com/dendibakh/perf-ninja · https://travisdowns.github.io/ |

Books for Tier 8:
- **C++ Concurrency in Action**, Anthony Williams, 2nd ed. — the C++ side of A12/B6.
- **Performance Analysis and Tuning on Modern CPUs**, Denis Bakhvalov — free PDF, pairs with R64.

## Tier 9 — the assembler, measurement, and the six missing areas

Checked 2026-12-08, all 200 unless noted.

| # | What it is | Where |
|---|---|---|
| R65 | **LLVM MC layer / integrated assembler** — where assembly actually happens in clang. `MCInst`, `MCAsmStreamer` vs `MCObjectStreamer`, `-cc1as`. The source for A02. | https://llvm.org/docs/CodeGenerator.html |
| R66 | **`perf` wiki + `man 2 perf_event_open` + kernel perf docs** — hardware counters. `perf_event_paranoid` is 2 here, so user-space counting needs no sysctl change. | https://perfwiki.github.io/main/ · https://man7.org/linux/man-pages/man2/perf_event_open.2.html · https://docs.kernel.org/admin-guide/perf/index.html |
| R67 | **In-process microbenchmarks**: google-benchmark (installed by the command above) and nanobench (header-only). `hyperfine` cannot measure a `memcpy`; these can. | https://google.github.io/benchmark/ · https://github.com/martinus/nanobench |
| R68 | **DWARF 5 spec** — the debug-info format. Needed before C11 can map an address to a source line. `readelf --debug-dump`, `llvm-dwarfdump`. | https://dwarfstd.org/doc/DWARF5.pdf |
| R69 | **Filesystem semantics**: `man 2 openat`, `man 2 rename`, `man 2 fcntl` (F_SETLK), `man 2 getdents64`, `man 7 path_resolution`. The `*at` family, `O_PATH`, atomic rename, locking. | https://man7.org/linux/man-pages/man2/openat.2.html · https://man7.org/linux/man-pages/man2/rename.2.html · https://man7.org/linux/man-pages/man2/fcntl.2.html · https://man7.org/linux/man-pages/man2/getdents64.2.html · https://man7.org/linux/man-pages/man7/path_resolution.7.html |
| R70 | **Shared-memory IPC**: `man 2 memfd_create`, `man 3 shm_open`, `man 7 mq_overview`. | https://man7.org/linux/man-pages/man2/memfd_create.2.html · https://man7.org/linux/man-pages/man3/shm_open.3.html · https://man7.org/linux/man-pages/man7/mq_overview.7.html |
| R71 | **Allocator internals** — glibc malloc: arenas, bins, tcache, the `brk`/`mmap` threshold, `mallopt`, `malloc_trim`. | https://sourceware.org/glibc/wiki/MallocInternals · https://man7.org/linux/man-pages/man3/mallopt.3.html |
| R72 | **Linking beyond ELF reading**: symbol visibility, version scripts, `--gc-sections`, LTO, and **`ifunc`** — how libc picks the right `memcpy` for the CPU. C1 and C12 are racing an ifunc-dispatched variant, not a generic one. | https://sourceware.org/glibc/wiki/GNU_IFUNC · https://akkadia.org/drepper/dsohowto.pdf |
| R73 | **`rseq`** — the per-CPU fast path. (There is no `man 7 rseq`.) | https://lwn.net/Articles/727805/ |
| R74 | Intel SDM Vol. 2 on `RDTSC` + `man 2 getrandom`. The TSC counts a **fixed reference frequency**, not the boosted core clock: raw `rdtsc` deltas are not core cycles. | https://www.felixcloutier.com/x86/rdtsc · https://man7.org/linux/man-pages/man2/getrandom.2.html |
