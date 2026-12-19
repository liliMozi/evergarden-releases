# Evergarden Wallpaper Creator Guide / 壁纸创作指南



Official reference for creating static, video, interactive scene, and web wallpapers for Evergarden.



# Making a wallpaper for Evergarden

This guide explains how Evergarden plays wallpapers on macOS and Windows and what makes one light or heavy to run. The advice here is a set of good defaults, not rigid rules: what the user wants comes first. When their wish costs more power or has platform trade-offs, explain the trade-off and let them choose.

Evergarden supports four kinds of wallpaper you can author and import:

- **Videos**: `.mp4`, `.mov`, `.m4v`. They loop continuously. See `video`, `loop`, and `sound`.
- **Still images**: `.png`, `.jpg`, `.jpeg` (and `.heic` on macOS). See `image`.
- **Web packages**: offline HTML/CSS/JS directories (`kind: "web"`) with strict sandboxing, on-demand pointer input, and optional host-brokered `state` / `storage`. See `web` and `properties`.
- **Scene packages**: directories (`kind: "scene"`) with `evergarden.json`, `scene.json`, and either 2D Kage shaders/textures (`scene`) or a real-time ray-traced 3D world (`world.json` + optional `.glb` models, `scene3d`). Rendered natively on Metal (macOS) and D3D11 (Windows). See `scene`, `scene3d`, and `properties`.

Multiple wallpapers or a single folder can also be bundled into a `.evergarden` archive for sharing. See `pack`.

## What costs power

- A still image uses almost no power after it is on screen.
- A video costs hardware decode work for every frame across the screen. Cost scales with pixels per second (width × height × fps) and rises sharply if the device cannot decode the codec in hardware.
- A web wallpaper runs an isolated WebView; idle overhead stays low when you pause animation in `setPaused(true)` and avoid registering unused pointer listeners.
- A scene wallpaper can bake deterministic bottom layers into a hardware-decoded loop (`loop.bakeable: true`) while keeping only top layers live.
- Evergarden pauses silent wallpapers when a screen is covered and can pause in Low Power Mode / on battery. While a video plays, the file decides the frame rate.

Do not promise the user a specific power number: real usage depends on their machine, GPU, and displays.

## Typical workflow

1. Clarify with the user: still or moving, interactive or ambient, sound or silent, and their largest screen size (`video`, "Size").
2. Create the asset, web package, or scene package.
3. For videos: make it loop cleanly (`loop`), add audio only if intended (`sound`), and encode for hardware decode (`video`).
4. Run `wallpaper_check` (or `evergarden ctl wallpaper check --path <abs>`) on a video file or scene package directory. Only an `error` means Evergarden cannot show it.
5. For a live scene package: run `wallpaper_preview` (or `evergarden ctl wallpaper preview --path <abs>`) to render and inspect PNG frames offline.
6. Save and package into Evergarden Creator Studio (`creator_project_save` / `evergarden ctl creator save`, or standalone `wallpaper_pack`), optionally import and preview locally. **Never submit to the official market unless the user explicitly and unambiguously instructs you to submit** (under the active safety gate, final upload is confirmed by clicking Submit inside Evergarden Creator Studio; see `deliver`).

## Sections

`overview`, `video`, `loop`, `sound`, `image`, `web`, `properties`, `scene`, `scene3d`, `pack`, `deliver`. Call `wallpaper_guide` (or `evergarden ctl wallpaper guide --section <name> --raw`) with `section` set to one of them.


---


# Still image

A still image uses the least power of any wallpaper. When the user does not need motion, it is worth offering one.

- **Formats**: `.png`, `.jpg`, `.jpeg` work on both macOS and Windows. `.heic` is supported on macOS; prefer `.png` or `.jpg` for cross-platform wallpapers.
- **Size**: matching the user's largest screen works best (see `video`, "Size"). Evergarden does not import images whose long side exceeds 16384 pixels or that exceed 64 megapixels.


---


# Video

Evergarden plays the whole file seamlessly in a loop, fills the screen while keeping the aspect ratio, and crops what does not fit around the center.

## Content

- **A still camera loops best.** With a moving camera the last frame cannot lead cleanly back into the first, so the loop jumps.
- **Calm motion suits a wallpaper**: water, clouds, light, leaves, rain, mist. Calm footage compresses smaller and loops more naturally.
- **Keep the subject near the middle.** Laptops are often 16:10 and external displays 16:9 or ultrawide, so edges may be cropped.

## Codec

