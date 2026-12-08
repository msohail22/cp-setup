# path.md — what to learn, in order

Rule for every line: **write it, run it, step it in GDB, read the source.**
`R<n>` = an entry in `resources.md`.

**Each box has four ticks, not one:** `learned · w1 · w3 · w8`. Re-do it from a
blank file after 1 week, 3 weeks and 8 weeks. If it cannot be reproduced, the
box unticks itself. See the spaced-repetition rule in `instructions_agents.md`.

**Every question asked while working a box is logged** as the next `### Qn.` in
`~/Github/low-level-lab/docs/arrakis/learning.md`, Section 2, tagged
`[assembly]`, in the same reply that answers it. Numbering continues from Q66.

---

# Part A — Assembly

## A00. Numbers first — R39 R40
One session. Do it before A0; it prevents a year of confusion.
- [ ] two's complement; why `INT_MIN` has no positive twin
- [ ] signed overflow is UB in C++; `add` wraps, but `idiv` **faults**:
      `INT_MIN / -1` raises #DE. A real crash, not a theory
- [ ] integer promotion and the usual arithmetic conversions (R40)
- [ ] IEEE-754 bit layout: sign, exponent, mantissa; print the bits yourself
- [ ] why `0.1 + 0.2 != 0.3`; NaN, ±inf, ±0, denormals
- [ ] hex, masks, and reading `0x7ff0000000000000` on sight

## A01. Instruction encoding — R47 R1 Vol.2
Without this, project C8 is impossible and `objdump` output is magic.
- [ ] opcode, ModRM (mod/reg/rm), SIB (scale/index/base), disp, imm
- [ ] the **REX** prefix: W R X B — what makes an instruction 64-bit
- [ ] why `r8`-`r15` need REX, and why `spl/bpl/sil/dil` need it too
- [ ] legacy prefixes: `66` operand-size, `67` address-size, `f2`/`f3`, `lock`
- [ ] **VEX** (2- and 3-byte) and **EVEX** layout for SIMD
- [ ] `rip`-relative encoding: mod=00, rm=101
- [ ] multi-byte `nop` and why the linker pads with it
- [ ] hand-assemble `mov rax, rbx` on paper, then check with `objdump`

## A02. The toolchain, and where the assembler actually is — R65 R8
Measured on this machine 2026-12-08 with `clang -###`. Learn this before A0 or
`-S` and `-c` will look like two steps of one pipeline. They are not.
- [ ] the real pipeline:
      `source -> AST -> LLVM IR -> optimise -> ISel -> MachineInstr -> MCInst`
- [ ] `MCInst` is the fork. **Two writers, same point:**
      `MCAsmStreamer` -> `.s` text (`-S`) · `MCObjectStreamer` -> `.o` bytes (`-c`)
- [ ] therefore `-masm=intel` changes what you **read**, never what clang **does**
- [ ] **`clang -c foo.cpp` runs no assembler program at all.** Verified:
      `clang -### -c t.c` calls `/usr/bin/as` zero times
- [ ] `clang -c foo.s` runs `clang -cc1as`, the integrated assembler — a clang
      subprocess, not binutils. Verified: `-###` shows `-cc1as`
- [ ] `-fno-integrated-as` is the only way to reach real `/usr/bin/as`. Verified
- [ ] so your `.s` is parsed by `-cc1as`, which reads **GAS** syntax -> R6 is the
      manual, and `.intel_syntax noprefix` is the directive it needs
- [ ] see each stage yourself: `-E` `-emit-llvm -S` `-S` `-c`, then `-###`
- [ ] what the linker does after: `clang -### foo.o` names the real `ld` line

## A0. Hello, machine — R13 R14 R6
- [ ] `_start`, `.globl`, `.text`, `.rodata`, `.intel_syntax noprefix`
- [ ] `write(1, msg, len)` and `exit(0)` by `syscall`
- [ ] `rax` = number; args in `rdi rsi rdx r10 r8 r9`; `rcx` `r11` destroyed
- [ ] assemble, link, run: `clang -c`, `ld`, `readelf -h`
- [ ] **how `_start` reaches `main`**: auxv, argc/argv/envp on the stack,
      `__libc_start_main`, `.init_array` (R58)
