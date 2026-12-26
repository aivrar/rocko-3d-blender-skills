---
name: blender-python-bpy-automation
description: "Write headless Blender Python scripts for deterministic procedural modeling, batch modifiers, material assignment, and repeatable GLB export."
---

# Blender python bpy automation

## Build from explicit Blender data

Run a pinned Blender version with --background --factory-startup --python-exit-code 1 before --python and the script argument. Parse job arguments after the standalone double dash. Create mesh data with bpy.data.meshes.new, populate it with from_pydata and call update. Link the object to an explicitly created output collection. Assign material datablocks through the mesh material list and set polygon material indices only after the slots exist. Seed random generation once per asset with a recorded integer. Sort incoming records by stable identifier before constructing geometry. Object names with numeric suffixes can change between sessions and make poor input keys.

## Evaluate modifiers without leaking temporary data

Build the stack in modeling order. A bevel before an array rounds each module, while a bevel after welding the array can round only its exterior. Update the view layer, obtain the evaluated dependency graph and request the evaluated object with evaluated_get. Read loop triangles from its temporary mesh after calc_loop_triangles. Copy positions and indices before calling to_mesh_clear on that evaluated object in a finally block. If an operator is unavoidable, set the active object, selection and mode explicitly, then check its returned status. Calling a selection-based exporter from a headless script with stale selection can produce a valid container with no payload.

## Publish a repeatable batch

Make one temporary destination per asset and write the GLB there. Verify its header, decoded scene, expected mesh count and finite bounds before promoting it to the requested filename. Leave the previous accepted output intact on a failed job. Run the same asset twice from factory startup and compare the decoded vertex attributes, indices, material bindings and transforms in stable order. Record Blender version, frame, generator seed, modifier parameters and exporter settings with the result. A byte difference can come from metadata; identify the first differing decoded field before changing the generator. Exercise an empty input and a second asset with the same display name.

## Measure the evaluated asset

Place two named locators at the endpoints of a known dimension. Measure their world-space separation before applying transforms. A 240 mm panel should span 0.240 Blender units in a meter scene. Changing the unit label alone leaves its coordinates untouched. Multiply the import root uniformly by the intended length divided by the measured length. Confirm a second dimension on a perpendicular axis before baking the correction into mesh data. Keep the locators outside the delivery collection. A tape measurement along a rotated edge and an axis-aligned bounding box answer different questions; record which one the specification calls for.

## Sweep cables and trims

Resample a guide curve by length, then use Curve to Mesh with a cyclic profile for a cable. Choose profile sides at the target screen size and turn on fill caps for a solid end. On a rectangular trim profile inspect tilt at every sharp turn. A sudden quarter turn usually comes from a discontinuity in the guide normal. Set tilt consistently and soften tight corners whose bend radius is smaller than the profile. Carry spline factor along the guide before conversion to drive longitudinal texture coordinates. Use a striped material to inspect texture continuity at joins and at both ends of an open cable.

## Bound a mediated Blender operation

Read the connected MCP tool's advertised schema and identify its scene, selection and export controls. Capture the current scene identifier, active object and delivery collection membership before changing anything. Use an isolated asset collection and address objects by the identifiers returned by the tool. After an interrupted request, inspect the scene for the expected object and modifier before retrying. Repeating an array creation can double geometry while leaving the viewport silhouette almost identical. Confirm the evaluated triangle count and returned artifact identifier. A tool response acknowledging a queued export requires a subsequent completion result before handoff.

## Round-trip the delivery collection

Export one collection to a fresh binary glTF. Import the file into an empty scene with no linked materials. Count triangles after triangulation, primitives per mesh and material slots in use. A mesh split into three materials can emit three primitives even when Blender shows one object. Compare the imported pivot by rotating the object 90 degrees about its local axis. Check asymmetric landmarks to detect a mirrored conversion that a bounding box would miss. Open the same bytes in the receiving runtime with the source textures unavailable. Inspect its loader diagnostics for missing images, unsupported extensions and empty animation channels.
