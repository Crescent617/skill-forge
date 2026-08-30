---
name: gamedev-router
description: >
  Entry point for game-development requests: detects the engine from project files
  (project.godot → Godot, package.json dep phaser → Phaser) and the task (movement,
  physics, UI, shaders, audio, multiplayer, export, game feel/juice, level design),
  then names the minimal skill(s) to read before acting. Use when the user says
  "make a game", names an engine or genre (platformer, roguelike, RPG, tower-defense,
  puzzle...), or when unsure which gamedev skill applies. Start here for any
  game-building or game-debugging request.
---

# Gamedev Router

Dispatch only — this skill does not re-teach engine APIs. Detect engine → classify
task → read the chosen skill(s) → work from them. Don't re-run routing every turn;
re-route only when the task pivots to a new engine or concern.

## 1. Engine detection (pick at most one)

| Signal | Engine | Skill |
|--------|--------|-------|
| `project.godot` | Godot 4.7 | `godot` |
| `package.json` dependency `phaser` | Phaser 4 | `phaser` |
| none / plain-text mention | adopt the named engine; if none named and choice blocks the answer, ask once — default **Godot** | — |

Engines with **no installed skill** (Unity, Unreal, Bevy, three.js, pygame, Roblox…):
answer from general knowledge and state plainly that no dedicated skill is installed.
Never fabricate a skill name.

## 2. Task → skill

- **Engine API work** (players, enemies, scenes, physics, UI, animation, shaders,
  audio, save data, multiplayer, export): the engine skill's routing table —
  `godot` or `phaser`.
- **Game feel / juice** (screen shake, hit-stop, squash & stretch, "make it punchy"):
  `game-feel` — engine-neutral, pairs with the engine skill's tween/animation topic.
- **Level design** (blockout/whitebox, layout, pacing, critical path, encounters):
  `level-design` — engine-neutral, pairs with tilemap/3D topics.
- **Art/sprite generation**: `imagegen` if available.

## 3. Composition

One engine skill + at most one discipline per subtask. Order: engine fundamentals →
discipline concept → polish. Typical combos:

| Request | Load |
|---------|------|
| "Godot platformer with double jump" | `godot` (2d-movement) + `game-feel` |
| "procedural dungeon roguelike" | `godot` (tilemap + resources) + `level-design` |
| "Phaser game, player collides with coins" | `phaser` (core → arcade-physics) |
| "make hits feel punchy" | `game-feel` (+ engine animation/tween topic) |
| "lay out my level / pacing feels off" | `level-design` |

Announce what you load and why, e.g.: *"Detected Godot (`project.godot`). Loading
`godot` → references/2d-movement.md for the controller, plus `game-feel` for jump
polish."*
