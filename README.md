# Tride Web — Tride 0.26.0

Plays Tride scenes (`.trd`) in a web page: `<tride-scene>` is one HTML tag on top of the Tride runtime
(WASM) and the Filament renderer (WebGL2) — the same player that draws the Tride Editor viewport. A scene
is built in Tride Editor ([tride-editor](https://github.com/trideapp/tride-editor)) and exported as
`.trd`; the page only writes values into it (bindings) and fires triggers — the scene decides what to
show.

This repository is generated from the Tride source repository: one commit per release, changes are not
accepted here; questions and bugs: support@tride.ws. Licence — `LICENSE` (Tride Players Licence 1.3); third-party
components and their licences — `THIRD_PARTY_NOTICES.md`; which build this release is — `SNAPSHOT.md`;
what changed — `CHANGELOG.md`.

## What's inside

| | |
|---|---|
| npmjs.com | The npm package `@trideapp/web` 0.26.0: the module, the runtime's WASM (full and lite), Filament, the environments — `npm install @trideapp/web`, no account or token |
| Releases | The same package as a `.tgz` file |
| GitHub Packages | The same package in the npm registry of this repository — with a GitHub token |
| `index.html`, `embed.html` | A ready static site — the pages below |
| `tride-web/`, `filament/`, `ibl/` | The library for the site: the module with the runtime's two WASM files, Filament, the built-in environments |

## See a scene

A clone of the repository is a ready static site. Serve it with any HTTP server **on `localhost`**:

```bash
python3 -m http.server 8080
```

- http://localhost:8080 — **the scene viewer**: any `.trd` from Tride Editor ("Open .trd…" or drop a file
  on the page), every binding and trigger of the scene, its states and events.
- http://localhost:8080/embed.html — the shortest page with a scene: put your `.trd` next to it as
  `scene.trd`.

It does not open from disk (`file://`): the browser refuses to load WASM that way. And only `localhost` or
https: from an address like `http://192.168.…` Safari runs WASM about 30 times slower (the page is not a
secure context).

## In your project

Install it from npm — no account, no token, no `.npmrc`:

```bash
npm install @trideapp/web
```

Or take `trideapp-web-0.26.0.tgz` from Releases — the same file — and install it:

```bash
npm install ./trideapp-web-0.26.0.tgz
```

Or by name from GitHub Packages: npm asks it for a token even for a public package — a GitHub token
(classic) with the `read:packages` scope. In the project's `.npmrc`:

```
@trideapp:registry=https://npm.pkg.github.com
//npm.pkg.github.com/:_authToken=${GITHUB_TOKEN}
```

```bash
npm install @trideapp/web@0.26.0
```

Serve `filament/` and `ibl/` from the package (`node_modules/@trideapp/web/`) as static files of the
site and import the module:

```html
<script type="module">
  import '@trideapp/web';
</script>

<tride-scene src="/scenes/scene.trd" autoplay interactive
             filament-src="/filament/filament.js" ibl-base="/ibl">
  <span slot="loading-fallback">loading…</span>
  <span slot="error-fallback">the scene did not load</span>
</tride-scene>
```

Without a bundler — the same files from the site: `<script type="module" src="/tride-web/tride-web.js"></script>`.

**Updating.** The package and the `filament/` folder your site serves are one version: with every update copy
`filament/` again, `filament.js` and `filament.wasm` together. A module takes only the files it was released
with: with others no scene opens, `tride-error` and the console say that `filament.js` is from another version
of Tride (or that the two files are from different versions, or that `filament.js` failed to start), and a
visitor sees your `error-fallback`. If browsers or a CDN keep these files for long, serve each release under a
path of its own (say `/filament-0.26.0/filament.js` in `filament-src`), so that a returning visitor never
mixes two versions.

**Bundlers and servers.**

- *Vite dev server* (`vite`, also under React, Vue and Svelte templates): the dev server pre-bundles
  the package, and the runtime's `.wasm` no longer sits next to its JavaScript — the dev server answers
  its index page for it and the scene fails with "the Tride runtime could not start". Add
  `optimizeDeps: { exclude: ['@trideapp/web'] }` to `vite.config`, or serve
  `node_modules/@trideapp/web/tride_runtime_api_bg.wasm` and `tride_runtime_api_lite_bg.wasm` yourself from
  one folder and set `runtime-src="/tride_runtime_api_bg.wasm"` on the tag (`runtimeWasm` in
  `TrideScene.create`; the lite file is looked up beside it). `vite build` needs neither.
- *Server rendering* (Next.js, Nuxt, SvelteKit, Astro): `import '@trideapp/web'` is safe on the server —
  it loads and registers nothing; the tag does its work in the browser. Create `TrideScene` (it needs a
  canvas) in client code only.
- *Content-Security-Policy*: the player runs no code built from a string, so the page needs no
  `'unsafe-eval'`. What a policy has to allow:

  | Page | Policy |
  |---|---|
  | No other restrictions | `script-src 'self' 'wasm-unsafe-eval'; worker-src blob:` |
  | `default-src 'none'`, `TrideScene` on your canvas | `default-src 'none'; script-src 'self' 'wasm-unsafe-eval'; worker-src blob:; connect-src 'self'` |
  | `default-src 'none'`, the `<tride-scene>` tag | the same and `style-src 'sha256-MyBiG0F5E/Dt6V1QodRRoFFYJH9IqQj4n/PlKFKqzsE='` |
  | Sound through `attachAudioMedia` | `blob:` in `script-src` as well |

  `'wasm-unsafe-eval'` lets the runtime and Filament compile their WebAssembly and allows nothing
  else; without it the load ends in `tride-error` naming it. `worker-src blob:` is for the worker
  that decodes a scene's pictures: without it the scene still plays, the pictures are decoded on
  the page's main thread and the console says so once. A later release will ship that worker as a
  file, and `worker-src blob:` will no longer be needed. `connect-src 'self'` covers the scene, the
  `.wasm` files and the IBL presets when your origin serves them. The style hash is of the tag's
  own style sheet in this release. Without `blob:` in `script-src`, `attachAudioMedia` rejects
  naming the directive. A load the policy stops ends in `tride-error` naming the directive and the
  address. Checked in Chromium and in Safari's engine (WebKit).
- *TypeScript*: the types ship with the package and need nothing else installed; `querySelector('tride-scene')`
  is a `TrideSceneElement`. For JSX, tell your framework about the tag, e.g. for React
  `declare module 'react' { namespace JSX { interface IntrinsicElements { 'tride-scene': any } } }`.

| Attribute | What it does |
|---|---|
| `src` | The `.trd` URL; changing it loads the new scene (a `blob:` URL of a file works); removing it or setting it empty clears the tag |
| `autoplay`, `paused` | `autoplay` starts the scene's clock after loading, `paused` keeps it paused (`paused` wins) |
| `inputs` | JSON of bindings written after loading |
| `bind-inputs` | JSON of inputs the page measures, e.g. `{"boost":"scroll-speed"}` or `{"pass":{"source":"scroll-position","from":[0.2,0.8],"to":[1,0]}}` — see "The page's scroll" |
| `interactive` | Touch and mouse reach the scene's own gestures (tap, drag; the primary button only — a right or middle click stays the page's) |
| `pointer-scope` | `canvas` (the default) or `page`: where a hovering mouse or pen counts |
| `touch-pan` | `scene`: every one-finger swipe over an interactive scene goes to the scene (by default a vertical swipe scrolls the page) |
| `filament-src`, `ibl-base`, `runtime-src` | Where `filament.js`, the environments and the runtime's `.wasm` are served |
| `runtime-lite-src` | Where the lite runtime (`tride_runtime_api_lite_bg.wasm`) is served — by default beside the full one; `none`: every scene on the full runtime. See "Two runtimes" |
| `quality` | `production` (the default) or `editor` — the same look, a different per-frame loading budget |
| `observe-inputs` | The scene's inputs are watched: each change is a `tride-input` event (see "Hearing an input change"). Without it the scene compares nothing |
| `preferred-fps` | Frames drawn a second, e.g. `30` on a slow device (property `preferredFps`); the scene's logic runs 60 steps a second either way, so animations and timings stay the same. Absent — every animation frame; 0, negative or not a number — the default and one `tride-problem`; changing it does not reload the scene |

