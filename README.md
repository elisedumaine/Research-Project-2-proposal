# A Living Forest — Research Project 2

Elise Dumaine · Dec 2026

The game itself lives in my midterm repo:
[Midterm-a-tool-you-d-actually-use](https://github.com/elisedumaine/Midterm-a-tool-you-d-actually-use)
(`Source/ForestGame/`, `Content/Python/`). The characters are built in Houdini by
[Research-Project-1-proposal](https://github.com/elisedumaine/Research-Project-1-proposal)
(`scripts/build_character_q.py`). What I proposed is in [PROPOSAL.md](PROPOSAL.md).

The forest the World Builder makes became a small survival game on an island:
animals with needs, building, dangerous nights, four forest gods to keep happy,
and a forest that remembers how you treat it. I want it to feel different from
Minecraft: you don't mine the world, you make friends with it.

## How a game goes

1. **Title screen** (Whispering Pines), the camera circling above the forest.
   **CONTINUE** wakes you where you stopped; **JOURNEYS** holds three saved games.
2. **Your character**, one of ten **Wanderers** (see below): silhouette, skin,
   floating hair and its colour, beard, top, bottom and shoes with their colours,
   or **Surprise me**.
3. **Your world**: season, weather, how round the world is, how dangerous the nights are.
4. **Waking up**: you fall asleep at sunset and wake up at dawn on the island.

## What there is to do

- **The island** (`Lvl_EndlessForest`, `AForestEndlessWorld`): about 800 m
  across, made from a seed in 64 m squares around you while you walk. Deep
  forest, autumn wood, meadows, pines, rocky highlands and lake shores blend into
  each other; rivers and brooks run down the valleys, stone footpaths wind
  between the hills. The ground changes colour across the island (greens,
  heather, wildflowers in the meadows; autumn gold stays under the trees).
  **Wonders** hide in it: glowing pools, acid lakes, steaming hot springs.
  All around, across the lake, a ring of **low-poly mountains** with snowy peaks
  closes the horizon (painted and lit by the sun's colour, dark blue at night).
- **The map**: **Tab** opens the map of the island, drawn from the land itself;
  a **mini-map** under the basket shows the land around you, north up, with
  your arrow, the campfires and the shrines you found. Five old **campfires**
  wait around the island: walk up to one and it lights for good, and from the
  map you can travel between lit ones.
- **The four gods of the forest**: Forest, Water, Fire and Air each have a
  gauge, drawn as four soft lights. Each has a **shrine** with a beam of light
  somewhere on the island, and **forest spirits** live around them (they
  replaced the villagers I first planned). Offer them what they love (E). A
  happy god gives a gift: the Forest's spirits give twice as much food, the
  Water heals you slowly, the Fire sends an ember that lights the night around
  you, the Air makes you run faster. An abandoned god brings its
  **catastrophe**: the forest withers, a drought, a great blaze, a tempest with
  gusts that throw you about. A poetic line under the gauges says who is
  waiting and where.
- **Gather, craft, build**: wood, stone, berries, mushrooms, fibres, resin;
  pickable things glimmer so you can tell them from scenery. A workbench,
  tools (branch, spear, axe, torch), camp pieces, a house built piece by piece,
  and blocks on a 1 m grid. Tools sit in the palm and swing with the arm.
  A house with walls and a roof is "home": you can sleep there and the night
  creatures can't reach you.
- **Animals with a life**: deer, bunnies, foxes, boars and beavers get hungry,
  sleep, hide from the rain and are shy. Feed them to win their trust. Tame
  animals **help**: the bunny finds berries, the deer brings wood, the boar digs
  up mushrooms, the beaver gnaws planks, the fox growls when a creature comes.
  A roof or a shelter becomes someone's home, and residents leave gifts at dawn.
- **Nights**: red-eyed creatures hunt you; they never enter firelight. Themed
  nights (fog, **red moon**, silent night, storm), and the real calendar plays
  too (Halloween, the real full moon, Christmas). The night glows: swarms of
  fireflies flashing in waves, glowing moths, animals with a rim of light, and
  luminous mushrooms and flowers that open at dusk.
- **Hunger, light and cooking**: the campfire burns wood, lanterns burn resin;
  out of the light the dark creeps in. K by the fire cooks skewers, grilled
  mushrooms or soup, which feed far more than raw food.
- **Tracks** (V), the **journal** (J), **fireflies and the shop** (U), **seasons**
  that turn every two days, events (lightning, earthquakes, shooting stars) and
  **music** that follows the forest.
- **The sky** (`AForestSky`): time passes, the weather changes by itself, and
  every sunrise and sunset gets its own mood (golden hour, blue hour, many
  colour moods), then a moon, the Milky Way, auroras and stars at night.
- **Journeys** (`ForestSaves`): three save slots, each with its day, hour,
  weather, season, place, camp, animals, gods and campfires. P → SAVE / JOURNEYS.
- **Movement**: a higher jump and a double jump, a lean into turns, and X climbs
  you out of a hollow you can't jump out of.

## The Wanderers (characters)

Ten stylized low-poly characters: five silhouettes (Wanderer, Pear, Pebble,
Twig, Bear) for a woman and a man. They are built in Houdini from Quaternius'
CC0 base characters and outfits by
`Low-Poly-Nature-Kit/scripts/build_character_q.py`: a very low-poly faceted
face, **hands floating a little off the wrists**, and **floating hair** made of
separate beads (locks, pigtails, ponytails, a crest). The silhouettes reshape
the flesh around each bone (a wide pear, a round pebble, a thin twig, big bear
arms). `Content/Python/lowpoly_character_q.py` bakes every piece onto Quinn's
skeleton with its own bone places, so Quinn's animations fit each body.

## Keys

| Key | |
| --- | --- |
| W A S D, mouse, Space | walk, look, jump (twice for a double jump) |
| Shift | run |
| E | pick up, feed, pet, open, offer to a god |
| F | a tame animal stays or follows |
| Q, left click | switch tool, use it |
| B / M | camp pieces / build the house |
| G / T | blocks / craft |
| K / C | cook at the campfire / eat |
| V | read the tracks |
| J, ← → | journal and its pages |
| Tab | map of the island |
| Z | sleep at home |
| X | climb out of a hollow |
| U | shop |
| P | pause, settings, save, journeys |
| H | hide the keys |

For tests and the presentation (console, the ` key): `Forest.Dawn`,
`Forest.NightTheme RedMoon`, `Forest.Season Autumn`, `Forest.Gods`,
`Forest.Save`, `Forest.Journeys`, `Forest.Unstuck`, `Forest.Map`,
`Forest.GoToPlace`, `Forest.WhereAmI`, `Forest.Seed 1234` (another island on the next Play).

## Changes from the proposal

- **No NavMesh**: the World Builder regenerates the terrain at any time, so the
  animals steer by themselves (a line trace one stride ahead, a trace down to
  follow the ground).
- **Procedural animation on top of the kit's clips** for the animals (hop, bob,
  lean, slope, breathing, startle, shiver).
- **Five species instead of three**.
- **A real island instead of the World Builder's level**: first an endless
  world, then (Dec 13) a smaller 800 m island, closer to the first versions,
  with mountains on the horizon. Smaller felt better: less empty walking, more
  to find.
- **Gods and spirits** were not in the proposal: walking felt empty and food
  was hard to find, so the island got four gods with gauges, shrines and
  spirits instead of human villages.
- **The characters were redone twice**: rigid boxes (Research Project 1), soft
  silhouettes (v2), then the Wanderers (v3), because I wanted something
  stylized, not realistic, with one strange detail (the floating hands and hair).

## What is tested and what isn't yet

Checked in Play (Nov 27 – Dec 13): the title and creative pages, the nights,
cooking, tracks, the journal, animals moving in, the red moon, the island
streaming around the player, the special places and their chests, the gods'
lights and shrines, saving and continuing a journey, the ten Wanderers from
every side (whole, nothing see-through), the ground colours, the mini-map, the
mountains by day and by night, and a tool held in the hand. Not checked yet: a
packaged build, every catastrophe one by one, and the animal sounds were not
listened to. Known issues: a journey saved on the big island of before starts
again at the camp; the faces are a bit pale.

