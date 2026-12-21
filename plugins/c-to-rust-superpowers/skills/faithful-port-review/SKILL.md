---
name: faithful-port-review
description: Use when reviewing, finishing, or sweeping a faithful port — code translated from a known-good reference implementation (C/Rust driver, filesystem, storage engine, protocol, codec, or algorithm) into another language — before it merges or runs against its real counterpart (device/silicon, disk/on-disk format, peer, or production). Triggers include a port bug that escaped review, a merge resolution between ported branches, "faithful port", "ported from FreeBSD/Linux/OpenZFS", driver or filesystem bring-up, a port whose mock/device-free tests are green but is unproven against the real device/disk/peer, checksum/endianness/wire-format fidelity, sweeping an existing ported codebase for latent reference divergences, or "the diff is the bug".
---

# Faithful-Port Review

A faithful port's **reference is the spec**. Every divergence from the reference
is a bug until a *written* reason says otherwise (fixed, justified in an
exceptions ledger with evidence, or a numbered tracking issue — never just a
plausible-sounding comment).

**Core principle: a green test suite proves the port matches the *mock's*
assumptions, not the *real counterpart's*.** The "real counterpart" is whatever
the port is checked against in production — a device/silicon, a disk and its
on-disk format, a network peer, the kernel, or a concurrent producer. Mock-based
tests are written by the same person who wrote the port, against the same mental
model. They cannot catch a divergence that both the port and the mock share.
**This review is the check the mock cannot be** — so it is worth running even when
every test is green, and *especially* then.

**Know which kind of mock you have — it bounds what green means.** A mock is
either a **passive stub** or an **FSM of the counterpart**, and most are stubs. A
passive stub records the calls, completes every operation *instantly and
successfully*, and replays *hand-scripted* responses the test author pre-queued.
It verifies only **"did the port emit the right sequence of calls"** — never
**"would the real counterpart accept and act on them."** So it is blind to exactly
the failures this review hunts: a fire-and-forget send it completes `ok` for free
(class 1 — the counterpart never actually received it); a command issued in the
wrong state it swallows without complaint (class 4); an out-of-order or malformed
request it happily "succeeds." A **real** device-free oracle is an FSM model of the
counterpart — its states, transitions, and preconditions **derived from the
reference's assumptions and the captured transcripts** (the transcript *is* the
observable contract) — that completes an operation only once it is genuinely
delivered, emits results/events **only** on valid input from the right state, and
**rejects** out-of-state or malformed input. Until such an oracle exists, treat a
green stub-backed suite as "we called the sequence," not "the counterpart would
accept it," and require a real-counterpart (silicon / disk / peer) check for any
timing, delivery, or state-dependent change.

This review supplements a normal code review (see superpowers
`requesting-code-review`); it does not replace it. Run it as the review stage of
a faithful-port task, before silicon/merge, and as a standalone **sweep** over an
existing ported codebase.

## As a review gate

This skill is the **review rung of `c-to-rust-superpowers`**. Dispatch it via the
sibling `faithful-port-reviewer.md` template to a **fresh subagent given only the
diff + `{C_REFERENCE_MAPPING}`** (plus the unchanged wiring the unit relies on) —
no porter prose, no commit message — so it must re-derive the C independently.
The diff travels as a **diff-only file**, never pasted inline and never as
subagent-driven-development's review package, whose `git log --oneline` carries
the porter's commit subjects. Its other entry is `remediate` (**sweep mode**),
which audits a whole existing port rather than a single diff.

A **merge resolution** is a diff of its own. When two ported branches meet
(an integration branch, a lane merged onto a moved base), the resolved hunks
were written by neither branch's author and reviewed by neither branch's
reviewer, and semantic conflicts merge clean: one side changes a signature,
a count or a fixture default the other side's new code relies on. Gate the
resolution: hand the reviewer `git show --remerge-diff <merge>` (the
resolution against the automatic merge) plus each side's new callers of
anything the other side changed.

An **escape** — a port bug found after its code passed this review — runs
the escape method in [`escapes.md`](escapes.md): re-review the fix with its
callers, sweep the codebase for the same shape, and record which class let
it through.

## The one move that defines this review

For every behavior, **re-derive the reference independently — do not trust the
port's own account of it.** The port's doc-comments, commit message, and tests
all encode the author's model. If that model is wrong, they are wrong *together*
and consistently. So:

- Open the reference yourself. Read the actual function, not the port's citation
  of it.
- Ask "does this match the **real reference / counterpart**?" not "does this match
  the cited line / pass the mock?"

## The six recurring bug classes (grounded in real production failures)

Each class is its **generic principle** — the lens is the same whether the real
counterpart is a device, a disk, a peer, the kernel, or a concurrent producer. The
per-domain instances below are *hooks, not limits*: recognize the **shape**, then
find your domain's version. Do not dismiss a lens because your port has no
hardware — *every* port has all six.

