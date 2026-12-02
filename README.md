# Ramayan

- **Working project name:** Ramayan
- **Format:** Native, single-player, third-person 3D story adventure for Android and PC
- **Engine baseline:** Godot 4.x, standard edition, with GDScript
- **Current stage:** Foundation only — this repository is **not yet a playable game**

> This project is intended to be a respectful, research-led interactive adaptation of the Ramayana. Narrative material must distinguish primary sources, regional traditions, and original connective writing rather than treating every version of the epic as interchangeable.

## 1. Purpose and current repository state

This repository began as a greenfield project. The initial `main` commit contained only a short `README.md`; there was no existing engine project, source code, asset pipeline, or build configuration to preserve.

This foundation change deliberately establishes only:

- A minimal Godot 4 project configuration.
- A runtime/source-asset/test/tools directory structure.
- Git ignore, line-ending, and binary-file rules.
- The engine recommendation, architecture, production workflows, and milestone gates documented here.

It deliberately does **not** contain gameplay code, a main scene, characters, environments, dialogue, cinematics, export presets, or generated game content. Those must be delivered in small, reviewable milestones.

### Non-negotiable constraints

1. **No web-game substitute.** Browser exports, HTML/JavaScript shells, and web-based mock-ups are not product deliverables.
2. **Native Android and PC targets.** Windows is the initial PC target; Linux can be added after the Windows path is stable.
3. **No paid assets or APIs.** Use original work and appropriately licensed free/open resources. Do not add paid SDKs, hosted generation services, or runtime dependencies on external AI APIs.
4. **No monolithic generation.** Each prototype, vertical slice, chapter, and major system requires its own reviewable change.
5. **No direct pushes to `main`.** Work is performed on feature branches and merged through review.
6. **No unclear asset provenance.** Every third-party asset must have a recorded source, author, license, and required attribution before it enters a release candidate.

## 2. Recommendation at a glance

| Area | Recommendation | Reason |
|---|---|---|
| Engine | **Godot 4.x stable, standard edition** | MIT-licensed, no required online services, native desktop/Android export, strong scene composition, and a practical glTF pipeline |
| Language | **GDScript first** | Fast iteration and tight editor integration without adding a .NET dependency; use typed GDScript for larger systems |
| Native acceleration | Optional **C++ GDExtension only after profiling** | Avoid premature complexity; optimize measured bottlenecks rather than rewriting gameplay by default |
| Renderer | **Godot Mobile renderer**, with scalable quality profiles | One Vulkan-class rendering path for the initial Android/PC target; avoids building around desktop-only effects |
| PC target | Windows 10/11, 64-bit | Establish one PC export and test matrix before adding other desktop platforms |
| Android target | Vulkan-capable devices; final minimum OS/GPU set after device testing | Godot 4's mobile 3D path and real thermal/performance constraints must drive the baseline |
| DCC | **Blender**, exported as glTF 2.0 (`.glb`) | Open tooling, no license cost, good Godot interoperability |
| Animation | Blender for hero/cinematic work; **Mixamo optionally** for prototypes or approved library clips | Fast humanoid blocking without making an external service part of the build pipeline |
| Art style | Scalable, authored PBR with disciplined lighting and optimization | Achievable visual quality without assuming an Unreal-class desktop renderer or a large outsourcing budget |
| World structure | Chapter-based, interconnected spaces | Better narrative pacing and production control than beginning with a seamless open world |
| Source assets | Blender/Krita/Material Maker/Audacity or equivalent free tools | Editable sources remain separate from runtime imports |
| Runtime assets | License-cleared, exported GLB/PNG/Ogg Vorbis/WAV as appropriate | Reproducible imports and smaller, cleaner game builds |
| Testing | Unit tests for logic, scene smoke tests, and real-device performance tests | Fast logic checks do not replace rendering, thermal, input, or save-game validation |
| Web export | **Out of scope** | This is a native 3D production, not a browser game |

### Why Godot 4 is the best fit for these constraints

Godot 4 provides the best balance of cost, control, native deployment, and iteration speed for this project:

- Its MIT license and offline editor avoid mandatory accounts, subscriptions, analytics, or backend services.
- GDScript is sufficient for the majority of gameplay and supports a small-team workflow.
- Godot's scene inheritance and composition work well for characters, encounters, reusable props, UI, and chapter content.
- Custom `Resource` types can hold data definitions without turning every designer-facing value into a hard-coded constant.
- Text scenes and resources produce reviewable diffs; binary caches remain ignored.
- Blender's glTF export provides a documented route for meshes, skeletons, materials, and animation.
- Android and Windows exports come from the same project without requiring a browser runtime.

This is not a claim that Godot automatically produces high-end visuals. Visual quality will come from art direction, authored assets, lighting, animation, sound, optimization, and device testing. Godot also has limits in high-end rendering, very large-world tooling, and some third-party middleware compared with larger commercial engines.

Unreal Engine remains a reasonable alternative for a well-funded team targeting high-end PC visuals, but its heavier mobile/toolchain footprint and broader engine complexity are not justified by the current constraints. Unity is also capable, but it adds external platform/licensing considerations without solving a present project problem. Changing engines after production begins would be expensive; any proposed change requires a measured technical spike and an explicit architecture decision.

## 3. Product and quality targets

The working design is a story-led adventure with exploration, environmental puzzles, dialogue, traversal, and restrained cinematic combat where required by the narrative. It should not begin as an open-world checklist or a combat-only spectacle.

### Initial experience targets

- **Presentation:** Third-person camera, authored environments, expressive character animation, localized subtitles, and cinematic framing.
- **Structure:** Chapter-based progression with manageable, interconnected levels and explicit checkpoints.
- **Session design:** A complete gameplay loop on both platforms, with suspend/resume handling on Android and reliable save/continue behavior.
- **Connectivity:** Fully playable offline after installation. No account, telemetry service, remote configuration, or paid API is required.
- **Input:** Keyboard/mouse and common PC gamepads; touch controls and compatible Android gamepads. Gameplay code must use named input actions rather than device-specific checks.
- **Accessibility:** Remappable controls where supported, scalable subtitles, separate volume buses, camera sensitivity/inversion options, and alternatives to rapid repeated input. Final options are defined during preproduction.
- **Localization readiness:** Narrative text uses stable string keys. Voice, subtitles, fonts, and text expansion must not be hard-wired to one language.

### Provisional performance targets

These are validation targets, not promises. Milestone M1 must confirm them on named development hardware and representative Android devices.

| Target | PC quality profile | Android quality profile |
|---|---|---|
| Frame rate | 60 FPS at 1080p on the agreed mid-range development PC | Stable 30 FPS on the agreed baseline device after sustained play |
| Resolution | Native or quality-scaled 1080p | Dynamic 720p–900p class scaling, validated per device |
| Lighting | Baked/indirect lighting where practical; limited shadowed real-time lights | Fewer shadowed lights, shorter shadow distances, simpler reflection and post-processing |
| Textures | Up to 2K for hero assets; 4K only by exception | Prefer 1K–2K with device-appropriate VRAM compression |
| Effects | Authored particles, decals, and restrained post-processing | Reduced overdraw, particle counts, transparency, and shadow distance |
| Loading | Asynchronous chapter loading with no avoidable main-thread stalls | The same, with memory ceilings checked on device |
| Thermal behavior | No recurring clock-related degradation in the test scene | A 20–30 minute thermal test is a milestone gate, not an optional final check |

Quality settings must change explicit budgets and effects, not gameplay rules, puzzle timing, animation root motion, or save data.

## 4. Architecture

### 4.1 Architectural principles

1. **Composition over deep inheritance.** Build characters and interactive objects from focused scenes and nodes.
2. **Data definitions are separate from runtime state.** Immutable or designer-authored definitions belong in custom Resources; health, quest progress, cooldowns, and inventory state belong to runtime models.
3. **The scene tree owns presentation.** Gameplay rules should not depend on a particular mesh, animation frame, UI widget, or camera shot.
4. **Signals cross local boundaries.** Use direct signals for local communication. A small application-level event mechanism may be introduced for genuinely global events, but an unrestricted global event bus is not a substitute for ownership.
5. **Autoloads are services, not a dumping ground.** Keep only application-lifetime services in `game/autoload/`; level-specific systems stay with the level.
6. **Stable IDs, not node paths, identify persistent content.** Saves and narrative data must not break because a scene was reorganized.
7. **Platform capabilities are adapted at the edge.** Touch UI, haptics, windowing, and save locations must not leak into character or quest logic.
8. **Measure before optimizing.** Add pooling, native code, complex streaming, or custom render features only when captures demonstrate a need.
9. **Offline by default.** No critical system may require a network request.

