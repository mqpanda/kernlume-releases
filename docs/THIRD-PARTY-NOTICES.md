# Third-Party Software & System Components Notice

**Product:** Kernlume, v1.0.0  
**Maintainer:** Independent individual developer (`mqpanda` / `daniilpraktika`)  
**Last Updated:** December 29, 2026

---

## 1. Zero Bundled Third-Party Packages

Kernlume has **zero third-party library dependencies**. The Swift package manifest (`Package.swift`) declares **0 external packages**, and no third-party SDKs, static libraries, or vendored frameworks are compiled into or bundled with the application.

## 2. Apple macOS System Frameworks

Kernlume dynamically links exclusively against standard system frameworks provided by Apple as part of macOS (macOS 14+ Apple Silicon):

| Framework | Purpose in Kernlume |
| --- | --- |
| `SwiftUI` | Native macOS user interface |
| `AppKit` | Menu bar integration, windows, and macOS system APIs |
| `Charts` | Local server metrics visualization |
| `Foundation` | Core data types, file handling, networking, and process execution |
| `CryptoKit` | SHA-256 integrity verification of downloaded update packages |
| `UserNotifications` | Local macOS notification delivery |
| `ServiceManagement` | Optional Launch at Login management |

All Apple frameworks are proprietary system components provided by Apple Inc. as part of macOS.

## 3. macOS-Provided System Binaries (OpenSSH)

Kernlume does **not** bundle OpenSSH or any custom SSH/SFTP implementation. At runtime, it invokes the macOS built-in system binaries located at:

- `/usr/bin/ssh`
- `/usr/bin/sftp`

OpenSSH is provided by Apple as part of macOS and is distributed under its BSD-style open-source license. Copyright and license notices for the OpenSSH version installed on your Mac can be inspected directly on your system (e.g., via `ssh -V` and macOS Open Source notices at `/System/Library/CoreServices/` or Apple's Open Source portal).

## 4. Cryptography Notice

Kernlume implements and bundles **no custom cryptographic algorithms**:

- All SSH and SFTP transport encryption, host key verification, and key authentication are performed directly by macOS built-in OpenSSH (`/usr/bin/ssh` and `/usr/bin/sftp`).
- Software update integrity checks use Apple's standard `CryptoKit` framework (`SHA-256`).

## 5. Contact

For questions regarding software components or licensing notices, contact [@daniilpraktika](https://t.me/daniilpraktika) or via [github.com/mqpanda](https://github.com/mqpanda).
