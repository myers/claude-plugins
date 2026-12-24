---
name: run
description: >-
  Orchestrate a faithful C-to-Rust port. Three modes: `new`
  (a C file with no Rust yet — produce the Rust), `remediate` (an existing Rust
  port — bring it up to standard), and `resync` (upstream C changed since the
  pinned SHA — update the port). Use when planning, porting, sweeping, resyncing,
  or reviewing a C-to-Rust port. Bundles the translation method (faithful → prove
  → idiomatic) and a mandatory fresh-context faithful-port-reviewer gate that
  re-derives the C reference independently.
  Triggers: starting a C→Rust port, planning a port, bringing an old port up to
  standard, a faithful-port sweep of an existing crate, an upstream C change /
  re-sync against a pinned SHA, or wiring the per-item review gate.
---

# Run a faithful Rust port

This skill sequences planning, translation, proof and independent review
for C→Rust ports. The sibling skills supply the translation method and the
faithfulness review.

## The unifying insight

> **Every mode = (an *entry* generates a work-list) → (per item: faithful fix +
> prove + the faithful-port-reviewer gate) → confirm. Only the *entry* differs.**

The middle (per-item faithful fix + prove + the mandatory independent review gate)
and the close are **identical** across all three modes. What changes between modes
is only **how the work-list is born**:

| Mode | Entry (work-list source) | Close |
|---|---|---|
| `new` | the ticket or a spec and ordered work-list shaped by `faithful-rust-port:method` | verify the port and follow the repo's landing rules |
| `remediate` | a `faithful-rust-port:review` **sweep + method-gap pass** | re-sweep for coverage and regressions, then follow the repo's landing rules |
| `resync` | a **C-old↔C-new git diff** over the pinned reference set | re-prove against new C, bump the pinned SHA, then follow the repo's landing rules |

`resync` and `remediate` share machinery and often co-occur — an upstream change
frequently surfaces a latent port bug in the region it touches.

## Execute and land

Follow the repo's planning, dispatch and landing rules. Use the existing
ticket or spec when it settles the port's scope and oracle. For an unclear
multi-session effort, resolve the open decisions with Wayfinder before
creating implementation tickets. Use `work-epic` when the repo works ports
as tracked epics. For a scoped unit, use `tdd`: observe red at the oracle,
port the unit, then observe green. If the harness lacks `tdd`, run that
test-first loop directly.

Use `code-review` or the repo's equivalent for spec and standards, in
addition to the independent faithful-port gate. Run the repo's gates and
record their output before claiming completion or landing.

## Entry checks (every mode)

Before the entry builds its work-list, every mode settles three things.

### The reference pin and the reference set