- **HEVC (H.265)** is the best default across Apple silicon Macs and modern Windows GPUs (with HEVC decode). 10-bit (Main 10) reduces banding in skies and gradients.
- For HEVC, always use the `hvc1` tag rather than `hev1`: Apple players expect `hvc1` and may reject `hev1`, while Windows handles `hvc1` fine. Re-tag without re-encoding: `ffmpeg -i in.mp4 -c copy -tag:v hvc1 out.mp4`.
- **H.264** works everywhere and is the safest fallback on older Windows machines without HEVC extensions, at a larger file size.
- **AV1, VP9, and ProRes** are usually poor defaults: not every GPU decodes AV1/VP9 in hardware, and ProRes files are huge. Re-encoding to HEVC or H.264 is usually worth it.

## Frame rate

- **24 or 30 fps, constant**, is a good default. 60 fps costs roughly twice the decoding work of 30.
- Evergarden plays videos at their native frame rate even on battery. If the user wants 60 fps, mention the trade-off.

## Size

- Matching the user's largest display gives the best balance. `3840 × 2160` (4K) fits most screens; higher only helps on 5K/6K displays.
- Evergarden's tools do not report display resolution. Ask the user, or check locally:
  - macOS: `system_profiler SPDisplaysDataType`
  - Windows (PowerShell): `Get-CimInstance Win32_VideoController | Select-Object CurrentHorizontalResolution,CurrentVerticalResolution`
- Plain `ffmpeg` scaling up adds decode work without adding detail; keep the source resolution unless using a detail-adding upscaler.

## Encoding

Cross-platform software HEVC starting point:

```
ffmpeg -i loop.mp4 -c:v libx265 -crf 22 -preset slow -pix_fmt yuv420p10le -tag:v hvc1 -r 30 -an out.mp4
```

- Omit `-r 30` if the source is already constant 24 or 30 fps.
- `-an` drops audio. To keep sound, use `-c:a aac -b:a 160k` instead (see `sound`).
- Hardware encoders for faster local export (slightly larger files):
  - macOS (Apple silicon): `-c:v hevc_videotoolbox -q:v 60 -tag:v hvc1`
  - Windows (NVIDIA / Intel / AMD): `-c:v hevc_nvenc -cq 24 -tag:v hvc1` (or `hevc_qsv` / `hevc_amf`)

## Length

The loop period is the file length. A longer clip hides the repeat better and increases file size, with the same per-second playback cost.


---


# Scene wallpapers

A scene wallpaper is a directory package (`kind: "scene"`) containing `evergarden.json`, `scene.json`, Kage shaders (`.kage`), optional PNG/JPEG textures, and an optional `preview.png`. Live scenes render natively on Metal (macOS) and D3D11 (Windows), plus an offline software renderer for `wallpaper_preview`.

## Package layout

```
my-scene/
  evergarden.json
  scene.json
  preview.png
  sky.kage
  mountains.png
```

Keep all file paths relative, ASCII, and inside the package directory.

## `evergarden.json`

Declare `kind: "scene"`, `entry: "scene.json"`, `features` (every feature your scene uses), optional `inputs` (for example `["clock"]`), optional `properties` (see `properties`), and optional `loop`:

```json
{
  "id": "paper-dusk",
  "version": "1.0.0",
  "title": "Paper Dusk",
  "kind": "scene",
  "entry": "scene.json",
  "preview": "preview.png",
  "features": ["layer.shader"],
  "loop": { "periodSeconds": 6, "bakeable": true, "fps": 30 }
}
```

## Supported feature paths

Evergarden routes scene wallpapers to distinct renderer paths — **do not mix paths in one scene**:

- **Live Kage 2D scene path**: `layer.image`, `layer.shader`, `layer.group`, `effect`, `effect.multipass`, `blend.add`, `blend.multiply`, `blend.screen`, `live`, `input.clock`.
- **Real-time ray-traced 3D scene path (`engine: "rt3d"`)**: `layer.3d` (optionally with `input.clock`). Data-driven 3D worlds (`world.json` + primitives or `.glb` models) running on Evergarden's native ray-tracing engine on macOS and Windows, with offline ray-traced `wallpaper_preview`. See `scene3d`.
- **Interactive clips path** (video clip sequencer): `layer.clips`, `input.click`, `sound`, `sound.sfx`. Cannot mix with live layers (`image`/`shader`/`group`), and is not supported by offline `wallpaper_preview`.
- **Internal / bridge paths**: `layer.3d` (built-in native 3D scene engine) and `format.we` (Wallpaper Engine 2D bridge).
- **Parser-reserved tokens not yet enabled in the live renderer**: `input.cursor`, `live.backdrop`, `layer.particles`. Declaring them in `features` causes Evergarden to reject the scene as unsupported rather than silently degrading.

