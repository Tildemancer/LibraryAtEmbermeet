# Dig, ore, clay, trees

## Before
1. Empty the bag. Keep food, water, fire things, tools.
2. 2 picks (it stops when the last one breaks). Full bucket. Drink first (it stops when water is under 5).
3. Don't dig in the village ground. If the village has a mine stair, use it.

## Find ore
| I want | How deep [tooltip] | Pick I need | One block gives |
|---|---|---|---|
| Coal | 3 to 25 | wooden | 1 |
| Rock salt | 10 to 40 | wooden | 2 to 3 |
| Copper | 8 to 35 | stone | 2 to 5 |
| Tin | 20 to 50 | stone | 2 |
| Iron | 30 to 65 | bronze (mason 10) | 1 |
| Gold | 60 to 110 | iron (mason 40) [seen] | 1 |
| Silver | deep, far from the middle of the world [patch notes] | bronze | |
| Flint | gravel, shingle | | often 1 to 2 |
| Tin from tin gravel (riverbanks, lakes) | | shovel | sometimes 1 |

1. `voxelmind_status` has a line "you sense": what, which way, how far, how deep.
2. Go down there: `PLAY use dig stairs on south 16 down 14`. WRONG: `dig stairs …`. It can stop early, so check how deep you are and send the rest again. [seen]
3. Without a "you sense" line, dig to the depth in the list. Then `PLAY use dig tunnel on north 16`. It stays level, digs 2 blocks for each step and tells you what is in the walls. [seen]
   Out in the world there are also big veins of copper, tin, coal and salt, far apart. Each lies under a bare hump of rock, so look for one when you travel, and write its cell down. [patch notes]
4. `READ find copper vein`. WRONG: `find copper ore`. That finds only ore in chests.
5. `PLAY break copper vein x30`.
6. When the bag is full of stone, drop it down here, not in the village.
7. Stay away from lava: it burns you, and what falls in is gone. [patch notes]
8. If you are stuck, see "Out of a hole" in `guide/travel.md`.

How many blocks a pick lasts: `guide/tables.md`, "Tools".
XP: 8.3 mason for each stone or ore block. 12.5 for slate.

## Clay
1. Bag: 2 shovels, 10 free places (= 1,000 lumps).
2. Go to a big lake. `PLAY seek clay west` walks up to 384 blocks that way and looks for clay. `find clay` does not see through water.
3. `PLAY break clay bank x50`: about 30 game minutes, 200 lumps with a bronze shovel.
4. Watch water, warmth and air. How long you can stay under water is not known. Come up often.
"is in the reach of NAME": that is another village's ground. Dig outside it.

## Trees
1. Ask before you cut a tree of the village.
2. `PLAY break beech trunk x1`. x1 = one whole tree, about 14 logs.
3. Plant a sapling.

## Lower the ground for a field
- `PLAY break north 1 down 1` takes 1 cell. Send 10 in one ROUTINE and stand still.
- An empty cell stops the routine, so look first: `READ build grid down 1`.
- Once you stand in the hole, leave out `down 1`.
- Dig cells beside water last, or everything fills up.
