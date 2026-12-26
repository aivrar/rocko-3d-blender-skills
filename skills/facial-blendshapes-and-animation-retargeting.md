---
name: facial-blendshapes-and-animation-retargeting
description: "Author ARKit-compatible facial blendshapes, clean NLA action clips, root-motion extraction, and cross-rig animation retargeting."
---

# Facial blendshapes and animation retargeting

## Map facial channels on a fixed basis

Freeze vertex count, ordering and neutral head orientation before creating relative shape keys. Duplicate Basis for each channel, retain the neutral lip seal, and sculpt only the intended delta. Use subject-left for eyeBlinkLeft and jawOpen for jaw depression. Compare the channel inventory by exact spelling against the consumer's ARKit mapping, including left and right variants. At weights 0, 0.5 and 1 inspect the lid over the eyeball in profile. Test jawOpen with mouthClose: the jaw must stay lowered as the lips close. Tune combinations on a test action and bake any driver-dependent correction into supported channels for delivery.

## Retarget in calibrated rest space

Map source hips, chest, limbs and hands to target bones by anatomical role. Save the rest rotation offset for each mapped pair in consistent parent-local coordinates. Align axes with a calibration pose before transferring animated rotation deltas. Copying raw Euler components across different bone rolls can twist a stationary forearm. Use quaternion continuity between sampled keys and scale translation by measured target to source leg length. During a planted interval measure heel displacement in world space and correct the pelvis or solve the leg against a fixed contact marker. Inspect toes separately during foot roll so the correction does not pin the whole foot flat.

## Separate locomotion and clip ranges

Choose the ground plane in the working rig. Sample the global pelvis trajectory and extract horizontal displacement and heading to a root track. Remove that transform from the child in the corresponding parent space so composing root and child reproduces the original world pose. Preserve vertical bounce on the hips for a grounded walk. Make an in-place version by suppressing the extracted travel on a duplicate action. Bake constraints at the delivery frame rate. Put one named clip on each intended NLA track, isolate tracks during inspection and check strip scale, repeats and frame offsets. Compare first and last contact poses and the accumulated displacement of two cycles.

## Isolate deformation errors

Create a short diagnostic action. At frame 1 record rest pose, at 10 bend one elbow to 90 degrees, at 20 pronate the forearm, then combine both at frame 30. Mark a strip of vertices along the sleeve seam so axial rotation is visible. If the single bend caves in, move support loops or redistribute weights across the hinge. If axial rotation produces a narrow spiral, add a deforming twist segment aligned to the forearm axis. Drive its local twist by a fraction of the wrist's relative twist and blend rings along the length. Bake driven motion to deform bones and replay with constraints disabled on a duplicate. Inspect the wrist for double rotation.

## Verify the skin in its delivery pose

On the exported mesh count positive influences by joint index, ignoring zero padding in the weight accessor. Check that every index references the correct skin and that each vertex sum is within the quantization tolerance of one. Sort influences on a sample vertex near each joint before and after pruning. Four small torso influences can displace the finger bone if automatic heat binding crossed a narrow air gap. Paint the intended group back, clean tiny values and normalize again. Compare the imported mesh in bind pose and under a root translation of exactly one meter. Detached accessories often reveal a missing parent or a second armature modifier.

## Measure the evaluated asset

Place two named locators at the endpoints of a known dimension. Measure their world-space separation before applying transforms. A 240 mm panel should span 0.240 Blender units in a meter scene. Changing the unit label alone leaves its coordinates untouched. Multiply the import root uniformly by the intended length divided by the measured length. Confirm a second dimension on a perpendicular axis before baking the correction into mesh data. Keep the locators outside the delivery collection. A tape measurement along a rotated edge and an axis-aligned bounding box answer different questions; record which one the specification calls for.

## Round-trip the delivery collection

Export one collection to a fresh binary glTF. Import the file into an empty scene with no linked materials. Count triangles after triangulation, primitives per mesh and material slots in use. A mesh split into three materials can emit three primitives even when Blender shows one object. Compare the imported pivot by rotating the object 90 degrees about its local axis. Check asymmetric landmarks to detect a mirrored conversion that a bounding box would miss. Open the same bytes in the receiving runtime with the source textures unavailable. Inspect its loader diagnostics for missing images, unsupported extensions and empty animation channels.
