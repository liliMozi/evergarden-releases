# Desktop Pets & Agent Hooks Guide / 桌宠制作与 Agent 联动指南

# Evergarden Desktop Pet Creator Skill

Use this skill whenever the user asks you to create a new custom desktop pet character for Evergarden, package a pixel-art sprite sheet into a pet pack, or wire an external Agent/Adapter to react to desktop pet clicks, drags, and positions.

## 1. Pet Pack Directory Format

Custom pets live inside the Desktop Pets plugin's persistent data directory:

- **macOS**: `~/Library/Application Support/Evergarden/plugins/data/com.evergarden.pets/pets/<pet-id>/`
- **Windows**: `%APPDATA%\Evergarden\plugins\data\com.evergarden.pets\pets\<pet-id>\`

`<pet-id>` must match `^[a-z0-9][a-z0-9_-]{0,47}$` (e.g. `black-cat`, `shiba-inu`, `cyber-fox`).

Each pet folder contains:

```text
<pet-id>/
  pet.json          # Required: metadata, sprite grid geometry, state animations, optional settings & custom actions
  sprites.png       # Required (unless per-state PNGs are used): transparent RGBA PNG sprite sheet
  icon.png          # Optional: custom square avatar icon for the pet list (auto-generated from idle frame 0 if omitted)
```

### `pet.json` Schema

```json
{
  "format": 1,
  "id": "black-cat",
  "name": {
    "en": "Pixel Black Cat",
    "zh-Hans": "像素黑猫"
  },
  "author": "Your Name",
  "version": "1.0.0",
  "style": "pixel",
  "sheet": "sprites.png",
  "cols": 4,
  "rows": 4,
  "frameWidth": 72,
  "frameHeight": 72,
  "displayScale": 2,
  "anchorX": 36,
  "anchorY": 68,
  "states": {
    "idle":     { "frames": [0], "fps": 0 },
    "walk":     { "frames": [2, 3, 4, 5], "fps": 5.0 },
    "sit":      { "frames": [7, 7, 7, 6], "fps": 0.6 },
    "nap":      { "frames": [8, 9], "fps": 0.6 },
    "carried":  { "frames": [10], "fps": 1.0 },
    "fall":     { "frames": [11], "fps": 1.0 },
    "thinking": { "frames": [12, 13], "fps": 1.2 },
    "happy":    { "frames": [14, 15], "fps": 3.0 },
    "stretch":  { "frames": [16, 17], "fps": 1.5, "ambient": true, "ambientWeight": 1.0, "durationSeconds": 4.5 },
    "sip-tea":  { "frames": [18, 19], "fps": 1.2, "ambient": true, "seated": true, "durationSeconds": 6.0 }
  },
  "settings": [
    { "key": "greeting", "title": "Greeting text", "type": "string", "default": "Meow~" }
  ],
  "actions": [
    {
      "id": "greet",
      "title": { "en": "Say Hi", "zh-Hans": "打招呼" },
      "state": "happy",
      "bubble": { "en": "Meow!", "zh-Hans": "喵~" },
      "ttlSeconds": 6
    }
  ]
}
```

Every pet automatically receives built-in `scale` and `dockWindows` settings in its detail page; any extra `settings` and `actions` you declare in `pet.json` appear automatically in that pet's dedicated settings subpage (and custom `actions` also appear in that pet's right-click menu on the desktop). Multiple pets can be enabled and run concurrently (up to 8 at once).

### Declarative Sub-Plugin Capabilities (`aliases`, `tags`, `interactions`)

Each pet pack is a self-contained sub-plugin ("plugin of plugins"). The Desktop Pets engine contains **zero hardcoded character or Agent names** — instead, your `pet.json` can declare:

- `"aliases"`: up to 16 lowercase aliases (e.g. `["claude", "claude-code", "ext-claude-code"]`) so `agent.collab` / ACP signals match your pet automatically.
- `"tags"`: up to 16 lowercase tags (e.g. `["ai-girl", "coding-agent"]`) used by other pets' interaction rules.
- `"interactions"`: up to 32 pure-data declarative rules (max 8 steps each, no arbitrary code execution):
  - Triggers (`on`): `"encounter"` (same-surface proximity), `"peer_landed"` (another pet dropped nearby), `"collab_call"`, `"collab_done"`, `"collab_error"`, or `"signal"` (any custom signal topic such as `"weather.*"`).
  - Filters: `target` (ID or alias), `targetTag`, `targetState`, `selfState`, `role` (`"caller"` | `"callee"`), `protocol` (e.g. `"acp"`), `topic`, `signalState`, `maxDistance`, `weight`, `cooldown` (≥ 2s).
  - Step primitives (`steps`): `actor` (`"self"` | `"peer"`), `delay` (`0..10`s), `state`, `face` (`"peer"` | `"away"` | `"left"` | `"right"` | `"keep"`), `bubble` (supports `{label}` and language-agnostic pixel emotes `:heart:`, `:note:`, `:wave:`, `:bolt:`, `:link:`, `:!:`, `:?:`, `:...:`, `:z:`), `duration` (`0.2..30`s), `applySignal`.

Limits enforced by the loader:
- `sprites.png` (or each per-state PNG): max 8 MiB, max 2048×2048 px.
- `frameWidth` / `frameHeight`: 16..512 px (native `288×288` coarse pixel art with `displayScale: 0.5` is supported alongside `72×72` with `displayScale: 2.0`); `displayScale`: 0.25..4.0.
- All file paths must stay inside the pet directory (no `..` or absolute paths).
- **Only `idle` is mandatory**; missing optional states fall back cleanly to `idle`.
- **Custom daily idle actions**: you can add arbitrary custom state names matching `^[a-z0-9][a-z0-9_-]{0,47}$` in `"states"` with optional `"ambient": true` (or `"ambientWeight": 0..10`), `"durationSeconds"` (`0.5..60`s), and `"seated": true` (for seated animations on window ledges or the floor stool). Custom states play randomly during normal idle cycles and return smoothly to `idle`/`sit`, and can also be triggered directly via `command_pet`, `pet.command` (`pose`), `agent.state`, `actions[]`, and `interactions[]`.

## 2. Generating Crisp Japanese Anime Pixel-Art Sprites

1. **Generate on a solid flat chroma-key background (`#FF00FF`)** — never ask an image model for a "transparent background" (models paint fake gray/white checkerboards).
2. **Use a 2-sheet 4×2 grid workflow** for 100% character consistency:
   - Sheet 1 (4×2): `idle_0`, `idle_1`, `walk_0`, `walk_1`, `sit_0`, `nap_0`, `carried`, `happy_0`.
   - Sheet 2 (4×2, referencing Sheet 1): `walk_2`, `walk_3`, `sit_1`, `nap_1`, `fall`, `thinking_0`, `thinking_1`, `happy_1`.
   - Specify: authentic 16-bit/32-bit Japanese anime chibi pixel art, crisp dark outlines, clean cel shading, 2-head-tall chibi proportions, facing RIGHT, evenly spaced with generous `#FF00FF` margins, no text/grid lines/ground shadows.
