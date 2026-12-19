# Program planks: porting a C program unit by unit

A **program plank** replaces a C executable with Rust, one unit (one `.c`
file) at a time, while the program keeps everything a user, a script or a
peer can observe. Until the last unit lands, the executable is part C, part
Rust, linked by the C toolchain.

These rules are generic: any C daemon or command-line tool replaced by Rust.
The shared plank rules (seams through the C ABI, the oracle against the pure-C
build, memcheck, UB and the exceptions ledger, `no_std` and panics) live in
[`library-planks.md`](library-planks.md); this file says where a program
differs and adds what only a program has.

## When this applies

Apply this file when the answer to the **program-plank check** is yes: *does
the target build an executable?* Every mode of `c-to-rust-superpowers` (`new`,
`remediate`, `resync`) asks it at entry, beside the library-plank check. A
package can answer yes to both (a library and the daemon that ships with it):
each target is its own plank, and each follows its own file.

When it applies, each section below adds to the normal method. The plan names
which sections it used. The review gate runs `faithful-port-review`'s
**Program lens**, which checks these rules.

## The contract

The program's contract is its observable surface. The plan lists it per
program, and the oracle and the Program lens check every item:

- **installed path** (and any symlink or alias name the program checks in
  `argv[0]`);
- **argv** and its `getopt` parsing: the option string, long options, the
  order arguments are consumed, what an unknown or missing option does;
- **stdout and stderr bytes**, usage texts and error messages included;
- **exit codes**, on every path (normal return from `main`, `exit()`,
  `abort()`, a fatal signal);
- **files read** (config, ACL or policy directories) and their format;
- **sockets and other files created**: path, mode, owner, when they are
  created and removed;
- **signals**: which are caught, ignored or left default, and what each
  handler does;
- **log lines**: syslog or the project's logging calls, with level, facility
  and text;
- **wire and IPC behaviour**: every message the program sends or accepts,
  with fds passed, ordering and timing;
- **environment and fds across `exec`**: every environment variable the
  program reads, sets or clears, and every fd an exec'd child (or the program
  itself, re-exec'd) inherits or is passed, with its `FD_CLOEXEC` state;
- **generated binary artefacts**: a program the binary builds and hands to
  the kernel or a peer (a seccomp BPF filter, an eBPF program), byte for byte
  (*Oracle*, generated artefacts).

**Met by calling the same C.** The Rust calls the C the program called,
through the C ABI: libc `getopt`/`getopt_long`, `printf`/`fprintf`, `exit`,
`signal`/`sigaction`, `syslog`, and the project's own logging and helper
library calls. The format strings are the C's, byte for byte. No Rust
argument parser and no Rust formatter (`clap`, `format!`, `core::fmt`
writers): they change parse quirks and bytes the contract fixes. Stable Rust
calls a C variadic (`printf`, `syslog`) directly through its bindgen
declaration; a variadic the program *defines* stays C in a shim (catalog §24).

## Crate layout

