---
name: phaser
description: >
  Build and debug Phaser 4 games: the Game config, Scene lifecycle
  (init/preload/create/update), the asset loader (this.load), cameras, cross-scene
  communication, and Arcade Physics — bodies, velocity/acceleration/gravity,
  colliders, overlaps, groups, and world bounds. Use when working with Phaser,
  Phaser.Game/Phaser.Scene, this.add, scene transitions, this.physics, setVelocity,
  collider/overlap, onFloor, or writing a platformer/top-down controller in a
  web/JavaScript game.
---

# Phaser 4 — Topic Router

Pick the topic, read only the matching reference, follow its pointers on demand.

| Task / trigger | Read |
|----------------|------|
| Game config, Scene lifecycle, asset loading, cameras, scene transitions/communication | `references/core.md` (deep dive: `references/scene-flow.md`) |
| Movement/collisions: `this.physics`, velocity/gravity, `collider`/`overlap`, groups, world bounds, platformer/top-down controller | `references/arcade-physics.md` (deep dive: `references/bodies-and-collision.md`) |

Most games need both: `core` for structure first, then `arcade-physics` for gameplay
motion. Engine-agnostic concerns: game feel → `game-feel`, level design →
`level-design`, engine choice → `gamedev-router`.
