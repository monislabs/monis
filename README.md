<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/monis-hero-en-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="docs/assets/monis-hero-en-light.svg">
    <img alt="Monis" src="docs/assets/monis-hero-en-light.svg" width="100%">
  </picture>
</p>

<p align="center">
  <strong>English</strong> | <a href="README.zh-CN.md">简体中文</a>
</p>

<p align="center">
  <a href="https://monislabs.com"><img alt="Website" src="https://img.shields.io/badge/Website-monislabs.com-0F172A.svg"></a>
  <a href="https://monislabs.com/download.html"><img alt="Download" src="https://img.shields.io/badge/Download-macOS_%26_TestFlight-2563EB.svg"></a>
  <a href="https://github.com/monislabs/coordinator"><img alt="Self-Hosted Server" src="https://img.shields.io/badge/Self--Host-Monis_Server_(Apache_2.0)-059669.svg"></a>
  <a href="https://github.com/monislabs/monis/issues"><img alt="Issues" src="https://img.shields.io/github/issues/monislabs/monis?color=475569&label=Issues"></a>
</p>

**Monis** lets you access and control your Mac natively from iPhone, iPad, and another Mac—over local Wi-Fi, 5G cellular, VPN/Tailscale, or across the internet.

This repository is the public home for Monis product documentation, release updates, **[bug reports](https://github.com/monislabs/monis/issues/new?template=bug_report.yml)**, and **[feature requests](https://github.com/monislabs/monis/issues/new?template=feature_request.yml)**. If you want to run your own signaling and STUN server on a private VPS or corporate network, visit our open-source server repository: **[Monis Server (`monislabs/coordinator`)](https://github.com/monislabs/coordinator)**.

---

## Core Capabilities

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/monis-capabilities-en-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="docs/assets/monis-capabilities-en-light.svg">
    <img alt="Monis Capabilities" src="docs/assets/monis-capabilities-en-light.svg" width="100%">
  </picture>
</p>

| Area | What You Get |
| :--- | :--- |
| **Desktop & Audio** | Hardware-accelerated `ScreenCaptureKit` capture, `VideoToolbox` H.264/HEVC encoding, `Metal` display rendering, multi-display switching, and silent-gated system audio that never interrupts background music on your phone. |
| **Touch, Trackpad & Keys** | Instant switching between precision virtual trackpad and direct touch, customizable Mac shortcut bar, full CJK/Latin IME typing, voice input, and remote screen lock/unlock. |
| **Terminal, Files & Clipboard** | Built-in native PTY terminal (no squinting at tiny desktop text), controlled shared-folder file transfer, and cross-device text/photo clipboard sync. |
| **Seamless Network Roaming** | Automatic LAN discovery at home plus smooth Wi-Fi <-> 5G roaming and Tailscale/VPN awareness away from your desk. |
| **Post-Quantum Privacy** | Sessions run directly peer-to-peer between your devices using **NIST FIPS 203 (`X25519MLKEM768`)** hybrid key establishment and **NIST FIPS 204 (`ML-DSA-65 + Ed25519`)** dual signatures. Monis Labs never views, relays, or stores your screen, keystrokes, or files. |

---

## Downloads & System Requirements

- **Download Monis:** **[monislabs.com/download.html](https://monislabs.com/download.html)** (macOS DMG & iOS/iPadOS TestFlight)
- **Setup Guide:** **[monislabs.com/guide.html](https://monislabs.com/guide.html)**
- **Supported Platforms:**
  - **macOS:** macOS 14.4 Sonoma or later (Apple Silicon & Intel; post-quantum hybrid cryptography active on macOS 26+)
  - **iPhone & iPad:** iOS 26 / iPadOS 26 or later

---

## Optional Self-Hosting (Open Source, Apache 2.0)

Monis connects across networks automatically out of the box. For teams or individuals who prefer running signaling and STUN discovery on their own server, deploy **[Monis Server](https://github.com/monislabs/coordinator)** (`< 15 MB` RAM static Go binary, zero media relay) in one command:

```bash
curl -fsSL https://monislabs.com/selfhost.sh | sudo bash
```

Then paste the printed **`[Mac Connection Code]`** into **Monis on Mac -> Settings -> Connection Service -> Self-Hosted**. Works on bare public IPv4/IPv6 servers or custom domains without manual certificate installation.

---

## Feedback & Support

- **Report a Bug:** [Open a Bug Report](https://github.com/monislabs/monis/issues/new?template=bug_report.yml)
- **Request a Feature:** [Open a Feature Request](https://github.com/monislabs/monis/issues/new?template=feature_request.yml)
- **Email Support:** [support@monislabs.com](mailto:support@monislabs.com)
- **Privacy & Terms:** [Privacy Policy](https://monislabs.com/privacy.html) | [Terms of Service](https://monislabs.com/terms.html)
