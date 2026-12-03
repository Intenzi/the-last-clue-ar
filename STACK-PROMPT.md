PROMPT — build a marker-based WebAR game on the MindAR + Three.js stack

You are building a mobile WebAR game that runs in a phone browser with no app install.
Follow this stack exactly. Every pin below exists because the obvious alternative fails
silently, so do not "upgrade" anything.

## Stack

- Three.js **0.136.0**, UMD builds, plain `<script>` tags (no bundler, no modules):
  - https://cdn.jsdelivr.net/npm/three@0.136.0/build/three.min.js
  - https://cdn.jsdelivr.net/npm/three@0.136.0/examples/js/loaders/GLTFLoader.js
  - https://cdn.jsdelivr.net/npm/three@0.136.0/examples/js/controls/OrbitControls.js
- MindAR as the **UMD** bundle, NOT the npm `dist` file:
  - https://cdn.jsdelivr.net/gh/hiukim/mind-ar-js@1.1.5/dist/mindar-image-three.prod.js
- Single static `index.html` plus an `assets/` folder. No build step. Host on any static
  HTTPS host (GitHub Pages is fine).

### Why these exact pins — do not deviate

1. `mind-ar@1.2.x/dist/*.js` is compiled as an **ES module**. In a plain `<script>` tag it
   fails to execute and `window.MINDAR` stays `undefined`, surfacing as
   "Cannot read properties of undefined (reading 'IMAGE')". The `gh/hiukim` 1.1.5 build
   is UMD and defines `window.MINDAR.IMAGE.MindARThree`.
2. MindAR bundles its **own** copy of Three.js (r136). If you load GLTFLoader or
   OrbitControls from a different Three version, the loader builds objects with the wrong
   internal classes and the renderer silently draws nothing — the model loads, no errors,
   nothing on screen. Every Three tag must be `0.136.0`.
3. Camera capture requires a **secure context**. `file://` and plain `http://` (including a
   LAN IP) will not open the camera on Android or iOS. Deploy over HTTPS or you will debug
   a permission problem that is actually a transport problem.

## Tracking markers

MindAR uses image targets, not SLAM. You must compile the target images first:

```js
const compiler = new MINDAR.IMAGE.Compiler();
await compiler.compileImageTargets(imageElements, (p) => console.log(p + '%'));
const buf = compiler.exportData();      // Uint8Array -> save as targets.mind
```

Compile all marker images in one pass; the order becomes the anchor index
(`addAnchor(0)`, `addAnchor(1)` …). Run the compiler in a browser (it needs canvas), then
commit the resulting `.mind` file. Marker art must be high-contrast with big asymmetric
shapes and no repeating pattern. Print at A4, matte paper, never glossy.

## Coordinate frame (get this wrong and everything floats)

- The tracked card lies in the **XY plane**; **+Z points out of the card toward the camera**.
- The card is normalised so its width is **1.0 unit**. So 0.5 is half a card width and a
  point at `x = 0.6` is off the edge of the card but still on the desk plane.
- To stand a Y-up glTF prop on that plane:
  1. put it in an inner group and set `inner.rotation.x = Math.PI / 2` (its +Y becomes +Z),
  2. measure `new THREE.Box3().setFromObject(inner)` and scale so the largest dimension
     equals your target size in card units,
  3. re-measure, then set `inner.position.set(-center.x, -center.y, -box.min.z)` so it is
     centred and its lowest point touches the plane.
  Never hard-code a Z offset: compute it from the box, or any user-supplied asset will sink
  or hover.
- Flat decals (footprint, letter, stains) are quads facing +Z with no rotation, at
  `z ≈ 0.003`. Do not model them as geometry.
- MindAR writes the anchor matrix every frame. Call `scene.updateMatrixWorld(true)` before
  reading transforms for that frame.

## Renderer setup that makes PBR props look like objects rather than plastic

```js
renderer.outputEncoding = THREE.sRGBEncoding;
renderer.toneMapping = THREE.ACESFilmicToneMapping;
renderer.toneMappingExposure = 1.15;
```

Add an environment map. **Metallic PBR with no `scene.environment` renders near-black**, and
this is the single most common reason AR props look wrong. A zero-asset option: paint a small
canvas (dim room, one warm window, one cool bounce), mark it
`THREE.EquirectangularReflectionMapping`, then
`scene.environment = new THREE.PMREMGenerator(renderer).fromEquirectangular(tex).texture`.
Use `material.envMapIntensity` around 1.1–1.25.

Two r136 traps:
- `aoMap` requires `uv2`. Clone it: `if (g.attributes.uv && !g.attributes.uv2)
  g.setAttribute('uv2', g.attributes.uv.clone())`.
- Do **not** clamp `material.metalness` to a low number to compensate for the missing
  environment. Fix the environment instead; the clamp destroys real metal.

## Asset budget

- One `.glb` per prop, textures embedded, under ~1 MB each, ideally 4–8k triangles.
- Reject `.gltf` + separate `.bin` + texture folders, `.obj`, `.fbx` — require a single
  self-contained `.glb`.
- Normalise size at load from the bounding box, never from the exporter's units.
- Free CC0 sources that work for real PBR props: Poly Haven (models and textures),
  ambientCG (textures). Both need no account. Check the licence line per asset if you go
  anywhere else.

## Camera and failure handling

- MindAR calls `getUserMedia({ video: { facingMode: 'environment' } })`. That fails on
  laptops and desktops, which only expose a front camera.
- Wrap init in `try/catch` and on failure show a readable message with the error on screen,
  plus a retry. Never leave a black screen.
- A start can hang; add a watchdog (~45 s) that tears down and reports.

## Audio

- iOS blocks audio until a user gesture. The tap that starts the game must also unlock it:
  play every preloaded clip muted, pause it, reset `currentTime`, restore volume.
- Preload with `new Audio(url); audio.preload = 'auto'`.
- Treat a 404 as "this line has no audio": fall back to on-screen text, never throw.
- Speaking lines must not overlap — stop the current one before starting the next.

## Testing

- Headless Chrome can verify that GLBs parse, materials bind, and layout renders
  (SwiftShader gives you WebGL). Use it for asset and DOM checks.
- Headless **cannot** test camera tracking. Marker detection, plane alignment and perceived
  size must be verified on a real phone. Say so plainly rather than claiming it works.
- Cache-bust when testing deploys: `?v=n` on the URL, because static hosts cache for
  minutes.

## What to build

Deliver: markers printed from one compiled `.mind`, a single `index.html`, an `assets/`
tree, and a short README with the marker print sheet, the hosting steps, and the asset
naming convention. Interactive elements must be tappable at thumb size, and everything that
can fail (camera, model load, audio) must degrade to a visible message rather than silence.