- [ ] note: A0 uses the ABI before you learn it in A5. That is on purpose —
      motivation first. Do not skip A5.

## A1. Registers and memory — R21 R2
- [ ] the 16 GPRs, and the 4 size views (`rax eax ax al`); why `ah` is odd
- [ ] zero-extend vs sign-extend on write (`mov eax` clears the top 32 bits)
- [ ] `rip`, `rsp`, `rflags`
- [ ] addressing: `[base + index*scale + disp]`, scale is 1 2 4 8 only
- [ ] `rip`-relative addressing, and why 64-bit code uses it
- [ ] endianness, alignment, `x/16xb` in GDB

## A2. Data movement — R2
- [ ] `mov` `movzx` `movsx` `movsxd` `cmovcc`
- [ ] `lea` — address arithmetic, used for plain arithmetic
- [ ] `xchg` `bswap` `movbe`
- [ ] immediates, and why `mov rax, 64-bit imm` is a special encoding

## A3. Arithmetic and logic — R2
- [ ] `add` `adc` `sub` `sbb` `inc` `dec` `neg`
- [ ] `mul` `imul` (1, 2 and 3 operand forms), `div` `idiv`, `cqo`
- [ ] **strength reduction**: `imul` by a constant becomes `lea` + shifts
- [ ] **division by a constant** becomes a magic-number reciprocal multiply.
      The most common surprise in `-O2` output. Derive one by hand
- [ ] `xadd`, `cmpxchg` (unlocked forms; locked forms in A12)
- [ ] `and` `or` `xor` `not` `test`
- [ ] `shl` `shr` `sar` `rol` `ror` `rcl` `rcr` `shld` `shrd`
- [ ] `bt` `bts` `btr` `btc` `bsf` `bsr` `tzcnt` `lzcnt` `popcnt`
- [ ] `adcx` `adox` `mulx` `andn` `bextr` `blsi` `pdep` `pext` (BMI)
- [ ] **trap**: `pdep`/`pext` are microcoded on Zen (~100x slower). Correct
      everywhere, fast only on Intel. Time them on the Intel box
- [ ] same class of trap: `rcl`/`rcr` are microcoded everywhere

## A4. Flags and branches — R2
- [ ] CF OF SF ZF AF PF — which instruction sets which
- [ ] `cmp` and `test` are `sub` and `and` that throw the result away
- [ ] every `jcc`: signed (`jl jle jg jge`) vs unsigned (`jb jbe ja jae`)
- [ ] `setcc`, `cmovcc` — branchless code
- [ ] `jmp` forms: short, near, register, memory (jump tables). Recognise
      `loop`/`jecxz` in old code; never write them

## A5. The ABI — R4 §3.2 only
- [ ] integer args: `rdi rsi rdx rcx r8 r9`; float args: `xmm0-7`
- [ ] return in `rax` / `rdx:rax` / `xmm0`
- [ ] callee-saved: `rbx rbp r12 r13 r14 r15`. Everything else is yours to break
- [ ] 16-byte stack alignment **at the `call`**
- [ ] the 128-byte red zone
- [ ] how structs are passed (by class: INTEGER, SSE, MEMORY)
- [ ] variadic calls and `al` = number of vector registers used
- [ ] **tail calls**: `jmp` instead of `call`, and the stack adjustment it needs
- [ ] calls through the PLT; `noreturn` functions and the missing epilogue

## A6. Stack and calls — R4 R10
- [ ] `push` `pop` `call` `ret` `leave` — what each does to `rsp`
- [ ] prologue and epilogue; frame pointer vs `-fomit-frame-pointer`
- [ ] locals, spills, `sub rsp, N`
- [ ] recursion by hand
- [ ] `bt`, `info frame`, `info registers` in GDB
- [ ] CFI directives (`.cfi_startproc`) — what unwinding needs

