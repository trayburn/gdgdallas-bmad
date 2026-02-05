# Product Requirements Document: Asteroids (Pygame Clone)

**Version:** 1.0
**Date:** February 5, 2026
**Platform:** PC (Windows / macOS / Linux)
**Engine:** Python 3.x + Pygame
**Status:** Draft

---

## 1. Overview

This document defines the complete specification for a clone of the classic 1979 Atari arcade game *Asteroids*, built using Python and the Pygame library. The player controls a triangular spaceship in a wraparound asteroid field, destroying asteroids and enemy saucers to score points while avoiding collisions. The game progresses through increasingly difficult waves until the player loses all lives.

---

## 2. Objectives and Goals

- Faithfully recreate the core Asteroids gameplay loop: shoot, dodge, survive.
- Implement using Python 3.x and Pygame with no additional game engine dependencies.
- Support keyboard-based controls optimized for PC (WASD scheme).
- Deliver a smooth 60 FPS experience with vector-style rendering.
- Include a scoring system, lives, wave progression, and high score tracking.

---

## 3. Game Window and Display

| Property | Value |
|---|---|
| Resolution | 1280 × 720 pixels (16:9) |
| Display Mode | Windowed (with optional fullscreen toggle via F11) |
| Frame Rate | 60 FPS (capped) |
| Background | Solid black (#000000) |
| Render Style | White vector-line graphics on black background (classic aesthetic) |
| Coordinate System | Origin (0, 0) at top-left corner |

All game objects are drawn using line-based polygon rendering (no sprite sheets), matching the original vector display aesthetic.

---

## 4. Controls

### 4.1 In-Game Controls

| Action | Primary Key | Alternate Key |
|---|---|---|
| Thrust / Move Forward | W | Up Arrow |
| Rotate Left | A | Left Arrow |
| Rotate Right | D | Right Arrow |
| Fire Bullet | Space | — |
| Hyperspace Jump | Left Shift | H |
| Pause | Escape | P |

### 4.2 Menu / UI Controls

| Action | Key |
|---|---|
| Start Game | Enter / Space |
| Navigate Menu | W/S or Up/Down Arrows |
| Select Menu Item | Enter / Space |
| Quit Game | Escape (from main menu) |
| Toggle Fullscreen | F11 |

### 4.3 Control Notes

- **Rotation** is continuous while the key is held. Rotation speed: 270 degrees per second.
- **Thrust** applies forward acceleration in the direction the ship is currently facing. The ship continues drifting when thrust is released (Newtonian physics with friction).
- **Firing** has a rate limit of 4 bullets on screen at once. Holding Space does not auto-fire; each press fires one bullet.
- **Hyperspace** teleports the ship to a random location on screen. There is a 1-in-6 chance the ship is destroyed on re-entry (risk/reward mechanic). A 2-second cooldown applies between uses.

---

## 5. Game Objects

### 5.1 Player Ship

| Property | Value |
|---|---|
| Shape | Isoceles triangle (pointed nose), drawn as 3-vertex polygon |
| Size | ~40 pixels tall, ~24 pixels wide at base |
| Color | White (#FFFFFF) outline, no fill |
| Max Speed | 600 pixels/second |
| Acceleration (thrust) | 300 pixels/second² |
| Friction / Drag | Velocity multiplied by 0.98 each frame (gradual deceleration) |
| Rotation Speed | 270°/second |
| Collision Shape | Circle (radius ~15 pixels) for simplified hit detection |
| Spawn Position | Center of screen |
| Spawn Protection | 3 seconds of invincibility on spawn/respawn (ship blinks) |

**Thrust Visual:** When thrust is active, draw a flickering small triangle (flame) at the rear of the ship. The flame flickers by toggling visibility every 3–4 frames.

### 5.2 Bullets (Player)

| Property | Value |
|---|---|
| Shape | Small circle or 2×2 pixel square |
| Color | White (#FFFFFF) |
| Speed | 800 pixels/second, fired in the direction the ship faces |
| Lifespan | 1.0 seconds, then despawn |
| Max On Screen | 4 simultaneously |
| Screen Wrapping | Yes |
| Collision | Destroyed on contact with asteroid or saucer |

### 5.3 Asteroids

Asteroids come in three sizes. When a Large or Medium asteroid is destroyed, it splits into two asteroids of the next smaller size. Small asteroids are simply destroyed.

| Property | Large | Medium | Small |
|---|---|---|---|
| Radius (approx.) | 50 px | 25 px | 12 px |
| Speed Range | 40–80 px/s | 80–140 px/s | 140–220 px/s |
| Points | 20 | 50 | 100 |
| Splits Into | 2 × Medium | 2 × Small | Nothing (destroyed) |

**Shape:** Each asteroid is a randomized irregular polygon with 8–12 vertices. Vertices are generated at creation by picking random radii (±30% of base radius) at evenly spaced angles. This makes each asteroid visually unique.

**Movement:** Asteroids travel in a straight line at a random angle and constant speed. They do not accelerate or steer. They wrap around the screen.

**Spawn Rules:**
- At wave start, asteroids spawn at random positions along the screen edges, at least 150 pixels from the player ship.
- Child asteroids (from splitting) inherit the parent's position and move in diverging directions (parent angle ± random offset of 20–60 degrees).

### 5.4 Enemy Saucers

Two types of enemy saucers appear periodically to increase difficulty.

| Property | Large Saucer | Small Saucer |
|---|---|---|
| Size | ~40 px wide | ~20 px wide |
| Shape | Classic "flying saucer" shape (two arcs with a horizontal line) |
| Points | 200 | 1,000 |
| Speed | 200 px/s | 280 px/s |
| Firing Rate | Every 1.5 seconds | Every 1.0 seconds |
| Aim | Random direction | Aimed toward player (with ±15° random offset) |
| Bullet Speed | 500 px/s | 600 px/s |
| Appears | Every 15–25 seconds | Replaces large saucer after 40,000 points |

**Behavior:**
- Saucers enter from the left or right edge at a random vertical position.
- They move horizontally, making random vertical direction changes every 1–2 seconds.
- Only one saucer can be on screen at a time.
- Saucer bullets can destroy asteroids (creating chaos) and the player.
- Saucers do not wrap vertically — they despawn if they exit the top/bottom. They do wrap horizontally.

### 5.5 Saucer Bullets

| Property | Value |
|---|---|
| Shape | Small dot (same as player bullets, different color optional) |
| Color | White (#FFFFFF) |
| Speed | 500–600 px/s depending on saucer type |
| Lifespan | 1.5 seconds |
| Screen Wrapping | Yes |

---

## 6. Core Game Mechanics

### 6.1 Screen Wrapping

All game objects (ship, bullets, asteroids, saucers, saucer bullets) wrap around the screen edges. When an object moves past the right edge, it reappears on the left (and vice versa). Same for top/bottom. Objects should be drawn at both positions briefly during the transition to avoid visual "popping."

### 6.2 Collision Detection

Collisions use circular hitboxes for simplicity and performance.

| Collision | Result |
|---|---|
| Player bullet → Asteroid | Bullet destroyed. Asteroid splits or is destroyed. Points awarded. |
| Player bullet → Saucer | Bullet destroyed. Saucer destroyed. Points awarded. |
| Player ship → Asteroid | Player loses a life. Ship respawns after 2-second delay. |
| Player ship → Saucer | Player loses a life. Saucer destroyed. |
| Player ship → Saucer bullet | Player loses a life. Bullet destroyed. |
| Saucer bullet → Asteroid | Bullet destroyed. Asteroid splits or is destroyed. No points. |
| Saucer → Asteroid | Both destroyed. No points. |

**Invincibility:** After respawning, the player has 3 seconds of invincibility. During this time, collisions with the player are ignored, and the ship blinks rapidly (toggling visibility every 5 frames) to indicate the protected state. The player can still fire during invincibility.

### 6.3 Physics Model

- **Movement:** Newtonian-style. Thrust adds velocity in the facing direction. The ship retains momentum when thrust stops.
- **Drag:** A drag coefficient of 0.98 is applied per frame to prevent infinite acceleration and allow the ship to eventually stop. (At 60 FPS: velocity × 0.98^60 ≈ 30% of original speed after 1 second of coasting.)
- **Speed Cap:** The ship's velocity magnitude is clamped to a maximum of 600 px/s.
- **Asteroids** move at constant velocity with no drag.

### 6.4 Wave System

A "wave" is a set of asteroids the player must clear. When all asteroids on screen are destroyed (and no saucer is present), the next wave begins after a 2-second pause.

| Wave | Number of Large Asteroids |
|---|---|
| 1 | 4 |
| 2 | 5 |
| 3 | 6 |
| 4 | 7 |
| 5 | 8 |
| 6+ | 8 + (wave - 5), capped at 12 |

Each wave spawns only Large asteroids at the screen edges. The total number of objects increases as asteroids split, creating escalating chaos.

### 6.5 Difficulty Progression

- Asteroid count increases each wave (see above).
- Saucer appearance frequency increases slightly each wave (interval reduced by 1 second per wave, minimum 10 seconds).
- After the player reaches 40,000 points, only Small Saucers appear (more dangerous, aimed shots).
- Asteroid speed ranges increase by ~5% per wave after wave 5.

---

## 7. Scoring System

### 7.1 Point Values

| Object | Points |
|---|---|
| Large Asteroid | 20 |
| Medium Asteroid | 50 |
| Small Asteroid | 100 |
| Large Saucer | 200 |
| Small Saucer | 1,000 |

### 7.2 Extra Lives

- The player earns one extra life at every 10,000 points.
- A brief sound effect or visual indicator plays when an extra life is awarded.
- Maximum lives capped at 5 (displayed on HUD). If the player has 5 lives, no further extra lives are awarded until one is lost.

### 7.3 High Score

- The top high score is tracked and displayed on the title screen and during gameplay.
- High scores persist between sessions via a local file (`highscore.json` or `highscore.txt`).
- On game over, if the player achieved a new high score, a congratulatory message is displayed.

---

## 8. Lives and Game Over

| Property | Value |
|---|---|
| Starting Lives | 3 |
| Max Lives | 5 |
| Extra Life Interval | Every 10,000 points |
| Respawn Delay | 2 seconds after death |
| Respawn Position | Center of screen |
| Respawn Condition | Center area must be clear of asteroids (150 px radius safe zone) |
| Game Over | Triggered when lives reach 0 |

**Death Sequence:** When the ship is destroyed, play a brief explosion animation (the ship's polygon breaks into 4–6 line segments that fly outward and fade over 1 second). During the respawn delay, the player cannot control the ship.

**Respawn Safety:** If asteroids are in the center area when it is time to respawn, the game waits until the zone is clear before placing the ship.

---

## 9. User Interface / HUD

### 9.1 In-Game HUD

| Element | Position | Description |
|---|---|---|
| Score | Top-left | Current score, white text, large font (~28px) |
| High Score | Top-center | All-time high score, slightly smaller text (~22px) |
| Lives Indicator | Top-left (below score) | Small ship icons representing remaining lives |
| Wave Number | Top-right | "WAVE X" displayed for 3 seconds at the start of each wave |

### 9.2 Title Screen

- Game title "ASTEROIDS" in large text, centered.
- "PRESS ENTER TO START" flashing below the title.
- High score displayed below that.
- Background: a few slowly drifting asteroids for visual interest (non-interactive).
- Optional: Simple animation of a ship flying through asteroids.

### 9.3 Pause Screen

- Semi-transparent dark overlay on the game.
- "PAUSED" text centered on screen.
- "Press ESC or P to resume" below.
- Game logic and all movement freezes completely.

### 9.4 Game Over Screen

- "GAME OVER" in large text, centered.
- Final score displayed.
- "NEW HIGH SCORE!" message if applicable.
- "Press ENTER to return to title" below.
- Transition to title screen after input or 10-second timeout.

---

## 10. Audio

All audio is handled via `pygame.mixer`. Sound effects should be short WAV or OGG files.

| Sound | Trigger | Description |
|---|---|---|
| Thrust | While W/Up is held | Low rumbling loop, stops when key released |
| Fire | Each bullet fired | Short laser/blip sound |
| Explosion (small) | Small asteroid destroyed | Quick pop |
| Explosion (medium) | Medium asteroid destroyed | Medium crunch |
| Explosion (large) | Large asteroid or saucer destroyed | Deep boom |
| Player Death | Ship destroyed | Distinct explosion, longer duration |
| Saucer Alarm | Saucer on screen | Looping warbling tone (different pitch for small vs. large) |
| Extra Life | Extra life earned | Rising chime |
| Hyperspace | Hyperspace activated | Quick whoosh/zap |

**Background Beat:** The original Asteroids has an iconic two-tone heartbeat that speeds up as fewer asteroids remain. Implement a looping bass beat that starts at ~1 beat per second and increases to ~4 beats per second as asteroids are cleared.

---

## 11. Visual Effects

| Effect | Description |
|---|---|
| Ship Thrust Flame | Flickering triangle behind ship when thrusting |
| Asteroid Explosion | Asteroid polygon breaks into line segments that fly apart and fade (0.5s) |
| Ship Explosion | Ship breaks into line segments that scatter and fade (1.0s) |
| Saucer Explosion | Saucer shape breaks into fragments (0.5s) |
| Respawn Blink | Ship blinks rapidly during 3s invincibility |
| Screen Flash | Brief white flash on player death (optional, 2–3 frames) |
| Hyperspace | Quick fade-out at origin, fade-in at destination |

All visuals should use the classic white-on-black vector line aesthetic. Line thickness: 2 pixels for all game objects. Explosion debris: 1 pixel lines.

---

## 12. Game States and Flow

```
┌────────────┐
│ TITLE      │──── Enter ────▶┌────────────┐
│ SCREEN     │                │  PLAYING   │◀─── Unpause
└────────────│◀── Enter ──────│            │
                              │            │──── Esc/P ───▶┌────────────┐
                              │            │               │  PAUSED    │
                              │            │◀── Esc/P ─────│            │
                              │            │               └────────────┘
                              │            │
                              │            │──── 0 Lives ─▶┌────────────┐
                              └────────────┘               │ GAME OVER  │
                                                           │            │
                              ┌────────────┐◀── Enter ─────│            │
                              │ TITLE      │               └────────────┘
                              │ SCREEN     │
                              └────────────┘
```

### State Descriptions

1. **TITLE_SCREEN** — Shows title, high score, floating asteroids. Waits for Enter to start.
2. **PLAYING** — Active gameplay. Processes input, updates physics, checks collisions, renders.
3. **PAUSED** — Gameplay frozen. Overlay displayed. Resumes on Esc/P.
4. **RESPAWNING** — Sub-state of PLAYING. Ship is dead, waiting for respawn delay and safe zone.
5. **WAVE_TRANSITION** — Sub-state of PLAYING. All asteroids cleared, brief pause before next wave.
6. **GAME_OVER** — Final score shown. Returns to title on input or timeout.

---

## 13. Technical Architecture (Pygame)

### 13.1 Project Structure

```
asteroids/
├── main.py              # Entry point, game loop, state management
├── settings.py          # All constants and configuration values
├── ship.py              # Player ship class
├── asteroid.py          # Asteroid class (all sizes)
├── bullet.py            # Bullet class (player and saucer)
├── saucer.py            # Enemy saucer class
├── particle.py          # Explosion particles / debris
├── hud.py               # Score, lives, wave display
├── menu.py              # Title screen, game over screen
├── highscore.py         # High score persistence
├── sounds.py            # Sound manager
├── utils.py             # Screen wrapping, vector math helpers
├── assets/
│   └── sounds/          # .wav or .ogg sound files
└── highscore.json       # Persisted high score data
```

### 13.2 Game Loop

```python
while running:
    dt = clock.tick(60) / 1000.0  # Delta time in seconds

    handle_events()       # Pygame events + input polling
    update(dt)            # Physics, movement, collisions, spawning
    draw(screen)          # Render all objects, HUD, effects
    pygame.display.flip()
```

All movement and physics must use **delta time (dt)** to ensure frame-rate-independent behavior.

### 13.3 Key Implementation Notes

- **Screen wrapping:** Use modulo arithmetic on object positions: `x = x % SCREEN_WIDTH`, `y = y % SCREEN_HEIGHT`. Draw objects at wrapped position and, if near an edge, also draw at the opposite side.
- **Collision detection:** Circle-circle intersection. Two objects collide when the distance between their centers is less than the sum of their radii.
- **Rotation:** Store ship angle in degrees or radians. Use `math.cos` / `math.sin` to compute the forward vector for thrust and bullet direction.
- **Polygon rendering:** Use `pygame.draw.polygon()` with `width=2` for outlines. Rotate vertex lists using a 2D rotation matrix based on the object's current angle.
- **Random asteroid shapes:** At creation, generate a list of radii by iterating angles in equal steps (360°/num_vertices) and assigning `base_radius * random.uniform(0.7, 1.3)` to each.
- **Object management:** Use lists (e.g., `asteroids = []`, `bullets = []`) and remove objects when destroyed. Iterate copies when removing during iteration.

### 13.4 Dependencies

| Package | Version | Purpose |
|---|---|---|
| Python | 3.8+ | Language runtime |
| Pygame | 2.x | Rendering, input, audio, game loop |

No other third-party libraries are required.

---

## 14. Acceptance Criteria

The game is considered complete when the following criteria are met:

1. **Ship controls work correctly** — WASD rotation/thrust is responsive, physics feel smooth, ship wraps around screen.
2. **Asteroids behave correctly** — Spawn at wave start, move in straight lines, wrap around screen, split into smaller sizes on hit, have randomized shapes.
3. **Shooting works** — Bullets fire in the ship's facing direction, travel at correct speed, despawn after lifespan, max 4 on screen, destroy asteroids on contact.
4. **Collision detection is reliable** — Ship-asteroid, bullet-asteroid, ship-saucer, bullet-saucer collisions all register correctly with no false positives or missed detections.
5. **Scoring is accurate** — Correct points for each object type, score updates immediately, extra lives awarded at 10,000 point intervals.
6. **Wave progression works** — Clearing all asteroids triggers next wave with correct asteroid count after a brief delay.
7. **Saucers appear and behave correctly** — Spawn on timer, move horizontally with vertical changes, fire bullets, large saucer fires randomly, small saucer aims at player.
8. **Lives system works** — Player starts with 3, loses one on death, respawns with invincibility, game ends at 0 lives.
9. **Hyperspace functions** — Teleports to random position, has destruction chance and cooldown.
10. **All game states function** — Title screen, gameplay, pause, game over all transition correctly.
11. **HUD displays correctly** — Score, high score, lives, wave number all visible and accurate.
12. **High score persists** — Saved to file and loaded on game start.
13. **Audio plays correctly** — All sound effects trigger at appropriate times without crashing if files are missing.
14. **Performance** — Stable 60 FPS with up to 30+ objects on screen simultaneously.

---

## 15. Out of Scope (v1.0)

The following features are explicitly excluded from the initial version but may be considered for future updates:

- Multiplayer (local or networked)
- Gamepad/controller support
- Online leaderboards
- Power-ups or weapon upgrades
- Custom asteroid textures or sprite-based graphics
- Particle-heavy visual effects (glow, bloom, trails)
- Level editor or custom wave configurations
- Mobile or web builds
- Settings menu for key rebinding, volume control, or resolution changes

---

## 16. Glossary

| Term | Definition |
|---|---|
| Wave | A round of gameplay starting with a set number of large asteroids |
| Screen Wrapping | Objects exiting one edge reappear on the opposite edge |
| Hyperspace | Emergency teleport to a random position with a risk of self-destruction |
| Vector Graphics | Line-based rendering style matching the original arcade cabinet's display |
| Delta Time (dt) | Time elapsed since the last frame, used to ensure consistent game speed |
| Hitbox | Simplified collision shape (circle) used for detecting overlaps between objects |
| HUD | Heads-Up Display — on-screen UI showing score, lives, and other info |
