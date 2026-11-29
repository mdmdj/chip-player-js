# Visualizer feature — Butterchurn (MilkDrop) prototype

Status: **working prototype on `dev/overlay-visualizer`**, promoted to its own
master-based `feature/visualizer`, not yet shippable. Target: `feature/visualizer`
= `c1824ad83` (parent `master` = `9455a8bc8`). Worktree:
`dev-overlay-visualizer`, ports **WDS 3301 / API 8301**. The old sub-tunes-based
feature head (`27ba57d6c`) is preserved on tag `visualizer-pre-master-20261109`.

## What exists

A third renderer next to the Spectrogram and the MIDI piano roll:

| File | Role |
| --- | --- |
| `src/butterchurn/ButterchurnVisualizer.js` | Butterchurn component: WebGL2 canvas, audio tap, preset transport, rAF loop, mesh/resolution application |
| `src/components/Visualizer.js` | Renderer selector + up-front MilkDrop controls; paused spectrogram while MilkDrop is on |
| `src/components/Settings.js` | **MilkDrop** section (mesh + resolution), visible only when active |
| `src/components/UserProvider.js` | Persisted defaults |
| `src/index.css` | `.MilkDrop*`, `.Visualizer-preset-name` |

The module directory is named after the **library** (`src/butterchurn/`) because
that is the dependency boundary; "MilkDrop" stays the user-facing renderer label
(and the `MilkDrop*` CSS classes / `milkdrop*` setting keys). Do not rename those
to Butterchurn — users pick "MilkDrop".

`src/components/Visualizer.js` still has no visualizer *registry*: it is a
hard-coded dispatch plus a renderer radio. The MIDI path is unchanged (piano
roll wins for MIDI; the renderer selector is `!isMidi` only).

## Why Butterchurn

- **MilkDrop3** (`milkdrop2077/MilkDrop3`) is a Windows DirectX/HLSL application,
  not a library; "Linux" is Wine (`linux/README.md`), and the repo declares **no
  license** (`license: null`). Not embeddable, and its presets are not
  redistributable by default.
- **projectM** is the portable reimplementation and *does* have an official
  Emscripten/WebGL2 build (`docs/emscripten.rst`, emsdk 3.1.53, static lib,
  `-sFULL_ES2/3`, `OES_texture_float`), with a C API (`projectm_create`,
  `projectm_pcm_add_float`, `projectm_opengl_render_frame`,
  `projectm_load_preset_data`). It is feasible but a separate wasm module +
  binding + preset pipeline, LGPL-2.1, and ships no presets. Estimated weeks.
- **Butterchurn** (`jberg/butterchurn`, **MIT**) is a JS/WebGL2 MilkDrop (1/2)
  implementation. It runs in the page, uses JSON presets, and needs only
  `createVisualizer` + `connectAudio` + `loadPreset` + `render`. This is the
  prototype.

## Butterchurn surface used

Enumerated from the live instance (v2.6.7):

`connectAudio`, `disconnectAudio`, `loadPreset(preset, blendSeconds)`,
`setRendererSize(w,h)`, `setInternalMeshSize(w,h)`, `setOutputAA(bool)`,
`render()`, `launchSongTitleAnim(text)`, `toDataURL()`, `warpBufferToDataURL()`.

Not available: mash-ups / double presets, a beat-detection API, preset
rating/favorites. Don't design around them.

## Controls

Up front (`.Visualizer-options`, local state like the spectrogram controls):
previous / next / random, `Auto` (20 s rotation) and `Blend` (0–10 s) in the
transport row, then the preset name + `(n/100)` beneath it.

The transport is styled like the footer's three-button group: pure CSS triangles
(no bar), **33.78×19 px** (16:9, matching the glyph frame), **8 px** gap (`var(--charW1)`), and the
shuffle glyph only for Random. The "Preset:" text label is replaced by the glyph.

The Visualizer On/Off switch lives in the header (`AppHeader.js`), aligned with
the "Chip Player JS" title line. The **Renderer** selector is the first row of
`.Visualizer-options`, so it flows inside the visualizer panel instead of being
a fixed overlay registered against a theme-specific tab-row height. It is shown
only while the visualizer is **on** and the song is not MIDI (where the piano
roll owns the panel); nothing is rendered when the panel is hidden. The base
`.Visualizer-options` top padding is zero and the renderer row supplies that
height (`min-height: var(--charH)`), which keeps the MS-DOS geometry exactly as
it was; Winamp's normal 12 px side/bottom padding applies and its header grows
by the row height rather than having the dropdown cross the groove border.

