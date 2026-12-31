# agent-skills-blender-3d

Blender 3D: modeling, rigging, animasi, lighting, render, export.

Kumpulan 36 skill untuk AI agent (Muse, Claude Code, dan agent lain yang membaca format `SKILL.md`). Setiap skill ada di folder `skills/<nama-skill>/` dengan `SKILL.md` sebagai pintu masuknya, plus file pendukung (referensi, script, template) bila ada.

## Cara pakai di agent lain

1. Clone repo ini, atau ambil folder skill yang dibutuhkan saja dari `skills/`.
2. Salin folder skill ke direktori skill agent kamu (mis. `~/.claude/skills/` untuk Claude Code, atau folder custom-skills agent kamu).
3. Agent membaca `name` + `description` di frontmatter `SKILL.md` untuk memutuskan kapan skill dipakai; isi lengkapnya dibaca saat skill terpicu.
4. Skill yang menyebut tool/library eksternal (mis. Blender, ffmpeg, Remotion) butuh tool itu terinstall terpisah; cara install per proyek dicatat di dalam skill-nya, tidak ada script instalasi yang dijalankan otomatis dari repo ini.

## Daftar skill (36)

| Skill | Deskripsi |
|---|---|
| [archviz](skills/archviz/SKILL.md) | Architectural visualization in Blender for interiors/exteriors with real-world scale, camera composition, PBR materials, and still/animation delivery via MCP. |
| [blender-addon-development](skills/blender-addon-development/SKILL.md) | Write or debug a Blender add-on or extension with an operator, panel, bpy.props, preferences or modal tools. Use for registration errors, manifest validation, package builds, bundled wheels and reload |
| [blender-animation](skills/blender-animation/SKILL.md) | Animate Blender objects and rigs with keyframes, F-curves, action slots and NLA clips. Retarget Mixamo or BVH mocap, bake a control rig to a game skeleton, extract root motion or check a walk cycle fo |
| [blender-asset-qa](skills/blender-asset-qa/SKILL.md) | Inspect a Blender mesh for z-fighting, floating parts, flipped normals, holes, UV defects, skin weights and missing textures. Use to review geometry or produce multi-angle visual checks before deliver |
| [blender-camera-framing](skills/blender-camera-framing/SKILL.md) | Fit a new Blender camera or check shot framing across animation frames. Use for cropped subjects, safe areas, product coverage, copy space, portrait or orthographic layouts, lens shift and near/far cl |
| [blender-character-rigging](skills/blender-character-rigging/SKILL.md) | Build and fit Blender armatures, Rigify metarigs and game skeletons. Use for IK/FK, skinning, weight painting, deform bones and stress poses when a mesh collapses at the joints. Also covers former rig |
| [blender-clothing](skills/blender-clothing/SKILL.md) | Make Blender clothing follow a character through poses and body morphs. Use for a shirt, pants or layered outfit, transfer skin weights, hide covered faces and check body clipping or poke-through. |
| [blender-code-film](skills/blender-code-film/SKILL.md) | Make a short 3D film in Blender written entirely in Python by an agent (Claude Fable 5.2, Claude Code, Codex): the shots and the look as data, a world built from code (procedural terrain, hundreds of  |
| [blender-compositing](skills/blender-compositing/SKILL.md) | Finish a Blender render in the compositor. Inspect scene effects, composite a still background plate with alpha, adjust scene-linear exposure and saturation, add bloom, and debug differences between V |
| [blender-core](skills/blender-core/SKILL.md) | Run bpy in Blender 5.2 LTS or 5.3 via MCP or headless CLI. Inspect a .blend, find tools, resolve API errors or plan a complete project from blockout or generated mesh to a game-ready character, baked  |
| [blender-director](skills/blender-director/SKILL.md) | Use when starting any Blender asset task, planning a production pipeline, coordinating multiple disciplines, or matching a reference photo/concept art. Invoke for game-ready assets, hard surface, envi |
| [blender-environment-kits](skills/blender-environment-kits/SKILL.md) | Build Blender terrain from noise or a heightmap, scatter trees and rocks by slope and height, export biome masks, or check modular wall and floor kit pieces against a snap grid. Also covers former env |
| [blender-export-pipelines](skills/blender-export-pipelines/SKILL.md) | Export assets to Unity, Unreal, Roblox, Godot or the web in FBX, glTF/GLB and USD. Choose axes, clips and scale. Re-import the delivery to compare dimensions, UVs, materials, skin, morph targets and a |
| [blender-facial-shapekeys](skills/blender-facial-shapekeys/SKILL.md) | Set up Blender shape keys and facial rigs. Use for ARKit blendshapes, lip-sync visemes, mirrored expressions, corrective morphs and drivers. Check whether keys actually deform the mesh. |
| [blender-game-optimization](skills/blender-game-optimization/SKILL.md) | Reduce triangle count, draw calls and texture memory for Blender game assets. Measure mobile, web, VR or desktop budgets, clean meshes, make LODs, or plan collision proxies and instancing. Also covers |
| [blender-gaussian-splats](skills/blender-gaussian-splats/SKILL.md) | Inspect and import 3D Gaussian splat scans from PLY or SPZ in Blender. Check point budgets, opacity, rotation and spherical harmonics, then preview a local crop or create a filtered copy. Native editi |
| [blender-geometry-nodes](skills/blender-geometry-nodes/SKILL.md) | Build or debug Blender Geometry Nodes tools, procedural modifiers, fields and attributes. Use to inspect sockets, wire a node tree from JSON, instance geometry, or work with repeat and simulation zone |
| [blender-hair-grooming](skills/blender-hair-grooming/SKILL.md) | Groom hair, fur or a beard on a Blender surface. Use for scalp masks, guide curves, interpolated children, curl, clumping, strand materials or game hair cards and their texture atlas. Also covers form |
| [blender-hardsurface-modeling](skills/blender-hardsurface-modeling/SKILL.md) | Model hard-surface props, furniture, vehicles and mechanical parts in Blender. Choose a bevel, boolean, subdivision and weighted normals stack, tune the silhouette and resolve pinching or shading seam |
| [blender-lighting-lookdev](skills/blender-lighting-lookdev/SKILL.md) | Set up Blender studio lighting, HDRI environments, three-point rigs, product backdrops and looping turntables. Use to judge materials under controlled light or present a finished asset. Also covers fo |
| [blender-modeler](skills/blender-modeler/SKILL.md) | Core Blender modeling specialist for Edit Mode, modifiers, collections, precision modeling, and scene organization. Use for general 3D modeling, blockouts, cleanup, non-destructive workflows, and scen |
| [blender-pbr-materials](skills/blender-pbr-materials/SKILL.md) | Build and texture Blender PBR materials. Wire Principled BSDF texture maps, ORM, normal, roughness, transparency and displacement with correct color spaces. Add edge wear, grime, rust or dust. Place a |
| [blender-pipeline-automation](skills/blender-pipeline-automation/SKILL.md) | Batch convert a folder of FBX, GLB, OBJ, USD or .blend files in headless Blender. Inventory a library, run a skill over multiple files, shard a job or diagnose CLI and CI automation. |
| [blender-rendering](skills/blender-rendering/SKILL.md) | Render stills, animation frames or previews in Blender Cycles, EEVEE or Workbench. Use for GPU selection, denoising, samples, color management, multi-camera jobs, EXR passes and MP4 output. Also cover |
| [blender-retopology-uv](skills/blender-retopology-uv/SKILL.md) | Retopologize a Blender sculpt or scan, unwrap UVs, pack islands, set texel density in px/m or prepare a lightmap. Choose manual edge flow, Quadriflow, Decimate or planar reduction. Also covers former  |
| [blender-scene-setup](skills/blender-scene-setup/SKILL.md) | Organize a Blender scene by units, naming conventions, origins and collections. Audit transforms and missing files, append or link libraries, manage overrides and build asset library catalogs. Also co |
| [blender-sculpting](skills/blender-sculpting/SKILL.md) | Sculpt organic forms and creatures in Blender. Use for multires detail, voxel remesh, dyntopo, masks, face sets and procedural sculpt operations before retopology or high-to-low baking. Also covers fo |
| [blender-simulation](skills/blender-simulation/SKILL.md) | Simulate Blender cloth draping, rigid body collisions, soft fabric, hair dynamics, fluids or smoke. Use for pinning, colliders, cache baking, Geometry Nodes physics and converting motion to keys. Also |
| [blender-stylized-npr](skills/blender-stylized-npr/SKILL.md) | Create anime, cartoon or cel shading in Blender. Use for toon bands, rim lighting, ink outlines, inverted hulls, Line Art, Grease Pencil and stylized rendering for games. |
| [blender-texture-baking](skills/blender-texture-baking/SKILL.md) | Bake a normal map, AO, curvature, thickness, ID or PBR texture set in Blender Cycles. Transfer high-poly sculpt detail to a low-poly mesh or flatten a procedural material for export. Also covers forme |
| [blender-video-editing](skills/blender-video-editing/SKILL.md) | Edit rendered shots, footage, music, titles and crossfades into an MP4 or image sequence in Blender's VSE. Track features and solve a camera in a live Clip Editor for a VFX match move. |
| [blender-weather-fx](skills/blender-weather-fx/SKILL.md) | Light a Blender sky for dawn, golden hour, sunset or a moonlit night with stars. Set exposure and volumetric fog. Create looping rain, snow, ash or embers, wet surfaces, puddles, ripples, snow cover a |
| [character-artist](skills/character-artist/SKILL.md) | AAA character modeling for human anatomy, stylization, facial topology, clothing, hair, and animation-ready meshes. Use for game characters, facial expressions, and production character assets in Blen |
| [creature-artist](skills/creature-artist/SKILL.md) | AAA creature modeling for fantasy, aliens, monsters, and organic creature design with believable anatomy and movement. Use for creature blockouts, muscle flow, bone structure, and animation-ready crea |
| [vegetation-artist](skills/vegetation-artist/SKILL.md) | Vegetation and foliage authoring for Blender including trees, plants, grass cards, canopy LODs, and game-friendly leaf atlases via MCP. |
| [vehicle-artist](skills/vehicle-artist/SKILL.md) | Dedicated vehicle modeling for cars, trucks, aircraft, ships, boats, mechs, and transit assets with proportion, panel flow, and game LOD awareness in Blender via MCP. |

## Atribusi & lisensi

Sebagian skill di repo ini adalah ringkasan pola pemakaian yang ditulis ulang dari repo/dokumentasi pihak ketiga, bukan salinan mentah. Sumber dan lisensi aslinya dicantumkan di [ATTRIBUTION.md](ATTRIBUTION.md) dan di dalam `SKILL.md` masing-masing; hak cipta tetap milik pemilik aslinya. Skill tanpa atribusi pihak ketiga boleh dipakai bebas dengan atribusi ke repo ini. Periksa lisensi asal sebelum pemakaian komersial, terutama skill berlisensi GPL/AGPL dan yang lisensinya source-available.

Bagian dari seri repo klaster skill: lihat indeks di repo `agent-skills-index`.
