# NOTICE

`aseprite` (`Blood-Libs/aseprite`) is an independent, clean-room pure Blood implementation of
the Aseprite (`.ase` / `.aseprite`) pixel-art sprite and animation binary codec, compositor,
and canonical writer.

## Upstream Reference Studied

- **Project:** `alpine-alpaca/asefile` (crate `asefile` `0.3.8`)
  - **Repository:** <https://github.com/alpine-alpaca/asefile>
  - **Commit SHA studied:** `2274c354cea6764f85597252a0d2228e64709348` (`v0.3.8`)
  - **Original Author / Copyright:** Copyright (c) 2020 Alpine Alpaca Games
  - **Original License:** `MIT`

## Specifications Implemented

- **Aseprite File Format Specification (`.ase` / `.aseprite`, including v1.3 additions):**
  - 128-byte File Header (`0xA5E0` LE, frames, canvas dimensions, color depths `32` RGBA / `16` Grayscale / `8` Indexed, header flags, speed, transparent index, pixel aspect ratio, grid).
  - 16-byte Frame Headers (`0xF1FA` LE, `old_chunks`/`new_chunks`, `duration_ms`) and 6-byte Chunk framing.
  - Core Chunks: `OldPalette (0x0004)`, `OldPalette2 (0x0011)` (6-bit RGB to 8-bit scaling), `Layer (0x2004)` (all 7 flags, Normal/Group/Tilemap types, hierarchy `child_level`, all 19 blend modes, opacity, optional 16-byte UUID), `Cel (0x2005)` (`RawImage`, `LinkedCel`, `CompressedImage` RFC 1950 ZLIB, `CompressedTilemap` 8/16/32-bit ZLIB), `CelExtra (0x2006)`, `ColorProfile (0x2007)` (`None`, `Srgb`, `Icc` + fixed gamma), `ExternalFiles (0x2008)`, `Tags (0x2018)` (`Forward`, `Reverse`, `PingPong`, `PingPongReverse`, repeat, color), `Palette (0x2019)` (RGBA + entry names), `UserData (0x2020)` (text, color, Aseprite 1.3 properties), `Slice (0x2022)` (9-patch + pivot keyframes), `Tileset (0x2023)` (embedded ZLIB tiles + external references).
  - Aseprite's "new layer blending method" (`mul_un8`, `div_un8`, `blend8`, `merge`, `normal`, and all 19 blend modes) matching Aseprite and `asefile 0.3.8` bit-for-bit.

This repository contains no code copied verbatim from any upstream Rust crate; all Blood source
files are original implementations written in Blood `v0.0.26` and licensed under the MIT License
(see `LICENSE`).
