# Florentin Parking Adventure: design

Code: `florentin-parking-adventure/` (not implemented yet).

## Contents

- [Pitch](#pitch)
- [Game loop](#game-loop)
- [The city](#the-city)
- [Driving](#driving)
- [Parking spots](#parking-spots)
- [The duel](#the-duel)
  - [Moves](#moves)
  - [Spot-savers](#spot-savers)
  - [Winning and losing](#winning-and-losing)
- [PS1 look](#ps1-look)
- [Tech plan](#tech-plan)
- [Out of scope for the first version](#out-of-scope-for-the-first-version)

## Pitch

You drive around Florentin, Tel Aviv, at night, hunting for parking. Every curb is full. When a spot finally opens up, there's often someone standing in it, "saving it for a friend". To get the spot you have to win a turn-based verbal duel: plead, reason, insult or honk until they give up, before you lose your nerve. Original game in the style of turn-based monster-battle games; no names, art or music from any existing game.

## Game loop

1. Title screen, then drive.
2. Cruise the streets. A clock counts up; the score is how long it took to park.
3. Find an empty spot and slow down inside it.
   - Nobody there: you park. Win screen with your time.
   - A spot-saver is there: the duel starts.
4. Win the duel: they walk off, you park. Lose: they keep the spot, it counts as taken, keep driving.

## The city

A grid of Florentin-inspired streets with real street names (Florentin, Vital, Abarbanel, Herzl, Elifelet, Levinsky...), not to scale. Blocks of 3 to 5 floor buildings with peeling plaster, shutters, balconies and graffiti. Each game gets a random seed; `?seed=N` in the URL fixes it, for tests and for sharing a run.

## Driving

Arcade handling, top speed about 50 km/h, chase camera. Keys: arrows or WASD, Space to brake. Buildings and parked cars stop you. Scooters and pedestrians are out of scope for the first version.

## Parking spots

Spots line both curbs of every street. Most hold parked cars. About 1 in 8 is empty, and about half of the empty ones have a spot-saver standing in them, sometimes on a plastic chair. Every city has at least one empty spot with nobody in it, so every run can end in a park.

## The duel

Turn-based. You have **Nerve**, they have **Resolve**. Each turn you pick a move, it lowers their Resolve, then they answer and lower your Nerve.

### Moves

| Move | Kind | Idea |
|---|---|---|
| Plead | heart | "My mother is sick, I've been driving for an hour" |
| Reason | head | "Saving spots isn't legal, the inspector is coming" |
| Insult | mouth | Comic insults, PG-13. Strong, but backfires on some savers |
| Honk | horn | Lean on the horn. Loud, cheap, annoys everyone |

Damage = move power × type multiplier (×1.8 weak, ×0.5 resist) × a small random spread. Logic in a pure module so tests can fix the random seed.

### Spot-savers

Each saver has Resolve, a retort strength, a weakness, a resistance and their own lines. First cast:

| Saver | Saving it for | Weak to | Resists |
|---|---|---|---|
| Savta Rivka | her grandson Eliran | Plead | Insult (insulting a grandmother costs you Nerve) |
| Moshe from the garage | a customer's car | Honk | Plead |
| Noam the barista | the band's van | Reason | Honk |
| The startup guy | his Uber Eats order | Insult | Reason |

### Winning and losing

Resolve hits 0: they leave and you park. Nerve hits 0: you drive away and the spot is marked taken. You can also give up at any turn.

## PS1 look

- Render at 320×240 into a small canvas and scale it up with `image-rendering: pixelated`.
- Vertex snapping in the vertex shader (positions rounded to a coarse screen grid) for the PS1 wobble.
- Low-poly meshes, flat shading, low-res canvas textures with nearest filtering and no mipmaps.
- Dark fog and orange street lights. Duel screen: chunky pixel font, two bars, a 2×2 move menu.
- Affine texture warping is optional: nice to have, not needed.

## Tech plan

- Plain ES modules and three.js, loaded through an import map; no bundler. `serve.mjs` serves the folder locally.
- Pure modules for the city, the car and the duel: no three.js or DOM, tested with node:test.
- One Playwright test plays the page in headless Chromium (SwiftShader): load, drive, enter a duel through a test hook, finish it. Close every page at the end of its test.
- Dagger: a `ci` module in `.dagger/modules/ci/` runs `npm test` in the Playwright image and builds the Pages site. Deploy jobs in `ci.yml` after `dagger-check`, push to `main` only.
- Hosted at `yonatan.besser.dev/yoyo-fun/florentin-parking-adventure/`.

## Out of scope for the first version

Traffic, pedestrians, sound, mobile touch controls, a real map of Florentin, saved high scores.
