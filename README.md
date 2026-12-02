# STL Export 1.2 - 3D Printable Map widget

An ArcGIS Experience Builder **custom widget** (SceneView) that converts the
area inside a user-drawn rectangle into a 3D-printable solid: terrain, Braille
labels, administrative boundary walls, hazard raster bands, disaster vector
layers, roads/rivers, and map-margin furniture.

- v1.1 (stable): **https://jumivirt-13.github.io/stl-app-v1.1/**
- v1.2 (this build): **https://jumivirt-13.github.io/stl-app-v1.2/**

---

## What's new in 1.2

### AOI shape

- The drawn rectangle's scale is now measured with a short probe near the draw
  centre, so even a large square draw stays square instead of falling back to a
  taller ground box when the probe point lands outside the view. The blue
  overlay is now reprojected from the ground AOI each frame, so it stays
  consistent with the static layout preview.

### Smoother disaster polygon blending

Disaster polygons are no longer built as separate raised slabs. Following
Topomapper's approach, the terrain height field itself is modified:

- The terrain mesh is sampled at the finest available DEM resolution by default
  (or a custom cell size in metres); a light two-pass blur softens
  sampling noise and can be set to 0 for full detail. The `Auto` resolution
  preset keeps the original coarser, smoother look (0.3 blur) so hazard
  classes read more clearly as distinct zones.
- Terrain is requested from the scene's ground first (ArcGIS `Ground`, which
  accepts the resolution presets), then from the ground elevation sampler, then
  from World Terrain3D — so Auto/Finest no longer silently drop to the global
  service.
- For each terrain vertex, a signed distance to the disaster polygon boundary
  is computed. Inside the polygon the full class height is added; outside, a
  smootherstep falloff over `disasterPolygonEdgeCurve` grades it back to the
  original terrain.
- Coarse polygon corners get one Chaikin corner-cutting pass before the
  distance field is evaluated.
- Because no polygon interior is triangulated separately, the radial fan lines
  from earlier versions cannot occur.
- Overlapping classes use the maximum contribution, so heights do not stack.
- `0` removes the outward falloff (a sharp step). Default width is **4.0 mm**.

### More export formats

The wizard now exports **STL**, **3MF**, or **OBJ** from the same built model:

- **STL** - binary, same as before.
- **3MF** - OPC ZIP package with one mesh object, `unit="millimeter"`; ZIP
  entries are raw-DEFLATE compressed so large models download reliably.
- **OBJ** - plain text vertices + triangles, with a unit comment.
- The format selector is in **Part 5**; switching format does not rebuild the
  model, it re-serializes the existing mesh.
- The default format is also configurable in the builder settings.

### Internals

- `exportScene` now returns a format-neutral `MeshData` (Float32 positions +
  Uint32 indices) instead of a finished Blob.
- `writeMesh.ts` contains STL / OBJ / 3MF writers; `zipStore.ts` is a small
  ZIP writer using the browser's native `CompressionStream`, so no extra
  runtime dependency is bundled.
- The 3MF and OBJ writers compact vertices and skip degenerate / non-finite
  triangles, so slicers receive clean indices.

---

## Core features

- **Terrain** - real DEM surface from the scene ground, optionally extruded to
  a watertight base or replaced by a flat base plate.
- **Scene layers** - buildings and other 3D meshes, optionally simplified,
  clipped to the AOI, lifted onto the terrain, with foundation pads.
- **Administrative boundaries** - village/district/city/province/country walls
  as a tactile dash-dot code following the terrain. Boundary lines are
  based on the exact input boundary segments (shared borders removed), and the pattern spacing is
  fitted to each line length so dashes and dots close cleanly without crowding
  or a trailing break. Shared borders between neighbouring admin polygons are
  removed by exact segment dedupe while preserving continuous paths, so the
  dash-dot pattern does not restart at every vertex and the configured gap is
  used for every gap. Dot diameter now equals the configured dot length (it no
  longer inherits the wall half-width), and dots use the full terrain normal.
  Dashes and cylindrical dots are extruded along the local
  terrain normal (not vertically); dashes split adaptively on sharp peaks.
  Horizontal shear is capped so steep slopes cannot push tops into the gap, and
  dashes are kept at full length through bends so no pattern elements go missing.
