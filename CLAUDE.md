# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Blox is a Tetris-like puzzle game implementation built with TypeScript and p5.js for rendering. The game uses Parcel as its bundler.

## Development Commands

```bash
# Install dependencies
yarn

# Run development server (opens browser automatically)
yarn dev

# Build for production
yarn build

# Start server on specific port
PORT=3000 yarn start
```

## Architecture

### Core Components

The game follows a sketch-based architecture using p5.js with three main modules:

**main.ts** - Entry point and game loop
- Initializes p5 sketch with `setup()` and `draw()` lifecycle
- Manages current block, next block, and stocked block state
- Handles keyboard input (arrow keys, X/Z for rotation, R for reset, A for stock)
- Updates game state via frame-based checks (MOVE_KEY_CHECK_FRAME, ROTATION_KEY_CHECK_FRAME)
- Manages block transitions when current block is fixed

**board.ts** - Board class manages game state
- `field`: 1D array representing the 2D grid (width × height cells, default 10×20)
- `setBlock()`: Validates and places blocks, triggers grace period for placement
- `fixBlock()`: Commits current block to field array
- `checkBlock()`: Collision detection against field boundaries and fixed blocks
- `checkLine()`: Detects and removes completed lines, shifts field down
- `fallBlock()`: Instantly drops block to landing point
- Grace period system: Blocks have FIX_BLOCK_FRAME_DELAY (10 frames) to be repositioned before fixing
- Speed scaling: `block.speed = deletedLineCount / 20 + 0.5`
- Rendering methods: Handles background, fixed blocks, current block, next block preview, stocked block, and landing point preview

**block.ts** - Block class and tetromino definitions
- Seven block types: O, I, T, L, J, S, Z (standard tetrominos)
- `shape`: 8-element array representing 4×2 grid with color indices
- `getRoatatedLocation()`: Transforms block coordinates based on rotation (0-3)
- `update()`: Auto-drops block based on speed and frame count
- Color system: Indices 1-7 for solid colors, +8 for translucent (landing preview)

### Key Data Structures

- **Field representation**: 1D array indexed as `field[y * width + x]`
- **Block shapes**: Array of 8 numbers mapping to a 4×2 grid (4 columns × 2 rows)
- **Rotation**: Integer 0-3, applied via coordinate transformation in `getRoatatedLocation()`
- **Location**: `{x, y}` coordinates where blocks spawn at `BLOCK_GENERATE_LOCATION = {x: 3, y: -1}`

### Game Flow

1. Block spawned at top (y: -1) and falls automatically based on speed
2. Player can move (left/right/down) and rotate (X/Z keys) if `checkBlock()` validates
3. When block can't move down, grace period starts (10 frames)
4. After grace period, block is fixed to field via `fixBlock()`
5. `checkLine()` detects completed lines and removes them
6. Next block becomes current, new next block generated
7. Speed increases as lines are deleted

### Control System

Dual input system supporting both keyboard and touch:
- Keyboard: Arrow keys (move), X/Z (rotate), R (reset), A (stock/hold)
- Touch: HTML buttons in index.html trigger same movement functions
- Frame-based key checking prevents input spam
