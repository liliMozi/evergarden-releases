# Evergarden Agent Control (MCP & CLI)

Evergarden exposes a local, opt-in control interface for AI assistants via **MCP (Model Context Protocol)** and the **`evergarden ctl`** CLI.

---

## 1. Enable Agent Control

1. Open Evergarden and click **Let Agent Control** in the top-right titlebar (or via the `…` menu).
2. Turn on **Allow Agent control**.
3. Copy the ready-to-use prompt or MCP configuration block into your AI client (Claude Desktop, Claude Code, Cursor, Antigravity, etc.).

### MCP Server Configuration

**macOS**:
```json
{
  "mcpServers": {
    "evergarden": {
      "command": "/Applications/Evergarden.app/Contents/MacOS/Evergarden",
      "args": ["mcp"]
    }
  }
}
```

**Windows**:
```json
{
  "mcpServers": {
    "evergarden": {
      "command": "%LOCALAPPDATA%\\Evergarden\\Evergarden.exe",
      "args": ["mcp"]
    }
  }
}
```

---

## 2. Built-in Capabilities

- **Stage & Wallpaper Control**: `stages_list`, `stages_apply`, `stages_rotate`, `library_items`, `library_folders`, `library_set_description`.
- **Market Discovery**: `market_sources`, `market_list`, `market_detail`, and two-step confirmed `market_get`.
- **Creator Workflow (Offline-Ready)**: `wallpaper_guide`, `wallpaper_check`, `wallpaper_preview`, `wallpaper_pack`, and two-step `wallpaper_submit`.
- **Agent Skills**: `skills_list` / `skills_read` (plus MCP `skills/list` & `skills/get`) automatically expose both built-in skills and skills shipped by enabled plugins.
- **Signals Bus**: `signals_publish` / `signals_get` allow external Agents and hooks to publish lightweight state updates (such as `agent.state` or `agent.collab`) that desktop pets react to in real time.

---

## 3. Plugin Custom MCP Tools

Enabled plugins can declare custom MCP tools in their signed `plugin.json` (`provides.tools`) and implement `tools.call`. Evergarden exposes them automatically in `tools/list` under the namespaced form:

```text
plugin_<sanitized_plugin_id>__<tool_name>
```

For example, with **Desktop Pets 0.1.8+** enabled:
- `plugin_com_evergarden_pets__list_pets` — list installed pets and their enabled state (read-only).
- `plugin_com_evergarden_pets__command_pet` — wake/hide a pet or trigger `sit`, `walk`, `nap`, `idle`, `happy`, `thinking`, or `say` with an optional speech bubble.

See [PLUGIN-PROTOCOL.md](./PLUGIN-PROTOCOL.md) for the full manifest schema and JSON-RPC specification.

---

## 4. CLI Automation (`evergarden ctl`)

Install the CLI launcher from **Let Agent Control** (or run `Evergarden cli install`), then automate wallpaper changes in shell scripts or scheduled jobs:

```bash
evergarden ctl stages ls
evergarden ctl library items
evergarden ctl signals pub agent.state thinking --label "Building..." --ttl 30
```
