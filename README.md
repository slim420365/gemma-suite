# Gemma Suite v8.4.1

Gemma Suite v8.4.1 — Gemma Studio v8.4.1 desktop AI workstation, Gemma Bench v4.1.0 portable diagnostics, and GemmaTurbo OS (standalone ARM Linux AI OS & plug-in desktop accelerator).

## Project Overview

Gemma Suite v8.4.1 brings together three core components:

- **Gemma Studio v8.4.1** — Desktop AI workstation
- **Gemma Bench v4.1.0** — Portable diagnostics
- **GemmaTurbo OS** — Standalone bare-metal ARM Linux AI operating system & plug-in accelerator for any existing computer running Gemma Studio

## Current Release: `v8.4.1`

- **Gemma Studio v8.4.1**
  - File: `gemma-studio-v8.4.1.zip`
  - Size: 472,399 bytes
  - SHA-256: `9eb7efb0956157b5573a0f39702419c60f5631e948d4fcb6f9cb1d8e8f9172c8`
- **Gemma Bench v4.1.0**
  - File: `gemma-bench-v4.1.0.zip`
  - Size: 85,417 bytes
  - SHA-256: `190fbc1f30badf95053c4c99fc990f85d581efe488b1ef09e51a1cfbc5eeba6c`

## What's New in v8.4.1

**Overnight & Sleep-Safe Hotfix:**

- Per-request `keep_alive: -1` sent on all local Ollama calls (Quick Chat, Deep Think, Deep Agent, Quick-Ask, Second Opinion, Compare)
- Cross-platform Overnight Readiness traffic-light check in Installer Hardware Verification with **Fix Auto-Sleep (GNOME Linux)** and **Open Power Settings** buttons
- Fixed `/api/setup/status` Ollama health check
- Exact-filename `.sha256` matching in `gemma_studio_updater.py` so Studio, Bench, and OS checksums can coexist in one release
- One-time Deep Think/Deep Agent reminder

## GemmaTurbo OS

GemmaTurbo OS is both its own standalone bare-metal ARM Linux AI operating system and a plug-in accelerator for any existing computer running Gemma Studio.

- **Option 1 — Download a Pre-Built Image (Easiest):** Grab the `gemmaturbo-os-<device>-vX.Y.Z.img.xz` file from Releases (when available) and flash it to a spare microSD card in 3 clicks using balenaEtcher.
- **Option 2 — Build Your Own:** Follow the companion Setup & GemmaTurbo OS Guide PDF using `pmbootstrap` for any supported ARM phone, tablet, or handheld.

> **Note:** microSD dual-boot is recommended for most users (keeps Android untouched and delivers the same live tokens/sec once a model is loaded into RAM), while direct internal flashing is also supported if you want to turn an old Android phone or tablet into a dedicated AI accelerator for your main computer (improves boot and cold model load times, not end generation speed).

## Contributors & Credits

- **Michael Halloran** ([@slim420365](https://github.com/slim420365)) — Creator & Concept Architect
- **Gemini (Google AI)** — Design & Engineering Assistant
