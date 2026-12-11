# Dinosaur Easter — Build Plan

> **Status:** Implemented in `index.html` and verified in-browser. See
> `README.md` for how to run and tweak it.
>
> **Post-plan revisions:** win target 12; ten egg designs with a smooth,
> rounded egg silhouette; eggs rest on the box for 1 second at near-box size
> before being eaten; the win card waits for that animation; dinosaur base
> chance raised to 35%, with a softened ramp capped at 45% so the 7–12 egg
> stretch stays playable; green cap, long shaggy hair over the ears and behind the
> neck, black pants, grey top with Christmas-light coloured dots, yellow sparkly
> gumboots; box side flaps, light tape
> and address card removed; dinosaurs continuously turn to face and track the
> player; the dinosaur reveal uses an urgent alarm; mobile support with
> tap-to-walk, tap-a-box auto-open and a portrait rotate hint.

A 2D top-down roguelite scavenger/loot game in HTML5 Canvas. A boy hunts for
easter eggs hidden in cardboard boxes scattered across an endless field — but
some boxes hide dinosaurs.

- **Win:** collect `EGGS_TO_WIN` (default 12) eggs.
- **Lose:** get eaten by a dinosaur.
- **Run it:** open `index.html` in any browser. No build step, no dependencies.

Plan finalized: 2026-12-11

---

## Core loop

1. Title card → press SPACE to start.
2. Roam an effectively infinite world (arrow keys / WASD).
3. New cardboard boxes spawn procedurally around you as you explore.
4. Stand near a box → "SPACE" prompt → press SPACE to open it.
5. **Easter egg** → it sits on the box for a second at almost box size, then
   flies to the boy; +1 when eaten (warm screen flash, chomp animation).
6. **Dinosaur** → a countdown ring appears: you have `DINO_GRACE_SECONDS`
   (default 3s) to leave its danger radius. Escape and it stays in place
   forever as a hazard — step back inside and you're eaten instantly.
7. Death → red flash + screen shake + GAME OVER. Egg count resets to 0.
8. 12 eggs → YOU WIN + confetti, once the final eating animation finishes.
9. `R` restarts instantly from anywhere; end screens have Play Again buttons.

Dino odds ramp up as your egg count grows — the world gets deadlier the closer
you get to winning.

## Locked design decisions

| Topic | Decision |
|---|---|
| Win condition | Instant win at `EGGS_TO_WIN` eggs |
| World | Infinite, camera-scrolling; boxes spawn procedurally around the player |
| Dino odds | Ramp with progress: `BASE + eggs × RAMP`, capped |
| Controls | Arrow keys + WASD; SPACE opens boxes |
| Restart | `R` anytime + Play Again buttons on end screens |
| Audio | WebAudio bleeps + title screen ("press SPACE to start") |
| Files | Single `index.html` |

## Architecture

- **Vanilla JS + Canvas 2D.** No dependencies, no build step.
- **Every tweakable number lives in one commented `CONFIG` block at the top
  of the script** — including both requested knobs (`EGGS_TO_WIN`,
  `DINO_GRACE_SECONDS`).
- **World vs screen space:** entities live in world coordinates; the camera
  smoothly tracks the player and all drawing is offset by it. The HUD is
  drawn in screen space so it never slides around.
- **Infinite world:** no walls or bounds. The game keeps `BOX_DENSITY` boxes
  alive in a ring around the player (`SPAWN_RING_MIN`–`SPAWN_RING_MAX`) and
  only ever spawns them off-screen — danger never materializes next to you.
- **The world remembers:** entities persist once spawned (revealed dinos and
  debris are permanent landmarks). Only on-screen entities are drawn/updated,
  so long runs stay fast.
- **Game loop:** `requestAnimationFrame` with clamped delta time
  (tab-switch safe).
- **State machine:** `TITLE → PLAYING → (EATING overlay) → DYING → GAME_OVER /
  WIN`, with a single `resetGame()` that clears and rebuilds everything.
