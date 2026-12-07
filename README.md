<img src="docs/assets/app-icon.png" width="68" height="68" alt="Monis">

# Monis Remote

Native remote Mac access from iPhone, iPad, and Mac — by **[Monis Labs](https://github.com/monislabs)**.

**English** · [简体中文](README.zh-CN.md) · [monislabs.com](https://monislabs.com) · [Setup Guide](https://monislabs.com/guide) · [Self-Hosted Server](https://github.com/monislabs/coordinator) · [Issues](https://github.com/monislabs/monis-remote/issues) · [X (@monislabs)](https://x.com/monislabs)

---

**Monis Remote** (app name **Monis** on your Home Screen and Dock) connects your iPhone, iPad, or secondary Mac directly to your Mac over local Wi-Fi, 5G cellular, or VPN/Tailscale—built around macOS and iOS system media, input, and security primitives rather than cross-platform browser wrappers.

This repository hosts product documentation, **[bug reports](https://github.com/monislabs/monis-remote/issues/new?template=bug_report.yml)**, and **[feature requests](https://github.com/monislabs/monis-remote/issues/new?template=feature_request.yml)**. To run signaling and STUN discovery on your own infrastructure, see **[Monis Server (`monislabs/coordinator`)](https://github.com/monislabs/coordinator)**.

## Architecture & Capabilities

| Subsystem | Implementation |
| :--- | :--- |
| **Display & Audio** | `ScreenCaptureKit` capture, hardware `VideoToolbox` H.264/HEVC encoding, `Metal` presentation, multi-display switching, and silent-gated system audio (`mixWithOthers`—never interrupts phone music or activates voice-call routing). |
| **Input & Control** | Precision virtual trackpad and direct-touch modes, customizable Mac shortcut bar, CJK/Latin IME text input, voice dictation, and remote screen lock/unlock. |
| **Terminal, Files & Clipboard** | Native PTY terminal sessions rendered directly on iOS/iPadOS, scoped shared-directory file transfer, and bidirectional text/image clipboard sync. |
| **Network Continuity** | Zero-configuration Bonjour discovery on LAN, bounded-latency playout adaptation across 5G, live Wi-Fi <-> cellular roaming without tearing down the session, and automatic Tailscale/VPN interface detection. |
| **End-to-End Security** | Direct peer-to-peer `DTLS-SRTP` / `SCTP` transport with **NIST FIPS 203 (`X25519MLKEM768`)** hybrid key establishment and **NIST FIPS 204 (`ML-DSA-65 + Ed25519`)** dual signatures. Monis Labs never relays, inspects, or stores your screen, input, or files. |

## System Requirements

- **Download & Preview Access:** [monislabs.com/download](https://monislabs.com/download)
- **Setup & Network Guide:** [monislabs.com/guide](https://monislabs.com/guide)
- **Supported OS Versions:**
  - **macOS:** macOS 14.4 Sonoma or later (Universal `arm64` + `x86_64`; post-quantum hybrid key exchange active on macOS 26+)
  - **iPhone & iPad:** iOS 26 / iPadOS 26 or later

## Optional Self-Hosting (Apache 2.0)

Monis works across networks out of the box. Teams or individuals who prefer hosting signaling and RFC 5389 STUN discovery on their own Linux VPS or private network can deploy **[Monis Server](https://github.com/monislabs/coordinator)** (`< 15 MB` RAM static Go binary, zero media relay) in one command:

```bash
curl -fsSL https://monislabs.com/selfhost.sh | sudo bash
```

Paste the printed `[Mac Connection Code]` into **Monis on Mac -> Settings -> Connection Service -> Self-Hosted**. Supports bare public IPv4/IPv6 addresses (via connection-pinned ECDSA P-256 CA) as well as public ACME/Let's Encrypt certificates.

## Feedback & Support

- **Bug Reports:** [Open a Bug Report](https://github.com/monislabs/monis-remote/issues/new?template=bug_report.yml)
- **Feature Requests:** [Open a Feature Request](https://github.com/monislabs/monis-remote/issues/new?template=feature_request.yml)
- **Studio:** [Monis Labs](https://github.com/monislabs) · [X (@monislabs)](https://x.com/monislabs)
- **Support:** [support@monislabs.com](mailto:support@monislabs.com) · **Security:** [security@monislabs.com](mailto:security@monislabs.com)
- **Legal:** [Privacy Policy](https://monislabs.com/privacy) · [Terms of Service](https://monislabs.com/terms)

---

<sub>A product by <a href="https://github.com/monislabs">Monis Labs</a> · © 2026 Monis Labs LLC · Albuquerque, NM</sub>
