# Gemma Suite v9.6.3

Gemma Suite v9.6.3 — OS-neutral multi-device AI suite bringing together Gemma Studio v9.6.4, Gemma Bench v4.2.2 portable diagnostics, and GemmaTurbo OS v2.6.0-arm64 (OS-neutral ARM64 companion OS profile & plug-in accelerator).

## Project Overview

Gemma Suite v9.6.3 brings together three core components:

- **Gemma Studio v9.6.4** — OS-neutral multi-device AI workstation
- **Gemma Bench v4.2.2** — Portable diagnostics
- **GemmaTurbo OS v2.6.0-arm64** — OS-neutral ARM64 companion OS profile & plug-in accelerator for any existing computer running Gemma Studio (companion repo: [slim420365/gemmaturbo-os](https://github.com/slim420365/gemmaturbo-os))

## Current Release: [`v9.6.3`](https://github.com/slim420365/gemma-suite/releases)

- **Gemma Studio v9.6.4**
  - File: `gemma-studio-v9.6.4.zip`
  - SHA-256: `c509f3640c0b3c61027fc69ef3745d12f716a37f064671e83c3d12f0ddcc5e4e`
- **Gemma Bench v4.2.2**
  - File: `gemma-bench-v4.2.2.zip`
  - SHA-256: `33189f4d82a8f6c0615d27ae3d0df21493b9def2bd5b3ff7d58a6f83aae17bc1`
- **GemmaTurbo OS v2.6.0-arm64**
  - Companion repo: [https://github.com/slim420365/gemmaturbo-os](https://github.com/slim420365/gemmaturbo-os)
- **Release Metadata & Update Manifest**
  - Release metadata: `gemma-suite-release.json` (synced to v9.6.3)
  - Stable channel: `update-manifest.json`

## What's New in v9.6.3

- **OS-Neutral Multi-Device AI Suite** — Unified cross-platform experience across desktop, portable, and ARM64 companion devices without legacy device-specific naming.
- **Full-Parity Cloning** — Clones all 8 OAuth/Workspace/Drive/Mail files along with `localStorage` state for seamless multi-device parity.
- **Infinite A/B/C/D...N Additive Mesh** — Additively scale across any number of linked devices in an open A/B/C/D...N mesh topology.
- **Self-Healing `config_migrator`** — Automatically migrates and repairs configuration files across upgrades.
- **Built-In GUI Updater Old-Download Cleanup** — Automatically removes stale update downloads inside the GUI Updater.
- **Prompt-Only Native Launch** — Launches natively with prompt-only startup.
- **Synced `gemma-suite-release.json`** — Public release metadata and `update-manifest.json` synced to v9.6.3.
- **Companion GemmaTurbo OS v2.6.0-arm64** — OS-neutral ARM64 companion OS profile at [https://github.com/slim420365/gemmaturbo-os](https://github.com/slim420365/gemmaturbo-os).

## GemmaTurbo OS

GemmaTurbo OS v2.6.0-arm64 is an OS-neutral ARM64 companion OS profile and plug-in accelerator for any existing computer running Gemma Studio. See the companion repo: [https://github.com/slim420365/gemmaturbo-os](https://github.com/slim420365/gemmaturbo-os).

- **Option 1 — Download a Pre-Built Image (Easiest):** Grab the `gemmaturbo-os-arm64-vX.Y.Z.img.xz` file from Releases in `slim420365/gemmaturbo-os` (when available) and flash it to a spare microSD card in 3 clicks using balenaEtcher.
- **Option 2 — Build Your Own:** Follow the companion Setup & GemmaTurbo OS Guide using `pmbootstrap` for any supported ARM64 device.

*Note: microSD dual-boot is recommended for most users (keeps the host OS untouched and delivers the same live tokens/sec once a model is loaded into RAM), while direct internal flashing is also supported if you want to turn a dedicated ARM64 device into an AI accelerator for your main computer (improves boot and cold model load times, not end generation speed).*

## Contributors & Credits

- **Michael Halloran (@slim420365)** — Creator & Concept Architect
- **Gemini (Google AI)** — Design & Engineering Assistant

## SHA-256 Checksums

| Component | Version | Asset | SHA-256 |
| --- | --- | --- | --- |
| Gemma Bench | v4.2.2 | `gemma-bench-v4.2.2.zip` | `33189f4d82a8f6c0615d27ae3d0df21493b9def2bd5b3ff7d58a6f83aae17bc1` |
| Node Overlay | v8.5.0 | `gemma-node-overlay-v8.5.0.tar.gz` | `8336223ffe6569bbf08e44182889045ab8a25379763dff48ce00dba17a68b6fb` |
| Gemma Studio | v9.6.3 | `gemma-studio-v9.6.4.zip` | `c509f3640c0b3c61027fc69ef3745d12f716a37f064671e83c3d12f0ddcc5e4e` |

## SHA-256 Checksums

<!-- AUTO-CHECKSUMS:START -->
| Component | Version | Asset | SHA-256 |
| :--- | :--- | :--- | :--- |
| Gemma Bench | `v4.2.2` | [gemma-bench-v4.2.2.zip](https://github.com/slim420365/gemma-suite/releases/download/v8.7.2/gemma-bench-v4.2.2.zip) | `33189f4d82a8f6c0615d27ae3d0df21493b9def2bd5b3ff7d58a6f83aae17bc1` |
| GemmaTurbo OS | `v2.6.0` | [gemmaturbo-os-v2.6.0-arm64.zip](https://github.com/slim420365/gemmaturbo-os/releases/download/v2.6.0/gemmaturbo-os-v2.6.0-arm64.zip) | `08cc34b3cfd0cbac9704e66b38feb394e24459a078de6ab1780be3efc27bc477` |
| Node Overlay | `v8.5.0` | [gemma-node-overlay-v8.5.0.tar.gz](https://github.com/slim420365/gemmaturbo-os/releases/download/v2.6.0/gemma-node-overlay-v8.5.0.tar.gz) | `8336223ffe6569bbf08e44182889045ab8a25379763dff48ce00dba17a68b6fb` |
| Gemma Studio | `v9.6.4` | [gemma-studio-v9.6.4.zip](https://github.com/slim420365/gemma-suite/releases/download/v9.6.4/gemma-studio-v9.6.4.zip) | `b9931627e34ba583ebf805e84dde9e7257aa25a212022f29714aa4c49cecc24d` |
<!-- AUTO-CHECKSUMS:END -->
