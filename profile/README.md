# textures.gg

Open-source GameCube/Wii asset tooling, clean-room *Super Smash Bros. Melee* libraries, and the [textures.gg](https://textures.gg) community catalog.

## MIT Libraries

Reusable, zero-unsafe Rust crates designed to work across ports, emulators, editors, browsers, and Blender (with C99, Python, and WebAssembly bindings where noted):

| Crate / Repo | Purpose | Languages |
| --- | --- | --- |
| [**`gx-texture`**](https://github.com/texturesgg/gx-texture) ([crates.io](https://crates.io/crates/gx-texture)) | Game-agnostic GameCube & Wii GX texture codec (decode, encode, CMPR, palette quantization) | Rust, C99, Python, WASM |
| [**`tgg-hsd`**](https://github.com/texturesgg/tgg-hsd) ([crates.io](https://crates.io/crates/tgg-hsd)) | HAL HSD (`.dat`) archive parser, mutable block graph, GX mesh/stripifier/animation codecs, and clean-room MEP-1 cosmetic-safety verifier (`.mep1`) | Rust, C99, Python, WASM |
| [**`melee-pack`**](https://github.com/texturesgg/melee-pack) ([crates.io](https://crates.io/crates/melee-pack)) | Host-agnostic MEP-1 Melee asset pack manifest (`pack.json`), `.zip`/directory I/O, RFC 8878 Zstd raw-prefix patches, and verification | Rust (WASM-ready core) |
| [**`melee-status`**](https://github.com/texturesgg/melee-status) ([crates.io](https://crates.io/crates/melee-status)) | Clean-room MEP-2 read-only local Melee game status stream (NDJSON, discovery, throttling, OBS SSE bridge) | Rust, C99/C++17, WASM core |

> **Migrating from older crates?** `dat-edit` and `hal-dat-raw` have been superseded by MIT-licensed **`tgg-hsd`**. `dat-parser` remains available as the GPL-3.0 scene and draw-evaluation layer backing `hsd-render` and `tgg-studio`.

## Apps, Port & Platform (GPL-3.0)

| Repo | Purpose |
| --- | --- |
| [**`tgg-melee`**](https://github.com/texturesgg/tgg-melee) | Native open-source PC port of Melee built as a Luau & C modding playground |
| [**`texturesgg`**](https://github.com/texturesgg/texturesgg) | Desktop creator studio (`tgg-studio`), CLI (`tgg`), and rendering/disc crates (`hsd-render`, `melee-dat`, `gc-iso`) |
| [**`site`**](https://github.com/texturesgg/site) | [textures.gg](https://textures.gg) catalog, Cloudflare Workers API, and distribution layer (supporting Slippi, Gelee, and `tgg-melee`) |
| [**`mods`**](https://github.com/texturesgg/mods) | Official open-source mods for `tgg-melee` |

---

All repositories, specs, and conformance test vectors are **clean-room / BYOD** — they contain zero Nintendo assets or game binaries. Running or patching Melee always uses your own clean NTSC 1.02 disc image (`GALE01` rev 2).
