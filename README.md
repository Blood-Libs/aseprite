# `aseprite` — Pure Blood Aseprite (`.ase` / `.aseprite`) Codec, Compositor & Writer

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/aseprite/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/aseprite/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/aseprite@v0.1.0`
> **Docs & Benchmarks:** [blood-libs.github.io/aseprite/](https://blood-libs.github.io/aseprite/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Compression & Integrity

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 4.210 ms | 6.246 ms | **Blood 1.48× faster** |
| WASM32 `Oz` gz | 41.4 KiB | 47.4 KiB | -13% |
| Native ELF / RSS | 256.7 KiB / 2404 KiB | 414.4 KiB / 2696 KiB | -38% ELF |
| LLVM Tests | 33/33 passed (1.10s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Clean-room, pure **Blood `v0.0.26`** binary codec, zero-allocation RGBA32 compositor, and canonical
writer for **Aseprite (`.ase` / `.aseprite`)** pixel-art sprite and animation files, inspired by
`alpine-alpaca/asefile` (`asefile 0.3.8`) and the official Aseprite File Format Specification.

## Features

- **Zero-Allocation 128-Byte Header & Frame/Chunk Streaming (`header.blood`, `chunk.blood`):**
  - `parse_header` validates magic `0xA5E0` (LE), `file_size`, `frames`, `width`, `height`, `color_depth` (`32` RGBA / `16` Grayscale / `8` Indexed), header flags (layer opacity valid, group blend modes, layer UUIDs), `speed`, `transparent_index`, `num_colors`, pixel aspect ratio (`pixel_width`/`pixel_height`), and grid (`grid_x`/`grid_y`/`grid_width`/`grid_height`).
  - `@derive(Copy)` zero-allocation `FrameIter` (16B `0xF1FA` headers, `old_chunks` / `new_chunks`, `duration_ms`), `ChunkIter` (6B chunk framing), and `parse_cel_view` (zero-copy `[u8]` pixel slice for `RawImage` cels) — proven `@budget(max_heap_allocs: 0)` in the Blood BIR VM.
- **Full Core Aseprite Chunk Coverage (`types.blood`, `parser.blood`):**
  - **Palettes:** `OldPalette (0x0004)`, `OldPalette2 (0x0011)` (6-bit RGB `0..63` → 8-bit `(c << 2) | (c >> 4)`), and `Palette (0x2019)` (RGBA + UTF-8 entry names + partial palette updates) stored in a dense O(1) lookup table.
  - **Layers (`0x2004`):** all 7 layer flags (`Visible`, `Editable`, `LockMovement`, `Background`, `PreferLinkedCels`, `Collapsed`, `Reference`), `Normal` / `Group` / `Tilemap` types, parent-child `child_level` hierarchy with transitive `effective_visible`, optional 16-byte UUIDs, and all **19 Aseprite blend modes** (`Normal`, `Multiply`, `Screen`, `Overlay`, `Darken`, `Lighten`, `ColorDodge`, `ColorBurn`, `HardLight`, `SoftLight`, `Difference`, `Exclusion`, `Hue`, `Saturation`, `Color`, `Luminosity`, `Addition`, `Subtract`, `Divide`).
  - **Cels (`0x2005`):** `RawImage (0)`, `LinkedCel (1)`, `CompressedImage (2)` (RFC 1950 ZLIB via pure Blood `std.compress.deflate` with reusable `InflateScratch`), and `CompressedTilemap (3)` (8/16/32-bit tiles + ID/X/Y/diagonal bitmasks).
  - **Metadata & 1.3 Chunks:** `CelExtra (0x2006)`, `ColorProfile (0x2007)` (`None`, `Srgb`, `Icc` + fixed gamma), `ExternalFiles (0x2008)`, `Tags (0x2018)` (`Forward`, `Reverse`, `PingPong`, `PingPongReverse`, `repeat`, color), `UserData (0x2020)` (text, color, and Aseprite 1.3 properties attached to sprite, layer, cel, sequential tags, slice, and tileset), `Slice (0x2022)` (9-patch + pivot animated keys), and `Tileset (0x2023)` (embedded ZLIB tiles + external links).
  - **Anti-Zip-Bomb Security (`AseLimits`):** configurable caps on `max_width`, `max_height`, `max_frames`, `max_layers`, `max_chunks_per_frame`, `max_decompressed_bytes`, `max_tags`, `max_slices`, `max_slice_keys`, `max_palette_entries`, `max_external_files`, `max_tilesets`, and `max_icc_bytes` enforced before allocation/inflation.
- **Zero-Allocation Bit-Exact RGBA32 Compositor (`render.blood`):**
  - `render_frame_rgba_into` and `render_cel_rgba_into` composite directly into caller-owned `[u8]` buffers with **0 heap allocations** (`@budget(max_heap_allocs: 0)` proven).
  - Resolves `LinkedCel`s, converts `Indexed8` via stack-allocated `[u32; 256]` LUT (respecting `transparent_index` on non-background layers vs opaque on background layers), converts `Grayscale16`, renders `CompressedTilemap` (including X/Y/diagonal flips), and implements Aseprite's exact `mul_un8` / `div_un8` / `blend8` / `merge` / `normal` + all 19 blend modes — **bit-for-bit identical** to `asefile 0.3.8`.
- **Canonical `.aseprite` Writer (`writer.blood`):**
  - `AsepriteWriter` emits spec-compliant `.aseprite` binaries with 128-byte header, frames, `Palette`, `Layer`, `Cel` (`RawImage`, `LinkedCel`, ZLIB `CompressedImage`, `CompressedTilemap`), `CelExtra`, `ColorProfile`, `ExternalFiles`, `Tags`, `Slice`, `Tileset`, and `UserData` — 100% readable by Aseprite and Rust `asefile 0.3.8`.

## Design Highlights

- **Pure & freestanding:** `caps: []`, `0 unsafe`, `0 extern service`, zero external dependencies (`std` only), zero disk/network I/O — works identically on native LLVM, BIR VM, and freestanding `wasm32-unknown-unknown` (`0` host imports).
- **Reusable `AseDecoder`:** holds a shared `std.compress.deflate.InflateScratch` and decodes directly into a contiguous `pixel_pool` arena inside a reusable `AsepriteFile` (`parse_into`), eliminating per-chunk and per-cel heap churn.
- **Hardened & fuzz-tested:** checked `u64` arithmetic, strict bounds validation, anti-zip-bomb `AseLimits`, `std.Tape` property round-trips, and zero-trap fuzzing over arbitrary and mutated bytes.

## Installation

Add `aseprite` to your `package.blood`:

```blood
Package {
    name: "my_sprite_engine"
    src: "."
    deps: [
        Dep { name: "aseprite", git: "https://github.com/Blood-Libs/aseprite", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### Parsing & Zero-Allocation Frame Compositing

```blood
let file: aseprite.AsepriteFile = aseprite.parse(ase_bytes)?
let rgba: Vec<u8> = Vec.filled<u8>(file.header.rgba_byte_len(), 0u8)
let out: [u8] = rgba.view_of_mut()

let fi: u16 = 0u16
while fi < file.num_frames() {
    let duration_ms: u16 = file.frame_duration_ms(fi)?
    // 0 heap allocations per frame (RGBA32, Indexed8, Grayscale16, LinkedCel, Tilemap)
    aseprite.render_frame_rgba_into(file, fi, mut out)?
    let _ = duration_ms
    fi += 1u16
}
```

### Zero-Allocation Framing Inspection (`@budget(max_heap_allocs: 0)`)

```blood
let hdr: aseprite.AseHeader = aseprite.parse_header(ase_bytes)?
let fit: aseprite.FrameIter = aseprite.FrameIter.new(ase_bytes, hdr)?
loop {
    let .Some(frame) = fit.next()? else { break }
    let cit: aseprite.ChunkIter = frame.chunks()
    loop {
        let .Some(chunk) = cit.next()? else { break }
        if chunk.kind is .Cel {
            let cel: aseprite.CelView = aseprite.parse_cel_view(chunk.data, hdr.color_depth)?
            let _ = cel
        }
    }
}
```

### Writing a Canonical `.aseprite` Sprite

```blood
let wr: aseprite.AsepriteWriter = aseprite.AsepriteWriter.new(32u16, 32u16, .Rgba32)?
let f0: u16 = wr.add_frame(100u16)
let f1: u16 = wr.add_frame(100u16)
let bg: u16 = wr.add_layer("background", aseprite.LAYER_FLAG_VISIBLE | aseprite.LAYER_FLAG_BACKGROUND, .Normal, 255u8)
let fx: u16 = wr.add_layer("glow", aseprite.LAYER_FLAG_VISIBLE, .Screen, 180u8)

let _ = wr.add_cel_compressed(f0, bg, 0i16, 0i16, 255u8, 32u16, 32u16, bg_rgba)?
let _ = wr.add_cel_linked(f1, bg, 0i16, 0i16, 255u8, f0)
let _ = wr.add_cel_compressed(f0, fx, 4i16, 4i16, 220u8, 24u16, 24u16, fx_rgba)?
wr.add_tag("idle", 0u16, 1u16, .Forward, 0u16, aseprite.Rgba8.new(80u8, 200u8, 120u8, 255u8), .None)

let bytes: Vec<u8> = wr.finish()?
```

## Module Overview

| File | Responsibility |
|---|---|
| `error.blood` | Zero-alloc `@derive(Copy, Eq, Show)` `AseError`, `LimitKind`, anti-zip-bomb `AseLimits`, checked `u64` math, fast slice fill |
| `header.blood` | 128-byte `AseHeader` parser (`0xA5E0`), `ColorDepth` (`Indexed8`/`Grayscale16`/`Rgba32`), header flag & aspect-ratio helpers |
| `chunk.blood` | Zero-alloc `@derive(Copy)` `FrameIter`, `FrameView`, `ChunkIter`, `ChunkView`, `ChunkKind`, `CelView`, `parse_cel_view` |
| `types.blood` | `Rgba8`, all 19 `BlendMode`s, `Layer`, dense O(1) `Palette`, `Cel`, `CelExtra`, `Tag`, `Slice`/`Slice9`/`SlicePivot`, `UserData`, `ColorProfile`, `ExternalFile`, `Tileset`, `AsepriteFile` |
| `parser.blood` | Full chunk decoder, reusable `AseDecoder` (`InflateScratch` + contiguous `pixel_pool`), hierarchy/link/palette/tilemap validation |
| `render.blood` | Zero-alloc RGBA32 compositor (`render_frame_rgba_into`, `render_cel_rgba_into`, `render_tileset_tile_rgba_into`, `blend_pixel`, all 19 blend modes) |
| `writer.blood` | Canonical `.aseprite` binary serializer (`AsepriteWriter`) |
| `aseprite_tests.blood` | Unit, chunk, blend-math, compositor, tilemap, security-limit, and round-trip tests |
| `property_tests.blood` | `@budget(max_heap_allocs: 0)` proofs, `std.Tape` round-trip & blend-invariant suites, and zero-trap fuzzing |

## Feature Parity vs Upstream (`alpine-alpaca/asefile` `0.3.8`)

| Feature | Status | Notes |
|---|---|---|
| 128-byte Header (`0xA5E0`) & Pixel Aspect Ratio | Beyond upstream | Accepts non-1:1 aspect ratios too (exposes `pixel_ratio()`); `asefile 0.3.8` rejects non-1:1 |
| Zero-Alloc `FrameIter` / `ChunkIter` / `CelView` | Beyond upstream | `@derive(Copy)` streaming views over `[u8]` with `@budget(max_heap_allocs: 0)` |
| `OldPalette (0x0004/0x0011)` & `Palette (0x2019)` | Full | Dense O(1) palette storage, 6-bit scaling, entry names, multi-chunk partial updates |
| `Layer (0x2004)` & Group Hierarchy | Beyond upstream | All 7 flags, Normal/Group/Tilemap, transitive visibility, all 19 blend modes, plus 16-byte UUIDs |
| `Cel (0x2005)` Raw / Linked / Compressed / Tilemap | Beyond upstream | Pure Blood `std.compress.deflate` ZLIB with `InflateScratch` reuse + 8/16/32-bit tilemaps + `z_index` |
| `CelExtra (0x2006)` & `ColorProfile (0x2007)` | Beyond upstream | Exposes `CelExtra`, `ColorProfile` (`None`, `Srgb`, `Icc` payload + fixed gamma); `asefile 0.3.8` rejects ICC/gamma |
| `Tags (0x2018)` | Beyond upstream | Supports `Forward`, `Reverse`, `PingPong`, and Aseprite 1.3 `PingPongReverse` (`asefile 0.3.8` rejects `3`) |
| `Slice (0x2022)`, `ExternalFiles (0x2008)`, `Tileset (0x2023)` | Full | Full 9-patch + pivot keys, external file entries, embedded ZLIB tilesets |
| `UserData (0x2020)` | Beyond upstream | Text, color, plus Aseprite 1.3 `properties_raw` attached across sprite, layer, cel, sequential tags, slice, tileset |
| RGBA32 Compositor & All 19 Blend Modes | Full | Zero-alloc `render_frame_rgba_into` / `render_cel_rgba_into`, bit-exact with `asefile 0.3.8`, plus tilemap flip transforms |
| Anti-Zip-Bomb Limits (`AseLimits`) | Beyond upstream | Enforces dimension, frame, chunk, palette, ICC, and cumulative ZLIB decompressed byte caps |
| Canonical `.aseprite` Writer (`AsepriteWriter`) | Beyond upstream | `asefile 0.3.8` is reader-only; `AsepriteWriter` emits valid `.aseprite` files readable by `asefile 0.3.8` |

## Known Limitations

- **Aseprite 1.3 typed `UserData` property maps:** preserved verbatim in `UserData.properties_raw` (with strict length validation); structured typed key/value decoding of extension property maps is left for a future release.
- **Cel `z_index` reordering:** `Cel.z_index` is parsed and exposed on every cel; the compositor currently composites visible layers in canonical layer order (`0..num_layers`), matching `asefile 0.3.8`.
- **Group layer blend/opacity isolation:** following `asefile 0.3.8`, group layers propagate visibility transitively (`effective_visible`) while child layers composite directly onto the frame canvas.
- **External tileset loading:** `ExternalFiles (0x2008)` and `Tileset` external references are parsed and exposed, but loading external files from disk is intentionally outside this pure `caps: []` codec.

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `asefile` 0.3.8 using identical fixtures, identical FNV-1a 64-bit output checksums (`7590810527324344380`), ABBA interleaving, and `5×` liveness gates. Full harness and all 212 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 207-aseprite Benchmark Workload (Aseprite `.ase` / `.aseprite` Parsing, ZLIB Decompression & RGBA32 Frame Compositing)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 4.210 ms/call | 6.246 ms/call | **Blood 1.48× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 2404 KiB | 2696 KiB | -11% |
| **Native ELF binary** (stripped release) | 256.7 KiB | 414.4 KiB | -38% |
| **Release build time** (cold) | 3.6s | 8.3s | 2.3× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 4.704 ms/call | 8.343 ms/call | **Blood 1.77× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 124.7 KiB / **47.5 KiB** | 151.9 KiB / 56.5 KiB | -16% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 90.6 KiB / **41.4 KiB** | 110.0 KiB / 47.4 KiB | -13% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=33 executed=33 passed=33 failed=0 skipped=0 refused=0` (1.10s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 1.48× faster natively** (`4.210 ms` vs `6.246 ms`) and **Blood is 1.77× faster in WASM32** (-13% `Oz` gz), with `0 unsafe`, `caps: []`, -38% native ELF, and -11% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## License

Licensed under the MIT License (`LICENSE`). See `NOTICE.md` for upstream attributions.
