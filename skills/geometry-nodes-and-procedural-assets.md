---
name: geometry-nodes-and-procedural-assets
description: "Build parametric Geometry Nodes generators for modular architecture, cables, trim meshes, and instanced props with clean export attributes."
---

# Geometry nodes and procedural assets

## Set generator domains and sockets

Expose length, bay pitch, trim depth, cable radius and seed through typed group inputs with units and minimum values. For a facade of length L and desired bay width W choose max of one and round of L divided by W, then use L divided by the chosen count as actual pitch. Place points at bay centers to keep the end walls flush. Put random variation on a stable integer bay identifier. Index can change after a deletion; store the identifier before separating geometry. Test lengths immediately below and above a count transition and a length shorter than one bay. Check for double posts where adjacent modules meet.

## Sweep cables and trims

Resample a guide curve by length, then use Curve to Mesh with a cyclic profile for a cable. Choose profile sides at the target screen size and turn on fill caps for a solid end. On a rectangular trim profile inspect tilt at every sharp turn. A sudden quarter turn usually comes from a discontinuity in the guide normal. Set tilt consistently and soften tight corners whose bend radius is smaller than the profile. Carry spline factor along the guide before conversion to drive longitudinal texture coordinates. Use a striped material to inspect texture continuity at joins and at both ends of an open cable.

## Resolve instances at the export boundary

Instance one mesh per repeated bay or prop while editing. Capture variation on the point domain and transfer the required values onto the realized geometry before assigning final materials. Join Geometry combines streams but leaves instance references intact. If the receiver expects triangles, realize on an export branch and inspect evaluated face count on that branch. Ten thousand instances of a 200-triangle piece become two million triangles after realization. Preserve instancing when the target supports it and compare decoded node count, mesh count and memory. Inspect face-corner UVs across seams; averaging them to the point domain destroys the split.

## Budget detail at the camera

Lock a representative lens, distance and output resolution. Capture a flat black silhouette against white from the front, a grazing angle and the gameplay view. Toggle between the evaluated mesh and the greybox at actual output size. On a 240 pixel wide prop a one percent width change moves the boundary by about 2.4 pixels. Give triangles first to features that break the outline, then to recesses that reveal parallax. Move screw slots or shallow engravings to the bake if they only modulate light. For a hinged part, swing it through its full travel before discarding interior faces. A closed-door camera hides surfaces exposed by the open pose.

## Evaluate modifiers without leaking temporary data

Build the stack in modeling order. A bevel before an array rounds each module, while a bevel after welding the array can round only its exterior. Update the view layer, obtain the evaluated dependency graph and request the evaluated object with evaluated_get. Read loop triangles from its temporary mesh after calc_loop_triangles. Copy positions and indices before calling to_mesh_clear on that evaluated object in a finally block. If an operator is unavoidable, set the active object, selection and mode explicitly, then check its returned status. Calling a selection-based exporter from a headless script with stale selection can produce a valid container with no payload.

## Measure UV coverage

On a square texture of width N, approximate island density by N times the square root of UV area divided by the square root of world surface area in square meters. A quarter of a 2048 square assigned to one square meter yields 1024 texels per meter. Measure triangles after scale has been applied and exclude stacked duplicates when estimating unique atlas occupancy. Inspect both the largest and smallest checker squares on a curved transition. An island can meet the average density target while stretching one axis severely. Cut a relief seam at the hidden crease, relax the island and check the grid again before packing.

## Round-trip the delivery collection

Export one collection to a fresh binary glTF. Import the file into an empty scene with no linked materials. Count triangles after triangulation, primitives per mesh and material slots in use. A mesh split into three materials can emit three primitives even when Blender shows one object. Compare the imported pivot by rotating the object 90 degrees about its local axis. Check asymmetric landmarks to detect a mirrored conversion that a bounding box would miss. Open the same bytes in the receiving runtime with the source textures unavailable. Inspect its loader diagnostics for missing images, unsupported extensions and empty animation channels.