Methods: `setInput(name, value)`, `trigger(name)`, `availableBindings()`, `play()`, `pause()`,
`advance(scriptJson)`, `bindInput(name, source, mapping?)`, `unbindInput(name)`, `setImage(name, source)`,
`setImagePixels(name, pixels)`, `imageLoading(name)`, `clearImage(name)`, `attachAudioTrack(source)`, `attachAudioMedia(element)`,
`detachAudio(input?)`, `setRenderOverrides(knobs)`, `clearRenderOverrides()`, `reload()`, `dispose()`; `scene` is the `TrideScene` under the tag
(`layerStates()`, `pick(x, y)`, `boundInputs()` and so on), `status` is one of `idle`, `loading`,
`ready`, `playing`, `paused`, `error`. `setInput` and `trigger` called before the scene is ready wait for it and are applied,
in order, just before `tride-ready` (one the scene refuses is then a `tride-problem`; from `tride-ready` on, a
refusal throws); `advance` cannot wait and returns `null` while there is no scene.

**Order of calls and the first frame.** A scene appears whole: until its pictures and materials are in, 10 s at
most, the canvas keeps what it showed before, and the scene's time starts with its first frame shown. Add the
event listeners before setting `src`: the scene's first
step runs its initial states' on-enter actions, and their `tride-event` / `tride-state` come with it. When
the scene is loaded the tag writes the `inputs` attribute, then the `setInput` / `trigger` calls made
before ready, in order, then fires `tride-load` and `tride-ready`, and only then starts the clock
(`autoplay`) — unless a `tride-ready` handler already called `play()` or `pause()`: that is the page's
decision. `play()` under the `paused` attribute starts nothing (`paused` wins) and fires one
`tride-problem`; `tride-play` / `tride-pause` fire only when the status changes. So a `tride-ready`
handler sees the values the page wrote, and its own `setInput`, `play()` or `pause()` is the last
write and stays; all of these land in the scene's first step. That step first
enters the scene at rest (initial states, their on-enter actions, every input at its default), then
takes what the page wrote: a value the page wrote wins over what an initial state's on-enter action
writes to the same input, and a property the scene smooths (a Smooth node in its bindings) eases from the
scene at rest, as it does when the value comes a frame later and in the editor. A trigger fired while the
transition it opens still waits for its exit time is not lost: the transition is taken when the clip
reaches the exit time, unless the layer has left the state by then. Triggers fired before one step run in the order they
were fired, each on its own pass of that step: `trigger('prepare')` then `trigger('sprout')` leads through
both transitions, as with a frame between them, and a value set between two triggers is seen by the
trigger after it.

