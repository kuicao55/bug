# Pixel Ladybug Simulation — Design

**Date:** 2026-04-16
**Status:** Draft

## Goal

A pure black background webpage featuring an autonomous pixel ladybug (24×24) that wanders, rests, and eats food. Users can draw freehand lines (obstacles), erase them, and drop food to attract the bug.

## Architecture

Single HTML file with embedded CSS and JavaScript. Canvas-based rendering with requestAnimationFrame loop. No build tools or dependencies.

## Components

### 1. Bug (Ladybug)
- 24×24 pixel art drawn on canvas
- State machine with states: `IDLE`, `WALK`, `EAT`
- **IDLE** — bug is stationary, timer counts down (1-3s), then transitions to WALK
- **WALK** — bug moves in current direction, checks collision with lines, picks new direction on hit
- **EAT** — bug reached food, plays eating animation (slight scale pulse), food shrinks over 1.5s then disappears

### 2. State Machine Details
```
IDLE → (timer expires) → WALK
WALK → (near food < 100px) → EAT
WALK → (hit line) → WALK (new direction)
WALK → (timer expires) → IDLE
EAT → (food consumed) → IDLE
```

### 3. Lines (Obstacles)
- Freehand curves drawn by dragging pen tool
- Stored as arrays of points (sampled every ~5px during drag)
- Collision: bug checks distance from each line segment to next position; if too close, picks new random direction
- Eraser: removes line points within 20px radius of cursor during drag

### 4. Food
- Small colored dot (6px radius), distinct from background
- Dropped at click position
- Multiple foods can exist simultaneously
- Attraction: when bug is within 100px of any food, it transitions to EAT and moves toward nearest food
- Consumption: food shrinks over 1.5s, then removed

### 5. Tool UI
- Top-left corner, three minimal white buttons: pen, eraser, food
- Pure black background, white text/lines (minimal aesthetic)
- Tool selection: click button to activate that tool
- Active tool highlighted

## Data Flow

1. **User draws line** → mouse drag → points collected → stored in `lines[]` array
2. **User drops food** → click → `foods.push({x, y, size: 6})`
3. **Game loop** (requestAnimationFrame):
   - Update bug state (check timers, transitions)
   - Move bug if WALK state
   - Check food attraction
   - Check line collisions
   - Render: clear canvas → draw lines → draw foods → draw bug

## Rendering

- Canvas fills viewport
- Bug rendered as 24×24 pixel grid (upscaled with `image-rendering: pixelated`)
- Lines rendered as connected points with white stroke
- Foods rendered as small colored circles
- UI overlaid on top-left

## Out of Scope

- Sound effects
- Multiple bugs
- Save/load state
- Mobile touch support
