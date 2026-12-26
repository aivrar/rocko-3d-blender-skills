---
name: mesh-watertight-qa-and-lod
description: "Diagnose and repair non-manifold geometry, build clean multi-tier LOD chains, and author physics collision hulls."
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
- Use UV-preserving and seam-preserving decimation (planar dissolve with UV delimiters, or constrained edge collapse) and verify texture alignment and slot order across tiers.
- Inspect silhouette transitions between adjacent LODs to eliminate distracting popping on curved outlines.

## 4. Physics Collision and Handoff Report
- Author a separate low-poly convex hull or primitive collider (`UCX_` or dedicated collider mesh) rather than using high-poly visual triangles for dynamic physics.
- Deliver a concise QA summary stating final triangle counts per LOD, verified bounding box in meters, watertight pass status, and confirmed outward normals.

## Test topology by connected component

Classify sheets, shells and enclosed solids before repairing boundaries. For a solid, count undirected edges with exactly one incident face and those with more than two. Check vertex fans too: two closed shells touching only at one vertex can pass an edge incidence test. Inspect nonadjacent triangle intersections and recompute signed volume per shell after winding repair. Outer walls and cavity walls have opposite orientation relative to the enclosed material. Blindly turning every component positive can fill a designed cavity. Preserve a cross-section at the thinnest wall as a reference and compare it after any weld or voxel reconstruction.

## Choose reduction from projected error

Duplicate the validated source for each tier so that rounding errors do not accumulate. Pin mounting faces, seam boundaries and the edges of small openings. Start with a triangle ratio of 0.5, then compare rendered silhouettes at the actual switch distance. Measure pixel displacement by overlaying contrasting outlines. For a one-pixel tolerance, restore segments where a circular rim flattens or a negative space closes. Switch tiers while the camera approaches and retreats; mark separate switch distances if the runtime supports hysteresis. Verify collider identity across the switch by rolling a test sphere along the same contact surface.

## Budget detail at the camera

Lock a representative lens, distance and output resolution. Capture a flat black silhouette against white from the front, a grazing angle and the gameplay view. Toggle between the evaluated mesh and the greybox at actual output size. On a 240 pixel wide prop a one percent width change moves the boundary by about 2.4 pixels. Give triangles first to features that break the outline, then to recesses that reveal parallax. Move screw slots or shallow engravings to the bake if they only modulate light. For a hinged part, swing it through its full travel before discarding interior faces. A closed-door camera hides surfaces exposed by the open pose.