Render knobs: the scene's render settings are the designer's, and the page may change four switches over
them, for example on a slow laptop: `setRenderOverrides({ msaa, msaaSamples, bloom, shadows, depthOfField })`
(also on `TrideScene`). MSAA goes both ways (`msaaSamples` 2, 4 or 8; another count keeps the scene's);
bloom, shadows and depth of field can only be switched off (`true` keeps the scene's). A knob left out or
`null` keeps the scene's value; the scene's other settings (bloom strength, fog, tone mapping) stay the
designer's and animated values go on. `clearRenderOverrides()` returns the scene's settings; the
properties `renderOverrides` and `sceneRenderSettings` read the knobs and what the scene itself sets. A
change applies live, without reloading; a knob of the wrong type draws the scene's settings and fires one
`tride-problem`. The player never changes them on its own. One more knob is for output that repeats:
`temporalEffects: false` switches dithering, temporal anti-aliasing and dynamic resolution off, so the
same state and time give the same frame (see "Frame by frame").

Moving the tag in the document (appending it into another parent) keeps its scene, bindings, pictures
and sound; removing it for good (`dispose()` or leaving the document) stops the scene and gives its WebGL
context back to the browser — a page holds about sixteen. A disposed tag loads nothing more: a new `src`
or `reload()` fires a `tride-problem`; take the tag out of the page and put it back (or make a new one)
to load a scene.

`reload()` and a new `src` differ. `reload()` is the same scene from the start: the tag writes the
`inputs` attribute, then the latest value of each input the page set from JS (`setInput`, `setInputs`;
a later change of the `inputs` attribute counts as the latest), then the calls made while it loads.
A new `src` is another scene: only the `inputs` attribute is written, and a `setInput` / `trigger` made
for the old `src` while it was still loading is dropped with a `tride-problem` (a waiting `setInputs`
rejects); calls made after the new `src` was set land in the new scene. Setting the same `src` again is a
`reload()`. Pictures, sound and `bindInput` bindings carry over in both cases; a scene without the input
refuses them with a `tride-problem`.

`availableBindings()` is the scene's contract: every binding with its kind (`number`, `bool`, `enum`,
`string`, `trigger`, `vec3`, `quat`, `color`, `image`), the enum variants (`options`) and the formula of a value the scene
computes itself (`computed`, read-only). The same list as `availableBindings()` of TrideKit on iOS and
Android.

Events (they bubble): `tride-load` (the scene is loaded), `tride-ready`, `tride-error` (`detail.error`),
`tride-event` (a scene event, `detail.name`), `tride-state` (`detail` = `{layerId, from, to}`),
`tride-problem` (`detail` = `{pointer, code, message}`), `tride-play`, `tride-pause`, `tride-context-lost`
and `tride-context-restored` (see "When the browser takes the GPU away"), `image.<input>`
(see "Pictures from the page"), `tride-input` (`detail` = `{name, value, previous}`, with `observe-inputs`;
see "Hearing an input change").

What the scene meets while it plays comes as `tride-problem`, each problem once a load; `code` names it (see
"Problem codes").

`tride-error` and `tride-problem` are cancelable. One that no handler cancels is also written to the
console (`console.error` for a failed load, `console.warn` once per problem and load), like an uncaught
error — so a page that has not subscribed yet still sees why the tag is empty. A page that shows them
itself calls `event.preventDefault()`.

```js
const el = document.querySelector('tride-scene');
el.addEventListener('tride-event', (e) => { if (e.detail.name === 'finale_burst') showSummary(); });
el.setInput('work_elapsed', 600);   // a number, true / false or a string (an enum variant)
el.trigger('begin');
```

The drawing buffer follows the tag's CSS size × `devicePixelRatio`, unless the page says a frame size
itself (`el.scene.setRenderSize(…)`, see "Frame by frame"); off screen the loop pauses itself.
Without the tag — `TrideScene.create(canvas, { filamentScriptUrl, iblBase })`, then `load(url | bytes)`,
`play()` or `tick(dt)` from your own clock (see `tride-web.d.ts`). `tick` takes seconds since the previous
tick and counts at most 0.1 s of them, so a page that stalls longer runs the scene slower than the clock
(TrideKit's `tickOnce` takes milliseconds). Unlike the tag, `TrideScene` does not keep early calls:
`setInput`, `trigger` and `setInputs` throw while no scene is loaded (before `load` resolves, during
another `load`, after `dispose`). A handler given to `onEvent`,
`onStateChange` or `onInputChange` that throws is one problem for the page (`onProblem`,
`tride-problem`); the other handlers and the loop go on. Which Tride the page runs —
`await TrideScene.buildInfo()`: `version` (the release), `commit`, `formatVersion` (the `.trd` format);
attach it to a bug report.

## Problem codes

`code` of a `tride-problem` (and of `onProblem` on `TrideScene`) names the problem, the same on iOS and Android
where they share it; compare codes, not messages: the words may change between releases.

| `code` | What | `pointer` |
|---|---|---|
| `material.package-missing`, `material.package-stale`, `material.package-version`, `material.package-refused` | a node material the scene cannot draw as saved is drawn plainly: open the scene in the Tride editor of this release and export it again | `/materialOverrides/<material>` |
| `material.picture-refused` | a picture a node material samples is larger than 4096 px on a side, missing from the scene or not a PNG or JPEG: the material is drawn plainly; open the scene in the Tride editor of this release, which makes a large one smaller, and export it again | `/materialOverrides/<material>` |
| `material.package-renderer-refused` | this page's renderer could not load the scene's compiled material, or it did not come within 10 s, or a picture of it is larger than the device's textures: the material is drawn plainly. One that comes late takes its own look by itself | `/materialOverrides/<material>` |
| `material.glass-simplified` | a material is glass (transmission, volume, index of refraction) on an object whose look draws no glass: it is drawn without it | `/materialOverrides/<material>` |
| `host` | the scene is drawn only in part, without a picture or an environment map, say | `partialDraw` |
| `host` | something the page did that the tag or the scene could not take: an attribute, a call, a handler that threw | the attribute, the input or the handler |
| `scene.first-frame-stalled` | the scene did not come whole in 10 s: it shows what came of it and draws the rest when it comes | `frameExecutor` |
| `runtime` | on `frameExecutor`: the scene is not drawn any more, the renderer refused a part of its data twice, the second time after a new start; the canvas keeps its last picture until the next `src` or `reload()`. Elsewhere: a step or a call of the runtime failed | `frameExecutor`, or what failed |
| `renderer.program-refused` | the browser refused a shader of the playing scene twice: the loop stops, `play()` goes on without what that shader draws, and the next `load` is refused with the same words, so create another `TrideScene`. `TrideScene` only; the tag ends in `tride-error` instead, and `reload()` starts it again | `<renderer>` |
| `diagnostic` | an expression or a binding the scene could not evaluate | its address |
| `environment.map-without-diffuse` | an environment map without its own diffuse light: the light is taken from the map approximately | `/environments` |
| `environment.light-not-built`, `environment.sky-not-drawn` | the environment's light or the sky could not be built: the light before it stays, the sky is not drawn | `/environments` |
| `view.grading-not-built`, `view.pixelation-not-built` | the colour grading or the pixelation could not be built: the frame is drawn without it | `/render_settings` |
| `text.missing-glyphs` | characters of a text input are missing from the font: drawn as the font's own placeholder | `text.<input>` |
| `audio`, `image` | a sound or a picture of the page that could not be read | `audio.<input>`, `image.<input>` |
| `camera.unknown` | the scene asks for a camera it does not have | `/scene/active_camera` |
| `filament.cut` | a fault of the player itself: please report it | a name inside it |
| `core.notice` | a notice of the runtime (a file from a newer format, a setting not drawn yet, a change that cannot be shown); the console has it already | `core` |

## When the browser takes the GPU away

A browser takes the WebGL context away from a page when its GPU process stops or the page holds too many
contexts (a background tab on a phone, say), and may give it back later. The scene's states, values and time are
not on the GPU and stay:

- `tride-context-lost` fires, the loop stops, the picture stands. The status stays, and `setInput()` and
  `trigger()` still reach the scene.
- When the context comes back the scene is drawn again from where it stood, `tride-context-restored` fires and
  the loop goes on if it ran. The browser decides whether that happens; `reload()` starts the scene from its
  beginning on a fresh canvas without waiting.
- A context lost while the scene still loads ends the load: `tride-error` with the reason and `error-fallback`.
  `reload()` loads it again.

On `TrideScene` the page passes the browser's two events on, and `load()` rejects when the context goes before
the load is over:

```js
canvas.addEventListener('webglcontextlost', (e) => { e.preventDefault(); scene.contextLost(); });
canvas.addEventListener('webglcontextrestored', async () => { if (await scene.contextRestored()) scene.play(); });
```

## Two copies on a page

One Filament runs on a page. Two bundles that each bring this package share it when both are of the same version,
whichever starts first. A copy placed on a page where another version, or other code, already runs Filament does
not load and says why in `tride-error`; what was there first plays on. Update the bundles of a page together.

## Two runtimes

The package ships the runtime twice, side by side: `tride_runtime_api_bg.wasm` (full) and
`tride_runtime_api_lite_bg.wasm` — the same runtime without text layout, about 14 % less to download. One
JavaScript file boots either. `<tride-scene>` picks by itself and the page does nothing:

- the scene file (one request) and Filament start downloading at once; once the scene file is in,
  its table of contents picks the runtime: a scene without fonts gets the lite one, a scene with text
  the full one;
- the runtime is the judge: the lite one refuses a scene that needs text and the tag loads it on the
  full one — a scene is never drawn without its words;
- each runtime is fetched and compiled once a page. A text scene on a page whose other scenes run the
  lite one fetches the full one beside it (a small extra JavaScript chunk, `tride_runtime_api-<hash>.js`,
  loads only then);
- serving only the full file still works: the lite one fails to start, one `console.warn`, and every
  scene runs on the full one (`runtime-lite-src="none"` skips the attempt). A bundler that copies the
  package's files keeps all three.

`TrideScene.buildInfo()` boots a runtime if the page runs none yet — the lite one (both answer the same
release, commit and format), so asking it before the first scene keeps that scene on the lite runtime.

## Frame by frame

For a page that records a scene or draws it on its own clock, one frame at a time: a **frame session**,
and under it three calls a page may also use on their own. A frame session is opened only on a
`TrideScene` the page creates itself (`TrideScene.create`), never on the one under `<tride-scene>`: the tag
plays its scene on its own, and playing throws while a session is open. `setRenderSize`, `tick` and
`renderNow` work on either. A page that uses none of them sees no change.

### A frame session: the recorder

```ts
const scene = await TrideScene.create(canvas, {
  filamentScriptUrl: '/filament/filament.js',
  contextAttributes: { preserveDrawingBuffer: true },   // each frame stays on the canvas
});
await scene.load('/scenes/scene.trd');

const fps = 30;
const encoder = new VideoEncoder({ output: (chunk, meta) => muxer.add(chunk, meta), error: fail });
encoder.configure({ codec: 'avc1.640028', width: 1080, height: 1920, framerate: fps, bitrate: 8_000_000 });

const session = scene.beginFrames({ width: 1080, height: 1920 });   // the frame, in device pixels
await session.settled();                                  // pictures on their way are in
for (let frame = 0; frame < 300; frame += 1) {
  const report = session.step(1 / fps);                   // advance and paint; throws if not painted
  const picture = new VideoFrame(canvas, { timestamp: Math.round(report.sceneTimeNs / 1000) });
  encoder.encode(picture, { keyFrame: frame % 60 === 0 });
  picture.close();
  while (encoder.encodeQueueSize > 4) {                   // the encoder paces the loop
    await new Promise((resolve) => encoder.addEventListener('dequeue', resolve, { once: true }));
  }
}
await encoder.flush();
session.end();                                            // the size, the knobs and the loop back
```

`beginFrames({ width, height, pixelsPerPoint?, temporalEffects? })` needs a loaded scene. It sizes the frame
as `setRenderSize` does, stops the loop, and from then on the page steps the scene itself. One session at
a time; `scene.frames` is the open one.

- **`session.step(dtSec)`** advances the scene by `dtSec` seconds and paints the frame in the same call,
  every time, the first step after `load` included. It answers `{ index, sceneTimeNs, pending }` and throws
  when no frame was painted. `dtSec` is a number above 0 and at most 0.1; anything else is a `RangeError`
  and the scene does not move.
- **`session.pending`, `await session.settled()`, `session.redraw()`.** A picture or a material may still
  be on its way when a frame is painted; `pending` counts them. Await `settled()` before the step, or,
  after a report with `pending` above 0, await it and `redraw()` the same state. `settled()` waits for
  decodes and downloads only, never for an animation frame or a timer, so it does not stall in a hidden
  window.
- **`session.end()`** puts the frame size, the page's render knobs and the loop back as they were.
- **The same frames twice.** A session switches off dithering, temporal anti-aliasing and dynamic
  resolution, so the same state and time give the same frame and two runs on one machine give the same
  frames. Frames from two different machines are not expected to be equal bit for bit. Without the
  dithering a dark gradient may show bands; `beginFrames({ …, temporalEffects: true })` keeps the scene's
  own settings.
- **What a session refuses.** `beginFrames` throws and changes nothing before `load`, while the WebGL
  context is lost, with a session already open, for a size `setRenderSize` refuses and while the scene
  hears sound (`detachAudio` first). While a session is open, `play`, `load` and attaching sound throw;
  inputs, triggers, the pointer and pictures work. A lost context closes the session.

What reading a frame costs depends on the platform: `new VideoFrame(canvas)` took 0.1 to 0.3 ms on a Mac
(Chromium, Apple M3 Pro) and 11 to 18 ms on Windows (Edge on Direct3D 11), where it copies the pixels.
Measure it on the machine that records.

### The three calls under it

```ts
scene.setRenderSize(1080, 1920);                        // the frame, in device pixels
for (let frame = 0; frame < 300; frame += 1) {
  const painted = scene.tick(1 / 30) || scene.renderNow({ neverSkip: true });   // advance and paint
  if (!painted) throw new Error(`frame ${frame} was not painted`);              // no frame to read
  // read the frame from the canvas here
}
scene.setRenderSize(null);                              // back to the CSS box × devicePixelRatio
```

- **The frame's size.** `setRenderSize(width, height, pixelsPerPoint = 1)` makes the drawing buffer exactly
  `width` × `height` device pixels, whatever the canvas' CSS size, a CSS `transform` on it and the screen's
  `devicePixelRatio`; `setRenderSize(null)` follows the canvas again, `renderSize` reads what is set. A size
  is taken as it is or refused with a `RangeError`, never rounded: a side that is not a whole number of at
  least 1, or one above what the WebGL context draws. It works before `load` and stays through `load`. The
  camera's aspect is the frame's; the pointer still speaks CSS pixels of the canvas, and a tap lands on what
  is drawn under it whatever the proportions of the canvas' CSS box (give the box the frame's proportions
  so the picture is not stretched).
- **Was the frame painted.** `tick(dt)` and `renderNow()` answer `true` when a frame was painted. `false`
  means the scene advanced all the same and nothing was drawn: nothing changed since the last frame, or
  the renderer asked to skip this one (of 300 `tick` calls in one task, 2 paint). `renderNow({ neverSkip:
  true })` paints it all the same, so `tick(dt) || renderNow({ neverSkip: true })` advances a loaded scene
  and paints it exactly once. With `neverSkip` the answer is `false` only when there is nothing to draw on:
  no scene loaded, the WebGL context lost, the scene disposed. A `tick` with no other after it is painted by
  itself two animation frames later, so a page that takes one step sees what it changed; `advance(script)`
  paints at once.
- **A still picture settles.** Screen-space reflections and temporal anti-aliasing read the frames painted
  before. After a change a scene with either paints a few frames more, though nothing moves: nine for the
  reflections, usually twenty-five to thirty-one for the anti-aliasing (120 at most). `tick` answers `true` for
  each of them, and `renderNow()` counts as a change. A frame session paints them inside its first `step` or
  `redraw`, which therefore takes longer; with `temporalEffects: true` it does not.
- **Reading the frame.** A browser clears the drawing buffer once it has shown the frame, so by default
  **read the frame in the task that painted it** (`drawImage`, `createImageBitmap`, `new VideoFrame(canvas)`);
  in a later task the canvas reads blank. To read it later, create the scene with
  `contextAttributes: { preserveDrawingBuffer: true }`: each frame then stays on the canvas until the next
  one is painted. A canvas takes this once, with its first WebGL context, so it is said at `create`.

The rule for a recorder, from the first step after `load` on: **a frame is valid only when its step
answered `true`.** After a `false` the canvas holds an earlier frame or a cleared buffer.

Without a session, `setRenderOverrides({ temporalEffects: false })` gives the same frames twice; with
dithering on (the default), two runs give the same pixels only when both paint the same sequence of frames.

## Hearing an input change

A page can hear the scene's inputs change instead of asking `getInputs()` every frame: a knob whose step the
scene works out, a value a drag writes, the page's own writes too, so one handler keeps the page in step
with the scene whoever changed it.

```html
<tride-scene src="/scenes/knob.trd" autoplay interactive observe-inputs></tride-scene>
```

```js
el.addEventListener('tride-input', (e) => {
  const { name, value, previous } = e.detail;
  if (name === 'wheel_step') click(value - previous);     // the direction and how many steps
});

const stop = el.scene.onInputChange(({ name, value, previous }) => { … });   // TrideScene; stop() ends it
```

- **What arrives.** After each tick, one change for every input whose value is not what it was after the
  tick before, `{ name, value, previous }`, in the scene's order of inputs: numbers, switches, choices,
  text, vectors, colours and rotations, computed inputs among them. Triggers have no value and are not
  reported; a picture input has its own `image.<input>` events.
- **Once per input per tick**, with the value the tick ended on: a step that moved three notches in one
  tick is one change, and `value - previous` is the count and the direction. A value written there and
  back within a tick is no change.
- **The page's own writes are reported** like any other change, by the tick after the `setInput`. A
  `setInput` made inside the handler lands in the next tick and comes back as a change of that tick: write
  back only when the value differs.
- **When.** After the frame, and after the tick's `tride-state` and `tride-event`.
- **Paid only while someone listens.** The scene compares its inputs only while `observe-inputs` is set or
  a handler is subscribed; without it `tride-input` never fires. Setting the attribute, subscribing and a
  load take the values as they stand, unreported: read the first values from `getInputs()`.
- **It stays** through a new `src` and a restored WebGL context. `advance` reports the changes of every
  tick of its script, each with the step that made it.

## The page's scroll

A scene does not know the page. It declares a plain number input — say `boost` — and the page **binds**
what it measures to it: how fast the page scrolls (`scroll-speed`, up or down alike, in screen heights per
second) or the scene's pass through the window (`scroll-position`, 0 as its top comes in at the bottom of
the window, 1 as its bottom leaves past the top).

