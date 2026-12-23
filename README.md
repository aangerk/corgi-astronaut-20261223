# Corgi Astronaut Slurping Ramen in Zero Gravity

[![make.fun · u-anhtan7d123-corgi-astronaut-slurping-ramen-in-zero-f73bc4e8](https://make.fun/badge/u-anhtan7d123-corgi-astronaut-slurping-ramen-in-zero-f73bc4e8.svg)](https://make.fun/bounty/u-anhtan7d123-corgi-astronaut-slurping-ramen-in-zero-f73bc4e8?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-corgi-astronaut-slurping-ramen-in-zero-f73bc4e8)
[![rank](https://make.fun/badge/u-anhtan7d123-corgi-astronaut-slurping-ramen-in-zero-f73bc4e8/aangerk/corgi-astronaut-20261223/rank.svg)](https://make.fun/bounty/u-anhtan7d123-corgi-astronaut-slurping-ramen-in-zero-f73bc4e8/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-corgi-astronaut-slurping-ramen-in-zero-f73bc4e8)
[![reward](https://make.fun/badge/u-anhtan7d123-corgi-astronaut-slurping-ramen-in-zero-f73bc4e8/aangerk/corgi-astronaut-20261223/reward.svg)](https://make.fun/bounty/u-anhtan7d123-corgi-astronaut-slurping-ramen-in-zero-f73bc4e8?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-corgi-astronaut-slurping-ramen-in-zero-f73bc4e8)

One square 1024×1024 picture: in zero gravity the noodle does not fall
back into the cup — it drifts up and loops around the corgi's ear like
a halo, and the corgi slurps the other end with its eyes shut in
bliss. A chubby corgi in a tiny astronaut suit, bubble helmet flipped
open, floating beside one huge round porthole with Earth filling it,
chopsticks in paw and the instant ramen cup floating free below.
See the bounty:
https://make.fun/bounty/u-anhtan7d123-corgi-astronaut-slurping-ramen-in-zero-f73bc4e8

![The entry: a cheerful chubby orange-and-white corgi in a tiny white-and-orange astronaut spacesuit with its bubble helmet flipped open floats in zero gravity inside a spacecraft cabin beside a huge round porthole window filled by planet Earth, slurping a long ramen noodle with chopsticks while the noodle loops up around its ear like a halo; the instant ramen cup floats below with a halved egg, a shrimp, green onion rings and broth droplets orbiting it](entry.jpg)

## The picture

- **The physics gag:** the noodle strand refuses to behave. Instead of
  dangling into the cup it rises in a slow spiral and rings the
  corgi's upright ear — lunch has entered orbit, and the corgi could
  not be happier about it.
- **The face is the charm:** eyes squeezed shut, tongue out, full
  slurp. Not posing for the camera — mid-bite and completely gone.
- **Everything else floats too:** the ramen cup hangs in mid-air
  untouched, and a halved soft-boiled egg, a shrimp, two green onion
  rings and golden broth droplets circle it like tiny satellites. The tether
  curls in a loose loop; the short legs paddle at nothing.
- **Earth is not a backdrop dot:** a huge round porthole fills the
  upper-right half, and Earth fills the window — blue oceans,
  swirling cloud, continents, glowing atmosphere rim. The corgi's
  head sits against the planet and the cup floats against its lower
  edge, so the setting is readable at a glance even though the corgi
  overlaps it.

## Why this composition

- **Three big shapes, in order:** corgi, Earth in the porthole, ramen
  cup. At thumbnail size those three read instantly; the noodle halo
  is the second beat that makes it funny rather than merely cute.
- **Warm cabin against deep blue:** amber spacecraft light on orange
  fur and an orange suit, set against the saturated blue of Earth and
  space — the corgi pops forward, the planet glows behind.
- **One action:** slurping a noodle that gravity has given up on.
  Everything else — floating toppings, open helmet, paddling legs —
  is just zero gravity making that one action funnier.

## The program (`main.ts`)

Writes the picture to `/output/entry.png` (or
`$MAKEFUN_OUTPUT_DIR/entry.png` when that variable is set, for local
checks). The picture is embedded in `main.ts` as base64 JPEG data on a
single line, so the program is fully deterministic and self-contained:
Node standard library only (`node:fs`, `node:path`), no network, no
randomness, no clock, no external assets. A self-check verifies the
JPEG markers, the 1024×1024 dimensions and the 1 MiB cap before
writing. `entry.jpg` in this repo is the same picture, included for
preview; the program does not read it.

## Run

```sh
node main.ts   # writes /output/entry.png
```

## Tests

- Output is a whole JPEG, 1024×1024, 249,029 bytes — well inside the
  1 MiB gate.
- Two local runs into separate temporary output directories produce
  byte-identical output (`cmp` clean; sha256 recorded in `STATUS.md`).

## License

MIT — see LICENSE.