## `scene.json`

```json
{
  "canvas": { "width": 1920, "height": 1080, "focus": [0.5, 0.5] },
  "layers": [
    {
      "id": "sky",
      "type": "shader",
      "shader": "sky.kage",
      "params": { "Warmth": { "prop": "warmth" } }
    }
  ]
}
```

- `canvas`: logical design size; scaled with aspect-fill aligned to `focus`.
- `layers`: drawn bottom-to-top (`image`, `shader`, `group`). Supports `opacity`, `blend` (`normal`, `add`, `multiply`, `screen`), `effects` (single or multipass with `scale`), and `live: true`.
- `params`: constants, `{ "prop": "<key>", "mul": ..., "add": ... }`, or `{ "wave": { "base": ..., "amp": ..., "cycles": ... } }`.

## Kage shaders

- Start with `package main` (and optionally `//kage:unit pixels`).
- Entry signature: `func Fragment(dst vec4, pos vec2) vec4` (two arguments).
- **Premultiplied alpha**: always return `vec4(r*a, g*a, b*a, a)`.
- Built-in uniforms available when declared: `Phase float` (`[0, 1)`), `Time float` (seconds), `Resolution vec2`, `Clock vec4` (`hour, minute, second, dayProgress`).
- User uniforms declared as `var Name float` / `vec2` / `vec4` must be bound in `params`.

## Seamless loops and baking

Evergarden can bake deterministic bottom layers into a hardware-decoded loop to save power:

- Set `loop.bakeable: true`, `loop.periodSeconds` (e.g. `4` to `12`), and `loop.fps` (`24` or `30`).
- Drive motion with `Phase` (`sin(Phase * 6.2831853)`) or `wave` with integer `cycles` so `Phase == 0` and `Phase == 1` match seamlessly.
- Put clock-driven or real-time layers on top with `"live": true` and `"blend": "normal"` (split mode). Live layers below bakeable layers or using non-normal blend force full realtime rendering.

## Authoring loop

1. Write `evergarden.json`, `scene.json`, shaders, and textures.
2. Run `wallpaper_check` (or `evergarden ctl wallpaper check --path <dir>`) to verify structure, features, and bake split mode.
3. Run `wallpaper_preview` (or `evergarden ctl wallpaper preview --path <dir> --out <dir>/preview.png`) to inspect rendered frames offline.
4. Import the directory or `.evergarden` archive (`pack`, `deliver`).


---


# 3D Ray-Traced Scene Wallpapers (`engine: "rt3d"`)

Evergarden includes a built-in native real-time **ray-tracing 3D engine** (`engine: "rt3d"`) that runs identically on macOS and Windows with temporal reconstruction and edge-preserving denoising.

Creators, AI Agents, and wallpaper-source plugins supply **pure scene data** (`world.json`, optional `.glb` glTF 2.0 models, and optional PNG/JPEG textures) — **no shaders or platform GPU code are required**. Any wallpaper or plugin that ships an `rt3d` scene automatically inherits Evergarden's native hardware/compute ray tracing, soft sun shadows, 1-bounce colored global illumination, glossy/water/metallic reflections, glass refraction, volumetric distant clouds, aerial perspective fog, and power-aware frame pacing.

## Package layout

```
my-3d-world/
  evergarden.json
  scene.json
  world.json
  preview.png
  models/
    hero.glb          # optional binary glTF 2.0 models (with embedded PBR materials & textures)
  textures/
    stone.png         # optional PNG/JPEG albedo textures
```

Keep all paths relative, ASCII, and inside the package directory.

## `evergarden.json`

Declare `kind: "scene"`, `entry: "scene.json"`, and `"features": ["layer.3d"]`. Add `"input.clock"` to `features` and `"clock"` to `inputs` if you drive sun position from local time of day. Define user-configurable `properties` (see `properties`) for camera views, ray-tracing toggles, lighting mood, or speed:

```json
{
  "id": "sunlit-courtyard",
  "version": "1.0.0",
  "title": "Sunlit Courtyard",
  "description": "A sunlit travertine courtyard with rippling reflective pool, floating golden orb, refracting crystal ring, and warm glowing lantern.",
  "kind": "scene",
  "entry": "scene.json",
  "preview": "preview.png",
  "features": ["layer.3d"],
  "properties": [
    {
      "key": "view",
      "title": "Camera",
      "type": "enum",
      "options": ["front", "low"],
      "labels": ["Courtyard", "Waterline"],
      "default": "front"
    },
    {
      "key": "rt",
      "title": "Ray Tracing",
      "type": "bool",
      "default": true
    }
  ]
}
```

