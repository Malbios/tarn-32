# ADR-0001: Cart runtime — QuickJS + TypeScript, Rust host

**Status:** Accepted (2026-12-05)

## Context
The original plan loaded compiled F# assemblies as carts. A review found this makes the console's limits unenforceable: there is no hard cap on managed heap memory, no way to stop a runaway loop in-process, and loaded assemblies are not sandboxed. The primary project goal is PSX-style graphics; F# was a nice-to-have.

## Decision
- Carts are **JavaScript**, authored in **TypeScript** and bundled to a single ES module with esbuild (type-checked with `tsc --noEmit`).
- Carts run in an embedded **QuickJS** engine: quickjs-ng through the `rquickjs` crate.
- Limits are enforced by the host: memory limit (default allocator required, since rquickjs ignores the limit with a custom allocator), interrupt handler as a watchdog, maximum stack size, and capped promise jobs. Carts get no file, network or OS access.
- Any allocation failure is fatal to the cart, even if the cart catches the exception.
- Carts ship as **JS source, not QuickJS bytecode** (bytecode is unverified and unsafe to load from untrusted sources).
- The cart API is defined in `tarn32.d.ts`, which serves as both the spec and the TypeScript typings.
- QuickJS has no JIT: heavy maths (vertex transform, lighting, PSX effects) lives in the host. 3D is submitted in batches (typed arrays + transforms), never per-triangle from JS.
- **Host language: Rust.** Code will be mostly AI-written, so compiler strictness is the priority. Rust also gives a single native binary on the Pi and no GC pauses in the render or audio loops. rquickjs describes itself as mostly stable; the SDL3 bindings are pre-1.0, so both are pinned and kept behind `tarn32-core` interfaces.
- In-process QuickJS is not a hardened security boundary; engine exploits are out of scope.

## Consequences
- CPU budgets are soft and scaled to a reference board; the hard watchdog is generous and identical on every platform.
- The software renderer, ordering tables and platform order are decided in `docs/PLAN.md`, not here.

## Open
- CPU and memory budget numbers, set from measurements: QuickJS on the Pi 2 in M1, the reference board (Pi 4 or 5) in M3.
