# Privacy Policy

**Product:** Kernlume, v1.0.0 and subsequent releases  
**Maintainer:** Independent individual developer (`mqpanda` / `daniilpraktika`), Republic of Belarus  
**Effective Date:** December 29, 2026

Kernlume is designed around a **local-first, zero-telemetry** architecture. We do not operate a backend server, we do not require user accounts, and we do not collect, track, or sell your personal data.

---

## 1. Zero Telemetry & No Tracking

Kernlume does **not** include or use:

- Analytics, telemetry, or usage tracking SDKs
- Automated crash reporting services
- Advertising networks or third-party trackers
- User accounts, cloud sync, or a Kernlume-operated backend server

## 2. Data Stored Locally on Your Mac

All application data remains strictly on your local macOS device. Specifically, Kernlume stores only the following files:

1. **Application State (`~/Library/Application Support/Kernlume/state.json`)**  
   Stored with `0600` file permissions inside a `0700` directory. Contains:
   - Server hostnames / IP addresses, usernames, and ports
   - File paths to your SSH keys (**never** the contents of your private keys)
   - Saved command snippets
   - Configured HTTP / HTTPS Health Check URLs
   - Application preferences
2. **Temporary OpenSSH ControlMaster Sockets**  
   Stored in a restricted `0700` directory to reuse active SSH sessions managed by macOS OpenSSH.
3. **Optional `LaunchAgent` Property List**  
   Created in your user LaunchAgents directory only if you enable automatic launch at login.

Kernlume **never** reads, copies, or stores the contents of your SSH private keys.

## 3. Outbound Network Connections (Exhaustive List)

Kernlume initiates network traffic **only** in the following three situations:

1. **Direct SSH / SFTP / PTY Connections to Your Servers**  
   Established directly from your Mac to servers you explicitly configure, using macOS built-in `/usr/bin/ssh` and `/usr/bin/sftp`. No traffic passes through any Kernlume server.
2. **Direct HTTP / HTTPS Health Checks**  
   Direct `GET` requests sent to Health Check URLs that you configure. These requests use an ephemeral URL session with **no cookies and no caching**.
3. **Optional Update Checks via GitHub Releases**  
   By default, Kernlume checks the GitHub Releases API (`api.github.com`) on launch and every 6 hours for new versions, and—only if you choose to download an update—downloads the `.dmg` installer from GitHub (`github.com` / `githubusercontent.com`).
   - **Opt-Out:** Automatic update checks can be disabled at any time in **Settings**.
   - **Third-Party Processing:** When update checks or downloads occur, GitHub receives standard HTTP request metadata (such as your IP address and `User-Agent` header) in accordance with the [GitHub Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement). Kernlume does not receive or have access to your IP address or personal identifiers from GitHub.

## 4. Deleting Your Data

You have full control over all locally stored data:

- **One-Click Reset:** Open **Settings → Reset All Local Data** inside Kernlume to immediately wipe all stored configuration and state.
- **Manual Removal:** You may also quit Kernlume and delete `~/Library/Application Support/Kernlume/` (and disable Launch at Login or remove the corresponding user `LaunchAgent` plist if enabled).

## 5. Policy Updates

If future versions of Kernlume introduce changes to local storage or network behavior, this Privacy Policy will be updated accordingly alongside the release notes.

## 6. Contact Information

If you have questions about this Privacy Policy, please contact the maintainer:

- **GitHub:** [github.com/mqpanda](https://github.com/mqpanda)
- **Releases:** [github.com/mqpanda/kernlume-releases](https://github.com/mqpanda/kernlume-releases)
- **Telegram:** [@daniilpraktika](https://t.me/daniilpraktika)
- **Website:** [https://kernlume.app](https://kernlume.app)
- **GitHub:** [https://github.com/mqpanda](https://github.com/mqpanda)
