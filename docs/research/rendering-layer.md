# Research: rendering layer and UI layer

_Researched 2026-12-09. Versions: three 0.187.0 (r187), @react-three/fiber 9.8.2, @react-three/drei 10.7.9, react/react-dom 19.3.1, preact 11.3.0, solid-js 2.0.5, svelte 5.60.2, lit 3.3.3._

## Question

1. What sits on top of three.js: plain (vanilla) three.js, or react-three-fiber (R3F) plus drei?
2. What drives the non-3D UI (menus, track picker, HUD, results): vanilla DOM/TS, React, or something lighter (Preact, Solid, Svelte, Lit)?

Context: the game is turn-based. The engine is pure and deterministic and never depends on rendering. Each Step the camera re-frames from speed (ADR 0003). Touches raycast onto the ground plane. The Reach Area is a GLSL ground-plane shader. The Aim arrow, coast line and labels are a fixed-pixel 2D overlay projected from world points. The prototype (`prototypes/camera/index.html`) does all of this with about 30 three.js classes and no framework.

## TL;DR recommendation

- **3D: vanilla three.js** (npm `three`, named imports, `WebGLRenderer`), wrapped in one thin `Renderer` module that takes engine state in and draws. Do not use R3F or drei.
- **UI: vanilla TypeScript DOM** for the handful of screens, with Preact as the planned escape hatch if the UI grows. Do not use React.
- Why: R3F + React more than doubles the 3D bundle (measured **317 KB gzip vs 135 KB**). It adds a reconciler and render loop that a turn-based game doesn't need. Its major versions have churned fast (v9 required React 19; v10 beta makes WebGPU the default and moves GLSL `ShaderMaterial` users to a `/legacy` entry). And the hard logic (framing solver, raycast, overlay projection) is pure math that is easier to unit-test outside any component tree.

## Options compared

Bundle sizes were measured by me (method under "Bundle size" below). They are minimal "hello world" builds, so treat them as floors.

| Option | min | min+gzip | Testing story | Churn / agent fit (judgement unless cited) | Architecture fit |
|---|---|---|---|---|---|
| three.js, prototype's ~30 named imports | 546 KB | **135 KB** | Math classes run in Node; pixels need a real browser | Stable core API; deprecations last 10 releases | Direct: one render call per Step |
| three.js, whole namespace | 749 KB | 190 KB | same | same | same |
| R3F 9 + React 19 + three | 1,158 KB | **317 KB** | `@react-three/test-renderer` checks the scene graph in Node | v8→v9→v10 in about 2 years; React pinned `<19.4` | A per-frame loop by default; framing logic ends up in hooks |
| R3F + drei (`Html`, `Line`, `PerspectiveCamera`) | 1,187 KB | 327 KB | same | drei 10 follows R3F 9 | `Html` overlay is DOM-per-label, not one canvas |
| React 19 DOM alone (UI) | 223 KB | 69 KB | Testing Library | Large training corpus | Overkill for about 5 screens |
| Preact 11 + hooks | 13 KB | 5.6 KB | `@testing-library/preact` | React-like API | Good |
| Lit 3 | 15 KB | 5.8 KB | Web Test Runner / Vitest browser | Stable | Good |
| Solid 2 + `@solidjs/web` | 33 KB | 13.6 KB | Vitest | 2.0 is a new major; less training data | Good |
| Svelte 5 (compiled counter) | 57 KB | 21 KB | Vitest | Needs a compiler plugin; runes are new syntax | Good |
| Vanilla DOM | ~0 | ~0.1 KB | Vitest + jsdom / Playwright | Universal | Good at this scope |

## Bundle size and mobile performance

**Method.** I installed each package from npm into a scratch folder and bundled a minimal entry with esbuild 0.28.2 (`--bundle --minify --format=esm`, `NODE_ENV=production`, `browser,production` conditions). I then measured `gzip -9`. Entries:
- three: the exact named imports the camera prototype uses, and `import * as THREE`.
- R3F: `<Canvas>` with one mesh plus `useFrame`/`useThree`.
- drei: the same `<Canvas>` plus `Html`, `Line` and `PerspectiveCamera`.
- UI libraries: a counter button.

These are not bundlephobia figures. Bundlephobia measures a package's entry point alone, not a real app. Vite's production build uses Rollup, so absolute numbers will differ slightly, but the ratios hold.

