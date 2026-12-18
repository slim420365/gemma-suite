# Gemma Suite v8.2

Gemma Suite v8.2 — Gemma Studio desktop AI workstation, Gemma Bench portable diagnostics, and GemmaTurbo OS (standalone ARM Linux AI OS & plug-in desktop accelerator).

## Project Overview

Gemma Suite v8.2 brings together three core components:

- **Gemma Studio v8.2.0** — Desktop AI workstation
- **Gemma Bench v4.1.0** — Portable diagnostics
- **GemmaTurbo OS** — Standalone bare-metal ARM Linux AI operating system & plug-in accelerator for any existing computer running Gemma Studio

## GemmaTurbo OS

GemmaTurbo OS is both its own standalone bare-metal ARM Linux AI operating system and a plug-in accelerator for any existing computer running Gemma Studio.

- **Option 1 — Download a Pre-Built Image (Easiest):** Grab the `gemmaturbo-os-<device>-vX.Y.Z.img.xz` file from Releases (when available) and flash it to a spare microSD card in 3 clicks using balenaEtcher.
- **Option 2 — Build Your Own:** Follow the companion Setup & GemmaTurbo OS Guide PDF using `pmbootstrap` for any supported ARM phone, tablet, or handheld.

> **Note:** microSD dual-boot is recommended for most users (keeps Android untouched and delivers the same live tokens/sec once a model is loaded into RAM), while direct internal flashing is also supported if you want to turn an old Android phone or tablet into a dedicated AI accelerator for your main computer (improves boot and cold model load times, not end generation speed).

## Contributors & Credits

- **Michael Halloran** ([@slim420365](https://github.com/slim420365)) — Creator & Concept Architect
- **Gemini (Google AI)** — Design & Engineering Assistant
