# Evergarden

**Evergarden** is a lightweight, native live wallpaper and desktop companion app for **macOS (Apple Silicon)** and **Windows (x64)** — built with warm paper aesthetics, native GPU rendering, sandboxed plugins, and first-class AI Agent control.

**Evergarden** 是一款轻量、原生的动态桌面壁纸与桌宠应用，支持 **macOS (Apple Silicon)** 与 **Windows (x64)**：采用温润纸感界面、原生 GPU 渲染、沙箱化插件扩展，并原生支持 AI Agent 联动控制。

---

## Download / 下载安装

- **GitHub Releases**: [Latest Release](https://github.com/liliMozi/evergarden-releases/releases/latest)
- **Official Website / 官网下载**: [evergarden.day/download](https://evergarden.day/download)
- **Changelog / 更新日志**: [CHANGELOG.md](./CHANGELOG.md)

### System Requirements / 系统要求

| Platform | Requirements |
| --- | --- |
| **macOS** | Apple Silicon (M1 or newer), macOS 13.0+ (signed & notarized `.dmg`) |
| **Windows** | Windows 10 / 11 (x64), Direct3D 11 / WebView2 runtime |

---

## Highlights / 核心特性

- **Native Performance / 原生低占用**: Pure native Metal (macOS) and Direct3D 11 (Windows) wallpaper rendering with automatic occlusion, sleep, and battery power-saving.
- **Desktop Pets / 原生桌宠**: Built-in pure-native desktop companions (Whale Girl, Claude, Gemini, GPT, and Hana) that perch on window tops, interact with each other, and react to your AI coding sessions.
- **Agent-Native Control / AI Agent 联动**: Built-in MCP server (`evergarden mcp`) and CLI (`evergarden ctl`) so your AI assistant can switch wallpapers by mood or weather, browse the market, create wallpaper packs, and invoke custom tools contributed by enabled plugins.
- **Sandboxed Plugins / 沙箱插件**: Signed `.egplugin` packages running in isolated OS sandboxes with explicit folder, network, and overlay permissions.

---

## Creator & Developer Guides / 创作者与开发者文档

| Guide | Description |
| --- | --- |
| [Wallpaper Creator Guide](./docs/WALLPAPER-GUIDE.md) | Create static, video, interactive scene, and web wallpapers (`pack.json`, properties, preview, packaging). |
| [Plugin Protocol](./docs/PLUGIN-PROTOCOL.md) | Build signed Evergarden plugins: sources, overlays, signals, Agent Skills, and custom MCP tools (`provides.tools` / `tools.call`). |
| [Desktop Pets & Agent Hooks](./docs/DESKTOP-PETS-AND-HOOKS.md) | Author pixel-art companion packs (`pet.json`), declarative peer interactions, and zero-overhead Agent lifecycle hooks. |
| [Agent Control (MCP & CLI)](./docs/AGENT-CONTROL.md) | Connect Evergarden to Claude, Cursor, Antigravity, or any MCP client, and automate via `evergarden ctl`. |

---

## Feedback & Support / 反馈与支持

- Report bugs, request features, or share Wallpaper Engine compatibility notes via [GitHub Issues](https://github.com/liliMozi/evergarden-releases/issues/new/choose).
- Support email / 联系邮箱: `support@evergarden.day`
- Community plugins are for personal study and exchange only. If you believe any community content infringes your rights, please contact `support@evergarden.day`.