```html
<tride-scene src="/hero.trd" autoplay bind-inputs='{"boost": "scroll-speed"}'></tride-scene>
<tride-scene src="/story.trd" autoplay
             bind-inputs='{"progress": {"source": "scroll-position", "from": [0.2, 0.8], "to": [0, 1]}}'></tride-scene>
```

A binding maps the source's range `from: [a, b]` onto the input's `to: [c, d]`, clamped (by default the
speed `[0, 2]` and the pass `[0, 1]`, onto `[0, 1]`). From JavaScript: `el.bindInput('boost',
'scroll-speed', { to: [0, 2] })`, `el.unbindInput('boost')`. Every scene the tag loads gets the bindings;
a bound input belongs to its source — `el.setInput` on it throws until it is unbound — and a binding the
scene refuses is a `tride-problem`. While a scroll source is bound the tag listens to the window's
`scroll` and `resize` passively (wheel, trackpad, swipe, keyboard and smooth-scroll libraries alike) and
never cancels them. Off screen the loop pauses — as soon as no pixel of the tag shows — and resumes by
itself; a tag several screens tall plays while any part of it is on screen.

## Sound the scene hears

A scene can move to the music the page plays: its Sound effectors and Sound fields, and any property it
binds to `audio.<input>.<probe>` (bloom strength, a scale, a colour), follow the sound. No microphone, no
permission. On `<tride-scene>` and `TrideScene`, `attachAudioTrack(source)` plays a file the browser decodes
whole (about 23 MB a stereo minute: play long mixes through an element); `attachAudioMedia(element)` hears an
`<audio>` / `<video>`, radio included (another origin: CORS and `crossorigin="anonymous"`); `detachAudio` stops.

