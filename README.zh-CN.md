<img src="docs/assets/app-icon.png" width="68" height="68" alt="Monis">

# Monis Remote

面向 iPhone、iPad 与 Mac 的原生远程 Mac 控制应用 —— 由 **[Monis Labs](https://github.com/monislabs)** 打造。

[English](README.md) · **简体中文** · [monislabs.com](https://monislabs.com/zh-hans/) · [使用指南](https://monislabs.com/zh-hans/guide) · [开源自建服务端](https://github.com/monislabs/coordinator/blob/main/README.zh-CN.md) · [问题反馈](https://github.com/monislabs/monis-remote/issues) · [X (@monislabs)](https://x.com/monislabs)

---

**Monis Remote**（主屏与程序坞显示名 **Monis**）让你通过 iPhone、iPad 或另一台 Mac 在局域网 Wi-Fi、5G 蜂窝网络或 Tailscale / VPN 下直接连接并操控自己的 Mac——底层直接基于 macOS 与 iOS 系统级音视频、输入与安全框架构建。

本仓库用于汇总产品说明、**[问题反馈（Bug Report）](https://github.com/monislabs/monis-remote/issues/new?template=bug_report.yml)** 与 **[功能建议（Feature Request）](https://github.com/monislabs/monis-remote/issues/new?template=feature_request.yml)**。如需在自有服务器或内网部署信令与 STUN 寻址节点，请参阅开源仓库 **[Monis Server（`monislabs/coordinator`）](https://github.com/monislabs/coordinator/blob/main/README.zh-CN.md)**。

## 架构与核心能力

| 子系统 | 实现说明 |
| :--- | :--- |
| **桌面画面与系统音频** | `ScreenCaptureKit` 屏幕采集、`VideoToolbox` 硬件 H.264/HEVC 编解码、`Metal` 渲染与多显示器一键切换；支持静音门限检测的按需系统音频（`mixWithOthers` 混音，不打断手机音乐、不触发通话音质降级）。 |
| **触控、触控板与键盘** | 精准虚拟触控板与直触模式随时切换，支持可自定义 Mac 快捷键栏、中英日韩输入法、语音输入，以及远程锁屏与密码解锁。 |
| **原生终端、文件与剪贴板** | 内置独立原生 PTY 终端（无需在小屏上缩放桌面敲命令），配合受控共享目录文件互传与跨设备图文剪贴板同步。 |
| **跨网络平滑漫游** | 局域网零配置自动发现，5G 有界低延迟抗抖动缓冲，Wi-Fi 与蜂窝网络在线无缝切换不断流，并实时感知 Tailscale / VPN 虚拟网卡。 |
| **端到端后量子安全** | 音画与控制流始终通过点对点 `DTLS-SRTP` / `SCTP` 直连传输，采用 **NIST FIPS 203（`X25519MLKEM768`）** 混合密钥协商与 **NIST FIPS 204（`ML-DSA-65 + Ed25519`）** 双重签名认证。Monis Labs 不中转、查看或存储任何屏幕内容、按键与文件。 |

## 系统要求与获取方式

- **获取客户端：** [monislabs.com/zh-hans/download](https://monislabs.com/zh-hans/download)
- **连接与配置指南：** [monislabs.com/zh-hans/guide](https://monislabs.com/zh-hans/guide)
- **支持系统版本：**
  - **macOS 端：** macOS 14.4 Sonoma 及以上（`arm64` + `x86_64` 通用二进制；macOS 26+ 自动启用完整后量子混合密钥交换）
  - **iPhone 与 iPad 端：** iOS 26 / iPadOS 26 及以上

## 可选自建服务端（Apache 2.0）

Monis 默认开箱即可跨网连接，无需额外部署服务器。若希望信令握手与 RFC 5389 STUN 打洞完全运行在自有云主机上，可通过一行命令部署 **[Monis Server](https://github.com/monislabs/coordinator/blob/main/README.zh-CN.md)**（常驻内存 `< 15 MB` 静态 Go 二进制，零媒体中转）：

```bash
curl -fsSL https://monislabs.com/selfhost.sh | sudo bash
```

将终端输出的 `[Mac Connection Code]` 粘贴至 **Mac 端 Monis -> 设置 -> 连接服务 -> 自建服务** 即可启用，同时支持裸公网 IPv4/IPv6（内嵌 P-256 根证书锚定，免装系统描述文件）与自有域名证书。

## 反馈与支持

- **提交问题反馈：** [新建 Bug Report](https://github.com/monislabs/monis-remote/issues/new?template=bug_report.yml)
- **提交功能建议：** [新建 Feature Request](https://github.com/monislabs/monis-remote/issues/new?template=feature_request.yml)
- **所属工作室：** [Monis Labs](https://github.com/monislabs) · [X (@monislabs)](https://x.com/monislabs)
- **支持邮箱：** [support@monislabs.com](mailto:support@monislabs.com) · **安全上报：** [security@monislabs.com](mailto:security@monislabs.com)
- **法律条款：** [隐私政策](https://monislabs.com/zh-hans/privacy) · [服务条款](https://monislabs.com/zh-hans/terms)

---

<sub>A product by <a href="https://github.com/monislabs">Monis Labs</a> · © 2026 Monis Labs LLC · Albuquerque, NM</sub>
