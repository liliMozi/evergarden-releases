# Evergarden plugin protocol (version 1)

For people who write plugins, in any language. This document is the author-facing reference for Evergarden's plugin package format, sandbox permissions, and JSON-RPC wire protocol.

A plugin is a native executable. The app starts it, talks to it over stdin and stdout, and runs it in a macOS sandbox that allows only
what the plugin declared in `plugin.json` and the user confirmed at install time. A plugin adds things to Evergarden through four extension points:
sources (a tab of wallpapers), market sources, settings, and commands. It cannot put its own HTML, scripts or windows anywhere, and it cannot touch rendering.

## 1. The package

A `.egplugin` is a zip file:

```
foo.egplugin
├── plugin.json          manifest
├── META/files.json      path, size and sha256 of every other file except META/files.sig
├── META/files.sig       Ed25519 signature (base64) of the raw bytes of META/files.json
├── bin/...              native executables
└── ...                  icon, license text, whatever the plugin needs
```

The Evergarden plugin packaging CLI does the work: `keygen` makes your key, `pack` signs and builds the archive and runs exactly the checks the app runs on install, `verify` checks a package and shows what the install dialog will say.

Rules (a package that breaks one is refused as a whole):

- Every path segment is made of ASCII letters, digits, `.`, `_` and `-`. No symbolic links, absolute paths, `..`, encrypted entries, or two paths that differ only in case.
- At most 256 MiB packed, 1 GiB unpacked, 2048 files, 512 MiB per file, compression ratio at most 100 per entry. `plugin.json` at most 64 KiB, `META/files.json` at most 1 MiB.
- There is no unsigned plugin. The signature proves the content was not changed and that it comes from the same key as the previous version; it does not prove who you are.
  The first install pins your key to the plugin `id`. A later package with the same `id` and another key makes the app show "the author identifier changed" and ask the user; if the user agrees, the folder and program grants of the plugin are revoked.
- Files are unpacked with mode 0644, except the files named in `entry`, which get 0755. The app does not add `com.apple.quarantine`.
- The entry must be a native executable (Go, Rust, Swift, ...), or an interpreter you ship in the package together with its scripts. The app does not look for `python3` or `node` on the machine.
  On Apple Silicon every executable needs at least an ad-hoc signature (`codesign -s -`; the Go linker already does it). One without is killed by the system at launch, and the app reports `plugin.start_failed`.
  The app does not sign it for you.
- The app does not fall back to Rosetta: on an arm64 Mac a package needs a `darwin-arm64` entry.

### plugin.json

```json
{
  "format": "1",
  "id": "com.example.hello",
  "name": {"en": "Hello", "zh-Hans": "你好"},
  "description": {"en": "One sentence."},
  "version": "1.0.0",
  "author": {"name": "Someone", "url": "https://example.com", "key": "<base64 Ed25519 public key, 32 bytes>"},
  "license": {"name": "MIT", "file": "LICENSE.txt"},
  "icon": "icon.png",
  "minAppVersion": "0.4.0",
  "entry": {"darwin-arm64": "bin/hello", "darwin-amd64": "bin/hello-amd64"},
  "provides": {
    "sources": ["hello"],
    "marketProviders": [],
    "skills": [{"name": "hello-creator", "dir": "skills/hello-creator"}]
  },
  "permissions": {
    "network": {"mode": "none"},
    "folders": [{"slot": "docs", "mode": "read", "max": 2, "title": {"en": "Documents"}}],
    "programs": ["steamcmd"],
    "background": false
  }
}
```

