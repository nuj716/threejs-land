# CLAUDE.md

Guidance for AI assistants working in this repository.

## Overview

`threejs-land` is a small **Astro** static site whose single page renders an
interactive **Three.js** GLTF model viewer. The viewer loads a `.glb` model,
lights it with a selectable HDR environment map, and exposes runtime controls
for the environment and material properties. The site is built statically and
deployed to **GitHub Pages** at `https://nuj716.github.io/threejs-land`.

## Tech stack

- **Astro** `^4.16.13` — static site framework (TypeScript, `astro/tsconfigs/base`)
- **Three.js** `^0.170.0` (+ `@types/three`) — WebGL rendering
- **gsap** `^3.12.5` — tweening (used for the "spin" debug action)
- **lil-gui** `^0.20.0` — debug UI panel

There is no test suite and no linter/formatter config. `astro check` is the
only type-checking path.

## Commands

Run from the repo root:

| Command                | Action                                             |
| :--------------------- | :------------------------------------------------- |
| `npm install`          | Install dependencies                               |
| `npm run dev`          | Start dev server at `http://localhost:4321`        |
| `npm run build`        | Build the production site to `./dist/`             |
| `npm run preview`      | Preview the built site locally                     |
| `npm run astro check`  | Type-check the project                             |

## Architecture

The page is a thin Astro shell around one client-side component:

```
src/pages/index.astro        Route "/" — renders <Layout><GltfViewer /></Layout>
  └─ src/layouts/Layout.astro   HTML skeleton, global CSS, <slot />
       └─ src/components/GltfViewer.astro   The entire viewer (markup + CSS + client <script>)
```

**Nearly all logic lives in the client `<script>` of
`src/components/GltfViewer.astro`**, in a `ModelViewer` class instantiated on
`DOMContentLoaded`. Its responsibilities:

- **`init()`** — creates the `Scene`, `PerspectiveCamera`, `WebGLRenderer`, and
  `OrbitControls` (with damping); loads the initial env map and the model; then
  builds a hidden `lil-gui` debug panel.
- **`loadEnvironmentMap(type)`** — loads an `.hdr` via `RGBELoader`, sets it as
  both `scene.environment` and `scene.background` (equirectangular mapping),
  then calls `updateMaterials()`.
- **`loadModel()`** — loads the `.glb` via `GLTFLoader`, collects unique
  materials, then **centers** the model (via `Box3`) and **scales** it so its
  largest dimension fits a fixed size (`3 / maxDim`).
- **`setupEventListeners()`** — wires the DOM control inputs to renderer/material
  updates and handles window resize.
- **`animate()`** — the `requestAnimationFrame` render loop (updates controls,
  renders the scene).

Toggle the `lil-gui` debug panel at runtime by pressing **`s`** (it is built
hidden and closed by default). The panel tweaks model elevation, visibility, and
a GSAP "spin".

## Project structure

```
src/
  pages/index.astro          Entry route; imports and renders GltfViewer
  layouts/Layout.astro       Page <html> skeleton + global styles
  components/
    GltfViewer.astro         The viewer — markup, scoped CSS, and the ModelViewer client script
    Card.astro               UNUSED (its import is commented out in index.astro)
  env.d.ts                   Astro type references
public/
  models/
    ox_boy.glb               The model that is actually loaded
    insanity_weapon.glb      UNUSED
  envmaps/
    studio.hdr sunset.hdr garden.hdr city.hdr   Selectable environments
  favicon.svg
astro.config.mjs             site / base / build.assets config
.github/workflows/astro.yml  GitHub Pages build + deploy
```

## Conventions & gotchas

1. **Runtime asset URLs are hardcoded with the `/threejs-land/` base path.**
   `loadEnvironmentMap` and `loadModel` in `GltfViewer.astro` fetch literal
   paths like `/threejs-land/envmaps/studio.hdr` and
   `/threejs-land/models/ox_boy.glb`. They do **not** use
   `import.meta.env.BASE_URL`. Consequences:
   - Any **new** runtime-loaded asset must include the `/threejs-land/` prefix
     or it will 404 on GitHub Pages.
   - If you change `base` in `astro.config.mjs`, you **must** update these
     hardcoded strings too.
2. **Three.js addons** are imported from `three/examples/jsm/...`
   (`GLTFLoader`, `OrbitControls`, `RGBELoader`).
3. **Renderer color/tone conventions**: output is `SRGBColorSpace` with
   `ACESFilmicToneMapping`. The "Environment Intensity" slider maps to
   `renderer.toneMappingExposure` (not a light intensity).
4. **Material tweaks only affect `MeshStandardMaterial`.** The
   metalness/roughness/color handlers and env-map assignment are guarded by
   `instanceof THREE.MeshStandardMaterial`; other material types are ignored.
5. **DOM IDs are the contract between markup and script.** Control elements
   (`model-canvas`, `loading`, `environment-select`, `env-intensity`,
   `metalness`, `roughness`, `material-color`) are looked up by
   `getElementById`. Keep the markup IDs and the script lookups in sync.

## Dependency security notes

GitHub Dependabot / `npm audit` reports a number of alerts for this repo.
Before acting on them, understand the scope:

- **All alerts are in Astro's build/dev-time toolchain** (`astro` itself plus
  transitive deps like `esbuild`, `rollup`, `vite`, `postcss`, `sharp`,
  `devalue`, `js-yaml`, `prismjs`, `picomatch`, `@babel/*`). The dependencies
  that actually ship to the browser — **`three`, `gsap`, `lil-gui` — have no
  alerts.**
- **The deployed site is static.** `astro build` emits plain HTML/JS to `dist/`
  and GitHub Pages serves those files; there is no Astro server, SSR,
  middleware, or `_image` endpoint at runtime. The majority of the `astro`
  advisories describe SSR/dev-server behavior that does not exist in this
  deployment, and the build-time deps only process this repo's own trusted
  source. Practical risk to the live site is therefore low.
- **`npm audit fix` does not resolve them.** Even `--force` only moves
  `astro` 4.16.13 → 4.16.19, still within the flagged range. The advisories
  mark astro `<= 7.0.9` as affected, so the only clearing version is
  **astro `7.1.x`** — a two-major upgrade from the current `4.x`. Astro 5 and 6
  are still in the vulnerable range, so there is no safe single-step bump.

If you choose to remediate, treat it as a deliberate **Astro 4 → 7 major
upgrade** (config, content APIs, and integrations changed across v5/v6/v7):
bump `astro` in `package.json`, run `npm run build`, and fix breakages — do not
rely on `npm audit fix`.

## Deployment

`.github/workflows/astro.yml` builds and deploys to **GitHub Pages on every
push to `main`** (and can be run manually via `workflow_dispatch`). The workflow
passes `--site` and `--base` derived from the Pages configuration, which mirror
the `site` (`https://nuj716.github.io`) and `base` (`/threejs-land`) values in
`astro.config.mjs`. `build.assets: 'assets'` emits hashed assets under
`assets/` instead of the default `_astro/`.
