---
name: skeleton-rigging-and-weights
description: "Build clean game-ready armatures, validate automated UniRig or manual rigs, enforce 4-bone normalized skinning weights, and stress-test deformations."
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
