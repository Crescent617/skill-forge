---
name: gamedev
description: >
  All-in-one game development: detects the engine (project.godot → Godot 4.7,
  package.json dep phaser → Phaser 4) and routes to the right topic — GDScript,
  scenes/nodes, signals, 2D/3D movement, physics and collisions, tilemaps, UI,
  animation, shaders, resources/save data, audio, multiplayer, export; plus
  engine-neutral game feel (screen shake, hit-stop, squash & stretch, juice) and
  level design (blockout, layout, pacing, critical path, encounters). Use for any
  game-building or game-debugging request: players, enemies, cameras, HUD/menus,
  platformer/roguelike/RPG/tower-defense/puzzle genres, "make a game", "make it
  punchy", or when unsure which gamedev topic applies.
---

# Gamedev — Master Router

Dispatch only: detect engine → classify task → read the listed reference(s) → work
from them. References are loaded on demand; don't re-route every turn, only when the
task pivots to a new engine or concern.

## 1. Engine detection (pick at most one)

| Signal | Engine | Topics |
|--------|--------|--------|
| `project.godot` | Godot 4.7 | `references/godot/` (§2) |
| `package.json` dep `phaser` | Phaser 4 | `references/phaser/` (§3) |
| none / plain-text mention | adopt the named engine; if none and choice blocks the answer, ask once — default **Godot** | — |

Engines with **no bundled reference** (Unity, Unreal, Bevy, three.js, pygame,
Roblox…): answer from general knowledge and state the gap plainly. Never fabricate
a reference name.

## 2. Godot topics → `references/godot/`

| Task / trigger | Read |
|----------------|------|
| GDScript, static typing, lifecycle, `@export`/`@onready`/`@tool`, signals, `await`, 3.x→4.x port | `gdscript.md` |
| Scene/tree structure, reusable scenes, `instantiate()`, "node not found", autoloads | `nodes-scenes.md` |
| Custom signals, `Callable`/`bind`/one-shot connect, node groups, decoupling | `signals-groups.md` |
| 2D player/enemy controller, platformer run/jump, top-down 8-dir, `move_and_slide()` bugs | `2d-movement.md` |
| 3D scene, Camera3D, lights, WorldEnvironment, materials, GridMap | `3d-essentials.md` |
| RigidBody/Area/CharacterBody, collision layers vs masks, overlaps, raycasts | `physics.md` |
| TileMapLayer, TileSet, autotile/terrains, `set_cell` | `tilemap.md` |
| HUD/menus, Control anchors, Containers, Theme, focus nav | `ui-control.md` |
| AnimationPlayer, AnimationTree state machines, `create_tween()` | `animation.md` |
| `.gdshader`, canvas_item/spatial shaders, uniforms, screen texture | `shaders.md` |
| Custom Resources, `.tres` save/load, ResourceLoader | `resources.md` |
| Music/SFX, AudioStreamPlayer, buses, effects, beat sync | `audio.md` |
| ENet, `@rpc`, authority, MultiplayerSpawner/Synchronizer | `multiplayer.md` |
| Export presets, headless/CI builds, web COOP/COEP, dedicated server | `export.md` |

Each topic file may point to a deeper recipe file in the same directory — read it
only when the subtask needs that depth.

## 3. Phaser topics → `references/phaser/`

| Task / trigger | Read |
|----------------|------|
| Game config, Scene lifecycle, loader, cameras, scene transitions | `core.md` (deep: `scene-flow.md`) |
| Movement/collisions: velocity/gravity, `collider`/`overlap`, groups, world bounds | `arcade-physics.md` (deep: `bodies-and-collision.md`) |

## 4. Engine-neutral disciplines

| Task / trigger | Read |
|----------------|------|
| Screen shake, hit-stop, squash & stretch, knockback, "make it punchy/juicy" | `references/game-feel.md` (recipes: `feedback-recipes.md`) |
| Blockout/whitebox, level layout, pacing/flow, gating, critical path, encounters | `references/level-design.md` (deep: `pacing-and-flow.md`) |

## 5. Composition

One engine + at most one discipline per subtask; order: engine fundamentals →
discipline → polish. Typical combos:

| Request | Load |
|---------|------|
| "Godot platformer with double jump" | `godot/2d-movement.md` + `game-feel.md` |
| "procedural dungeon roguelike" | `godot/tilemap.md` + `godot/resources.md` + `level-design.md` |
| "Phaser game, player collects coins" | `phaser/core.md` → `phaser/arcade-physics.md` |
| "make hits feel punchy" | `game-feel.md` (+ engine animation/tween topic) |
| "level pacing feels off" | `level-design.md` |

Announce what you load and why, e.g.: *"Detected Godot (`project.godot`). Loading
`godot/2d-movement.md` for the controller, plus `game-feel.md` for jump polish."*
Art/sprite generation: use the `imagegen` skill if available.
