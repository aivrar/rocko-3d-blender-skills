# Rocko 3D Blender Skills

Version 2.0.0 · MIT · aivrar

Production 3D and Blender workflows covering metric GLB export, UV and PBR cage baking, rigging and blendshapes, watertight LODs, bpy automation, Geometry Nodes, CAD decimation, and Gaussian splat cleanup.

## Install in Agent Rocko

1. Online, open **Work → Role Packs → Import from GitHub** and enter `https://github.com/aivrar/rocko-3d-blender-skills`.
2. Offline, obtain the v2.0.0 role pack ZIP and release checksum on a connected machine. Verify the archive against the checksum, transfer it, then select the local ZIP in Role Packs.
3. Review the version, preflight diff and secret scan before approving. Look for the procedures in the role’s Value Check Skill Inbox.

[Wiki](https://github.com/aivrar/rocko-3d-blender-skills/wiki) · [Latest release](https://github.com/aivrar/rocko-3d-blender-skills/releases/latest)

## Skills

- [blockout-to-game-ready-glb](skills/blockout-to-game-ready-glb.md) — Convert a 3D greybox silhouette in Blender into a clean, metric-scaled, transform-applied, game-ready glTF 2.0 binary asset.
- [uv-unwrap-and-pbr-bake](skills/uv-unwrap-and-pbr-bake.md) — Author distortion-free UVs with uniform texel density and bake clean MikkTSpace PBR maps ready for real-time engines.
- [skeleton-rigging-and-weights](skills/skeleton-rigging-and-weights.md) — Build clean deformation armatures, enforce 4-bone normalized skinning weights, twist bones, and stress-test deformations.
- [mesh-watertight-qa-and-lod](skills/mesh-watertight-qa-and-lod.md) — Diagnose and repair non-manifold geometry, build clean multi-tier LOD chains, and author physics collision hulls.
- [gaussian-splat-cleanup](skills/gaussian-splat-cleanup.md) — Inspect, denoise, crop, align, and optimize 3D Gaussian Splatting captures for fast interactive web playback.
- [blender-python-bpy-automation](skills/blender-python-bpy-automation.md) — Write headless Blender Python scripts for deterministic procedural modeling, batch modifiers, material assignment, and repeatable GLB export.
- [geometry-nodes-and-procedural-assets](skills/geometry-nodes-and-procedural-assets.md) — Build parametric Geometry Nodes generators for modular architecture, cables, trim meshes, and instanced props with clean export attributes.
- [sculpting-retopology-and-baking](skills/sculpting-retopology-and-baking.md) — Retopologize high-resolution sculpts into animation-ready edge loops and bake artifact-free normal, AO, and curvature maps with explicit cages.
- [procedural-shader-nodes-and-baking](skills/procedural-shader-nodes-and-baking.md) — Author procedural Blender shader graphs with wear, dirt, and edge-curvature masks and bake them down to clean portable PBR image maps.
- [facial-blendshapes-and-animation-retargeting](skills/facial-blendshapes-and-animation-retargeting.md) — Author ARKit-compatible facial blendshapes, clean NLA action clips, root-motion extraction, and cross-rig animation retargeting.
- [cad-to-game-ready-optimization](skills/cad-to-game-ready-optimization.md) — Convert dense CAD tessellations from STEP, STL, CadQuery, and OpenSCAD into crisp low-poly game meshes with weighted normals.
- [blender-mcp-trimesh-and-ashen-handoff](skills/blender-mcp-trimesh-and-ashen-handoff.md) — Coordinate external Blender MCP tools, vet CC0 asset textures, and validate trimesh triangle bridges for Ashen Core and Rocko 3D Studio.

## Lessons

1. Verify manifold topology before rigging, baking, or printing
2. Enforce strict metric scale and applied transforms
3. Set explicit triangle and draw-call budgets per asset tier
4. Audit every exported GLB in a clean viewer and metadata check
5. Maintain consistent UV texel density and mipmap padding
6. Assign exact sRGB versus linear color space on PBR maps
7. Cap vertex skinning to four normalized bone influences
8. Prune floating ghosts and align axes on Gaussian splats
9. Trace a projection error
10. Isolate deformation errors
11. Choose reduction from projected error
12. Decode Gaussian attributes before filtering
13. Transform the whole Gaussian
14. Build from explicit Blender data
15. Evaluate modifiers without leaking temporary data
16. Set generator domains and sockets
17. Route loops on the sculpt
18. Construct a measurable shader
19. Bake a graph one signal at a time
20. Map facial channels on a fixed basis
21. Retarget in calibrated rest space
22. Tessellate to a chord tolerance
23. Preserve face corners across the triangle bridge
24. Check texture provenance and receiver parity