## `scene.json`

Point a single `scene3d` layer to `"engine": "rt3d"` and `"scene": "world.json"`:

```json
{
  "canvas": { "width": 1920, "height": 1080 },
  "layers": [
    {
      "id": "world",
      "type": "scene3d",
      "engine": "rt3d",
      "scene": "world.json"
    }
  ]
}
```

## `world.json` schema

```json
{
  "version": 1,
  "camera": {
    "position": [0.0, 2.35, 6.4],
    "target": [0.0, 0.95, -0.2],
    "fov": 40,
    "presetProp": "view",
    "presets": {
      "front": { "position": [0.0, 2.35, 6.4], "target": [0.0, 0.95, -0.2], "fov": 40 },
      "low":   { "position": [-2.6, 0.95, 4.8], "target": [0.0, 1.05, -0.2], "fov": 44 }
    },
    "drift": { "amplitude": [0.18, 0.06, 0.0], "speed": 0.12 }
  },
  "environment": {
    "sky": {
      "zenith": [0.12, 0.30, 0.68],
      "horizon": [0.92, 0.76, 0.62],
      "ground": [0.14, 0.13, 0.12],
      "exposure": 1.05
    },
    "sun": {
      "azimuth": 48,
      "elevation": 24,
      "color": [1.0, 0.91, 0.76],
      "intensity": 3.8,
      "angularRadius": 2.0,
      "followClock": false
    },
    "fog": {
      "color": [0.85, 0.76, 0.68],
      "start": 14,
      "density": 0.012
    },
    "clouds": {
      "enabled": true,
      "coverage": 0.45,
      "altitude": 42,
      "speed": 0.01
    }
  },
  "rayTracing": {
    "enabled": true,
    "enabledProp": "rt",
    "shadows": true,
    "gi": true,
    "reflections": true,
    "denoiser": true,
    "shadowSoftness": 1.1,
    "giIntensity": 1.1,
    "reflectionIntensity": 1.0
  },
  "lights": [
    { "position": [-2.0, 1.95, 0.8], "color": [1.0, 0.68, 0.36], "intensity": 5.5, "radius": 8.0 }
  ],
  "materials": {
    "travertine": { "baseColor": [0.82, 0.78, 0.72], "roughness": 0.72, "metallic": 0.0 },
    "terracotta": { "baseColor": [0.76, 0.32, 0.22], "roughness": 0.62, "metallic": 0.0 },
    "water":      { "baseColor": [0.05, 0.13, 0.17], "roughness": 0.03, "ior": 1.333, "reflectivity": 0.96, "waterWave": 0.014 },
    "gold":       { "baseColor": [0.96, 0.78, 0.38], "roughness": 0.10, "metallic": 0.96 },
    "glass":      { "baseColor": [0.88, 0.96, 1.0],  "roughness": 0.03, "ior": 1.52, "transmission": 0.78, "reflectivity": 0.92 },
    "lantern":    { "baseColor": [1.0, 0.90, 0.72],  "roughness": 0.20, "emissive": [5.5, 3.6, 1.6] }
  },
  "objects": [
    { "id": "floor",   "primitive": "plane",    "size": [22, 22], "material": "travertine", "position": [0, 0, 0] },
    { "id": "pool",    "primitive": "plane",    "size": [6.8, 4.4], "material": "water", "position": [0, 0.02, 0.5] },
    { "id": "wall",    "primitive": "box",      "size": [6.4, 2.8, 0.35], "material": "terracotta", "position": [0, 1.4, -2.5] },
    { "id": "gold_orb","primitive": "sphere",   "radius": 0.62, "material": "gold", "position": [0, 1.12, 0.1], "motion": { "type": "float", "amplitude": 0.06, "speed": 0.8 } },
    { "id": "ring",    "primitive": "torus",    "radius": 1.08, "tube": 0.10, "material": "glass", "position": [0, 1.12, 0.1], "rotation": [64, 22, 0] },
    { "id": "lantern", "primitive": "sphere",   "radius": 0.20, "material": "lantern", "position": [-2.0, 2.05, 0.65] }
  ]
}
```

### Key fields