The preset name is an explicit right-aligned final row of the same header, so
it is anchored bottom-right in every theme without relying on inherited
`text-align`; Winamp's `& > div` rule makes that row a flex container, so it
also needs `justify-content: flex-end` (text-align alone is not enough there).
The Blend group no longer uses the form-label class whose 70 px Winamp width
left a dead gap; the group flexes and the range input uses
`flex: 1 1 64px`, so the slider expands into the free header width instead. The
header sits above the absolute piano-keys overlay and leaves the spectrogram at
448×800.

Only the active renderer runs. `Spectrogram` owns a rAF loop and is paused while
MilkDrop, the piano roll, or the hidden visualizer is on screen (including on the
first mount, not just after an update); `ButterchurnVisualizer` is mounted only
when the visualizer is visible on a non-MIDI song with
`visualizerRenderer === 'milkdrop'`. It stops its rAF and 20 s preset timer when
paused or unmounted and disconnects its audio node on unmount or source change,
so neither renderer ticks in the background.

**Loading.** The renderer is a `React.lazy` import (`webpackChunkName:
"butterchurn"`) behind a `Suspense` fallback (`Loading MilkDrop…`), so the main
bundle carries neither Butterchurn nor the preset pack. The first switch fetches
two chunks on demand: `butterchurn.chunk.js` (10.4 KB decoded / 2.8 KB gzip) and
the Butterchurn + preset-pack vendor chunk (988 KB decoded / 181 KB gzip). The
component also defers its synchronous WebGL/preset init by a task and shows a
`Loading MilkDrop…` overlay over the canvas until the first preset is ready, so
the loading state gets a paint before shader compilation blocks the main thread.
Presets are one pack, not per-preset requests: all 100 are parsed when the lazy
chunk evaluates, `getPresets()` builds the name map at init, and Butterchurn
compiles a preset's shaders when it is selected. Per-preset lazy loading would
need a manifest over the package's 1,754 individual JSONs and is not worth the
request count at this size.

### Preset glyph (chosen)

**Nested hex** — concept 01 in `dev/features/visualizer-glyphs.html`; the sheet's
generator is `dev/features/visualizer-glyphs.js` (both dev-only history). The app
renders it in a 96×54 viewBox at **39.11×22 px** (16:9, matching the 22 px row):
two concentric hexagons, base rotated **8°**, a ghost at **24°** with offset
**(−16, −4)**, scale **1.4**, opacity **0.3**, and the base+ghost ensemble
optically centred by **translate(12, 4)** — the base itself is off-centre. The
glyph group is clipped to `1.25`, `93.5×51.5` so the ghost may still clip at the
viewBox edge, which is intentional. Strokes are `vector-effect:
non-scaling-stroke`, 1 px; the 16:9 frame border is back at 35 % opacity.

In Settings (persisted), visible only when the visualizer is on and the renderer
is MilkDrop on a non-MIDI song:

- **Mesh:** 32×24 / 48×36 / 64×48 / 96×72 → `setInternalMeshSize`
- **Resolution:** 50 / 100 / 150 / 200 % → `setRendererSize(base × scale)`

The canvas fills the available visualizer area: 448 px wide and the remaining
height after the options row (measured with a `ResizeObserver`; ~454 px at an
800 px viewport, not a fixed 800). The target handed to Butterchurn is exactly
`CSS size × resolution` — the same number is used for `createVisualizer()`, for
`setRendererSize()`, and for the canvas backing store. 50% → 224×227 inside a
448×454 CSS box; 150% → the reverse. Butterchurn's `setRendererSize` updates its
viewport/render target but not the canvas element, so the backing store must be
set too — otherwise a scale below 1 renders into the bottom-left quadrant of the
canvas. Filling the flex area also keeps the render centred in the visible area
instead of 800 px tall and clipped by the footer. Mesh is the main performance
lever.

## Settings keys (`DEFAULT_SETTINGS`)

```js
visualizerRenderer: 'spectrogram', // 'spectrogram' | 'milkdrop'
milkdropMesh: '48x36',             // 'WxH'
milkdropResolution: 1,             // 0.5 | 1 | 1.5 | 2
```

`showVisualizer` remains the on/off switch. `updateSettings` merges, so old saved
settings without these keys fall back through `||`.

## Verified (2026-10-19, live app)

- Non-MIDI song + MilkDrop: 448×800 WebGL2 canvas, no error; a manual
  `visualizer.render()` + `gl.readPixels` gave **358,086 / 358,400 non-black
  pixels** (sum 53,067,335). `drawImage`/`toDataURL` read black because
  Butterchurn does **not** set `preserveDrawingBuffer` — use `readPixels` right
  after a render to prove output.
- **First-frame caution:** a manual `render()` + `readPixels` can read black for
  the first frame or two after mount (preset shaders/textures still settling).
  Sample again once the rAF loop has run — the same preset then reads ~358k
  non-black. A browser check must wait/retry, or it reports a false failure.