## A7. Strings and blocks — R2 R16
- [ ] `movs` `stos` `lods` `scas` `cmps` with `rep` `repe` `repne`
- [ ] `cld` / `std`
- [ ] when `rep movsb` beats a hand-rolled loop — this is an **ERMSB** answer
      (R48). The laptop has no `erms`, only `rep_good`: measure on the Intel box
- [ ] `prefetcht0/t1/t2/nta`, `movnti` / `movntdq` non-temporal stores,
      `clflush` / `clflushopt` — the instructions behind A15

## A8. Reading the compiler — R8 R11 R2
- [ ] `clang++ -S -masm=intel -O2 f.cpp -o -` : explain every line
- [ ] diff `-O0` against `-O2`; name each optimisation
- [ ] spot: inlining, unrolling, strength reduction, tail call, vectorisation
- [ ] `objdump -d -M intel` on the final binary

## A9. Objects, linking, ELF, DWARF — R5 R9 R32 R68 R72
- [ ] sections vs segments; `readelf -S` and `readelf -l`
- [ ] symbols: global, local, weak, undefined — `nm`, `readelf -s`
- [ ] relocations — `readelf -r`
- [ ] static vs dynamic; PLT and GOT; PIE and `-fPIC`
- [ ] `LD_PRELOAD`, symbol interposition
- [ ] `ar` archives; `--gc-sections` + `-ffunction-sections`; LTO
- [ ] symbol visibility (`-fvisibility=hidden`), version scripts
- [ ] **`ifunc`** — how libc picks its `memcpy` per CPU. C1 and C12 race an
      ifunc-dispatched variant, not a generic one (R72)
- [ ] **DWARF**: `readelf --debug-dump`, `llvm-dwarfdump`, `addr2line`.
      Line tables and variable locations. C11 needs this (R68)

## A10. Floating point — R2 R4
- [ ] `xmm0-15`, `movss` `movsd` `addsd` `mulsd` `divsd` `sqrtsd`
- [ ] `cvtsi2sd` `cvttsd2si` and friends
- [ ] `ucomisd` + `jp` — why NaN needs the parity flag
- [ ] `MXCSR`, rounding modes, denormals
- [ ] FMA: `vfmadd231sd`, contraction, and what `-ffast-math` licenses
- [ ] recognise x87 (`fld` `fstp`) in old output; never write it

## A11. SIMD — R20 R2 R16
- [ ] packed vs scalar; aligned (`movaps`) vs unaligned (`movups`)
- [ ] `addps` `mulps` `shufps` `unpcklps` `pshufb` `pblendvb`
- [ ] compares produce masks; `movmskps` `ptest`
- [ ] horizontal reduction, the hard part
- [ ] masked loads and the **loop-tail problem** every real SIMD loop has
- [ ] FMA `vfmadd231ps`; `vpternlog`; gather/scatter (`vgatherdps`)
- [ ] lane shuffles across 128-bit halves: `vpermd`, `vperm2f128`
- [ ] AVX: `vex` prefix, `ymm`, 3-operand form, `vzeroupper`
- [ ] AVX-512 masks `k0-k7` — **READ-ONLY on this machine: no AVX-512.**
      Verified `lscpu | grep -oE 'avx512[a-z0-9]*'` prints nothing (2026-12-08).
      Use Compiler Explorer (R11) with `-march=skylake-avx512`

## A12. Atomics and the hardware memory model — R50 R49 R52 R34
- [ ] the `lock` prefix; `lock xadd`, `lock cmpxchg`, `cmpxchg16b`
- [ ] `xchg` is implicitly locked
- [ ] `mfence` `lfence` `sfence`; `lfence` as a speculation barrier
- [ ] the **store buffer** and store→load forwarding
- [ ] **x86-TSO**: StoreLoad is the only reordering x86 permits (R50)
- [ ] `seq_cst` store lowers to `xchg` or `mov`+`mfence` — check which (R52)
- [ ] acquire/release/relaxed are nearly free here; `seq_cst` store is not
- [ ] compiler barrier vs CPU barrier; `volatile` is **not** atomic
- [ ] `std::atomic<T>::is_lock_free` — when a 16-byte atomic hides a mutex.
      **Needs `-mcx16`**; without it the answer is false for the wrong reason