### 4.2 Runtime composition

The following is a target architecture, not a claim that these scenes already exist:

```text
Boot
├── Application services (small, application-lifetime autoloads)
│   ├── AppState / SceneFlow
│   ├── SaveService
│   ├── SettingsService
│   ├── AudioService
│   └── InputContextService
├── Frontend
│   ├── Title and save-slot flow
│   ├── Settings and accessibility
│   └── Credits and license notices
└── GameSession
    ├── Chapter / Level
    │   ├── Environment and navigation
    │   ├── Player and party presentation
    │   ├── Encounters and NPCs
    │   ├── Interactables and puzzles
    │   └── Checkpoints and streaming boundaries
    ├── Gameplay HUD and subtitles
    ├── Dialogue / cinematic presentation
    └── Pause and session-level UI
```

Expected service responsibilities:

| Service or system | Owns | Must not own |
|---|---|---|
| `AppState` / `SceneFlow` | Boot state, frontend/session transitions, async scene-loading requests | Character stats, quest rules, or individual UI widgets |
| `SaveService` | Versioned save snapshots, atomic writes, backups, migration entry points | Direct knowledge of every node in a level |
| `SettingsService` | Audio, display, input, subtitle, and quality preferences | Story progress or collectible state |
| `AudioService` | Music/ambience transitions and audio-bus control | Narrative decisions or positional one-shot logic for every object |
| `InputContextService` | Gameplay/menu/cinematic input contexts and device-change signals | Raw movement physics or UI layout |
| Character/controller systems | Locomotion, action state, animation requests, interaction probes | Global save policy or chapter selection |
| Narrative/quest systems | Stable objective IDs, prerequisites, consequences, and dialogue state | Cinematic camera implementation or text widget drawing |
| UI systems | Presentation and user intent | Authoritative gameplay or save state |

### 4.3 Scene and script conventions

- Use `snake_case.gd` for scripts, `snake_case.tscn` for scenes, and stable `snake_case` IDs for content.
- Keep reusable scene roots small and give them clear ownership. Avoid absolute node-path coupling across unrelated systems.
- Prefer typed variables, explicit return types, and small public APIs in long-lived GDScript files.
- Use Godot physics ticks for movement and collision decisions. Visual interpolation and camera polish must not change authoritative outcomes.
- Keep animation playback requests separate from action validation: gameplay decides whether an action may start; animation presents that action.
- Pause behavior must be explicit. Menus, dialogue, cinematics, streaming, and gameplay may require different pause policies.
- Use `ResourceLoader` background loading for chapter-scale transitions. Do not introduce a streaming framework before profiling demonstrates the need.
- Put designer tuning in Resources under `game/data/`, with defaults and validation. Do not scatter duplicate magic numbers across scenes.
- Use object pooling only for measured recurring spikes such as high-frequency projectiles or effects.

### 4.4 Narrative, save, and settings data

**Narrative content** should use stable identifiers such as `chapter_01`, `quest_...`, and `DLG_...`. A dialogue or quest definition should reference localization keys and prerequisites, while runtime state records the current node, completed objectives, and consequences. Cinematic timelines may present this state but must not be its only record.

**Save games** belong under Godot's `user://` directory, never `res://`. The first implementation should provide:

- A `schema_version` and content/build version.
- Slot metadata separate from the full snapshot where practical.
- Atomic temporary-file write, flush/close, backup, and replace behavior.
- A previous-known-good backup and graceful handling of corrupt or unsupported data.
- Explicit migration functions and tests using old fixtures.
- Stable chapter, checkpoint, quest, settings-independent gameplay, and collectible IDs.
- No raw node paths, object instance IDs, or engine-generated resource IDs as persistent identity.

**Settings** are stored separately from story saves so resetting graphics or audio cannot erase progress. Android pause, resume, focus loss, and process death must be tested explicitly.

### 4.5 Platform and quality abstraction

The shared project must not fork gameplay by platform. Platform-specific code should be limited to adapters and configuration for:

- Resolution, fullscreen/window mode, and Android surface lifecycle.
- Quality profiles and device-specific validation.
- Touch controls, safe areas, gamepad glyphs, and input prompts.
- Filesystem/save behavior and platform lifecycle notifications.
- Optional haptics and permitted OS integrations.

