# TARN32 — Project Plan

As of 2026-12-07 · Alex

## Vision and scope

TARN32 is an open-source fantasy console with PSX-style 3D and classic 2D graphics. Games are TypeScript carts that run under hard, host-enforced limits. They run the same on Windows desktop and, later, on a Raspberry Pi.

**Goals**

- A recognisable PSX look: low resolution, affine texture wobble, vertex snapping, dithering, 15-bit colour.
- A small, stable, documented API that is fun to write games against.
- Real limits: a cart cannot exceed its memory or CPU budget or reach outside its sandbox.
- Carts get no ambient authority: no file, network or OS access beyond the TARN32 API. In-process QuickJS is not a hardened security boundary, so engine exploits are out of scope.
- An eventual standalone console that boots into a launcher and is played with a PSX-era-style controller.

**Non-goals for v1**

- Emulating PSX hardware or running PSX software.
- Deterministic replays or lockstep netplay.
- An integrated studio (code, sprite, map and audio editors).
- Physical cartridges, custom circuit boards or a custom enclosure.
- More than two players.

The project uses no Sony trademarks: "PSX" and "PlayStation" and the button symbols stay out of the name, logo and UI. Host, SDK and tools are dual-licensed MIT OR Apache-2.0; cart authors choose their own licence.

## Architecture

A native Rust host runs each cart's JavaScript in an embedded QuickJS engine and owns everything else: rendering, audio, input, storage and limits. Carts are written in TypeScript and bundled to plain JavaScript.

**Host (Rust)**

- Engine: quickjs-ng through the `rquickjs` crate.
- Platform layer: SDL3 for window, input, audio device and timing.
- Renderer: a software rasteriser into a 320 × 240 framebuffer, presented by SDL with integer scaling (see Rendering).
- One native binary per platform; no runtime to install.

**Cart runtime contract**

- One QuickJS runtime and context per cart. The host registers one native module, `tarn32`, and exposes nothing else: no file system, network, timers or OS access. `eval` inside the cart is allowed; it can only reach what the cart can already reach.
- Memory: `set_memory_limit` caps the cart's JS heap. The host must use QuickJS's default allocator, because rquickjs ignores the limit with a custom allocator. Compiling the bundle counts against the limit.
- Out-of-memory is an ordinary JS exception that a cart could catch, so the host treats any allocation failure as fatal and halts the cart, whatever the cart does next.
- CPU: an interrupt handler aborts a callback that exceeds the watchdog (see Virtual specification). Returning `true` raises an uncatchable exception. The handler only runs between bytecode instructions, so the API exposes no long-running native builtins.
- Stack: `set_max_stack_size` turns infinite recursion into an error instead of a host crash.
- Promise jobs: the host drains `execute_pending_job` after each callback, inside the same watchdog, and caps the number of jobs per tick.
- Any uncaught exception, out-of-memory, stack overflow or abort halts the cart and shows an error screen with the message and stack trace. The host stays responsive and offers reload or quit.
- Carts ship as JavaScript source. The host never loads QuickJS bytecode from a cart, because bytecode is not verified.

**Frame model**

- One tick is one frame. The host calls `update()` then `draw()` once per tick at 60 Hz; a cart may declare 30 Hz in its manifest.
- On displays that are not 60 Hz, the host keeps the 60 Hz tick and presents the latest frame (frames are repeated or dropped).
- `draw()` records commands into a host-owned command buffer; the host renders after `draw()` returns.
- Heavy maths stays in the host: QuickJS has no JIT. 3D geometry is submitted in batches (typed arrays plus a transform), never triangle by triangle from JS.

**Repository layout (Cargo workspace)**

- `tarn32-core`: renderer, audio mixer, cart runtime, limits. No platform dependencies, so it is unit-testable headless.
- `tarn32-bench`: headless binary (no SDL) that runs carts and benchmarks the JS runtime and renderer. Runs over SSH on a Pi.
- `tarn32-host`: SDL3 front end, error screen, dev overlay, hot reload; the launcher arrives in M5.
- `tarn32-cli`: `run`, `convert`, `pack` and `check` (binary name `tarn32`).
- `sdk/`: `tarn32.d.ts`, the esbuild and `tsc` configs and a cart template folder.
- `docs/`: this plan, the API reference, render specs and architecture decision records (ADRs).

## Virtual specification

Every limit below is enforced by the host, and every number is provisional until it has been measured on the reference board. The spec is frozen at API v1.0, not before.