- [ ] `pause` in a spin loop. (`tpause` needs `waitpkg`: Intel box only)

## A13. Performance — R48 R16 R17 R19 R64
- [ ] latency vs throughput vs ports
- [ ] dependency chains; why `xor eax, eax` beats `mov eax, 0`
- [ ] micro-op fusion, macro-op fusion, loop alignment
- [ ] branch prediction cost
- [ ] read A15 alongside this section; most slow code is memory-bound
- [ ] **pick the right instrument.** `hyperfine` measures whole processes only;
      fork+exec noise buries a `memcpy`. A loop needs an in-process timer:
      google-benchmark or nanobench (R67)
- [ ] `perf stat -e cycles,instructions,cache-misses,branch-misses` (R66).
      `perf_event_paranoid` is 2 here, so no sysctl change is needed
- [ ] `llvm-mca -mcpu=native f.s`; `hyperfine --warmup 3` for whole programs, σ
- [ ] **pin before you measure** — see B8. An unpinned benchmark is noise
- [ ] `rdtsc` is **not** a cycle counter: it ticks a fixed reference frequency,
      not the boosted core clock (R74). To use it at all: pin, serialise with
      `lfence`/`rdtscp`, and convert via the reference frequency. Prefer `perf`
- [ ] R17/R18 (uops.info, uiCA) model **Intel only**. On the laptop use R19

## A14. Privileged and odd corners — R1 Vol.3 R59
- [ ] rings, segmentation remnants, `fs`/`gs` base (TLS — prerequisite for B6)
- [ ] paging: 4-level, PML4, TLB, page faults — **cite R59, not R21.**
      R21 is the 32-bit 80386 manual and has no PML4
- [ ] 5-level paging / PML5 — Intel box only; the laptop reports 48-bit virtual
      and no `la57`
- [ ] `cpuid`, `rdtsc`, `rdtscp` — and why `rdtsc` is a bad timer
- [ ] `int3`, `ud2`, `hlt`, `syscall` vs the old `int 0x80`

## A15. The memory hierarchy — R35 R48 R36
The biggest cause of slow code. Where this folder meets `topic learning/`.
- [ ] cache line size, from a strided read; confirm against sysfs
- [ ] L1 / L2 / L3 / DRAM latency — measure with `perf` on the Intel box, not
      with `rdtsc` on the laptop. Record the command and the date
- [ ] derive the line size, do not assume it:
      `cat /sys/devices/system/cpu/cpu0/cache/index0/coherency_line_size`
- [ ] associativity, conflict misses, why a stride of 4096 is a trap
- [ ] TLB, page size, huge pages (R36)
- [ ] prefetchers: what they catch, what they miss
- [ ] false sharing; `alignas(64)` and why
- [ ] NUMA — **READ-ONLY here: single node.** Verified `numactl --hardware`
      → `available: 1 nodes (0)`, 12 CPUs, 7269 MB (2026-12-08)
- [ ] **the experiment**: same traversal over node-per-`new` vs a flat array

## A16. How C++ becomes machine code — R37 R38 R45 R71 R12 R11
- [ ] name mangling; `nm -C`, `c++filt` (R37)
- [ ] object layout, padding, `offsetof`, `-Xclang -fdump-record-layouts`
- [ ] virtual dispatch: the vtable, and the `call [rax+8]` it becomes
- [ ] constructors, destructors, RAII — where the calls actually land
- [ ] `new` / `delete` down to `malloc` down to `mmap`
- [ ] **allocator internals** (R71): arenas, bins, tcache, the `brk` vs `mmap`
      threshold, fragmentation, `mallopt`, `malloc_trim`