A quality profile may select texture limits, shadow distance, particle budgets, resolution scaling, reflection quality, and post-processing. It must not alter collision, quest conditions, damage, movement speed, or other authoritative rules.

### 4.6 Testing strategy

- **Unit tests:** Data validation, save migrations, quest prerequisites, inventory/state transitions, and deterministic utility logic.
- **Scene/integration tests:** Boot flow, chapter loading, checkpoint restore, interaction contracts, and menu/gameplay input-context changes.
- **Smoke tests:** Launch, start a new session, reach a checkpoint, save, reload, change settings, and exit cleanly.
- **Device tests:** Touch and gamepad input, suspend/resume, aspect ratios, memory, loading, thermal throttling, and audio focus.
- **Visual checks:** Material response, animation deformation, camera obstruction, subtitle safe areas, and representative quality profiles.
- **Release checks:** Offline behavior, license notices, save upgrades, clean export contents, and absence of secrets or source-only assets.

An open-source Godot test framework may be adopted after a short evaluation. No test framework is installed in this foundation change.

## 5. Repository and folder structure

```text
Ramayan-/
├── .gitattributes              # Text normalization and binary declarations
├── .gitignore                  # Local caches, exports, secrets, and editor files
├── README.md                   # Foundation architecture and production plan
├── project.godot               # Minimal Godot 4 project; no main scene yet
│
├── addons/                     # Evaluated third-party Godot plugins, with licenses
│
├── assets/                     # Runtime-ready, license-cleared exports only
│   ├── animation/              # Shared/retargeted animation libraries
│   ├── art/
│   │   ├── characters/         # Character GLBs, meshes, and related imports
│   │   ├── environments/       # Modular environment kits and chapter meshes
│   │   ├── materials/          # Shared runtime materials
│   │   ├── props/              # Interactive and decorative props
│   │   └── textures/           # Runtime texture sources/exports
│   ├── audio/
│   │   ├── ambience/
│   │   ├── music/
│   │   ├── sfx/
│   │   └── voice/              # Organized by locale when production begins
│   ├── fonts/
│   ├── ui/                     # UI textures, icons, and themes
│   └── vfx/                    # Textures/meshes used by visual effects
│
├── game/                       # Godot-authored runtime content
│   ├── autoload/               # Application-lifetime services only
│   ├── data/                   # Custom Resource scripts and .tres definitions
│   ├── scenes/
│   │   ├── app/                # Boot, frontend, and session roots
│   │   ├── characters/         # Composed player/NPC/enemy scenes
│   │   ├── prefabs/            # Reusable interactive scene compositions
│   │   ├── ui/                 # HUD, menus, dialogue, and subtitles
│   │   └── world/              # Chapters, encounters, and level chunks
│   ├── scripts/
│   │   ├── ai/                 # Perception, decisions, navigation interfaces
│   │   ├── core/               # Shared state, interfaces, and utilities
│   │   ├── gameplay/           # Controllers, interaction, abilities, puzzles
│   │   ├── narrative/          # Dialogue, quests, checkpoints, cinematics
│   │   └── ui/                 # UI presenters and view logic
│   └── shaders/                # Project-authored shaders and shader includes
│
├── source_assets/              # Editable DCC sources; excluded from Godot import
│   ├── .gdignore
│   ├── audio/
│   ├── blender/
│   ├── mixamo/                 # Only where current license permits storage
│   └── textures/
│
├── tests/
│   ├── unit/                   # Pure logic and data/save tests
│   └── integration/            # Scene and system integration tests
│
├── tools/                      # Reviewed local pipeline/validation scripts
├── docs/                       # Future GDD, art bible, ADRs, and asset register
├── builds/                     # Ignored local exports; never a source folder
└── addons/ and other empty directories contain .gitkeep placeholders.
```

`source_assets/.gdignore` prevents Godot from importing editable Blender and source-texture files directly. Runtime scenes must reference exports under `assets/`, not an artist's working file. `builds/.gdignore` keeps local exports outside the resource filesystem.

Empty directories contain `.gitkeep` solely so Git can preserve the initial structure. They are placeholders, not implemented features.

## 6. Asset pipeline

### 6.1 Provenance and licensing gate

Before an asset is committed:

1. Record its source URL or original-author statement, author, license, modifications, and attribution requirements in the project asset register under `docs/`.
2. Prefer original work and CC0 assets. Use CC-BY only when its attribution can be carried into the shipped credits. Avoid unclear, non-commercial, or no-derivatives licenses unless the project owner has explicitly approved the constraint.
3. Keep a copy of applicable license text with third-party add-ons.
4. Do not commit assets of uncertain origin, ripped game content, or files that cannot legally be redistributed in this repository.
5. Do not add paid asset-store dependencies or runtime API calls.
6. Review repository size and hosting quotas before committing large binaries. Do not enable a paid Git LFS/storage plan without explicit approval.

**Mixamo caution:** Mixamo can accelerate humanoid blocking, but it is an external, account- and license-dependent service, not an open asset library. Review Adobe's current terms before use. Do not make builds depend on Mixamo, do not automate private/undocumented APIs, and do not redistribute raw downloaded packs unless the applicable terms permit it. Hero performances and culturally specific gestures should ultimately receive authored Blender animation and human review.

### 6.2 Blender-to-Godot flow

```text
Concept / source references / license record
                ↓
Editable source in source_assets/blender or source_assets/textures
                ↓
Review scale, topology, UVs, materials, pivots, naming, and deformation
                ↓
Export glTF 2.0 binary (.glb) to the matching assets/ directory
                ↓
Godot import using committed .import settings
                ↓
Compose runtime scenes under game/scenes/
                ↓
Validate in a representative level and on Android hardware
```

Blender conventions:

- Use metric units and agree on a character forward axis, up axis, and one-unit scale before exporting the first asset.
- Apply unintended object transforms before export. Character roots belong at ground level between the feet; props use a documented functional pivot.
- Model to a real-world gameplay scale. Collision, camera clearance, doorways, and navigation must agree with that scale.
- Use clean deformation topology around shoulders, elbows, hips, knees, hands, and face. Avoid unnecessary dense subdivision in runtime meshes.
- Use non-overlapping lightmap UVs when baked lighting requires them; keep texel density consistent within an environment kit.
- Use a metallic/roughness PBR workflow. Base color is authored as color/sRGB; normal, roughness, metallic, and occlusion data must use the correct non-color interpretation.
- Keep material counts and transparent surfaces under control, especially on Android.
- Name collision and level-of-detail nodes predictably in the source scene; do not rely on an artist manually recreating them after every export.
- Export only intended runtime objects. Cameras, lights, construction geometry, and high-resolution sculpt helpers stay in the source unless deliberately required.
- Preserve source files and export presets so another artist can reproduce the GLB.

### 6.3 Naming

Use lower-case, stable, descriptive names with type prefixes:

| Prefix | Example | Meaning |
|---|---|---|
| `chr_` | `chr_rama_lod0.glb` | Character |
| `env_` | `env_forest_path_a.glb` | Environment module |
| `prp_` | `prp_oil_lamp_a.glb` | Prop |
| `mat_` | `mat_laterite_wall.tres` | Material |
| `tex_` | `tex_laterite_wall_basecolor.png` | Texture |
| `anm_` | `anm_rama_locomotion.glb` | Animation source/library |
| `vfx_` | `vfx_dust_puff.tscn` | Visual effect |
| `sfx_`, `mus_`, `amb_`, `vo_` | `sfx_footstep_stone_01.wav` | Audio category |
| `ui_` | `ui_icon_interact.svg` | UI asset |

Use suffixes such as `_basecolor`, `_normal`, `_orm`, `_lod0`, `_lod1`, and `_col` where applicable. Never use names such as `final_final2` as production identity.

### 6.4 Import policy

- Commit Godot `.import` files for runtime assets so import settings are reviewable and reproducible.
- Never commit `.godot/`, exported builds, local SDK paths, signing keys, or credentials.
- Keep runtime assets separate from composed Godot scenes. A character GLB is an asset; its controller, collision, camera targets, and interaction nodes form a scene under `game/`.
- Reimport from a clean checkout during milestone validation to catch missing sources or machine-specific settings.
- Do not manually edit generated files in `.godot/`.
- Prefer Ogg Vorbis for music/ambience and suitably short WAV sources for responsive sound effects; validate loop points and loudness in the actual mix.
- Keep source audio at an agreed production sample rate, normally 48 kHz, and avoid repeated lossy re-encoding.

