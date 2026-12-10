# Horology Autoclave

A zero-dependency, single-file HTML5 canvas game about balancing a clockwork sterilization chamber. Built around a brass pocketwatch arena, a miniature watchmaker automaton, an escapement core, pressure valves, adjustable mirrors, sealed instrument trays, and snapping mainsprings.

## Run

Open `index.html` in a current desktop browser. There is no build step, package installation, network request, or external asset.

## Controls

| Input | Action |
| --- | --- |
| Enter | Wind/start; advance after a stage; retry after game over |
| WASD / Arrow keys | Move the automaton |
| E / Space | Toggle a nearby intake/exhaust valve or rotate a nearby mirror by 45° |
| P / Escape | Pause or resume |
| R | Restart the current stage while paused |
| M | Toggle synthesized sound |
| Click / tap | Focus and start; during play, give the automaton a short movement impulse |

## Objective

Keep the pressure needle inside the green band while routing manifold steam through the stage’s mirror alignments to each sealed tray. Intake valves raise pressure; exhaust valves lower it, and ambient cooling bleeds pressure continuously. Trays sterilize only while pressure is safe and their configured mirror route is aligned. Finish all trays before pressure reaches 100% or the three integrity gears are lost.

An over-pressure blowout vents the chamber, clears tray progress, and costs an integrity point. A mainspring collision knocks the player back and grants 1.5 seconds of invulnerability. A completed stage awards a rank and bonus based on remaining integrity, time, and whether a blowout occurred.

## Stages

The five data-driven stages progressively add more trays and mirrors, wider multi-step routing puzzles, automatic pressure relief, and one or two cross-sweeping mainsprings. Each tray’s beam route has a discrete target mirror orientation in 45° increments; switches are shown with etched conduit lines and can be activated from close range.

## Implementation notes

- HTML, CSS, rendering, input, simulation, particles, and Web Audio synthesis live in `index.html`.
- Canvas coordinates are 960 × 640; CSS preserves the 3:2 aspect ratio and fits the available viewport.
- The animation loop uses `requestAnimationFrame`, clamped delta time, and a capped particle pool.
- The renderer creates the case, bezel, Roman numerals, gears, escapement, gauge, trays, valves, switches, mirrors, hazards, overlays, and effects procedurally.
- Level tuning is centralized in the `LEVELS` array.
- Audio is synthesized in-browser after user interaction; mute it with M.

## Phase plan

The implementation follows the supplied 30-phase brief: canvas and game states; pocketwatch rendering; player movement; pressure, valves, trays, mirrors, and hazards; effects and HUD; synthesized sound; five-stage progression; title/tutorial/pause/clear/game-over flows; responsive scaling; and single-file, no-asset delivery. Some of the requested engineering systems are represented as a compact playable prototype rather than separate production-grade subsystems.