- [ ] **inline assembly** (R12): constraints, `=r` `+r` `m`, clobbers,
      `"memory"`, `asm volatile`. The normal way C++ touches assembly
- [ ] `std::vector` growth, `std::string` SSO, in assembly
- [ ] templates: one instantiation per type, in the object file
- [ ] exceptions: landing pads, `.eh_frame`, unwinding cost (R38)
- [ ] `-emit-llvm -S` — the IR layer between the two (R45)

## A17. Hardening and exploitation — R46 R59 R1
Late. Explains why modern prologues look the way they do.
- [ ] stack canaries (`-fstack-protector-strong`) — find one in the assembly
- [ ] NX, ASLR, PIE, RELRO — read with `readelf -lWd` (R41).
      `checksec` is NOT installed here (2026-12-08)
- [ ] `endbr64`: clang emits it only with `-fcf-protection=branch`. Verified:
      a plain `-O2` object has zero (2026-12-08)
- [ ] overflow a buffer on purpose, with all of it switched off
- [ ] **build one ROP chain** against your own deliberately-vulnerable binary.
      Either build it or drop this box; do not half-read it
- [ ] CFI, shadow stacks, Intel CET — **Intel box only.** The laptop has no
      `user_shstk` and no `ibt`, so `endbr64` there is an unenforceable NOP

---

# Part B — Linux systems programming

Write each of these twice: once in C++, once calling `syscall` from assembly.

## B0. The syscall boundary — R13 R24 R33
- [ ] syscall vs libc wrapper; where `errno` comes from
- [ ] `strace ./prog` — read the whole trace
- [ ] the vDSO: why `clock_gettime` makes no syscall
- [ ] read the wrapper in **musl** source (R62) — small enough to understand

## B1. Files and descriptors — R24
- [ ] `open` `read` `write` `close` `lseek` `fstat` `dup2` `pipe`
- [ ] short reads — the bug everyone writes first
- [ ] `O_NONBLOCK`, `O_APPEND`, `O_CLOEXEC`
- [ ] `/proc/self/fd`, `/proc/self/maps`
- [ ] `inotify` — file events as an fd (R57)
- [ ] the **`*at` family**: `openat`, `O_PATH`, directory fds, `getdents64`
- [ ] path resolution; symlinks vs hard links; `O_TMPFILE` (R69)
- [ ] `rename` is atomic; locking: `flock` vs `fcntl F_SETLK` (R69)

## B2. Memory — R30
- [ ] `mmap` `munmap` `mprotect` `madvise` `brk`
- [ ] anonymous vs file-backed; `MAP_SHARED` vs `MAP_PRIVATE`
- [ ] write a tiny bump allocator on top of `mmap`
- [ ] huge pages, `MAP_POPULATE`
- [ ] **shared memory as IPC** (R70): `memfd_create`, `shm_open`,
      `MAP_SHARED` between two processes, POSIX message queues
- [ ] `getrandom`, `rseq` (R73), `prctl`

## B3. Processes and signals — R30
- [ ] `fork` `execve` `wait4` `exit_group`, `clone` flags
- [ ] `sigaction`, the signal mask, `SA_RESTART`, `EINTR`
- [ ] async-signal-safe functions; `signalfd`
- [ ] `kill`, process groups, `SIGCHLD` reaping
- [ ] `vfork` vs `posix_spawn`; `setjmp` / `longjmp`
- [ ] `ptrace` — single-step another process; the basis of GDB (R55)
- [ ] isolation: namespaces (unprivileged userns is enabled here, verified),
      cgroups, seccomp, capabilities — **most need root** (R56)