### 6.5 Initial asset budgets

These are starting budgets to validate in M1/M3, not universal limits:

| Asset class | Initial budget | Notes |
|---|---|---|
| Primary hero | Approximately 50k–80k triangles at LOD0; one 2K material set where justified | Includes face/deformation needs; reduce for Android through LOD/content choices, not visible popping at gameplay distance |
| Standard NPC/enemy | Approximately 20k–50k triangles at LOD0 | Crowd counts require a separate, stricter budget |
| Small prop | Hundreds to a few thousand triangles | Combine only when it does not harm culling, interaction, or reuse |
| Environment kit | Modular pieces with consistent pivots/texel density | Use occlusion and visibility culling where beneficial |
| Hero/character textures | Usually 1K–2K on Android; up to 2K on PC | 4K requires a demonstrated close-up need |
| LODs and shadows | Authored/tested LOD chain and simple shadow representation | Validate silhouette, deformation, and transition distances on device |
| Skeletal count | Keep only deformation/gameplay bones needed at runtime | Retargeting must not leave unnecessary helper hierarchies in exports |

## 7. Character and animation workflow

### 7.1 Character production

1. **Narrative and visual brief:** Define the character's role, age, silhouette, costume, region/tradition references, props, and required actions. Obtain qualified cultural/religious review for sacred figures, iconography, clothing, gestures, and portrayal.
2. **Concept and scale blockout:** Approve front/side references and a graybox in the actual gameplay camera before high-resolution work.
3. **Blender base mesh:** Build a clean, appropriately proportioned mesh with production topology, UVs, and a restrained material set.
4. **Skeleton and bind:** Use a documented humanoid joint orientation and naming convention. Keep the runtime hierarchy free of sculpt/control rigs; export a deformation/gameplay skeleton.
5. **Runtime materials:** Author PBR materials, verify color space, and test under both neutral and chapter lighting rather than approving materials in isolation.
6. **Export and import:** Export the base mesh/skeleton as GLB, configure Godot's `BoneMap`/`SkeletonProfileHumanoid` where useful, and verify scale, orientation, materials, and bind pose.
7. **Collision and attachments:** Add gameplay collision, camera targets, interaction sockets, weapon/prop attachments, and VFX anchors in composed Godot scenes, not by destructive mesh edits.
8. **Device review:** Check silhouette, deformation, texture memory, material count, shadows, and LODs on the Android baseline before calling the character production-ready.

### 7.2 Animation production

1. **Create an animation list from gameplay needs:** Idle, start/stop, walk/run, turns, jump/fall/land if required, interaction, hit/react, dialogue idles, and story-specific actions. Do not produce a large library before the controller design is proven.
2. **Block timing first:** Use stepped keys to approve pose, weight, balance, anticipation, contact, and recovery. For combat, gameplay timing and animation presentation must be reviewed together.
3. **Author hero and cinematic shots in Blender:** This is the preferred route for emotionally important performances, culturally specific gestures, multi-character shots, and camera-critical action.
4. **Evaluate Mixamo only as an accelerator:** It may supply temporary locomotion or prototype clips if its current terms are acceptable. Retarget through a documented bone map; correct foot sliding, proportion differences, wrist/finger poses, root motion, and cultural/contextual appropriateness.
5. **Export animation consistently:** Use the same skeleton/rest convention and frame rate within a set. Export clips with explicit names and ranges; avoid baking unnecessary object/camera data into runtime animation files.
6. **Choose root-motion policy per action:** Ordinary locomotion is normally controller-driven/in-place. Lunges, finishers, traversal, and cinematics may use reviewed root motion. Never blend two sources of authority accidentally.
7. **Build an `AnimationTree` deliberately:** Use a small locomotion/action state machine, blend parameters, transitions, and explicit interruption rules. Avoid a graph that allows every state to transition to every other state without design review.
8. **Separate gameplay events from presentation:** Footsteps, sound, particles, and camera impulses may use animation markers. Damage, interaction success, and quest completion require authoritative gameplay validation and must tolerate skipped or interrupted presentation.
9. **Review in context:** Test slopes, acceleration, turning, low frame rate, hit reactions, camera cuts, and recovery. Check fingers, feet, weapon intersections, and facial/eye lines in close-up.
10. **Optimize with evidence:** Remove unnecessary curves/bones, validate compression, and test animation memory and CPU/GPU cost on device. Do not sacrifice a hero silhouette merely to meet an arbitrary file-size target.

