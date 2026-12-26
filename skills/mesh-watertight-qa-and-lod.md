---
name: mesh-watertight-qa-and-lod
description: "Audit and repair mesh watertightness, manifold integrity, and normals with Blender, trimesh, manifold3d, and Open3D, then generate verified LOD chains."
---

# Mesh Watertight QA and LOD

Use this procedure to validate, repair, and decimate 3D meshes for game engines, physics simulation, or 3D printing.

## 1. Run Automated Geometry Diagnostics
- Inspect every incoming or generated mesh (from Blender sculpting, photogrammetry, or 3D synthesis) using Blender 3D Print checks, trimesh, manifold3d, or Open3D.
- Record concrete baseline metrics before editing:
  - Vertex count, face count, and triangle count.
  - Watertight status (`is_watertight` and `is_winding_consistent` in trimesh) and open boundary edge count.
  - Non-manifold edge count, duplicate face count, and zero-area degenerate triangle count.
  - Bounding-box dimensions in meters and signed volume (negative volume indicates inverted winding).

## 2. Execute Deterministic Repair Sequence
- Weld coincident vertices within a conservative distance tolerance (such as `0.0001 m`) without collapsing fine bevel detail.
- Remove degenerate zero-area faces, duplicate faces, and disconnected floating micro-shells below the noise threshold.
- Fill genuine boundary holes with planar or smooth fairing caps, and run manifold reconstruction via `manifold3d` or Blender Voxel Remesh only when self-intersections cannot be cleaned locally.
- Recalculate normals consistently outward and re-run diagnostics until non-manifold edges equal zero and signed volume is strictly positive (for closed solids).

## 3. Author a Clean LOD Hierarchy
- Build a consistent Level of Detail chain from the validated hero mesh (`LOD0`):
  - `LOD0`: 100 percent detail (close-up and gameplay inspection).
  - `LOD1`: roughly 50 percent triangles (medium distance).
  - `LOD2`: roughly 25 percent triangles (far distance).
  - `LOD3`: roughly 10 to 15 percent triangles (silhouette card or horizon prop).
- Use UV-preserving and seam-preserving decimation (Blender Decimate modifier with UV delimit, or Open3D quadric decimation) so UV coordinates and material slot order stay identical across all tiers.
- Inspect silhouette transitions between adjacent LODs to eliminate distracting popping on curved outlines.

## 4. Physics Collision and Handoff Report
- Author a separate low-poly convex hull or primitive collider (`UCX_` or dedicated collider mesh) rather than using high-poly visual triangles for dynamic physics.
- Deliver a concise QA summary stating final triangle counts per LOD, verified bounding box in meters, watertight pass status, and confirmed outward normals.