| Class | Generic principle (and why green tests miss it) | The catch |
|---|---|---|
| **1. Mock-masked timing / ordering / failure** | The mock collapses the counterpart's real *temporal and failure behavior* — it resolves synchronously, in submission order, always succeeding. A wait/poll/retry loop, an ordering assumption, or an error path that is correct against the mock breaks when the real side is slow, reorders, fails transiently, or returns partial. **Sub-case with no visible loop — implicit synchrony / substrate-guarantee gap:** the reference's wait isn't a loop you can review; it's *baked into a synchronous/blocking API* (`usb_bulk_msg`, `wait_event`, a mutexed call, `dma_sync`) and provided *for free* by its platform (IRQ-driven completion, cache coherence, a memory barrier the arch emits, zeroed memory). A 1:1 map to an **async** port primitive (`submit`/non-blocking) *looks* faithful — one call → one call, nothing dropped — but silently converts synchronous → asynchronous, and your substrate (polled / IRQ-less ring, weak memory model, no coherence) does **not** restore the guarantee. | Every wait / order / error path: still correct if the result arrived *later*, *out of order*, *failed once*, or came back *short*? Compare the budget + retry to the reference's. **And: is any reference call blocking-by-API but rendered async in the port?** If so the port must re-materialize the wait (pump + wait-for-completion / barrier); the diff won't show it and the mock (instant completion) can't fail on it. **And the drain:** before every release, export, unload or hand-off, the reference drains or waits on something (a taskq, a refcount, a pending eviction, an in-flight I/O). Is each such drain ported on every path that releases — including a hand-off path the port added? A missing drain passes every test that never races the release. |
| **2. Wrong reference variant / dispatch** | The port is byte-faithful to implementation `X` and cites `X`, but the path THIS object / config / platform actually takes binds `Y`. Tests assert against `X`; nothing checks that `X` is the one that runs. | Trace the real dispatch — ops vtable, type-tagged switch, feature-flag gate, endianness / version variant — to the function THIS case binds. Verify against `Y`, not the cited `X`. |
| **3. Referent identity / lifetime** | Something stores a *reference* to a structure — a pointer, offset, index, id, or a **checksum / hash computed over the bytes** — valid only while the referent stays put and byte-identical. A realloc, rebuild, re-encode, or in-place mutation *after* the reference was captured silently breaks it. | Every captured reference: confirm its referent is the *same, unmodified* bytes / allocation for the reference's whole life — not moved, not re-encoded, not re-checksummed out of step. |
| **4. Structure / state-machine collapse** | The reference produces its behavior through a **structure** — a state machine, a layered call graph, conditional dispatch across callbacks/layers — where the **control flow and the state-conditions ARE the behavior**. The port flattens it into one linear, unconditional procedure that runs every step in fixed order. The mock has no state machine to violate and completes every step successfully, so the bundle passes green while silicon/prod sees steps run in the wrong order, run unconditionally where the reference gates them, or omitted because they lived in a layer the port didn't reproduce. | Map each ported function to **the** reference function it ports. If it maps to *none* (assembled from pieces of N reference functions), it **has no oracle** — its ordering/conditionality is unverified. If the reference is a `switch (state)` / a callback fired on a state transition / split across layers, the port must preserve that gating, not run it straight-line. |
| **5. Identity-scope collapse** | The reference retains state under an owner/key wider than the port's key — for example per-device, per-endpoint, per-transaction, per-object, per-peer, or per-child state collapsed into one global flag/map or keyed only by a sub-id. Single-object mocks pass because no two live objects alias. The real counterpart runs multiple devices/objects/peers/transactions and state from A is consumed by B. | For every retained Rust state field, map the C owner and key (`global`, `slot`, `(slot, endpoint)`, `(hub, port)`, `txg`, `object_id`, `peer+stream`, etc.). The Rust key must be at least as specific. Name the smallest two-object alias scenario before calling it safe. |
| **6. Gate breadth** | Every condition in the reference function is part of the behavior: each `if`, `ASSERT`/`VERIFY`, early return, `goto out`, and each conjunct of a compound test. The port keeps the function's shape but drops one condition, narrows one (an extra conjunct, a tighter type), or widens one (a missing conjunct, a shortcut taken without the reference's check first). Tests built on the port's own model never reach the input that only the dropped condition handles. | Keep a **gate ledger** per function: list every condition in the C, then point each one at its Rust counterpart or a cited divergence. An `ASSERT` turned into an error return must refuse exactly the states the assert refuses — no extra conjuncts, none missing. A fast path ("a hole reads as zeros", "empty means done") must check what the reference checks before taking it. |

**The same six lenses, instantiated per domain** (find your column; the shape is identical):

| | Device driver | Storage / filesystem (e.g. ZFS / Zarn) | Protocol / codec | Library API (library plank) |
|---|---|---|---|---|
| **1** | poll bails on first empty event; HW posts ms later → timeout | I/O completes out of order; checksum-fail → read-the-other-copy repair path; short read; txg ordering | peer NAKs / retransmits / reorders; decoder fed a chunk split mid-token | a consumer callback fails or re-enters the library; `malloc`/`realloc` returns NULL; the error a consumer sees (return value, errno, partial buffer state) differs from C's |
| **2** | device ops-vtable binds `mt792xu_rr`, not generic `mt76u_rr` | checksum / compress / encrypt fn chosen by dataset props; **byteswap variant chosen by on-disk endianness** (a native-endian hardcode is faithful to the *wrong* variant) | wrong message-version handler; wrong cipher mode for the negotiated suite | the library calls its own default where C calls the **consumer-set fn pointer** (`blob_buf.grow`, `uloop_*_handler`); a Rust copy of a header inline the consumers never run |
| **3** | DMA ring base programmed into a register, then reallocated / moved | **block-pointer checksum captured, then the block re-encoded / compressed before write**; a dnode held by object-id across an eviction / realloc | length or CRC computed over a frame that is edited afterward | `struct blob_attr *` handed to a consumer points into `buf->buf`, which `blob_buffer_grow` `realloc`s (`blob.c:36`): the Rust must keep such pointers valid exactly as long as C does, and move the buffer exactly when C does |
| **4** | `reset_device` bundles port-reset + Reset-Device + re-address + descriptor-reread + SET_CONFIG **linearly**; reference splits it across the hub driver + a `usb_set_device_state`-driven callback (Reset Device only on the `POWERED` transition, `if state != DEFAULT`) + `xhci_set_address` (a `switch (hdev->state)`) + the USB core. The dropped `trb_halted=1; trb_running=0` EP0 re-arm (lived in `xhci_set_address`) → every EP0 control SETUP `XACT_ERR` after reset | a txg / transaction / multi-phase-commit state machine flattened; a step the reference runs **only** in a specific txg state run every pass (or a quiesce/sync barrier between phases dropped because the linear version "doesn't need it") | a connection state machine (LISTEN→SYN-RCVD→ESTABLISHED→CLOSING) collapsed; a segment handled identically regardless of negotiated state, or a handshake step skipped because the happy path reached the next state anyway | a multi-call API (`blob_nest_start` … `blob_nest_end`) whose struct state a consumer reads between calls, updated at a different call than C updates it |
| **5** | C keeps `devs[slot].endp[epno]`, port uses `eps[ep_addr]`; per-endpoint `trb_halted`, port uses one global bit; hub child slot not tied to parent unplug | C keys buffers/locks/checksums by dataset/object/txg, port keys by block number only; eviction of one object frees another object's state | C keys stream state by `(peer, stream_id)` or negotiated message version, port keys by stream id only | per-object state (per `blob_buf`, per `uloop_fd`) moved into a Rust `static`, so two consumer objects alias; or an exported global (`uloop_cancelled`) made per-object, so consumers stop seeing it |
| **6** | a status-register check before a DMA kick dropped; a `WARN_ON` turned into a hard error that also fires on a state the reference tolerates | a read that treats an empty block pointer as a hole without first asking the dbuf cache (the block is dirty in memory while a sync grows the tree, so it reads back as zeros); an `ASSERT` ported as an error return with one extra conjunct; a CLI that skips libzfs's per-property length check and lets the kernel's errno abort the tool | a length check on one field of a compound header dropped; a version gate widened from `==` to `>=` | a NULL or short-buffer check the C does before using a consumer-set pointer dropped, so a consumer input C refuses now crashes |

