# Security & Vulnerability Disclosure Policy

**Product:** Kernlume (formerly ServerPulse)  
**Maintainer:** Independent individual developer (`mqpanda` / `daniilpraktika`)  
**Security Contact:** [@daniilpraktika](https://t.me/daniilpraktika) · [github.com/mqpanda](https://github.com/mqpanda)  
**Releases:** [https://github.com/mqpanda/kernlume-releases](https://github.com/mqpanda/kernlume-releases)

---

## 1. Supported Versions

Security fixes are provided only for the current release series:

| Version | Supported |
| --- | --- |
| `1.0.x` (Kernlume / latest) | Yes |
| `< 1.0.0` (earlier pre-release builds) | No |

Please verify that a suspected issue reproduces on the latest `1.0.x` release before reporting.

## 2. Reporting a Vulnerability

If you discover a security vulnerability in Kernlume, please report it privately so it can be investigated and fixed before public disclosure:

- **Telegram:** [@daniilpraktika](https://t.me/daniilpraktika)
- **GitHub:** [github.com/mqpanda](https://github.com/mqpanda)
- **Do not** open a public GitHub issue, discussion, or pull request for an undisclosed vulnerability.

To help us reproduce and resolve the issue quickly, please include:

1. A clear description of the vulnerability and its potential impact.
2. Exact steps to reproduce (or a minimal proof of concept).
3. Your Kernlume version and macOS version.

### Response Target

- **Acknowledgment:** We aim to acknowledge receipt of security reports within **72 hours**.
- **Coordinated Disclosure:** We will work with you to validate the issue, develop and verify a fix, and coordinate public disclosure once a patched release is available.

## 3. Security Architecture Summary

Kernlume is built to minimize its local and network attack surface:

- **No Private Key Reading:** Kernlume stores only the filesystem paths to your SSH keys—never private key contents. Authentication and transport cryptography are delegated directly to macOS built-in `/usr/bin/ssh` and `/usr/bin/sftp`.
- **Strict Input Validation:** User-supplied server parameters (hostnames, usernames, ports, file paths, and command inputs) are strictly validated before process invocation.
- **Restricted Local Storage:** Local state (`~/Library/Application Support/Kernlume/state.json`) is written with `0600` permissions inside a `0700` directory. Temporary OpenSSH `ControlMaster` sockets are isolated in a `0700` directory.
- **SHA-256 Verified Updates:** Downloaded release archives (`.dmg`) are verified using SHA-256 via Apple's `CryptoKit` before installation.
- **Hardened Runtime:** Release binaries are built with macOS Hardened Runtime enabled.
- **Zero Third-Party Dependencies & No Backend:** `Package.swift` declares 0 external dependencies, and Kernlume communicates with no proprietary backend or telemetry servers.

## 4. Scope Notes

The following are outside the scope of Kernlume's security policy:

- Vulnerabilities in macOS itself or in Apple-provided OpenSSH binaries (`/usr/bin/ssh`, `/usr/bin/sftp`)—please report those directly to Apple Product Security.
- Vulnerabilities in GitHub infrastructure (`api.github.com`, `github.com`).
- Misconfigurations or compromised credentials on user-managed remote servers.
