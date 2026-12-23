# Gemma Suite v9.0.0

Gemma Suite v9.0.0 — Gemma Studio v9.0.0 desktop AI workstation, Gemma Bench v4.2.2 portable diagnostics, and GemmaTurbo OS v2.5.1 (standalone ARM Linux AI OS & plug-in desktop accelerator).

## Project Overview

Gemma Suite v9.0.0 brings together three core components:

- **Gemma Studio v9.0.0** — Desktop AI workstation
- **Gemma Bench v4.2.2** — Portable diagnostics
- **GemmaTurbo OS v2.5.1** — Standalone bare-metal ARM Linux AI operating system & plug-in accelerator for any existing computer running Gemma Studio (companion repo: [slim420365/gemmaturbo-os](https://github.com/slim420365/gemmaturbo-os))

## Current Release: [`v9.0.0`](https://github.com/slim420365/gemma-suite/releases)

- **Gemma Studio v9.0.0**
  - File: `gemma-studio-v9.0.0.zip`
  - SHA-256: `d842398c0a51b1f767bf46c96543d240bef9a289e9251760ad6c15b34b298d7e`
- **Gemma Bench v4.2.2**
  - File: `gemma-bench-v4.2.2.zip`
  - SHA-256: `caf01261064df39de2c47ac9d28fb8e0ead273a4ef90a34b73a035e44e3d625e`
- **GemmaTurbo OS v2.5.1**
  - Companion repo: [https://github.com/slim420365/gemmaturbo-os](https://github.com/slim420365/gemmaturbo-os)
- **Update Manifest**
  - Stable channel: `update-manifest.json`

## What's New in v9.0.0 / Bench v4.2.2

- Gemma Studio v9.0.0 with header Quick-Link chips (**Open Deck** / **Open Bench**)
- Gemma Bench v4.2.2
- Updated Owners Manual, Setup & GemmaTurbo OS Guide, and Release Notes PDFs
- Updated `update-manifest.json`
- Companion GemmaTurbo OS v2.5.1 at [https://github.com/slim420365/gemmaturbo-os](https://github.com/slim420365/gemmaturbo-os)

## GemmaTurbo OS

GemmaTurbo OS v2.5.1 is both its own standalone bare-metal ARM Linux AI operating system and a plug-in accelerator for any existing computer running Gemma Studio. See the companion repo: [https://github.com/slim420365/gemmaturbo-os](https://github.com/slim420365/gemmaturbo-os).

- **Option 1 — Download a Pre-Built Image (Easiest):** Grab the `gemmaturbo-os-<device>-vX.Y.Z.img.xz` file from Releases in [slim420365/gemmaturbo-os](https://github.com/slim420365/gemmaturbo-os) (when available) and flash it to a spare microSD card in 3 clicks using balenaEtcher.
- **Option 2 — Build Your Own:** Follow the companion Setup & GemmaTurbo OS Guide PDF using `pmbootstrap` for any supported ARM phone, tablet, or handheld.

> **Note:** microSD dual-boot is recommended for most users (keeps Android untouched and delivers the same live tokens/sec once a model is loaded into RAM), while direct internal flashing is also supported if you want to turn an old Android phone or tablet into a dedicated AI accelerator for your main computer (improves boot and cold model load times, not end generation speed).

## Contributors & Credits

- **Michael Halloran** ([@slim420365](https://github.com/slim420365)) — Creator & Concept Architect
- **Gemini (Google AI)** — Design & Engineering Assistant
