# Reference tables: drops, room, containers, food, tools

Only lists. Find your table, read one line, close the file. Tables: what a body carries, free places needed, stack sizes, room in bags, chests and barrels, food, tools.

## What a body carries [experience]
| Animal | Always | Sometimes | Bodies |
|---|---|---|---|
| Sheep (shorn too) | 1-2 sheep meat (avg 1.5), 2 wool, 1 hide, 1 tallow | 1 bone (4 in 10), Sheep Hoof (NED) [player] | 92 |
| Cow | 1-3 cow meat (avg 1.7), 1-3 thick hide (avg 2.2), 1 tallow | 1 bone (6 in 10) | 20 |
| Pig | 1-2 pig meat, 1-2 hide, 1 tallow | 1 bone | 5 |
| Boar, old boar | 2-3 pig meat, 1-2 thick hide, 1-2 tallow, 1-2 boar tusk | | 19 |
| Wolf, lone wolf | 1 wolf meat, 1 wolf pelt | | 38 |
| Lynx | 1 lynx meat, 1 lynx pelt | | 3 |
| Bear | 3 bear meat, 3 bear hide, 2-3 tallow, 2 bone | | 2 |
| Satyr, satyr guard | 1-2 thick hide, 1 bone | 1-2 copper ore | 34 |
| Satyr chief | 2-3 thick hide, 2 bone, 2-3 copper ore, 1 etched horn | | 7 |
| Chicken | feathers and chicken meat [player]; how many isn't noted yet: write it down | | 0 |

- Status names what is left on each body: "The body of a cow lies … with 2 cow meat, 1 thick hide on it". Trust that over this table.
- `take all X` empties X from one body: `jobs.md`, "Example". With no body in sight, `take` pulls from a nearby chest instead.

## Free places needed, empty-handed (worst case)
| Bodies | Sheep | Cows |
|---|---|---|
| up to 6 | 5 | 4 |
| 10 | 5 | 5 |
| 16 | 6 | 6 |
| 25 | 7 | 8 |

## Stack sizes [tooltip]
- **20**: all food, raw and cooked; eggs, milk, torches.
- **100**: seeds, sticks, plank, stone, limestone, earth, sand, shingle, clay lump, grass bundle.
- **50**: nearly everything else: log, wool, hides, tallow, bone, ore, ingots, leather, thread, wheat, flax, straw, flour, fertilizer, spoiled food, flint, coal, brick.
- **10**: chests, barrels, pots, beds, campfires, ovens, tables, chairs and other furniture. A sign and a fire striker stack to 50. [player] The player tested this.
- **1**: tools, weapons, clothes, buckets, books, notes. One place each.
- One line in the bag list can fill several places: potato 122 is 7 places.
- Fresh and turning food, or items by different makers, may not share a stack. [guess]

## Room [tooltip]
Your bag showed 42 places with a heavy pack (18). Packs: linen sack, leather satchel 12; wool, fur pack 14; heavy or boiled pack 18.
Containers: see "Storage blocks" below. Notice board 20, bookshelf 8, campfire 2.

## Storage blocks: what they hold and how long food keeps [tooltip]
| Block | Stacks | Food keeps | Level | Made from | Made at |
|---|---|---|---|---|---|
| Bound chest | 45 | as usual | carpenter 19 | 8 cherry board, 16 copper nails, 1 twine; whetstone in the bag | workbench |
| Large chest | 36 | as usual | carpenter 9 | 6 willow board, 2 leather strap, 1 twine | workbench |
| Chest | 27 | as usual | carpenter 3 | 8 plank | workbench or chopping block |
| Large barrel | 20 | 4 times as long | carpenter 14 | 6 maple board, 8 copper nails, 1 pitch, 1 twine | workbench |
| Barrel | 16 | 3 times | carpenter 4 | 6 plank, 2 wooden slab | workbench or chopping block |
| Sealed amphora | 16 | 5 times | mason 18 | 12 thrown clay, 2 quicklime, 1 leather | clay oven |
| Glazed amphora | 14 | 3 times | mason 14 | 9 thrown clay, 2 glass, 1 quicklime | clay oven |
| Amphora | 12 | 3 times | mason 10 | 9 thrown clay | clay oven |
| Salt crock | 11 | 4 times | mason 16 | 3 thrown clay, 1 quicklime, 1 leather, 2 salt, 1 sand | clay oven |
| Glazed pot | 10 | 4 times | mason 12 | 3 thrown clay, 1 quicklime, 1 glass | clay oven |
| Storage pot | 9 | 3 times | mason 1 | 6 clay lump | pit kiln or clay oven |
| Glass jar | 8 | **6 times** | mason 19 | 4 glass, 1 copper ingot, 1 leather, 1 salt | clay oven |