- **One crate per program**, a `staticlib`, with its own `PORTING.md` (the
  plank's project rules and mirrored C behaviours), `DIVERGENCES.md`,
  `ported-units` and oracle.
- **When the program shares a source package with a library plank**, the
  program crate is a member of the library plank's Cargo workspace: one
  `vendor/`, one `Cargo.lock`, one reference pin (`REFERENCE.md` gains a
  reference set per plank). The library's own files do not move.
- **Several artefacts from one package** (several executables, or
  executables plus a shared object another program loads, e.g. by
  `LD_PRELOAD`): one Cargo workspace per package, and in it
  - one `staticlib` per executable, each with its own `PORTING.md`,
    `DIVERGENCES.md`, `ported-units` and oracle;
  - one `rlib` for the C units more than one executable compiles. A global
    such a unit reads but each executable defines (a `debug` level, a log
    handle) stays `extern` in the `rlib`, so each executable binds its own.
    A shared unit flips in every executable that compiles it at once;
  - a shared object as a `staticlib` the C toolchain links SHARED
    (`add_library(SHARED)` or the build system's equivalent) with a version
    script made from the C `.so`'s defined `.dynsym` (`library-planks.md`
    *Export list*). A rustc `cdylib` leaves the crt's `_init`/`_fini` that the
    C `.so` exports out of `.dynsym`; a `staticlib` linked with no version
    script exports all of `core`. Not `-Wl,--exclude-libs,ALL`: it also hides
    the object's own `#[no_mangle]` exports once their unit is Rust. The rest
    of the link follows `library-planks.md` *Link shape*, plus the
    `rust_eh_personality` stub if the import shows up undefined. Gate it
    as a library plank's `.so` (`library-planks.md` *Release gates*) and also
    hold its imported (undefined) `.dynsym` equal to C's: a preloaded object's
    imports are part of what it does to its host.
- **The reference set** covers the program's `.c` files and private headers,
  the build lines that compile and link the executable, the upstream tests
  that run it, and any shipped config or init files it reads.

## Mixed executable build

### Build plumbing (first commit of every program plank)

1. **The program's own build system owns the link**, as for a library plank:
   CMake, Make or meson calls cargo for the staticlib (target triple from the
   C toolchain) and links the executable itself. Installed path unchanged.
2. **The knob:** one cache variable per plank (one CMake cache variable, or
   the build system's equivalent), with the three states of the library knob:
   - *empty*: pure C, no Rust toolchain needed (the reference build);
   - `none`: the Rust plumbing links an empty staticlib and drops no `.c`;
   - a unit list: those units in Rust.
   Each plank's knob toggles alone, so CI can pair a C library with a Rust
   program and the reverse.
3. **Identity check:** the `none` build passes every release gate and the
   oracle. Done when `none` is green and committed.

### Link point

- **Ported units drop from the executable's sources,** or from the internal
  static library the executable is built from when upstream builds one. Link
  the Rust staticlib where those sources were, so every consumer of that
  internal library (the executable, an upstream fuzz or test target) gets it.
- **Link shape:** `-Wl,--whole-archive librs_units.a -Wl,--no-whole-archive
  librs.a -Wl,--gc-sections`. `--whole-archive` keeps a symbol no C file
  references yet (a constructor, `main`); `--gc-sections` is the only
  trimming, since a gcc C build and an LLVM Rust build get no cross-language
  LTO. No version script: an executable exports nothing on purpose.
- **Whole-archive the crate's own object only.** `librs_units.a` holds just
  the staticlib members named after the crate (`ar t librs.a`, keep
  `<crate>-*`, `ar x` + `ar qcs`, a small build step after cargo); the full
  `librs.a` follows as a plain archive, so compiler_builtins members load only
  when a unit references one. Taken whole, compiler_builtins' weak libm names
  (`fmaf128`, `ceilf128`, `fma`, ...) survive `--gc-sections` in GNU ld
  whenever a loaded DSO defines them (glibc libm through any `DT_NEEDED`,
  musl's libc); lld drops them. ubusd's `none` build measured 1.63× stripped
  whole-archived, 1.00× this way.
- **`rust_eh_personality`:** the prebuilt compiler_builtins is built
  panic=unwind, and its `.eh_frame` names `rust_eh_personality`. A `.so` link
  leaves it undefined; an executable link fails on it as soon as one
  compiler_builtins member is linked. Define it in the crate as an abort
  (panic=abort never unwinds, so it is never called):

```rust
#[cfg(not(test))]
#[no_mangle]
extern "C" fn rust_eh_personality() -> ! {
    extern "C" { fn abort() -> !; }
    unsafe { abort() }
}
```
- **`main`:** while the unit holding `main` is C, `main` is C. Once that unit
  is ported, the Rust defines it, run by the C toolchain's crt:

```rust
#[cfg(not(test))] // the cargo test harness defines its own `main`
#[no_mangle]
pub unsafe extern "C" fn main(argc: c_int, argv: *mut *mut c_char) -> c_int
```

  Keep `envp` if the C took it. No `#![no_main]` wrapper, no Rust `fn main`:
  the crt start-up and the C's exit path stay the C's.
- **Weaken `main` in the whole-archived object.** The crate object rides into
  every program that links the internal library (*Link point*), so a strong
  `main` fails any other program with its own (an upstream fuzz target's
  libFuzzer `main`, an oracle driver) with `multiple definition of 'main'`.
  Upstream built the `main` unit outside the library; a weak `main` restores
  that: a program with its own `main` keeps it, the executable with none takes
  the Rust one. Stable Rust cannot mark it weak (`#[linkage]` is unstable;
  `global_asm!(".weak main")` fails "changed binding to STB_GLOBAL"), so the
  build step that makes `librs_units.a` runs `objcopy --weaken-symbol=main`
  on it. Not observable: `main` is in no `.dynsym`.
- **libc data read by copy relocation.** A C unit that reads a libc data
  object (`stderr`, `optarg`, `environ`, ...) compiled non-PIC into a PIE
  (gcc's x86_64 default) gets a copy relocation, which *defines* that object
  in the executable's `.dynsym`. Rust reaches extern data through the GOT and
  defines nothing, so the exports gate (*Release gates* 2) fails with
  `-OBJECT GLOBAL DEFAULT stderr@GLIBC_2.2.5`. Read each such object through
  a one-line C accessor (`FILE *rs_stderr(void) { return stderr; }`) compiled
  by `build.rs` with the C units' own flags and no `-fPIC`: the access is
  then the C toolchain's on every target, a copy relocation where the C's is
  one and the GOT where it is not. List the libc data each unit reads in the
  plan.

### Asm and variadic shims

Top-level `__asm__` blocks in the C (code injected into another process, a
trampoline, a hand-written syscall stub) and the per-arch macros they need stay
in a small C shim file, compiled in every knob state, with the C's flags. The
Rust unit `extern`s the labels the asm defines. The asm text stays the C's on
every architecture, so nothing needs re-verifying on targets CI does not run.
Phase 2 keeps it there too (*Phase 2*, step 6). A variadic the program
*defines* lives in the same kind of shim (catalog §24).

### Constructors

A C `__attribute__((constructor))` function ports as an `extern "C" fn` with
the same body, placed in `.init_array` by a static:

```rust
// C: foo.c:foo_init
extern "C" fn foo_init() { /* same body */ }

#[used]
#[link_section = ".init_array"]
static FOO_INIT: extern "C" fn() = foo_init;
```

`#[used]` plus `--whole-archive` of the crate object (*Link point*) keep
it through `--gc-sections`. Constructor
order across translation units follows link order, which the port changes
(the unit leaves the C object list and joins the staticlib). The plan lists
every constructor and states either that their order does not matter (each
touches only its own unit's state) or the order the C link gives and how the
mixed link keeps it. A constructor priority (`constructor(N)`) ports as
`.init_array.N` with `N` zero-padded to five digits.

### Seams and globals

- **Every cross-unit call goes through the `extern "C"` symbol,** Rust to
  Rust included, exactly as for a library plank: then any C/Rust mix links
  and runs, and each mix is an oracle configuration.
- **Globals:** the unit whose `.c` defined a global `#[no_mangle]`-defines it
  in Rust (`static mut`, the C type from bindgen, the C initial value). Other
  units, C or Rust, reach it through the private header's `extern` declaration
  via bindgen, through raw pointers and `&raw const`/`&raw mut`. Never form a
  `&`/`&mut` to a global another unit can write.
- **File-local statics** (C `static` at file or function scope) stay private
  to the crate, in a `Global<T>` cell type the crate owns, reached through
  raw pointers.
- **Symbols stay local to the executable.** The release gate below catches a
  Rust symbol leaking into `.dynsym`.
- Collapsing the seams into Rust paths is Phase 2 (*Phase 2*, step 2).

### Runtime

`no_std` by default, as in `library-planks.md` *Runtime and panics*:
`#![cfg_attr(not(test), no_std)]`, `panic = "abort"` in dev and release, a
`panic_handler` that calls libc `abort()`, libc through the vendored `libc`
crate or bindgen, no `alloc` crate. The reason is specific to programs: the
contract already goes through libc (`getopt`, `printf`, `exit`, `signal`), so
std buys nothing and costs a large share of a small executable.

**Panic in PID 1.** No special path: the `panic_handler` calls libc `abort()`
in every binary. In PID 1 the outcome depends on the libc. musl's `abort()`
blocks signals and then crashes, so init dies and the kernel panics
("Attempted to kill init"). glibc's ends in a faulting instruction, which on
some versions enters a `SIGSEGV` handler the C installed. Plan for the kernel
panic: either way a Rust panic does not take the C's own crash path (a
`SIGSEGV` handler that logs and reboots, say) the way the C reaches it. A
member that runs as PID 1 says so in its `PORTING.md`. `overflow-checks` stay
on, unless the size gate forces `false` in both profiles and the plan records
it (`library-planks.md` *Overflow must not depend on the build profile*).
With them on, every C unsigned operation that can wrap must use `wrapping_*`:
a missed one is a kernel panic where the C wrapped.

### Signal handlers and fork children

The rule below binds **new** handler code. A faithful port of a C handler that
is not async-signal-safe (it calls `ulog`, `printf`, or runs a whole shutdown
path) mirrors the C call for call. So does a post-`fork` child that calls
non-async-signal-safe functions before `exec` (`getpwnam`, `initgroups`,
logging) when the parent is multithreaded at the `fork` or the C uses
`vfork`. Each such handler or child gets an exceptions-ledger entry naming
the C line. In a single-threaded parent the `fork` child is ordinary code and
needs no entry. Phase 2 leaves a mirrored handler as Phase 1 left it; only a
Resync that brings upstream's change alters it (*Phase 2*, step 5).

A handler is an `extern "C" fn(c_int)` installed through libc `signal` or
`sigaction`, as the C installs it. Its body calls only async-signal-safe libc
(`write`, `_exit`, and the rest of POSIX's list) and reads only `Global<T>`
values set before installation (typically a self-pipe fd). It never touches
std, never panics (no indexing, no `unwrap`, no checked arithmetic that can
trap) and never allocates. A handler that sets a flag uses the C's type
(`volatile sig_atomic_t` → a volatile write through a raw pointer, or an
atomic of the same width). `SIG_IGN` and `SIG_DFL` dispositions are set with
the same libc call at the same point as in the C.

### Release gates

Run on **every unit**, against the pure-C build of the same program from the
same CI run:

1. **Linkage:** the `DT_NEEDED` list equals C's.
2. **Exports:** the defined `.dynsym` symbols equal C's. A PIE exports almost
   nothing, so an extra symbol is a leaked Rust or compiler-builtins symbol.
   A *missing* `OBJECT` libc symbol (`stderr`, `optarg`) is a copy relocation
   the C had and Rust's GOT access does not: route the read through a C
   accessor (*Link point*, libc data). The gate does not see `main`, so a
   duplicate `main` shows up only as a failed link of another program on the
   internal library (*Link point*, weaken `main`): build all of them.
3. **Size:** the whole stripped executable ≤ the plan's budget × C's
   (1.25× unless the plan sets another). Executables move in page-size steps,
   so a small program's ratio jumps; a step over the budget is a ledger
   decision, not a looser number.
4. **Oracle** green.

No imports gate: the imported symbol set changes legitimately as units move
(a Rust unit may call a libc function by a different name than an inline C
did). At **release**, also run the oracle on the cross target.

## Oracle

The counterpart is the pure-C build of the same program, run live. Follow
`library-planks.md` *Oracle* (expected output comes from the C build at the
pinned SHA; coverage check before porting a unit; valgrind memcheck against
the C baseline), with these program-specific points:

- **Drive the program from outside:** argv, stdin, its socket or IPC peer,
  config and policy files, signals. Capture stdout, stderr, exit status, log
  lines, created files and their modes, and the wire traffic.
- **Canonicalise only what the C makes nondeterministic** (random ids, pids,
  timestamps), and do it the same way for both builds, preferably by
  interposing the source (an `LD_PRELOAD` shim over `getrandom` or `time`).
  The Rust must call that source through libc so the shim still interposes.
- **Observe resources,** not only output: the fd table (`/proc/<pid>/fd`)
  across a scenario, and memcheck over the long-running process.
- **Environment and fds across `exec`:** capture the environment
  (`/proc/<pid>/environ`) and the fd table with `FD_CLOEXEC` state
  (`/proc/<pid>/fdinfo`) of every exec'd child, for both builds.
- **Generated binary artefacts** are compared byte for byte, C vs Rust, by a
  unit differential that dumps the instructions (an `LD_PRELOAD` shim on
  `prctl` and `syscall`, since `seccomp` and `bpf` have no libc wrapper, or a
  test driver calling the builder). Canonicalise the map fds an eBPF program
  embeds, the same way for both builds. Behavioural checks run on top where
  the artefact can be loaded.
- **Function reach:** before porting a unit, show which of its functions the
  scenarios execute (coverage or a breakpoint trace). An unreached function
  gets a scenario, green on pure C first, in its own change.

## Resync: the program-contract diff

A resync of a program plank (`c-to-rust-superpowers` `resync` mode) adds one
step to the library resync: diff the **program contract** between the old and
new pin, and record it in the resync change:

- `getopt` option strings and long options;
- usage and error text, and every other format string the program prints;
- exit codes;
- socket, config and other file paths, modes and owners;
- the format of every config or policy file it reads;
- signals caught, ignored or defaulted, and what each handler does;
- environment variables read, set or cleared, and fds passed across `exec`.

A change in any of these is an actionable item even when no ported function
body changed, and the smoke or probe test that checks the installed program
is updated in the same change.

## Phase 2

`c-to-rust-port`'s Phase 2 (churn-gated idiomatic upgrade) applies. This
section adds what is specific to a program plank. Phase 2 starts once every
unit of every executable in the plank is Rust and the faithful gate is green
against all-Rust.

1. **Re-measure churn at the start.** Against the pin current when Phase 2
   starts, count each ported `.c` file's upstream commits in the 2 years
   before the pin's commit date:
   `git log --oneline --since=<pin date - 2y> <pin> -- <file>.c | wc -l`.
   A file over the threshold (default: more than 20) is **hot**. Record each
   hot file's count, the pin and the date in its member's `PORTING.md`. The
   Phase 2 items' scope lines follow this list, not one measured earlier.
   The shared-units `rlib` has no `PORTING.md` of its own: every executable
   that compiles a shared unit records it, and the unit counts as PID 1 code
   if any of them runs as PID 1.
   Hot files get the seam collapse and the `[D-light]` swaps only (`Option`
   over NULL, slices, the safe library wrappers at call sites):
   their file statics stay `Global<T>`, structs embedding a C library's
   members stay raw-pointer, and the control flow keeps mapping line for
   line. Cold files may take `[D-mod]` and `[D-heavy]` changes, each with a
   `// C:` anchor.
2. **Seam collapse and knob retirement.** The first item per executable
   shrinks its per-unit knob to none/all: the oracle compares the pure-C
   build with all-Rust, and per-unit mixes end with the faithful phase.
   Then cross-unit `extern "C"` calls become Rust paths, and shared
   `#[no_mangle]` globals become owned state (cold files) or crate-path
   access (hot files). A symbol the C ABI still needs (`main`, a
   constructor, a callback a C library calls, a symbol another artefact
   `extern`s) keeps `extern "C"`. The release gates still hold.
3. **Library planks stay behind the C ABI.** The libraries the program links,
   its own library planks included, stay linked through their C ABI, so
   Phase 2 works over the C or the Rust library alike. Thin safe wrappers
   (timers, fd watchers, child processes, buffer builders, IPC objects) live
   in the shared-units `rlib`, and each executable adopts them call site by
   call site, so a wrapper lands in the `rlib` before its first adoption.
   Linking a library as a Rust crate needs that library's own
   Phase 2 first.
4. **`alloc` over libc.** Still `no_std`, plus the `alloc` crate with a
   `#[global_allocator]` whose `GlobalAlloc` calls libc `malloc`/`free`
   (`posix_memalign` when the alignment exceeds `malloc`'s). Allocation
   failure reaches the `panic_handler`, which aborts: one allowed site in the
   panic lint (step 7), and in PID 1 a kernel panic (*Panic in PID 1*).
   `Box`, `Vec` and `String` are allowed for owned state within the size
   budget. Where the C handles the allocation's failure (a NULL check that
   returns an error or logs), the swap turns that path into an abort: each
   such swap gets a DIVERGENCES entry naming the C line, and in PID 1 it is
   not allowed (that allocation stays libc `malloc` with the C's check).
   Memory the C frees, or hands to a C library that frees it, still comes
   from libc `malloc` at the C's call.
5. **Contract frozen; by-products ledgered.** The program contract stays
   byte for byte on the oracle. A **flaw** is C behaviour observable through
   a contract item (a truncated time, a `kill(-1)`, a comparison
   that skips bytes, a handler that is not async-signal-safe): it stays
   mirrored, fixed only by a Resync that brings upstream's fix. A self-pipe
   in place of a mirrored handler is such a fix (it adds fds to the table
   and moves the handler's work), so Phase 2 does not make it. A
   **by-product** is a change an idiom brings with it that no contract item
   can observe (RAII ending an error-path memory leak; the oracle's memcheck
   leak count may fall, never rise): each gets one DIVERGENCES entry, naming
   the item and the C line.
6. **Special targets.** Asm for architectures CI cannot run stays in the C
   shim, with no `global_asm!`. A generated binary artefact (BPF, eBPF) may
   move to a typed instruction builder only if its byte differential stays
   equal; otherwise it stays faithful.
7. **Item shape and gate.** One **upgrade kind** per item. The kinds are
   knob retirement, seam collapse, library-wrapper adoption, `alloc`
   adoption, and each catalog § swap on its own (§1 NULL→`Option`, §13
   slices, and so on). The item's scope line names its kind. A kind lands
   across every executable before the next kind starts, leaves first: an
   executable that shares no unit with another, then the ones that share
   units, then the shared-units `rlib`'s own units (new wrappers go in
   earlier, step 3). So a regression bisects to one item.
   Each item passes the full faithful gate against all-Rust (oracle with
   function reach and artefact differentials, release gates, panic lint) and
   `faithful-port-review`'s *Phase 2 on a program plank* checks. The **panic
   lint** is the plank's CI check, named in `PORTING.md`, that the Rust has
   no panic site outside the allowed list `PORTING.md` keeps (no `unwrap`,
   `expect`, panicking `a[i]` indexing or plain arithmetic on a C-derived
   integer; ledgered `ub-trap` sites are on the list). If the plank has no
   such check yet, the first Phase 2 item adds it.
   An item past about 1,500 changed lines lands as several changes cut along
   the faithful unit order.

## Project rules go in PORTING.md

Rules about one program (its specific hazards, the oracle's scenario list, a
mirrored upstream bug, constructor order) go in that plank's `PORTING.md`,
not here. This file stays generic.
