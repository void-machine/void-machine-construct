# The Void Machine · Construct

**An abstract painter in 3D.** Fire glowing pieces into a purple CRT void and build whatever you feel: clean lines, dense noise, careful structures or pure chaos. When you want a collaborator, ask the machine: it can rearrange your work into new forms or bring it to life.

A [Void Machine](https://voidmachine.org) experiment. Free, no score, no account. Built to zone out to with some music on.

> Status: playable prototype. Runs in any modern desktop browser; phone support is partial.

## How it works

- **You paint.** Every shot lands exactly where you aim: on a piece, or floating in empty space. Tap for one, hold to spray.
- **The machine waits until you ask.** It never adds or changes anything on its own.
  - **◈ Void Shift (V)** rearranges your pieces into one of 20 forms (spiral, galaxy, knot, crown…), grouping colours into bands.
  - **▶ Animate (N)** makes the whole piece breathe, sway, ripple or dance. You can keep painting while it moves, and Shift + fire conducts the motion.
- **Everything is undoable.** Z steps back through every shot, erase, shift and splash.

## Your tools

| Row | Pieces |
|---|---|
| **Blocks** | Lattice, Shard, Static, Glass, Smoke, Ring |
| **Connectors** (hubs on rods) | Pulse (chain), Ribbon (squiggle), Thread (zig-zag), Beam (straight), Vine (drapes and grows) |
| **Antimatter** | Particles (floating clouds), Splash (repaint), Void (ink orbs), Warp (bend and twist) |

Pieces that touch fit themselves together: cubes merge, orbs grow stems, ribbons flow into vines.

**Palettes (P):** Neon, Ink, Dusk, Pastel, Mono, Ember, Ocean, Acid. **Glow (G):** high, medium, low. **Music (M):** a deep, low drone.

## Controls

| | Mouse + keyboard | Controller |
|---|---|---|
| Fire / spray | Click / hold (or Space) | RT or A |
| Rotate | Right-drag, WASD, arrows | Left stick |
| Zoom | Scroll, R / F | D-pad up / down |
| Ammo | Q / E, 1–9, 0, tray | LB / RB |
| Rod length | [ ] | |
| Erase | X or tray | |
| Antimatter on / off | B | |
| Undo | Z | Y |
| Void Shift | V | X |
| Animate | N (Shift + fire to conduct) | Back (LT to conduct) |
| Seal (finish) | Enter | Start |
| Controls panel | H | |

## Run it locally

It's a single HTML file with [three.js](https://threejs.org) r160 bundled in `vendor/`, so there's no build step. Browsers won't load the modules from `file://`, so serve the folder:

```bash
npx http-server -p 5291 -c-1
```

Then open http://localhost:5291. `v2.html` is an earlier experiment ("Antimatter") where the chamber pulls a particle stream into its own forms.

## Credits

Made by Void Machine with Claude. three.js is © its authors, MIT licensed (see `vendor/three/LICENSE`).

License for the game code: not chosen yet. All rights reserved until then.
