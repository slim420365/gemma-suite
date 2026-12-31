# Gemma Suite v12.3.4 (Gemma Studio v12.3.4 + Gemma Bench v5.1.1)

A local-first, cross-platform AI workstation, distributed home compute mesh, and portable hardware repair diagnostics suite built around **Google Gemma** (via Ollama) and optional **Gemini Cloud** escalation.

## Release Assets (`v12.3.4`)
- **`gemma-studio-v12.3.4.zip`** (`.sha256`) — Full-Fat Gemma Studio workstation (Linux, Windows, macOS, ARM64)
- **`gemma-bench-v5.1.1.zip`** (`.sha256`) — Zero-install portable Ventoy repair & diagnostics workstation
- **`Gemma-Suite-v12.3.4-Complete-Manual.pdf`** — Complete installation, mesh, mobile, and troubleshooting manual
- **`gemma-suite-release.json`** & **`update-manifest.json`** — Verified release checksums and updater metadata

## What's New in v12.3.4
- **Unified Automatic Crash, Failure & Miscommunication Logging:** Shared `gemma_core/debug_logger.py` automatically captures uncaught crashes, HTTP 4xx/5xx failures, mesh/Ollama miscommunications, and browser JS errors with automatic secret redaction.
- **Instant Bug Reporter & Gemini-Ready Log Export:** Click **Report Bug / Logs** (or press `Ctrl+Shift+B`) in Gemma Studio or Gemma Bench to record a bug and export a single `.txt` or `.json` troubleshooting bundle.
- **Buried Hidden Developer Settings (Optional External BYO Stage):** OFF by default so Gemma Studio remains 100% Gemma & Gemini out of the box; power users can press `Ctrl+Shift+E` to optionally poll Claude, OpenAI, or custom OpenAI-compatible/Ollama endpoints.
- **One-Scan Thin Client QR Onboarding:** Meta Quest QR Scanner & iPhone Camera scan `/pair-qr` to auto-join (`/join`) and install an Apple `.mobileconfig` Web Clip on iOS.
- **Pocketable Hybrid Mobile Backend:** Tailscale-aware pairing (`/api/mobile/remote-setup`), compressed delta sync (`/api/mobile/sync`), Push-to-Mesh Job Handoff (`/api/companion/jobs`), and adaptive cellular/Wi-Fi headers.
- **Consolidated 2-Request Frontend:** Bundled CSS & JS (`gemma-studio.bundle.css` + `gemma-studio.bundle.js`) with Service Worker precaching.

## Quick Install
- **Linux:** Extract `gemma-studio-v12.3.4.zip` and run `bash Install-Gemma-Studio.sh`
- **Windows:** Extract `gemma-studio-v12.3.4.zip` and double-click `Install-Gemma-Studio.bat`
- **macOS:** Extract `gemma-studio-v12.3.4.zip` and double-click `Install-Gemma-Studio-macOS.command`
- **Companion Console Handheld OS:** See [gemmaturbo-os v4.3.4](https://github.com/slim420365/gemmaturbo-os)