| Resource | Provisional limit | Enforcement |
| --- | --- | --- |
| Display | 320 × 240, 15-bit colour (RGB555), 60 Hz tick, optional 30 Hz | Fixed framebuffer |
| JS heap | 4 MiB, including QuickJS's own per-cart overhead; asset data never enters the JS heap | `set_memory_limit`; overrun halts the cart |
| CPU | Soft budget per tick, scaled to the reference board (dev overlay warning); hard watchdog of 2 s per update/draw and 10 s for init, the same on every platform | Interrupt handler; numbers set from measurement |
| Texture memory | 1 MiB for textures and palettes; framebuffers are host-owned and not counted | Upload fails when full |
| 3D | 4,096 submitted triangles per frame; textures up to 256 × 256 | Excess triangles dropped and counted |
| 2D | 256 sprites per frame; 2 tilemap layers | Excess sprites dropped and counted |
| Audio memory | 512 KiB of sample data (IMA ADPCM, about 47 seconds of mono at 22 kHz; decoded to PCM16 at load, the budget counts encoded bytes) | Upload fails when full |
| Audio output | 16 voices, 44.1 kHz stereo mix; one streamed music track playing at a time, not counted against audio memory | Voice allocation fails when full |
| Cart size | 16 MiB uncompressed | Checked at pack and load |
| Save data | 128 KiB per cart | Write fails when over |
| Input | 2 controllers (see Input) | — |

**What the limits mean**

- Memory, storage and draw limits are enforced identically on every platform, so a cart within them on desktop is within them on the console.
- CPU is different, because desktop is many times faster than a Pi. The hard watchdog is deliberately generous and identical everywhere; it only catches hangs, and it is disabled while a debugger is attached.
- The real CPU budget is soft. The dev overlay multiplies measured JS time per tick by a scale factor for the reference board and shows it against the budget. An optional console-speed mode drops ticks when the scaled time would overrun, so authors feel console speed on desktop. The scale factor comes from benchmarks on the reference board.
- Heap use differs between 32-bit and 64-bit builds (JS values are smaller on 32-bit), so the 64-bit reference board is the strictest case.
- Exceeding a draw budget never crashes a cart. Excess work is dropped and counted in the overlay.

## Carts, API and toolchain

A cart is a ZIP file holding a manifest, one bundled JavaScript file and converted assets. During development the host runs the same layout straight from a folder.

**Cart format**

- `manifest.json`: id (reverse-DNS style, stable across versions), title, version, API version, tick rate (60 or 30), player count, save size.
- `main.js`: one ES module produced by esbuild. It exports `init`, `update` and `draw`.
- `assets/`: textures, palettes, meshes, tilemaps and samples in TARN32's own binary formats (produced by `tarn32 convert`).
- Validation at load: size limits, no duplicate or absolute paths, ZIP decompression limits, manifest schema, API version supported.

**API**

- Defined in one file, `tarn32.d.ts`. It is the spec and the TypeScript typings at the same time. It grows per milestone: about 10 functions in M1, the 2D surface in M2, 3D in M3.
- Carts import the host module: `import { gfx, snd, input, save, sys } from "tarn32"`.
- v1 surface: clear, sprites, tilemaps, bitmap text, mesh batches with camera and transform, button and stick state, sound effects and music, load and save, and `sys.log` for debug output to the overlay and console.
- Bulk data crosses the JS/host boundary as typed arrays, so a frame costs few host calls.
- The API is versioned with semver. A cart declares the version it targets; the host runs every cart whose major version it supports.

**Saves**

- One save blob per cart id, up to the manifest's declared size (maximum 128 KiB).
- Writes are atomic (write a temporary file, then rename). Migration between cart versions is the cart's job.

**Toolchain**

- The cart template folder in `sdk/` holds `tarn32.d.ts`, `tsconfig.json` and the build script. A scaffolding command (`npm create tarn32`) comes after v1.
- Build: `tsc --noEmit` for type checking (esbuild does not typecheck), then `esbuild --bundle --format=esm --external:tarn32 --target=es2023 --keep-names` with a source map, unminified, so stack traces point at TypeScript lines.
- `tarn32 run <folder>` spawns esbuild in watch mode and restarts the cart when `main.js` changes. Keeping state across reloads is a later feature.
- `tarn32 convert` turns PNG into indexed textures and palettes and WAV into IMA ADPCM (M2); glTF meshes follow in M3. Tiled maps are imported after v1; until then tilemaps are built from JSON arrays.
- `tarn32 pack` builds the ZIP and `tarn32 check` validates a cart (M4).
- Music is supplied as Ogg Vorbis files and used as-is.

## Rendering, audio and input

The first renderer is a software rasteriser in Rust. It needs no GPU features beyond presenting one texture per frame, makes the PSX quirks straightforward to reproduce and can produce pixel-identical output on every platform. That last property holds only if rasterisation after projection uses integer or fixed-point maths and trigonometry comes from the `libm` crate rather than the platform's maths library. Golden-image tests in CI enforce it.