## B4. Sockets — R25 R26 R27 R61
- [ ] `socket` `bind` `listen` `accept4` `connect` `send` `recv` `shutdown`
- [ ] `sockaddr_in` / `sockaddr_in6` byte-for-byte; `htons` is a byte swap
- [ ] TCP: 3-way handshake, states (`ss -tan`), `TIME_WAIT` — spec is R61
- [ ] `SO_REUSEADDR` `SO_REUSEPORT` `TCP_NODELAY` `SO_RCVBUF`
- [ ] UDP, `sendto` / `recvfrom`, and what you lose
- [ ] raw sockets, `AF_PACKET` — **needs root or `CAP_NET_RAW`** (R57)
- [ ] Unix domain sockets; `SCM_RIGHTS` (pass an fd to another process)
- [ ] **build: an echo server, then an HTTP/1.1 GET server**

## B5. Multiplexing — R28 R29
- [ ] `select` → `poll` → `epoll`, and why each replaced the last
- [ ] level-triggered vs edge-triggered; the `EAGAIN` loop ET demands
- [ ] `eventfd` `timerfd` `signalfd` — everything becomes an fd
- [ ] `io_uring`: SQ/CQ rings, submit, reap — raw, then with **liburing** (R60)
- [ ] **build: a 1000-connection epoll server.** `ulimit -n` is 524288 here,
      verified 2026-12-08, so the usual 1024-fd wall does not apply

## B6. Threads and synchronisation — R31 R54 R30
- [ ] `clone` with `CLONE_VM` — what a thread really is
- [ ] `futex` wait/wake; build a mutex from `lock cmpxchg` + `futex`
- [ ] TLS via `fs:` — tie back to A14
- [ ] **condition variables**, and the lost-wakeup bug: always re-check the
      predicate in a loop
- [ ] semaphores, barriers, reader-writer locks, **seqlock**
- [ ] ticket locks and MCS locks; spinlock vs mutex, measure the crossover
- [ ] `membarrier(2)` — asymmetric fast paths (R54)
- [ ] the C++ side, and what each lowers to: `std::thread` `std::jthread`
      (+ stop tokens) `std::mutex` `std::condition_variable` `std::latch`
      `std::barrier` `std::atomic_ref`, futures and promises
- [ ] failure modes: deadlock, livelock, priority inversion, thundering herd
- [ ] find a race you cannot see: `clang++ -fsanitize=thread -g`

## B6b. Lock-free — R51 R63 R52
- [ ] SPSC ring buffer (R63), then **MPMC** with `cmpxchg16b`
- [ ] the **ABA problem**; tagged pointers
- [ ] reclamation: hazard pointers, epoch-based, RCU (R51)
- [ ] work-stealing deque
- [ ] progress guarantees: wait-free vs lock-free vs obstruction-free
- [ ] rule: measure against a plain mutex. Lock-free often loses

## B7. Time and I/O behaviour — R24
- [ ] `clock_gettime`, `CLOCK_MONOTONIC` vs `CLOCK_REALTIME`
- [ ] `nanosleep`, timer slack
- [ ] `fsync` `fdatasync` `O_DIRECT`, page cache
- [ ] **`fsync` on a file is not durable without `fsync` on its directory.**
      The most commonly-wrong thing in real systems code
- [ ] `sendfile` `splice` — zero copy

## B8. Scheduling and affinity — R53
**Do this before any benchmark in A13, A15, C1 or C7.** An unpinned
benchmark measures the scheduler, not your code.
- [ ] `sched_setaffinity`, `CPU_SET`, `taskset -c 3 ./a.out`
- [ ] CPU topology, hyperthread siblings, and **cache-slice siblings**:
      `lscpu -e`, `lscpu -C`. On the laptop L3 is two 4 MiB slices
- [ ] `SCHED_OTHER` vs `SCHED_FIFO` — **FIFO needs root**; `nice`
- [ ] `isolcpus` — **kernel command line + reboot**, not a box. Read only
- [ ] cgroup cpu limits — **needs a delegated cgroup** (R56)
- [ ] frequency scaling — why run 1 is always slower

---

# Part C — Projects (the real test)

