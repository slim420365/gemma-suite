# Gemma Suite v10.2.2

Local-first AI workstation, LAN mesh orchestrator, portable hardware diagnostics, and Android companion ecosystem.

## Latest Verified Release
- **Gemma Studio:** `v10.2.2` ([Release Page](https://github.com/slim420365/gemma-suite/releases/tag/v10.2.2))
- **Gemma Bench:** `v4.3.0`
- **GemmaTurbo OS (companion repo):** `v2.7.0` ([gemmaturbo-os](https://github.com/slim420365/gemmaturbo-os/releases/tag/v2.7.0))
- **Android Companion Blueprint:** `Gemma-Suite-v10.2.2-Android-APK-Build-Blueprint.pdf` (Evergreen Zero-Rebuild Sync Edition)

## Key Highlights (v10.2.2)
- **Universal 5-Tier PDF & File Reader:** `pypdf` (`requirements.txt`) → `PyMuPDF` → `pdftotext` → zero-dependency pure-stdlib `ASCII85Decode`/`ASCIIHexDecode`/`FlateDecode` extractor → honest scanned-PDF notice.
- **Startup Crash Hotfix:** Clean FastAPI boot across Fedora, Bazzite, macOS, Windows, and ARM Linux (`HTMLResponse` and `import re` restored; `0` AST undefined-name hits).
- **Universal Fleet Rack & USB Links:** Live mesh view across Linux, Windows, macOS, ARM Linux, and Android plus USB-to-Ethernet / USB-C detection (`/api/rack/fleet`, `/api/rack/usb`).
- **Handheld Game Mode & Visual Updater:** Auto-zoom frameless touch kiosk (`/?kiosk=1&touch=1`), 18 unified themes (`design-tokens.json`), responsive `/updater`, AppStream XML, Freedesktop `.desktop` metadata, and multi-ID Steam Grid artwork.
- **42/42/42 Mesh-Node Parity:** Byte-identical `mesh-node/` across Gemma Studio, GemmaTurbo OS, and `gemma-node-overlay-v10.2.2.tar.gz`.

## Quick Verification
Check downloaded archive checksums against the `.sha256` sidecars attached to the release.
