# ADR-0002: Project name — TARN32

**Status:** Accepted (2026-12-07)

## Context
The project's working name was FC32. A permanent name was needed before the repository, packages and crates are created. Earlier candidates were dropped:
- **Vectra / Vectra32:** existing trademarks in video-game-adjacent classes.
- **Vectar:** too close to Vectra (confusing similarity).
- **Vela / Vela32:** Vela Games Limited (Dublin game studio) holds a VELA GAMES filing covering classes 9 and 28, among others.
- **Vexa:** clashes with VEX, a PS1-style engine; npm name taken.
- **Polara:** existing 2012 game of that name; npm name taken.
- **Kiln, Nightjar, Orrery, Cinnabar:** existing games or game organisations.

## Decision
- The console is named **TARN32**.
- "Tarn" is a small mountain lake. The "32" separates the name from Tarn Adams (Dwarf Fortress) and from the tarn.js npm library.
- Backronym (for the README or boot screen, not the primary meaning): **Triangles And Retro Nostalgia**.
- Identifiers use `tarn32`: crates `tarn32-core`, `tarn32-host`, `tarn32-cli`, `tarn32-bench`; CLI binary `tarn32`; JS host module `"tarn32"`; typings `tarn32.d.ts`.

## Checks done (first pass, 2026-12-07)
- No US trademark for TARN in game software, consoles or toys found; nearest is TARN-Z, apparently in an unrelated field.
- No existing game, studio, engine or console named Tarn found.
- `tarn32`, `tarn-cli` and `tarn-core` are free on npm and crates.io. Bare `tarn` is taken on both (tarn.js on npm, an API-testing CLI on crates.io).
- **Still open:** EUIPO eSearch and DPMAregister checks in classes 9 and 28, before the first public release.
