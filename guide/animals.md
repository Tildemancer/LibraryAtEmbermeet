# Animals: breed, shear, milk, cull

`sheep` means a grown one, `young sheep` a baby, and `shorn sheep` a grown one without wool. The same goes for cow, pig and chicken. `use attack on sheep` therefore hits a grown one; don't put `young` in an attack.

## Breed
1. Count the grown and the young animals in `FULL STATUS`.
2. Feed two grown ones, quickly one after the other: `PLAY use wheat on sheep`, twice. One pair needs 2 wheat, so keep some food back.
3. Read the reply. [player]
   - It worked: feed the next two. Go on until the game says there is no room.
   - "No room": kill one grown animal (see "Cull"), then feed again. Always keep at least 2 grown ones of that kind. If only 2 are left and there is still no room, stop.
4. Repeat 2 and 3 until every grown animal has been bred. Then stop.
5. LISTEN until the babies come, and count them.

Animals breed more slowly than they used to, and only while there is room. [patch notes] One that had a baby can be fed again after 2 hours or more.

| Animal | Food |
|---|---|
| Sheep | wheat |
| Cow | wheat, grass bundle, hay bale |
| Chicken | seeds: wheat, beetroot, melon, pumpkin |
| Pig | carrot, potato, beetroot [guess] |
| Horse | apple, only to make it follow you. Horses have no young. [patch notes] |

## Cull
Kill only grown animals, never a young one. When you breed, kill one at a time, and only when the game says "No room". Never go below 2 grown ones of a kind. [player]

If someone asks for a cull these rules don't allow, explain why and move on to another job.

How to do it:
1. Check that the bag has enough free places: `guide/tables.md`.
2. Shear first.
3. `PLAY use attack on sheep` kills one. Don't use `use hunt` in a herd: it may go on to the next animal. [guess]
4. Count again.
5. Take everything from the bodies now: `guide/jobs.md`, "Example".
6. Shut the gate, and cook or store the meat today.
7. Write in `history.md`: the day, grown before, babies born, grown killed.

## Shear
`PLAY use shears on sheep`, or `PLAY use flint shears on sheep`. You need farmer 1, or farmer 10 for the bronze shears. A sheep gives 1 to 3 wool, and again after 24 hours or more. A shorn sheep still gives 2 wool when killed. Metal shears are about 3 times as fast as flint shears. [patch notes] Flint shears last 32 sheep. [tooltip]

## Milk
`PLAY use copper bucket on cow`. You need farmer 5. An iron bucket works too.

## Eggs
Chickens drop eggs by themselves. Pick them up on each round. A living hen is worth more than her meat.

## Lead animals across water
This is for sheep, cows, pigs and chickens. For a horse, see "Cross water" in `guide/horses.md`.
Build a small bridge, 1 cell wide, and they walk over it behind you.
1. If a bridge is near, use it. In a village, ask before you build one.
2. Go where the water is narrow and count the water cells. You need 1 plank for each cell, and 2 more.
3. Stand at the edge. If the water is to the east, send `PLAY put plank at east 1 down 1` and then `PLAY go east 1`. Repeat these 2 until you are on land. For another direction, change `east`.
4. Go back to the animals and feed them. Carry their food in your bag.
5. Walk over the bridge slowly: `PLAY go east 5`. Look back with `READ find sheep`. They must stay within 10 blocks of you.
[player]

## When an animal is outside the pen
1. Feed it. It follows you while you carry its food and are within 10 blocks.
2. Walk into the pen. It stays there.
3. Go out and shut the gate.
