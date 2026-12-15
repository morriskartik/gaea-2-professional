<h1 align="center">Gaea 2 Professional - Procedural Terrain Generation for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-3fb950?style=flat&labelColor=1f2328" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3178c6?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-2b8a3e?style=flat&labelColor=1f2328" alt="Version 2026.1"></p>

<p align="center"><i>Gaea 2 Professional - procedural terrain generator, erosion simulation, river networks, biome maps</i></p>
​
<p align="center"><img src="./assets/cover.png" alt="Gaea 2 Professional on Windows, reference page banner" width="100%"></p>
​
<h2 align="center">🛠️ Install on Windows 10/11</h2>

<p align="center">
  <a href="https://morriskartik.github.io/gaea-2-professional/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added a Biome Map under the Terrain menu, outputting a masked splat PNG that authors materials per slope, elevation, and moisture band.
* Improved Erosion solver throughput by roughly 30% on 8K and 16K heightfields through tiled simulation and a reduced cache footprint.
* Fixed river carving dropping sediment masks when a River node followed a Warp node on the same branch.
* Changed the Build Log so failed nodes are stamped with their upstream source and the exact pass that aborted.
* Bumped the bundled GPU Terrain Renderer to 2.7.0, which restores preview parity with the CPU render on high-specular lights.

## Recent releases

| Version | Date | Highlights |
|---|---|---|
| 2.9.4 | 2026-02-18 | Biome Map node, faster erosion, River mask fix |
| 2.9.1 | 2026-01-09 | Node graph undo limit, Build Log stamps, renderer 2.6.3 |
| 2.8.8 | 2025-11-27 | Mask splat export, 8K preview clamp, warmup fix |
| 2.8.2 | 2025-10-14 | Terrain import scale lock, Group color tags |
| 2.7.6 | 2025-09-02 | Erosion solver rewrite, quick preset bar, PDF export fix |

## Core features

* Builds heightfields from an Interpolate stack that mixes noise types, shape primitives, and hand-painted masks.
* Simulates thermal and hydraulic erosion with control over talus angle, sediment carry, and deposition timing.
* Carves rivers from a flow accumulation pass and exports bank, bed, and flood masks separately.
* Generates biome and splat maps keyed to slope, elevation, and moisture bands.
* Exports heightfields as 8, 16, and 32 bit TIFF, R16, RAW, and EXR.
* Caches per-node results so incremental graph edits rebuild only downstream nodes.
* Runs on the GPU for far-from-camera passes with a CPU fallback for tile-accurate output.
* Ships a node graph editor with autosave, node groups, and reusable graph presets.

## Migration from previous versions

Gaea 2 renames the Erosion node's old "Hardness" input to "Substrate," and the Noise node's "Scale" now measures in world units rather than samples. Existing projects load and compile correctly, but saved presets that reference those two inputs need to be re-saved before they appear in the preset list. The settings folder moved from `%APPDATA%\Gaea` to `%APPDATA%\Gaea2`, and the legacy preview cache is no longer read.
​
Back up your `%APPDATA%\Gaea\presets` and `%APPDATA%\Gaea\themes` folders before upgrading. After installing, use Preferences > Import Legacy Settings to copy presets, view layouts, and custom color ramps into the Gaea 2 location. Open graphics with the old node names are remapped on load; check any graph that relied on the old Erosion hardness value and re-tune the Substrate input.

## FAQ

### Can I open Gaea 2 graphs in older Gaea versions?

No. Gaea 2 writes a newer `.tor` schema and saves node results in a cache layout the previous major version cannot read. Export the heightfield as 16 bit TIFF if an older version needs the terrain.
​
### Why does my 16K erosion preview look different from the build output?

The viewport previews at a reduced tile size to stay interactive, while the build runs the full tile. Use the Render Preview button to force a tile-accurate pass before judging the result.

### Does the Biome Map node replace custom splat masks?

It generates a starting splat map, not a replacement for hand-authored masks. Route its output into a Mask Editor node and paint over it if you need more control.

### Where does Gaea 2 store temporary build files?

Under `%LOCALAPPDATA%\Gaea2\temp`, with one folder per open graph. Set a different path in Preferences > Storage if the system drive is tight on space.

## Notes

Gaea is a product of QuadSpinner. Windows is a trademark of Microsoft Corporation. All product names, logos, and brands referenced here are the property of their respective owners.

<!-- m:8f555792e3 -->

