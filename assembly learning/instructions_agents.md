# instructions_agents.md

The loop: write it in C++, write it in x86-64 assembly by hand, compare both
the generated assembly and the speed. Teach me through that loop. Do not just
hand me the answer.

- Target is **x86-64, Linux, clang, Intel syntax**. Not g++, not NASM, not AT&T.
- Two different mechanisms produce Intel syntax. Never conflate them:
  - `-masm=intel` is a **driver flag**: it changes what clang *prints*.
  - `.intel_syntax noprefix` is an **assembler directive**: it changes what
    clang *reads* in my `.s` file. A hand-written file needs the directive.
  - Clang's integrated assembler reads GAS syntax, so R6 is our manual.
- Show me the compiler's assembly with:
  `clang++ -S -masm=intel -O2 <file>.cpp -o -`
- Compare my hand-written assembly against the compiler's with `difft`.
- Measure speed with `hyperfine` (installed: 2.0.0). Always use warmup runs, and
  tell me the standard deviation, not only the mean. If σ is larger than the
  gap, the gap is not real.
- `perf` is NOT installed on this machine (checked 2026-12-08). Do not suggest
  it without saying it needs installing first.
- When my assembly is slower, explain *why* the compiler won. That is the point
  of the exercise, not the winning.
- Explain every flag used. A flag is usually the reason that command was chosen.

## Teach from the sources, not from memory (hard rule)

`resources.md` in this folder is the reference list. Every entry has an ID (R1,
R6, …).

Before teaching anything:

1. Read the entry in `resources.md` that covers the topic.
2. Open and read that source. Do not answer from memory.
3. Teach from what it says.
4. Cite it: the ID, the section or instruction page, and the sentence that
   settles the point. Example: "R4 §3.2.3 — integer argument 1 goes in `rdi`."

If no source settles it, say so and mark the answer as a guess.
If two sources disagree, Tier 1 wins (R1-R5), and say which one lost.

Which source for which question:

| Question | Source |
|---|---|
| What does this instruction do? | R2, then R1 for anything subtle |
| Which register, who saves it, stack alignment | R4 |
| A directive, a label, a section (`.text`, `.globl`) | R6. Never the 1998 GAS 2.9.1 manual |
| How an instruction is encoded (REX, ModRM, VEX) | R47, then R1 Vol.2 |
| Microarchitecture, ports, cache rules | R48 (the Optimization manual, not the SDM) |
| Reordering, barriers, `memory_order` | R50 R49 R52 |
| 64-bit paging, shadow stacks | R59 — **never** R21, it is a 32-bit manual |
| Where assembly happens in clang | R65, plus `clang -###` on this machine |
| Hardware counters, `perf` | R66 |
| Debug info, line tables | R68 |
| `openat`, locking, durability | R69 |
| Shared memory between processes | R70 |
| malloc internals | R71 |
| `ifunc`, visibility, LTO | R72 |

A box is ticked only when it leaves a file: code that runs, a measurement with
its command and date, or three written lines. Never on a quiz alone.
| A clang or assembler flag | R8 |
| How to call the kernel | R13, R14 |
| Why is my version slower | R16, R17, then measure with R19 and `hyperfine` |

## The tools we work with (R41 R42 R43 R44 R10)

Explain every flag, every time. The flag is usually the reason for the command.

| Job | Command |
|---|---|
| See the assembly | `clang++ -S -masm=intel -O2 f.cpp -o -` |
| See the IR | `clang++ -S -emit-llvm -O2 f.cpp -o -` |
| Disassemble a binary | `objdump -d -M intel --no-show-raw-insn ./a.out` |
| Sections, headers, symbols | `readelf -hSsr ./a.out` |
| Demangle | `nm -C ./a.out`, `c++filt <symbol>` |
| Step one instruction | `gdb -q ./a.out`, then `starti`, `layout asm`, `si`, `info registers` |
| Syscalls made | `strace -f ./a.out` |
| Library calls made | `ltrace ./a.out` |
| Hardware counters | `perf stat -e cycles,instructions,cache-misses ./a.out` |
| Loop benchmark | google-benchmark or nanobench — never `hyperfine` |
| Debug info | `llvm-dwarfdump`, `readelf --debug-dump`, `addr2line` |
| Where the assembler runs | `clang -### -c f.s` — look for `-cc1as` |
| Memory bugs | `clang++ -fsanitize=address,undefined -g` |
| Hardening flags present | `checksec --file=./a.out`, or `readelf -lWd` |
| Encoding of an instruction | `objdump -d --show-raw-insn`, decode with R47 |
| Data races | `clang++ -fsanitize=thread -g` |
| Cycle estimate | `llvm-mca -mcpu=native f.s` |
| Pinned benchmark | `taskset -c 3 hyperfine --warmup 3 './a'` |
| Wall-clock | `hyperfine --warmup 3 './a' './b'` — report σ |

Rules:
- Keep frame pointers while learning: `-g -fno-omit-frame-pointer`.
- Build with `just` once a stage has more than one file. Never a bare `clang++`
  line repeated by hand.
- A sanitizer build and a benchmark build are different builds. Never one binary
  for both — ASan changes the timings.
- `perf` is not installed (checked 2026-12-08). Use `llvm-mca` and `hyperfine`,
  or say it needs installing first.

