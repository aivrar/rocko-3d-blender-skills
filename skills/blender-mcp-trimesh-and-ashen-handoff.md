---
name: blender-mcp-trimesh-and-ashen-handoff
description: "Coordinate external Blender MCP tools, vet CC0 asset textures, and validate trimesh triangle bridges for Ashen Core and Rocko 3D Studio."
---

# Blender mcp trimesh and ashen handoff

## Bound a mediated Blender operation

Read the connected MCP tool's advertised schema and identify its scene, selection and export controls. Capture the current scene identifier, active object and delivery collection membership before changing anything. Use an isolated asset collection and address objects by the identifiers returned by the tool. After an interrupted request, inspect the scene for the expected object and modifier before retrying. Repeating an array creation can double geometry while leaving the viewport silhouette almost identical. Confirm the evaluated triangle count and returned artifact identifier. A tool response acknowledging a queued export requires a subsequent completion result before handoff.

## Preserve face corners across the triangle bridge

Load the GLB as a trimesh scene and iterate graph nodes with their associated geometries. A geometry can be referenced by several nodes with different world matrices. Either carry those transforms to the receiver or bake each once into an instance copy. For nonuniform scales transform normals by the inverse transpose and renormalize. Reverse triangle winding for a reflected basis if the receiver retains its front-face rule. When bridging Blender loop triangles, index vertices by position, normal, UV and material boundary as needed. Identical positions at a UV seam can need two output vertices. Verify index bounds and finite attributes before constructing the receiver mesh.

## Check texture provenance and receiver parity

Associate each texture with its source page, creator, exact CC0 declaration and file digest in the handoff record. A free download label alone does not establish a CC0 dedication. Use a documented CC0 replacement or keep the unresolved texture out of the package. In Ashen Core and Rocko 3D Studio load a small asymmetric fixture with a labeled front face, a cutout card and a textured seam. Compare orientation, dimensions, backface culling, sampler wrapping, alpha cutoff and tangent-space normal direction. Record supported channels and any observed importer limitation alongside a screenshot from the same camera in each receiver.

## Measure the evaluated asset

Place two named locators at the endpoints of a known dimension. Measure their world-space separation before applying transforms. A 240 mm panel should span 0.240 Blender units in a meter scene. Changing the unit label alone leaves its coordinates untouched. Multiply the import root uniformly by the intended length divided by the measured length. Confirm a second dimension on a perpendicular axis before baking the correction into mesh data. Keep the locators outside the delivery collection. A tape measurement along a rotated edge and an axis-aligned bounding box answer different questions; record which one the specification calls for.

## Inspect a packed texture numerically

Use a three-patch calibration strip with linear values 0, 0.5 and 1. Inspect the saved image after reloading it as Non-Color data. For an eight-bit roughness channel the middle sample should be near 128. A value near 188 suggests that an sRGB transfer was applied during storage. Sample the green and blue components independently after packing roughness and metallic. Keep AO in red and connect it through the receiving format's occlusion input. Turn off environment occlusion for a comparison render to catch double darkening. At a grazing angle compare the baked highlight width and direction with the original material.

## Round-trip the delivery collection

Export one collection to a fresh binary glTF. Import the file into an empty scene with no linked materials. Count triangles after triangulation, primitives per mesh and material slots in use. A mesh split into three materials can emit three primitives even when Blender shows one object. Compare the imported pivot by rotating the object 90 degrees about its local axis. Check asymmetric landmarks to detect a mirrored conversion that a bounding box would miss. Open the same bytes in the receiving runtime with the source textures unavailable. Inspect its loader diagnostics for missing images, unsupported extensions and empty animation channels.

## Publish a repeatable batch

Make one temporary destination per asset and write the GLB there. Verify its header, decoded scene, expected mesh count and finite bounds before promoting it to the requested filename. Leave the previous accepted output intact on a failed job. Run the same asset twice from factory startup and compare the decoded vertex attributes, indices, material bindings and transforms in stable order. Record Blender version, frame, generator seed, modifier parameters and exporter settings with the result. A byte difference can come from metadata; identify the first differing decoded field before changing the generator. Exercise an empty input and a second asset with the same display name.