**Rendering**

- Output: 320 × 240 RGB555 framebuffer, shown with nearest-neighbour integer scaling and a border. That gives 3× on 720p, 4× on 1080p (1280 × 960, leaving a border) and 6× on 1440p. Non-integer scaling shimmers, so it is not offered.
- PSX look, always on: affine texture mapping, screen-space vertex snapping, ordered dithering to 15-bit colour, nearest-neighbour texture sampling.
- 3D: textured and untextured triangles and quads, flat and Gouraud shading, near-plane clipping, backface culling, PSX-style blend modes (average, add, subtract).
- Depth: ordering tables, as on the PSX. Primitives go into depth buckets and draw back to front. There is no z-buffer in v1.
- 2D: sprites with flip and palette; scaled and rotated sprites are drawn as textured quads. Two scrolling tilemap layers, bitmap fonts.
- Draw order: a frame is a list of layers drawn back to front. A layer is a tilemap, a sprite batch or a 3D batch; each 3D batch is sorted by its own ordering table.
- Textures: 4-bit and 8-bit indexed with palettes, and 16-bit direct colour.
- Before each renderer milestone, a one-page render spec in `docs/` fixes the details an implementer needs: coordinate system and winding, snap grid, dither matrix, transparency rule, ordering-table bucket count and depth key, how quads and text glyphs count against budgets, tile and map sizes.
- A GPU renderer (GLES 3.0) is added only if measurements on the reference board show the software renderer cannot meet the budget. It would not run on the Pi 2, whose GPU supports only GLES 2.0. Renderers consume the frame's command buffer, so a second backend needs no API change; the software renderer stays the reference for golden-image tests.

**Audio**

- Mixer in the host with 16 voices: IMA ADPCM samples decoded to PCM16 at load, with pitch, volume, pan, looping (loop start and end points) and a simple envelope.
- Music: one Ogg Vorbis track playing at a time, decoded by a pure-Rust decoder (lewton or symphonia) on a separate thread into a ring buffer.
- The audio callback only mixes: it never allocates, decodes or blocks. Voice stealing: the oldest released voice goes first.
- Later, not v1: full ADSR envelopes, reverb, a tracker or sequencer format.

**Input**

- One virtual controller layout modelled on the dual-analog pads of the era: D-pad, four face buttons, L1/L2/R1/R2, Start, Select, two analog sticks with L3/R3 clicks. Rumble is optional and may be ignored by the platform.
- Face buttons are named by position (south, east, west, north) and shown with neutral glyphs.
- Desktop: keyboard mapping plus any gamepad SDL3 recognises. Dead zones and remapping are host settings, not cart code.
- Hotplug: if a controller disconnects, the host pauses the cart and shows a prompt.
- Original controllers through an adapter are a later hardware task.

## Platforms and hardware

Development starts on Windows desktop. ARM builds are produced from the first milestone so that Pi problems surface early, and the reference board is bought only once the renderer exists to benchmark.

**Platforms**

| Platform | Role | Headless build (`tarn32-core`, `tarn32-bench`) | Full host with SDL3 |
| --- | --- | --- | --- |
| Windows x64 | Primary development platform | M0 | M0 |
| Linux x64 | CI builds and headless tests | M0 | M0 |
| Linux ARMv7 (32-bit) | Smoke tests on the Raspberry Pi 2 already owned | M0, via `cross`; rquickjs needs its `bindgen` feature here | M1, SDL3 built from source with a sysroot |
| Linux ARM64 | Reference console platform | M0, via `cross` | M1, SDL3 built from source |

**Raspberry Pi 2 (owned, 1 GB)**

- Runs Raspberry Pi OS 32-bit only; the 64-bit image does not support the Pi 2.
- In M1, `tarn32-bench` runs over SSH on the Pi 2 to measure QuickJS throughput and host-call cost on real ARM hardware. If the Pi 2 has not turned up by then, buying the reference board moves forward to M1.
- It is not the reference board. Its CPU is much slower than current boards, so its numbers set no budgets; they only show whether the design is in the right range.
- The software renderer needs no GPU features beyond presenting a texture, so the Pi 2's old GPU is not a blocker.

**Reference board**

- Bought at the start of M3, when the 3D renderer is first benchmarked (or in M1 if the Pi 2 cannot be found), and before any budget is frozen.
- Candidates: Raspberry Pi 4 or Raspberry Pi 5. Chosen by price, availability and the benchmarks run on the Pi 2 and desktop up to then.
- The CPU budget, triangle budget and scale factor for the desktop overlay are all calibrated on this board.

**Console software (from M5)**

