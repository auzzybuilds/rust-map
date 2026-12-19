# rust-map — 3D valley preview

[![CI](https://github.com/auzzybuilds/rust-map/actions/workflows/ci.yml/badge.svg)](https://github.com/auzzybuilds/rust-map/actions/workflows/ci.yml)
![Three.js](https://img.shields.io/badge/Three.js-0.160-000000?logo=three.js&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-blue.svg)

**An interactive 3D preview of a rust-tone rocky valley map, rendered in the browser with Three.js and WebGL.** The map is one GLB model; the page adds a sky shader, sun shadows, orbit camera controls and five preset viewpoints.

**Live preview:** <https://auzzybuilds.github.io/rust-map/>

## Controls

- Drag to orbit, scroll or pinch to zoom.
- Buttons along the bottom switch between **Tower**, **Overview**, **Comms mast**, **Wall** and **Top down** views.

![rust-map 3D valley preview](docs/preview.png)

## How it works

```mermaid
flowchart LR
    GLB["rust-map.glb<br/>(bundled map model)"] --> LOADER["GLTFLoader"]
    LOADER --> SCENE["Three.js scene<br/>shadows · sky shader · fog"]
    CAM["OrbitControls + 5 preset views"] --> SCENE
    SCENE --> CANVAS["WebGL canvas"]
```

- `index.html` is the entire application: an import map loads Three.js `0.160.0` and its `OrbitControls` and `GLTFLoader` add-ons from unpkg, then a module script builds the scene.
- The sky is a custom shader sphere with a gradient, sun glow and procedural clouds. Fog, a directional light with 2048×2048 shadow map, and a hemisphere light give the valley its depth.
- The camera uses damped `OrbitControls` and clamps distance and polar angle so the map stays in frame.
- `rust-map.glb` (30.7 MB) is stored in this repository. `.github/workflows/deploy.yml` checks that it is present, uploads the site with `actions/upload-pages-artifact` and deploys to GitHub Pages. Deploys do not depend on an external file host.

## Preview locally

```bash
# The repository already includes rust-map.glb; serve the folder over HTTP.
python3 -m http.server 8080
# open http://localhost:8080
```

## Tests and CI

The CI workflow (`ci.yml`) checks that the page contains the expected title, import map, canvas mount, view buttons and model loader reference, and that every link in this README returns HTTP 200. The deploy workflow runs on pushes to `main` and on manual dispatch.

## Limits

- The GLB is 30.7 MB and loads when the page opens; on slow connections the loading screen stays visible until it finishes.
- Three.js is loaded from a CDN via an import map, so the preview needs network access on first load.
- The GLB is static; there is no level editor, collision or game logic in this repository.
- Interactive WebGL rendering was not measured for frame rate; it depends on the viewer's GPU.

## License

MIT © 2026 Auzzy. See [LICENSE](LICENSE).