- rAF loop armed; 100 presets; preset advanced with `▶` (`(2/100)` → `(3/100)`).
- Mesh 64×48 + resolution 150 % applied live: `renderer.width/height = 672×1200`,
  `mesh_width/height = 64/48`, `texsizeX/Y = 1344×2400`.
- Settings section hides on Spectrogram, returns on MilkDrop.
- Renderer choice persists across reload.
- **Lazy load (2026-10-23):** with Spectrogram selected, a reload requests no
  Butterchurn chunk. The first MilkDrop switch fetches
  `vendors-node_modules_butterchurn-presets...chunk.js` (988 KB decoded /
  181 KB gzip, contains the 100 presets) and `butterchurn.chunk.js` (10.4 KB /
  2.8 KB). The loading placeholder and the init overlay were both observed via
  MutationObserver; the preset arrived in the same switch and `▶` advanced it.
  The main bundle's preset-name count is 0.
- MIDI still shows the piano roll, no MilkDrop canvas, no renderer selector.
- **Header layout (2026-11-10):** measured at 900×720 with Settings open. Winamp
  MilkDrop now has the renderer row inside `.Visualizer-options` at y49 h22,
  then the preset nav at y71 and the right-aligned preset name at y93; the
  canvas starts at y129. The Blend slider grows into the free row width; the
  old Winamp 70 px form-label gap is gone. MS-DOS has the same geometry as
  before the move (options h60, nav y75, name y97, canvas y116), because the
  renderer row replaces the old top padding. Spectrogram Winamp also measured:
  renderer row y49 h22, options h102, keys below it. A 1 s whole-app recorder
  pass with Winamp after the change still produced 60/60 frames, 1.000 s and
  audio start 0.
- `dev/check-promotable-refs.js` and `dev/test-client-seams.js` (22/0) green.
- `./dev/run-tests.sh` on the clean tree (2026-10-22): **25 passed, 1 skipped,
  2 failed** — `test-midi-loops` (the known sample-catalog Gyrocopter check) and
  `test-overlay-discovery` (the kit is stale for some dev docs after a concurrent
  session moved `dev/overlay-subtunes`; not this feature. Fix from the canonical
  overlay with `dev/kit.sh capture`, which is a publish act).

## Environment fallout / gotchas

- **Resolved (2026-10-22): the dependencies are pinned, not vendored.**
  `butterchurn@2.6.7` and `butterchurn-presets@2.4.7` are exact `dependencies` in
  `package.json`, and `package-lock.json` carries them. `npm install` restored
  **webpack 5.106.0** to match the lock, so `npm ci` reproduces the tree and the
  visualizer builds. Do not use `--no-save` for these. **Proven on a clean tree
  (2026-10-22):** `npm ci --ignore-scripts` installed 1699 packages in ~1 min,
  `npm rebuild better-sqlite3` rebuilt the root native module, both manifests
  were byte-identical afterwards, and the dev build compiled (`webpack 5.106.0`);
  the canvas rendered (358,400/358,400 non-black pixels on a later frame).
- The first, experimental install did use `--no-save` and drifted webpack to
  5.112; a killed reify also left `node_modules` partially written
  (`html-webpack-plugin/lib/loader.js` missing, babel ESM errors) until the write
  completed. That is why the deps are pinned now; the general trap lives in
  `AGENTS.md`.
- A concurrent `dev/overlay-replaygain` session (`t3-89a4b1fa`, ports 3302/8302)
  repeatedly killed this tree's dev server. Use `readlink /proc/<pid>/cwd` before
  killing a port owner.

## Topology (caught up to master 2026-11-28)

The visualizer is **standalone on master**, not stacked on sub-tunes:

    master                             73b6d819e  (upstream/master)
            └── feature/visualizer     300a6f102  (master + visualizer commits)
                    └── dev/overlay-visualizer   (feature + dev kit)

`master` fast-forwarded `5ad97d47e..73b6d819e` (8 upstream commits,
2026-11-16: the dashboard-cache rewrite, Pacific-time orientation, and the
`skia-canvas` → `@napi-rs/canvas` preview renderer). None of them touch a
visualizer file, so the feature rebase was clean and `dev/rebase.sh` verified
the overlay moved only where the feature branch is ahead.

The pre-catchup tips are preserved on tags
`pre-catchup-visualizer-20261128-131920{,-feature}`; the earlier 2026-11-13
tips are `pre-promote-visualizer-20261113-160818{,-feature}`, and the
sub-tunes-based head (`27ba57d6c`) remains on tag
`visualizer-pre-master-20261109`.

Two consequences of the upstream work:

- `server/package.json` now needs `@napi-rs/canvas` (server deps reinstalled;
  `server/package-lock.json` unchanged). `dev/patch-server.js`'s optional
  `skia-canvas-optional` hunk no longer matches anything — upstream removed
  the require — so the patcher skips it. It can be deleted the next time the
  kit is touched, but it is inert and leaving it keeps the kit in sync.
