---
name: uv-unwrap-and-pbr-bake
description: "Author distortion-free UVs with uniform texel density and bake clean MikkTSpace PBR maps ready for real-time engines."
---

# UV Unwrap and PBR Bake

Use this procedure when unwrapping game meshes and baking high-poly detail onto low-poly PBR textures in Blender.

## 1. Place Seams and Control Smoothing
- Mark UV seams along sharp hard edges (90-degree corners), underside creases, and low-visibility boundaries so seams stay hidden during play.
- Every sharp shading split (Edge Split or Hard Normal edge) MUST also be a UV seam so normal map gradients do not produce dark edge artifacts.
- Straighten rectangular strip islands (trim sheets, straps, cylindrical bands) to eliminate jagged stair-stepping along diagonal edges.

## 2. Normalize Texel Density and Packing Margin
- Inspect stretching with a UV checker grid and relax any warped islands until checker squares look uniform across the model.
- Equalize texel density across all islands belonging to the same material set; only allocate extra UV space to hero focal areas (such as character faces or readable instrument dials).
- Pack islands with sufficient bleed margin for mipmaps: at least 8 px for 1024x1024 textures and 16 px for 2048x2048 textures.
- Offset stacked mirrored UV islands by `+1.0` along the U axis before baking so overlapping rays do not fight during bake projection.

## 3. Bake High-to-Low Maps Cleanly
- Match high-poly and low-poly meshes in identical world space with applied transforms and matching naming pairs (`Part_high` and `Part_low`).
- Use an inflated duplicate cage mesh (or calibrated ray extrusion distance) that fully encloses high-poly surface protrusions without self-intersecting neighboring parts.
- Bake tangent-space Normal maps in MikkTSpace (OpenGL `+Y` green channel for Blender, Three.js, and Godot Engine; flip green channel only when targeting DirectX convention engines).
- Bake Ambient Occlusion and Curvature maps to drive edge wear and crevice grounding without painting baked directional sunlight into Base Color.

## 4. Pack Channels and Validate Color Spaces
- Pack grayscale maps cleanly into an ORM texture when targeting glTF and real-time engines: Red = Ambient Occlusion, Green = Roughness, Blue = Metallic.
- Verify color spaces before export:
  - `sRGB`: Base Color, Emissive.
  - `Non-Color` (linear): Normal, Roughness, Metallic, Ambient Occlusion, ORM.
- Inspect the baked low-poly mesh under neutral HDRI and raking directional lighting to confirm zero ray misses, zero seam lines, and accurate roughness contrast.

## Measure UV coverage

On a square texture of width N, approximate island density by N times the square root of UV area divided by the square root of world surface area in square meters. A quarter of a 2048 square assigned to one square meter yields 1024 texels per meter. Measure triangles after scale has been applied and exclude stacked duplicates when estimating unique atlas occupancy. Inspect both the largest and smallest checker squares on a curved transition. An island can meet the average density target while stretching one axis severely. Cut a relief seam at the hidden crease, relax the island and check the grid again before packing.

## Trace a projection error

Freeze the final low mesh triangulation and split normals before generating its cage. Duplicate the low mesh with identical vertex order, expand along normals, then edit individual cage vertices around close parallel surfaces. Cast a test bake on one isolated high and low pair with a saturated diagnostic color on the high mesh. A blank stripe marks missed rays; a second part's color marks a cross-hit. Increase the envelope locally for misses and isolate the source pair for cross-hits. A larger global extrusion can repair the first symptom while worsening the second. Return both parts to assembled positions for a separate contact AO pass.

## Inspect a packed texture numerically

Use a three-patch calibration strip with linear values 0, 0.5 and 1. Inspect the saved image after reloading it as Non-Color data. For an eight-bit roughness channel the middle sample should be near 128. A value near 188 suggests that an sRGB transfer was applied during storage. Sample the green and blue components independently after packing roughness and metallic. Keep AO in red and connect it through the receiving format's occlusion input. Turn off environment occlusion for a comparison render to catch double darkening. At a grazing angle compare the baked highlight width and direction with the original material.
