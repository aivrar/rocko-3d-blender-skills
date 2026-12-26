# Rocko 3D Blender Skills

> Official MIT Skill Pack (`v1.0.0`) for [**Agent Rocko**](https://github.com/aivrar/AgentRocko) (`topic:agent-rocko-skill`).

Curated 3D and Blender production workflows covering blockout to game-ready GLB export, UV unwrapping and PBR baking, skeleton rigging and skinning weights, watertight mesh QA and LODs, and Gaussian splat cleanup.

- **Wiki & Reference:** [GitHub Wiki](https://github.com/aivrar/rocko-3d-blender-skills/wiki)
- **Releases & Checksums:** [Latest Release (`v1.0.0`)](https://github.com/aivrar/rocko-3d-blender-skills/releases/latest)
- **Companion Rocko Apps:** [Rocko 3D Studio](https://github.com/aivrar/rocko-3d-studio) · [Rocko CAD Studio](https://github.com/aivrar/rocko-cad-studio) · [Rocko Game Studio](https://github.com/aivrar/rocko-game-studio)
- **Catalog:** [All Official Skill Packs](https://github.com/topics/agent-rocko-skill) · [Agent Rocko Ecosystem](https://agentrocko.com/projects/)

## Included Skills (5 Skills · 8 Curated Lessons)

| Skill | Purpose | File |
| --- | --- | --- |
| `blockout-to-game-ready-glb` | Convert a 3D greybox silhouette in Blender into a clean, metric-scaled, transform-applied, game-ready glTF 2.0 binary (GLB) asset. | [`skills/blockout-to-game-ready-glb.md`](skills/blockout-to-game-ready-glb.md) |
| `gaussian-splat-cleanup` | Inspect, prune, align, and optimize 3D Gaussian Splat (.ply and .splat) captures for clean real-time rendering in SuperSplat and gsplat workflows. | [`skills/gaussian-splat-cleanup.md`](skills/gaussian-splat-cleanup.md) |
| `mesh-watertight-qa-and-lod` | Audit and repair mesh watertightness, manifold integrity, and normals with Blender, trimesh, manifold3d, and Open3D, then generate verified LOD chains. | [`skills/mesh-watertight-qa-and-lod.md`](skills/mesh-watertight-qa-and-lod.md) |
| `skeleton-rigging-and-weights` | Build clean game-ready armatures, validate automated UniRig or manual rigs, enforce 4-bone normalized skinning weights, and stress-test deformations. | [`skills/skeleton-rigging-and-weights.md`](skills/skeleton-rigging-and-weights.md) |
| `uv-unwrap-and-pbr-bake` | Author distortion-free UVs with uniform texel density and bake clean MikkTSpace PBR maps (Normal, AO, ORM) ready for real-time engines. | [`skills/uv-unwrap-and-pbr-bake.md`](skills/uv-unwrap-and-pbr-bake.md) |

## Install in Agent Rocko

1. Open **Work → Role Packs** inside [Agent Rocko](https://github.com/aivrar/AgentRocko).
2. Search `topic:agent-rocko-skill` or paste `https://github.com/aivrar/rocko-3d-blender-skills` into **Import from GitHub**.
3. Review the preflight diff and secret scan, then approve installation.
4. Skills stage inert into the target role's **Value Check Skill Inbox** and lessons merge non-destructively.

Offline install: download `rocko-3d-blender-skills-v1.0.0.rocko-role.zip` and `SHA256SUMS.txt` from [GitHub Releases](https://github.com/aivrar/rocko-3d-blender-skills/releases/latest) and import the verified ZIP.

## License

MIT — see [`LICENSE`](LICENSE).
