# Retro 2D Space Shooter — Game Specification

## Overview

A vertical-scrolling retro space shooter built with **JavaScript + Phaser.js**.
The background scrolls continuously downward. The player ship moves freely anywhere on screen.
Three fully playable milestones, each building on the last.

**Base asset path:** `Legacy Collection/Legacy Collection/Assets/`
(All asset paths below are relative to that base.)

---

## Tech Stack

| Item | Choice |
|---|---|
| Language | JavaScript (ES6+) |
| Framework | Phaser.js 3.x |
| Renderer | WebGL (Canvas fallback) |
| Resolution | 480 × 640 (portrait) |
| Entry point | `index.html` |

---

## Core Requirements

- Vertical scrolling background with parallax layers
- Player ship moves freely with keyboard (WASD or arrow keys), shoots with Spacebar
- Enemies spawn from the top and move downward
- Collision detection: bullets vs enemies, enemies vs player
- Score counter (top left), lives/health bar (top right)
- Game Over screen with score and restart option
- All assets sourced from the Legacy Collection pixel art pack

---

## Milestone 1 — Core Gameplay (Playable)

**Goal:** A working game loop. Player can move, shoot, and kill enemies. Dying ends the game.

### Features
- [x] Parallax scrolling background (3 layers at different speeds)
- [x] Player ship with idle animation (3 frames)
- [x] Player movement: WASD / Arrow keys (full screen freedom)
- [x] Player shooting: Spacebar fires bullets upward
- [x] Single enemy type (small) — spawns at top, flies straight down
- [x] Bullet vs enemy collision → enemy explodes (5-frame animation)
- [x] Enemy vs player collision → player loses a life (3 lives total)
- [x] HUD: Score (top-left), Lives as icons (top-right)
- [x] Game Over screen with final score + "Press R to Restart"

### Assets Used

#### Background
| File | Role |
|---|---|
| `Environments/space_background_pack/Old Version/layers/parallax-space-backgound.png` | Layer 1 — deep space (slowest) |
| `Environments/space_background_pack/Old Version/layers/parallax-space-stars.png` | Layer 2 — stars (medium) |
| `Environments/space_background_pack/Old Version/layers/parallax-space-far-planets.png` | Layer 3 — distant planets (fast) |

#### Player
| File | Role |
|---|---|
| `Packs/SpaceShipShooter/spritesheets/ship.png` | Player ship (spritesheet) |

#### Bullets
| File | Role |
|---|---|
| `Packs/SpaceShipShooter/spritesheets/laser-bolts.png` | Player bullet (spritesheet) |

#### Enemy
| File | Role |
|---|---|
| `Packs/SpaceShipShooter/spritesheets/enemy-small.png` | Small enemy (spritesheet) |

#### Effects
| File | Role |
|---|---|
| `Packs/SpaceShipShooter/spritesheets/explosion.png` | Explosion (spritesheet) |

---

## Milestone 2 — Variety & Challenge (Playable)

**Goal:** Richer gameplay with multiple enemy types, asteroids, power-ups, and a wave system.

### New Features (on top of M1)
- [ ] **3 enemy types**: small (fast, low HP), medium (slower, 2 HP), large (slow, 3 HP, shoots back)
- [ ] **Enemy bullets**: large enemies fire downward laser bolts
- [ ] **Asteroids**: drifting obstacles that damage player on contact (not destroyed by bullets)
- [ ] **Wave system**: enemies spawn in defined waves (e.g. wave 1 = small only, wave 2 = mixed)
- [ ] **Wave counter** shown briefly on screen between waves
- [ ] **Power-ups**: drop randomly from defeated enemies
  - Shield (blue) — temporary invincibility
  - Rapid fire (yellow) — double fire rate for 5 seconds
  - Extra life (green) — +1 life
  - Spread shot (red) — 3-way bullet spread for 5 seconds
- [ ] **Health bar** replaces lives icons (player now has 100 HP)
- [ ] Score multiplier: consecutive kills without getting hit build a combo multiplier (×1–×4)

### Assets Used (new in M2)

#### Enemies
| File | Role |
|---|---|
| `Packs/SpaceShipShooter/spritesheets/enemy-medium.png` | Medium enemy frame 1 |
| `Packs/SpaceShipShooter/spritesheets/enemy-big.png` | Large enemy frame 1 |

#### Enemy Projectiles
| File | Role |
|---|---|
| `Packs/SpaceShipShooter/spritesheets/laser-bolts.png` | Enemy laser (shared spritesheet) |

#### Asteroids
| File | Role |
|---|---|
| `Packs/SpaceShipShooter/spritesheets/` | Asteroids assets |

#### Power-ups
| File | Role |
|---|---|
| `Packs/SpaceShipShooter/spritesheets/power-up.png` | Power-ups (spritesheet) |

---

## Milestone 3 — Polish & Boss Fight (Playable)

**Goal:** Complete game arc with a main menu, boss fight, high score, and full audio/visual polish.

### New Features (on top of M2)
- [ ] **Main Menu scene**: game title, "Press Enter to Start", animated background
- [ ] **Boss fight**: triggers after wave 5
  - Boss enters from top, moves side to side
  - Phase 1: fires laser bolts in spread patterns
  - Phase 2 (< 50% HP): activates ray attack, cannon fire from sides
  - Boss health bar shown at top of screen
  - Victory screen on boss defeat
- [ ] **Parallax upgrade**: add ring planet and big planet layers to background
- [ ] **Screen shake** on player hit and boss explosions
- [ ] **High score**: top score saved to `localStorage`, displayed on Game Over and Main Menu
- [ ] **Pause**: press P or Escape to pause / resume
- [ ] **Difficulty scaling**: enemy speed and spawn rate increases every 2 waves

### Assets Used (new in M3)

#### Background (additional layers)
| File | Role |
|---|---|
| `Environments/space_background_pack/Old Version/layers/parallax-space-ring-planet.png` | Ring planet layer |
| `Environments/space_background_pack/Old Version/layers/parallax-space-big-planet.png` | Big planet layer |

---

## Project File Structure

```
Shooter-GAME/
├── index.html              # All-in-one game (M1 MVP)
├── SPEC.md
└── Legacy Collection/      # All pixel art assets (unchanged)
```

---

## Milestone Summary

| Milestone | Deliverable | Key Assets |
|---|---|---|
| M1 — Core | Move, shoot, one enemy type, lives, game over | Player, small enemy, explosions, parallax BG |
| M2 — Variety | 3 enemy types, asteroids, power-ups, waves, health bar | Medium/large enemies, laser bolts, asteroids, power-ups |
| M3 — Boss | Main menu, boss fight (2 phases), high score, pause | Boss spritesheets, additional BG layers |
