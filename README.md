# Kernlume

**Independent, local-first, free macOS control center for your remote Linux servers.**

No accounts. No mandatory cloud. No telemetry. Direct SSH/SFTP connections straight from your Mac.

[![Latest Release](https://img.shields.io/github/v/release/mqpanda/kernlume-releases?label=release&color=22C55E)](https://github.com/mqpanda/kernlume-releases/releases/latest)
[![Platform](https://img.shields.io/badge/macOS-14%2B%20Apple%20Silicon-18181B)](https://github.com/mqpanda/kernlume-releases/releases/latest)
[![License](https://img.shields.io/badge/price-Free-22C55E)](https://github.com/mqpanda/kernlume-releases/releases/latest)

> This repository distributes official prebuilt macOS binaries (`.dmg`, `.zip`) and cryptographic checksums (`SHA256SUMS`) for **Kernlume**, and powers the built-in verified update checker.

---

## Download

Get the latest version from **[Releases](https://github.com/mqpanda/kernlume-releases/releases/latest)**:

- **`Kernlume-1.0.0-macOS-arm64.dmg`** — macOS disk image installer (recommended)
- **`Kernlume-1.0.0-macOS-arm64.zip`** — portable `.app` archive
- **`SHA256SUMS`** — SHA-256 checksums for verification

---

## Features

- **Menu Bar HUD & Desktop Floating Widget** — live CPU, RAM, and server health right in the macOS menu bar and on your desktop, with configurable polling (`1–300s`).
- **Control Center Overview** — per-core CPU load, Load Average, Memory & Swap, Network RX/TX throughput, 60-sample real-time charts, latency, and uptime.
- **Embedded PTY SSH Terminal** — native interactive terminal backed by a real pseudo-terminal (`openpty`) and system `/usr/bin/ssh` with `ControlMaster` multiplexing.
- **Dual-Pane SFTP File Manager** — side-by-side `Local | Remote` browser with Drag & Drop transfers, folder creation/rename/delete, and a built-in `⌘S` remote text editor.
- **Docker Containers & Logs** — live container list with CPU/RAM/Network stats, one-click `Start / Stop / Restart`, live log inspection (`--tail 200`), and crash alerts.
- **systemd Services** — inspect active/failed units, restart services, and suppress noisy boot-only unit conflicts.
- **HTTP/HTTPS Health Checks** — monitor backend endpoints for expected status codes and optional response body substrings with native macOS failure notifications.
- **SSH Config & Termius Import** — auto-discovers hosts from `~/.ssh/config` and imports host lists from Termius CSV/JSON without ever reading your private key contents.
- **Bilingual UI** — switch cleanly between **English** and **Русский** (or follow system locale).

---

## Privacy & Security

- **Local-First:** All server configurations and preferences are stored locally in `~/Library/Application Support/Kernlume` (`0700`/`0600` permissions).
- **Zero Telemetry:** Kernlume makes zero analytics or tracking requests. The only external network traffic is direct SSH/SFTP to your servers, optional HTTP health checks you configure, and optional GitHub Releases update checks.
- **Zero Third-Party Dependencies:** Built purely with Apple system frameworks and system `/usr/bin/ssh` & `/usr/bin/sftp`.
- **Private Keys Stay Private:** Kernlume never opens or reads your private key files — it only passes key paths (`-i`) to `/usr/bin/ssh`.
- **Verified Updates:** Built-in updates verify downloaded packages against `SHA256SUMS` using Apple `CryptoKit` before opening.
- **One-Click Local Data Wipe:** Erase all local state, preferences, and SSH control sockets anytime from Settings.

---

## System Requirements

- **macOS 14.0 (Sonoma)** or later
- **Apple Silicon** (`arm64` — M1 / M2 / M3 / M4)
- Standard macOS `/usr/bin/ssh` and `/usr/bin/sftp` (included with macOS)

---

## Installation

1. Download **`Kernlume-1.0.0-macOS-arm64.dmg`** from [Latest Release](https://github.com/mqpanda/kernlume-releases/releases/latest).
2. *(Optional)* Verify the SHA-256 checksum:
   ```bash
   shasum -a 256 -c SHA256SUMS
   ```
3. Open the `.dmg` and drag **Kernlume.app** into **Applications**.
4. Launch **Kernlume** from Applications or Spotlight.

### First Launch Note (Ad-Hoc Signed Build)
Kernlume is currently signed with an ad-hoc signature and **Hardened Runtime** (not notarized with an Apple Developer ID yet). If macOS displays an unidentified developer warning:
- **Option 1:** Right-click `Kernlume.app` → **Open** → **Open** (or go to **System Settings → Privacy & Security → Open Anyway**).
- **Option 2:** Run once in Terminal:
  ```bash
  xattr -dr com.apple.quarantine /Applications/Kernlume.app && open /Applications/Kernlume.app
  ```

---

## Security & Support

- **Bug reports & feedback:** [GitHub Issues](https://github.com/mqpanda/kernlume-releases/issues)
- **Security vulnerabilities:** Please report responsibly via GitHub Security Advisories or contact the maintainer.
- **Author:** [mqpanda](https://github.com/mqpanda) (`daniilpraktika`)
