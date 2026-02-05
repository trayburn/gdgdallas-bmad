---
stepsCompleted:
  - step-01-init
  - step-02-discovery
  - step-03-success
  - step-04-journeys
  - step-05-domain
  - step-06-innovation
  - step-07-project-type
  - step-08-scoping
  - step-09-functional
  - step-10-nonfunctional
  - step-11-polish
  - step-12-complete
inputDocuments:
  - Asteroids_PRD.md
documentCounts:
  briefs: 0
  research: 0
  brainstorming: 0
  projectDocs: 0
  userProvided: 1
workflowType: 'prd'
classification:
  projectType: game
  domain: gaming
  complexity: low-medium
  projectContext: greenfield
---

# Product Requirements Document - asteroids-bmad

**Author:** Tim
**Date:** February 5, 2026

## Executive Summary

Asteroids-bmad is a faithful clone of the classic 1979 Atari arcade game *Asteroids*, built with Python 3.8+ and Pygame 2.x. The player controls a triangular spaceship in a wraparound asteroid field, destroying asteroids and enemy saucers to score points while avoiding collisions. The game progresses through increasingly difficult waves until the player loses all lives.

**Target Platform:** PC (Windows / macOS / Linux)
**Render Style:** White vector-line graphics on black background (classic aesthetic)
**Primary Goal:** Demonstrate the BMAD workflow by producing clean, implementable user stories from a well-structured PRD.

This is a greenfield, single-developer, single-release project. No post-MVP features are planned.

## Success Criteria

### User Success

- Player experiences faithful recreation of classic 1979 Asteroids gameplay loop
- Controls feel responsive and intuitive (WASD + arrow key alternatives)
- Smooth 60 FPS with vector-style rendering on standard PC hardware
- Clear progression through waves with escalating challenge

### Business Success (BMAD Demo)

- PRD produces clean, well-scoped, implementable user stories
- Stories can be picked up and built without ambiguity or back-and-forth
- Architecture is simple enough that each story is independently deliverable
- The full workflow from PRD → stories → working game demonstrates BMAD value

### Technical Success

- Stable 60 FPS with 30+ simultaneous objects
- Python 3.8+ / Pygame 2.x only — no additional dependencies
- Delta-time physics for frame-rate independence
- High score persistence across sessions
- All 14 acceptance criteria from the input PRD pass

### Measurable Outcomes

- Every user story maps to a testable acceptance criterion
- Zero ambiguous requirements in final stories
- Game is playable end-to-end after all stories are implemented

## Product Scope

### MVP (v1.0 — Single Release)

**MVP Approach:** Complete-experience MVP — all features ship together. The game must be fully playable to demonstrate BMAD value.

**Resource Requirements:** Single developer, Python + Pygame knowledge.

**Must-Have Capabilities:**

- Game window, rendering pipeline, game loop
- Ship (controls, thrust, rotation, wrapping)
- Asteroids (3 sizes, spawn, movement, splitting, randomized shapes)
- Bullets (firing, lifespan, max count), collision detection
- Scoring, extra lives, wave progression, difficulty scaling
- Saucers (large and small, AI firing)
- Hyperspace (teleport, risk, cooldown)
- Game states (title, playing, paused, game over)
- HUD (score, high score, lives, wave number)
- High score persistence (JSON)
- Audio/SFX (programmatically generated)
- Visual effects (explosions, thrust flame, respawn blink)

### Post-MVP

Not planned. Out-of-scope items (multiplayer, gamepad, online leaderboards, power-ups, etc.) are explicitly excluded.

### Risk Mitigation

**Technical:** Low risk. Pygame is mature, mechanics are well-documented. Biggest risk is collision edge cases with screen wrapping — mitigate by testing with high asteroid counts early.

**Resource:** Single-developer project. Well-scoped stories ensure any Python developer can pick them up independently.

## User Journeys

### Journey 1: Alex Discovers the Game

**Opening:** Alex, a retro gaming fan, launches the game. A clean black screen with "ASTEROIDS" in bold white text greets them. A few asteroids drift lazily in the background. The high score reads 0.

**Rising Action:** Alex presses Enter. Their ship appears center-screen. They tap W — the ship thrusts forward with a flickering flame. They rotate with A/D, fire with Space. Asteroids shatter into smaller pieces. The bass heartbeat quickens.

