# Security Policy

## Reporting a vulnerability

Report suspected vulnerabilities privately to **ibousv@proton.me** (or open a
GitHub Security Advisory on this repository). Please do not open a public
issue for anything that looks exploitable.

You will get an initial acknowledgment within 72 hours and a follow-up with
the assessment and the planned fix timeline.

## Scope

lnlab compiles two LDK Lightning nodes to WebAssembly and runs them in a
browser Web Worker. Good things to look at:

- the wasm-bindgen boundary (`src/lib.rs`): every exported method and every
  `JsValue` crossing to the JS host;
- the KV store sync protocol (`src/store.rs`) and the events replay path
  (`src/events.rs`);
- key handling: node seeds come from the host and must never leave the
  worker (the crate never persists seeds — only the LDK `KVStore` payloads).

## Support

Only the latest commit on `main` is supported. The crate is consumed by
[BitLab](https://github.com/GandalNexus/bitlab) as a git submodule and
compiled there by `scripts/build-lnlab.sh`.

## Accepted risk

`elliptic` (npm, transitive via `bolt11` on the BitLab side) has no patched
release for GHSA-848j-6mx2-7j84 (low). It is documented as an accepted risk
pending a library swap on the BitLab side — it does not affect this Rust
crate.