- Raspberry Pi OS Lite, booting straight into the TARN32 launcher through a systemd service, with KMS/DRM fullscreen and no desktop environment.
- Read-only root file system with a separate writable partition for saves and settings, so power loss cannot corrupt the system.
- SSH stays available for development. Carts are copied to internal storage or loaded from a USB stick.

## Milestones

Each milestone ends with something runnable and a named test cart. There are no dates: this is a hobby project, worked on in order.

| Milestone | Exit criterion | Test cart |
| --- | --- | --- |
| M0 Repository | Cargo workspace; CI builds `tarn32-core` and `tarn32-bench` for all four targets and `tarn32-host` for Windows and Linux x64; licence files; `docs/` with this plan and the ADRs | — |
| M1 Runtime spike | Minimal `sdk/` (esbuild and `tsc` configs, `tarn32.d.ts` with about 10 functions); window with integer-scaled 320 × 240 framebuffer; a TypeScript cart from a folder runs `init/update/draw`; input and `sys.log` work; overlay shows frame and JS time; all runtime-contract failures halt the cart with an error screen; `tarn32-bench` measures JS throughput and host-call cost on desktop and the Pi 2 | `hello` (moving rectangle) plus `bad-carts`: allocates forever, catches out-of-memory and continues, loops forever, recurses forever, endless promise chain, throws, 1 MB bundle |
| M2a 2D graphics | Sprites, two tilemap layers, bitmap text, hot reload, `tarn32 convert` for PNG, render spec for 2D, golden-image tests | Breakout, without sound |
| M2b Audio | Mixer, IMA ADPCM effects, streamed Ogg music, `tarn32 convert` for WAV | Breakout, with sound |
| M3 3D slice | Reference board bought; render spec for 3D; mesh batches, camera, ordering tables, all PSX effects, glTF conversion; benchmarks at the triangle budget on desktop and board; software-vs-GPU decision recorded as an ADR | A low-poly scene a player can walk or drive around |
| M4 Cart workflow | ZIP packing and validation, saves, `tarn32 check`, API reference generated from `tarn32.d.ts` | The M2 and M3 carts, packed |
| M5 Console | Board boots into a controller-driven launcher, picks and runs carts, recovers from bad carts; read-only root with a separate save partition | All carts so far |
| M6 API v1.0 | Budgets calibrated and documented, spec frozen, compatibility tests for the cart format and API | One new cart built only from the docs |

Later, after v1.0: state-preserving hot reload, Tiled import, `npm create tarn32`, a boot-time target, reverb and a music sequencer, more players, original-controller adapter, physical cartridges and enclosure, an integrated studio.

## Open decisions and risks

The main risk is performance on the Pi: QuickJS is an interpreter and the renderer runs on the CPU. Both are measured early (M1 and M3) so the API can still change.

**Open decisions**

| Decision | Decided by | When |
| --- | --- | --- |
| CPU budget numbers and the desktop scale factor | Benchmarks on the reference board | M3 |
| Final JS heap, texture and triangle limits | Test carts at the limits | M3–M6 |
| Reference board: Pi 4 or Pi 5 | Price, availability and M1–M3 measurements | Start of M3 (M1 if the Pi 2 is not found) |
| Software renderer only, or add GLES 3.0 | Benchmarks on the reference board | M3 |
| Sprites per scanline limit, or per frame only | Feel of the M2 game | M2 |
| Trademark checks for TARN32 in the EU and German registers (classes 9 and 28) | Author | Before first public release |

**Risks**

| Risk | Mitigation |
| --- | --- |
| QuickJS too slow for game logic on the Pi | Measured in M1; batch-oriented API keeps per-frame JS work small; budgets set from measurements |
| Software renderer too slow at the triangle budget | Lower the budget, multithread the rasteriser, or add a GLES backend (M3 decision) |
| JS objects use more memory than expected, so 4 MiB is tight | Measure real carts in M2; adjust the limit before v1.0 |
| Host-call overhead dominates frame time | Measured in M1; typed-array batch calls |
| Scope grows beyond a solo hobby project | Strict non-goals; later features listed separately; each milestone ends with a playable cart |
| Rust crates (SDL3 bindings, rquickjs) change or stall | Wrap them behind `tarn32-core` interfaces; pin versions |

**References**

- PSX hardware: [psx-spx](https://psx-spx.consoledev.net/)
- QuickJS fork: [quickjs-ng](https://github.com/quickjs-ng/quickjs)
- rquickjs: [github.com/DelSkayn/rquickjs](https://github.com/DelSkayn/rquickjs)
- SDL3: [wiki.libsdl.org](https://wiki.libsdl.org/SDL3/FrontPage)
- Fantasy console precedents: [TIC-80](https://github.com/nesbox/tic-80), [WASM-4](https://wasm4.org/), [PICO-8](https://www.lexaloffle.com/pico-8.php)
