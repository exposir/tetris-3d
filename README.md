# Tetris 3D

[![License: MITNC-1.1](https://img.shields.io/badge/License-MITNC--1.1-red.svg)](https://github.com/the-shop/mitnc/blob/v1.1/LICENSE)

A single-file 3D Tetris built with Three.js. No build step, no dependencies beyond the CDN.

**[Play it →](https://exposir.github.io/tetris-3d/)**

## Features

- **Spectral color drift** — all blocks share an animated HSL spectrum (~45 s/cycle). Each piece freezes its color at the moment it lands, letting the board accumulate a stained-glass history over time.
- **3D rendering** — WebGL via Three.js r128 with ACES filmic tone mapping, dynamic point lights, fog, and a starfield backdrop.
- **Explosion on line clear** — three-tier particle system (medium fragments + fine chips + dust), trauma-based camera shake, and a screen flash.
- **Ghost piece** — semi-transparent preview of where the current piece will land.
- **Hold piece** — press `C` to hold the current piece and swap it back in later.
- **SRS rotation** — standard Super Rotation System with wall kicks `[0, +1, −1, +2, −2]`.
- **Combo multiplier** — consecutive line clears stack a combo bonus.
- **Toast messages** — DOUBLE / TRIPLE / TETRIS!!! pop-ups on multi-line clears.
- **Web Audio sound effects** — synthesized tones for move, rotate, land, clear, level-up, and game over. Lazy-initialized on first click.
- **Level themes** — background and lighting shift through a sapphire → amethyst → ruby → amber progression as you level up.
- **7-bag randomizer** — cycles through all 7 piece types before repeating, preventing piece droughts.
- **Pause** — `P` or `Esc` to pause mid-game.
- **Best score** — persisted in `localStorage`.

## Controls

| Key | Action |
|---|---|
| `← →` | Move |
| `↑` | Rotate clockwise |
| `Z` | Rotate counter-clockwise |
| `↓` | Soft drop |
| `Space` | Hard drop |
| `C` | Hold / swap |
| `P` / `Esc` | Pause / resume |

## Tech

Single HTML file (~800 lines). Three.js loaded from CDN. Runs entirely in the browser — just open `index.html`.