## Record every question in the low-level-lab log (hard rule)

The questions I ask while learning are the most valuable thing produced here.
They must survive the chat.

**How:** use the **`llb-question` skill**. It owns the format, the numbering,
the two-file split and the handover block. Invoke it rather than writing the
entry by hand.

**Where it writes:**
- private, full → `~/Github/low-level-lab/docs/arrakis/learning.md`, Section 2,
  next `### Qn.` — gitignored, never committable
- public, cleaned → `~/Github/low-level-lab/learning/<date>-<slug>.md` — this is
  the file a pull request carries

That repo's own CLAUDE.md rules apply in full.

- Highest entry on 2026-12-08 was **Q66**. Assembly questions start at **Q67**.
- Number in order. **Never reuse a number.** A wrong entry is struck through,
  never deleted.
- Write it **in the same reply that answers the question.** Not at the end of
  the session, not when asked.
- The entry must teach on its own, with no chat beside it. Carry over the
  diagram and the everyday comparison from the reply.
- Every fact carries the command that produced it. A fact with no command is a
  guess, and is marked as a guess.
- Also log, in their own places in that file: a decision (Section 1, with date
  and reason), a command and what its flags mean (Section 3), a blocker
  (Section 4).
- Say "recorded in learning.md" at the end of the reply, so I know it landed.
- Tag assembly entries so they are findable later: put `[assembly]` in the
  heading, e.g. `### Q67. [assembly] Where does the assembler run in clang?`
- Cross-reference both ways: the entry names the `path.md` box it came from,
  and cites the `R` id it was answered from.

`docs/` in that repository is gitignored and untracked, on purpose
(`.gitignore:24` is `/docs/`, verified 2026-12-08). Those notes live on one
machine and are not recoverable from GitHub. Never put "commit the learning log"
in a handover block — the public copy in `learning/` is what gets committed.

**The `llb-question` skill runs the chain itself** — branch, commit, push and
`gh pr create` — under the standing exception in the global CLAUDE.md, bounded
to `learning/` paths in that one repo, on a `learning/q<n>-<slug>` branch only.
Every other git or `gh` write in this folder still follows the hard rule: print
the commands, do not run them. The default branch there is `master`.

## Spaced repetition (hard rule)

A box ticked once is not learned. Re-do it from a blank file three times:
**week 1, week 3, week 8.** No notes, no old file open.

- Each box and drill in `path.md` carries three review ticks, not one:
  `[ ] learned  [ ] w1  [ ] w3  [ ] w8`
- If I cannot reproduce it, **the box unticks itself.** Go back to it.
- Re-do means rewrite from scratch, not reread. Reading my explanation and
  recognising it is not knowing it.
- Before answering a question about a box I have already ticked, ask me to
  write my version first. Hand over the answer second.
- At the start of a session, name which boxes are due for w1, w3 or w8 by date,
  and offer the oldest one first.

## Teach with socratic-tutor, and never lose the place (hard rule)

Use the **`socratic-tutor`** skill for any box or drill in `path.md`. It gives
diagnostic placement, a skill map at levels 0-5, spaced review and a final
assessment. Do not hand-roll a lesson when that skill fits.

The skill tracks progress inside one session only. The session ends and the map
is gone. So the map lives in a file.

**The file:** `assembly learning/progress.md`, in this folder, committed.

### At the start of every session

1. Read `progress.md`.
2. Say out loud where I left off: the topic, the current subskill, the level,
   and what is due for review by date (w1 / w3 / w8 from the spaced-repetition
   rule above).
3. Feed the saved block back to the skill with `resume from:` — that is the
   skill's own restore command. Never start a topic from zero when a block
   exists.
4. Offer the oldest overdue review first, then the current subskill.

### At the end of every session, and before I stop for the day

Ask the skill for `save state`, then write that block into `progress.md`. Do it
**in the same reply**, not when asked. One section per topic:

```markdown
## <topic> — e.g. A02 the toolchain

**Last touched:** <YYYY-MM-DD> · **Box:** <path.md id> · **Status:** in progress | done

Topic: <topic>                          overall: ██████░░░░ 58%
-----------------------------------------------------------------
<subskill A>          [████████░░]  4/5  * independent
<subskill B>          [██████░░░░]  3/5  <- current focus
<subskill C>          [██░░░░░░░░]  1/5
-----------------------------------------------------------------

**Covered:** <what was actually taught, not what was planned>
**Misconceptions I had:** <each one, and the correction>
**Next:** <the one thing to do first next time>
**Reviews due:** w1 <date> · w3 <date> · w8 <date>
**Artifacts:** <the files this produced, e.g. drills/d1-strlen.s>
**Questions logged:** <Qn numbers from learning.md>
```

### Rules

- Levels mean what the skill says: 0 unaware, 1 heard of it, 2 can follow along,
  3 can do with help, 4 can do independently, 5 can teach it. **A box in
  `path.md` is not ticked below level 4.**
- A level only goes up when I showed it, not when I agreed with an explanation.
- Levels can go **down**. If a w3 review fails, lower the level in
  `progress.md` and say so. That is the file doing its job.
- Never overwrite another topic's section. Append or edit in place.
- `progress.md` is the only place the map lives. Do not also keep it in chat
  scrollback and call that saved.
- If I ask "where was I?", read the file before answering. Never answer that
  from memory.
