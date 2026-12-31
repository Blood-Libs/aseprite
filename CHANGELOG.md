# Changelog

All notable changes to `aseprite` (`Blood-Libs/aseprite`) are documented in this file.

## [0.1.0] - 2026-12-31

### Added
- **Zero-Allocation Header & Framing (`header.blood`, `chunk.blood`, `error.blood`):**
  - 128-byte `AseHeader` parser (`0xA5E0` LE), `ColorDepth` (`Indexed8` / `Grayscale16` / `Rgba32`), header flags, pixel ratio, and grid metadata.
  - Zero-allocation `@derive(Copy)` `FrameIter` (`0xF1FA` LE, `old_chunks` / `new_chunks`, `duration_ms`), `ChunkIter`, and `parse_cel_view` (zero-copy `[u8]` slice for `RawImage` cels).
  - Anti-zip-bomb `AseLimits` and zero-allocation `AseError` taxonomy.
- **Full Aseprite Binary Parser (`types.blood`, `parser.blood`):**
  - Complete chunk parsing for `OldPalette (0x0004)`, `OldPalette2 (0x0011)` (6-bit RGB scaling), `Palette (0x2019)` (dense O(1) storage + entry names), `Layer (0x2004)` (all 7 flags, Normal/Group/Tilemap, parent hierarchy + transitive visibility, all 19 blend modes, optional 16-byte UUID), `Cel (0x2005)` (`RawImage`, `LinkedCel`, ZLIB `CompressedImage`, 8/16/32-bit ZLIB `CompressedTilemap`), `CelExtra (0x2006)`, `ColorProfile (0x2007)` (`None`/`Srgb`/`Icc` + gamma), `ExternalFiles (0x2008)`, `Tags (0x2018)` (all 4 loop directions), `UserData (0x2020)` (text, color, 1.3 properties), `Slice (0x2022)` (9-patch + pivot keys), and `Tileset (0x2023)`.
  - Reusable `AseDecoder` sharing `std.compress.deflate.InflateScratch` and decoding into contiguous `pixel_pool` / `tile_pool` / `tileset_pixel_pool` arenas.
- **Zero-Allocation RGBA32 Compositor (`render.blood`):**
  - `render_frame_rgba_into`, `render_cel_rgba_into`, and `render_tileset_tile_rgba_into` with `@budget(max_heap_allocs: 0)` proven in the Blood BIR VM.
  - Bit-exact Aseprite / `asefile 0.3.8` blend math (`mul_un8`, `div_un8`, `blend8`, `blend_merge`, `blend_normal`, and all 19 `BlendMode`s), `Indexed8` stack LUT with `transparent_index` vs background handling, `Grayscale16`, `LinkedCel` resolution, off-canvas clipping, and `Tilemap` flip transforms.
- **Canonical Writer (`writer.blood`):**
  - `AsepriteWriter` producing valid `.aseprite` files (128B header, frames, `Palette`, `Layer`, `Cel` Raw/Linked/Compressed/Tilemap, `CelExtra`, `ColorProfile`, `ExternalFiles`, `Tags`, `Slice`, `Tileset`, `UserData`) 100% readable by Aseprite and `asefile 0.3.8`.
- **Verification & Purity:**
  - `caps: []`, `0 unsafe`, `0 extern service`, zero external dependencies, freestanding `wasm32-unknown-unknown` compatible.
  - 33 tests in `aseprite_tests.blood` and `property_tests.blood` covering all chunks, blend vectors, `@budget(max_heap_allocs: 0)` proofs, `std.Tape` round-trips, anti-zip-bomb limits, and zero-trap fuzzing.
