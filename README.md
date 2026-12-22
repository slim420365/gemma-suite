# Gemma Suite v8.8.6

Gemma Suite v8.8.6 — Gemma Studio v8.8.6 desktop AI workstation, Gemma Bench v4.2.2 portable diagnostics, and GemmaTurbo OS v2.5.1 (standalone ARM Linux AI OS & plug-in desktop accelerator).

## Project Overview

Gemma Suite v8.8.6 brings together three core components:

- **Gemma Studio v8.8.6** — Desktop AI workstation
- **Gemma Bench v4.2.2** — Portable diagnostics
- **GemmaTurbo OS v2.5.1** — Standalone bare-metal ARM Linux AI operating system & plug-in accelerator for any existing computer running Gemma Studio (companion repo: [slim420365/gemmaturbo-os](https://github.com/slim420365/gemmaturbo-os))

## Current Release: [`v8.8.6`](https://github.com/slim420365/gemma-suite/releases)

- **Gemma Studio v8.8.6**
  - File: `gemma-studio-v8.8.6.zip`
  - SHA-256: `763dbd9c7bdcfcd584691fd81609e9f6b2eabc19dbfdec5063f523a27a9638f3`
- **Gemma Bench v4.2.2**
  - File: `gemma-bench-v4.2.2.zip`
  - SHA-256: `caf01261064df39de2c47ac9d28fb8e0ead273a4ef90a34b73a035e44e3d625e`
- **GemmaTurbo OS v2.5.1**
  - Companion repo: [https://github.com/slim420365/gemmaturbo-os](https://github.com/slim420365/gemmaturbo-os)
- **Update Manifests**
  - Stable channel: `update-manifest.json`
  - Beta channel: `update-manifest-beta.json`

## What's New in v8.8.6 / Bench v4.2.2

- Gemma Studio v8.8.6 with header Quick-Link chips (**Open Deck** / **Open Bench**)
- Gemma Bench v4.2.2
- Updated Owners Manual, Setup & GemmaTurbo OS Guide, and Release Notes PDFs
- Updated `update-manifest.json` and `update-manifest-beta.json`
- Companion GemmaTurbo OS v2.5.1 at [https://github.com/slim420365/gemmaturbo-os](https://github.com/slim420365/gemmaturbo-os)

## GemmaTurbo OS

GemmaTurbo OS v2.5.1 is both its own standalone bare-metal ARM Linux AI operating system and a plug-in accelerator for any existing computer running Gemma Studio. See the companion repo: [https://github.com/slim420365/gemmaturbo-os](https://github.com/slim420365/gemmaturbo-os).

- **Option 1 — Download a Pre-Built Image (Easiest):** Grab the `gemmaturbo-os-<device>-vX.Y.Z.img.xz` file from Releases in [slim420365/gemmaturbo-os](https://github.com/slim420365/gemmaturbo-os) (when available) and flash it to a spare microSD card in 3 clicks using balenaEtcher.
- **Option 2 — Build Your Own:** Follow the companion Setup & GemmaTurbo OS Guide PDF using `pmbootstrap` for any supported ARM phone, tablet, or handheld.

> **Note:** microSD dual-boot is recommended for most users (keeps Android untouched and delivers the same live tokens/sec once a model is loaded into RAM), while direct internal flashing is also supported if you want to turn an old Android phone or tablet into a dedicated AI accelerator for your main computer (improves boot and cold model load times, not end generation speed).

## Contributors & Credits

- **Michael Halloran** ([@slim420365](https://github.com/slim420365)) — Creator & Concept Architect
- **Gemini (Google AI)** — Design & Engineering Assistant
