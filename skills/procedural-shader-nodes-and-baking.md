---
name: procedural-shader-nodes-and-baking
description: "Author procedural Blender shader graphs with wear, dirt, and edge-curvature masks and bake them down to clean portable PBR image maps."
---

# Procedural shader nodes and baking

## Construct a measurable shader

Start with a Principled material on a beveled cube, a flat panel and a sphere of known diameter. Feed noise with Object coordinates from a named reference transform so its wavelength can be measured on the panel. Use broad noise to vary dirt coverage and a second, finer band for roughness. View each mask through an emission output during tuning. On a 200 mm panel a 2 mm scratch should span roughly one hundredth of the width. Clamp the final mask to zero through one after multiplying by a painted exclusion mask. Reserve exposed contact surfaces with that mask so procedural dirt does not fill every edge equally.

## Bake a graph one signal at a time

Keep a material copy for baking. Route the scalar roughness, wear or metallic output into emission and bake Emit to an active image texture node in each receiving material. For base color use the unlit color signal before any lighting multiplication. Use a tangent normal pass for bump intended to affect normals. A displacement changing the outline needs geometry at export. Set the image's interpretation before writing pixels, save each image immediately and reopen it on the target UV set. Inspect an isolated map at a mip level two steps coarser. If narrow scratches shimmer, broaden their mask or reduce contrast before increasing texture size.

## Measure UV coverage

On a square texture of width N, approximate island density by N times the square root of UV area divided by the square root of world surface area in square meters. A quarter of a 2048 square assigned to one square meter yields 1024 texels per meter. Measure triangles after scale has been applied and exclude stacked duplicates when estimating unique atlas occupancy. Inspect both the largest and smallest checker squares on a curved transition. An island can meet the average density target while stretching one axis severely. Cut a relief seam at the hidden crease, relax the island and check the grid again before packing.

## Trace a projection error

Freeze the final low mesh triangulation and split normals before generating its cage. Duplicate the low mesh with identical vertex order, expand along normals, then edit individual cage vertices around close parallel surfaces. Cast a test bake on one isolated high and low pair with a saturated diagnostic color on the high mesh. A blank stripe marks missed rays; a second part's color marks a cross-hit. Increase the envelope locally for misses and isolate the source pair for cross-hits. A larger global extrusion can repair the first symptom while worsening the second. Return both parts to assembled positions for a separate contact AO pass.

## Inspect a packed texture numerically

Use a three-patch calibration strip with linear values 0, 0.5 and 1. Inspect the saved image after reloading it as Non-Color data. For an eight-bit roughness channel the middle sample should be near 128. A value near 188 suggests that an sRGB transfer was applied during storage. Sample the green and blue components independently after packing roughness and metallic. Keep AO in red and connect it through the receiving format's occlusion input. Turn off environment occlusion for a comparison render to catch double darkening. At a grazing angle compare the baked highlight width and direction with the original material.

## Separate geometric detail by scale

Compare the sculpt and low mesh under a broad area light at two viewing distances. Preserve a ridge in geometry if it breaks silhouette or casts a distinct moving shadow. Bake pores and shallow incisions whose effect is restricted to surface response. Keep the sculpt subdivision level fixed during projection; changing it after fitting the cage alters both ray distance and the sampled normal. For curvature masks use a consistently scaled high surface and compare convex and concave responses on a rounded reference block. Store curvature separately as authoring data. A curvature mask applied directly as base color can make clean recessed metal look painted black.

## Round-trip the delivery collection

Export one collection to a fresh binary glTF. Import the file into an empty scene with no linked materials. Count triangles after triangulation, primitives per mesh and material slots in use. A mesh split into three materials can emit three primitives even when Blender shows one object. Compare the imported pivot by rotating the object 90 degrees about its local axis. Check asymmetric landmarks to detect a mirrored conversion that a bounding box would miss. Open the same bytes in the receiving runtime with the source textures unavailable. Inspect its loader diagnostics for missing images, unsupported extensions and empty animation channels.
