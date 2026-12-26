---
name: gaussian-splat-cleanup
description: "Inspect, prune, align, and optimize 3D Gaussian Splat (.ply and .splat) captures for clean real-time rendering in SuperSplat and gsplat workflows."
---

# Gaussian Splat Cleanup

Use this procedure when inspecting, cleaning, and preparing 3D Gaussian Splat captures (`.ply` and `.splat`) for interactive web or engine playback.

## 1. Inspect Raw Capture Metadata
- Verify file format header, total splat count, spherical harmonics degree (SH0 diffuse-only versus SH3 full view-dependent specular), opacity range, scale distribution, and bounding box before opening in a heavy viewer.
- Flag immediate red flags: NaN or infinite attribute values, excessive splat counts (over 1.5 million splats for interactive web targets), or wildly bloated bounding boxes caused by distant sky floaters.

## 2. Prune Floaters, Ghosts, and Needles
- Open the capture in SuperSplat (or process via a deterministic gsplat script) and apply a clean spatial bounding crop around the subject volume to strip distant background noise.
- Filter out near-transparent ghost splats (opacity below a conservative threshold such as `0.02`) that waste fill-rate sorting cost without contributing visible detail.
- Inspect and remove elongated needle splats (extreme aspect ratios with oversized primary scale axis) that pop across the camera lens from grazing angles.
- Clean up floor contact borders and occluded underside clutter so the subject sits cleanly when placed on a virtual stage.

## 3. Align Coordinate Frame and Metric Scale
- Rotate the splat cloud so the captured ground plane sits level on the horizontal reference plane (`Y = 0` for Y-up web viewers, `Z = 0` for Z-up Blender scenes) and remove arbitrary photogrammetry tilt.
- Translate the subject base center to the world origin `(0, 0, 0)` so orbit cameras rotate naturally around the focal object.
- Calibrate uniform scale against a known real-world reference dimension in the scene (door height, table width, or calibration marker) so 1 unit equals 1 meter.

## 4. Optimize Payload and Verify Multi-Angle QA
- Drop higher-order spherical harmonics bands (SH1 to SH3) when materials are mostly diffuse; keeping SH0 alone often cuts payload size by more than 60 percent with minimal visual loss.
- Export clean `.splat` or compressed `.ply` bundles targeting under 15 to 30 MB for responsive web streaming.
- Orbit 360 degrees at low, eye-level, and top-down elevations while monitoring sort time and frame rate to confirm zero floating artifacts, clean edges, and stable 60 FPS playback.