```js
const track = await el.attachAudioTrack('/music/focus.mp3');   // input "music"
playButton.addEventListener('click', () => track.play());       // browsers start sound on a click
```

## Pictures from the page

A scene can show the page's own picture — the user's photo, an avatar, a product shot — in the places
its author marked. In Tride Editor the author adds an **image input** (a binding of kind `image`, e.g.
`photo`) and binds it to the picture of an Image Texture; the picture already standing there is the
**placeholder**. The scene shows the placeholder until the page hands a picture over, and again when the
picture fails. The picture is the page's: it is never written into a `.trd`.

```js
const el = document.querySelector('tride-scene');

// A file the user picked: say "loading" before the bytes arrive, then hand the file over.
pickButton.addEventListener('click', () => {
  el.imageLoading('photo');                  // the scene sees 'loading'; the picture shown stays
  picker.click();
});
picker.addEventListener('change', async () => {
  const outcome = await el.setImage('photo', picker.files[0]);   // 'loaded' | 'failed' | 'superseded'
  if (outcome === 'failed') showRetry();     // the placeholder is back
});

// Or a URL (another origin must allow it with CORS), or the file's bytes (ArrayBuffer, Uint8Array).
await el.setImage('photo', 'https://cdn.example.com/gift/photo.jpg');

el.addEventListener('image.photo', (e) => {
  // e.detail: { status: 'empty' | 'loading' | 'loaded' | 'failed', revision, width, height, reason? }
  spinner.hidden = e.detail.status !== 'loading';
});

el.clearImage('photo');                      // no picture: the placeholder shows
```

