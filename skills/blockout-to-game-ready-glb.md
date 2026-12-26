---
name: blockout-to-game-ready-glb
description: "Convert a 3D greybox silhouette in Blender into a clean, metric-scaled, transform-applied, game-ready glTF 2.0 binary asset."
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
- Remove loose vertices, zero-length edges, overlapping duplicate faces (inspect shared vertex sets after welding), and unused material slots or orphan data blocks.
- Keep triangle count within the agreed tier budget (small prop: under 2,000 tris; hero prop: under 10,000 tris; character: under 40,000 tris).

## 3. Freeze Transforms and Materials
- Apply all non-deforming modifiers (Mirror, Solidify, Bevel, Array) in a clean export copy while preserving the non-destructive source blend file.
- On static meshes apply Rotation and Scale (`Ctrl+A`) before setting up animated parents so each mesh reports Rotation `(0, 0, 0)` and Scale `(1, 1, 1)` with no negative scale mirrors that flip normals.
- Wire PBR materials strictly through standard `Principled BSDF` nodes so the glTF exporter translates Base Color, Metallic, Roughness, Normal, Ambient Occlusion, and Emissive faithfully.

## 4. Export and Verify the GLB
- Export as glTF 2.0 binary (`.glb`) with Y-Up enabled, Apply Modifiers enabled, Tangents exported when normal maps are present, and only intended collections selected.
- Re-import the exported `.glb` into an empty scene or inspect it with trimesh and confirm:
  - Bounding-box dimensions match expected meters (not 100x too large or 0.001x millimeter scale).
  - Face normals point outward with zero inside-out shells.
  - All textures are embedded, material count matches budget, and file size stays within target limits.

## Measure the evaluated asset

Place two named locators at the endpoints of a known dimension. Measure their world-space separation before applying transforms. A 240 mm panel should span 0.240 Blender units in a meter scene. Changing the unit label alone leaves its coordinates untouched. Multiply the import root uniformly by the intended length divided by the measured length. Confirm a second dimension on a perpendicular axis before baking the correction into mesh data. Keep the locators outside the delivery collection. A tape measurement along a rotated edge and an axis-aligned bounding box answer different questions; record which one the specification calls for.

## Budget detail at the camera

Lock a representative lens, distance and output resolution. Capture a flat black silhouette against white from the front, a grazing angle and the gameplay view. Toggle between the evaluated mesh and the greybox at actual output size. On a 240 pixel wide prop a one percent width change moves the boundary by about 2.4 pixels. Give triangles first to features that break the outline, then to recesses that reveal parallax. Move screw slots or shallow engravings to the bake if they only modulate light. For a hinged part, swing it through its full travel before discarding interior faces. A closed-door camera hides surfaces exposed by the open pose.

## Round-trip the delivery collection

Export one collection to a fresh binary glTF. Import the file into an empty scene with no linked materials. Count triangles after triangulation, primitives per mesh and material slots in use. A mesh split into three materials can emit three primitives even when Blender shows one object. Compare the imported pivot by rotating the object 90 degrees about its local axis. Check asymmetric landmarks to detect a mirrored conversion that a bounding box would miss. Open the same bytes in the receiving runtime with the source textures unavailable. Inspect its loader diagnostics for missing images, unsupported extensions and empty animation channels.
