# Fields

Your village's fields are in `local-rules/VILLAGE.md`. Sow each plant only in its own field.

## By season
- Spring: go round the fields at least once a game day. Harvest every ripe plant and sow every empty field in the same visit.
- Autumn: harvest all that is ripe before the first frost. Fertilize the rest, food first. Keep seed and fertilizer for spring.
- Winter: crops don't grow while the air is below 0 degrees, even in a closed, heated room or underground in a mine. Fertilizer is refused: "nothing grows here: the air is below 0 degrees". [seen] So make fertilizer from spoiled food and bones, and save it for spring.

## Harvest and sow
1. Take seed, free places in the bag, and a sickle for wheat and flax.
2. Go to the field and check that water is near. See "Water".
3. `PLAY break ripe wheat x5 replant` cuts 5 plants and sows them again. Put in your own number. Always write `ripe`, because an unripe plant gives nothing and is gone.
   Beetroot refuses `replant`. Leave that word out, and sow again: `PLAY use sow beetroot seeds on west 1 down 1 to west 3 down 1`. [seen]
   Or `PLAY use harvest`, without a target. It walks to the ripe plants around you, cuts them and sows them again, leaves the unripe ones, and takes fallen apples and tall grass too. Keep the seed in your bag. It reaches 8 blocks each way, as a square, from where you stand when you send it. [seen with potatoes on level ground; other crops, and how far up and down, are not tried]
4. Look for empty field cells with `READ look grid`, and sow them: `PLAY use sow wheat seeds on west 1 down 1 to west 3 down 1`.
   WRONG: `use wheat seeds on …`. That means feeding an animal.
5. Keep seed for the whole field. Eat or give away the rest.

## New field
1. Take a hoe. A stone hoe is 1 fiber, 2 flint and 2 stick at a chopping block.
2. Stand beside the place. The ground is one cell down: `PLAY use till ground on west 1 down 1`. For a whole area: `PLAY use till ground on west 1 down 1 to west 5 down 1`.
3. Sow it.

## Water
Water makes fields wet up to 4 cells to each side, on the same level or one lower. Dry fields take twice as long. Where no water is near, rain or a bucket helps.

## Fertilizer
1. Make it with `PLAY use make fertilizer` (farmer 3). 1 spoiled food makes 1, and 1 bone makes 3.
2. Use it on the plant, not on the field: `PLAY use fertilizer on growing wheat`, or `PLAY use fertilizer on west 1 up 1`.
3. Look after each dose: `READ look west 1 up 1`. Stop when the plant is ripe. Two doses are usually enough.

## Pumpkin and melon
The fruit lies in its own cell beside the plant. Break the fruit, not the plant: `break ripe pumpkin seeds` or `break ripe melon seeds` kills the plant.
1. `READ look`, and find the cell of the fruit.
2. If the fruit is 2 blocks north of you, `PLAY break north 2`. Name the cell, not "pumpkin".
- 1 pumpkin makes 4 seeds, and 1 melon slice makes 1.
- Melons are hardly useful.

## Apples
- Whenever you see a "fallen apple", pick it up: `PLAY break fallen apple`.
- The tree drops 1 apple a day until 2 lie there. When you pick them up, more come. The tree's own blocks are "apple trunk" and "apple leaves": leave them.

## Sugar cane
`PLAY break sugar cane x6 replant`. Leave the lowest block. It grows beside water.

## List
| Plant | Ripe after (wet field) | Farmer level to sow | One plant gives | Tool |
|---|---|---|---|---|
| Wheat | 1 day | 0 | 3 wheat, 1 to 2 seeds, 2 straw | sickle |
| Carrot | 16 h | 0 | 3 carrot, 1 to 4 seeds | |
| Potato | 1 day | 0 | 3 potato, 1 to 4 seeds. A green potato is poison | |
| Beetroot | 16 h | 2 | 3 beetroot, 1 to 4 seeds | |
| Flax | 1 day | 2 | 1 to 2 flax, 1 to 2 seeds | sickle |
| Pumpkin | 32 h | 7 | the fruit | |
| Melon | 32 h | 9 | the fruit | |
| Berry bush | about 8 h | 11 | berries | |
| Sugar cane | | 15 | 1 for each block | |

How long a plant still needs: `READ look at growing carrot`.

First seeds: wheat from ripe tall grass (about 3 in 10) [seen]: `READ find tall grass`, `PLAY break tall grass x5`. Wild carrot, potato, beet and flax give seeds and food.
