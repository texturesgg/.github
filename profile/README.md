# textures.gg

Open-source GameCube/Wii asset tooling, clean-room *Super Smash Bros. Melee* libraries and specifications, and the [textures.gg](https://textures.gg) community catalog.

## Open Specifications (CC0-1.0)

Vendor-neutral, client-agnostic specifications for Melee ecosystem integration boundaries:

| Spec / Repo | Purpose | Status |
| --- | --- | --- |
| [**`mep`**](https://github.com/texturesgg/mep) | Melee Ecosystem Proposals overview, lifecycle, and reference implementations | Active |
| [**`MEP-1`**](https://github.com/texturesgg/mep/blob/main/mep-1.md) | Asset Packs (`pack.json`, RFC 8878 Zstd patches), fail-closed Tier A/B `.dat` cosmetic safety, and offline `.mep1` fingerprint bundles | Draft v0 |
| [**`MEP-2`**](https://github.com/texturesgg/mep/blob/main/mep-2.md) | Read-only local NDJSON Game Status Protocol (Unix socket / loopback TCP / OBS SSE bridge) for overlays, Discord RPC, and tournament tools | Draft v0 |
| [**`MEP-3`**](https://github.com/texturesgg/mep/blob/main/mep-3.md) | Local-only, token-authenticated, capability-gated NDJSON Session & Scenario Handoff protocol for launchers, matchmaking, and training tools | Draft v0 |

## MIT Libraries

Reusable, clean-room Rust crates designed to work across ports, emulators, editors, browsers, and Blender (with C99/C++17, Python, and WebAssembly bindings where noted):

| Crate / Repo | Purpose | Languages |
| --- | --- | --- |
| [**`gx-texture`**](https://github.com/texturesgg/gx-texture) ([crates.io](https://crates.io/crates/gx-texture)) | Game-agnostic GameCube & Wii GX texture codec (decode, encode, CMPR, palette quantization) | Rust, C99, Python, WASM |
| [**`gc-iso`**](https://github.com/texturesgg/gc-iso) ([crates.io](https://crates.io/crates/gc-iso)) | GameCube/Wii disc reader & in-place GCM replacer with optional compressed images (`RVZ`/`GCZ`/`CISO`/`WIA`/`WBFS`), overlay FST, and Dolphin `DVD` ABI | Rust, C99/C++17 |
| [**`gc-mtx`**](https://github.com/texturesgg/gc-mtx) ([crates.io](https://crates.io/crates/gc-mtx)) | Bit-exact GameCube/Wii Gekko & Broadway `MTX`/`VEC`/`QUAT`/`MTXStack` math (`frsqrte`/`fres`, 26-bit `frC`, FMA) | Rust (`no_std`), C99/C++17, WASM |
| [**`gc-card`**](https://github.com/texturesgg/gc-card) ([crates.io](https://crates.io/crates/gc-card)) | Clean-room Dolphin-compatible GameCube memory card (GCI-folder) library and `CARD` ABI | Rust, C99/C++17, WASM core |
| [**`tgg-hsd`**](https://github.com/texturesgg/tgg-hsd) ([crates.io](https://crates.io/crates/tgg-hsd)) | HAL HSD (`.dat`) archive parser, mutable block graph, GX mesh/stripifier/animation codecs, and clean-room [MEP-1](https://github.com/texturesgg/mep/blob/main/mep-1.md) cosmetic-safety verifier (`.mep1`) | Rust, C99, Python, WASM |
| [**`melee-pack`**](https://github.com/texturesgg/melee-pack) ([crates.io](https://crates.io/crates/melee-pack)) | Host-agnostic [MEP-1](https://github.com/texturesgg/mep/blob/main/mep-1.md) Melee asset pack manifest (`pack.json`), `.zip`/directory I/O, RFC 8878 Zstd raw-prefix patches, and verification | Rust, C99/C++17, WASM core |
| [**`melee-status`**](https://github.com/texturesgg/melee-status) ([crates.io](https://crates.io/crates/melee-status)) | Clean-room [MEP-2](https://github.com/texturesgg/mep/blob/main/mep-2.md) read-only local Melee game status stream (NDJSON, discovery, throttling, OBS SSE bridge) | Rust, C99/C++17, WASM core |
| [**`melee-replay`**](https://github.com/texturesgg/melee-replay) ([crates.io](https://crates.io/crates/melee-replay)) | Lean, zero-Arrow Melee replay library (`.slp` reader, streaming writer, console match codec, Gecko walker, deterministic differ; extensible for Gelee & MEP-4) | Rust, C99/C++17, WASM core |
| [**`melee-handoff`**](https://github.com/texturesgg/melee-handoff) ([crates.io](https://crates.io/crates/melee-handoff)) | Clean-room [MEP-3](https://github.com/texturesgg/mep/blob/main/mep-3.md) Session & Scenario Handoff control plane (token auth, capability gating, local Unix/loopback transport) | Rust, C99/C++17, WASM core |

> **Migrating from older crates?** `dat-edit` and `hal-dat-raw` have been superseded by MIT-licensed **`tgg-hsd`**. `dat-parser` remains available as the GPL-3.0 scene and draw-evaluation layer backing `hsd-render` and `tgg-studio`.

## Apps, Port & Platform (GPL-3.0)

| Repo | Purpose |
| --- | --- |
| [**`tgg-melee`**](https://github.com/texturesgg/tgg-melee) | Native open-source PC port of Melee (custom SDL3 GPU GX renderer, Luau & C modding playground, MEP-2 status) |
| [**`texturesgg`**](https://github.com/texturesgg/texturesgg) | Desktop creator studio (`tgg-studio`), CLI (`tgg`), and rendering crates (`hsd-render`, `melee-dat`) |
| [**`site`**](https://github.com/texturesgg/site) | [textures.gg](https://textures.gg) catalog, Cloudflare Workers API, and distribution layer (supporting Slippi, Gelee, and `tgg-melee`) |
| [**`mods`**](https://github.com/texturesgg/mods) | Official open-source mods for `tgg-melee` |

---

All repositories, specs, and conformance test vectors are **clean-room / BYOD** — they contain zero Nintendo assets or game binaries. Running or patching Melee always uses your own clean NTSC 1.02 disc image (`GALE01` rev 2).