- **Audio:** tiny WebAudio bleeps (chomp, box-pop, danger tick, dinosaur reveal
  alarm, win jingle).
  Browsers block audio until a user gesture, so the title-card keypress doubles
  as the audio unlock. Mute toggle included.

## CONFIG block (top of the file)

```js
const CONFIG = {
  EGGS_TO_WIN:        12,    // eggs needed to win
  DINO_GRACE_SECONDS: 3.0,   // escape time after revealing a dinosaur
  EGG_REST_SECONDS:   1.0,   // egg sits on the box before being eaten
  DINO_CHANCE_BASE:   0.35,  // dino odds at 0 eggs
  DINO_CHANCE_RAMP:   0.02,  // added per egg collected
  DINO_CHANCE_CAP:    0.45,
  BOX_DENSITY:        14,    // boxes kept alive around the player
  SPAWN_RING_MIN:     600,   // never spawns closer than this...
  SPAWN_RING_MAX:     1100,  // ...or farther than this
  PLAYER_SPEED:       220,   // px/second
  INTERACT_RADIUS:    70,    // "press SPACE" range
  DANGER_RADIUS:     95,    // how close a dino can be before it eats you
  EAT_ANIM_SECONDS:   0.6,
  DEATH_ANIM_SECONDS: 1.2,
  VIEW_W:             960,
  VIEW_H:             640,
};
```

## Milestones

Each milestone produces a runnable `index.html` you can test.

### M0 — Runnable skeleton
Canvas, game loop with clamped delta time, CONFIG block, colourful background.
**Run & test:** page renders a colourful world; console is clean.