3. **Clean & pixel-snap**:
   - Split into 4×2 cells.
   - 4-connected BFS flood-fill from cell borders to remove `#FF00FF` (plus 1px magenta dehalo along the alpha boundary).
   - Tight-crop each sprite, downsample to native **`72×72`** px with bottom-center foot anchor `(36, 68)`, and threshold alpha cleanly (`alpha >= 128 ? 255 : 0`) so edges are razor-sharp with zero blurry fringe.
   - Pack all 16 frames into a 4×4 (`288×288`) lossless RGBA PNG (`sprites.png`).
4. **Always inspect the final contact sheet visually** before installing.

## 3. Installing, Validating & Switching Pets

1. Copy `<pet-id>/` into the plugin's `pets/` directory above.
2. Validate locally (optional CLI check using the installed plugin binary):
   ```sh
   pets-darwin-arm64 --validate-pet /path/to/<pet-id>
   ```
3. Hot-reload & enable without restarting Evergarden:
   - In Evergarden: **Plugins → Desktop Pets → Details → Reload Pets**, then toggle your new pet ON in the pet list (multiple pets can run at the same time) and click **Settings** to adjust its per-pet options or run its custom actions.
   - Or via Evergarden's Control Socket / MCP (`signals.publish`):
     ```json
     {"topic": "pet.command", "state": "reload_pets", "ttlSeconds": 10}
     ```
     followed by:
     ```json
     {"topic": "pet.command", "state": "enable_pet", "ttlSeconds": 10, "data": {"petId": "black-cat"}}
     ```