- `id`: reverse domain, lower case, at least three segments, at most 100 characters; never changes after the first release.
- `name` (1 to 60 characters) and `description` (at most 200): a map from language tag (`zh-Hans`, `zh-Hant`, `ja`, `ko`, `en`, `ru`) to text. `en` is required.
- `version`: `MAJOR.MINOR.PATCH`, no pre-release suffix. The app installs only a higher version than the one installed.
- `icon`: optional PNG in the package, square, 64 to 512 pixels, at most 256 KiB. Without it the app draws a puzzle piece.
- `entry`: platform key (`darwin-arm64`, `darwin-amd64`, `windows-amd64`, `windows-arm64`, `linux-amd64`, `linux-arm64`) to the executable in the package. Only the current platform is used; the others are still checked.
- Unknown top-level fields are ignored and kept. **Unknown keys inside `permissions` make the package unusable** (an old app cannot describe a permission it does not know).
- Limits: at most 32 hosts, 8 folder slots, 4 programs, 8 overlays, 32 signal topics, 8 skills.
- `provides.skills` (optional): list of Agent Skills directories bundled in the package (`[{"name": "<slug>", "dir": "<rel-dir>"}]`). Each `name` matches `^[a-z0-9][a-z0-9-]{0,63}$` and is unique within the plugin; `dir` is a valid package path (not `META/...` or `plugin.json`). `<dir>/SKILL.md` is required and must start with YAML frontmatter whose `name` matches the manifest `name` and has a non-empty `description` (at most 512 runes). Limits: at most 16 files per skill, 128 KiB per file, 512 KiB total per skill, valid UTF-8 without NUL bytes; all files are covered by `META/files.json` Ed25519 signature. Declaring skills requires no extra permissions and is ignored by older apps. Enabled plugins' skills are exposed read-only via Evergarden's MCP Skills Extension (`io.modelcontextprotocol/skills`), MCP tools (`skills_list`, `skills_read`, `wallpaper_guide`), and CLI (`evergarden ctl skills`) without spawning the plugin process.

### Permissions

Everything is listed to the user at install time; nothing is granted by default.

| Permission | Meaning |
| --- | --- |
| `network.mode: "none"` (default) | No network at all. |
| `network.mode: "hosts"` + `hosts` | HTTPS only, only to the listed names (exact lower-case names, or `*.example.com`; no ports, paths or IP addresses). See "Network" below. |
| `network.mode: "any"` | Any outbound address, including the local network. Listening for connections is never allowed. |
| `folders` | A slot is a named place for folders the **user** picks in the app's own folder picker; `mode` is `read` or `readwrite`; `max` (default 1, at most 32) folders per slot. A plugin cannot ask for a picker. |
| `programs` | Names of programs to run (`^[a-z0-9][a-z0-9._-]{0,63}$`, no path). The app looks in `/opt/homebrew/bin`, `/usr/local/bin` and `/usr/bin`. A program runs inside the same sandbox: it gets nothing the plugin does not have. A plugin that declares programs may also run files in its own data directory (for example a tool it downloaded); the install dialog says so. |
| `background` | Keep running while enabled. Without it the plugin is started when it is needed and stopped 60 seconds after the panel closes with no request in flight. |
| `overlay` | Show a transparent floating overlay window on the desktop (for desktop pets or ambient widgets). Declared alongside `provides.overlays`. |
| `windowBounds` | Read visible top-level window edge rectangles and Z-order for top-edge docking. Exposes geometry only — never window titles, pixels, or Accessibility data. |
| `audio` | Play short sound effects or voice clips from the plugin's package or data directory. |
| `signals` | Subscribe to generic external state signals published via `signals.publish` (for example `agent.state`). Declared alongside `provides.signals`. |

## 2. How the plugin is run

The app runs `/usr/bin/sandbox-exec -f <profile> <entry>` in its own process group. What you get:

- Environment (nothing is inherited from the app): `PATH=/usr/bin:/bin`, `HOME=<your data directory>`, `TMPDIR=<your temp directory>`, `LANG`, `EVERGARDEN_PLUGIN_ID`, `EVERGARDEN_PROTOCOL=1`; with `network.mode` `hosts` also `HTTPS_PROXY` and `https_proxy`.
- Working directory: your data directory. You can read your package (read only), read and write your data and temp directories, and read or read-write the folders the user granted. Everything else is denied: other files, `/tmp`, the clipboard, keychains, running programs you did not declare, listening on a port.
- stdin and stdout are pipes to the app. **stdout carries only protocol frames**: anything else on stdout is a protocol violation and the plugin is killed. stderr goes to a log file (1 MiB, one older file kept).
- One process per plugin at a time.

### Network with `hosts`

