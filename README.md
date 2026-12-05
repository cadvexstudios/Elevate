<div align="center">

<img src="logo.png" alt="Cad Vex studios" width="420" />

**Precision 3D CAD. Zero installs.**

A fast, 100% browser-based 3D CAD viewer for robotics teams, students and makers.
Open STEP, IGES, BREP, STL, OBJ and glTF files, then explode, section-cut, measure and export, all on your own device.

![License](https://img.shields.io/badge/license-MIT-ef4444?style=for-the-badge)
![Privacy](https://img.shields.io/badge/privacy-100%25%20local-ff5a5f?style=for-the-badge)
![Built with](https://img.shields.io/badge/Three.js-WebGL-b91c1c?style=for-the-badge)
![CAD kernel](https://img.shields.io/badge/OpenCascade-WASM-dc2626?style=for-the-badge)

### [Launch the viewer](https://cadvexstudios.github.io/cadvex-viewer/)

</div>

---

## Features

- **Opens real CAD**: B-Rep `STEP / STP`, `IGES / IGS`, `BREP`, plus mesh formats `STL`, `OBJ`, `glTF / GLB`
- **Assembly tree**: browse parts, search, hide, isolate and zoom to any part
- **Exploded view**: slide parts apart to see how an assembly fits together
- **Section cut**: slice along X, Y or Z with a flip control
- **Point-to-point measure**: distance plus ΔX / ΔY / ΔZ, in **mm** or **inches**
- **Display modes**: CAD edges, wireframe, X-ray, grid, auto-rotate, perspective / orthographic
- **Camera presets**: Iso, Front, Back, Left, Right, Top, Bottom and Fit
- **Export**: binary **STL** of visible parts and **PNG** screenshots
- **Tessellation quality**: Fast, Balanced or High Detail for STEP / IGES
- **Dark and light UI**, with four viewport backgrounds
- **Built-in demo**: a 12-part robotics actuator you can explore with no file

## Privacy

Files are parsed **locally in your browser** with Three.js and OpenCascade WebAssembly. Nothing is uploaded to any server.

## Keyboard shortcuts

| Key | Action | Key | Action |
|---|---|---|---|
| `F` | Fit model | `W` | Wireframe |
| `1`-`7` | Iso / Front / Back / Left / Right / Top / Bottom | `E` | CAD edges |
| `M` | Measure tool | `X` | X-ray |
| `P` | Perspective / orthographic | `G` | Grid |
| `R` | Auto-rotate | `B` | Parts sidebar |
| `H` | Hide selected | `A` | Show all parts |
| `I` | Info panel | `?` | Shortcut help |

## Deploy to GitHub Pages

1. Create a new repo (e.g. `cadvex-viewer`) and add these files to the root: `index.html`, `README.md`, `.nojekyll`, `logo.png`, `apple-touch-icon.png`
2. Go to **Settings → Pages**
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then **Save**
4. After a minute your site is live at `https://<your-username>.github.io/cadvex-viewer/`

Everything is a single static `index.html`, so there is no build step.

> Three.js and OpenCascade load from the jsDelivr / unpkg CDNs, so the first visit needs an internet connection.

## Tech stack

- [Three.js](https://threejs.org/) r128 for WebGL rendering
- [occt-import-js](https://github.com/kovacsv/occt-import-js) (OpenCascade WASM) for STEP / IGES / BREP
- Vanilla HTML, CSS and JS, with no frameworks

## Contact

**Cad Vex studios**: browser-native 3D CAD tools for robotics teams, students and makers.

- Email: cadvexstudios@gmail.com
- GitHub: [github.com/cadvexstudios](https://github.com/cadvexstudios)
- Web: [cadvexstudios.github.io](https://cadvexstudios.github.io)

## License

MIT. Add a `LICENSE` file to the repo if you want to publish under this license.