No Mixamo account, downloaded character, or external animation service is required to open this foundation project.

## 8. Narrative, cultural, and audio production requirements

- Maintain a source register identifying the edition/translation or regional tradition used for each narrative beat. Record where the team has created original connective material.
- Do not present a regional variation as universal, and do not silently combine incompatible character motivations or events.
- Use qualified reviewers for scripture-sensitive portrayal, Sanskrit/other-language terminology, pronunciation, music, costume, architecture, and religious iconography.
- Keep localization keys and subtitles independent from voice files. Record speaker, line ID, context, emotion, pronunciation notes, and revision in voice scripts.
- Preserve editable audio projects and license/recording permissions. Avoid unlicensed imitation of an actor's voice and avoid external speech APIs in the runtime or required build pipeline.
- Mix for intelligibility first: dialogue, critical gameplay cues, ambience, and music need separate buses and validated loudness. Test on headphones, ordinary PC speakers, and at least one Android device speaker.

## 9. Development milestones and exit gates

Dates should be estimated only after M1 identifies team capacity and the vertical-slice scope. A milestone is complete when its exit criteria are demonstrated, not when files merely exist.

| Milestone | Deliverables | Exit gate |
|---|---|---|
| **M0 — Foundation (this change)** | Godot project shell, folder structure, ignore/line-ending rules, architecture and milestone README | Repository opens as a Godot 4 project on the selected editor; no gameplay or paid dependency is implied |
| **M1 — Research and technical validation** | Short game vision/pillars, narrative source register, art-direction tests, named PC/Android baselines, exact Godot version pin, Blender-to-Godot test, optional Mixamo retarget spike, initial performance captures | One licensed test character and environment render on PC and Android at the provisional budget; import is reproducible; device risks and visual direction are documented |
| **M2 — Core gameplay prototype** | Graybox chapter, third-person movement/camera, interaction contract, one representative puzzle/encounter, input contexts, checkpoint proof, debug metrics | A new tester can complete the graybox loop with keyboard/mouse, PC gamepad, and Android touch; failure/retry works; no final-art dependency |
| **M3 — Vertical slice** | One polished 15–20 minute chapter segment, final-quality representative character/environment, dialogue/subtitles, save/continue, audio mix, scalable PC/Android quality profiles | Stable target frame rate on named devices; complete start-to-checkpoint-to-save/reload loop; visual/narrative review passes; scope and production cost can be estimated |
| **M4 — Chapter production** | Reusable chapter template, validated asset pipeline, quest/cinematic tooling, additional approved content in small increments, automated logic/save tests | Each chapter meets the same performance, accessibility, provenance, and review gates; content-complete date can be forecast from measured throughput |
| **M5 — Alpha / content complete** | All planned chapters and critical path, complete save migrations, final-quality asset tracking, localization and credits pipeline | No placeholder on the critical path; all endings/progression reachable; no known save-loss or progression-blocking defect; content lock begins |
| **M6 — Beta / optimization** | Device/GPU matrix pass, memory/thermal optimization, accessibility completion, input/UI polish, compatibility and soak tests | Release budgets hold on minimum and recommended specs; suspend/resume and offline behavior pass; only release-blocking fixes remain |
| **M7 — Release candidate and launch** | Signed platform builds through approved local/CI process, store/legal metadata, third-party notices, support and rollback plan | Clean-install and upgrade tests pass; licenses/credits are complete; no secrets/source-only assets are packaged; release owner signs off |
| **Post-release** | Crash/defect triage without mandatory telemetry, compatibility fixes, accessibility improvements, approved content work | Fixes are regression-tested and do not silently change save compatibility or narrative canon |

Every milestone should be split into focused branches and pull requests. In particular, a chapter, combat system, dialogue system, save system, or character batch must not be generated and merged as one unreviewed unit.

## 10. Git and review workflow