| Method | What it does |
|---|---|
| `setImage(name, source)` | `source` is a `Blob` / `File`, the file's bytes (`ArrayBuffer`, `Uint8Array`) or a URL. Resolves `'loaded'` (the scene shows it from its next step), `'failed'` (the placeholder shows) or `'superseded'` (a later call for the same input came first: the scene never saw this picture, there is nothing to show) |
| `imageLoading(name)` | A picture is on its way and the page has no bytes yet (its own picker, a download): the scene sees `loading`, the picture shown stays |
| `clearImage(name)` | The input has no picture: the placeholder shows |
| `setImagePixels(name, pixels)` | The picture as RGBA pixels, in this call: `{ width, height, data }`, or an `ImageData` as it is (see "A picture as pixels") |

- **What the scene sees.** The input's status — `empty`, `loading`, `loaded`, `failed` — is a binding
  the scene's state machine reads (a transition on `bindings.photo == 'loaded'`, say). Every change also
  comes as the event `image.<input>`: in `tride-event` and on the tag as a DOM event of that name, with
  `status`, `revision`, `width` × `height` (the picture shown; `0 × 0` when none) and, for `failed`, the
  `reason`.
- **Fill or fit is the scene's.** The Image Texture frames the picture as its author set it: `stretch`
  (the default — the picture is stretched over the placeholder's place), `fill` (the placeholder's
  proportions, filled whole, the picture cropped around its centre) or `fit` (the whole picture, the
  margins in the Image Texture's edge mode, e.g. black). The page passes any size; nothing to crop.
- **Size and formats.** JPEG, PNG and WebP (whatever the browser decodes). The browser decodes off the
  main thread, turns the picture by its EXIF orientation and scales it down to 2048 px on the long side,
  the proportions kept; colours are converted to sRGB.
- **A replacement keeps the old picture** on screen while it loads: no flash of the placeholder. The
  latest call for an input wins.
- **One picture, several places.** An input bound to several Image Textures is decoded once.
- **Failures.** A URL that does not load (network, HTTP error, no CORS) or bytes that do not decode
  resolve `'failed'`; `tride-problem` and the console say why once. A name that is not an image input of
  the scene is a mistake in the page, not a failed picture: `setImage` rejects with
  `{ kind: 'image.input', message }`, `imageLoading` and `clearImage` throw, and nothing changes — the
  same rule as on iOS and Android.
- **The tag keeps the picture** for every scene its `src` loads, and a `setImage` before the scene is
  ready settles once it is. A scene with no such image input lets the picture go and fires a
  `tride-problem`. `TrideScene` has the same methods.

### A picture as pixels

A page that already holds the pixels (a screen it draws itself, a frame of a stream, a 2D canvas) hands
them over as they are, with no file in between:

```js
// 72×16 RGBA, rows top to bottom; the page's own buffer.
el.scene.setImagePixels('front', { width: 72, height: 16, data: frontPixels });

// From a 2D canvas: an ImageData fits as it is.
el.setImagePixels('photo', context.getImageData(0, 0, 160, 80));
```

- **The pixels.** `{ width, height, data }`: `data` is a `Uint8Array` or a `Uint8ClampedArray` of
  `width × height × 4` bytes, RGBA, straight (not premultiplied) alpha, sRGB, rows top to bottom, each side
  1 to 2048. Nothing is scaled, turned or colour managed: that is `setImage`, which decodes a file.
- **In this call.** `setImagePixels` returns nothing and waits for nothing. The bytes are copied, so the
  page may write on in its buffer at once. The input is `loaded` at once (never `loading`), and one
  `image.<input>` event follows each call.
- **When it is on screen.** In the frame of the next `tick` of 1/60 s or longer, or of `tick(0)` (right after
  `load` the GPU may still be busy: two animation frames later then). The scene
  takes the page's input at its 60 steps a second, so a loop that ticks faster shows the picture one or
  two ticks later; `renderNow()` alone moves no time and does not show it. In a frame session `step` is
  that tick.
- **A wrong call throws at once** and changes nothing: `{ kind: 'image.input', message }` for a name that is
  not an image input, a side outside 1 to 2048 or not a whole number, `data` that is not 8-bit or not
  `width × height × 4` bytes. There is no `'failed'` here: nothing is fetched or decoded.
- **With `setImage`.** The latest call for an input wins either way: a file still decoding when the
  pixels arrive ends `'superseded'`; a file after pixels loads over them; `clearImage` brings the
  placeholder back.
- **Pixels from a 2D canvas were premultiplied on the way**: a transparent pixel comes back black. Opaque
  colours are exact.
- **On `<tride-scene>`**, while the scene loads, the call waits for it and a wrong one is a
  `tride-problem`; the tag keeps its copy for every scene it loads next.
- **Cost.** About 0.03 ms a call for 72×16 pixels (Chromium on an Apple M3 Pro), against 1.5 to 2.7 ms of
  the page's main thread to make and decode a PNG of the same picture. A large picture every tick is a
  copy of `width × height × 4` bytes each time (16 MB at 2048 × 2048).

## Transparent background

A scene whose environments show nothing somewhere (the editor's Environment group is empty, every
environment is hidden, or the shown ones are see-through) has a transparent background: the page under
`<tride-scene>` shows through. The page needs nothing for it. The player always makes its canvas with
`alpha: true` and `premultipliedAlpha: true`, and the tag's style sheet sets no background; keep the
element and its parents free of a background you do not want to see. A canvas given to
`TrideScene.create` must be one nothing has drawn on: a canvas keeps the context it was first made with.
An opaque scene draws every pixel of its canvas, as before.

What a transparent background changes:

- depth of field is off (one warning);
- bloom glows only inside the objects' outlines; vignette and fog fall on the objects only;
- glass shows the scene's environments as it would over an opaque background (the bottom shown
  environment at full opacity), not the page;