These share a root: **the divergence is invisible to a mock and has no confession
in the code.** Do not wait for a comment to warn you.

**Class 5 is the structural sibling of class 3.** Class 3 asks whether a captured
referent stays alive and unchanged. Class 5 asks whether the port captured the
**right owner/key scope** for the state in the first place. A pointer may never
move and a flag may be updated in the right order, yet still be wrong because the
C state was per `(slot, endpoint)` and the Rust field is global or keyed only by
`endpoint`. Green single-object mocks are especially weak here: they never create
the second live object needed to alias the narrowed key.

**Class 4 is the structural sibling of class 1.** Class 1 is the reference's
*temporal* shape (when results arrive); class 4 is its *control-flow* shape (which
steps run, in what order, under what state). Both are erased by a mock that just
"does each call and succeeds." The tell for class 4: a ported function with no
single reference counterpart — you cannot cite one `ref.c:fn` for it, only "pieces
of three." That function was *assembled*, not *ported*, and nothing checked the
assembly. Port per-reference-function and let the **same call structure** compose
them, so every piece keeps an oracle.

**Class 6 is the fine-grained sibling of class 4.** Class 4 asks whether the
structure survived; class 6 asks whether every condition inside a faithful
structure did. The tell is a shortcut or error arm whose test is shorter than
the C's.

## Coverage direction: walk the C, not the Rust

**Coverage is C-side-driven. Start from the C reference, not from the ported
files.** Open the reference at its entry points (the worker/ISR/ioctl/public
API the diff touches), walk its **call graph**, and for **every C function on
the path** demand a named Rust counterpart — or a written-down deferral. Only
then diff each pair. A review that walks the Rust files and verifies their
`// C:` citations can only check what the port *wrote*; a function the port
never wrote has no file, no citation, and no lines to diff — it is invisible
to a Rust-driven walk, and a dropped callee is exactly a "dropped step"
divergence at whole-function granularity.

Real scar (mt76-46): the C RX pipeline is `mt76u_process_rx_queue →
mt76u_process_rx_entry → rx_skb`; the port collapsed it to `process → sink`,
dropping the middle function (the `dma_len` trim, usb.c:455+528). A file-level
sweep reviewed the port's rx ring against its cited C lines and passed it —
the untrimmed buffer's zero pad then parsed as a hidden-SSID IE on silicon and
blanked every scanned network's SSID. Walking the C call graph from
`mt76u_rx_worker` finds the missing counterpart in one step.

**Library plank:** the work list is every function defined in the library's
`.c` files, file-local `static` ones included, entered from the exported
symbols the diff touches. Header `static inline` functions and macros are a
contract that stays C, so a header inline with no Rust counterpart is the
expected state, not a dropped unit. A Rust expansion of a header macro
(anchored `// C: blob.h:blob_for_each_attr`) is a port: review its structure.

**Program plank:** the work list is every function defined in the program's
`.c` files, entered from `main`, every constructor, every signal handler and
every callback the program registers (event loop, socket, timer). For a plugin,
enter from the init function its plugin symbol points to, and from every
callback it hands the host.

## Checklist

Walk the C reference's call graph as above, mapping each C function to its
ported counterpart (the diff / module tells you which C entry points are in
scope), and **examine every item** — you re-derive each behavior from the
reference independently. You **report only the divergences** (and, under the C-bug rule `fix`, the C bugs
still mirrored; see Output format); you do *not* write down the ones you found faithful. Checking is
mandatory; listing the faithful ones is not — "report only divergences" must
never decay into "skim for obvious bugs."

