# Escapes

An **escape** is a port bug found after its code passed the faithful-port review: a failing test in CI or in a nightly, a crash, a wrong byte on disk, a peer that refuses the port. The fix closes one site. The escape method closes the shape, because an escaped defect is a translation habit, and a habit leaves copies.

Run the steps in order. Each ends on its completion criterion.

## 1. Classify

Name the class (1–6 in `SKILL.md`) the bug belongs to and the reference function whose behavior the port missed. Then name the check that would have caught it: the checklist item, the lens row, the gate-ledger condition.

**Done when** the escape has a class, a reference function, and either a named check that should have caught it or the words "no check covers this". The second answer is the valuable one: it is a gap in this skill, and step 5 turns it into an edit.

## 2. Re-review the fix with its callers

Gate the fix like any diff, and widen the mapping to the fixed function's callers and to the reference functions they port. The first review passed this code once, so re-reading only the fixed lines repeats what that review did. The callers are where a second consequence of the same mistake hides.

**Done when** the reviewer has re-derived the fixed function and every caller in the mapping from the reference, and its report lists no divergence or each one is filed.

## 3. Sweep for siblings

Write the escape's shape as a query a search can run: a grep for the idiom, a call pattern, or a structural description precise enough that two people would flag the same sites ("every read path that returns zeros for an empty block pointer without calling `dbuf_find` first"). Run it across the whole codebase, not the module the bug was in. Visit every match.

**Done when** every match is accounted for: fixed, filed as its own ticket, or shown faithful with the reference line that proves it. A sweep that stops at the first clean module reads as "covered everything" when it didn't.

## 4. Guard a substituted construct

When the shape is a construct the port added and the reference does not have — a port-only registry, a second translation of one function, state keyed by id where the reference holds a pointer — fixing the sites is half the job. Add a guard: a registry and a test that walks the pinned reference (as for tunables and nvlist keys), or a lint that fails on the construct's next use. Then the next copy fails a test instead of escaping.

**Done when** the guard test exists, fails on a reintroduced copy, and is part of the suite.

## 5. Record

Add an entry to the project's escapes ledger (create it beside the project's divergence ledger, or at the port root, if it does not exist): the bug, its class, the check that should have caught it, and the sibling count from step 3. When step 1 found no covering check, draft the edit to this skill: a new lens row, a checklist item, a gate-ledger condition. Add it to the entry, ready to propose.

**Done when** the ledger entry exists and, for a "no check covers this" escape, the drafted skill edit is attached to it.

## Worked shapes

- **Gate breadth, a fast path missing its check.** A DMU read treated an empty block pointer as a hole, returning zeros, without first asking the dbuf cache as upstream's `dbuf_hold_impl` does. While a sync grew the object's tree, every block of the object read back as zeros. The step-3 query ("empty block pointer → zeros, no `dbuf_find`") found the same shortcut in the meta-dnode walk.
- **A drain missing on a hand-off.** An owner hand-off exported a pool right after a read-only import. Upstream's export drains the eviction taskq only when sync is on, and a read-only import never turns it on. The hand-off needed upstream's `spa_evicting_os_wait` before `spa_export`, and its test passed only while the eviction lost the race.
- **A substituted construct.** Tunables ported as Rust `const`s: setting one changed nothing. Each was fixed singly until a registry plus a guard test that walks the C's `ZFS_MODULE_PARAM` lines closed the family, at 213 of 381 registered.
