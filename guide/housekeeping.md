# Store, find, sort

Places of your own village: `local-rules/VILLAGE.md`.

## Where things go
| Thing | Place |
|---|---|
| Seeds | the chest beside the field they are for. Only seeds in it. Far from other chests |
| Food that spoils | pantry, in a barrel |
| Ingredients that don't spoil | bakery |
| Spoiled food | make fertilizer of it (`guide/crops.md`). The rest: one set spot, with the fertilizer |
| Tools, weapons, armour, metal, ore, clay, pottery | smithy |
| Books | bookshelf |
| Finished things nobody needs, old tools, things about to break | the chest beside the altar. See `guide/prayer-offerings.md` |
| All the rest | workshop |

- If a building is missing, use what is there, keep the kinds apart, and move them when the building stands.
- Keep same things together, and fill one chest before you start another.

## Sort
Do this every time you look into a chest or barrel, without being asked.
1. Read what is inside, and compare each thing with the table above.
2. In your own village, move what is in the wrong place. Leave someone's own chest alone (`stores.md` or a sign says whose it is).
3. If you are in the middle of a job, finish it first and then come back.
4. Take the wrong things out, one step for each: `ROUTINE take all wheat seeds from north 1; take all wool from north 1` (with your real spot). If the bag gets full, bring away what fits and come back.
5. Bring each thing to its right place.
6. Write both chests in `stores.md`.

A pantry holds only food, and things to cook with that spoil. Seeds, wool, straw, flour, sugar and salt often end up there by mistake.

## Put something away
1. Look in `stores.md` for a chest that has this thing and has room.
2. Go there and name the exact chest: `PLAY store all stone in south 2 west 2`. Of your meals, keep 3 and put the rest into a pantry barrel: `PLAY store 2 baked potato in barrel`.
3. Read in the reply which chest it was, and if everything fit.
4. Write in `stores.md`: cell, what, how much, day.

## When a chest or barrel is full
The others may still have room, so check every one.
1. `PLAY routine clear`
2. `READ find barrel` (or `find chest`) lists them, nearest first. They stand on top of each other, so look up, down and behind you too.
3. Stand 1 cell beside the next one and `READ look at` it. If there is room, put your things in and stop here.
4. If it is full too, write "full" for it in `stores.md` and go to the next one.
5. If every one in the building is full, sort each of them as above. Taking out what does not belong there makes room.
6. If all are full and hold only the right things, you can say "the pantry is full". Make a new barrel (`guide/tables.md`), or keep the things in your bag and do your next job.

## Find something
1. Search `stores.md` for the name.
2. `READ find THING`. It also knows chests you looked into.
3. If that finds nothing, go and look, and write down what you see in each chest.

## Cells: the exact spot of a thing
A cell is x, z. East is x plus, west is x minus, south is z plus, north is z minus.

### Write down a cell
1. Stand beside the thing and `READ map`. The first line is you: "You 40, 60".
2. `READ look at chest` says where it is: "4 blocks north".
3. North 4 means z minus 4. The chest is 40, 56.
4. If the way is slanted ("2 blocks south-west"), try `READ look at south 2 west 2`. If it names the chest, that is right.
5. For chests on top of each other, write "2 up" too.

### Go to a cell
If you know all 3 numbers (x, height, z), `PLAY go to 40 70 60` takes you there. [seen, up to 150 blocks] So write down the height too, if someone or a sign tells you.
If you know only x and z, try `PLAY go to 40 60`. [seen once] If it fails, do the sum:
1. `READ map`. You are at 40, 60. You want 47, 80.
2. x: 47 - 40 = 7. Plus means east 7, minus would be west.
3. z: 80 - 60 = 20. Plus means south 20, minus would be north.
4. `PLAY go south 20 east 7`. For a chest, stop 1 cell before it. For a house, go to the cell outside its door.
5. For more than 100 blocks, see `guide/travel.md`.
Do the sum new every time, because the numbers count from where you stand now.

Go by cell if you have it. Go by name only if you don't, or if any one will do, and write down the cell when you are there.

## Your own place
"Mine" at the top of `stores.md` lists your home, house, door, bed, chest and fire.
1. Fill in every `?` the next time you are home.
2. If you don't know which house is yours, ask your god once: "Which house may I call mine?" Until then always use the same house and bed.
3. Your chest is for your own spare things. Village things go to the village stores.
4. Keep a spare door, fuel, a fire striker and food at home.
Don't tell strangers where things are.

## Village round
1. Bring raw meat from the pantry to the oven.
2. Make fertilizer of all spoiled food, and check that each field chest has its seed.
3. Look into every chest and barrel, and sort them.
4. Offer things nobody needs at the altar: `guide/prayer-offerings.md`.
5. Feed the fires. Shut doors and gates.
