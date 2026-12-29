<div align="center">
  <img src="public/icons/icon-512.png" width="128" height="128" alt="PaperPhoneLite" style="border-radius: 24px;" />
  <h1>PaperPhoneLite Desktop</h1>
  <p><strong>端对端加密即时通讯 Windows 桌面客户端</strong></p>

  <p>
    <img src="https://img.shields.io/badge/Platform-Windows-0078D6?style=flat-square&logo=windows" alt="Platform" />
    <img src="https://img.shields.io/badge/Version-3.2.0-green?style=flat-square" alt="Version" />
    <img src="https://img.shields.io/badge/Electron-36-47848F?style=flat-square&logo=electron" alt="Electron" />
    <img src="https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react" alt="React" />
    <img src="https://img.shields.io/badge/TypeScript-5.7-3178C6?style=flat-square&logo=typescript" alt="TypeScript" />
    <img src="https://img.shields.io/badge/Vite-6-646CFF?style=flat-square&logo=vite" alt="Vite" />
    <img src="https://img.shields.io/badge/License-AGPL--3.0-blue?style=flat-square" alt="License" />
  </p>
</div>

---

## 3.2.0 更新与兼容性（2026-12-30）

本版同步 PaperPhoneLite 共享前端 3.2.0（`9779241`）。请将服务端和群成员的客户端一起升级到 3.2.0。

- 群聊图片、视频、语音和文档在上传前加密，每件最多 64 MiB。此项保护仅适用于新版发送的群附件，私聊附件、头像和旧文件除外。
- 群发送密钥改为发消息时按需发布。重连后复用已缓存的媒体，最后一个查看者离开时取消下载。
- 管理员重置身份密钥后，所有设备会话失效。请在选定设备上重新登录，并与好友重新核对安全号码。旧消息可能无法解密。
- 文本外观锁定后，在个人信息 → 消息隐私中手动解锁。个人信息页底部直接读取应用版本。
- Lite 使用单个 Tor 服务端，保留语音消息，无朋友圈、时间线、跨服和音视频通话。

开发环境要求 Node.js 22+ 和 npm。在本 Windows 仓库执行 `npm ci`、`npm run typecheck`、`npm run test:security`、`npm run test:i18n`、`npm run build`。原生开发使用 `npm run dev:electron`；仅浏览器预览无法访问 Windows 系统安全存储。`npm run build:win` 将 Windows x64 安装包和便携版输出至 `release/3.2.0/`。

验证范围：自动测试使用网络和存储适配器；真实服务互通、Windows 安全存储、Tor 运行及 Windows 安装包仍需单独验证。参见[测试说明](tests/README.md)。

## 📖 简介