## 4. Bidirectional Agent / Adapter Integration

Evergarden's Desktop Pets plugin uses Evergarden's built-in **Control Socket (`control.sock`) / `evergarden ctl` / `evergarden mcp` Signal Bus** — no extra ports or daemons required.

### Reading Live Pet State (`signals.get` on `pet.state`)
Query `signals.get` with `{"topic": "pet.state"}` to read:
- `state`: current pose (`idle`, `walk`, `sit`, `nap`, `carried`, `fall`, `thinking`, `happy`)
- `data.petId`, `data.petName`, `data.availablePets`
- `data.x`, `data.y`, `data.facing` (`"left"` / `"right"`)
- `data.docked` (`"floor"` / `"window"` / `"none"`), `data.dockedWindowId`
- `data.scale`, `data.workArea`, `data.activePets` (array of all currently running pets)

### Receiving Real-Time Click / Drag / Menu Events (`events.subscribe` + `pet.event`)
1. Subscribe to Evergarden's control event stream (`evergarden ctl events` or `events.subscribe` on `control.sock`).
2. Whenever the user clicks (`tap`), double-clicks (`double_tap`), picks up (`drag_start`), drops (`drag_end`), or picks a context-menu action (`context_action`) on the pet, Evergarden pushes:
   ```json
   {"kind": "signals.changed", "source": "plugin:com.evergarden.pets", "item": "pet.event", "seq": 42}
   ```
3. Call `signals.get` with `{"topic": "pet.event"}` to read the structured payload (`event`, `eventSeq`, `petId`, `petName`, `petState`, `x`, `y`, `docked`, `dockedWindowId`) and forward context into your Agent!

### Driving the Pet from an Agent (`signals.publish`)
- **Status / Expression (`agent.state`)**:
  `{"topic": "agent.state", "state": "thinking", "label": "Running tests...", "ttlSeconds": 30}`
  Supported states: `thinking`, `working`, `happy`, `done`, `error`, `idle`.
- **Direct Pet Commands (`pet.command`)**:
  - Speak: `{"topic": "pet.command", "state": "say", "label": "Build passed!", "ttlSeconds": 8}`
  - Pose: `{"topic": "pet.command", "state": "pose", "ttlSeconds": 10, "data": {"pose": "sit"}}`
  - Move: `{"topic": "pet.command", "state": "move", "ttlSeconds": 10, "data": {"x": 800, "y": 420}}`
  - Enable / disable pet: `{"topic": "pet.command", "state": "enable_pet", "ttlSeconds": 10, "data": {"petId": "black-cat"}}` / `"disable_pet"`
  - Run custom pet action: `{"topic": "pet.command", "state": "run_action", "ttlSeconds": 10, "data": {"petId": "black-cat", "actionId": "greet"}}`
  - Reload custom pets: `{"topic": "pet.command", "state": "reload_pets", "ttlSeconds": 10}`

---

# Evergarden Desktop Pet · Zero-Interference Agent Hooks

Use this skill whenever the user wants their AI Agent (Claude Code, Gemini CLI, Codex, Cursor, or any CLI/IDE Agent) to drive an Evergarden desktop pet automatically as it thinks, runs tools, finishes, or hits an error — **with zero impact on the Agent's thinking, latency, token usage, or reliability**.

## 1. Three Non-Interference Guarantees (Mandatory)

Never instruct the LLM to call `signals_publish` inside its reasoning loop just to animate the pet — that wastes tokens and extra turns. Instead, wire **host/client lifecycle hooks** following these three strict rules:

1. **Zero blocking (async / detached)**:
   - On clients that support async hooks (such as Claude Code), set `"async": true` and a short `"timeout": 2`.
   - On all other shell hooks, detach into a background subshell (`( ... >/dev/null 2>&1 & )`) on macOS/Linux, or `Start-Process -WindowStyle Hidden` on Windows, so the hook returns immediately.
2. **Zero context pollution (silent)**:
   - Always redirect both `stdout` and `stderr` to `/dev/null` (`>/dev/null 2>&1`). No hook output should ever enter the model's context window.
