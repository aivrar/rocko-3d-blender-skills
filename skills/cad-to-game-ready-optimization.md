---
name: cad-to-game-ready-optimization
description: "Convert dense CAD tessellations from STEP, STL, CadQuery, and OpenSCAD into crisp low-poly game meshes with weighted normals."
---

# Cad to game ready optimization

## Tessellate to a chord tolerance

Read units and keep part names from the CAD assembly. Use a CAD tessellator for STEP solids or the original CadQuery shape. STL contains triangles without reliable units; measure a known bore before scaling. In OpenSCAD control circular resolution before mesh export. For a radius r and N equal segments, maximum radial error is r times one minus cosine of pi divided by N. A 10 mm radius with 32 segments loses about 0.048 mm at a chord midpoint. Choose the coarsest acceptable count from the close camera and functional fit, then inspect shallow arcs where angular and linear deflection limits interact.

## Preserve machining features through reduction

Separate fasteners, planar panels, fillets and mating surfaces. Dissolve coplanar internal diagonals on flat faces while protecting hole boundaries and material transitions. Triangulate the result and inspect long triangles around cutouts under a moving highlight. Retain enough rings on fillets to carry the highlight at grazing angles. Apply bevels before weighted normals, enable smooth shading on the intended curved regions and keep designed sharp edges split. Check that the exported corner normals survive triangulation. If a flat panel ripples, inspect coplanarity and triangulation before increasing the normal weighting. Measure center distances and inner diameter again on the final evaluated mesh.

## Measure the evaluated asset

Place two named locators at the endpoints of a known dimension. Measure their world-space separation before applying transforms. A 240 mm panel should span 0.240 Blender units in a meter scene. Changing the unit label alone leaves its coordinates untouched. Multiply the import root uniformly by the intended length divided by the measured length. Confirm a second dimension on a perpendicular axis before baking the correction into mesh data. Keep the locators outside the delivery collection. A tape measurement along a rotated edge and an axis-aligned bounding box answer different questions; record which one the specification calls for.

## Test topology by connected component

Classify sheets, shells and enclosed solids before repairing boundaries. For a solid, count undirected edges with exactly one incident face and those with more than two. Check vertex fans too: two closed shells touching only at one vertex can pass an edge incidence test. Inspect nonadjacent triangle intersections and recompute signed volume per shell after winding repair. Outer walls and cavity walls have opposite orientation relative to the enclosed material. Blindly turning every component positive can fill a designed cavity. Preserve a cross-section at the thinnest wall as a reference and compare it after any weld or voxel reconstruction.

## Choose reduction from projected error

Duplicate the validated source for each tier so that rounding errors do not accumulate. Pin mounting faces, seam boundaries and the edges of small openings. Start with a triangle ratio of 0.5, then compare rendered silhouettes at the actual switch distance. Measure pixel displacement by overlaying contrasting outlines. For a one-pixel tolerance, restore segments where a circular rim flattens or a negative space closes. Switch tiers while the camera approaches and retreats; mark separate switch distances if the runtime supports hysteresis. Verify collider identity across the switch by rolling a test sphere along the same contact surface.

## Budget detail at the camera

Lock a representative lens, distance and output resolution. Capture a flat black silhouette against white from the front, a grazing angle and the gameplay view. Toggle between the evaluated mesh and the greybox at actual output size. On a 240 pixel wide prop a one percent width change moves the boundary by about 2.4 pixels. Give triangles first to features that break the outline, then to recesses that reveal parallax. Move screw slots or shallow engravings to the bake if they only modulate light. For a hinged part, swing it through its full travel before discarding interior faces. A closed-door camera hides surfaces exposed by the open pose.

## Round-trip the delivery collection

Export one collection to a fresh binary glTF. Import the file into an empty scene with no linked materials. Count triangles after triangulation, primitives per mesh and material slots in use. A mesh split into three materials can emit three primitives even when Blender shows one object. Compare the imported pivot by rotating the object 90 degrees about its local axis. Check asymmetric landmarks to detect a mirrored conversion that a bounding box would miss. Open the same bytes in the receiving runtime with the source textures unavailable. Inspect its loader diagnostics for missing images, unsupported extensions and empty animation channels.