C3 was deliberately removed (it duplicated C1 and C2). The numbering is kept so
old notes still resolve.

**Sanitizers cannot see hand-written assembly.** ASan instruments
compiler-generated loads; a bad address in a `.s` file passes silently. So C1
and C12 must be **differentially tested against libc** over random sizes,
alignments and overlaps, with a fixed seed, before any timing is believed.

| # | Build | Covers |
|---|---|---|
| C1 | `strlen`, `memcpy`, `memset` in assembly, beating or matching libc | A1-A8, A11, A13 |
| C2 | A static binary with no libc that prints its own argv | A0, A9, B0 |
| C4 | A bump allocator over `mmap` | B2, A5 |
| C5 | A TCP echo server, in C++ then in pure assembly | B4, A0, A5 |
| C6 | An HTTP/1.1 static file server on `epoll` | B1, B4, B5, B7 |
| C7 | A mutex from `futex`, benchmarked against `std::mutex` | A12, B6 |
| C8 | A disassembler for 20 opcodes | **A01**, A2-A4, R47 |
| C9 | A JIT: emit bytes into `mmap(PROT_EXEC)` and call them | A01, A2, A5, B2 |
| C10 | A thread pool with a condition variable, then a lock-free queue | B6, B6b, A12 |
| C11 | A mini debugger with `ptrace`: breakpoint, step, read registers | B3, A01, A6 |
| C12 | A `memcpy` that beats libc for large sizes using `movntdq` | A7, A15, B8 |

---

---

# Part D — Drills (the small programs)

One sitting each, 1-3 hours. These are the rungs between the boxes and the
Part C projects. Write each in assembly unless it says C++. Tag = what it proves.

## D-asm. Warm-ups — proves A1-A8
| # | Build | Proves |
|---|---|---|
| D1 | `strlen` | A1, A4 |
| D2 | `strcmp`, `memcmp` | A4, A7 |
| D3 | `memchr`, `strcpy` | A7 |
| D4 | `atoi` (string -> int) | A3 |
| D5 | `itoa` (int -> string), then a hex printer | A3, A7 |
| D6 | branchless `abs`, `min`, `max` | A4 (`cmov`, `setcc`) |
| D7 | binary search over a sorted array | A1, A4 |
| D8 | swap two elements, then a 3-element sort network | A2 |
| D9 | popcount, clz, ctz, next power of two, bit reversal | A3 |
| D10 | take and return a struct **by value** from C++ | **A5** |

## D-ds. Data structures in assembly — proves A5, A6, A15
The algorithm lives in `topic learning/`. Here it is pointers and cache.
| # | Build | Proves |
|---|---|---|
| D11 | singly linked list: push, pop, length | A5, A6 |
| D12 | doubly linked list: insert, erase | A5 |
| D13 | reverse a linked list, iteratively | A6 |
| D14 | stack on a fixed array | A1 |
| D15 | queue, then a ring buffer | A1, A3 |
| D16 | dynamic array with growth — your own `vector` | A5, B2 |
| D17 | hash map with linear probing | A3, A15 |
| D18 | binary tree insert + walk, recursive then iterative | A6 |
| D19 | **linked list vs flat array, same traversal, measured** | **A15** |

## D-sys. Syscalls, no libc — proves A0, B0, B1, B3
| # | Build | Proves |
|---|---|---|
| D20 | `cat` with raw `read`/`write` | B1 |
| D21 | `wc -l` | B1 |
| D22 | `cp`, handling **short reads** correctly | B1 |
| D23 | `hexdump` | B1, A3 |
| D24 | `echo` reading argv off the stack | A0 |
| D25 | `env` from auxv | A0, B0 |
| D26 | `sleep` via `nanosleep`; `touch` via `openat` | B7, B1 |
| D27 | a shell: `fork` + `execve` + `wait4` | B3 |
| D28 | a signal handler that survives `EINTR` | B3 |
| D29 | the same program twice: libc vs raw syscall, compare `strace` | B0 |

