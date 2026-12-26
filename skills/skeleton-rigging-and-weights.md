---
name: skeleton-rigging-and-weights
description: "Build clean deformation armatures, enforce 4-bone normalized skinning weights, twist bones, and stress-test deformations."
---

# Skeleton Rigging and Weights

Use this procedure when rigging characters or articulated creatures in Blender or preparing static meshes for automated rigging with UniRig.

## 1. Prepare the Mesh Before Rigging
- Confirm the character stands in a symmetric A-pose or T-pose facing negative Y, centered on X = 0, with feet resting cleanly on Z = 0.
- Verify metric height (for example 1.70 to 1.85 m for an adult humanoid), applied transforms (`Scale 1.0, 1.0, 1.0`), outward-facing normals, and sufficient edge-loop density (at least three loops) around knees, elbows, shoulders, and fingers.

## 2. Build or Audit the Armature Hierarchy
- Use a single root bone at world origin `(0, 0, 0)` for root-motion support, parenting the pelvis (`Hips`) beneath it.
- Enforce symmetric naming with `.L` and `.R` suffixes (`UpperArm.L`, `UpperArm.R`, `Thigh.L`, `Thigh.R`) so mirroring, retargeting, and pose flipping work reliably.
- Whether authored manually or generated via UniRig, inspect every joint pivot in Orthographic Front and Side views: align shoulders slightly back from the chest midline, place knees slightly forward to define bend direction, and verify consistent bone roll along limb chains.
- Keep total deforming bone count within target engine limits (typically under 65 bones for mobile and web, under 120 for desktop heroes).

## 3. Skinning Weight Hygiene
- Bind the mesh with automatic weights or imported UniRig weights, then immediately clean up cross-limb bleed (such as left thigh pulling right thigh vertices, or torso pulling upper arm sleeves).
- Run `Limit Total` to `4` bone influences per vertex and `Normalize All` across all deforming vertex groups so GPU skinning matches Blender preview identically.
- Check for zero-weight orphan vertices (vertices left behind at origin when moving the root bone) and remove unused vertex groups before export.

## 4. Deformation Stress-Test and Export QA
- Create a temporary range-of-motion test action spanning extreme poses: full overhead reach, deep squat, spine twist, fist curl, and ankle flex.
- Fix collapsing elbow or shoulder volume with clean weight gradients before deleting temporary test keys (or keep only approved production animations in NLA tracks).
- Export to GLB with `Include Skinning` enabled and verify in a clean engine preview that rest pose, bone hierarchy, and animation playback show zero exploding vertices or inverted joints.

## Isolate deformation errors

Create a short diagnostic action. At frame 1 record rest pose, at 10 bend one elbow to 90 degrees, at 20 pronate the forearm, then combine both at frame 30. Mark a strip of vertices along the sleeve seam so axial rotation is visible. If the single bend caves in, move support loops or redistribute weights across the hinge. If axial rotation produces a narrow spiral, add a deforming twist segment aligned to the forearm axis. Drive its local twist by a fraction of the wrist's relative twist and blend rings along the length. Bake driven motion to deform bones and replay with constraints disabled on a duplicate. Inspect the wrist for double rotation.

## Verify the skin in its delivery pose

On the exported mesh count positive influences by joint index, ignoring zero padding in the weight accessor. Check that every index references the correct skin and that each vertex sum is within the quantization tolerance of one. Sort influences on a sample vertex near each joint before and after pruning. Four small torso influences can displace the finger bone if automatic heat binding crossed a narrow air gap. Paint the intended group back, clean tiny values and normalize again. Compare the imported mesh in bind pose and under a root translation of exactly one meter. Detached accessories often reveal a missing parent or a second armature modifier.

## Retarget in calibrated rest space

Map source hips, chest, limbs and hands to target bones by anatomical role. Save the rest rotation offset for each mapped pair in consistent parent-local coordinates. Align axes with a calibration pose before transferring animated rotation deltas. Copying raw Euler components across different bone rolls can twist a stationary forearm. Use quaternion continuity between sampled keys and scale translation by measured target to source leg length. During a planted interval measure heel displacement in world space and correct the pelvis or solve the leg against a fixed contact marker. Inspect toes separately during foot roll so the correction does not pin the whole foot flat.