**Climax:** Wave 3 — asteroids everywhere, a saucer enters firing aimed shots. Alex weaves through chaos, lands a perfect shot on the small saucer for 1,000 points. Extra life chime plays.

**Resolution:** Alex loses the last life on wave 5. "GAME OVER" — and "NEW HIGH SCORE!" flashes. Score saved. Alex immediately hits Enter to try again.

### Journey 2: Alex Gets Cornered (Edge Case — Hyperspace)

**Opening:** Wave 4, asteroids closing in from all sides. No clear escape route.

**Rising Action:** Alex hits Shift — hyperspace activates with a whoosh. The ship vanishes.

**Climax:** 1-in-6 chance of death. The ship reappears safely on the far side of the screen. Cooldown starts — 2 seconds before hyperspace is available again.

**Resolution:** Alex uses the breathing room to clear nearby asteroids and survive the wave.

### Journey 3: Alex Pauses and Returns

**Opening:** Mid-game, Alex needs to step away. Presses Escape.

**Rising Action:** Dark overlay, "PAUSED" displayed. All movement frozen.

**Climax:** Alex returns, presses Escape again. Game resumes exactly where it was.

**Resolution:** No lost progress, no disorientation. Alex picks up seamlessly.

### Journey Requirements Summary

| Journey | Capabilities Revealed |
|---|---|
| First Launch | Title screen, high score display, background asteroids, game start trigger |
| Core Gameplay | Ship controls, thrust physics, bullets, asteroid splitting, scoring, wave progression, saucer AI, extra lives |
| Death & Respawn | Explosion animation, respawn delay, invincibility blink, safe zone check |
| Hyperspace | Random teleport, destruction chance, cooldown timer, visual/audio effects |
| Saucer Encounter | Saucer spawn timer, horizontal movement, aimed/random fire, saucer bullets |
| Pause & Resume | Pause overlay, freeze all logic, resume on keypress |
| Game Over | Game over screen, high score check, persistence, return to title |

## Game-Specific Requirements

### Project-Type Overview

Classic arcade game clone (Asteroids, 1979) built with Python 3.8+ and Pygame 2.x. Single-player, keyboard-controlled, vector-line aesthetic. No external asset dependencies — all visuals rendered procedurally, all audio generated programmatically during development.

### Technical Architecture Considerations

- **Game loop:** Fixed 60 FPS with delta-time physics. Standard update/draw cycle.
- **Module structure:** One class per game object type. Structure may be reorganized during story implementation if cleaner boundaries emerge.
- **State management:** Simple if/elif state machine (TITLE, PLAYING, PAUSED, GAME_OVER). Sub-states (RESPAWNING, WAVE_TRANSITION) handled as flags within PLAYING.
- **Rendering:** Pure `pygame.draw.polygon()` and `pygame.draw.circle()` with `width=2` outlines. No sprite sheets, no image files. All shapes defined as vertex lists rotated via 2D math.
- **Physics:** Newtonian thrust with drag coefficient (0.98/frame). Circle-circle collision detection. Screen wrapping via modulo arithmetic.
- **Object management:** Python lists with copy-on-iterate for safe removal during update loops.

### Asset Generation Strategy

- **Sound effects:** Generated programmatically using `pygame.mixer.Sound` with synthesized waveforms, or simple WAV files created as part of the development effort. Game must not crash if sound files are missing.
- **Visuals:** 100% procedural — polygon vertices, line segments, explosion debris all computed at runtime.
- **High score persistence:** JSON file, created on first run if absent.

### Implementation Considerations

- **Simplicity first:** Prefer straightforward implementations over clever abstractions. The codebase should be readable and each story independently deliverable.
- **No external dependencies** beyond Python stdlib + Pygame.
- **Graceful degradation:** Missing audio files should not prevent gameplay.

## Functional Requirements

### Ship Control & Movement

- **FR1:** Player can rotate the ship left and right continuously while holding the rotation key
- **FR2:** Player can thrust the ship forward in its facing direction
- **FR3:** Ship retains momentum when thrust is released (Newtonian physics with drag)
- **FR4:** Ship speed is capped at a maximum velocity
- **FR5:** Ship wraps around screen edges seamlessly

### Weapons & Bullets