- **Braille labels** - admin names on the map plus furniture labels (title,
  scale bar, print scale) in the margin. Only dot radius and dome height are
  set manually; pitch and cell spacing follow standard Braille ratios.
- **Disaster data** - polygon classes with per-class heights and blended rims,
  polyline half-pipe walls, point domes, and raster contour bands with
  severity texture dots.
- **Roads & rivers** - raised wall lines and filled polygon areas.
- **Margin furniture** - title, alternating-block scale bar, print scale, and a
  3D north arrow.
- **Preview** - in-widget WebGL preview with orbit camera before download.

---

## Stability and loading performance

Runtime work that used to repeat during map load and parameter edits is now
coalesced:

- Layer collection runs once per debounced map event and skips React state
  updates when the collected layer lists have not changed.
- The 3D preview no longer re-renders on every WebGL frame.
- Terrain height lookups share one spatial index per terrain mesh instead of
  rebuilding it for every label, wall, pad, and raster cell.
- Scene layer views are awaited in parallel; stale zoom/export runs are
  cancelled, and rapid scale/plate/margin edits are debounced into a single AOI
  update.

---

## Export formats

| Format | Type | Units | Notes |
| --- | --- | --- | --- |
| STL | binary | 1 unit = 1 mm | Smallest file; best for simple slicers |
| 3MF | ZIP/XML | millimetre | Modern slicers, keeps a named object |
| OBJ | text | 1 unit = 1 mm | Inspectable, easy to import into Blender |

Model coordinates are written as plate-scaled ground units; STL and 3MF
consumers treat one unit as one millimetre, which is the existing v1.1
behaviour.

---

## Settings added in 1.2

| Setting | Default | Where |
| --- | --- | --- |
| Default export format | STL | Builder settings, "Export" |
| Export format | STL | Runtime Part 5 |
| Disaster polygon blend width | 4.0 mm | Runtime + builder (`disasterPolygonEdgeCurve`) |
| DEM resolution | Finest available | Runtime "Terrain" + builder (`terrainDemResolutionMode`, `terrainDemResolutionM`) |
| Blend smoothing | 0.3 with Auto, 0.15 otherwise | Runtime "Terrain" + builder (`terrainBlendSmoothing`) |
| Plate edge clearance | 2 mm | Runtime "Labels" + builder (`furniturePlateClearance`) |
| Scale bar length | Auto | Snapped to a round ground distance; only width/height are adjustable |

All model coordinates are scaled from ground metres to plate millimetres at
export time, so configured dash/dot/height values match the printed model.

**Fit AOI to plate ON:** print scale is frozen and computed from the AOI and
plate frame. **OFF:** print scale is editable and changing it (or the plate size
or margins) recomputes and zooms the AOI to match that scale.

Map furniture label dome height is measured from the margin frame surface, while
layer label domes are measured from the terrain beneath them.

`disasterPolygonEdgeCurve` keeps its old key for compatibility; `0` still means
a vertical wall.

---

## Source layout

```
src/
  config.ts                  Config model, export formats, defaults
  manifest.json              Widget manifest (name stl-export-1.2)
  setting/setting.tsx        Builder settings panel
  runtime/widget.tsx         Wizard UI, drawing, preview, download
  runtime/lib/exportScene.ts Geometry: terrain, layers, disaster, layout
  runtime/lib/writeMesh.ts   STL / OBJ / 3MF serializers
  runtime/lib/writeStl.ts    Legacy STL helper (re-exports writeMesh)
  runtime/lib/zipStore.ts    Minimal ZIP writer (stored + raw DEFLATE) for 3MF
  runtime/lib/preview3d.ts   WebGL preview
```

---

## Development

```powershell
cd C:\arcgis-experience-builder\client
npm.cmd run build:for-download
```

The production bundle is written to `client/dist-download`. Export the app from
the local Experience Builder server, then copy the generated static build into
this repository and push.

---

## Version history

- **1.2** - smoothed terrain height field with smoothstep disaster blending;
  STL/3MF/OBJ export;
  format-neutral mesh pipeline; debounced loading and cancellable AOI updates.
- **1.1** - draped polygon slabs, exact terrain interpolation, rounded rims,
  half-pipe disaster lines, standing admin dots.
- **1.0** - initial STL export with terrain, buildings, labels, and margins.