- `.gitignore` upstream added `*-wal`/`*-shm`; the kit's narrower
  `*.db-shm`/`*.db-wal` still covers the SQLite files, and `.gitignore` is
  overlay-only, so the overlap is harmless.

The header/Blend work and the review fixes remain promoted; the overlay keeps
only the dev-only recorder/notes remainder, so
`./dev/overlay.sh visualizer plan` says "Nothing to promote".

After the catch-up, `npm run build-lite` in the overlay completed successfully
(main 192.13 kB gzip, Butterchurn chunk 1.79 kB) and
`./dev/run-tests.sh` reported **10 passed, 22 skipped, 0 failed**. The feature
worktree has no `node_modules`, so the build was run in the overlay where the
same feature files plus master are checked out together.

Sub-tunes owns piano-roll loop-awareness; the master-based visualizer deliberately
does not import `usesTrackLoops` or the `useTrackLoops` prop. The sub-tunes PR can
add that behavior to the piano roll when it lands. Everything else in the
visualizer is independent: `AppHeader` only needs master's existing `isMidi`,
`Settings` gets the MilkDrop controls on master's structure, and `Visualizer`/
`Butterchurn` do not depend on the stack.

The old sub-tunes stack worked, but it made an independent UI feature's PR depend
on PR #253. Rebuilding on master removed that coupling; the only loss is the
loop-gate expansion, which belongs to sub-tunes.

`./dev/overlay.sh visualizer plan` is clean ("Nothing to promote").

## Review fixes (2026-11-13)

Practice PR #20 review findings, all addressed and verified:

- **Lazy-load failure no longer takes down the player.** A small error boundary
  around the MilkDrop `Suspense` keeps the footer and renderer selector mounted
  and shows “MilkDrop unavailable…” instead. Verified by aborting the
  `butterchurn.chunk.js` request in Playwright.
- **Paused resizing redraws immediately.** `applyResolution()` now calls
  `visualizer.render()` after changing the canvas backing store when paused.
  Verified: after pausing and selecting 50% resolution, the 224×210 canvas
  contained 37,158 non-black pixels.
- **Paused preset changes redraw.** `loadPresetAt()` now renders one frame when
  paused and forces a zero blend, because the stopped rAF loop cannot animate a
  multi-second crossfade. Verified by pausing IceCap, clicking Next, and
  comparing canvas screenshots: the preset changed from
  `$$$ Royal - Mashup (197)` to `(220)` and both images had non-zero mean
  luminance. Blend still applies to changes made while playing.
- **Piano keys are anchored to the graph.** The overlay's `top` is set from
  `freqCanvas.offsetTop` on mount, resize and update. The observer watches the
  stable `.Visualizer` root as well as `.Visualizer-options`, and reattaches the
  options node when a non-MIDI header returns, so a MIDI detour cannot leave the
  observer on a detached header. It no longer depends on a per-theme header
  height. Verified in Winamp and MS-DOS: keys top and analyzer top are equal
  (y151 and y132 respectively at 900×720).

`npm run build-lite` passed after these changes.

## Demo catalog (2026-11-10)

Downloaded 17 non-MIDI tracks from prod (`https://chiptune.app/catalog/<path>`,
all 200) into this worktree's `catalog/` and rebuilt with
`node scripts/build-music.js -n`: **31 music rows**. The catalog is gitignored,
so these are local fixtures for recording, not files that belong in the PR.
Formats cover VGM/VGZ, SPC, SID, MOD and XM; no MIDI, because MilkDrop is
deliberately unavailable for MIDI (the piano roll owns that path).

The set includes IceCap (Sonic 3), Go Straight (SoR2), Aquatic Ambiance (DKC),
Corridors of Time (Chrono Trigger), Guile (SFII), Magical Sound Shower
(OutRun), Tetris, Stickerbush (DKC2), Space Debris, Stardust Memories, Unreal
Superhero, Megalovania (OPL), DoDonPachi, Delta (SID), Brinstar (SID), Monty on
the Run (XM) and Cybernoid 2 (MOD). Direct URLs worked with only the path
percent-encoded; `&` in the DoDonPachi filename must become `%26`.

## Deterministic 60 fps recorder (2026-11-10 prototype)

`dev/record/proto60.mjs` proves the recorder route: **canvas capture is not a
screencast at all**. It records the app's audio once, decodes that take to
48 kHz PCM, and then reruns Butterchurn frame by frame from the same PCM:

- `render({ audioLevels, elapsedTime: 1/60 })` with a 1024-sample analyser
  window ending at `N/60`; `v.fps` forced to 60 so the preset clock advances
  exactly one 60 Hz tick per frame.