- a scene whose shown opacity is keyed or driven by an input is transparent all the time, even while
  that opacity is 100 %.

A frame session (see «Frame by frame») of a transparent scene gives frames with alpha, premultiplied,
as the canvas holds them.

## Requirements and size

- WebGL2 (without it `tride-error` says "WebGL2 is not available"). Tested in Chrome and Safari on macOS and in Edge and Firefox on Windows; mobile browsers
  should work but are not tested.
- WebAssembly SIMD: Safari and iOS Safari 16.4 or later, Chrome and Edge 91 or later, Firefox 110 or later. In an older
  browser `<tride-scene>` shows its error state and `tride-error` says "This browser lacks WebAssembly SIMD; Tride needs
  Safari / iOS 16.4+, Chrome / Edge 91+, Firefox 110+"; the headless `TrideScene` rejects with the same words.
- On Windows, browsers compile shaders for Direct3D 11, so the first open of a scene takes longer
  there: a scene with a few node materials is ready in ~9 s in Edge with an empty shader cache; later opens use the browser's
  cache.
- Before the first frame the page downloads ~4.2 MB gzipped for a scene without text (the lite runtime
  ~2.9 of it) and ~4.7 MB for a scene with text (the full runtime ~3.3), the player's JS and Filament
  included; with brotli ~2.9 / ~3.3 MB. A scene adds its own size, often most of it the compiled shaders of
  its node materials (~2 MB for a scene with several). A server with gzip / brotli for `.wasm`, `.js` and `.trd` makes the first load
  noticeably faster.
- A scene saved by Tride 0.17 or later does not open in a 0.16.x player ("newer format": update
  Tride): the scene's environments are stored as a list since 0.17. Scenes of 0.16 and earlier open
  in 0.17 with the look they had.
- From 0.26 a picture in a scene file larger than 4096 px on a side is not drawn (`setImage` scales its own).
  The editor of 0.26 makes such a picture smaller when the scene is opened: open it there and export it again.
- A scene opens in the player of the same release and newer. In an older player, a scene from a newer
  editor that uses something the player does not know does not open ("newer format": update Tride); any
  other scene from a newer editor opens with a warning that part of it may not show. Take the editor from
  the release with the same number in `tride-editor`.