1. **Wait/poll/retry loops and drains** — timing, ordering, empty/partial-result and transient-failure handling vs the real counterpart, and every drain the reference runs before a release, export, unload or hand-off (class 1).
2. **Dispatch** — for every op, the concrete implementation THIS object/config/platform binds, not the generic/cited one (class 2).
3. **Captured references** — pointers, offsets, ids, **checksums/hashes-over-bytes**: the referent stays the same bytes/allocation for the reference's life (class 3).
4. **Persistent state ownership / key scope** — for every retained Rust state field (`BTreeMap`, `HashMap`, `Vec`, array, bool flag, ring, DMA page, completion table, cached context, object handle), identify the C owner field and key. Examples: `global`, `slot`, `(slot, endpoint)`, `(hub, port)`, `transfer`, `command`, `object_id`, `(peer, stream_id)`. Rust owner/key must be at least as specific as C. Name the smallest two-object alias scenario; if none exists, say why from the reference, not from the mock.
5. **Constants & serialized bytes** — request codes, masks, offsets, endianness, on-disk/wire field layouts pinned to *literal* reference values (a test asserting against the port's own named constant is circular).
6. **Dropped/added/reordered steps** — a "tidy helper" that drops or reorders a reference step (a barrier, a re-read, a second write, a checksum-after-transform) is a divergence.
7. **Error/edge semantics** — short reads, retries, terminal vs transient errors mapped as the reference maps them.
8. **Structure / state-machine fidelity (class 4)** — does each ported function map to *one* reference function? A function assembled from pieces of several (no single counterpart) has no oracle. Where the reference is a `switch (state)`, a callback fired on a state transition, or behavior split across layers, the port must preserve that gating/layering — not run the steps straight-line and unconditional.
9. **Gate ledger (class 6)** — for each reference function in scope, list every condition (`if`, `ASSERT`/`VERIFY`, early return, `goto out`, each conjunct) and map each one to its Rust counterpart or a cited divergence. The ledger is complete when every C condition maps to a Rust condition that admits exactly the same states, and every Rust condition in the function maps back to a C condition or a cited divergence. An unmapped or unequal condition is a finding. The ledger is working material: report only its findings.
10. **Fixture reachability** — the tests in the diff are code under review too. Every state a test builds must be one the reference's own API can reach. A test that drives a thread's job by hand (calls the sync routine, sets the syncing txg) stops the real thread first. A test that waits on a fixed delay waits on the mechanism instead. A fixture in an unreachable state passes against the port and breaks the day the real subsystem lands.

## The C-bug rule

The dispatch's `{C_BUG_RULE}` says what the port does with a bug in the C
(`c-to-rust-port`'s `references/library-planks.md` *The C-bug rule*). `mirror`,
or no rule given: grade every check as written. `fix`: the port must fix the C's
bugs, so check both the fixes it made and the bugs it left.

Under `fix`, a difference from the C is **not a finding** when all of these
hold, whatever severity any check gives it (a changed handler, an added guard,
another exit path, a flaw fixed in Phase 2):

1. A `DIVERGENCES.md` entry names the C line and this difference.
2. Its claim is true: open the C and confirm the bug, and that an input reaches
   it. A false claim is IMPORTANT, and the difference is then graded as if it
   had no entry.
3. A test fails without the fix. Read it and name the assertion that tells the C
   behaviour from the fixed one. No such test is IMPORTANT.
4. The code changes only what the entry says. Any further difference is a
   finding of its own.
5. No real consumer relies on the C behaviour. Look for one: the callers and
   clients in the source the dispatch names, and the kept C bugs listed in
   `PORTING.md`. What you could not search goes under NOT REACHED.

A fix with no entry keeps the severity its check gives it.

**A fix that breaks a real consumer never passes.** When condition 5 fails, the
fix is CRITICAL, marked `ESCALATE`, with the consumer and what breaks for it, and
the verdict is No. A true entry and a good test do not clear it. Only a ruling by
the project's owner, recorded in the entry's `Why` line, does.

**Report every C bug the Rust still has.** You read the C independently, so you
may be the first to see one. A bug is C behaviour that gives a wrong result, a
crash, a leak, a hang or an access bypass, with an input that reaches it. It is
not a divergence: it goes under its own heading, `C BUGS STILL MIRRORED`, unless
`PORTING.md` lists it as kept because of a named consumer or a project ruling, or
it is UB with an entry under the UB ladder that no outside input (a peer, a
file, a device) reaches. While one is open, the verdict
is at most `with fixes`. On a Phase 2 item, report it without holding the
verdict: its fix is an item of its own.

## Library lens (library planks)

Apply this lens when the port is a **library plank**: a C shared library
replaced by Rust one unit at a time while C consumers keep linking it (see
`c-to-rust-port`'s `references/library-planks.md`). The gate's dispatch says
whether it is one.

**The counterpart is the C consumers, compiled against the upstream headers.**
The oracle is the pure-C build of the same library, not a mock, so the
mock-versus-silicon framing above does not apply. "Ship" means the release
gates (exports, linkage, size, oracle) pass, plus the cross-target oracle at
release. What a consumer observes is the **boundary**: return values, errno,
the bytes and struct fields it reads after a call (header inlines included),
the callbacks fired and their order, and which memory it may then `free()`.
Device-shaped checks (emit wrapper, transport-boundary assertion) apply only
where the library itself frames bytes; elsewhere skip them, do not invent a
finding. Run every check below in addition to the checklist:

1. **Header ↔ symbol mapping.** For each exported symbol the unit defines, pair
   the header declaration with its `#[no_mangle]` Rust item: name, `extern "C"`,
   every parameter and return type (the bindgen type, not a retyped one),
   `const`-ness, and for an exported data symbol the header type and the C
   initial value (`#[no_mangle] static mut`). A mismatch is CRITICAL: every
   consumer compiled against the header calls it wrong.
2. **Exports and layouts.** The exported symbol set and versions, SONAME and
   `DT_NEEDED` must equal the C build's (the release-gate output in the
   dispatch). Every header struct the Rust touches uses the bindgen type or a
   `#[repr(C)]` copy with `size_of`/`align_of`/`offset_of!` asserts against it.
   A missing assert on a consumer-visible struct is IMPORTANT.
3. **[API] axis.** At a header boundary only the catalog's P1 column applies
   (`translation-catalog.md`, *The API-surface axis*). A P2 upgrade there (an
   `Option`, an `enum` field, a slice or `&str` in the signature, `Pin`, a
   trait in place of a consumer-set fn pointer) changes what consumers see:
   it is a divergence, not CbC oxidation.
4. **Allocator identity.** No runtime test can catch it: Rust's System
   allocator *is* malloc, so a consumer's `free()` of a `Box` passes every
   test. Enforce it from the source. Run
   `grep -nE '\b(Box|Vec|String|CString)\b|alloc::|global_allocator' <ported unit files>`;
   memory that crosses the boundary must come from libc
   `malloc`/`realloc`/`free` through bindgen, called where the C calls them
   (catalog §23). A hit on memory a consumer frees or reallocs, or on a
   consumer-owned buffer the library reallocs, is CRITICAL; any other hit is
   IMPORTANT (it breaks the `no_std`, no-`alloc` default).
5. **Integer conversions.** Check every conversion against catalog §25: the
   usual arithmetic conversions, promotion of `u8`/`u16` to `int`,
   sign-extension of `int` into `size_t`, truncation where C assigns or
   returns. Compute both sides for a negative and for a huge input; a
   widening to `i64` or `usize` that C does not do is the typical bug.
6. **Build profile.** Read `Cargo.toml` before grading an overflow finding,
   because the profile decides whether it is real. `overflow-checks` must be
   the same in dev and release, and `panic = "abort"` in both; `wrapping_*`
   wherever C wraps (all unsigned arithmetic, and signed ops that reproduce
   compiler-defined UB). Plain `+` on a C-derived integer with
   `overflow-checks` differing between profiles is IMPORTANT: it panics in dev
   and wraps in release, and the oracle builds release.
7. **UB in the C.** Grade each case against the ladder in `library-planks.md`:
   compiler-defined UB → a defined op (`wrapping_*`, `wrapping_offset`) that
   gives the same result; an out-of-bounds access where Rust has the bound →
   Rust's check traps; a bound Rust cannot know → C's behaviour kept
   identical inside `unsafe`. **Any invented guard is a finding** (IMPORTANT):
   it returns a value the C never defines, so it is a new API. A guard upstream
   added is not invented; under the C-bug rule `fix`, neither is one that
   meets *The C-bug rule*'s five conditions.
8. **Exceptions ledger.** The unit's new or changed `DIVERGENCES.md` entries
   are part of the diff. Re-derive each C-behaviour and Evidence claim from the
   C yourself; a false claim is IMPORTANT, since no test can catch wrong prose.
   A divergence with no entry is a finding at its own severity; an unledgered
   `stack` divergence (alloca or VLA → fixed array) is IMPORTANT. An `as`
   chain that reproduces C exactly needs no entry: do not flag its absence.

## Program lens (program planks)

Apply this lens when the port is a **program plank**: a C executable replaced
by Rust one unit at a time (see `c-to-rust-port`'s
`references/program-planks.md`). The gate's dispatch says whether it is one,
and lists the program's contract. A package can carry both planks; a unit of
the program gets this lens, not the Library lens. A plugin that a program loads
with `dlopen` gets this lens too, with *Plugins and their host* below.

**The counterpart is the pure-C build of the same program, run live.** "Ship"
means the release gates (`DT_NEEDED`, defined `.dynsym`, stripped size within
the plan's budget) and the oracle pass. The boundary is the **contract**:
argv parsing, stdout and stderr bytes, exit codes, files read and created,
sockets, signals, log lines, wire and IPC behaviour, environment and fds
across `exec`, generated binary artefacts. Run every check below in
addition to the checklist; the Library lens's integer-conversion, build-profile,
UB-ladder and ledger checks (5-8) apply here unchanged.

1. **Same C calls.** Every contract item the unit touches goes through the C
   call the reference makes, through the C ABI: libc `getopt`/`getopt_long`
   with the same option string, `printf`/`fprintf` with the reference's format
   string byte for byte, `exit`/`_exit`/`abort` with the same status,
   `signal`/`sigaction`, `syslog` and the project's log calls with the same
   level and text. A Rust argument parser or formatter (`clap`, `format!`,
   `core::fmt` into a buffer) on a contract path is CRITICAL: it changes
   bytes or parse quirks no oracle scenario may reach.
2. **Same exit paths.** For each function in scope, list every way the C
   leaves the process (return from `main` and its value, `exit(n)`, `abort`,
   a fatal signal left at its default) and map each to the Rust. A path that
   now returns where C exits, or exits with another code, is CRITICAL.
3. **`main`.** Once the unit holding `main` is ported:
   `#[no_mangle] extern "C" fn main` with the C's parameters, run by the C
   crt; no `#![no_main]` Rust start-up and no Rust `fn main`. Setup order
   (option parsing, signal dispositions, log open, socket creation, loop run)
   matches the C step for step.
4. **Constructors.** Each C `__constructor` maps to an `extern "C" fn` with the
   same body and a `#[used] #[link_section = ".init_array"]` static (priority N
   → `.init_array.NNNNN`). Check the plan's order rule: either the
   constructors are independent (each touches only its own unit's state, which
   you confirm from the C), or the mixed link keeps the C link order. A
   missing `#[used]` or a constructor ported as a lazy init is IMPORTANT.
5. **Signal handlers.** Each handler is an `extern "C" fn` installed by the
   same libc call at the same point as in the C. Its body calls only
   async-signal-safe libc and reads only a `Global<T>` value set before
   installation. Any std call, possible panic (indexing, `unwrap`, a trapping
   overflow check), allocation or lock in a handler is CRITICAL. Dispositions
   (`SIG_IGN`, `SIG_DFL`) are set as the C sets them. **Mirrored exception:**
   where the C handler itself calls non-async-signal-safe functions, or a
   post-`fork` child does before `exec` (in a parent that is multithreaded at
   the `fork`, or after `vfork`), the Rust mirrors it call for call and the
   ledger has an entry naming the C line. A mirrored handler or child without
   that entry is IMPORTANT; one "fixed" to be async-signal-safe (calls
   dropped, moved to a self-pipe) is a divergence, CRITICAL, in Phase 2 too.
   Under the C-bug rule `fix`, grade both by *The C-bug rule* instead: the fix
   is expected, and an unsafe handler left as it is needs its listing as kept.
   A `fork` child of a single-threaded parent is ordinary code: no entry.
6. **Seams and globals.** Cross-unit calls go through the `extern "C"` symbol,
   Rust to Rust included. A global the unit's `.c` defined is
   `#[no_mangle]`-defined with the C type and initial value; other units reach
   it through raw pointers and `&raw`. A `&`/`&mut` to a global or to a C
   struct another unit can write is IMPORTANT. A file-local static moved
   anywhere but the crate's `Global<T>` is IMPORTANT.
7. **Release gates.** The dispatch's gate output: `DT_NEEDED` and the defined
   `.dynsym` equal C's (a leaked Rust or compiler-builtins symbol is
   IMPORTANT), stripped size within budget.
8. **Allocator and runtime.** The allocator grep of Library check 4 applies:
   heap memory comes from libc `malloc`/`free`, called where the C calls
   them; `no_std` and `panic = "abort"` unless the plan records otherwise.
9. **Asm shims.** Top-level `__asm__` blocks and the per-arch macros they
   need stay in the C shim, compiled in every knob state; the Rust `extern`s
   their labels. Asm re-typed into Rust (`asm!`, `global_asm!`) in the
   faithful port is IMPORTANT.
10. **Environment and fds across `exec`.** For each `exec`, `setenv`,
    `unsetenv`, `putenv`, `clearenv` and `getenv` in scope, the Rust makes the
    same call with the same name and value, at the same point. Every fd the
    C leaves open across `exec` has the same `FD_CLOEXEC` state in the Rust
    (trace `O_CLOEXEC`, `SOCK_CLOEXEC`, `fcntl(F_SETFD)`, `dup2`). A changed
    variable or `FD_CLOEXEC` bit is CRITICAL. The dispatch's oracle output
    includes exec'd children's environment and fd table.
11. **Generated binary artefacts.** A seccomp/BPF/eBPF program the unit
    builds is compared byte for byte, C vs Rust, by a unit differential that
    dumps the instructions; the dispatch carries its result. Missing
    differential: IMPORTANT. Any differing instruction: CRITICAL.

### Plugins and their host

When the unit belongs to a plugin, or to a program that loads plugins
(`program-planks.md` *Plugins and their host*; the dispatch says so), the
counterpart is also the **C build of the other side**: a C host for a Rust
plugin, C plugins for a Rust host. Also check:

1. **Header types.** The plugin headers equal the pin byte for byte. Every type
   they reach is the generated one, with its size and offset checks compiled in
   for each supported architecture. A changed header or a wrong layout is
   CRITICAL; a retyped copy without asserts, or an architecture with no checks,
   is IMPORTANT. A second generated copy of a type `common` owns is IMPORTANT.
2. **Plugin symbol.** `#[no_mangle] pub static mut` of the generated type, with
   the C's name and initial value. An immutable `static` that the host writes to
   is CRITICAL (it lands in read-only memory).
3. **Host table and callbacks.** Each function the host hands out has the
   header's signature and `extern "C"`, each data pointer points at the live
   variable (not a copy), and each callback receives the live C struct at the
   same point and in the same order as in the C. A mismatch is CRITICAL.
4. **Loading.** Directory, file filter, order, `dlopen` flags, symbol name and
   the handling of a failed load match the C. An unledgered difference is
   CRITICAL.
5. **Link.** Target type as in the C (CMake `MODULE`), a version script that
   exports only the plugin symbol, `_init` and `_fini`. `--exclude-libs,ALL`
   on a plugin is CRITICAL: it hides the plugin symbol.
6. **Proof in the dispatch.** Library-mode release gates for each `.so`,
   including the plugin symbol's type and `st_size`; bind-now load tests both
   ways that assert each plugin initialised; the C test plugin's output equal
   in both hosts. A missing one is IMPORTANT. So is a load test that cannot
   fail: no refused plugin with a missing function in the same run, or a musl
   run that relies on `LD_BIND_NOW` (musl ignores it) in place of plugins
   linked `-z now` and checked for the `NOW` flag. Read the test
   plugin: a table entry it never calls, or a callback it never registers, is
   IMPORTANT. An import list that differs from C's is not a finding.
7. **Notes.** One shared set of notes files is correct here. A `DIVERGENCES.md`
   entry that does not name its output is IMPORTANT.

## Tolerating correct-by-construction oxidation

The faithful-first/oxidize-second method (the faithful → prove → idiomatic method
of the `c-to-rust-port` skill) deliberately produces a *second* version that
**diverges from the C on purpose** — idiomatic Rust that makes a bug class
unrepresentable (typestate, newtype invariants, RAII, `Result` instead of errno,
an iterator instead of an index loop). **Do not flag a correct-by-construction
oxidation as a faithfulness bug.**

Distinguish:
- **Unfaithful divergence (bug):** changes the *behavior / serialized bytes /
  counterpart interaction* — a different SETUP packet, a dropped barrier, a
  re-allocated ring, a checksum over different bytes, a swapped endianness.
- **CbC oxidation (good):** preserves behavior exactly while making illegal states
  unrepresentable — the bytes (on wire / on disk) and the order of counterpart
  interactions are identical; only the Rust shape changed.

The test is **observable behavior**, not textual similarity to the C. A faithful
port is *allowed* to look un-C-like (RAII guard vs goto-cleanup) as long as the
device sees the same thing. When unsure whether a divergence is behavioral,
verify it *is* behavior-preserving (read both paths) before flagging — and frame
it as a question, not a Critical. See `rust-correctness-by-construction` for what
legitimate oxidations look like.

**The dangerous failure mode is over-tolerance — a behavior change wearing an
oxidation costume.** A "cleaner" idiom can subtly change a computed value or wire
byte while looking *more* correct than the reference. Real example: the reference
RMW is `val |= reg_rr() & ~mask` (the caller's `val` is written **unmasked** — bits
outside `mask` survive); the textbook idiom `(cur & !mask) | (val & mask)` masks
`val` and silently drops those bits — a wire-observable divergence dressed as a
tidy-up. Tolerance does **not** mean trusting that a cleaner idiom is equivalent —
it means *verifying* equivalence by computing the output for an input that
exercises the difference. And note green tests routinely miss these: when only the
*degenerate* callers are exercised (e.g. `set_bits`/`clear_bits`, where `val ==
mask` so the masking is a no-op), the suite passes while a direct call with
out-of-mask `val` would diverge. Re-derive the behavior; do not grade the idiom.

**The tests are the oracle — an oxidation that rewrites them is the smell.** An
oxidation pass is a *behavior-preserving refactor* (TDD: behavior unchanged →
tests stay green). The faithful port's behavior-pinning tests (wire bytes,
register values written, order of device interactions) are what *prove* the
oxidation faithful — so when reviewing an oxidation, **diff the tests too**:
- Mechanical adaptation to a new type signature (`Reg(0x70)` where a bare `0x70`
  was, `Ok(v)` where a bare `v` was) is fine.
- A test whose **asserted behavior changed** — different expected wire bytes, a
  different written value, a removed/weakened assertion — is a confession that
  *behavior* changed. That is the bug, not a test update. The rmw example above
  slips through precisely when the wire-byte test is rewritten to the new masked
  bytes (or narrowed to the degenerate callers) instead of going RED.

So the oxidized code must keep the faithful port's behavior assertions
**byte-identical**. If it can't, you found a behavioral divergence, not an
oxidation — flag it.

### Phase 2 on a program plank

When the diff is a Phase 2 item on a program plank (`program-planks.md`
*Phase 2*), the dispatch's `{PROGRAM_PLANK}` says so, names the item's
upgrade kind and carries the hot list. The oxidation lens also checks:

1. **Byte- and behaviour-identical** against all-Rust's faithful baseline:
   the oracle and the artefact differentials are green and unchanged, and
   the behaviour-pinning tests are byte-identical (above).
2. **Churn gate.** Read the hot list in the dispatch (the member
   `PORTING.md`'s list: the count measured at Phase 2 start, not a guess). A
   Phase 2 dispatch with no hot list is IMPORTANT. On a hot file, anything
   past the seam collapse and the `[D-light]` swaps (`Option`, slices,
   wrapper calls) is IMPORTANT: a file static moved out of
   `Global<T>`, a struct embedding a C library's members made safe, or
   control flow that no longer maps line for line. A `[D-mod]`/`[D-heavy]`
   change on a cold file without a `// C:` anchor is IMPORTANT.
3. **One kind per item.** The dispatch names the item's upgrade kind (knob
   retirement, seam collapse, library-wrapper adoption, `alloc` adoption, or
   one catalog § swap; `program-planks.md` *Phase 2*, step 7). A second
   upgrade kind in the same diff is IMPORTANT: the item no longer bisects.
4. **C ABI kept where needed.** `main`, constructors, callbacks a C library
   calls and symbols another artefact `extern`s stay `extern "C"`, and the
   release gates still pass. A library plank linked as a Rust crate instead
   of through its C ABI is IMPORTANT.
5. **Allocator.** `alloc` goes through a `GlobalAlloc` over libc
   `malloc`/`free`; OOM aborts. On a Phase 2 item this check replaces the
   non-crossing hit rule of Program check 8 and Library check 4: a
   `Box`/`Vec`/`String`/`global_allocator` hit on memory no C code frees is
   not a finding. Memory the C frees, or hands to a C library that frees it,
   still comes from libc `malloc` at the C's call: an `alloc` `Box`/`Vec`
   handed to C's `free` is CRITICAL. Where the C handles the allocation's
   failure (a NULL check that returns or logs), the swap needs a DIVERGENCES
   entry naming the C line (missing = IMPORTANT); in a member that runs as
   PID 1 such a swap is CRITICAL. Outside PID 1, the abort path of a ledgered
   swap is not also a finding under Program check 1 or 2.
6. **Contract frozen.** A flaw is C behaviour observable through a contract
   item; a mirrored flaw "fixed" by the item is a divergence,
   CRITICAL: only a Resync fixes those. Under the C-bug rule `fix`, a flaw is
   fixed in an item of its own, graded by *The C-bug rule*. A self-pipe in place of a mirrored
   handler is such a fix (new fds, moved work). A by-product is a change of
   the idiom that no contract item can observe (an error-path memory leak
   RAII now ends, so memcheck's leak count falls): each has its own DIVERGENCES entry; a missing one is
   IMPORTANT.
7. **Special targets.** Untestable-arch asm stays in the C shim (`asm!`,
   `global_asm!` = IMPORTANT). A typed BPF builder ships only with the byte
   differential equal; any differing instruction is CRITICAL.
8. **Plugin boundary.** A type in the plugin headers that no longer has the
   generated C layout, a live object replaced by a Rust one with a C copy made
   for plugins, or a plugin symbol, host-table function or callback that lost
   `extern "C"` is CRITICAL. The two host/plugin mixes still run: a dispatch
   without them is IMPORTANT, even after the knob shrank to none/all.

## Sweep mode (whole-codebase audit, e.g. a 100%-faithful port like Zarn)

When auditing an existing ported codebase rather than a single diff:
- Enumerate the ported modules and map each to its reference file(s).
- Run the checklist per module; **dispatch one reviewer per module/reference pair**
  so each has the budget to actually open the reference.
- **Adversarially verify** every candidate divergence before reporting it: is it
  truly behavioral, or a justified/CbC one? Majority-refute borderline findings.
- Report a per-module table of **counts only**: `reviewed / divergences-found /
  verified-real / CbC-or-justified` (counts, not a faithful enumeration). Log what
  you did **not** cover (a module whose reference you couldn't locate) — silent
  truncation reads as "audited everything."

### Method gaps (remediate sweep)

A `remediate` sweep brings an existing port up to standard. Faithfulness
divergences are only half the job — a port can be byte-faithful *today* yet carry
**method debt** that makes the next bug or the next upstream resync expensive. So
in a remediate sweep, ALSO run a second pass that flags these three **standards
gaps**, and report them in a SEPARATE `METHOD GAPS` block, distinct from
`DIVERGENCES`. A method gap is **not** a faithfulness bug — do not put it in
`DIVERGENCES`, and do not let a clean `DIVERGENCES` block excuse a method gap.

- **Missing prove-test.** A ported unit with no behavior-pinning / differential
  test — nothing that pins the *observable* output (wire bytes, register values
  written, order of counterpart interactions) to a literal reference value.
  Without it there is **no oracle** that proves the port faithful, and a later
  oxidation has nothing to keep it honest (this is the "tests are the oracle"
  smell from the oxidation section, one step earlier: the test never existed). A
  test that only asserts against the port's own named constant is circular and
  counts as missing.
- **Over-oxidation on a hot file.** A `[D-mod]` or `[D-heavy]` *structural*
  oxidation (see `c-to-rust-port`'s diff-stability tags — `[D-light]` cosmetic,
  `[D-mod]` re-shaped, `[D-heavy]` re-architected) applied to a reference file
  with **high upstream churn**. `git log --oneline -- <ref>` the reference (or
  read a churn note if one is recorded): a file patched often will be resynced
  often, and every step away from its C shape makes that resync more expensive —
  **diff-stability debt**. Cross-ref `c-to-rust-port`'s diff-stability gating:
  heavy oxidation is *earned* on a cold, frozen file, **not** on a hot one. The
  same `[D-heavy]` oxidation on a file with one commit ever is NOT a gap — judge
  it by the reference's churn, not by the oxidation alone.
- **Missing anchor.** A ported unit (function, `static` table or global, or
  header-macro expansion) with no **harvestable** `// C: <file>:<name>` anchor
  on the line before it (format and awk harvest: `c-to-rust-port`'s catalog,
  *Anchor comments and the harvest*). Two harms, two scopes:
  - **`[D-heavy]` region (resync landing point).** When the upstream diff lands, a
    heavily re-architected region with no anchor gives the resync **no landing
    point** — the next porter cannot find where the C function went. `[D-heavy]`
    earns its keep only if it stays resync-navigable.
  - **ANY ported unit (gate-harvest mechanics), even `[D-light]` 1:1 translations.**
    The `★` reviewer gate's `{C_REFERENCE_MAPPING}` is **harvested by grepping the
    `// C:` anchors out of the unit** (the anchor-harvest handoff, D3 of
    `c-to-rust-superpowers`). A unit whose only reference tie is **prose** — a
    doc-comment or file-header "Mirrors FreeBSD `foo()` L251-269", not a greppable
    `// C:` anchor — does **not** harvest: the controller must hand-build the
    mapping from prose, which both costs effort and **silently hides** that the unit
    had no machine-checkable tie. **Prose-only citations count as a missing anchor**,
    regardless of D-tag. This is the dominant case for a **pre-skill port** (one
    written before the anchor convention): faithful, often `[D-light]`, prose
    citations everywhere, harvestable anchors nowhere — and the `[D-heavy]`-only
    reading lets the whole file slip. Flag it; back-filling `// C:` anchors is the
    expected remediate fix.

Verify each candidate gap the same adversarial way as a divergence: confirm the
prove-test really is absent (not just renamed), confirm the reference really is
hot (`git log` it — do not assume), and confirm the anchor really is absent —
**a greppable `// C:` comment, not merely a prose mention in the doc-comment**
(prose does not satisfy it; the harvest greps `// C:`). A clean port — prove-tests
present, no heavy oxidation on hot files, a harvestable `// C:` anchor on every
ported unit (always for `[D-heavy]`; for lighter units at least enough that the
gate's mapping greps mechanically) — yields an empty `METHOD GAPS` block ("no
method gap found"), exactly as a faithful module yields no divergence.

## Output format — caveman voice, divergences only

Write the report like a caveman: short fragments, drop articles/filler, no
preamble, no praise, no hedging. **No "verified faithful" list** — report ONLY
divergences (plus the coverage log and, under the C-bug rule `fix`, the C bugs
still mirrored). If a file has no divergence, say "no
divergence found" — do not pad with what you checked.

You STILL re-derive and check every behavior against the reference. You just do
not write the faithful ones down. **Checking mandatory; listing not.**

**Caveman the prose, never the technical tokens.** Keep all `code`, commands,
error strings, `file:line`, reference citations (`ref.c:fn:line`), masks,
offsets, and wire bytes **byte-exact** — a mangled offset is a wrong review. The
caveman style ([why](https://github.com/JuliusBrussee/caveman)) changes how the
report *talks*, not how you *think* or what you verify.

Example — normal vs caveman (same facts, same exact tokens):
> normal: "The poll loop at `init.rs:39` polls 50 times, whereas the reference
> do-while at `util.c:31` polls 51 — one iteration short, narrowing the window."
> caveman: "`init.rs:39` poll 50. ref `util.c:31` do-while poll 51. one short. window tight."

```
DIVERGENCES

CRITICAL  (behavior / bytes / counterpart break)
- `file:line` vs `ref.c:fn:line`. what differ. why bite. how me check (adversarial).

IMPORTANT  (probably behavior. author confirm)
- `file:line` vs `ref.c:fn:line`. what differ. why suspect.

MAYBE CbC / justified  (look like divergence. behavior same. NOT bug)
- `file:line` vs `ref.c:fn:line`. why same bytes. (ask as question, not Critical)

C BUGS STILL MIRRORED  (C-bug rule `fix` only. C wrong, Rust same wrong, not listed as kept)
- `ref.c:fn:line`, Rust `file:line`. what C do wrong. input that reach it.

VERDICT
ship/merge? [No | with fixes | Yes]. why short.   (ship = silicon / prod / interop; library or program plank = release gates + oracle)

NOT REACHED  (reference no find / no read. so sweep no lie "all done")
- ...
```

In a **remediate sweep**, append a SEPARATE block (omit it for a plain
divergence review; never fold gaps into `DIVERGENCES`):

```
METHOD GAPS  (method debt. port faithful now. cost later. NOT divergence)
- MISSING PROVE-TEST. `unit` (ports `ref.c:fn`). no behavior-pin test. no oracle.
- OVER-OXIDIZE HOT FILE. `file:line` [D-heavy] on `ref.c` (hot: N commits in the 2y before the pin). resync cost.
- MISSING ANCHOR. `file:line` ports `ref.c:fn`. no greppable `// C: <file>:<name>` (prose-only no count). gate-harvest no land. ([D-heavy] also = resync no landing.)

(empty -> "no method gap found")
```

## Red flags — you are doing it wrong if

- Your **coverage list came from the Rust tree** (files, `// C:` citations) instead of the C call graph — you can only find bugs in code the port wrote; you will never find the function it *didn't* write (the mt76-46 dropped-trim class).
- You verified against the function the **port cited** instead of opening the reference yourself.
- You concluded "faithful" because **the tests are green** / the diff looks like the C.
- You skipped a wait loop because it "obviously polls correctly" (it polls correctly *against the mock*).
- You flagged an idiomatic-Rust rewrite as a bug without checking the bytes on the wire are identical.
- You reported a sweep as complete without listing the modules/references you couldn't reach.
- You padded the report with a "verified faithful" list, preamble, or praise — output is divergences only, caveman voice, no filler.
- You caveman-compressed a `file:line`, a mask, an offset, or a wire byte — compress the *prose*, keep every technical token byte-exact.
- You **skipped class 3 because "there's no hardware pointer here"** — class 3 is *any captured reference* (a checksum/hash over bytes, an object-id, an offset, an index), in any domain. A filesystem/protocol port has class-3 bugs too.
- You **graded a ported function faithful without finding its single reference counterpart** (class 4). If you cannot cite one `ref.c:fn` it ports — only "pieces of three" — it was *assembled*, not ported, and nothing checked the assembly's ordering/conditionality. A bundle that flattens a `switch (state)` / a state-transition callback / a layered flow into a linear procedure is a divergence even when every individual step looks right.
- You reviewed functions but never inventoried persistent state ownership. If the C keeps state under `devs[slot].endp[epno]` and Rust uses `eps[ep_addr]`, every function can look locally faithful while the driver aliases two devices.
- You trusted a single-device / single-object mock to prove a state key. It cannot. Every retained state field needs a smallest two-object alias scenario.
- You decided a lens "doesn't apply to this domain" — all six lenses apply to every port; only the *instance* changes. Find the instance, don't drop the lens.
- On a **library plank**, you graded function bodies but never paired each header declaration with its `#[no_mangle]` symbol, checked the exports and layouts, or grepped the ported files for `Box`/`Vec`/`String`/`alloc::`.
- On a **program plank**, you graded function bodies but never traced the contract: the format strings, the option string, every exit path, the constructors and the signal handlers.
- Under the C-bug rule **`fix`**, you saw a bug in the C, saw the Rust do the same, and said nothing; or you passed a fix because its entry and test are good, without looking for a consumer that relies on the old behaviour.
- On a **plugin or its host**, you reviewed one side without opening the plugin headers and the C of the other side.

## Rationalization table

| Excuse | Reality |
|---|---|
| "I reviewed every ported file against its citations." | You checked what exists. The worst divergence is the C callee with NO Rust counterpart — only walking the C call graph finds it. |
| "Tests are green, it's faithful." | Green = matches the mock. The mock shares the port's blind spots. |
| "The comment says it matches `ref.c:81`." | The comment is the author's model. Open the reference and check which *variant* THIS case actually runs. |
| "It's a faithful port, divergences would be obvious." | The expensive ones have no comment and pass every mock test. That's why they reach production. |
| "This Rust doesn't look like the C, so it's unfaithful." | Faithful is about *counterpart-observable* behavior, not textual likeness. Check the bytes (on wire / on disk). |
| "Class 3 is about hardware pointers — N/A here." | Class 3 is *any captured reference*: a checksum over bytes, an object-id, an offset. The referent mutating after capture is the bug — hardware or not. |
| "The map key is fine; tests only have one device/object." | That proves nothing. Map the C owner/key to the Rust owner/key and name the two-object alias case. A single-object mock cannot catch identity-scope collapse. |
| "Re-allocating the ring / re-checksumming after the transform is cleaner." | The reference (device pointer, *or the stored checksum*) was captured over the old bytes. Cleaner code, dangling reference. |
| "I combined three reference functions into one clean routine." | A function with no single `ref.c:fn` counterpart has no oracle (class 4). The reference's layering / `switch (state)` / state-transition callback **is** the behavior — flattening it drops ordering and conditionality the mock can't catch. Port per-function; compose with the same structure. |
| "The System allocator is malloc, so returning a `Box` to a consumer is fine." | It works today and passes every test, which is why only the source grep catches it. Memory a consumer frees comes from libc `malloc`, called where C calls it. |
| "The C is UB here, so a bounds check is strictly safer." | A guard returns a value the C never defines: a new API, not a port. Follow the UB ladder; a guard arrives only when upstream adds it, or as a fix that meets *The C-bug rule* under `fix`. |
| "Overflow can't happen; the oracle is green." | The oracle builds release. With the cargo defaults, release wraps where dev panics. Check `overflow-checks` and `wrapping_*` before grading. |
| "It's just internal bookkeeping (`trb_halted=1`), safe to drop." | The one-liner you can't immediately explain is exactly what a "tidy" port drops and exactly the whole bug. Keep every reference step until a *written* reason clears it — a step you don't understand is a step you must keep, not delete. |
