<div align="center">

  <h1>lnlab</h1>
  <p><strong>Two real LDK Lightning nodes compiled to WebAssembly, running in a Web Worker.</strong></p>

  <p>
    <a href="https://github.com/GandalNexus/lnlab/actions/workflows/ci.yml">
      <img alt="CI" src="https://github.com/GandalNexus/lnlab/actions/workflows/ci.yml/badge.svg" />
    </a>
    <a href="./LICENSE">
      <img alt="License: AGPL v3" src="https://img.shields.io/badge/License-AGPL%20v3-blue.svg" />
    </a>
  </p>

</div>

lnlab is the Lightning engine of [BitLab](https://github.com/GandalNexus/bitlab). It wires the
`lightning` crate (LDK 0.2) by hand for the browser — where LDK's stock `wasm32` support stops
short — and exposes a single `LnLab` object that drives **two independent Lightning nodes** (A and
B) inside one Web Worker. No simulation: real node keys, real Noise handshakes, real HTLCs.

## What the crate does

- **Two real nodes** — full LDK channel lifecycle: open (funding transaction built and signed by
  the host), close, list; BOLT11 invoices signed with the node's own key; BOLT12 offers with
  encrypted onion messages; invoice and offer decoding.
- **In-process peer link** — nodes A and B are joined by a memory-pipe `SocketDescriptor`
  (`src/sockets.rs`), so the whole Lightning conversation stays inside the worker. No TCP stack,
  no server.
- **Host-driven chain** — the host feeds blocks with `LnLab.chain_block(height, hex)` and receives
  broadcast transactions through the `lnlabHost.hostBroadcast` hook; fee rates come from the host
  (`LnLab.set_fees`).
- **Host-driven persistence** — LDK's `KVStoreSync` is implemented over a dirty-set store
  (`src/store.rs`): the host pulls `LnLab.kv_dirty()` and persists the entries to IndexedDB. The
  crate never writes to disk itself.
- **Observability** — LDK log records are captured in a bounded tail returned by
  `LnLab.logs(node)`; panics surface in the browser console (`console_error_panic_hook`).

## What stays outside the crate

lnlab is deliberately a pure computation library: no network I/O, no storage, no timers. The host
(BitLab's worker) owns the chain connection, persistence, the event loop (`LnLab.tick()`) and the
UI. This is what keeps the crate testable and reusable outside BitLab.

## Build

```bash
rustup target add wasm32-unknown-unknown
cargo build --release --target wasm32-unknown-unknown
wasm-bindgen --target no-modules \
  --out-dir target/wbindgen-out \
  target/wasm32-unknown-unknown/release/lnlab.wasm
```

Requires `wasm-bindgen-cli 0.2.100` (pinned by the crate). BitLab automates these steps and ships
the generated glue in `public/lnlab/` through `scripts/build-lnlab.sh`.

## Using lnlab in BitLab

BitLab consumes this repository as a git submodule mounted at `rust/lnlab`:

```bash
git clone --recurse-submodules https://github.com/GandalNexus/bitlab.git
# or, in an existing clone:
git submodule update --init rust/lnlab
```

The generated WASM artifacts are committed in BitLab, so no Rust toolchain is needed to run the
app — only to rebuild the WASM from source.

## License

AGPL-3.0-or-later, same as BitLab. See [LICENSE](./LICENSE).
