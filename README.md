<div align="center">

<img src="assets/logo.svg" width="76" height="76" alt="Kernlume logo" />

# Kernlume

**Independent, local-first, free macOS control center for your remote Linux servers.**

Live SSH telemetry, Menu Bar HUD, Desktop Floating Widget, embedded PTY terminal, dual-pane SFTP, Docker containers, systemd services, and HTTP health checks — with **no accounts**, **no cloud backend**, and **no telemetry**.

**English** &nbsp;·&nbsp; [Русский](README.ru.md)

[![Release](https://img.shields.io/github/v/release/mqpanda/kernlume-releases?label=release&color=22C55E&style=flat-square)](https://github.com/mqpanda/kernlume-releases/releases/latest)
[![macOS](https://img.shields.io/badge/macOS-14%2B%20Apple%20Silicon-18181B?style=flat-square)](https://github.com/mqpanda/kernlume-releases/releases/latest)
[![Price](https://img.shields.io/badge/price-Free-22C55E?style=flat-square)](https://github.com/mqpanda/kernlume-releases/releases/latest)
[![Dependencies](https://img.shields.io/badge/3rd--party%20deps-0-27272A?style=flat-square)](#privacy--security)
[![Telemetry](https://img.shields.io/badge/telemetry-zero-27272A?style=flat-square)](#privacy--security)

**[⬇ Download Kernlume v1.0.0 (.dmg)](https://github.com/mqpanda/kernlume-releases/releases/latest)** &nbsp;·&nbsp; [All Releases & SHA256SUMS](https://github.com/mqpanda/kernlume-releases/releases) &nbsp;·&nbsp; [Installation](#installation) &nbsp;·&nbsp; [Security](SECURITY.md)

</div>

<br />

<p align="center">
  <img src="assets/screenshots/en/overview.png" width="100%" alt="Kernlume Control Center Overview" />
</p>

<br />

## Why Kernlume

| Guarantee | What it means in practice |
| :--- | :--- |
| **No Accounts** | Launch and connect immediately. Zero sign-ups, zero login walls, zero trials. |
| **No Mandatory Cloud** | No proprietary sync servers or relay proxies between your Mac and your infrastructure. |
| **Local-First** | State is stored exclusively on your Mac (`~/Library/Application Support/Kernlume`, `0700`/`0600`). |
| **Direct SSH** | Delegates all transport and cryptography to macOS built-in `/usr/bin/ssh` and `/usr/bin/sftp`. |
| **Free to Use** | Free for personal and commercial use. Zero ads, zero subscriptions, zero trackers. |

---

## Interface & Capabilities

### Menu Bar HUD & Desktop Floating Widget
Keep live CPU, RAM, Disk, and network metrics pinned in the macOS Menu Bar, switch servers from a compact squircle popover, or float a telemetry widget right on your desktop.

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <img src="assets/screenshots/en/menubar.png" width="340" alt="Kernlume Menu Bar Popover" /><br />
      <sub><strong>Menu Bar Popover</strong> — instant server tabs, 28-segment CPU/RAM/Disk bars, CPU trend &amp; Net I/O</sub>
    </td>
    <td width="50%" align="center" valign="top">
      <br /><br />
      <img src="assets/screenshots/en/widget.png" width="328" alt="Kernlume Desktop Floating Widget" /><br /><br />
      <sub><strong>Desktop Floating Widget</strong> — pinned above desktop icons or floating above all windows</sub>
    </td>
  </tr>
</table>

### Embedded PTY Terminal & Dual-Pane SFTP
Full interactive pseudo-terminal (`openpty`, VT100/ANSI/TrueColor) with persistent tabs and command snippets, alongside a native `Local | Remote` SFTP file manager with Drag &amp; Drop and built-in `⌘S` remote config editor.

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <img src="assets/screenshots/en/terminal.png" width="100%" alt="Kernlume Embedded PTY SSH Terminal" /><br />
      <sub><strong>PTY SSH Terminal</strong> — supports <code>htop</code>, <code>vim</code>, <code>nano</code>, snippets &amp; ControlMaster</sub>
    </td>
    <td width="50%" align="center" valign="top">
      <img src="assets/screenshots/en/sftp.png" width="100%" alt="Kernlume Dual-Pane SFTP" /><br />
      <sub><strong>Dual-Pane SFTP</strong> — side-by-side Local | Remote browser, Drag &amp; Drop &amp; <code>⌘S</code> editor</sub>
    </td>
  </tr>
</table>

### Docker Containers & systemd Services
Inspect live container CPU/RAM/Network usage, trigger `Start / Stop / Restart`, stream `--tail 200` logs, manage `systemd` units with `journalctl` and built-in SSH/network restart guards, and auto-suppress phantom Ubuntu `ifupdown/netplan` boot conflicts.

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <img src="assets/screenshots/en/docker.png" width="100%" alt="Kernlume Docker Containers" /><br />
      <sub><strong>Docker Containers &amp; Logs</strong> — live stats, Start/Stop/Restart, logs &amp; crash alerts</sub>
    </td>
    <td width="50%" align="center" valign="top">
      <img src="assets/screenshots/en/services.png" width="100%" alt="Kernlume systemd Services" /><br />
      <sub><strong>systemd Services</strong> — unit status, Restart, Journal logs &amp; Net/SSH safety guards</sub>
    </td>
  </tr>
</table>

### Settings, Alerts, SSH Discovery & Bilingual UI
Configure custom polling intervals (`1–300s`), CPU/RAM/Disk alert thresholds, native macOS notifications, automatic `~/.ssh/config` host discovery, Termius CSV/JSON import, **English / Русский** interface switching, and 1-click **Reset All Local Data**.

<p align="center">
  <img src="assets/screenshots/en/settings.png" width="100%" alt="Kernlume Settings" />
</p>

---

## Privacy & Security

- **Zero Third-Party Dependencies:** Built purely with Apple macOS system frameworks (SwiftUI, AppKit, Charts, CryptoKit, UserNotifications).
- **Private Keys Are Never Read:** Kernlume only lists key filenames from `~/.ssh/` and passes key paths (`-i`) to `/usr/bin/ssh` — it never opens or reads private key contents.
- **Hardened Runtime & `0600` Storage:** Built with macOS Hardened Runtime; local state is written atomically with `0600` permissions inside a `0700` directory; SSH `ControlMaster` sockets live in a private `0700` socket directory with `ForwardAgent=no`.
- **SHA-256 Verified Updates:** Built-in updates verify downloaded packages against `SHA256SUMS` via Apple `CryptoKit` before opening.
- **Explicit Network Disclosure:** Outbound traffic occurs strictly for:
  1. Direct SSH/SFTP/PTY connections to servers you configure.
  2. Ephemeral, cookie-free HTTP/HTTPS Health Checks you configure.
  3. An **optional** GitHub Releases update check (`api.github.com`) on launch and every 6 hours (can be disabled in Settings).

---

## System Requirements

- **macOS 14.0 (Sonoma)** or later
- **Apple Silicon** (`arm64` — M1 / M2 / M3 / M4)
- Built-in macOS `/usr/bin/ssh` and `/usr/bin/sftp`

---

## Installation

1. Download **`Kernlume-1.0.0-macOS-arm64.dmg`** (or `.zip`) from **[Latest Release](https://github.com/mqpanda/kernlume-releases/releases/latest)**.
2. *(Optional)* Verify integrity against `SHA256SUMS`:
   ```bash
   shasum -a 256 -c SHA256SUMS
   ```
3. Open the `.dmg` and drag **Kernlume.app** into **Applications**.
4. Launch **Kernlume** from Applications or Spotlight.

> **First Launch Notice (Ad-Hoc Community Build):**
> Kernlume is currently distributed as an independent ad-hoc signed build with **Hardened Runtime** (not notarized with an Apple Developer ID yet). If macOS displays an unidentified developer warning:
> - **Option 1:** Right-click `Kernlume.app` → **Open** → **Open** (or **System Settings → Privacy & Security → Open Anyway**).
> - **Option 2:** Clear the quarantine attribute once in Terminal:
>   ```bash
>   xattr -dr com.apple.quarantine /Applications/Kernlume.app && open /Applications/Kernlume.app
>   ```

---

## Legal & Contact

- **Legal Documents:** [EULA](docs/EULA.md) · [Privacy Policy](docs/PRIVACY.md) · [Security Policy](SECURITY.md) · [Third-Party Notices](docs/THIRD-PARTY-NOTICES.md)
- **GitHub:** [github.com/mqpanda](https://github.com/mqpanda)
- **Releases & Issues:** [github.com/mqpanda/kernlume-releases](https://github.com/mqpanda/kernlume-releases)
- **Telegram:** [@daniilpraktika](https://t.me/daniilpraktika)

---

<div align="center">
  <sub>© 2026 Kernlume — by <a href="https://github.com/mqpanda">mqpanda</a> (daniilpraktika) · Local-first macOS server control center</sub>
</div>
