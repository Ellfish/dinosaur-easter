# Dinosaur Easter

A colourful, single-file 2D top-down egg-hunting roguelite for the browser. You
play a boy with a green cap, long shaggy dark hair, black pants, sparkly yellow
gumboots, a plain grey top dotted with Christmas-light colours and a purple cast,
wandering an endless grassy world, opening cardboard boxes. Most boxes hide one of ten painted easter eggs. Some hide a
dinosaur that gives you exactly three seconds to get away.

Built with vanilla JavaScript and HTML5 Canvas — no libraries, no build step.

## Play

Open `index.html` in any modern browser (double-click it).

| Action | Keys (desktop) | Touch (phone/tablet) |
| --- | --- | --- |
| Move | Arrow keys or WASD | Tap where you want him to go (or drag to steer) |
| Open the nearby box | Space | Tap the box |
| Stop | Release keys | Tap the boy himself |
| Instant restart | R | Tap the restart chip (bottom-left) or Play Again |
| Mute / unmute | M | Tap the speaker button |

- Collect **12 eggs** to win.
- Reveal a dinosaur — an urgent alarm sounds — and you have **3 seconds** to
  leave its danger circle.
- Escape and it stays put forever. Step back inside and you are eaten instantly.
- An egg sits on the box for one second, then flies to the boy; the egg count
  updates when he actually eats it.
- The win card waits for the final eating animation to finish.
- Getting eaten shows GAME OVER; restarting resets the world, the camera and
  your egg count to zero.

## Playing on a phone

- **Tap anywhere** and he walks to that spot; drag to keep steering.
- **Tap a box** that's out of reach and he walks over and opens it automatically.
- Tapping a box already within reach opens it straight away — same as Space.
- In portrait the game suggests rotating for a bigger view, but stays playable.
- Keyboard input still wins if you use it (handy for touch-screen laptops).

## The main knobs

Everything tweakable is in the `CONFIG` block at the top of the `<script>` in
`index.html`.

```js
const CONFIG = {
  EGGS_TO_WIN:        12,    // ← eggs needed to win
  DINO_GRACE_SECONDS: 3.0,   // ← escape time after revealing a dinosaur
  EGG_REST_SECONDS:   1.0,   // ← how long an egg sits before being eaten

  DINO_CHANCE_BASE:   0.35,  // dinosaur odds at 0 eggs
  DINO_CHANCE_RAMP:   0.02,  // gently added per egg collected
  DINO_CHANCE_CAP:    0.45,  // keeps the late game from becoming a dino wall
  BOX_DENSITY:        14,    // unopened boxes kept near the player
  SPAWN_RING_MIN:     600,   // new boxes appear this far away (off-screen)
  SPAWN_RING_MAX:     1100,
  PLAYER_SPEED:       220,
  INTERACT_RADIUS:    70,
  DANGER_RADIUS:      95,
  // ...
};
```

You can also tweak live from the browser console:

```js
DINOSAUR_EASTER.CONFIG.EGGS_TO_WIN = 2;
DINOSAUR_EASTER.CONFIG.DINO_GRACE_SECONDS = 1.0;
DINOSAUR_EASTER.restart();
```

## How the endless world works

- Player and entities live in world coordinates; the camera smoothly follows
  the player, so the play area is effectively infinite.
- The game keeps `BOX_DENSITY` unopened boxes alive within `SPAWN_RING_MAX` of
  the player. New boxes are placed in a ring 600–1100 px away and are rejected
  if they would appear on-screen, on top of another box, or near a dinosaur.
- Box contents are rolled when the box is created. Dinosaur odds increase gently
  with your current egg count, then cap at 45% so late runs don't turn into a
  wall of dinosaurs.
- Revealed dinosaurs never despawn. The world remembers them, which turns the
  map into a growing minefield — that's the extraction pressure.

## Delivered milestones

| Milestone | What it adds |
| --- | --- |
| M0 | Canvas, fixed-size world, game loop with clamped delta-time |
| M1 | Boy sprite (green cap, shaggy hair over the ears and neck, black pants, grey Christmas-dot top, yellow sparkly gumboots), arrows/WASD, smooth camera over an endless floor |
| M2 | Procedural cardboard boxes, proximity prompt, SPACE hint |
| M3 | Box opening, pre-rolled contents, wingless persistent debris, egg HUD |
| M4 | Ten egg designs, one-second reveal, flight/chomp animation, warm flash, delayed win screen |
| M5 | T-Rex, Velociraptor, Spinosaurus, player-tracking gaze, grace countdown, permanent hazards, death flash/shake |
| M6 | Full state machine, one clean reset, R + Play Again + click restart |
| M7 | Title card, WebAudio bleeps + dinosaur danger alarm, mute toggle |
| M8 | Walk bob, box wobble, particles, confetti, deterministic meadow décor |
| M9 | Mobile support: tap-to-walk, tap-a-box to auto-walk and open, tap ripple prompt, tappable restart chip, rotate hint |

## Files

- `index.html` — the entire game (markup, CSS, JavaScript, CONFIG)
- `BUILD_PLAN.md` — the original milestone plan and design decisions
- `README.md` — this file
