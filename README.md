# Rocko 3D Blender Skills

![Rocko 3D Blender Skills](https://agentrocko.com/assets/skills/rocko-3d-blender-skills-hero.png)

Version 2.0.0 · MIT · aivrar

Production 3D and Blender workflows covering metric GLB export, UV and PBR cage baking, rigging and blendshapes, watertight LODs, bpy automation, Geometry Nodes, CAD decimation, and Gaussian splat cleanup.

## Install in Agent Rocko

1. Online, open **Work → Role Packs → Import from GitHub** and enter `https://github.com/aivrar/rocko-3d-blender-skills`.
2. Offline, obtain the v2.0.0 role pack ZIP and release checksum on a connected machine. Verify the archive against the checksum, transfer it, then select the local ZIP in Role Packs.
3. Review the version, preflight diff and secret scan before approving. Look for the procedures in the role’s Value Check Skill Inbox.

[Wiki](https://github.com/aivrar/rocko-3d-blender-skills/wiki) · [Latest release](https://github.com/aivrar/rocko-3d-blender-skills/releases/latest)

## Skills

- [blockout-to-game-ready-glb](skills/blockout-to-game-ready-glb.md) — Convert a 3D greybox silhouette in Blender into a clean, metric-scaled, transform-applied, game-ready glTF 2.0 binary asset.
- [uv-unwrap-and-pbr-bake](skills/uv-unwrap-and-pbr-bake.md) — Author distortion-free UVs with uniform texel density and bake clean MikkTSpace PBR maps ready for real-time engines.
- [skeleton-rigging-and-weights](skills/skeleton-rigging-and-weights.md) — Build clean deformation armatures, enforce 4-bone normalized skinning weights, twist bones, and stress-test deformations.
- [mesh-watertight-qa-and-lod](skills/mesh-watertight-qa-and-lod.md) — Diagnose and repair non-manifold geometry, build clean multi-tier LOD chains, and author physics collision hulls.
- [gaussian-splat-cleanup](skills/gaussian-splat-cleanup.md) — Inspect, denoise, crop, align, and optimize 3D Gaussian Splatting captures for fast interactive web playback.
- [blender-python-bpy-automation](skills/blender-python-bpy-automation.md) — Write headless Blender Python scripts for deterministic procedural modeling, batch modifiers, material assignment, and repeatable GLB export.
- [geometry-nodes-and-procedural-assets](skills/geometry-nodes-and-procedural-assets.md) — Build parametric Geometry Nodes generators for modular architecture, cables, trim meshes, and instanced props with clean export attributes.
- [sculpting-retopology-and-baking](skills/sculpting-retopology-and-baking.md) — Retopologize high-resolution sculpts into animation-ready edge loops and bake artifact-free normal, AO, and curvature maps with explicit cages.
- [procedural-shader-nodes-and-baking](skills/procedural-shader-nodes-and-baking.md) — Author procedural Blender shader graphs with wear, dirt, and edge-curvature masks and bake them down to clean portable PBR image maps.
- [facial-blendshapes-and-animation-retargeting](skills/facial-blendshapes-and-animation-retargeting.md) — Author ARKit-compatible facial blendshapes, clean NLA action clips, root-motion extraction, and cross-rig animation retargeting.
- [cad-to-game-ready-optimization](skills/cad-to-game-ready-optimization.md) — Convert dense CAD tessellations from STEP, STL, CadQuery, and OpenSCAD into crisp low-poly game meshes with weighted normals.
- [blender-mcp-trimesh-and-ashen-handoff](skills/blender-mcp-trimesh-and-ashen-handoff.md) — Coordinate external Blender MCP tools, vet CC0 asset textures, and validate trimesh triangle bridges for Ashen Core and Rocko 3D Studio.

## Lessons

1. Verify manifold topology before rigging, baking, or printing
2. Enforce strict metric scale and applied transforms
3. Set explicit triangle and draw-call budgets per asset tier
4. Audit every exported GLB in a clean viewer and metadata check
5. Maintain consistent UV texel density and mipmap padding
6. Assign exact sRGB versus linear color space on PBR maps
7. Cap vertex skinning to four normalized bone influences
8. Prune floating ghosts and align axes on Gaussian splats
9. Trace a projection error
10. Isolate deformation errors
11. Choose reduction from projected error
12. Decode Gaussian attributes before filtering
13. Transform the whole Gaussian
14. Build from explicit Blender data
15. Evaluate modifiers without leaking temporary data
16. Set generator domains and sockets
17. Route loops on the sculpt
18. Construct a measurable shader
19. Bake a graph one signal at a time
20. Map facial channels on a fixed basis
21. Retarget in calibrated rest space
22. Tessellate to a chord tolerance
23. Preserve face corners across the triangle bridge
24. Check texture provenance and receiver parity

---

## Part of the Agent Rocko Ecosystem

This skill pack is built for [**Agent Rocko**](https://github.com/aivrar/AgentRocko) — an open-source, MIT-licensed local-first multi-agent AI desktop workspace for Windows and Linux. Install any official app directly from **Apps → Discover** (`topic:agent-rocko-app`) or any official skill pack from **Work → Role Packs** (`topic:agent-rocko-skill`).

### Official MIT Rocko Apps (12 Apps)

| Project | Version | What It Does | Links |
| --- | --- | --- | --- |
| [**Agent Rocko**](https://github.com/aivrar/AgentRocko) | **Core Hub** | Local-first multi-agent AI desktop workspace (Windows & Linux), Canvas apps, Role/Skill Packs & GPU creative studios | [Website](https://agentrocko.com/) · [Wiki](https://github.com/aivrar/AgentRocko/wiki) · [Windows `.exe`](https://github.com/aivrar/AgentRocko/releases/latest) |
| [**Rocko App Manager**](https://github.com/aivrar/rocko-app-manager) | `v1.2.2` | Starter hub & visual App Builder — pin apps, wrap GitHub repos, design `rocko-app.json` blueprints | [Wiki](https://github.com/aivrar/rocko-app-manager/wiki) · [Releases](https://github.com/aivrar/rocko-app-manager/releases) |
| [**Rocko DAW**](https://github.com/aivrar/rocko-daw) | `v0.4.1` | AI-native multi-track DAW — tactile piano roll, live stereo oscilloscope & FFT, per-track FX rack, FluidSynth WAV synthesis, Overtone 48 kHz mastering & ACE-Step 1.5 | [Wiki](https://github.com/aivrar/rocko-daw/wiki) · [Releases](https://github.com/aivrar/rocko-daw/releases) |
| [**Rocko 3D Studio**](https://github.com/aivrar/rocko-3d-studio) | `v0.4.2` | 3D Asset Factory — WebGL2 Cook-Torrance PBR viewport, shared `ashen_core` rendering, opt-in installers (`TRELLIS.2`, `TripoSR`, `UniRig`, `Hunyuan3D-2`, `HY-Motion-1.0`, `nerfstudio`) & procedural meshes | [Wiki](https://github.com/aivrar/rocko-3d-studio/wiki) · [Releases](https://github.com/aivrar/rocko-3d-studio/releases) |
| [**Rocko Game Studio**](https://github.com/aivrar/rocko-game-studio) | `v0.3.3` | Co-driven 2D & 3D playable game workbench — JS engine packs (Three.js/PlayCanvas/Phaser/Rapier/Gelatin/Rigby2D), Godot 4, shared Raea MP4 render & portable HTML5 export | [Wiki](https://github.com/aivrar/rocko-game-studio/wiki) · [Releases](https://github.com/aivrar/rocko-game-studio/releases) |
| [**Rocko CAD Studio**](https://github.com/aivrar/rocko-cad-studio) | `v0.3.1` | Code-first parametric mechanical CAD & 3D printing workbench in millimeters — CNC 3D viewport, printability checks, CadQuery/OpenSCAD/FreeCAD installers & binary STL/OBJ export | [Wiki](https://github.com/aivrar/rocko-cad-studio/wiki) · [Releases](https://github.com/aivrar/rocko-cad-studio/releases) |
| [**Rocko Motion Studio**](https://github.com/aivrar/rocko-motion-studio) | `v0.3.3` | Code-first 60 FPS motion graphics, explainers & launch video workbench — shared `raea` & `ashen_core`, `openmontage`, `bloodshot`, beat-synced timeline, Brand Kits & VME handoff | [Wiki](https://github.com/aivrar/rocko-motion-studio/wiki) · [Releases](https://github.com/aivrar/rocko-motion-studio/releases) |
| [**Rocko Code IDE**](https://github.com/aivrar/rocko-code-ide) | `v0.1.2` | VS Code-inspired co-driven codebase workbench — live diffs, SHA-256 locking, local Git, diagnostics, bounded runner & Stage 2 OpenVSCode status | [Wiki](https://github.com/aivrar/rocko-code-ide/wiki) · [Releases](https://github.com/aivrar/rocko-code-ide/releases) |
| [**Rocko LoRA Studio**](https://github.com/aivrar/rocko-lora-studio) | `v0.2.1` | FLUX.2, Wan 2.2, Qwen-Image, LTX-Video, HunyuanVideo, Z-Image Turbo, Flux, Wan 2.1 & SDXL LoRA training studio wrapping `ostris/ai-toolkit` | [Wiki](https://github.com/aivrar/rocko-lora-studio/wiki) · [Releases](https://github.com/aivrar/rocko-lora-studio/releases) |
| [**Rocko Model Arena**](https://github.com/aivrar/rocko-model-arena) | `v0.1.0` | Zero-dependency blind side-by-side AI evaluation lab — shuffled cards, unique-word diff highlights, local Elo leaderboard (base 1500, K=32) & Markdown/JSON scorecards | [Wiki](https://github.com/aivrar/rocko-model-arena/wiki) · [Releases](https://github.com/aivrar/rocko-model-arena/releases) |
| [**Rocko Talking Studio**](https://github.com/aivrar/rocko-talking-studio) | `v0.3.1` | Audio-driven lip-sync & portrait expression studio — 1-click isolated `MuseTalk` & `LivePortrait` runtime installers, TTS integration & VME handoff | [Wiki](https://github.com/aivrar/rocko-talking-studio/wiki) · [Releases](https://github.com/aivrar/rocko-talking-studio/releases) |
| [**Rocko Torrent**](https://github.com/aivrar/rocko-torrent) | `v0.1.4` | BitTorrent & open-weight AI model downloader — PirateFace, NostrFace, AcademicTorrents, Internet Archive, Torznab, magnets, optional seeding & static GGUF safety scanning | [Wiki](https://github.com/aivrar/rocko-torrent/wiki) · [Releases](https://github.com/aivrar/rocko-torrent/releases) |
| [**Rocko Train Studio**](https://github.com/aivrar/rocko-train-studio) | `v0.2.3` | Full-spectrum local model & adapter trainer (LLM QLoRA, VLM, `FLUX.2`, `Wan 2.2`, `LTX-Video`, `Kokoro-82M`, `ACE-Step 1.5`, `Whisper`, embeddings & `AnyFlow`) + static GGUF safety checks | [Wiki](https://github.com/aivrar/rocko-train-studio/wiki) · [Releases](https://github.com/aivrar/rocko-train-studio/releases) |

### Official Curated MIT Skill Packs (6 Packs · `v2.0.0` · `74` Deep Skills, `140` Lessons · [`topic:agent-rocko-skill`](https://github.com/topics/agent-rocko-skill))

Install directly inside Agent Rocko via **Work → Role Packs → Discover & Import → Search GitHub (Skill Packs)**:

| Skill Pack | Version | Included Craft | Links |
| --- | --- | --- | --- |
| [**Rocko GameDev Skills**](https://github.com/aivrar/rocko-gamedev-skills) | `v2.0.0` | 24 deep skills, 40 lessons — photoreal Three.js/WebGPU, every visual style, GPU/CPU speed & compression, all engines, combat feel, procedural worlds, adaptive audio & rollback netcode | [Wiki](https://github.com/aivrar/rocko-gamedev-skills/wiki) · [Release](https://github.com/aivrar/rocko-gamedev-skills/releases/latest) |
| **Rocko 3D Blender Skills** *(this pack)* | `v2.0.0` | 12 deep skills, 24 lessons — metric GLB, UV/PBR cage baking, rigging/blendshapes, watertight LODs, bpy automation, Geometry Nodes, CAD decimation & Blender MCP/Ashen handoff | [Wiki](https://github.com/aivrar/rocko-3d-blender-skills/wiki) · [Release](https://github.com/aivrar/rocko-3d-blender-skills/releases/latest) |
| [**Rocko Motion Video Skills**](https://github.com/aivrar/rocko-motion-video-skills) | `v2.0.0` | 10 deep skills, 20 lessons — damped beat-reactor envelopes, spring/easing choreography, 3D/Ashen shots, VME/FFmpeg bt709 rendering, -14 LUFS audio ducking & shortform cuts | [Wiki](https://github.com/aivrar/rocko-motion-video-skills/wiki) · [Release](https://github.com/aivrar/rocko-motion-video-skills/releases/latest) |
| [**Rocko UI Craft Skills**](https://github.com/aivrar/rocko-ui-craft-skills) | `v2.0.0` | 10 deep skills, 20 lessons — OKLCH/WCAG/APCA color systems, fluid typography, concentric surfaces/shadows/icons, purposeful motion, UX copy/tokens & zero-jank Canvas UI | [Wiki](https://github.com/aivrar/rocko-ui-craft-skills/wiki) · [Release](https://github.com/aivrar/rocko-ui-craft-skills/releases/latest) |
| [**Rocko Gemini Dev Skills**](https://github.com/aivrar/rocko-gemini-dev-skills) | `v2.0.0` | 10 deep skills, 20 lessons — context caching, multimodal verification, structured tool loops, thinking budgets, streaming retries, eval harnesses & Search/Code grounding | [Wiki](https://github.com/aivrar/rocko-gemini-dev-skills/wiki) · [Release](https://github.com/aivrar/rocko-gemini-dev-skills/releases/latest) |
| [**Rocko Game Modding Skills**](https://github.com/aivrar/rocko-game-modding-skills) | `v2.0.0` | 8 deep skills, 16 lessons — sandbox isolation, Unreal/Unity/Godot/Bethesda loaders, DDS/BC7 normals, skeleton retargeting, audio banks, digest rollback & VME showcases | [Wiki](https://github.com/aivrar/rocko-game-modding-skills/wiki) · [Release](https://github.com/aivrar/rocko-game-modding-skills/releases/latest) |

> **Explore more:** [agentrocko.com](https://agentrocko.com/) · [User Manual](https://agentrocko.com/manual/) · [All Projects](https://agentrocko.com/projects/) · [Rocko Apps Guide](https://github.com/aivrar/AgentRocko/wiki/Rocko-Apps) · [Role & Skill Packs Guide](https://github.com/aivrar/AgentRocko/wiki/Role-and-Skill-Packs)

## License

MIT — see [LICENSE](LICENSE).
