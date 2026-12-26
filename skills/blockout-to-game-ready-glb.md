---
name: blockout-to-game-ready-glb
description: "Convert a 3D greybox silhouette in Blender into a clean, metric-scaled, transform-applied, game-ready glTF 2.0 binary (GLB) asset."
---

# Blockout to Game-Ready GLB

Use this procedure to take a Blender 3D asset from initial blockout through clean game-ready GLB export.

## 1. Establish Metric Scale and Pivot Discipline
- Configure Blender scene units to Metric with Unit Scale `1.0` (1 unit equals 1 meter).
- Place a reference human-scale cube (1.75 m tall) beside the asset during blockout so proportions stay grounded.
- Position the object origin intentionally: bottom center on the ground plane (`Z = 0`) for props, foliage, and characters; hinge axis for doors and levers; center of mass for physics projectiles.
- Orient the asset front consistently along negative Y in Blender so glTF export maps forward cleanly to standard engine axes.

## 2. Refine Silhouette and Game Topology
- Validate primary and secondary silhouettes from gameplay camera angles before adding fine detail.
- Keep topology quad-dominant during modeling, use clean support loops or weighted normals on hard-surface bevels, and eliminate hidden interior faces that the camera can never see.
- Remove loose vertices, zero-length edges, overlapping duplicate faces (`Merge by Distance`), and unused material slots or orphan data blocks.
- Keep triangle count within the agreed tier budget (small prop: under 2,000 tris; hero prop: under 10,000 tris; character: under 40,000 tris).

## 3. Freeze Transforms and Materials
- Apply all non-deforming modifiers (Mirror, Solidify, Bevel, Array) in a clean export copy while preserving the non-destructive source blend file.
- Apply Rotation and Scale (`Ctrl+A`) so every exported mesh reports Rotation `(0, 0, 0)` and Scale `(1, 1, 1)` with no negative scale mirrors that flip normals.
- Wire PBR materials strictly through standard `Principled BSDF` nodes so the glTF exporter translates Base Color, Metallic, Roughness, Normal, Ambient Occlusion, and Emissive faithfully.

## 4. Export and Verify the GLB
- Export as glTF 2.0 binary (`.glb`) with Y-Up enabled, Apply Modifiers enabled, Tangents exported when normal maps are present, and only intended collections selected.
- Re-import the exported `.glb` into an empty scene or inspect it with trimesh and confirm:
  - Bounding-box dimensions match expected meters (not 100x too large or 0.001x millimeter scale).
  - Face normals point outward with zero inside-out shells.
  - All textures are embedded, material count matches budget, and file size stays within target limits.
