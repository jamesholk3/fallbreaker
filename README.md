# FALLBREAKER

A first-person hi-bit (`480×270`) retro-futuristic orbital mech descent arcade game. Launch from the *Hyperion* starship as **Valkyrie-07**, plunge through outer space and five vivid planetary atmospheres, smash straight through asteroids and planetary chunks with your deployable **Aegis Ram-Shield**, and shred rival drop-troopers on the way down.

## Play Online (GitHub Pages)

Play directly in your browser at:

**https://jamesholk3.github.io/fallbreaker/**

No build step, server, or external dependencies are required—the entire game (pixel art sprite engine, opening cutscene, and Web Audio retro synthesizer) is self-contained in `index.html`.

## Controls

| Action | Mouse | Keyboard |
| --- | --- | --- |
| **Steer / Aim** | Move Mouse | `W` `A` `S` `D` or Arrow Keys |
| **Fire Pulse Rifle** | Left Click (hold) | `Space` (hold) |
| **Raise Aegis Shield (Block & Smash)** | Right Click (hold) | `Shift` (hold) |
| **Skip Cutscene** | Click | `Space` / `Enter` |
| **Pause / Resume** | Toolbar Button | `P` or `Esc` |
| **Toggle Audio** | Toolbar Button | `M` |

## Features

- **Opening Launch Cutscene:** Animated 3-shot intro showing Valkyrie-07 locking her space armor and diving from the starship into first-person gameplay.
- **Deployable Mechanical Aegis Shield:** Blocks incoming plasma fire and smashes straight through asteroids, solid tectonic planet chunks, and rival troopers.
- **Five Planetary Atmospheres:** Deep Orbit, Crimson Exosphere (thermal re-entry flames), Verdant Stratosphere, Voltaic Tempest (lightning storms), and Solar Core Abyss across endless escalating planet sectors.
- **Multi-Variant Enemy Deaths & Gibs:** Four distinct enemy death animations (torso rupture, decapitation, bisection, and shield-crush obliteration) with 3D gib physics and visor splatter.
- **Built-In Retro Synthesizer:** Procedural chiptune soundtrack and sound effects via Web Audio API.

## Run Locally

Open `index.html` directly in any modern browser, or serve the folder locally:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.