## D-file. Files — proves B1, B2, B7
| # | Build | Proves |
|---|---|---|
| D30 | read a file in 4 KB blocks, loop until EOF | B1 |
| D31 | `mmap` a file and sum its bytes; compare against `read` | B2 |
| D32 | directory walk with `getdents64`; a tiny `tar` | B1 |
| D33 | append-only log: `fsync` the file **and** the directory | B7 |
| D34 | two processes fighting over `fcntl F_SETLK` | B1 |
| D35 | `sendfile` / `splice` zero-copy file echo | B7 |

## D-net. Networking — proves B4, B5
| # | Build | Proves |
|---|---|---|
| D36 | `nc` clone: connect, pipe stdin to the socket | B4 |
| D37 | echo server, forking | B4, B3 |
| D38 | echo server, thread per connection | B4, B6 |
| D39 | echo server, `epoll` — same thing a third time | B5 |
| D40 | HTTP GET client that parses the status line | B4, R61 |
| D41 | UDP ping/pong with a timeout | B4 |
| D42 | pass an fd over a Unix socket (`SCM_RIGHTS`) | B4 |
| D43 | TCP echo server in **pure assembly** | A0, A5, B4 |

## D-conc. Concurrency — proves A12, B6, B6b
| # | Build | Proves |
|---|---|---|
| D44 | a counter with and without `lock` — watch it lose counts | A12 |
| D45 | spinlock, then futex mutex, then a condition variable | B6 |
| D46 | SPSC ring, then MPMC with `cmpxchg16b` (`-mcx16`) | B6b |
| D47 | false sharing: one counter, padded vs not, **measured** | A15, B6 |
| D48 | find a race with `-fsanitize=thread` on purpose | B6 |

---

# Time, and the minimum viable path

Honest estimate. ~220 boxes, 48 drills, 11 projects, plus ~7,000 pages of
book-length sources (SDM alone is ~5,000). **At an hour a day the whole thing is
12-24 months.** Plan for that or cut deliberately.

| Block | Rough cost |
|---|---|
| A00-A02 | 1 session each |
| A0-A09 | 1-3 hours a box |
| A10-A11, A16 | 2-4 sessions each |
| A12, A13, A15, A17 | multi-session; A13/A15 need the Intel box |
| B0-B8 | 1-2 sessions a box |
| Drills D1-D48 | 1-3 hours each |
| C8, C9, C11, C12 | 10-30 hours each |

**Minimum viable path — 80% of the value.** If time runs short, do only:
A00, A02, A0-A08, A12, A13, A15 · B0, B1, B2, B4, B5, B6, B8 ·
drills D1, D5, D10, D11, D19, D20, D22, D27, D36, D39, D44, D45, D47 ·
projects **C1, C5, C6, C10**. Everything else is depth on top.

# How to use this file
1. Read `progress.md` first. Say where I left off and what is due.
2. Ask what is due for review (w1 / w3 / w8). Clear the oldest first.
3. Then pick one unticked box. Teach it with the `socratic-tutor` skill.
4. Prompt: `"<box text>. Cite <its R ids>. Give me a file to build and step."`
5. Tick `learned` only at level 4+ and only when it has left a file.
6. Every question goes into the question bank with the `llb-question` skill.
7. End the session by writing `save state` into `progress.md`.

**A box is not ticked by a quiz.** The quizzer is the same agent that just
taught it, with the answer in front of it. Every tick must leave a file in this
folder:
- a `.s` or `.cpp` that builds and runs, or
- a measurement with the command that produced it, the date, and σ, or
- three written lines answering "what is it, how does it work, what breaks".

Projects C1-C12 and drills D1-D48 are the only real pass/fail gates.

Boxes marked **Intel box only** or **READ-ONLY** cannot be run on this laptop.
Study them on Compiler Explorer (R11), or do them on the Intel server.

The one box that belongs to both folders: A15's "node-per-`new` vs flat array".
`topic learning/` says which data structure; this folder says why it is slow.
