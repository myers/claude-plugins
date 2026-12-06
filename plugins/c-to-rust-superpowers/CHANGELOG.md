# Changelog

- 1.5.1: `program-planks.md` *Link point*: whole-archive the crate's own object only (compiler_builtins whole kept its weak libm names past `--gc-sections` in GNU ld, 1.63× on ubusd `none`), define a `rust_eh_personality` abort stub for executable links, weaken a Rust `main` in the whole-archived object (`objcopy --weaken-symbol=main`) and keep it out of `cargo test`, and read copy-relocated libc data (`stderr`, `optarg`) through a C accessor so the exports gate matches C.
- 1.5.0: program planks. `c-to-rust-port/references/program-planks.md` (contract, mixed executable link and `main`, constructors, seams, `no_std`, signal handlers, release gates, program-contract diff on resync); a program-plank check at entry in all three modes of `c-to-rust-superpowers`; a Program lens and `{PROGRAM_PLANK}` slot in `faithful-port-review`.
- 1.4.0: class 6 (gate breadth) and the gate ledger, fixture reachability, the drain sub-case of class 1, merge-resolution gating, `escapes.md`.
- 1.3.0: library planks: `references/library-planks.md`, the library-plank check, the catalog's [API] axis, the Library lens.