3. **Zero failure propagation (fail-silent)**:
   - Always guard with `command -v evergarden >/dev/null 2>&1` and end with `|| true` / `exit 0`. If Evergarden is closed, Agent control is disabled, or `evergarden` is not installed yet, the hook silently does nothing and **never** blocks or aborts the Agent.

## 2. Signal Topics & Supported States

- **Broadcast to all active pets**: `--topic agent.state`
- **Target one specific pet (recommended when multiple pets are active)**:
  - Preferred (zero contention between concurrent Agents): `--topic agent.state.<petId>`
    - Examples: `agent.state.claude-girl`, `agent.state.gpt-girl`, `agent.state.gemini-girl`, `agent.state.whale-girl`
  - Alternative: `--topic agent.state --data '{"petId":"claude-girl"}'`
- **States & recommended TTLs** (TTL guarantees the pet returns to normal even if a session terminates abruptly):
  - `thinking` — `--ttl-seconds 45` (Agent started reasoning / prompt submitted)
  - `working` — `--ttl-seconds 45` (Agent is executing a tool / editing / running commands)
  - `writing` — `--ttl-seconds 45` (Agent is writing code, editing files, or running commands at the study desk)
  - `rummaging` — `--ttl-seconds 45` (Agent is searching, reading files, or looking up information at the study desk)
  - `happy` or `done` — `--ttl-seconds 8` (Agent finished its turn)
  - `error` — `--ttl-seconds 10` (A tool failed or needs attention)
  - `idle` — `--ttl-seconds 5` (Explicitly return to resting/wandering)

## 3. Ready-to-Use Hook Configurations

### 0. Hana / 小花 (Built-In Zero-Config — No Hook Setup Needed)

Hana (小花) connects to Evergarden Desktop Pets automatically whenever both apps are open on macOS or Windows:

- **Zero configuration**: Works out of the box with no hook files, `PATH` setup, or manual toggle required.
- **Zero interference**: Runs passively on the host side (`0` extra tokens, `0` extra tool calls, `0` subprocess spawns, and zero background overhead when Evergarden is closed).
- **Automatic companion reactions**:
  - On connect, Hana waves hello (`:wave:`) and automatically wakes onto your desktop unless you manually turned her off.
  - Mirrors thinking (`...`), rummaging through books at a warm wooden study desk (`:search:`), writing at the study desk (`:pen:`), multi-agent collaboration greetings, error alerts (`:!:`), and completion (`:heart:`).
- **Do NOT** add shell hooks or instruct Hana's model to call signal commands manually.

### A. Claude Code (`~/.claude/settings.json`)

Use `"async": true` so Claude Code never waits for the hook, and redirect all output to `/dev/null` with `|| true`:

```json
{
  "hooks": {
    "UserPromptSubmit": [
      {
        "hooks": [
          {
            "type": "command",
            "async": true,
            "timeout": 2,
            "command": "command -v evergarden >/dev/null 2>&1 && evergarden ctl signals publish --topic agent.state.claude-girl --state thinking --ttl-seconds 45 >/dev/null 2>&1 || true"
          }
        ]
      }
    ],
    "PreToolUse": [
      {
        "hooks": [
          {
            "type": "command",
            "async": true,
            "timeout": 2,
            "command": "command -v evergarden >/dev/null 2>&1 && evergarden ctl signals publish --topic agent.state.claude-girl --state working --ttl-seconds 45 >/dev/null 2>&1 || true"
          }
        ]
      }
    ],
    "PostToolUseFailure": [
      {
        "hooks": [
          {
            "type": "command",
            "async": true,
            "timeout": 2,
            "command": "command -v evergarden >/dev/null 2>&1 && evergarden ctl signals publish --topic agent.state.claude-girl --state error --ttl-seconds 10 >/dev/null 2>&1 || true"
          }
        ]
      }
    ],
    "Stop": [
      {
        "hooks": [
          {
            "type": "command",
            "async": true,
            "timeout": 2,
            "command": "command -v evergarden >/dev/null 2>&1 && evergarden ctl signals publish --topic agent.state.claude-girl --state happy --ttl-seconds 8 >/dev/null 2>&1 || true"
          }
        ]
      }
    ]
  }
}
```

> Tip: If the user only has one pet enabled (e.g. `whale-girl`), replace `agent.state.claude-girl` with `agent.state`.

### B. Gemini CLI (`~/.gemini/settings.json`)

