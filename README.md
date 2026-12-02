# 追光影视 · ZhuiguangDramaAI

> **从创意到短剧成片，AI 在本地桌面帮你走完全程。**  
> *From idea to finished short drama — AI runs the workflow on your desktop.*

桌面端 AI 短剧工作流客户端（Electron）。内置 **Seedance Skill OS** 与 **Grok Imagine** 框架，把立项、风格、剧本 / 分镜与图生视频收进同一套本地工作区。

[![Release](https://img.shields.io/github/v/release/helty2024/ZhuiguangDramaAI?style=flat-square&label=release)](https://github.com/helty2024/ZhuiguangDramaAI/releases/latest)
[![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20arm64-blue?style=flat-square)](https://github.com/helty2024/ZhuiguangDramaAI/releases)
[![Downloads](https://img.shields.io/github/downloads/helty2024/ZhuiguangDramaAI/total?style=flat-square)](https://github.com/helty2024/ZhuiguangDramaAI/releases)

---

## 开发说明（服装资产管线）

应用二进制仍仅通过 Releases 分发。仓库内 `dev/costume-pipeline/` 保存服装资产生成链路的**可维护源码模块与不付费回归测试**（详见该目录 `docs/BUILD.md`），用于防止便携热修在后续发版中丢失。

## 预览

<p align="center">
  <img src="docs/screenshots/01-project-launchpad.png" alt="项目启动台 · 空状态" width="720" />
  <br />
  <em>项目启动台 — 从新建第一个短剧项目开始</em>
</p>

<p align="center">
  <img src="docs/screenshots/02-style-presets.png" alt="设置 · 风格预设" width="720" />
  <br />
  <em>设置 · 风格预设 — 10 种视觉风格一键注入生成提示</em>
</p>

---

## 目录

- [这是什么](#这是什么)
- [当前版本亮点（v2.5.2）](#当前版本亮点v252)
- [下载](#下载)
- [安装](#安装)
- [快速开始](#快速开始)
- [应用内更新](#应用内更新)
- [系统要求](#系统要求)
- [版本历史](#版本历史)
- [常见问题](#常见问题)

---

## 这是什么

**追光影视（ZhuiguangDramaAI）** 是一款本地安装的短剧创作客户端：管理项目工作区、同步技能 / 框架模板，并接入视频与图像工作流（当前正式模板为 **seedance-2.0** 与 **grok-imagine-video-2.1**）。

本仓库公开内容为 **文档说明 + [Releases](https://github.com/helty2024/ZhuiguangDramaAI/releases) 安装包**，**不包含完整应用源码**。日常使用请直接下载发行包，无需自行编译。

### 它适合谁

| 你想… | 建议 |
|------|------|
| 在 Windows 上装当前正式版 | 下最新 [v2.5.2](https://github.com/helty2024/ZhuiguangDramaAI/releases/tag/v2.5.2) |
| 在 Apple Silicon Mac 上安装 | 下 [v2.5.1](https://github.com/helty2024/ZhuiguangDramaAI/releases/tag/v2.5.1)（v2.5.2 未附带新的 Mac 包） |
| 核对安装包是否被篡改 | 用下文给出的 SHA256，或同名 `.sha256` 文件（若该版本有附带） |
| 跟版本说明 / 变更 | 看对应 Release 正文与本页「版本历史」 |

---

## 当前版本亮点（v2.5.2）

当前 GitHub Latest 正式版是 **v2.5.2**（2026-11-10，亚洲/上海），提供 Windows 安装包。本版在 v2.5.1 基线上包含：

- **年龄保真**：明确身份设定（含年龄）不可被模型擅自改写；剧本或用户明确给出的年龄，可用于纠正错误库龄
- **VCE P0**：统一视频路径解析，按真实文件是否存在标记状态，并修正「确认交接」的前置条件与中文提示
- **能力边界（必读）**：VCE P0 **尚未实现自动镜头衔接闭环**。连续性面板用于辅助规划与人工确认；「确认交接」只表示本镜成片存在且已人工确认交接状态，**不等于**下一镜已自动生成，也不等于相邻镜头视觉衔接已经成功
- **音频**：继承 2.5.x 音频资产管理（角色 / 对白参考 / 音效 / BGM，格式为 MP3 / WAV / M4A）。导出是合成后的音频素材包，**不是**完整音视频混流

上一份双端正式安装版是 [v2.5.1](https://github.com/helty2024/ZhuiguangDramaAI/releases/tag/v2.5.1)（Windows Setup + macOS arm64 DMG）。v2.5.2 **没有**新的 Mac 安装包，请不要把旧 Mac 包当成与本 Win 包功能完全对齐。

另有预发布 [v3.0.19-DEV](https://github.com/helty2024/ZhuiguangDramaAI/releases/tag/v3.0.19-DEV)（仅 asar，无安装包），供开发预览，**不是**当前正式安装版。

---

## 下载

**Windows 正式版：[v2.5.2](https://github.com/helty2024/ZhuiguangDramaAI/releases/tag/v2.5.2)** · **macOS 正式版：[v2.5.1](https://github.com/helty2024/ZhuiguangDramaAI/releases/tag/v2.5.1)** · 全部历史包见 [Releases](https://github.com/helty2024/ZhuiguangDramaAI/releases)

### Windows 10 / 11（x64）— v2.5.2

| 文件 | 直链 |
|------|------|
| Setup 安装包 | [ZhuiguangDramaAI-2.5.2-Win10-11-x64-Setup.exe](https://github.com/helty2024/ZhuiguangDramaAI/releases/download/v2.5.2/ZhuiguangDramaAI-2.5.2-Win10-11-x64-Setup.exe) |

```
SHA256 (Setup.exe)
37a5c7a56aea41160b07d0ad9e99cb436e254abe4b4d218ce0b27efefd5ff37e
```

大小：154203748 字节。本版 Release 未另附 `.sha256` 文件，请用上面的哈希本地校验。

### macOS（Apple Silicon / arm64）— v2.5.1

v2.5.2 未发布新的 Mac 包。当前可用的正式 Mac 安装包仍是 v2.5.1：

| 文件 | 直链 |
|------|------|
| **推荐** DMG | [ZhuiguangDramaAI-2.5.1-macOS-arm64.dmg](https://github.com/helty2024/ZhuiguangDramaAI/releases/download/v2.5.1/ZhuiguangDramaAI-2.5.1-macOS-arm64.dmg) |

```
SHA256 (DMG)
651d2e8f4cb5474ba4df7d6848a514fc9faf39add44d14703f178a714a715925
```

> 以上均为 GitHub `releases/download/...` **真直链**（可被浏览器或客户端直接拉取，无需分享页）。

---

## 安装

### Windows（v2.5.2）

1. 关闭正在运行的「追光影视」
2. 运行 `ZhuiguangDramaAI-2.5.2-Win10-11-x64-Setup.exe`（通常需管理员）
3. 默认安装到 `C:\Program Files\ZhuiguangDramaAI`
4. 若旧目录无合法安装标记导致无法覆盖：先在「应用和功能」卸载旧版，再装本版（勿直接手删 Program Files）
5. Setup 与主程序目前 **未做代码签名**。Windows 可能提示「无法验证发布者」，这是未签名包的预期行为，不是安装包损坏。请先核对 SHA，再选择运行，不要关闭 Windows 安全防护

PowerShell 校验示例：

```powershell
Get-FileHash .\ZhuiguangDramaAI-2.5.2-Win10-11-x64-Setup.exe -Algorithm SHA256
```

> 安装包文件名是 2.5.2。包内部分 `package.json` 或安装标记仍可能残留 2.4.0 字样，这是已知的打包标识差异，不以该字样作为实际版本。

### macOS（arm64，v2.5.1）

1. 退出旧版 → 打开 DMG → 将 App 拖到「应用程序」
2. 若 Gatekeeper 拦截：系统设置 → 隐私与安全性 → **仍要打开**
3. 说明：当前包为 **adhoc 签名、未公证**；仅支持 **Apple Silicon**

---

## 快速开始

1. 安装并启动「追光影视」
2. 按客户端引导配置所需 API（具体表单项以应用内为准；**本 README 不代填密钥**）
3. 在「项目启动台」新建短剧项目；升级后客户端会按模板版本同步 skills / frameworks
4. 在「设置 → 风格预设」选用视觉风格；确认工作流为 **seedance-2.0** / **grok-imagine-video-2.1**（若仍看到已移除的旧框架名，多为本地 AppData 残留目录，删除对应 `frameworks` 子目录后刷新即可）

> 视频 / 生图等能力按服务商计费。发布与打包过程**不会**替你代跑扣积分生成。

---

## 应用内更新

自 2.2 起，设置里的更新通道支持 **密码门 → 拉取 GitHub 安装包直链**。

- 回退下载地址形态：`https://github.com/helty2024/ZhuiguangDramaAI/releases/download/<tag>/<file>`
- 仓库现为 **Public**，匿名即可下载 Release 资产
- 门禁密码以本机 `update-config.json` 中的 `update_download_password` 为准（勿把长期 `github_token` 打进公开包）

---

## 系统要求

| 平台 | 要求 |
|------|------|
| Windows | Windows 10 / 11，x64；当前正式安装版为 v2.5.2 |
| macOS | Apple Silicon（arm64）；Intel 未提供本系列官方包；当前正式安装版为 v2.5.1 |
| 网络 | 访问 GitHub Releases（更新 / 首次下载）；以及你配置的模型 / 视频 API |

---

## 版本历史

| Tag | 摘要 |
|-----|------|
| **[v2.5.2](https://github.com/helty2024/ZhuiguangDramaAI/releases/tag/v2.5.2)** | 当前 Latest 正式版；Win Setup；年龄保真、VCE P0（尚未自动镜头衔接闭环） |
| [v2.5.1](https://github.com/helty2024/ZhuiguangDramaAI/releases/tag/v2.5.1) | 上一份双端正式版；Win Setup + macOS arm64 DMG；当前 Mac 请用此包 |
| [v2.5.0](https://github.com/helty2024/ZhuiguangDramaAI/releases/tag/v2.5.0) | 音频资产管理 P0–P2；Win + Mac |
| [v2.4.1](https://github.com/helty2024/ZhuiguangDramaAI/releases/tag/v2.4.1) | 模型配置 / 资产卡 / 小说体 / VCE 仅视频页；Win + Mac |
| [v2.4.0](https://github.com/helty2024/ZhuiguangDramaAI/releases/tag/v2.4.0) | Win Setup；VCE / 小说体提示词等 |
| [v2.3.0](https://github.com/helty2024/ZhuiguangDramaAI/releases/tag/v2.3.0) | Seedance Skill OS v6.7.0 + Higgs 补丁；Win + Mac |
| 更早 | 见 [Releases](https://github.com/helty2024/ZhuiguangDramaAI/releases) |

预发布：[v3.0.19-DEV](https://github.com/helty2024/ZhuiguangDramaAI/releases/tag/v3.0.19-DEV)（仅 asar，不是正式安装版）。

详细变更以各 Release 正文与附件 `RELEASE-NOTES-*.md` 为准。仓库内 [`RELEASE_NOTES.md`](./RELEASE_NOTES.md) 是索引，**请勿当作完整 changelog**。

---

## 常见问题

### 本仓库有完整应用源码吗？

**没有。** 本仓库公开的是 **README / 说明文档**、服装资产管线模块，以及 **Releases 安装包**，不提供完整客户端源码，也无法从本仓自行编译出完整应用。请使用 [Releases](https://github.com/helty2024/ZhuiguangDramaAI/releases) 中的官方安装包。

### 为什么 Windows 是 2.5.2，Mac 还是 2.5.1？

v2.5.2 只发布了 Windows 安装包，没有新的 Mac 包。Mac 请继续使用 v2.5.1，不要把旧 Mac 包理解为与 v2.5.2 Windows 包功能完全一致。

### 下载很慢 / 被墙？

直链依赖 GitHub。可换网络、镜像，或把同一文件放到自有 CDN 后改客户端 `fallback_download_url`。

### Windows 提示无法验证发布者？

本版 Setup 与主程序未做代码签名。核对 SHA 后可以继续运行，不要因此关闭系统安全防护。

### Mac 提示「无法打开，因为无法验证开发者」？

本版未公证。按系统提示在「隐私与安全性」中选择仍要打开，或右键 → 打开。

### 设置里还能看到 grok-imagine-video-1.5？

自 v2.3.0 起模板已移除该框架。若列表仍出现，通常是 `%APPDATA%\ZhuiguangDramaAI\workspace\frameworks\`（或 Mac 对应 Application Support）下的**旧目录残留**，删掉该文件夹后重开设置即可。

### 安装时 Abort / 无法覆盖？

多见于旧目录缺少合法安装标记。请先卸载旧「追光影视」，再装对应平台的当前正式版。

---

**追光影视 · ZhuiguangDramaAI** — Windows 下载 [v2.5.2](https://github.com/helty2024/ZhuiguangDramaAI/releases/tag/v2.5.2) · macOS 下载 [v2.5.1](https://github.com/helty2024/ZhuiguangDramaAI/releases/tag/v2.5.1)