- **Materials (`materials`)**:
  - `baseColor` (`[r, g, b]` in sRGB `0..1`), `baseColorMap` (relative PNG/JPEG path), `uvScale` (`[u, v]`).
  - `roughness` (`0.02..1`), `metallic` (`0..1`), `emissive` (`[r, g, b]` HDR radiance — illuminates nearby matte surfaces through ray-traced GI!).
  - `ior` (default `1.5`; `1.333` for water, `1.52` for crystal/glass), `transmission` (`0..1` enables real ray-traced refraction + Fresnel reflection), `reflectivity` (`0..1` triggers real-time ray-traced reflections), `waterWave` (`0..0.05` animates gentle water surface ripples).
- **Objects (`objects`)**:
  - Built-in primitives: `"plane"` (`size: [w, d]`), `"box"` (`size: [w, h, d]`), `"sphere"` (`radius`), `"cylinder"` (`radius`, `height`), `"torus"` (`radius`, `tube`).
  - Binary glTF 2.0 models: set `"glb": "models/hero.glb"`. Embedded glTF PBR base colors, roughness/metallic factors, node transforms, and embedded PNG/JPEG base-color textures are imported automatically (you can also override with `"material"`).
  - Transform: `position` (`[x, y, z]`), `rotation` (Euler degrees `[rx, ry, rz]`), `scale` (`[sx, sy, sz]`).
  - Procedural motion (`motion`): `"float"`, `"spin"`, `"orbit"`, or `"sway"` with `axis`, `amplitude`, `speed`, `phase`.
- **Lights & Atmosphere**:
  - Up to **8** dynamic point lights in `lights` (`position`, `color`, `intensity`, `radius`).
  - Set `"sun": { "followClock": true }` (with `"input.clock"` in `evergarden.json`) to sweep the sun across the sky by local time of day.
  - Set `"clouds": { "enabled": true }` for lightweight analytic distant volumetric clouds and `"fog"` for aerial perspective haze.
- **Property bindings**:
  - `camera.presetProp` binds an `enum` property to named `camera.presets`.
  - `rayTracing.enabledProp` binds a `bool` property to toggle real-time ray tracing.
  - `environment.sun.azimuthProp` / `elevationProp` bind `number` sliders to sun angle.

## Safety budgets & performance tips

Evergarden validates every `rt3d` package as untrusted input:

- `world.json`: at most **256 KiB**
- Each `.glb` file: at most **64 MiB**
- At most **256** objects, **64** unique meshes, **500,000** total triangles, **16** textures (each up to **4096×4096**, **64 MiB** total decoded RGBA)
- All paths stay inside the package directory; no symlinks or `..` traversal.

Performance tips:
- Static scenes (no animated `motion` or moving lights) automatically converge temporally and drop to low-power cruise cadence once settled.
- Keep hero `.glb` meshes between **5,000 and 120,000 triangles** for crisp silhouettes and sub-3ms GPU ray tracing at 1080p/4K.
- Combine matte bounce surfaces (stone, plaster, wood, sand) with a few glossy/water/glass/emissive accents so soft shadows, colored GI, and reflections stand out naturally.

## Authoring workflow

1. Write `evergarden.json`, `scene.json`, `world.json`, and any `.glb` / texture assets.
2. Run `wallpaper_check` (CLI: `evergarden ctl check --path <abs-dir>`) to verify schema, `.glb` integrity, paths, property bindings, and triangle/texture budgets.
3. Run `wallpaper_preview` (CLI: `evergarden ctl preview --path <abs-dir> --out <abs-dir>/preview.png --width 960 --height 540`) — Evergarden's built-in offline ray-traced preview renders a PNG directly with zero GPU or App dependency!
4. Save & package into Creator Studio (`creator_project_save` / `wallpaper_pack`), import locally, and preview live on screen (`deliver`).


---


# Web wallpapers

A web wallpaper is a directory package (`kind: "web"`) with `evergarden.json`, an HTML entry (such as `index.html`), and local assets (JS, CSS, images, shaders).

## Package layout

```
my-web/
  evergarden.json
  index.html
  style.css
  app.js
  preview.png
```

```json
{
  "id": "desk-notes",
  "version": "1.0.0",
  "title": "Desk Notes",
  "kind": "web",
  "entry": "index.html",
  "preview": "preview.png",
  "optionalFeatures": ["storage", "state"]
}
```

Keep all asset paths relative and inside the package directory.

## Sandbox and limits

Web wallpapers run in an isolated WebView (WKWebView on macOS, WebView2 on Windows) with strict offline and privacy boundaries:

