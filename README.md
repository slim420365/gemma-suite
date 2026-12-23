# Gemma Suite v9.4.0

Gemma Suite v9.4.0 — Gemma Studio v9.4.0 desktop AI workstation, Gemma Bench v4.2.2 portable diagnostics, and GemmaTurbo OS v2.5.1 (standalone ARM Linux AI OS & plug-in desktop accelerator).

## Project Overview

Gemma Suite v9.4.0 brings together three core components:

- **Gemma Studio v9.4.0** — Desktop AI workstation
- **Gemma Bench v4.2.2** — Portable diagnostics
- **GemmaTurbo OS v2.5.1** — Standalone bare-metal ARM Linux AI operating system & plug-in accelerator for any existing computer running Gemma Studio (companion repo: [slim420365/gemmaturbo-os](https://github.com/slim420365/gemmaturbo-os))

## Current Release: [`v9.4.0`](https://github.com/slim420365/gemma-suite/releases)

- **Gemma Studio v9.4.0**
  - File: `gemma-studio-v9.4.0.zip`
  - SHA-256: `600b6b7fe184bffe3d93cdc93dbf7860915e767ec23093d830d5fdc6f2db272e`
- **Gemma Bench v4.2.2**
  - File: `gemma-bench-v4.2.2.zip`
  - SHA-256: `33189f4d82a8f6c0615d27ae3d0df21493b9def2bd5b3ff7d58a6f83aae17bc1`
- **GemmaTurbo OS v2.5.1**
  - Companion repo: [https://github.com/slim420365/gemmaturbo-os](https://github.com/slim420365/gemmaturbo-os)
- **Update Manifest**
  - Stable channel: `update-manifest.json`

## What's New in v9.4.0 / Bench v4.2.2

- **v9.4.0 Top-level Devices & Bench Hub**, **Cross-OS Connection Doctor** (Linux, macOS, Windows, Termux/Android), and the `/static/` script prefix fix in `index.html`
- **v9.4.0 Ollama Auto-Start & Keep-Alive Watchdog** plus Section 2 Devices/Ventoy/Bench fixes (Scan USB/LAN banner, Pair Kit fetch download, Import Bench local picker, live Ventoy USB status pill, modal Diff/Customer Summary, 3-choice Add Node + :8790 ping)
- **v9.4.0 Encrypted Multi-Device Account & Profile Sync** (`profile_vault.enc`, 6-digit LAN clone code, selective sync, conflict prompts, and Setup Wizard Step 1 hook)
- Gemma Studio v9.4.0 with header Quick-Link chips (**Open Deck** / **Open Bench**)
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

## SHA-256 Checksums

<!-- AUTO-CHECKSUMS:START -->
| Component | Version | Asset | SHA-256 |
| :--- | :--- | :--- | :--- |
| Gemma Bench | `v4.2.2` | [gemma-bench-v4.2.2.zip](https://github.com/slim420365/gemma-suite/releases/download/v8.7.2/gemma-bench-v4.2.2.zip) | `33189f4d82a8f6c0615d27ae3d0df21493b9def2bd5b3ff7d58a6f83aae17bc1` |
| GemmaTurbo OS | `v2.5.1` | [gemmaturbo-os-v2.5.1-thor.zip](https://github.com/slim420365/gemmaturbo-os/releases/download/v2.5.1/gemmaturbo-os-v2.5.1-thor.zip) | `fefc9b3a99ad8fc4c5dd6488367437c5e5155d9012af35fddfadeefa381b0ef6` |
| Node Overlay | `v8.5.0` | [gemma-node-overlay-v8.5.0.tar.gz](https://github.com/slim420365/gemmaturbo-os/releases/download/v2.5.1/gemma-node-overlay-v8.5.0.tar.gz) | `8336223ffe6569bbf08e44182889045ab8a25379763dff48ce00dba17a68b6fb` |
| Gemma Studio | `v9.4.0` | [gemma-studio-v9.4.0.zip](https://github.com/slim420365/gemma-suite/releases/download/v9.4.0/gemma-studio-v9.4.0.zip) | `600b6b7fe184bffe3d93cdc93dbf7860915e767ec23093d830d5fdc6f2db272e` |
<!-- AUTO-CHECKSUMS:END -->