- `gl.readPixels` immediately after `render` (the canvas has no
  `preserveDrawingBuffer`), flipped into a 2D canvas and encoded as JPEG.
- ffmpeg reads the numbered frames at `-framerate 60` and muxes the identical
  WAV, so audio sample 0 is video frame 0. No flash mark, no trim heuristic.

Measured, IceCap (VGM), preset 0, 720×720:

| property | value |
| --- | --- |
| frames | **478** (all decoded; 478/478) |
| duration | **7.966667 s** |
| video | H.264, **720×720, r/avg 60/1**, 17 Mb/s |
| audio | AAC 48 kHz stereo, 192 kb/s, **start 0.000000**, duration 7.966667 |
| source PCM | 383,040 samples @ 48 kHz |
| render time | ~135 s in headless SwiftShader (~0.28 s/frame) |
| output | `dev/record/.work/proto60/icecap-60fps.mp4` |

A second run with Aquatic Ambiance (SPC) passed the same checks at 118 frames /
1.966667 s (`aquatic-60fps.mp4`), so the path is not VGM-specific. The script
fails unless decoded frame count, `r_frame_rate`, `avg_frame_rate`, video
duration, audio start and audio duration all match the construction.

What is deterministic and what is not: **frame count, timestamps, audio/PCM
mapping and sync are exact**. The audio take itself is still real time (the
engine is played once through MediaRecorder), so a host audio underrun would be
captured, not corrected. Rendering the chip engine offline would remove that
last real-time dependency and is the next step if the prototype becomes the
shipped recorder. The prototype captures the MilkDrop canvas only; compositing
the app UI would need a separate static overlaid frame.

`ButterchurnVisualizer` exposes `window.__cpMilkdrop` for this recorder inside a
`DEV-BEGIN`/`DEV-END` region; promotion strips it. The stop/start and manual
render path also needs the visualizer's rAF loop stopped, which is why the hook
is on the component rather than only the raw Butterchurn instance.

### Whole-app mode (`--whole`)

The same script can capture the real app instead of the canvas:

```sh
node dev/record/proto60.mjs --whole --seconds 8 --out icecap-whole-60fps.mp4
```

Each frame is a **Playwright screenshot of the 900×720 page** after the manual
canvas render and after `window.__cpSetTimeSlider(ms)` has set the footer clock.
That hook is a dev-only `TimeSlider` `componentDidMount` method; it also clears
the app's 100 ms timer, which would otherwise race the screenshot. The recorder
unchecks **Auto** through the real checkbox and clears `rotateTimer`; otherwise
the 20 s rotation replaces the selected preset partway through a 30 s clip while
the footer still displays the originally selected name. The app's
engine is paused without changing the UI's playing state, so the footer keeps
the pause glyph while the screenshot loop owns the displayed time. Recording
starts before playback resumes, so the take's origin is song position 0; the
footer therefore starts at `0:00.0`. The audio has a ~50 ms silent pre-roll from
the MediaRecorder start, which is visible as the same opening silence in the
picture.

Measured, IceCap (VGM), preset 0, 900×720:

| property | value |
| --- | --- |
| frames | **478 / 478 decoded** |
| duration | **7.966667 s** |
| video | H.264 **900×720**, **r/avg 60/1** |
| audio | AAC 48 kHz stereo, start **0.000000**, duration 7.966667 |
| footer start | **0:00.0**; frame 60 reads **0:01.0** |
| render time | ~94 s (~0.2 s/frame) |
| output | `dev/record/.work/proto60/icecap-whole-60fps.mp4` |

One recorder gotcha showed up only on 30 s clips: `__cpDev.pause()` calls a
non-existent `player.pause()`, so the real engine kept running under the
offline screenshot loop, reached the end of IceCap, and reset the footer's
duration to `0:00.0` while the first frames still showed `2:52.6`. Set
`player.paused = true` directly and re-assert `durationMs` after the take; the
re-rendered clips stay at the correct total duration throughout.

The screenshot path was checked against the frame at 1 s: the footer reads
`0:01.0`, and the visualizer pixels are the manually rendered frame, not a stale
compositor copy. Canvas-only is still the faster path for a pure-visual clip;
whole-app costs ~94 s for 8 s at 900×720 in this headless SwiftShader host.
Raising `deviceScaleFactor` to 2 would capture 1800×1440 and is the obvious next
quality knob.

### Clip slate (2026-11-10)

`dev/record/clip-batch.mjs` renders ten 30-second whole-app clips, one
track/preset combination each, using the **Winamp** theme:

| track | format | preset |
| --- | --- | --- |
| IceCap Zone Act 1 | VGM/VGZ | 0 `$$$ Royal - Mashup (197)` |
| Aquatic Ambiance | SPC | 5 `_Geiss - Desert Rose 2` |
| Go Straight | VGM/VGZ | 25 `flexi + geiss - pogo cubes…` |
| Stardust Memories | MOD | 97 `Zylot - Paint Spill…` |
| Monty on the Run | XM | 57 `martin - angel flight` |
| Stage 1 & 4 BGM (DoDonPachi) | VGM/VGZ | 16 `Cope - …Red Liquid Fire` |
| Guile | SPC | 47 `Geiss - Reaction Diffusion 2` |
| Magical Sound Shower | VGM/VGZ | 92 `TonyMilkdrop - Magellan's Nebula…` |
| Brinstar 1 | SPC | 68 `martin - glass corridor` |
| Megalovania | SID | 98 `Zylot - Star Ornament` |

All ten measured **900×720, 1800/1800 frames, 30.000 s, r/avg 60/1, AAC 48 kHz
stereo starting at 0**. The clips have **Auto off**; IceCap was checked at 20 s
and 29 s and still showed the selected `$$$ Royal - Mashup (197) (1/100)`.
The recorder records 0.5 s extra and trims to the requested length, so a
MediaRecorder take that lands a few milliseconds short cannot turn a 30 s
request into 29.95 s. `--jobs 3` gives each worker its own frames/audio
directory and cut the 10-clip slate to about 20 minutes on this 8-core host. The gallery and manifest are `dev/record/.work/proto60/index.html`
and `manifest.json`; individual files are under `dev/record/.work/proto60/clips/`.
`proto60.mjs` defaults to `--theme winamp`; `--theme msdos` still works.

The demo catalog was unified with the main checkout on 2026-11-13; it now has
9,566 rows. Brinstar was switched from the SID version to
`spc/Super Metroid/Super Metroid [Minako Hamano-Brinstar 1][o].spc`
(`QFqNQCb1`). Megalovania was switched to the prod share link
`?play=szRZ03O6`, resolved to
`High Voltage SID Collection/MUSICIANS/S/Spider_Jerusalem/Megalovania.sid`, and
downloaded into the shared catalog. Both changed clips were re-rendered at 30 s
and the gallery is 10/10.

A Delta SID clip was dropped after the headless target crashed twice during
`pinDefaults`, before any frame was rendered; Brinstar SID recorded normally, so
the replacement is Monty on the Run XM rather than a SID diagnosis. Rerun the
whole slate with `node dev/record/clip-batch.mjs --seconds 30 --force --jobs 3`,
or one missing combo with `--only brinstar`.

## Demo gallery (2026-11-28; additions rendering 2026-11-29)

The gallery is a **30-clip slate**: the original ten plus the twenty loud/
high-energy picks, all 30 s at 900×720. The separate `CANDIDATES` list was folded
into `COMBOS` on 2026-11-29, so the page is built from one list and every card
links to its track on chiptune.app. The page is
`dev/record/.work/proto60/index.html`.

As of the reboot preparation, **22 of 30 are rendered**. The remaining eight and
the resume command are under "Render interrupted" below; the page and
`manifest.json` still describe only the ten clips they were built from, because
`clip-batch` writes them once at the end.

The two replacements are re-rendered from the exact sources:

| track | source | id |
| --- | --- | --- |
| Brinstar 1 | `spc/Super Metroid/Super Metroid [Minako Hamano-Brinstar 1][o].spc` | `QFqNQCb1` |
| Megalovania | `High Voltage SID Collection/MUSICIANS/S/Spider_Jerusalem/Megalovania.sid` | `szRZ03O6` |

**Two bugs made the old page lie.** Both are fixed in the recorder:

- `clip-batch.mjs` skipped any clip whose output file existed. Changing a
  combo's `song`/`preset` and running `--only <slug>` without `--force` left the
  previous video under the new title, which is exactly how the 2026-11-13 commit
  could claim SPC Brinstar / SID Megalovania while the takes were older. The
  script now compares `song`, `preset`, `seconds` and `theme` against the
  previous `manifest.json` and re-renders a changed recipe without being asked.
  A changed combo is included even when `--only` names something else, because
  otherwise the rebuilt page would pair the new recipe with the old video from
  the other direction.
- A SID crashed the renderer inside `pinDefaults` (`setTempo()` re-entering the
  engine while its audio callback was still running). This is the same crash
  that dropped the Delta SID clip above, now diagnosed. `proto60.mjs` parks
  `player.paused = true` before pinning settings, then the take seeks to 0 and
  resumes as before. `szRZ03O6` rendered on the first try with the fix.

The 20 additions, all already in this worktree's demo catalog (no prod downloads
were needed):