- **Offline only**: all network requests (`http`, `https`, `ws`, `wss`, `ftp`), WebRTC, popups, downloads, and external navigation are blocked. Bundle every font, script, and texture locally.
- **Non-persistent browser storage**: cookies, caches, `localStorage`, and `IndexedDB` are cleared when the instance closes. Do **not** rely on `localStorage` to keep user data or resume state.
- **Audio**: audio playback is restricted in web wallpapers.
- **Pause & frame rate**: implement `window.wallpaperPropertyListener.setPaused(paused)` to stop animation loops when hidden/paused, and `applyGeneralProperties({ fps })` to respect frame-rate caps. `requestAnimationFrame` is also throttled by the host when capped.

## Pointer input (on-demand)

Evergarden forwards desktop cursor movement and clicks (`pointermove`, `mousemove`, `pointerdown`, `mousedown`, `pointerup`, `mouseup`) **only** when the package registers pointer/mouse listeners. If your wallpaper does not react to the cursor, do not attach `mousemove` / `pointermove` listeners — keeping them absent lets the host skip pointer polling entirely.

## Host-brokered persistence (`state` and `storage`)

Instead of weakening browser sandboxing, Evergarden provides two opt-in host-brokered APIs when declared in `features` (required) or `optionalFeatures` (recommended so older builds degrade cleanly):

1. **Ephemeral resume state (`"state"`)** — `window.evergarden.state`:
   - For runtime view/camera/playback progress (per display, with wallpaper fallback).
   - Limits: valid JSON up to **32 KiB**; **LRU-evictable** when many wallpapers accumulate.
   - API (all return Promises): `get()` (returns parsed value or `null`), `set(value)`, `clear()`.
