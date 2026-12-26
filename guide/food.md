# Food: where to get it

You need about 310 food in one game day: 4 roast fish, or 4 breads. Start looking when food is under 60, and have the next source ready before this one is empty.

## The list
Go from top to bottom. When a line fails, take the next one at once.
| # | Source | Winter | You need | Do | Fills | When it fails |
|---|---|---|---|---|---|---|
| 1 | Your bag | yes | | `PLAY use NAME` | | empty: 2 |
| 2 | Pantry of your own village | yes | | `PLAY go to pantry`, `READ look at barrel`, `PLAY take NAME`. Look into every barrel, because `held … when you looked in, 21 h ago` is only your old memory | | all empty: 3. Look again after 6 hours, because people fill it |
| 3 | Fallen apples under an apple tree | yes, a few [seen] | | `READ find fallen apple`, then `PLAY break fallen apple` | 40 raw | none in sight: 4 |
| 4 | Ripe fields of your own village | no | sickle for wheat | `PLAY break ripe carrot x5 replant` | carrot 7, potato 10, baked 23 | nothing is ripe: 5 |
| 5 | Fish | yes, where the water is open | fishing rod | see "Fishing" | raw 30, roast 70 | `no fish left`: other water, or 6 |
| 6 | People | yes | | `PLAY say Could you spare one meal? I'll work for it. What can I do?` | | nobody has one: 7 |
| 7 | Wild plants: berries, wild carrot, wild potato, wild beet | wild carrot, potato and beet: yes [player]. Berries: not known | | `READ find food`, then `PLAY break wild carrot`. Berries only from a `ripe` bush | 3 plants of 7 to 10, berries 20 | none in sight: 8 |
| 8 | Grown sheep or chickens that are in no pen | yes | nothing; a weapon is faster | `PLAY use hunt on sheep`: kills it and takes the meat. In a herd you want to keep: `PLAY use attack on sheep`, then `PLAY take all sheep meat`. Roast it | roast sheep 47, 1 to 2 from each | none: 9 |
| 9 | Roots under turf, outside the village | yes | nothing; a shovel is faster | `PLAY break turf x10`, again and again | raw 20. 2 roots roasted: 99 | see "Roots" |

- `READ find food` shows what is in sight, and barrels you looked into. If you are in a house, go out first.
- Animals in a pen belong to the village, so ask first. All animals but sheep, chickens and horses strike back: `guide/creatures.md`.
- Your god can help too: `PLAY pray I'm hungry and the village has no food left.` Go on with the list meanwhile.

## Fishing
1. You need a fishing rod. Borrow one, or make one from 2 thread and 3 sticks at a chopping block or workbench. It needs no level.
2. Go when your warmth is 90 or more. See "A trip in the cold" in `guide/cold.md`.
3. Stand beside the water and send `PLAY use fishing rod on water`, then LISTEN. One fish takes about 20 game minutes.
4. After each catch, send it again, until it says `no fish left`.
5. `there are no fish left in this water`: each water has its own fish, and only 1 comes back every 8 game hours. The reply says when, but only roughly, and other people fish there too.
   - Don't wait there. Go to another water, or take the next line of the list.
   - Write the cell of this water and the time in `stores.md`. It helps to know 2 or 3 waters.
6. `the water within reach is frozen`, or `there is no water or sea water with fish`: go to another place.
7. When your warmth is down to 60, go back to the fire.

## Roots
This is the last way. It is slow, but it needs no tool.
1. About 1 turf in 50 has a root. [seen in `READ find food`] By hand that is about 1 game hour for one root. [worked out]
2. One raw root hardly pays for the work. Collect 2, then `PLAY use make roasted roots` at a fire (cook 1). That fills 99.
3. Watch your warmth outside.

How to cook and eat it: `guide/body.md`, "Eat". More for later: sow and harvest (`guide/crops.md`). Put what you don't carry into a pantry barrel.