The **reference pin** is the C commit the port is faithful to. Pin the commit the
shipping product actually builds (for a distro package, the source version its
package recipe fetches, e.g. OpenWrt's `PKG_SOURCE_VERSION`), not upstream HEAD.
A port of HEAD matches a library nobody ships.

Record the pin in `REFERENCE.md` at the root of the port, the one place every
mode reads and `resync` bumps:

- upstream repo URL and the pinned SHA;
- where the SHA came from (the file and line that makes the product build it);
- the **reference set**: the paths the port is faithful to.

The reference set is wider than the `.c` files. It covers the `.h` headers (the
API), the upstream tests (the oracle) and the build files (`CMakeLists.txt`,
`Makefile`, linker version scripts: what is compiled and exported). A change to
any of them can change what the port must do.

### The library-plank check

Ask: **is the target a library that C consumers link?** If yes, the port is a
library plank: load [method's `library-planks.md`](../method/references/library-planks.md)
and apply it alongside this spine. Each mode below marks where it bites. If no,
skip it.

### The program-plank check

Ask: **does the target build an executable, or a plugin that a program loads
with `dlopen`?** If yes, load [method's `program-planks.md`](../method/references/program-planks.md)
and apply it alongside this spine (it points back
to `library-planks.md` for the shared plank rules). An executable is a program
plank; a plugin is a plugin plank, covered by that file's *Plugins and their
host*. A package that ships a library and a program answers yes
to both checks: each target is its own plank. If no, skip it.

## The three modes in detail

### `new` — build → check

A C file, no Rust yet. Produce the Rust.

```
faithful-rust-port:run new
  → entry checks (pin + reference set → REFERENCE.md; library- and program-plank checks)
  → spec and work-list shaped by method (record each unit's C reference)
  → per unit: implement with TDD (the behavior-pinning /
              differential test = method's proof, RED first) → ★ faithful-port-reviewer gate
  → idiomatic phase: rust-correctness-by-construction (gated by diff-stability;
              a program plank follows program-planks.md *Phase 2*, ★ gate per item)
  → verify and follow the repo's landing rules
```

If the ticket already fixes the unit, oracle and compatibility rule (ABI,
API-compatible, or wire-only), use it as the spec. Resolve only the remaining
build decisions before writing the work-list.

For a library plank, the plan states which `library-planks.md` sections it
applies (header contract, mixed `.so` build, oracle, UB and ledger). For a
program plank, the plan lists the program's contract and constructors and
states which `program-planks.md` sections it applies.

### `remediate` — check → fix → re-check

An existing Rust crate ported months ago. Bring it up to our porting standards.

```
faithful-rust-port:run remediate
  → entry checks (REFERENCE.md present and pinned to what ships, else that is
           finding #1; library- and program-plank checks)
  → SWEEP: faithful-rust-port:review across the whole port  +  a METHOD-GAP pass
           (faithfulness divergences AND missing prove-tests / over-oxidation on hot
            files (diff-stability debt) / missing anchor comments; for a library
            or program plank, also every library-planks.md / program-planks.md
            rule the port breaks)
  → TRIAGE + ORACLE-SEQUENCE: bucket findings —
           fix-now (has a live oracle) / cheap-safe / latent-or-gated.
           ★ Do NOT fix what you can't validate — a speculative fix adds new mock-masked bugs.
  → per finding: test-first fix with method → ★ faithful-port-reviewer gate
  → RE-SWEEP to confirm coverage + no regression → finishing
```

### `resync` — diff → propagate → re-prove

Upstream C changed since the pinned SHA. Update the Rust port to match.

```
faithful-rust-port:run resync
  → entry checks (old SHA from REFERENCE.md; new SHA = what the product now ships;
           library- and program-plank checks)
  → DIFF: git diff <pinned-old-SHA>..<new-SHA> over the whole reference set
          (.c, .h, tests, build files) = the work-list
          (program plank: plus the PROGRAM-CONTRACT DIFF — getopt strings, usage
           and error text, exit codes, socket and config paths, config file
           format, signals, environment variables and fds passed across
           exec, plugin headers — recorded in the resync change; a contract change
           updates the smoke probe in the same change)
  → MAP each changed C hunk to its Rust via the diff-stable correspondence / anchor comments
  → CLASSIFY each: absorb-upstream-change | fix-revealed-port-bug | no-op-for-Rust
           (.h hunk = API change; tests hunk = oracle change; build-file hunk =
            compile-set or export change)
  → per actionable item: test-first fix with method → ★ faithful-port-reviewer gate
  → RE-PROVE (differential oracle vs new C) + BUMP the SHA in REFERENCE.md → finishing
```

## The review gate (D2)

Each ported task needs review for spec compliance, code quality, and
faithfulness. Use the **faithful-port-reviewer gate** for the third lens.

- The faithful reviewer's power is having *only* `{DIFF_FILE}` +
  `{C_REFERENCE_MAPPING}` and nothing else — that isolation is what forces independent
  re-derivation and is the structural implementation of "the review is the check the mock
  cannot be." Code-quality ("good Rust?") and faithful-port ("same bytes on the wire?") are
  different lenses; a clean-but-unfaithful idiom passes one and fails the other.
- Give each reviewer a fresh context. Run the reviews together where the
  repo's review rules and harness permit.
- **Template by path, from the running version.** The controller hands the reviewer
  subagent the absolute path of `faithful-port-reviewer.md` and of the
  `review/SKILL.md` (the template's `{SKILL_PATH}`), taken from the
  plugin directory that passed the version check below, and tells it to read those
  files. "Load the skill" alone lets a stale
  session load an older cached version.
- **Version check before the first dispatch.** The loaded skill's base directory
  names its version (`.../faithful-rust-port/<version>/skills/...`). Compare it
  with the version `~/.claude/plugins/installed_plugins.json` lists for
  `faithful-rust-port@myers-plugins`. If they differ, the session is running a stale copy
  (`/clear` does not reload plugins): read every skill file, the template included,
  from the installed `installPath` instead, and tell the user to restart Claude Code.
  A harness with no `installed_plugins.json` skips the check and passes the paths
  of the copy it loaded.
- **A path the dispatch names wins.** If the brief gives the skill files by path,
  read them there and pass those paths on. The version check then does not apply:
  neither the installed copy nor a copy the harness loaded by name replaces them.
- **The diff travels as a diff-only file** (`{DIFF_FILE}`), without commit
  messages or the porter's rationale. Fill `{WIRING}` with the unchanged files the unit relies on (shim, export
  map, build lines), `{LIBRARY_PLANK}` with `no`, or, on a library plank, the
  stay-C headers and the unit's release-gate output, and `{PROGRAM_PLANK}` with
  `no`, or, on a program plank, the contract list, the constructors and their
  order rule, the environment and fds it passes across `exec`, and the unit's
  release-gate output (the oracle result with exec'd children's environment
  and fd table, and the generated-artefact byte differential if the unit
  builds one). For a plugin or a program that loads plugins, add the plugin
  inputs the template's `{PROGRAM_PLANK}` entry lists. Fill `{C_BUG_RULE}` with
  the port's rule, `mirror` or `fix`, from its `PORTING.md` or the project's agent
  instructions (`library-planks.md` *The C-bug rule*); under `fix`, add the path
  of the kept-C-bugs list and of the consumers' source. For a Phase 2 item on a
  program plank, add `Phase 2`, the item's upgrade kind, whether the member runs
  as PID 1, and the hot list from the member's `PORTING.md` (each hot file with
  its count, pin and date; `none` if no file is hot).
- **An `ESCALATE` finding goes to the project's owner.** It is a C-bug fix that
  breaks a real consumer. Neither the controller nor the implementer settles it,
  and the item does not merge with that fix until the owner has ruled.
- **`C BUGS STILL MIRRORED`** in the report (rule `fix`) is work: fix each bug, or
  list it as kept with its reason, before the item merges. In Phase 2, file it as
  an item of its own.
- **Ported-units-only:** the gate runs **only on tasks whose diff touches ported units**
  (has C-reference anchors). Pure infra / test-harness / tooling tasks skip it.

## The anchor-harvest handoff (D3)

The mapping the reviewer needs is a **byproduct of porting**, not a separate artifact:

- The **implementer writes the C-reference anchors as it ports** — `// C: <file>:<name>`
  on each ported function and data item, per the catalog's *Anchor comments and the
  harvest*, which also gives the harvest command.
- The **controller harvests `{C_REFERENCE_MAPPING}` from the task's diff** (greps the
  anchors out of the just-written code) and fills the field of the `faithful-port-reviewer`
  template.
- Because the mapping *is* the code, it cannot drift from the code and needs no separate
  planning artifact.
- The reviewer **never receives the porter's prose/rationale** — only the diff + the
  harvested mapping. That isolation is the point.

**When the harvest finds no anchor (the `remediate` / pre-skill case), do NOT absorb it
silently.** In a `new` port the implementer writes anchors as it goes, so the harvest is a
clean grep. But in `remediate` — and any port written before the anchor convention — a unit
often ties to its reference only by **prose** (a doc-comment / file-header "Mirrors FreeBSD
`foo()` L251-269"), with no greppable `// C:` anchor. The controller still resolves the
mapping (read the prose, open the reference, hand-build the `{C_REFERENCE_MAPPING}` line) so
the gate can run — **but a hand-resolved anchor is a method gap, not a free pass.** Two
required actions, never just the first:
  1. **Emit it as `MISSING ANCHOR` in the sweep's `METHOD GAPS` block** ("anchor back-filled
     by controller — was prose-only"), so the pre-skill port's anchor debt is *visible* and
     does not read as "fully anchored." Silently hand-building the mapping is exactly how a
     whole un-anchored file passes a remediate sweep with no finding.
  2. **Back-fill the real `// C:` anchor into the code** as part of the remediate fix, so the
     next harvest greps mechanically and the debt is actually paid down — not re-resolved
     from prose every sweep. (`review`'s MISSING-ANCHOR method-gap, broadened
     beyond `[D-heavy]` to cover exactly this harvest-mechanics harm.)

## Relationship to the other skills

- **`run`** (this skill) = the **lifecycle / orchestration**: the three
  entries, the triage/oracle-sequencing step, the re-sweep/re-prove closes, and the
  mandatory review gate.
- **[`method`](../method/SKILL.md)**: faithful → prove → idiomatic; the idiom/translation
  catalog; diff-stability gating. Used at the plan rung (shapes the plan) and per-item in the
  fix loop.
- **[`review`](../review/SKILL.md)** is the **check**: the divergence taxonomy, the re-derive-
  independently method, sweep mode, and the `faithful-port-reviewer.md` gate template.
- **`rust-correctness-by-construction`** (separate plugin) = the **type-technique catalog**
  for the idiomatic phase.
