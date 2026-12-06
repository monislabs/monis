<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/monis-hero-zh-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="docs/assets/monis-hero-zh-light.svg">
    <img alt="Monis" src="docs/assets/monis-hero-zh-light.svg" width="100%">
  </picture>
</p>

<p align="center">
  <a href="README.md">English</a> | <strong>简体中文</strong>
</p>

<p align="center">
  <a href="https://monislabs.com/zh-hans/"><img alt="官方网站" src="https://img.shields.io/badge/Website-monislabs.com-0F172A.svg"></a>
  <a href="https://monislabs.com/zh-hans/download.html"><img alt="下载客户端" src="https://img.shields.io/badge/Download-macOS_%26_TestFlight-2563EB.svg"></a>
  <a href="https://github.com/monislabs/coordinator/blob/main/README.zh-CN.md"><img alt="开源自建服务端" src="https://img.shields.io/badge/Self--Host-Monis_Server_(Apache_2.0)-059669.svg"></a>
  <a href="https://github.com/monislabs/monis/issues"><img alt="问题反馈" src="https://img.shields.io/github/issues/monislabs/monis?color=475569&label=Issues"></a>
</p>

**Monis** 是一款专为 Apple 生态原生打造的远程桌面与生产力工具，让你随时通过 iPhone、iPad 或另一台 Mac 流畅访问并操控自己的 Mac——无论在家连局域网 Wi-Fi，还是出门在外使用 5G 蜂窝网络与 Tailscale / VPN。

本仓库用于汇总 Monis 版本动态、使用说明、**[问题反馈（Bug Report）](https://github.com/monislabs/monis/issues/new?template=bug_report.yml)** 与 **[功能建议（Feature Request）](https://github.com/monislabs/monis/issues/new?template=feature_request.yml)**。如果你希望在自有云主机或内网独立部署跨网握手服务，请查看官方开源服务端仓库：**[Monis Server（`monislabs/coordinator`）](https://github.com/monislabs/coordinator/blob/main/README.zh-CN.md)**。

---

## 核心特性

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/monis-capabilities-zh-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="docs/assets/monis-capabilities-zh-light.svg">
    <img alt="Monis 核心特性" src="docs/assets/monis-capabilities-zh-light.svg" width="100%">
  </picture>
</p>

| 体验维度 | 功能亮点 |
| :--- | :--- |
| **原生音画管线** | 基于 `ScreenCaptureKit` 采集、`VideoToolbox` 硬件 H.264/HEVC 编解码与 `Metal` 渲染，文字锐利跟手；支持外接多显示器一键切换，以及不打断手机后台音乐的按需远端系统声音。 |
| **触控、触控板与输入** | 精准虚拟触控板与直触模式随时切换，提供可自定义 Mac 快捷键栏、中英日韩输入法与语音输入，并支持远程安全锁屏与密码解锁。 |
| **终端、文件与剪贴板** | 内置独立原生 PTY 终端（无需在手机小屏上放大桌面敲命令），配合指定共享目录文件互传与跨端剪贴板图文同步。 |
| **全网络平滑漫游** | 局域网自动零配置发现，外出支持 Wi-Fi 与 5G 无缝切换，并原生识别 Tailscale / VPN 虚拟网卡直连。 |
| **后量子点对点隐私安全** | 画面与控制流始终在已配对设备间点对点直连传输，结合 **NIST FIPS 203（`X25519MLKEM768`）** 混合密钥协商与 **NIST FIPS 204（`ML-DSA-65 + Ed25519`）** 双重签名认证。Monis Labs 绝不中转、查看或存储你的屏幕画面、按键与文件。 |

---

## 下载与系统要求

- **获取客户端：** **[monislabs.com/zh-hans/download.html](https://monislabs.com/zh-hans/download.html)**（macOS 安装包与 iOS / iPadOS TestFlight）
- **连接与配置指南：** **[monislabs.com/zh-hans/guide.html](https://monislabs.com/zh-hans/guide.html)**
- **系统版本要求：**
  - **macOS 端：** macOS 14.4 Sonoma 及以上（支持 Apple Silicon 与 Intel；macOS 26+ 自动启用完整后量子混合加密）
  - **iPhone 与 iPad 端：** iOS 26 / iPadOS 26 及以上

---

## 可选开源自建服务端（Apache 2.0）

Monis 开箱已自带跨网连接能力，普通用户无需配置服务器。若你希望跨网信令与 STUN 打洞完全运行在自己的云主机上，可通过一行命令部署开源服务端 **[Monis Server](https://github.com/monislabs/coordinator/blob/main/README.zh-CN.md)**（内存占用 `< 15 MB`，零媒体中转）：

```bash
curl -fsSL https://monislabs.com/selfhost.sh | sudo bash
```

随后将终端输出的 **`[Mac Connection Code]`** 粘贴至 **Mac 端 Monis -> 设置 -> 连接服务 -> 自建服务** 即可使用，支持裸公网 IPv4 / IPv6 与自定义域名，免手动安装证书。

---

## 反馈与支持

- **提交问题反馈：** [新建 Bug Report](https://github.com/monislabs/monis/issues/new?template=bug_report.yml)
- **提交功能建议：** [新建 Feature Request](https://github.com/monislabs/monis/issues/new?template=feature_request.yml)
- **联系支持邮箱：** [support@monislabs.com](mailto:support@monislabs.com)
- **隐私与服务条款：** [隐私政策](https://monislabs.com/zh-hans/privacy.html) | [服务条款](https://monislabs.com/zh-hans/terms.html)
