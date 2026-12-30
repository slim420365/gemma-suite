# Gemma Suite — v11.2.2

> **Local-first AI workstation, cross-device compute mesh, and portable hardware diagnostics suite — powered by 100% Gemma & Gemini models.**

[[https://img.shields.io/github/v/release/slim420365/gemma-suite?label=Gemma%20Suite&color=14b8a6]](https://github.com/slim420365/gemma-suite/releases/latest)
[[https://img.shields.io/github/v/release/slim420365/gemmaturbo-os?label=GemmaTurbo%20OS&color=38bdf8]](https://github.com/slim420365/gemmaturbo-os/releases/latest)

## Current Suite Versions
| Component | Version | Download |
| :--- | :--- | :--- |
| **Gemma Studio** | `v11.2.2` | [`gemma-studio-v11.2.2.zip`](https://github.com/slim420365/gemma-suite/releases/download/v11.2.2/gemma-studio-v11.2.2.zip) |
| **Gemma Bench** | `v5.1.0` | [`gemma-bench-v5.1.0.zip`](https://github.com/slim420365/gemma-suite/releases/download/v11.2.2/gemma-bench-v5.1.0.zip) |
| **GemmaTurbo OS** *(Companion ARM64 OS)* | `v3.2.0` *(overlay `v11.2.2`)* | [GemmaTurbo OS Releases](https://github.com/slim420365/gemmaturbo-os/releases/latest) |

## What's New in v11.2.2
- **Topbar Mesh Popover & Universal Gear Icon:** Fixed topbar overflow clipping on `#meshPopover` with viewport-clamped fixed anchoring, and unified Model Settings to a crisp inline SVG gear icon across every theme and OS.
- **Guaranteed 2-Way LAN & USB-C Pairing:** Built-in UDP `48420` LAN discovery beacon, 4-layer sweep (UDP + USB-C NCM + Tailscale + ARP + mDNS), multi-port probing, verified reciprocal handshake, deduplicated peer list, and inline 6-digit pairing codes.
- **Zero-Command Automatic Firewall Setup:** Automatically opens `8420/tcp`, `8421/tcp`, and `48420/udp` on `firewalld`, `ufw`, and Windows Defender with a one-time-ever persistent stamp and native Game Mode in-app unlock.
- **Universal Responsive Scaling & Full Controller Support:** Fluid `clamp()` scaling from gaming handhelds to 4K displays, 5-step **UI Scale** switcher in Settings, and full W3C Gamepad API 2D navigation with auto-hiding Controller Legend HUD.
- **Unified Icon Set & Refreshed Gemma Bench `v5.1.0`:** Consistent high-contrast icons across desktop & handheld apps, clean root launchers, top-level `Bench_Reports/`, and 3-step Quick Flow bar.

## Quick Install
- **Linux / SteamOS / Bazzite / macOS:** Download and extract [`gemma-studio-v11.2.2.zip`](https://github.com/slim420365/gemma-suite/releases/download/v11.2.2/gemma-studio-v11.2.2.zip), then run `./Install-Gemma-Studio.sh` (Linux) or `Install-Gemma-Studio-macOS.command` (macOS).
- **Windows:** Extract [`gemma-studio-v11.2.2.zip`](https://github.com/slim420365/gemma-suite/releases/download/v11.2.2/gemma-studio-v11.2.2.zip) and double-click `Install-Gemma-Studio-Windows.bat`.

## Recommended Local Models (100% Gemma / Gemini)
- **Fast Everyday / Handhelds (8–16 GB RAM):** `gemma3:4b` or `gemma4:e4b`
- **Deep Coding, 3D CAD & Analysis (16 GB+ RAM):** `gemma3:12b-it-q4_K_M`
- **Cloud Escalation (Optional):** Google Gemini API via **Accounts & Cloud** (auto-imported into Model Advisor)

## Documentation
- [`Gemma-Suite-v11.2.2-Complete-Manual.pdf`](https://github.com/slim420365/gemma-suite/releases/download/v11.2.2/Gemma-Suite-v11.2.2-Complete-Manual.pdf)
