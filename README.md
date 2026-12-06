# Monis

**Control your Mac from iPhone and iPad — built natively for the Apple ecosystem.**

[Website](https://monislabs.com) · [Self-Hosting](https://github.com/monislabs/coordinator) · [Bug Reports](https://github.com/monislabs/monis/issues/new?template=bug_report.yml) · [Feature Requests](https://github.com/monislabs/monis/issues/new?template=feature_request.yml) · [Support](mailto:support@monislabs.com)

---

## Overview

Monis is a native macOS companion + iOS/iPadOS client developed by **Monis Labs LLC** for developers, creators, and power users who want responsive, desktop-grade access to their Mac away from their desk.

This public repository is the home for:
- **Bug reports & feature requests** via [GitHub Issues](https://github.com/monislabs/monis/issues)
- **Public release notes & downloads** (coming as public builds roll out)

> **Note:** The Monis macOS and iOS/iPadOS apps are closed-source commercial software maintained privately by Monis Labs LLC. The self-hosted signaling & STUN coordinator (**[monislabs/coordinator](https://github.com/monislabs/coordinator)**) is open-source under the Apache License 2.0.

## Highlights

- **Native Apple Pipeline:** Hardware-accelerated `ScreenCaptureKit` capture, `VideoToolbox` H.264/HEVC encoding/decoding, and `Metal` rendering tuned for sharp text and low latency.
- **Built for Touch & Trackpad:** Seamless switching between precision virtual trackpad and direct touch, plus Mac shortcuts, system keys, and native IME typing.
- **Native PTY Terminal:** Jump straight into a fast native shell on your Mac without squinting at a zoomed desktop window.
- **Files & Clipboard:** Transfer files through a dedicated shared directory and keep clipboard text and photos in sync across paired devices.
- **Post-Quantum Hybrid End-to-End Security:** Peer authentication and signaling combine **NIST FIPS 203 (`ML-KEM-768 + X25519`)** hybrid key establishment and **NIST FIPS 204 (`ML-DSA-65 + Ed25519`)** dual signatures with explicit Mac-side pairing approval and `256-bit` secrets stored only in your Apple Keychain. Monis Labs LLC never collects, views, or stores your screen, keystrokes, files, or clipboard contents.

## Self-Hosting (Open Source)

Prefer running your own signaling and STUN discovery infrastructure on a private VPS or intranet? Deploy **[monislabs/coordinator](https://github.com/monislabs/coordinator)** (open-source under Apache 2.0, zero media relay, `< 15 MB` static Go binary):

```bash
curl -fsSL https://monislabs.com/selfhost.sh | sudo bash
```

Paste the printed single-line **Mac Connection Code** into **Monis on Mac -> Settings -> Connection Service -> Self-Hosted** to connect—works out of the box on bare IPv4/IPv6 servers or custom domains with zero manual certificate setup. Full Docker Compose, `systemd`, and CLI documentation is available at **[github.com/monislabs/coordinator](https://github.com/monislabs/coordinator)**.

## Support & Privacy

- Website: https://monislabs.com
- Self-Hosted Coordinator (Apache 2.0): https://github.com/monislabs/coordinator
- Privacy Policy: https://monislabs.com/privacy
- Terms of Service: https://monislabs.com/terms
- Email: support@monislabs.com