- The longer keeping works **only while the block stands in a pantry**. Elsewhere food spoils as usual.
- "Food counts for new villagers only inside a finished village pantry." [seen by the player]
- For goods that don't spoil, chests: most room for the least work. For food, barrels first: cheap, and 3 times as long. Glass jars and sealed amphoras for what has to last the winter. [worked out]
- A flower pot stores nothing: it holds a flower.

## Food [tooltip]
| Food | Fills | Group | Keeps |
|---|---|---|---|
| Carrot / beetroot / potato | 7 / 8 / 10 | vegetable | 128 h |
| Baked potato | 23 | vegetable | 8 days |
| Apple | 40 | fruit | 128 h |
| Raw sheep / cow / pig meat | 20 / 40 / 40 | protein | 16 h |
| Roast sheep / cow / pig meat | 47 / 94 / 94 | protein | 40 h |
| Salted meat | 88 | protein | 10 days |
| Bread | 94 | grain | 8 days |
| Vegetable or beetroot soup | 82 | vegetable | 8 days |
| Pumpkin pie | 100 | vegetable, grain, protein | 64 h |
| Meat pie | 100 | grain, protein | 2 days |
| Hearty stew | 100 | vegetable, grain, protein | 2 days |
| Cheese | 100 | protein | 320 h |
| Roots | 20 | vegetable | 4 days |
| Raw salmon | 30 | | |
| Roast salmon, roast cod | 70 | | |

- One bread filled 100. [seen] Better-made food may fill more. [guess]
- A burning fire or a closed room adds a quarter: a potato filled 13, not 10. [seen]
- **Cook before storing**: roasting takes 2 minutes, and roast meat lasts 2.5 times as long as raw.
- Roasting: `use make roast sheep meat` at a burning campfire, or standing inside the bakery (needs fuel). It draws raw meat from the bag or a barrel in reach. [seen]
- Raw chicken: 3 in 10 that you get Hunger for 12 minutes. [tooltip] Raw sheep can make you ill too. [experience] Never eat green potatoes or spoiled food. Milk cures hunger sickness and poison.
- For trips: cheese, salted meat, bread. For daily variety: roast, bread, any vegetable, an apple.

## Tools [tooltip]
| | Speed (hand = 1) | Uses | Needs |
|---|---|---|---|
| Wooden | 2.5 | 40 | |
| Stone | 4 | 80 | |
| Copper | 5 | 170 | |
| Bronze | 5.5 | 220 | trade level 10 |
| Iron | 8.5 | 400 (shovel, hoe, sickle 470) | trade level 40 |

A "good" tool is faster: a good iron pick has 9.35, not 8.5, and the same 400 uses. [seen] How much a better make adds is not the same for all things. [guess]

Every level: `skill-levels.md`. Trade: pick = mason, axe = carpenter, shovel, hoe, sickle and shears = farmer. Trees need an axe, stone and ore a pick, wheat and flax a sickle (flint sickle: 24 uses). Flint shears last 32 uses.
Copper bucket 14 sips, iron bucket 20, waterskin 8, clay jug 4.
