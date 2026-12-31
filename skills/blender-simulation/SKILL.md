---
name: blender-simulation
description: Simulate Blender cloth draping, rigid body collisions, soft fabric, hair dynamics, fluids or smoke. Use for pinning, colliders, cache baking, Geometry Nodes physics and converting motion to keys. Also covers former cloth-sim, physics-sim, vfx-fx (merged 2026-12-31, see references/merged-*.md).
license: MIT
metadata:
  author: blender-agent-skills
  version: "2.1.2"
---

# Simulation and cached motion

Establish the frame rate, scale, gravity direction, collision thickness and intended delivery. Check the starting geometry before solver tuning. Intersections, zero-area faces and rapidly moving thin colliders often dominate the result.

## Choose a solver and a test interval

| Need | Approach |
|---|---|
| Falling rigid props | Rigid Body with simple moving colliders, then transform keys for export |
| A flag, fabric or drape | Classic Cloth with a pin group, collision surfaces and optional self-collision |
| Editable procedural cloth or hair | Blender 5.2+ bundled dynamics groups, with compatible colliders and effectors |
| Liquids, smoke or fire | Mantaflow domain, flows, effectors and a dedicated disk cache |
| Growth or trails | Geometry Nodes simulation zone with explicit state and a reproducible start frame |

```bash
python skills/blender-core/scripts/run_in_blender.py --blend props.blend --tool sim_setup -- --rigid --active Crate --passive Floor --density 500 --frames 1 60 --bake --to-keys --save drop.blend
python skills/blender-core/scripts/run_in_blender.py --blend fabric.blend --tool sim_setup -- --cloth Flag --preset cotton --pin Pin --colliders Pole --frames 1 80 --bake --save cloth.blend
python skills/blender-core/scripts/run_in_blender.py --blend fabric.blend --tool sim_setup -- --gn-cloth Sheet --colliders Table --set Bendiness=0.5 Stretchiness=0.1 --frames 1 40 --bake --save dynamics.blend
```

`--bake` in this helper **evaluates frames sequentially in the current process**. It reports the final positions and minimum Z. It does not create a durable disk cache for cloth or simulation zones. `--save` stores the scene setup. For independent frame jobs, write an appropriate cache or baked geometry and verify it after reopening.

## Rigid bodies

- Separate active bodies from passive colliders. Prefer a primitive when it fits and a convex hull for an irregular moving prop. Use mesh collision for a concave static surface when necessary. Confirm the shape selected for each object in `rigid`.
- Mass is estimated from evaluated volume times density. Check for open surfaces, units and a plausible mass ratio. Start with a low-speed drop or stack. Compare `result.<object>.min_z` to the actual floor height, then inspect the first contact, rebound and rest.
- For tunneling, compare travel per substep with wall thickness. Improve proxy thickness or increase substeps. For jitter, check collision margins, interpenetration, solver iterations and scale.
- `--to-keys` samples active world matrices, removes the rigid bodies from those objects and keys translation and quaternion rotation. Use an export copy. Check parent motion, constraints and the reopened animation before delivery.

## Fabric and hair

Use roughly even face sizes and enough resolution for the desired fold wavelength. Test a low-resolution proxy first. Verify `--pin` names a populated group and that hooks or armatures move the pinned vertices before simulation. Compare cloth density and stiffness under the same timestep using `cotton`, `silk`, `denim`, `leather` or `rubber`.

For the node system the script appends Cloth Dynamics and Collider assets. Inspect their installed inputs before assigning `--set Name=value`. Test stretch, collision radius, damping and constraint steps one at a time. Verify self-collision support on the target build. For hair, confirm the emitter's rest geometry and root attachment with `blender-hair-grooming`.

## Durable caches

For Mantaflow set the domain to liquid or gas and identify flows and obstacles. Use a unique cache directory per variant. Start with a small domain and a preview resolution. For an ALL cache, invoke `bpy.ops.fluid.bake_all()` with the domain active and check the returned operator status and files. A point cache or Geometry Nodes bake uses its own operator and data model.

After a change to topology, simulation inputs, frame rate or range, rebuild the affected cache. Reopen a copy in a fresh process, jump directly to a middle frame and compare it with sequential playback. Report the cache location, actual baked interval and whether random-access playback was verified.

## Gabungan skill redundan (2026-12-31)
Skill berikut digabung ke sini karena fungsi/pemicunya sama; isi penuhnya dipindah utuh ke file referensi di bawah, baca file itu saat topiknya muncul. Jangan cari folder lamanya lagi.
- Bekas `cloth-sim`: Garment blockout, cloth simulation, pin groups, and bake to shape keys or caches for characters and props in Blender via MCP. Isi penuh: `references/merged-cloth-sim.md`; file pendukung: `references/cloth-sim-bake-targets.md`, `references/cloth-sim-cloth-settings-presets.md`, `references/cloth-sim-pin-and-collide.md`.
- Bekas `physics-sim`: Rigid body, soft body, and destruction setups in Blender including constraints, cell fracture debris, and baked caches via MCP. Isi penuh: `references/merged-physics-sim.md`; file pendukung: `references/physics-sim-destruction-pipeline.md`, `references/physics-sim-rigid-body-presets.md`, `references/physics-sim-sim-bake-checklist.md`.
- Bekas `vfx-fx`: Cinematic and game VFX in Blender including smoke, fire, particles, trails, and Geometry Nodes FX setups via MCP. Isi penuh: `references/merged-vfx-fx.md`; file pendukung: `references/vfx-fx-fx-timing-brief.md`, `references/vfx-fx-game-fx-export.md`, `references/vfx-fx-volume-domain-rules.md`.
