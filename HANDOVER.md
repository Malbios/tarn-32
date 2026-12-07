# Handing TARN32 over to Claude Code

This file is for you, not for the repository. Delete it after setup.

## 1. Create the repository

1. Create a new GitHub repository named `tarn32` (public, no template, no README; Claude Code will create it).
2. Clone it on your Windows machine.
3. Copy these files into the repository root, keeping the folders:
   - `CLAUDE.md`
   - `docs/PLAN.md`
   - `docs/adr/0001-cart-runtime.md`
   - `docs/adr/0002-project-name.md`
4. Commit and push: `git add . && git commit -m "Add plan, ADRs and CLAUDE.md" && git push`

## 2. Install the toolchain (Windows)

- Rust via rustup, with the MSVC build tools (Visual Studio Build Tools, "Desktop development with C++").
- LLVM/Clang (needed by rquickjs's `bindgen` feature for the ARMv7 build; `winget install LLVM.LLVM`).
- Node.js LTS (for TypeScript and esbuild).
- Docker Desktop is only needed if you want to run the `cross` ARM builds locally; CI covers them otherwise.

## 3. First prompt for Claude Code

Start Claude Code in the repository and paste:

> Read CLAUDE.md, docs/PLAN.md and the ADRs in docs/adr. Then implement milestone M0 (Repository) as described in the plan:
> - Cargo workspace with the crates from the target layout (`tarn32-core`, `tarn32-host`, `tarn32-cli`, `tarn32-bench`) plus `xtask`, each with a minimal compiling skeleton and one test.
> - `tarn32-core` depends on rquickjs and runs a trivial JS expression in a test, to prove the engine builds on every target.
> - GitHub Actions CI: fmt, clippy and tests on Windows and Linux x64; `tarn32-core` and `tarn32-bench` cross-built for `armv7-unknown-linux-gnueabihf` and `aarch64-unknown-linux-gnu` with `cross`; `tarn32-host` with SDL3 built on Windows and Linux x64 only.
> - LICENSE-MIT, LICENSE-APACHE, a short README (name, one-paragraph pitch, status: pre-alpha, licence), and .gitignore.
> - Fill in the Commands section of CLAUDE.md.
>
> Start by giving me your plan (files, crate versions you intend to pin, CI jobs) and wait for my OK before writing code.

## 4. After M0

- Check the exit criteria in `docs/PLAN.md` yourself, then update the "Current milestone" line in `CLAUDE.md`.
- Start each milestone with a fresh session: "Read CLAUDE.md and the plan. Plan milestone M1 and wait for my OK."
- Large milestones (M1, M2a, M3) work best split into tasks; ask Claude Code to propose the split first.
- Before M2a and M3, ask for the render spec (`docs/render-2d.md`, `docs/render-3d.md`) first, review it, then implement.

## Still open, outside Claude Code

- EUIPO eSearch and DPMAregister trademark checks for TARN32 (classes 9 and 28) before the first public release.
- Find the Raspberry Pi 2 before M1 ends; otherwise buy the reference board then.
