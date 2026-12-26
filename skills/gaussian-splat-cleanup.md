---
name: gaussian-splat-cleanup
description: "Inspect, denoise, crop, align, and optimize 3D Gaussian Splatting captures for fast interactive web playback."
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
- Drop higher-order spherical harmonics bands (SH1 to SH3) when materials are mostly diffuse; keeping SH0 alone reduces attribute storage in formats that omit discarded coefficients.
- Export clean `.splat` or compressed `.ply` bundles targeting under 15 to 30 MB for responsive web streaming.
- Orbit 360 degrees at low, eye-level, and top-down elevations while monitoring sort time and frame rate to confirm zero floating artifacts, clean edges, and measure playback against the target frame budget.

## Decode Gaussian attributes before filtering

Read the property declarations and exporter convention for the PLY. In the common training layout opacity is a logit and axis scales are logarithmic. Decode alpha with sigmoid and each radius with exp before comparing physical values. An opacity logit of zero gives alpha 0.5. Applying a threshold of 0.02 directly to logits removes much more than transparent dust. Normalize valid quaternions, confirm component order against an elongated reference splat and count nonfinite records separately. Preserve a mapping to original row indices so a thin antenna or wisp of hair clipped by a trial filter can be restored.

## Transform the whole Gaussian

Fit the floor plane from a patch of well-observed ground. Exclude shadows and wall points. Rotate its normal to the target up axis and translate a measured contact point onto the stage. Apply the same rotation to ellipsoid orientations and multiply all three linear radii by the uniform scene scale. Equivalently transform each covariance by A times covariance times transpose of A. Rotating centers alone leaves anisotropic kernels leaning the old way. For view-dependent coefficients keep the direction basis consistent using the format's supported rotation or a scene-node transform. Check a glossy edge from two opposite views after conversion.

## Profile visible overlap

Save a fixed camera path through a frontal view, an edge-on view and a close pass. For each candidate encode, record bytes transferred, decoded memory, time to first complete frame and frame times after warmup at a fixed resolution. At 60 Hz each frame has about 16.7 ms. Large translucent splats near the lens can dominate blending time even after count reduction. Color removed points as a separate overlay to find filters cutting dense surface coverage. Compare edges against both dark and light backgrounds. If SH reduction changes a highlight during the orbit, keep its original coefficients and try cropping empty surroundings first.