- **FR6:** Player can fire bullets in the ship's facing direction
- **FR7:** System enforces a maximum number of simultaneous bullets on screen
- **FR8:** Bullets despawn after a fixed lifespan
- **FR9:** Bullets wrap around screen edges

### Asteroids

- **FR10:** System spawns large asteroids at wave start along screen edges, away from the player
- **FR11:** Asteroids move in straight lines at constant speed and wrap around screen edges
- **FR12:** Each asteroid has a unique randomized polygon shape
- **FR13:** Large and medium asteroids split into two smaller asteroids when destroyed
- **FR14:** Small asteroids are destroyed without splitting

### Enemy Saucers

- **FR15:** System spawns saucers periodically from screen edges
- **FR16:** Large saucers fire bullets in random directions
- **FR17:** Small saucers fire bullets aimed toward the player
- **FR18:** Saucers move horizontally with periodic random vertical direction changes
- **FR19:** Only one saucer can be on screen at a time
- **FR20:** System transitions from large to small saucers based on score threshold

### Collision & Combat

- **FR21:** Player bullets destroy asteroids on contact
- **FR22:** Player bullets destroy saucers on contact
- **FR23:** Asteroid collision destroys the player ship and costs a life
- **FR24:** Saucer bullet collision destroys the player ship and costs a life
- **FR25:** Saucer bullets can destroy asteroids (no points awarded)
- **FR26:** Saucers and asteroids destroy each other on contact (no points awarded)

### Hyperspace

- **FR27:** Player can activate hyperspace to teleport to a random screen position
- **FR28:** Hyperspace has a chance of destroying the player ship on re-entry
- **FR29:** Hyperspace has a cooldown period between uses

### Scoring & Progression

- **FR30:** System awards points for destroying asteroids based on size
- **FR31:** System awards points for destroying saucers based on type
- **FR32:** Player earns extra lives at fixed score intervals up to a maximum
- **FR33:** System tracks and displays the current score during gameplay
- **FR34:** System persists the highest score between sessions

### Wave System

- **FR35:** System detects when all asteroids are cleared and triggers the next wave
- **FR36:** Each wave spawns an increasing number of large asteroids (up to a cap)
- **FR37:** Difficulty increases across waves (saucer frequency, asteroid speed)

### Lives & Respawn

- **FR38:** Player starts with a fixed number of lives
- **FR39:** Player ship respawns at center screen after death with temporary invincibility
- **FR40:** System waits for the center area to be clear before respawning the player

### Game States & UI

- **FR41:** Player can start a new game from the title screen
- **FR42:** Player can pause and resume gameplay
- **FR43:** System displays a game over screen with final score when all lives are lost
- **FR44:** System displays HUD with score, high score, lives, and wave number during gameplay
- **FR45:** Title screen displays the game title and persisted high score

### Visual Effects

- **FR46:** Ship displays a thrust flame visual when thrusting
- **FR47:** Destroyed objects display an explosion animation (debris scattering)
- **FR48:** Ship blinks during invincibility period after respawn

### Audio

- **FR49:** System plays sound effects for key game events (firing, explosions, thrust, saucer, extra life, hyperspace)
- **FR50:** System plays a background heartbeat that accelerates as asteroids are cleared
- **FR51:** Game functions normally if audio assets are unavailable

## Non-Functional Requirements

### Performance

- **NFR1:** Game maintains stable 60 FPS with up to 30+ simultaneous game objects (asteroids, bullets, saucers, particles)
- **NFR2:** Input latency is imperceptible — ship rotation and thrust respond within the same frame as key press
- **NFR3:** Collision detection completes within frame budget even at peak object count (wave transitions with many split asteroids)
- **NFR4:** Screen wrapping rendering (drawing objects at both edges) does not cause visible frame drops

### Compatibility

- **NFR5:** Game runs on Windows, macOS, and Linux with Python 3.8+ and Pygame 2.x
- **NFR6:** Game runs in windowed (1280×720) and fullscreen modes without rendering issues

### Reliability

- **NFR7:** Game does not crash if `highscore.json` is missing or corrupted — recreates with defaults
- **NFR8:** Game does not crash if audio subsystem fails to initialize — continues without sound
- **NFR9:** No memory leaks from object creation/destruction over extended play sessions
