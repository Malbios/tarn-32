# TARN32

Open-source fantasy console with PSX-style graphics. Rust host, carts in TypeScript running on embedded QuickJS, software renderer, Windows desktop first, Raspberry Pi later. Solo hobby project; most code is written by Claude and reviewed by the owner.

## Read first

- `docs/PLAN.md` is the source of truth for scope, spec, architecture and milestones. Read the relevant sections before any non-trivial task.
- `docs/adr/` holds the architecture decision records. Do not contradict an accepted ADR; if one needs to change, propose a new ADR instead.

**Current milestone: M0 (Repository).** Update this line when a milestone's exit criteria are met.

## Working rules

- Work milestone by milestone. Do not build features from later milestones, even partially, unless the plan says so.
- For any task bigger than a small fix, state a short plan first (files, crates, approach) and wait for approval.
- New decisions that affect architecture, limits, formats or the cart API get an ADR (`docs/adr/NNNN-title.md`, status Proposed until accepted). Keep `docs/PLAN.md` in sync when a decision changes it.
- Every new dependency needs a one-line justification in the PR description. Pin versions; prefer pure-Rust crates.
- Small, focused PRs. One milestone task per branch.
- The owner is an experienced F#/C# developer and newer to Rust: prefer clear, explicit code over clever code, and explain non-obvious Rust (lifetimes, unsafe, trait tricks) briefly in PR descriptions.
- All scripts and tooling must work on Windows. Use `cargo xtask` (Rust) for build automation instead of bash or PowerShell scripts.

## Invariants (never break these)

Cart runtime (see PLAN "Cart runtime contract"):
- One QuickJS runtime and context per cart; the only module exposed is `tarn32`. No file system, network, timers or OS access for carts.
- Use QuickJS's default allocator; `set_memory_limit` silently does nothing with a custom allocator.
- Any allocation failure halts the cart, even if the cart catches the exception.
- Interrupt handler as watchdog, `set_max_stack_size` set, pending promise jobs drained inside the watchdog with a per-tick cap.
- Never load QuickJS bytecode from a cart. Carts are JS source only.
- A failing cart shows an error screen; the host never crashes or hangs because of cart code.

Engine:
- `tarn32-core` has no platform dependencies (no SDL, no OS-specific code). It must build and test headless on every target.
- Rendering is deterministic: integer or fixed-point maths after projection, trigonometry from the `libm` crate, never the platform maths library. Golden-image tests guard this.
- The audio callback only mixes: no allocation, no locks that can block, no decoding.
- Exceeding a draw budget drops and counts work; it never crashes a cart.
- Renderers consume the per-frame command buffer; the cart API never depends on a specific renderer.

Branding:
- No "PSX", "PlayStation" or Sony button symbols in names, UI, logos or identifiers. Mentioning the PSX in docs as a reference is fine.

## Code conventions

- Rust stable, edition 2024. `cargo fmt` and `cargo clippy --all-targets -- -D warnings` must pass.
- No `unsafe` unless unavoidable; every `unsafe` block needs a `// SAFETY:` comment.
- Libraries use `thiserror` for errors; binaries may use `anyhow`. No `unwrap()`/`expect()` on cart-controlled data.
- Unit tests next to the code; integration tests in `tests/`. Test carts live in `carts/` (e.g. `carts/hello`, `carts/bad-carts`).
- TypeScript in `sdk/` and carts: `strict: true`, ES2023 modules.
- Licence: MIT OR Apache-2.0. New files need no licence header.

## Repository layout (target)

```
Cargo.toml            workspace
crates/tarn32-core    renderer, mixer, cart runtime, limits (no platform deps)
crates/tarn32-host    SDL3 front end, overlay, error screen, hot reload
crates/tarn32-cli     `tarn32` binary: run, convert, pack, check
crates/tarn32-bench   headless benchmark binary (runs over SSH on a Pi)
xtask/                build automation
sdk/                  tarn32.d.ts, tsconfig, esbuild config, cart template
carts/                test carts
docs/                 PLAN.md, adr/, render specs, API reference
```

## Targets

- `x86_64-pc-windows-msvc` (primary dev), `x86_64-unknown-linux-gnu` (CI)
- `armv7-unknown-linux-gnueabihf` (Raspberry Pi 2; rquickjs needs its `bindgen` feature here) and `aarch64-unknown-linux-gnu` (reference console), both cross-compiled with `cross`

## Commands

Fill these in during M0 and keep them current:

- Build: `cargo build`
- Test: `cargo test --workspace`
- Lint: `cargo clippy --all-targets -- -D warnings` and `cargo fmt --check`
- Run a cart: `cargo run -p tarn32-cli -- run carts/hello` (from M1)