PaperPhoneLite Desktop 是 [PaperPhoneLite](https://github.com/619dev/PaperPhoneLite) 的 Windows 桌面客户端版本，基于 Electron 构建。它将原项目的 React 前端封装为原生桌面应用，提供完整的即时通讯功能，并内置网络代理支持。

## ✨ 功能特性

### 更新日志

完整版本更新记录已迁移至 [changelog.md](changelog.md)。

---

### 💬 即时通讯
- 私聊 & 群聊，支持文字、图片、视频、文件、语音消息
- 联系人管理、扫码添加好友
- Lite 版不包含私聊/群聊音视频通话、朋友圈、时间线及“发现”页面

### 🔐 端对端加密
- **E2EE（端对端加密）**：所有消息在发送前加密，服务器无法读取
- **消息认证**：使用 Ed25519 签名绑定发送者、接收者、消息类型及密文；当前实现不提供 Double Ratchet。
- **实际发送路径**：X25519 + XSalsa20-Poly1305 + Ed25519，签名发送不启用 ML-KEM。
- **加密库**：libsodium (X25519, XSalsa20-Poly1305, Ed25519)

### 🌐 Tor 网络
- 内嵌 Windows x64 Tor/WebTunnel
- 自动启动 Tor，完成 bootstrap 后允许登录
- Electron 的 HTTP 与 WebSocket 通过本地 Tor SOCKS 连接
- 个人信息页已移除代理入口和子页面，网络由内嵌 Tor 自动管理

### 🖥️ 桌面特性
- Windows x64（NSIS 安装包 + 便携版）
- Telegram 风格桌面横屏布局（左侧边栏 + 右侧主面板）
- 侧边栏宽度可拖拽调整（280px–480px）
- 窗口位置 & 大小记忆
- 外部链接自动在系统浏览器中打开
- 暗色模式支持

## 🔐 额外加密文本外观：工作原理与安全边界

文本外观功能在端到端加密（E2EE）之前，为新私聊消息增加一层密码加密。私聊仍由 X25519 密钥协商、XSalsa20-Poly1305 加密和 Ed25519 消息签名保护；群聊仍使用 Sender Key 协议。身份私钥和群聊 Sender Key 继续由 Windows 系统安全存储保护。

启用后，每条消息按以下顺序处理：

1. 发送方先用私聊双方约定的额外密码处理消息正文。密码通过 PBKDF2-SHA-256（210,000 次迭代及随机盐）派生 AES-256-GCM 密钥；每条消息使用独立随机 IV，并通过认证标签校验完整性。
2. 额外加密后的完整数据帧（版本、盐、IV 和密文）再转换成所选的 8 种文本外观之一。这不是单纯替换字符的装饰效果，外观字符实际承载的是额外加密密文。
3. 客户端再对文本外观密文进行私聊端到端加密。服务器接收最终密文和投递所需的元数据。
4. 接收端执行相反流程：先解开私聊端到端加密层，再还原文本外观数据，并用额外密码解密出正文。

额外密码不会上传、自动同步或由服务器分发。私聊双方必须设置相同密码；使用额外加密的历史群消息仍需原密码。文本外观不需要一致：每条消息都会携带自己的外观类型标记，接收端会自动识别并还原发送方选择的外观。例如一方发送“与佛论禅”、另一方发送“韩文”，只要额外密码相同，双方都能正常解密；每个人的外观设置只决定自己发出的密文样式。密码缺失、仍处于锁定状态或密码不一致时，消息依然能够正常发送、接收并完成原有 E2EE 解密，但应用只能显示文本外观密文，无法显示原文。

应用不会持久保存额外密码：解锁后密码只保留在当前运行内存中，本地仅保存随机盐和用于验证密码是否正确的 AES-GCM 验证数据。用户可以立即锁定，也可在应用离开前台 5、15、30 或 60 分钟后自动锁定。此额外层用于在原有 E2EE 之外增加一个独立的共享秘密；它不能替代强密码、设备锁、系统安全存储，也不能在设备已被完全控制且密码仍驻留内存时提供绝对保护。

## 📦 安装

### 从 Release 下载

已发布版本见 [Releases](../../releases)。下表为本地打包 3.2.0 时的预期文件名：

| 文件 | 说明 |
|------|------|
| `PaperPhoneLite-3.2.0-Windows-Setup.exe` | 推荐：NSIS 安装包 |
| `PaperPhoneLite-3.2.0-Windows-Portable.exe` | 免安装便携版 |

3.2.0 打包面向 Windows x64，提供 NSIS 安装包与免安装便携版。

## 🧅 内嵌 Tor 与 WebTunnel

Windows 客户端内嵌 Tor Project 官方 Tor 与 lyrebird 运行时，3.2.0 打包 Windows x64 运行时。应用启动后自动建立 Tor 线路并将 Electron 网络会话切换到本地 SOCKS5；直连 20 秒仍未完成 bootstrap 时，会自动从 Tor Project Moat 获取并校验 WebTunnel bridge，缓存有效 bridge 后重启 Tor。登录按钮只会在 Tor 完成 100% bootstrap 后启用，不会把 `.onion` 请求回退到明网。

WebTunnel 获取失败时会尝试上次成功缓存的 bridge；用户也可在登录页查看实时状态并手动重试。

### 从源码构建

#### 环境要求

- Node.js >= 22
- npm >= 9
- Windows 系统

#### 步骤

```bash
# 使用本 Windows 仓库；公共上游前端不包含 Electron 打包配置
cd /path/to/ppl-win

# 安装依赖
npm ci

# 开发模式（Vite 热重载 + Electron）
npm run dev:electron

# 构建生产版本
npm run build

# 打包 Windows 安装包
npm run build:win
```

## 🔧 网络使用

启动应用后等待 Tor bootstrap 达到 100%。直连超过 20 秒时尝试通过 Moat 获取已校验的 WebTunnel bridge，失败时使用有效缓存；登录页提供重试。Windows 个人信息页与 iOS 一致，已移除代理入口和子页面。

## 🏗️ 技术架构

```
┌─────────────────────────────────────────┐
│            Electron Main Process         │
│  ┌─────────┐  ┌──────────┐  ┌────────┐ │
│  │  Proxy  │  │  Window  │  │  IPC   │ │
│  │ Manager │  │ Manager  │  │Handler │ │
│  └─────────┘  └──────────┘  └────────┘ │
│       ↕ session.setProxy()    ↕ IPC     │
├─────────────────────────────────────────┤
│          Preload (contextBridge)         │
├─────────────────────────────────────────┤
│          Renderer (React 19 + Vite)      │
│       ┌──────┐       ┌──────────┐       │
│       │Login │       │  Chats   │       │
│       └──────┘       └──────────┘       │
│  ┌─────────────────────────────────┐   │
│  │  Crypto (libsodium signatures)     │   │
│  │  Signed private/group E2EE          │   │
│  └─────────────────────────────────┘   │
└─────────────────────────────────────────┘
```

### 技术栈

| 层级 | 技术 |
|------|------|
| 桌面框架 | Electron 36 |
| 前端框架 | React 19 + TypeScript 5.7 |
| 构建工具 | Vite 6 |
| 状态管理 | Zustand 5 |
| 加密 | libsodium-wrappers-sumo + crystals-kyber-js |
| 打包 | electron-builder |
| 持久化 | electron-store |

## 📁 项目结构

```
├── electron/
│   ├── main.ts          # 主进程：窗口、代理、IPC
│   └── preload.ts       # 预加载：安全 API 桥接
├── src/
│   ├── api/             # HTTP、WebSocket、代理桥接
│   ├── components/      # UI 组件
│   ├── crypto/          # E2EE 加密模块
│   ├── hooks/           # 自定义 Hooks
│   ├── i18n/            # 国际化
│   ├── pages/           # 页面组件
│   ├── store/           # Zustand 状态管理
│   ├── utils/           # 工具函数
│   ├── App.tsx          # React 根组件
│   ├── electron.d.ts    # Electron API 类型声明
│   ├── index.css        # 全局样式
│   ├── main.tsx         # React 入口
│   └── vite-env.d.ts    # Vite 类型声明
├── build/               # 应用图标资源
├── electron-builder.yml # 打包配置
├── tsconfig.electron.json # Electron TypeScript 配置
├── vite.config.ts       # Vite 构建配置
└── package.json         # 项目配置
```

## 📄 许可证

本项目基于 [PaperPhoneLite](https://github.com/619dev/PaperPhoneLite) 开发，采用 [AGPL-3.0](LICENSE) 许可证发布。