Detach into a silent background subshell so Gemini CLI returns in <1ms with empty stdout:

```json
{
  "hooks": {
    "BeforeAgent": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "(command -v evergarden >/dev/null 2>&1 && evergarden ctl signals publish --topic agent.state.gemini-girl --state thinking --ttl-seconds 45 >/dev/null 2>&1 &); true"
          }
        ]
      }
    ],
    "BeforeTool": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "(command -v evergarden >/dev/null 2>&1 && evergarden ctl signals publish --topic agent.state.gemini-girl --state working --ttl-seconds 45 >/dev/null 2>&1 &); true"
          }
        ]
      }
    ],
    "AfterAgent": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "(command -v evergarden >/dev/null 2>&1 && evergarden ctl signals publish --topic agent.state.gemini-girl --state happy --ttl-seconds 8 >/dev/null 2>&1 &); true"
          }
        ]
      }
    ]
  }
}
```

### C. Codex / Cursor / Generic Shell Helper

Create a tiny fail-silent helper `~/.local/bin/eg-pet-signal` (`chmod +x`):

```sh
#!/bin/sh
# Usage: eg-pet-signal <topic> <state> [ttlSeconds] [label]
topic="${1:-agent.state}"
state="${2:-thinking}"
ttl="${3:-45}"
label="${4:-}"
if command -v evergarden >/dev/null 2>&1; then
  if [ -n "$label" ]; then
    (evergarden ctl signals publish --topic "$topic" --state "$state" --ttl-seconds "$ttl" --label "$label" >/dev/null 2>&1 &)
  else
    (evergarden ctl signals publish --topic "$topic" --state "$state" --ttl-seconds "$ttl" >/dev/null 2>&1 &)
  fi
fi
exit 0
```

## 4. ACP & Multi-Agent Collaboration (`agent.collab`)

When one Agent delegates work to another Agent (for example, Hana calling `claude-code`, `codex`, or `antigravity` via **ACP**), publish a lightweight `agent.collab` signal. The Desktop Pets engine matches `from` and `to` strictly against each installed pet's `aliases` declared in `pet.json` and runs both pets' `collab_call` / `collab_done` / `collab_error` interaction scripts:

```sh
# 1. Caller delegates a turn via ACP (zero-blocking)
(evergarden ctl signals publish \
  --topic agent.collab \
  --state call \
  --ttl-seconds 30 \
  --data '{"from":"hana","to":"claude-code","protocol":"acp","label":"ACP"}' >/dev/null 2>&1 &)

# 2. Callee finishes and hands back
(evergarden ctl signals publish \
  --topic agent.collab \
  --state done \
  --ttl-seconds 10 \
  --data '{"from":"hana","to":"claude-code","protocol":"acp"}' >/dev/null 2>&1 &)
```

### Zero-Blocking TypeScript Bridge for ACP Hosts

```ts
import { spawn } from "node:child_process";

export function emitEvergardenCollab(
  from: string,
  to: string,
  state: "call" | "done" | "error",
  label = "ACP",
): void {
  try {
    const child = spawn(
      "evergarden",
      [
        "ctl", "signals", "publish",
        "--topic", "agent.collab",
        "--state", state,
        "--ttl-seconds", state === "call" ? "30" : "10",
        "--data", JSON.stringify({ from, to, protocol: "acp", label }),
      ],
      { stdio: "ignore", detached: true },
    );
    child.on("error", () => {});
    child.unref();
  } catch {
    // Fail-silent: never affect ACP execution.
  }
}
```

On Windows (PowerShell non-blocking, hidden window):

```powershell
if (Get-Command evergarden -ErrorAction SilentlyContinue) {
  Start-Process -WindowStyle Hidden -FilePath "evergarden" -ArgumentList @("ctl","signals","publish","--topic","agent.state.gpt-girl","--state","thinking","--ttl-seconds","45") | Out-Null
}
```

## 4. Quick Verification

After installing hooks, verify the control path once (outside the hook):

```sh
evergarden ctl signals publish --topic agent.state --state thinking --label "Connected!" --ttl-seconds 8
evergarden ctl signals get --topic agent.state
```

If `evergarden` is not yet on `PATH`, the user can install the launcher in one click from Evergarden's top-right menu → **Let an Agent control** (`让 Agent 控制`).