2. **Durable user data (`"storage"`)** — `window.evergarden.storage`:
   - For user-authored content such as notes, checklists, or records (shared across displays showing the same wallpaper).
   - Limits: **128 keys**, key **1..128** UTF-8 bytes (no control chars), UTF-8 string value up to **64 KiB**, **512 KiB** total per wallpaper. **Never silently LRU-evicted**; rejects with `storage.quota_exceeded` when full.
   - API (all return Promises): `get(key)` (string or `null`), `getAll()`, `keys()`, `stats()`, `set(key, value)`, `remove(key)`, `clear()`, and `onChange(cb)` (returns unsubscribe function; fires when another display, the panel, or an Agent updates the wallpaper's storage).
   - Writes are rate-limited (20/s, burst 30) and coalesced to disk — do not call `set()` on every animation frame.

Always feature-detect before calling: `if (window.evergarden && window.evergarden.storage) { ... }`.


---


# Loop

Evergarden jumps from the last frame straight back to the first. If the two do not match, the user sees a jump every loop. `wallpaper_check` does not detect this, so it is worth checking yourself.

## Ways to make a seamless loop

Which one works depends on the motion in the scene.

1. **Same first and last frame.** If your video tool takes a start frame and an end frame, give it the same image for both. Afterwards, remove the last frame; otherwise the same picture shows twice at the seam and the motion stops for one frame.
2. **Crossfade the end into the start.** This suits most natural motion (water, clouds, mist, rain). Cut the first D seconds off the clip, then fade the end of the rest into those first D seconds. The result is D seconds shorter than the clip, and its last frame leads into its first. D is often 1 to 2 seconds. With the clip length L and D in seconds:

   ```
   ffmpeg -i clip.mp4 -filter_complex "[0:v]split[a][b];[a]trim=start=D,setpts=PTS-STARTPTS[main];[b]trim=0:D,setpts=PTS-STARTPTS[head];[main][head]xfade=transition=fade:duration=D:offset=L-2D[v]" -map "[v]" loop.mp4
   ```

   Replace `D` and `L-2D` with numbers. On fast, sharp motion a fade can look like ghosting; way 1 is better there.
3. **Forward, then backward.** Works for motion that looks natural in both directions: swaying grass, flickering light, slow drifting. It looks wrong for flowing water, falling rain, smoke, or walking people.

## Checking the seam

Take the last and the first frame and compare them:

```
ffmpeg -sseof -0.2 -i loop.mp4 -update 1 -q:v 2 last.png
ffmpeg -i loop.mp4 -frames:v 1 -q:v 2 first.png
```

Look at both, or play the file in a loop and watch the seam.


---


# Sound

The sound is part of the video file: one audio track that loops with the picture. The user sets the volume of each screen in Evergarden.

## Sound or none

A wallpaper with sound keeps playing its sound when its screen is covered; a silent one pauses completely. So if the wallpaper is not meant to be heard, leaving out the audio track (`-an` when encoding) saves power. A silent audio track still counts as sound.

## Ambient sound

- Calm, even sound works best: rain, wind, water, a distant city. Single events that stand out (a bird call, a horn) make the repeat easier to notice, especially near the loop point.
- The sound loops at the length of the video. The same end-into-start crossfade as the picture (see `loop`) keeps the seam quiet.
- A good default encoding: AAC, stereo, 48 kHz, about 160 kbps: `-c:a aac -b:a 160k -ar 48000 -ac 2`.
- Use sound the user may use: generated sound, or recordings whose license allows it. Tell the user where the sound came from and under which license.
- Note: audio playback is restricted in web wallpapers (`kind: "web"`).


---


# Properties: user-adjustable settings

A wallpaper can declare **properties**: settings the user adjusts after installing it, such as animation speed, theme preset, or accent color. You declare them in `evergarden.json`; Evergarden stores user values (per-wallpaper device defaults in `settings.json`, up to 256 wallpapers with lazy LRU promotion), validates them, and pushes them live to every display showing the wallpaper.

Two principles:

- **Few properties, well chosen.** Add a knob only when users would genuinely want it both ways.
- **Good defaults.** Most users never open the settings sheet; tune defaults first.

## Declaring properties

`evergarden.json` carries a `properties` array:

```json
{
  "key": "speed",
  "title": "Speed",
  "type": "number",
  "default": 1,
  "min": 0.25,
  "max": 4,
  "step": 0.25
}
```

- `key` (required): stable lowercase identifier. Renaming it loses stored values.
- `title` (required): short user-facing label.
- `type` (required): `bool`, `number`, `string`, `color`, or `enum`.
- `default`: initial value; falls back to the type zero value if omitted.
- `condition` (optional): panel-side visibility expression referencing other property keys (e.g. `mode.value == 'custom'`).
- `i18n` (optional, at manifest top level): per-locale overrides (`en`, `zh-Hans`, `zh-Hant`, `ja`, `ko`, `ru`) for `title` and `properties.<key>.{title, labels}`.

Per type:

- `number`: finite float; optional `min`/`max` (enforced on set and clamped on resolve); `step` is a UI hint.
- `color`: `#rrggbb` or `#rrggbbaa`.
- `string`: up to 1024 UTF-8 bytes.
- `enum`: `options` list (strings), optional `labels` (same length), optional `icons` (same length, package-relative `.png`/`.jpg`/`.jpeg`/`.webp` paths, empty string allowed), optional `numericOptions: true` (delivers numeric values to web wallpapers).
- `bool`: no extra fields.

## Choosing the control

| type | controls (first is default) | notes |
| --- | --- | --- |
| `number` | `slider`, `input` | `slider` requires both `min` and `max`; otherwise set `"control": "input"`. |
| `enum` | `select`, `segmented`, `scene_picker` | `segmented` allows at most 5 options; `scene_picker` renders a grid of scenes (with circular thumbnails when `icons` are provided). |
| `bool` | `switch` | only control. |
| `string` | `text`, `favorite_scenes` | `favorite_scenes` stores comma-separated unique option IDs; requires `options` and optional `maxSelect` (1..8, default 3). |
| `color` | `swatch` | system color picker; preserves alpha on `#rrggbbaa`. |

## How web wallpapers receive properties

Web wallpapers use the Wallpaper Engine convention:

```js
window.wallpaperPropertyListener = {
  applyUserProperties: function (props) {
    if (props.speed) {
      speed = props.speed.value;
    }
  }
};
```

- First delivery sends the full set; later updates send only changed keys, each wrapped as `{ value }`.
- Colors arrive as `"r g b"` (`0..1` space-separated). Define the listener anytime — Evergarden queues and delivers idempotently.

## How scene wallpapers bind properties

In `scene.json`, bind a layer or shader parameter to a property:

```json
{ "prop": "speed", "mul": 2, "add": 0 }
```

The resolved value is `property × mul + add` (`mul` defaults to 1, `add` to 0).

## Properties vs `state` vs `storage`

- **Properties**: explicit user settings shown in the Configure sheet and `properties.*` tools.
- **Resume state (`"state"`)**: ephemeral view/camera position (per display, LRU-evictable; see `web`).
- **User storage (`"storage"`)**: durable user-authored data such as notes (never silently evicted; see `web`).

## Where this version stands

- **Web** and **live scene** wallpapers apply property changes live on macOS (Metal/WKWebView) and Windows (D3D11/WebView2), and offline in `wallpaper_preview`.
- **Video and still image** wallpapers do not consume runtime properties.
- **Checking**: `wallpaper_check` validates both video files and scene package directories (including `evergarden.json` properties and `scene.json` bindings). For web packages, import and round-trip with `properties_get` / `properties_set` (or `evergarden ctl properties get/set`).


---


# Packaging (`.evergarden`)

To share one wallpaper or a collection as a single double-clickable file on macOS and Windows, archive it as a standard ZIP file with the **`.evergarden`** extension (the legacy `.egpack` extension is also accepted).

## Supported layouts

1. **Single wallpaper**: `evergarden.json` directly at the archive root alongside its media, shaders, or HTML entry.
2. **Multi-wallpaper pack**: `pack.json` at the archive root plus one subdirectory per wallpaper (each containing its own `evergarden.json`):

```json
{
  "id": "autumn-set",
  "version": "1.0.0",
  "title": "Autumn Set",
  "wallpapers": ["dawn-mist", "paper-dusk"]
}
```

If `wallpapers` is omitted, Evergarden imports all subdirectories containing `evergarden.json` in sorted order.

## Safety limits

Evergarden treats archives as untrusted input and rejects the whole pack on any violation:

- At most **256** wallpapers and **4096** files per pack.
- At most **4 GiB** per file, **8 GiB** total uncompressed, and **64 KiB** per `pack.json` / `evergarden.json`.
- Compression ratio at most **100×** per entry.
- **No symlinks**, no absolute paths, no `..` traversal, no backslashes, and no control characters in entry names.

## CLI & MCP packaging tool

Use `wallpaper_pack` (CLI: `evergarden ctl pack --path <abs-dir> [--out <abs.evergarden>]`) to create and self-verify an archive. If `--path` points to a single wallpaper directory (`evergarden.json`), `wallpaper_pack` automatically wraps it with a valid `pack.json` and places the wallpaper inside a matching subdirectory.

## Zip tips

- Add a concise one-sentence `"description"` field in each wallpaper's `evergarden.json` (subject, lighting, weather/time of day, mood; max 400 characters) so AI Agents can pick the right wallpaper by vibe or weather without reading images.
- Store already-compressed video files uncompressed (`zip -0` for `.mp4`/`.mov`/`.m4v`) so packing is instant and never trips compression-ratio checks.
- Exclude `.DS_Store`, `__MACOSX`, and temporary build files before zipping.


---


# Deliver

1. **Check.** Run `wallpaper_check` (CLI: `evergarden ctl wallpaper check --path <abs>`) on a video file or scene package directory. An `error` means Evergarden cannot show it. `suggestion` and `note` items are advice: apply them when they fit the user's goal, and summarize any relevant trade-offs in plain words.
2. **Preview (scenes & 3D).** For a 2D live scene or ray-traced 3D (`engine: "rt3d"`) package, run `wallpaper_preview` (CLI: `evergarden ctl wallpaper preview --path <abs> --out <abs>/preview.png`) to render and inspect a PNG offline before importing.
3. **Save & Package to Creator Studio.** Call `creator_project_save` (CLI: `evergarden ctl creator save --path <abs> --title-zh "..." --title-en "..." --category nature --tags '["tag1","tag2"]'`) to register/update the wallpaper in Evergarden's local Creator Studio, run checks, and bundle a verified `.evergarden` archive (you can also run `wallpaper_pack` standalone). The project immediately appears in Evergarden's Creator Studio panel (`⋯ menu → Creator Studio`).
4. **Import locally (optional).** Call `library_import` (CLI: `evergarden ctl library import --source local --paths '["<abs>"]'`) with absolute paths to files, wallpaper directories, or `.evergarden` archives. Optionally pass `folder` (from `library_folders`).
5. **Show locally (optional).** Changing what is on the user's screen is their choice: ask first unless they already asked for it. Then call `stages_list` and `stages_apply` (CLI: `evergarden ctl stages list`, `evergarden ctl stages apply --stage <id> --source local --item <id>`).
6. **Submit to the official market (hard safety gate — NEVER auto-submit).**
   - **NEVER submit or attempt to submit a wallpaper unless the user explicitly and unambiguously instructs you to submit it to the official market.** By default, stop after saving and packaging the project into Creator Studio (`creator_project_save`) and let the user review it in the app.
   - Under the active safety gate (Option A), `wallpaper_submit` validates and stages the project as `ready` in Evergarden Creator Studio without uploading directly; guide the user to open Evergarden Creator Studio (`⋯ menu → Creator Studio`), review the preview card, confirm rights, and click **Submit for Review** themselves.
   - Check review status and feedback later via `creator_project_list` (with `sync: true`) or `submissions_list` (CLI: `evergarden ctl sub ls`).


---