**three.js tree-shaking is shallow.** three ships an ES module build and marks only `./src/nodes/**/*` as having side effects ([package.json](https://github.com/mrdoob/three.js/blob/dev/package.json)). In practice `WebGLRenderer` pulls in the shader-chunk library and most of the renderer. The prototype's imports still cost 135 KB gzip, against 190 KB for everything: tree-shaking saves about 30%, not 90%. Addons (controls, loaders) live in `three/addons/` and are imported separately ([three.js installation manual](https://github.com/mrdoob/three.js/blob/dev/manual/pages/installation.html)), so they cost nothing unless used.

**R3F defeats three's tree-shaking in v9.** R3F 9's ESM build does `import * as THREE from 'three'` (seen in `dist/react-three-fiber.esm.js` of 9.8.2), so the whole namespace ships. The docs say a granular catalogue via `extend` "enables tree-shaking" ([R3F Canvas docs](https://r3f.docs.pmnd.rs/api/canvas)). But the default entry I measured still pulled all of three in. R3F also brings its own dependencies: zustand, scheduler, its-fine, suspend-react, react-use-measure, and `buffer` ([npm metadata](https://registry.npmjs.org/@react-three/fiber/latest)). Net: R3F + React adds about **182 KB gzip** over vanilla three with named imports. About 58 KB of that is R3F itself; the rest is react-dom and the full three namespace.

**Why it matters on mid-range Android.** V8's guidance is that "the dominant costs of processing scripts are now download and CPU execution time". It says a median phone takes "3–4× longer" than a high-end one to execute the same JS, and to split bundles that exceed "~50–100 kB" ([V8 blog, The cost of JavaScript 2019](https://v8.dev/blog/cost-of-javascript-2019)). Vanilla three is already above that threshold. Adding about 180 KB more gzip (about 610 KB more minified JS to parse) makes first load slower on exactly the phones this game targets.

**Runtime per frame.** _Judgement:_ in a turn-based game, steady-state frame cost is dominated by the GPU draw, which is the same either way. R3F's runtime overhead appears mainly when React re-renders. R3F's own docs say fast updates should be done "by mutation" in `useFrame` and not via `setState` ([R3F pitfalls](https://r3f.docs.pmnd.rs/advanced/pitfalls)). In other words, the performant path in R3F is imperative three.js code inside a hook. R3F's `frameloop` defaults to `always` ([Canvas docs](https://r3f.docs.pmnd.rs/api/canvas)). `demand` mode renders only on prop changes, but "if anything in the tree _mutates_ props, then React cannot be aware of it and the display would be stale", so you must call `invalidate()` ([R3F scaling performance](https://r3f.docs.pmnd.rs/advanced/scaling-performance)). Vanilla code just calls `renderer.render()` while the 0.35 s follow-lag tween runs and stops afterwards. That is the same battery saving with no hidden rules.

## Testability

**Engine (state + move → state).** This doesn't depend on the choice. It is pure TypeScript tested with Vitest in its default Node environment ([Vitest environments](https://vitest.dev/guide/environment)). Neither option touches it, and ADR 0003 already says "the camera is presentation only: it never feeds the deterministic engine".

**Camera framing, raycast and overlay projection.** These are the riskiest presentation logic. three's math classes (`Vector3.project`, `Raycaster`, `Plane`, `PerspectiveCamera.updateProjectionMatrix`) are plain JS with no WebGL context. They can be unit-tested in Node with vanilla three: for example, given speed v, the far tip of the Reach Area projects within 10 m of the top edge. _Judgement:_ in R3F the same logic tends to live inside `useFrame`/`useThree` hooks, and has to be pulled back out into pure functions to test it well. At that point R3F is only a mounting layer.

**Scene graph.** `@react-three/test-renderer` captures the R3F scene graph "without the need for webgl & browser" and supports `fireEvent` and `advanceFrames` ([README](https://github.com/pmndrs/react-three-fiber/blob/master/packages/test-renderer/README.md), [R3F testing docs](https://r3f.docs.pmnd.rs/api/testing)). That is a real R3F advantage. With vanilla three you can get the equivalent by building the scene in Node and inspecting `scene.children` (no renderer needed). The README also labels the package experimental.

**Pixels and touch.** For either option, use Playwright with a device descriptor. Its registry sets viewport, `isMobile` ("whether the meta viewport tag is taken into account and touch events are enabled") and `hasTouch` ([Playwright emulation](https://playwright.dev/docs/emulation)). Vitest browser mode (providers `playwright`, `webdriverio`, `preview`) runs component tests in a real browser ([Vitest browser mode](https://vitest.dev/guide/browser/)).

**Headless WebGL caveat.** Headless/GPU-less Chromium renders WebGL through SwiftShader, which "runs purely on the CPU". Automatic fallback to it "has been deprecated", and "WebGL context creation will soon fail instead of falling back" unless the browser is launched with `--enable-unsafe-swiftshader` ([Chromium SwiftShader doc](https://chromium.googlesource.com/chromium/src/+/main/docs/gpu/swiftshader.md)). Plan for that flag in CI. Expect screenshot diffs to vary between SwiftShader and real GPUs, so keep pixel tests coarse and put precise checks in the Node math tests.

## Agent ergonomics and churn

**three.js.** Releases are frequent: 14 releases from r174 (2025-02-27) to r187 (2026-10-30) ([GitHub releases](https://github.com/mrdoob/three.js/releases)). Every release has breaking-change notes, but recent ones are concentrated in WebGPU/TSL, PBR lighting, loaders and addons ([Migration Guide](https://github.com/mrdoob/three.js/wiki/Migration-Guide)). The guide says deprecation warnings "last for 10 releases" and recommends upgrading "in increments of 10". The APIs this game uses (`WebGLRenderer`, `PerspectiveCamera`, `BufferGeometry`, `ShaderMaterial`, `Raycaster`, `InstancedMesh`) have not appeared in recent breaking notes. _Judgement:_ the usual failure mode is agents emitting long-removed APIs (for example the old `Geometry` class, or a CDN `r128` script tag like the prototype's). Pinning the version and a lint/type check catches it.

**R3F.** Three majors in about two years:
- v9 is "a compatibility release for React 19". It removed or renamed public types (`MeshProps` → `ThreeElements['mesh']`, the global JSX namespace → the `ThreeElements` interface, Canvas `Props` → `CanvasProps`). It changed the `gl` prop signature and texture colour management ([v9 migration guide](https://r3f.docs.pmnd.rs/tutorials/v9-migration-guide)).
- v9.8.2 pins `react >=19 <19.4` as a peer dependency ([npm metadata](https://registry.npmjs.org/@react-three/fiber/latest)), so React minor upgrades are gated on R3F.
- v10 (alpha 2026-01-17, beta 1 on 2026-12-05) makes `WebGPURenderer` the default `<Canvas>`. Existing WebGL code moves to `@react-three/fiber/legacy`, and "A GLSL material on a WebGPU canvas logs a warning pointing at `/legacy`" ([v10.0.0-alpha.6 notes](https://github.com/pmndrs/react-three-fiber/releases/tag/v10.0.0-alpha.6), [v10.0.0-beta.1 notes](https://github.com/pmndrs/react-three-fiber/releases/tag/v10.0.0-beta.1)). Our Reach Area is a GLSL `ShaderMaterial`, so we would land on the legacy path of a framework that has just been re-centred on WebGPU.

_Judgement:_ agents' training data mixes R3F v7/v8/v9 idioms and type names, and drei's helpers hide behaviour (`Html` positions DOM nodes per frame; camera components with `makeDefault`). Agents usually produce code that runs, but camera framing and input bugs then sit behind a reconciler. With vanilla three, the code an agent writes is the code that runs.

**UI libraries.** _Judgement:_ React has the deepest training corpus. Preact uses the same API ("Fast 3kB alternative to React with the same modern API", [preactjs.com](https://preactjs.com/)), so agents' React knowledge transfers. Lit is about "5 KB (minified and compressed)" on web-component standards ([lit.dev](https://lit.dev/)). Solid 2.0 has just moved its DOM renderer to a separate `@solidjs/web` package (solid-js 2.0.5 no longer exports `solid-js/web`; verified while bundling), which is the kind of churn that trips agents up. Svelte 5 needs a compiler plugin and uses runes syntax. Vanilla DOM has no churn at all.

## Fit with the architecture

- **Turn-based.** The world changes once per Step, plus a 0.35 s follow-lag tween and the Aim drag. A declarative scene graph pays off when many objects change independently over time. Here, one function `draw(state, aim, camera)` plus a short tween loop is the whole render cycle (_judgement_).
- **Framing solved from speed every Step.** This is a pure function (speed, Reach Area, zoom, viewport) → camera pose. With vanilla three it is called directly. With R3F it would be called from `useFrame` and written to `camera` by mutation anyway (per [R3F pitfalls](https://r3f.docs.pmnd.rs/advanced/pitfalls)).
- **Touch → ground raycast, fine-drag gain on the ground plane.** The prototype uses `Raycaster` + `Plane` against a 2D overlay canvas with `touch-action:none`. R3F's pointer events raycast against meshes and need a hit mesh for the ground. That is possible, but the custom gain and the 70 px thumb offset are easier on raw pointer events (_judgement_).
- **Fixed-pixel 2D overlay.** The prototype projects world points with `Vector3.project` and draws on a 2D canvas. drei's `Html` creates DOM nodes per label instead. That is a different technique, and not obviously better for an arrow and dashed line that must stay crisp.
- **Small scope** (a few tracks, picker, HUD, minimap, results). The minimap is already a 2D canvas in the prototype. HUD values change once per Step. Vanilla DOM with a few `render*()` functions and `textContent` updates covers this (_judgement_).

## Recommendation

**Vanilla three.js for 3D, vanilla TypeScript DOM for UI.**

Shape:
- `engine/`: pure, Vitest in Node.
- `view/camera.ts`: pure framing solver, tested in Node using three's math classes.
- `view/renderer.ts`: owns `WebGLRenderer`, scene and render-on-demand loop; imports named three classes only.
- `view/overlay.ts`: 2D canvas, projection.
- `input/`: pointer → ground point.
- `ui/`: DOM screens.
- Playwright with a mobile device profile and `--enable-unsafe-swiftshader` for smoke and coarse screenshot tests.

Rationale:
1. About 135 KB gzip baseline instead of about 317 KB, on mid-range phones where parse and execute time dominate.
2. The prototype's approach carries over directly.
3. Less version coupling (three only, not three + React + R3F + drei).
4. The riskiest logic stays in pure functions that agents can test.

**What would change this:**
- **Adopt Preact (not React) for UI** if the UI grows past about 5 screens, or gains settings/forms, a level editor, or nested stateful lists. Hand-written DOM syncing becomes a bug source at that point. Cost: about 6 KB gzip.
- **Reconsider R3F** if the 3D scene becomes content-heavy: many independently animated, data-driven objects, loaded glTF assets with drei loaders/controls, or a track editor. Wait until R3F v10 is stable and its WebGL `/legacy` story has settled. Re-measure the bundle, since the v10 notes say "R3F's core no longer imports three.js at all", which may improve tree-shaking.
- **Re-measure** if three.js's WebGL renderer is deprecated in favour of `WebGPURenderer`. That would affect the GLSL Reach Area shader under either option.

## Sources

- three.js package.json (exports, sideEffects): https://github.com/mrdoob/three.js/blob/dev/package.json
- three.js installation manual (npm + Vite, addons): https://github.com/mrdoob/three.js/blob/dev/manual/pages/installation.html
- three.js Migration Guide (breaking changes, 10-release deprecation): https://github.com/mrdoob/three.js/wiki/Migration-Guide
- three.js releases (r174–r187 dates): https://github.com/mrdoob/three.js/releases
- R3F Canvas API (frameloop, defaults, `extend` tree-shaking): https://r3f.docs.pmnd.rs/api/canvas
- R3F pitfalls (mutate in useFrame): https://r3f.docs.pmnd.rs/advanced/pitfalls
- R3F scaling performance (`frameloop="demand"`, invalidate): https://r3f.docs.pmnd.rs/advanced/scaling-performance
- R3F v9 migration guide: https://r3f.docs.pmnd.rs/tutorials/v9-migration-guide
- R3F v10 alpha.6 / beta.1 release notes: https://github.com/pmndrs/react-three-fiber/releases/tag/v10.0.0-alpha.6 , https://github.com/pmndrs/react-three-fiber/releases/tag/v10.0.0-beta.1
- R3F npm metadata (peer deps, dependencies): https://registry.npmjs.org/@react-three/fiber/latest
- R3F testing docs and test-renderer README: https://r3f.docs.pmnd.rs/api/testing , https://github.com/pmndrs/react-three-fiber/blob/master/packages/test-renderer/README.md
- V8, The cost of JavaScript in 2019: https://v8.dev/blog/cost-of-javascript-2019
- Vitest environments and browser mode: https://vitest.dev/guide/environment , https://vitest.dev/guide/browser/
- Playwright emulation: https://playwright.dev/docs/emulation
- Chromium SwiftShader (headless WebGL, deprecation): https://chromium.googlesource.com/chromium/src/+/main/docs/gpu/swiftshader.md
- Preact: https://preactjs.com/
- Lit: https://lit.dev/
- Bundle measurements: local esbuild 0.28.2 builds on Node 22.23.5, entries as described under "Bundle size" (not committed).
