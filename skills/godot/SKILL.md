---
name: godot
description: >
  Godot 4.7 game development, all topics: GDScript (static typing, lifecycle, @export,
  signals, await), scene tree and node composition (.tscn, instantiate, autoload),
  signals and groups, 2D movement (CharacterBody2D, move_and_slide, platformer/top-down),
  3D scenes (Node3D, Camera3D, lighting, WorldEnvironment, GridMap), physics bodies and
  raycasts (RigidBody, Area, collision layers/masks), TileMapLayer/TileSet/autotiling,
  UI with Control nodes (anchors, Containers, Theme, focus), animation
  (AnimationPlayer/AnimationTree/Tween), shaders (.gdshader, canvas_item/spatial),
  custom Resources (.tres, ResourceLoader), audio (AudioStreamPlayer, buses, effects),
  high-level multiplayer (ENet, @rpc, MultiplayerSpawner/Synchronizer), and exporting
  (presets, headless CLI, web COOP/COEP). Use for any work in a Godot project
  (project.godot), writing or debugging GDScript, or porting Godot 3.x code to 4.x.
---

# Godot 4.7 — Topic Router

One skill for all Godot work. Pick the topic(s) below, read only the matching
`references/<topic>.md`, and follow its pointers to deeper recipe files when needed.
All topics target **Godot 4.7** and call out 3.x → 4.x migrations.

## Routing table

| Task / trigger | Read |
|----------------|------|
| Writing/debugging GDScript, static typing, `_ready`/`_process` lifecycle, `@export`/`@onready`/`@tool`, signals, `await`, porting 3.x script | `references/gdscript.md` |
| Scene/tree structure, reusable scenes, `instantiate()`, "node not found", autoloads | `references/nodes-scenes.md` |
| Custom signals, `Callable`/`bind`/one-shot connect, node groups, `call_group`, decoupling | `references/signals-groups.md` |
| 2D player/enemy controller, platformer run/jump, top-down 8-dir, `move_and_slide()`/`is_on_floor()` bugs | `references/2d-movement.md` |
| 3D scene setup, Camera3D, lights, WorldEnvironment (sky/ambient/tonemap), materials, GridMap | `references/3d-essentials.md` |
| RigidBody/StaticBody/Area/CharacterBody, collision layers vs masks, overlap signals, raycasts | `references/physics.md` |
| TileMapLayer, TileSet, tile collision/navigation/custom data, autotile/terrains, `set_cell` | `references/tilemap.md` |
| HUD/menus, Control anchors/offsets, Containers, Theme, gamepad/keyboard focus | `references/ui-control.md` |
| AnimationPlayer clips, AnimationTree state machines/blend spaces, `create_tween()` | `references/animation.md` |
| `.gdshader`, canvas_item/spatial shaders, uniforms, TIME/UV, screen texture, 3.x shader port | `references/shaders.md` |
| Custom Resource classes (`class_name` + `@export`), `.tres`/`.res` save/load, ResourceLoader | `references/resources.md` |
| Playing music/SFX, AudioStreamPlayer(2D/3D), buses, volume/mute/effects, beat sync | `references/audio.md` |
| ENet server/client, `@rpc`, multiplayer authority, MultiplayerSpawner/Synchronizer | `references/multiplayer.md` |
| Export presets, headless/CI builds, web (COOP/COEP), dedicated-server builds | `references/export.md` |

## Cross-topic notes

- Most gameplay tasks span 2–3 topics (e.g. platformer = `2d-movement` + `physics` +
  `animation`). Load only what the current subtask needs; re-route when the task pivots.
- Engine-agnostic concerns live outside this skill: game feel/juice → `game-feel`;
  level layout/pacing → `level-design`; engine choice → `gamedev-router`.