| track | game | format | preset | kind |
| --- | --- | --- | --- | --- |
| Senate -Boss Stage- | Progear | CPS2 VGM | 64 `martin - extreme heat` | Cave boss |
| Stage 1 | Metal Slug | Neo Geo VGM | 24 `flexi + fishbrain - neon mindblob grafitti` | run-and-gun |
| Final Attack (Final Boss) | Metal Slug 3 | Neo Geo VGM | 13 `Aderrasi - Storm of the Eye (Thunder)` | run-and-gun boss |
| Gallantry | Raiden | PC Engine VGM | 9 `Rovastar + Geiss - Hurricane Nightmare` | shmup |
| Stage Wily Boss | Mega Man: The Power Battle | CPS2 VGM | 46 `Geiss - Cauldron - painterly 2` | arcade boss |
| Theme of MegaMan | Marvel vs. Capcom | CPS2 VGM | 38 `Flexi - smashing fractals [acid etching mix]` | fighting |
| Battle in the Jungle | Contra | Arcade VGM | 37 `Flexi - predator-prey-spirals` | run-and-gun |
| Stage 1: The Haunted Graveyard | Ghouls'n Ghosts | CPS1 VGM | 60 `martin - castle in the air` | gothic action |
| The Battle | Golden Axe | Genesis VGM | 26 `Flexi + Martin - astral projection` | beat-em-up |
| Chemical Plant Zone | Sonic the Hedgehog 2 | Genesis VGM | 17 `Eo.S. + Phat - cubetrace - v2` | platformer |
| Green Hill Zone | Sonic the Hedgehog | Genesis VGM | 12 `Aderrasi - Songflower (Moss Posy)` | platformer |
| Stage 1 | Batman | PC Engine VGM | 67 `martin - ghost city` | action |
| Gang-Plank Galleon | Donkey Kong Country | SNES SPC | 75 `martin - stormy sea (2010 update)` | SNES boss |
| Big Boss Confrontation 1 | Super Metroid | SNES SPC | 84 `Rovastar - Oozing Resistance` | SNES boss |
| Boss Battle 2 | Chrono Trigger | SNES SPC | 83 `Rovastar + Loadus + Geiss - FractalDrop` | SNES boss |
| Fillmoa | ActRaiser | SNES SPC | 44 `Fumbling_Foo & Flexi, Martin, Orb, Unchained - Star Nova v7b` | action |
| Battle | Final Fantasy VI | SNES SPC | 82 `Phat+fiShbRaiN+Eo.S_Mandala_Chasers_remix` | RPG battle |
| Escape | Super Metroid | SNES SPC | 3 `_Aderrasi - Wanderer in Curved Space` | escape |
| Commando | Rob Hubbard | C64 SID | 56 `Martin - acid wiring` | C64 classic |
| Cybernoid II | Jeroen Tel | C64 SID | 19 `Eo.S. - glowsticks v2 05 and proton lights` | C64 classic |

The demo catalog this worktree runs against is a symlink to the main checkout's
`catalog/` (1.5 GB, 12,105 files), which is the same content the 2026-11-13
"unified" copy described; the DB already had the 9,566 rows, so nothing had to be
downloaded from prod.

Measured on the ten original clips: **10/10**, each 1800/1800 frames at 30.000 s,
60 fps, AAC 48 kHz stereo. Brinstar is 57,838,038 bytes and Megalovania
8,481,159; the worker summaries record `song: QFqNQCb1` / `szRZ03O6` and
`pass: true`. A second `node dev/record/clip-batch.mjs --seconds 30` skipped all
ten ("exists, skipping") and rebuilt the same page, so the recipe check does not
re-render an unchanged slate. Five of the track links were sampled against prod
and all answered 200.

### Render interrupted (2026-11-29)

Adding the 20 at `--jobs 3` completed 12 before the run was killed. These 12
probe 900×720, 60/1, 1800 frames, 30.000 s:

    progear-boss, metal-slug-1, metal-slug-3-boss, mm-power-battle-boss,
    sonic1-greenhill, super-metroid-boss, chrono-boss2, actraiser-fillmoa,
    ff6-battle, super-metroid-escape, commando, cybernoid2

Eight remain:

    raiden-gallantry, mvc-megaman, contra-jungle, ghouls-stage1,
    golden-axe-battle, sonic2-chemical, batman-pce-stage1, dkc-gangplank

Six failed before any frame: the real-time audio take recorded only 0.18–0.24 s,
with Chromium reporting `Output device authorization timed out` and
`The AudioContext encountered an error from the audio device or the WebAudio
renderer`. `proto60` refused the short take (`audio has 11520 samples, need
1440000`), so no partial mp4 exists. The failures are not format-specific (both
SID clips passed) and cluster around three concurrent takes, so the audio device
is the suspect, not the engine or the song file (all eight files serve 200).
Golden Axe and Gang-Plank Galleon were still in their audio take when the tool
call was interrupted; their workers have 0 frames and an empty wav.