The sandbox cannot filter by name, so the app runs a small HTTPS proxy for each start and lets the plugin connect only to it. The proxy accepts only `CONNECT`, only to port 443,
only to the listed names, resolves the name itself and refuses names that resolve to loopback, private, link-local or multicast addresses. Plain HTTP is refused. Use `HTTPS_PROXY`
(Go's `net/http` does by default). A library that ignores it fails to connect. That is on purpose, and there is no DNS inside the sandbox either.
Programs that do not speak HTTPS (for example `steamcmd`) need `any`.

### Starting and stopping

- `initialize` must be answered within 10 seconds, or the start fails.
- A crash is restarted after 1, 3 and 9 seconds; a run of 60 seconds counts as stable and resets the count. After three failed restarts the plugin is shown as failed until the user presses "retry".
- To stop, the app sends `shutdown` (3 seconds to answer), then `exit`, then closes your stdin. **When stdin reaches EOF the plugin must exit within 2 seconds.**
  If it is still running the app sends SIGTERM to the whole process group and 2 seconds later SIGKILL. When the app quits all plugins are stopped within 5 seconds in total.
- If the app itself is killed, a small guard process (the app's own executable started with a special argument) kills your process group at once. Do not depend on that: read stdin.
  The SDK also checks the parent process id once a second.

## 3. Transport

LSP style framing on stdin and stdout: `Content-Length: <bytes>\r\n\r\n` and then that many bytes of UTF-8 JSON. No other header. A frame is at most 8 MiB. No batches.
The body is a JSON-RPC 2.0 message. Each side has its own request id space (integers or strings).

Protocol violations (the app logs it, kills the plugin and counts it as a crash): a bad header, a frame over the limit, invalid JSON, `jsonrpc` not `"2.0"`, a response to a request that does not exist,
a request id reused while the first is unanswered, anything on stdout that is not a frame, a method that `provides` or the `Info` flags did not declare answered with `-32601`.

Errors: the standard codes `-32700`, `-32600`, `-32601`, `-32602`, `-32603`, and `-32000` for business errors, whose `error.data` is

```json
{"code": "we.folder_empty", "params": {"name": "Stuff"}, "message": "The folder is empty."}
```

`code` is a stable code of yours, `message` is one sentence in the language the app asked for (1 to 300 characters, no control characters). The app shows `message` to the user and
passes `plugin:<plugin id>:<code>` and `params` on to remote consumers. A missing, overlong or control-character message turns into the generic `plugin.call_failed`.
**Everything a plugin sends is untrusted**: the app strips control characters, limits lengths and shows text only as text.

## 4. Handshake

```
app    -> initialize {protocol: {current: 1, minSupported: 1}, host: {name, version}, plugin: {id, version},
                      locale, grants: [{id, slot, mode, path}], programs: {name: path}, values: {...}}
plugin -> {protocol: 1}          (must be inside the app's range, else plugin.protocol_mismatch)
app    -> initialized (notification)
```

`locale` is the UI language tag. When it changes the app sends the notification `locale/changed {locale}`; return text in the new language from then on. `grants` are the folders the user granted;
`programs` lists only programs the app found; `values` are the current settings.

## 5. Methods the app calls

Below are the core JSON-RPC methods and payload shapes shared by the host and plugins. `source` is your local source id (it must be listed in `provides.sources`).

| Method | Params | Result |
| --- | --- | --- |
| `source.info` | `{source}` | `{title, icon?, order, folders?, ungroupedTitle?, renamable?, removable?, groups?, groupsRemovable?, inPlace?, empty: {title, hint}}` |
| `source.list` | `{source, query: {text, kind, cursor}}` | `{items: [WireItem], next}` |
| `source.resolve` | `{source, item}` | `{manifest, root}`: a wallpaper manifest (`evergarden.json` shape) and the absolute directory it lives in |
| `source.thumb` | `{source, item}` | `{path, name}`: only for items with `thumb: true` |
| `source.actions` | `{source}` | `[Action]` (`scope` may be `""`/`"source"` for toolbar actions, or `"item"` for right-click context menu actions on each wallpaper tile; `"item"` actions must not set `pick` or `acceptsFiles`, max 6 per source) |
| `source.do` | `{source, action, args}` (`"item"` actions receive validated `args.item`) | `{added?, message?, feedback?}` (`feedback` is `{title?, message?, context?, includeLogs?}`, sanitized by the host and opened in the built-in Feedback dialog for user confirmation) |
| `source.folders`, `createFolder`, `renameFolder`, `deleteFolder`, `moveItems` | see types | only if `info.folders` is true |
| `source.groups`, `source.removeGroup` | see types | only if `info.groups` / `info.groupsRemovable` |
| `source.renameItem`, `source.removeItems` | see types | only if `info.renamable` / `info.removable` |
| `market.info` | `{provider}` | `{name: {en, ...}, caps: {search?, categories?, paid?, login?, preview?}}` |
| `market.catalog` | `{provider, refresh?}` | `{categories?, items: [MarketListing], stale?, staleReason?}` |
| `market.thumb` | `{provider, listing}` | `{path}`: a picture file |
| `market.fetch` | `{provider, listing, progress?}` | `{path}`: the downloaded `.egpack` |
| `market.release` | `{provider, listing}` | nothing; you may delete the pack now |
| `market.preview` | `{provider, listing}` | `{path}`: a video file; only if `caps.preview` is true |
| `settings.schema` | none | `{properties: [Property]}` or `null` |
| `settings.changed` (notification) | `{values}` | |
| `commands.list`, `commands.run` | none; `{id, args}` | `[Command]`; `{message?}` |
| `items.list`, `items.setEnabled`, `items.setSetting`, `items.runAction` | none; `{id, enabled}`; `{id, key, value}`; `{id, action, args?}` | `{title?, items: [PluginItem]}`; empty; empty; `{message?}` (optional managed sub-items extension) |
| `shutdown`, `exit`, `locale/changed`, `$/cancel` | | |

A `WireItem` is `{id, title, kind, badges?, folder?, features?, optional?, thumb?, media?, properties?}`. `properties` is the number of user-adjustable properties the item's manifest declares (matching Evergarden's standard wallpaper property schema); fill it when the plugin knows the count without extra I/O (WE Bridge reads project.json while scanning anyway). Omit it (or 0) when unknown: the panel then shows no Configure entry for the item. **A plugin never gives URLs**: `thumb: true` means `source.thumb` can answer and `media: true` means the entry is a video the panel may play;
the app builds the URLs, so a plugin cannot make the panel load an arbitrary address.

Paths you hand the app (`root`, thumbnail `path`, `market.fetch` result, `host.trash`) must be absolute and, after resolving symbolic links, inside **your data directory** or **one of your current granted folders**. Otherwise the app answers `plugin.path_denied`.
The app checks every path itself: it can read your whole home folder, so it never reads for you what you may not read.

A source's `source.do` action may carry `pick: {kind: "folder", slot}`. Then the **app** shows the folder picker first, stores the grant, restarts the plugin if the sandbox had to change, and only then calls `source.do` with `args.pick = {slot, grant, path}`. If that folder was already granted in this slot, the app hands back the existing grant instead of a new one and adds `existing: true` (absent otherwise); do not revoke such a grant as if it were new.
Long actions get a progress token in `args._progress` and report with `host.progress`.

Timeouts (the call is cancelled with `$/cancel` and answered with `plugin.timeout`; the third timeout in a row counts as a hang: the plugin is killed at once and gets no third `$/cancel`):

| Method | Limit |
| --- | --- |
| `initialize` | 10 s |
| `source.info`, `source.actions`, `settings.*`, `commands.list`, `items.list`, `market.info`, `market.release` | 5 s |
| `source.list`, `market.catalog` | 20 s |
| `source.resolve`, `source.thumb`, `market.thumb`, folder and item write methods (`items.setEnabled`, `items.setSetting`) | 10 s |
| `source.do`, `commands.run`, `items.runAction` | the action's `timeoutSeconds` (default 60, at most 3600); `market.fetch` and `market.preview` use the same rule (`market.fetch` is given 600 s) |
| `shutdown` | 3 s |

At most 16 requests are in flight per plugin; more wait in a queue, and the waiting counts against the limit.
When `$/cancel {id}` arrives, stop that request.

## 6. Methods the plugin calls

The plugin may call only these.

| Method | Kind | Effect |
| --- | --- | --- |
| `host.log {level, message}` | notification | Written to the plugin's log. At most 50 per second; the rest are dropped and counted. |
| `host.progress {token, done, total, text?}` | notification | Progress of a long action; merged to one per 100 ms. |
| `host.trash {path}` | request | Move a path to the Trash. The path must be in your data directory or in a `readwrite` grant. |
| `host.revokeGrant {id}` | request | Revoke one of your own grants. The plugin is restarted after this call finishes. |
| `host.signals.get {topic}` | request | Read the latest active external signal for `topic` (for example `agent.state`, `pet.command`) from the host bus. Requires `permissions.signals: true` (otherwise returns `plugin.not_supported`). Returns `{found, entry?}`. |
| `host.signals.publish {topic, state, label?, ttlSeconds?, data?}` | request | Publish a controlled outbound state or interaction event to the host signal bus (readable by external Agents/Adapters via `signals.get` and pushed via `signals.changed`). Requires `permissions.signals: true` AND `topic` declared in `provides.signals` (`state <= 64 B`, `label <= 120 B`, `ttlSeconds` in `0..3600`, `data <= 4096 B` JSON, rate-limited to 20/s per plugin). Returns `{seq, updatedAt, expiresAt?}`. |

### Overlay plugins (`provides.overlays`)

A plugin that declares `permissions.overlay: true` and a non-empty `provides.overlays` stays resident while enabled (no idle shutdown): the host starts it on app launch, on install (`Commit`), on enable (`SetEnabled(true)`), and on `Retry`, and shuts it down cleanly (`shutdown` → `exit` → stdin EOF → terminate) on disable, remove, or host exit. Sandboxed overlay plugins read Agent signals through `host.signals.get` instead of opening the host control socket directly.

There is no method to ask for a password and none to open a picker. A settings form has no password type; a plugin must not collect passwords.

### Market sources

A plugin that lists `marketProviders` in `plugin.json` shows up in the app's market tab as a source labelled "plugin". The id of a provider in the app is `<your plugin id>:<provider id>`; the app builds it, you never send it.
**You do the downloading and the checking yourself.** The app only asks for the list and for files:

- `market.catalog` returns your listings. A `MarketListing` is `{id, title: {en, ...}, author?: {name, url?}, license?: {name}, category?, tags?, kinds?, count, preview?, price?: {currency, amount}, requires?}`.
  Listing ids must be plain ids (letters, digits, `_`, `-`, no dots, at most 64 characters) and unique; a listing that breaks this is dropped. Text is cleaned (control characters removed, length capped).
  A listing has no hash and no URL. If you could not refresh and return an older list, set `stale: true` and put the reason in `staleReason` (`{code, message}`, the same shape as a business error).
- `market.thumb` must return a picture for every listing (the wall of thumbnails needs it). `market.fetch` downloads one pack and returns its path; report progress with `host.progress` and the `progress` token. The file must stay until `market.release` is called.
  The app checks the pack again (the same rules as importing a pack by hand), so a bad pack is refused no matter what you say about it.
- Every returned path must be a regular file inside your data directory or one of your granted folders (`plugin.path_denied` otherwise). Paid listings (`price.amount > 0`) are shown but cannot be acquired in this version.

## 7. Settings and commands

`settings.schema` returns `Property` items (the wallpaper property type): `bool`; `enum` (`options`, optional `labels`); `number` (needs `min`, `max`, `step`); `string` (at most 1024 bytes). At most 32. The app stores the values;
they come with `initialize` and with `settings.changed`. A plugin keeps its own state in its data directory.

`commands.list` returns `[{id, title, icon?, danger?, confirm?: {title, body}, inputs?: [Property], timeoutSeconds?, pick?: {kind, slot}}]`; `icon` is a Lucide icon name. The commands appear in the plugin's detail page. `timeoutSeconds` and `pick` mean exactly what they mean on a source action: the run may take up to `timeoutSeconds` (default 60, at most 3600), and with `pick` the app shows its folder picker first and passes `args.pick` (see `source.do`). The order is confirm, then the inputs form, then the picker, then `commands.run`.

### Managed sub-items (`items.*`, optional)

Plugins that manage multiple independent items (for example, multiple desktop pets running concurrently, each with its own enable toggle, settings, and custom actions) may implement the optional `items.*` extension:

- `items.list` returns `{title?, items: [PluginItem]}` (at most 64 items). Each `PluginItem` is `{id, name, subtitle?, description?, iconPath?, enabled, schema?: [Property], values?: {...}, actions?: [Command]}` (at most 32 properties and 32 actions per item). `iconPath`, when present, must resolve (after symlink evaluation) to a regular PNG/JPEG/WebP file <= 1 MiB inside the plugin package or its data directory; the host serves it at `evergarden://localhost/plugin-item-icon/<pluginId>/<itemId>`.
- `items.setEnabled {id, enabled}` toggles one managed item independently.
- `items.setSetting {id, key, value}` updates one item setting after host-side validation against that item's `schema` (`wallpaper.CheckProperties` + 1024-byte string limit).
- `items.runAction {id, action, args?}` executes one item-scoped action and returns `{message?}`.
- Plugins that do not implement `items.*` return `-32601` (`plugin.not_supported`); the host treats that as an empty item list.

### Custom MCP tools (`provides.tools` and `tools.call`, optional)

Plugins can register custom MCP tools directly so connected AI Agents can discover and invoke plugin capabilities without modifying Evergarden:

- Declare tools in `plugin.json` under `provides.tools` (up to 32 tools per plugin):
  ```json
  {
    "provides": {
      "tools": [
        {
          "name": "start_pomodoro",
          "title": "Start Pomodoro",
          "description": "Start a focus session timer on the desktop.",
          "readOnly": false,
          "inputSchema": {
            "type": "object",
            "properties": {
              "minutes": { "type": "integer", "minimum": 1, "maximum": 120 },
              "task": { "type": "string" }
            },
            "required": ["minutes"]
          }
        }
      ]
    }
  }
  ```
- Each tool `name` must match `^[a-z][a-z0-9_]{0,47}$` and be unique within the plugin; `description` is required (<= 512 chars); `inputSchema` is optional (must be a JSON Schema object with `"type": "object"`, <= 8 KiB, depth <= 8).
- Evergarden exposes each enabled plugin's declared tools in MCP `tools/list` under a collision-free namespace `plugin_<sanitized_plugin_id>__<tool_name>` (<= 64 chars) with `annotations.readOnlyHint`.
- When an Agent invokes the tool, the host verifies the plugin is enabled and declared that tool name in its signed `plugin.json`, then sends JSON-RPC `tools.call` with `{name, arguments}` to the sandboxed plugin process.
- The plugin responds with `{text?, data?, refresh?}`. In Go, implement the optional `pluginsdk.Tools` interface (`CallTool(ctx, name, args)`).

## 8. Checklist

1. Exit when stdin reaches EOF, within 2 seconds. (`pluginsdk.Run` does.)
2. Write only protocol frames to stdout. Log to stderr or with `host.log`.
3. Use `HTTPS_PROXY` for HTTP(S). Do not rely on DNS or direct connections.
4. Sign every executable (ad-hoc is enough) and ship them in the package; no interpreters from the system.
5. Stop work when `$/cancel` arrives.
6. Do not read or write the app's environment or files. Keep state in `HOME` (your data directory) and temporary files in `TMPDIR`.
7. Answer every request, with a result or an error; never leave one hanging. Answer within the time limits.
8. Return text in the language of the last `locale` you were told, and do not cache text in an old language.
9. Never give URLs; never put markup in text (it is shown as plain text).
10. Declare every permission you need, and nothing else: the user sees the list.

## 9. Error codes the app gives to its own callers

Install: `plugin.bad_package`, `plugin.bad_manifest` (field in the log), `plugin.bad_signature`, `plugin.hash_mismatch`, `plugin.too_large`, `plugin.too_many_files`, `plugin.unsafe_archive`, `plugin.needs_newer_format`, `plugin.needs_newer_app`, `plugin.platform_unsupported`, `plugin.key_mismatch`, `plugin.key_changed`, `plugin.downgrade`, `plugin.revoked`.
Run: `plugin.unavailable`, `plugin.start_failed`, `plugin.crashed`, `plugin.timeout`, `plugin.protocol_mismatch`, `plugin.protocol_violation`, `plugin.sandbox_unavailable`, `plugin.path_denied`, `plugin.not_supported`, `plugin.call_failed`, `plugin.program_missing`, `plugin.grant_not_found`, `plugin.grant_limit`, `plugin.setting_invalid`, `plugin.command_not_found`.

## 10. Go SDK

`pluginsdk` handles framing, the handshake, shutdown, EOF and parent exit, `$/cancel` as `context` cancellation, and gives you `Host` (`Log`, `Progress`, `Trash`, `RevokeGrant`, `HTTPClient`, `Locale`, `Grants`, `Program`, `Values`).
Implement only the interfaces you need (`Sources`, `Settings`, `Commands`, `Initializer`, `LocaleListener`, `MarketProvider`; a source can also implement `Thumbnailer`, `Organizer`, `Grouper`, `GroupRemover`, `Renamer`, `Remover`).
Start from a minimal plugin declaring one source or tool in `plugin.json` and implementing `initialize` and `shutdown`. Return `*pluginsdk.Error` (`pluginsdk.Errorf`) for business errors.