- `main` is the stable integration branch. Do not push directly to it.
- This Arena session uses `arena/3afbfab4-ramayan`, branched from `main` at commit `5d9fa583f46bac87147a47bde0ec06187fc6a0bf`, as its feature branch. Environment/session policy keeps work on this branch rather than creating another branch.
- Keep the branch focused on the foundation until review. Subsequent systems and content should use separately reviewed feature branches/PRs.
- Use small commits with clear intent, for example `docs: define Godot architecture` or `chore: add Godot project skeleton`.
- Review both text diffs and imported asset behavior. A clean Git diff alone does not validate animation, materials, performance, or licenses.
- Never commit `.godot/`, export output, Android signing material, `.env` files, access tokens, or local SDK configuration.
- Keep generated exports out of Git. Store release artifacts only in an approved release location after the release process is defined.

## 11. Local setup

### Required tools for the next milestone

| Tool | Guidance |
|---|---|
| Git | Current stable version |
| Godot | Standard **Godot 4.x stable**, not the .NET edition for the initial GDScript architecture; pin one exact team version during M1 |
| Blender | A team-agreed current stable/LTS release with glTF 2.0 import/export enabled |
| Optional texture/audio tools | Krita, Material Maker, Audacity, or equivalent tools that can save editable, license-clear sources |
| Optional animation tool | Mixamo only after license review; never a required build dependency |
| Android toolchain | The JDK, Android SDK/NDK components, export templates, and debug-signing setup required by the pinned Godot version's official documentation |

Godot and Blender are not installed in the authoring sandbox used for this foundation change, so the editor and DCC import steps below must be run on a development workstation.

### Clone and open

```bash
git clone https://github.com/Om9592/Ramayan-.git
cd Ramayan-
git switch arena/3afbfab4-ramayan
```

Then:

1. Start the pinned standard Godot 4 editor.
2. Choose **Import/Open** and select this repository's `project.godot`.
3. Allow Godot to generate its local `.godot/` cache. Do not commit that directory.
4. Inspect the project structure and renderer setting. There is intentionally **no main scene yet**, so pressing Run is not a meaningful validation at M0.
5. Confirm the project uses the **Mobile** renderer. Do not silently switch the team to a desktop-only renderer to make a test scene look better.

After the branch is merged, normal development should start from the updated `main` and a new feature branch rather than continuing to treat this foundation branch as a long-lived development line.

### Android setup, when M1 begins

1. Follow the official export instructions for the exact pinned Godot version; do not mix arbitrary SDK/NDK/JDK versions.
2. Install matching Godot export templates.
3. Configure SDK paths locally in the editor, never in committed repository files.
4. Use a development-only debug keystore outside the repository. Release signing material must be stored and backed up through an approved secure process.
5. Enable developer mode/USB debugging on a representative physical device. Emulator results are not sufficient for GPU, thermal, memory, touch-latency, or suspend/resume sign-off.
6. Generate export presets locally. This foundation ignores `export_presets.cfg` so local paths or signing details cannot be committed accidentally; a sanitized release-configuration process will be documented before the first distributable build.

No API keys, accounts, paid services, or environment variables are needed for the current foundation.

## 12. Validation performed and known limits

For this foundation, repository validation consists of:

- Confirming the initial repository contents and branch/base.
- Checking the intended file inventory and directory layout.
- Running Git whitespace/error checks before commit.
- Reviewing that generated caches, builds, secrets, and local export configuration are ignored.

Known limits:

- The Godot editor is unavailable in the authoring sandbox, so an actual project import/open has not been run here.
- No Android or Windows export has been created or tested.
- No Blender/glTF/Mixamo round-trip has been performed.
- No visual quality, performance, gameplay, save, or device-compatibility claim is being made.
- The project/content license has not yet been selected. Do not interpret the engine recommendation as a license grant for future original or third-party game content.

The first M1 task should be to open this project in the pinned Godot release and record any configuration corrections before adding gameplay.

## 13. Immediate next steps

1. Approve Godot 4, the Mobile renderer, GDScript, and the chapter-based scope constraint.
2. Select and pin the exact Godot and Blender versions on a development workstation.
3. Write the concise game vision, narrative source/review policy, and first vertical-slice boundary before producing content.
4. Name the PC and Android baseline devices and capture their OS, GPU, memory, and driver/OS versions.
5. Run one original or CC0 Blender character/environment asset through the documented GLB pipeline; test Mixamo separately only if license review permits.
6. Validate import, materials, animation retargeting, input, and sustained performance before approving full character production.
7. Return with a small M1 plan and reviewable pull requests. Do not generate the complete game in one step.