Resume only those eight — the recipe check skips everything already rendered —
one at a time to remove the concurrent-audio trigger:

    node dev/record/clip-batch.mjs --seconds 30 --jobs 1 \
      --only raiden-gallantry --only mvc-megaman --only contra-jungle \
      --only ghouls-stage1 --only golden-axe-battle --only sonic2-chemical \
      --only batman-pce-stage1 --only dkc-gangplank

The full log is `dev/record/.work/proto60/logs/render-all-2026-11-29.log`.
A 30 % transient failure rate at three jobs argues for one retry per take
before the next full run; that is not implemented yet.

## Next steps to make it shippable

Dependency hygiene and topology are done. Remaining order: **browser check ->
lazy-load -> theater/optional.**

1. **Dependency/build hygiene — done and proven (2026-10-22).** Exact deps in
   `package.json` + lock, webpack back at 5.106.0, and a clean
   `npm ci --ignore-scripts` + `npm rebuild better-sqlite3` reproduces the tree
   with byte-identical manifests.
2. **Lazy-load the module + presets — done (2026-10-23).** `React.lazy` +
   `Suspense` around `ButterchurnVisualizer`, with a deferred WebGL init and a
   visible loading state. Measured: two chunks fetched on the first switch, no
   preset data in the main bundle (details under "Loading").
3. Decide the setting surface: `visualizerRenderer` is persisted, but Auto/Blend
   are local; promote them if they should stick.
4. Theater/fullscreen: `activeTheaterMode` in `App.js` is `isMidi`-gated and must
   be generalized before MilkDrop can go full-screen.
5. A small preset pack (100 bundled) or a curated subset; texture packs need
   `loadExtraImages`.
6. **Test (browser, not node).** A `dev/record/check-milkdrop.mjs` +
   `dev/tests.manifest` entry asserting: the canvas paints (`readPixels` right
   after `render()`, not `toDataURL` — Butterchurn has no
   `preserveDrawingBuffer`), `▶` changes the preset, mesh/resolution reach the
   renderer (`renderer.width/height`, `mesh_width/height`), and the visualizer
   hides on Spectrogram. Headless WebGL2 needs SwiftShader.
7. Optional: input gain node before `connectAudio` for a "reactivity" control;
   `launchSongTitleAnim()` for the song title on preset changes;
   `toDataURL()` for "save frame".

## Layout and build hygiene (recommendations)

- **Treat `src/butterchurn/` as the module boundary**, the way `src/piano-roll/`
  already is (component + config/constants + helpers). `src/components/
  Visualizer.js` should stay a thin dispatcher, not accumulate renderer logic.
- **If a third renderer lands, replace the conditionals with a small descriptor
  registry** (`{ id, label, supports(song), Component }`) in `src/visualizers/`.
  Two renderers are fine as branches; three is where the switch should become
  data.
- **Namespace settings before they multiply.** `visualizerRenderer` +
  `milkdrop*` is fine for two renderers; a third wants
  `visualizer: { renderer, milkdrop: { mesh, resolution } }` (with a migration
  fallback for saved settings).
- **Lazy-load the optional renderer and its presets.** A dynamic
  `import('../butterchurn/ButterchurnVisualizer')` (with
  `React.lazy`/`Suspense`) puts
  Butterchurn + the preset pack in their own chunk instead of the main bundle.
  Import presets *inside* the module so they land in that chunk. Verify with a
  bundle report (`webpack --json` / the dev build's chunk list), not by eye.
- **Dependencies belong in `package.json` + the lockfile.** `--no-save` is a dev
  convenience; a feature that ships must not depend on it. Add
  `butterchurn`/`butterchurn-presets`, reconcile the webpack pin, and prove a
  clean `npm ci` still builds.
- **One optional area, one chunk.** Avoid a shared barrel (`src/visualizers/
  index.js`) that re-exports heavy renderers, or the main bundle pulls them back
  in. Export the descriptors (cheap) separately from the components (lazy).
- **Test the seam, not the library.** Node harnesses cannot reach WebGL; put the
  browser assertions in `dev/record/check-*.mjs` + `dev/tests.manifest`, and
  keep non-WebGL logic (preset wrapping, mesh parsing) pure so it *can* be
  node-tested.
- **Keep engines isolated.** If projectM is ever pursued, it is a separate wasm
  module with its own GL context — never folded into `chip-core`. Same rule the
  audio engines already follow.
- **Record provenance.** `butterchurn` / `butterchurn-presets` are MIT; preset
  packs and texture packs have their own licenses and must be checked before
  bundling.

## Not done / not attempted

- `App.js` takes one added prop (`isMidi`) for the header selector; the visualizer
  props were already there.
- **No PR opened yet.** The branch is pushed on master; see "Topology".
- The master-based rebuild compiles and serves (`/browse` 200, Butterchurn chunks
  load); a full browser-level check of the standalone build is still the next step.
- No MilkDrop3 or projectM integration (see the research above).