### M1 — The boy & the camera
Arrow-key + WASD movement (diagonals normalized so they aren't faster),
flat-vector boy (dark hair, cap, purple cast on one arm) facing his direction
of travel, smooth camera follow over a scrolling grid floor. No walls — roam
forever.
**Run & test:** sprint in every direction forever; camera follows smoothly;
diagonal movement is not faster than straight lines.

### M2 — Infinite boxes
Procedural ring-spawning per the architecture rules (never on-screen, min
distance from player); "SPACE" prompt bubble over the single nearest box in
`INTERACT_RADIUS`.
**Run & test:** boxes appear as you explore but never pop in on-screen; the
prompt shows only in range and only on the nearest box.

### M3 — Opening boxes + egg counter
SPACE opens the nearest in-range box (one per keypress — repeat-guarded);
contents pre-rolled at spawn using the ramping dino odds; opened box becomes
flat cardboard debris that persists. Egg → +1 on the top-right HUD
(`eggs / EGGS_TO_WIN`). Dino → temporary red "!" placeholder.
**Run & test:** open boxes, counter climbs; holding SPACE doesn't chain-open;
arrow keys never scroll the page.

### M4 — Eggs, eat animation, win
Ten colourful egg designs (zigzag, dots, waves, swirl, stripes, stars, hearts,
diamonds, confetti, triangles); the big egg rests on the box for a second, then
arcs to the boy, chomp + crumb particles + "+1" popup; soft warm screen flash on
pickup; reaching `EGGS_TO_WIN` → confetti + YOU WIN + Play Again, after the
final eating animation.
**Run & test:** temporarily set `EGGS_TO_WIN: 2` in CONFIG, win, restore to 12 —
proving the knob works.

### M5 — Dinosaurs, grace timer, death
Three flat-vector species with distinct silhouettes: **T-Rex** (big head,
tiny arms), **Velociraptor** (sleek, long tail, sickle claws), **Spinosaurus**
(sail on its back). On reveal: countdown ring over the dino for
`DINO_GRACE_SECONDS`, faint red danger radius. Escape in time → the dino stays
forever as a static hazard; re-entry = instant death. Fail → chomp animation +
red flash + screen shake → GAME OVER.
**Run & test:** stand still → eaten at ~3s with flash + shake; flee → survive;
step back inside → instant death; set `DINO_GRACE_SECONDS: 1.0` → faster
death; spot all three species across runs.

### M6 — State machine & clean restart
Full state machine plus one `resetGame()` that clears boxes, dinos, debris,
particles, flash/shake, timers, egg count, camera position, and input latches.
`R` = instant restart anytime; Play Again buttons on both end screens.
**Run & test:** die → `R` → fresh world at 0 eggs; win → restart → fresh;
hammer `R` mid-shake → zero leftover entities.

### M7 — Title screen + bleeps
"Press SPACE to start" title card (also the WebAudio unlock), chomp / box-pop /
danger tick / dinosaur reveal alarm / win jingle, mute toggle.
**Run & test:** sounds play from the very first run; mute works; the title
card starts the game on SPACE.

### M8 — Polish pass
Walk-cycle bob, box-open pop, dino idle chomp, particle pass, colour tuning,
final CONFIG comments.
**Run & test:** a full run start-to-win and start-to-death feels juicy; every
CONFIG number visibly does something.

### M9 — Mobile support
Tap-to-walk: tapping the ground sets a destination and the boy walks there;
dragging steers in real time. Tapping a box within reach opens it (same path as
SPACE, processed after the dinosaur checks); tapping a distant box walks him
over and auto-opens it. Tap the boy to stop; the restart chip is tappable. The
prompt bubble shows a tap ripple instead of the SPACE keycap on touch devices,
the title adapts its controls line and start label, and portrait phones get a
"rotate for a bigger view" nudge.
**Run & test:** on a phone, tap around the meadow, tap a far box and watch him
walk over and open it, rotate the phone and see the nudge; keyboard play is
unchanged.

## Art direction

- **Style:** flat vector, bold shapes, bright child-friendly palette.
- **Player:** boy with long shaggy dark hair that covers the ears and falls
  behind the neck, a green cap, black pants, a plain grey top dotted with
  Christmas-light colours, sparkly yellow gumboots, and a purple cast on one
  arm; faces his direction of travel, with a hair-only back view when moving up.
- **Eggs (10 variants):** candy-coloured painted patterns — zigzag, dots,
  waves, swirl, stripes, stars, hearts, diamonds, confetti, triangles.
- **Dinosaurs (3 species):** distinct silhouettes so kids can name them on
  sight.
- **Effects:** warm white/yellow pulse when an egg is found; red flash +
  screen shake when a dino eats the player.

## Edge cases (defined behaviour)

- **Two boxes in range** → only the nearest is prompted and opened.
- **Holding SPACE** → one box per physical keypress, no machine-gunning.
- **Tab-switch spike** → delta time is clamped; timers never skip.
- **Restart mid-shake/flash/countdown** → `resetGame()` clears all effects
  and timers.
- **Spawn safety** → boxes never spawn on-screen or within `SPAWN_RING_MIN`
  of the player; danger only ever comes from a box you chose to open.
- **Revealed dinos are permanent** → the world remembers revisits; fleeing and
  returning is consistent.
- **Eating grants no invulnerability** → stepping into a danger radius
  mid-chomp is fatal.
- **Same-frame tie** (5th egg lands exactly as a grace timer expires) → the
  dino wins by check order (death is evaluated before pickup effects).
- **End states lock gameplay input** to restart actions only.

## Defaults assumed (flag before build to change)

- Dino species are cosmetic — same radius and timer for all three.
- Boxes are not solid; you walk over/behind them.
- You can keep moving during the eat animation (it's an overlay, not a freeze).
- Opened egg boxes leave flat cardboard debris; opened dino boxes vanish under
  the dino.
- Nothing persists between sessions — no localStorage, count resets to 0 on
  restart.

## Project layout

```
C:\Users\elliot\repos\personal\dinosaur-easter\
└── index.html      ← the entire game (markup + CSS + JS + CONFIG)
```
