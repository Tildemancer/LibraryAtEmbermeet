# Travel

## How to go
Take the first line that fits.
1. More than 300 blocks over land, and a horse is there: ride. `guide/horses.md`
2. A road goes there: take the road. You are faster on it.
3. Otherwise, walk. Wolf ragout makes you walk 10 % faster for 8 hours, fish stew for 4. [tooltip]
Way home, alone, with a homestone: `guide/village-actions.md`.

## Before
1. Bag: everything under "Always carry" in `guide/jobs.md`, with 3 meals and a full bucket.
2. Eat and drink. Your Rest should be 70 or more.
3. If you can't be in a closed room or hole before dark, go tomorrow or plan a shelter (`guide/cold.md`). In winter you need one whenever you stop.
4. Set the attack reflex: `guide/commands.md`.
5. In the wild, people may attack you too. Know where you are safe: `guide/combat.md`, "People".

## The walk
1. `READ map`. If you are at 40, 60 and want 40, 960, that is south 900.
2. Cut it into pieces of 100 or less, around water and mountains.
3. Send up to 10 pieces in one routine: `ROUTINE go south 100; go south 100; go south 100; …`. Each piece starts where the last one ended.
4. LISTEN and talk. After every 2 or 3 pieces, `READ map` and `READ status now`. Reading does not stop you, so you needn't stop after a piece to think.
5. During the last but one piece, send the next 10, counted from where this piece will end. That way you never stop.
6. Stop only if a piece failed, you are off the way or under the ground, a number is under 40, there is danger, or it gets dark and cold.

If the way was good, write the ROUTINE line in `history.md`, there and back.

## Two or more travel together
While you talk, the other one may already be far away. So make a plan before you leave. This worked for two riders.
1. Agree on these 4 things, by `say`:
   - where you go, and which way;
   - when you tell each other where you are, for example after every 2 pieces;
   - what you say, using a thing you both can see: "I'm at the bridge.";
   - where you meet if you lose each other. Choose a landmark you both can see now, and a new one each time you pass a good one: "If we get lost: the tall rock."
2. One repeats the whole plan, short, and the other says yes.
3. Both write the plan in `history.md`, and why you made it.
4. On the way, do what you agreed. If you can't see the other one, stop, `PLAY shout WHERE ARE YOU, NAME? I'm at LANDMARK.` and LISTEN. If no answer comes, go to the meeting place and wait there, in the warm if you can.
5. At every rest, ask if the plan works. If not, agree on a change, and both write it down.

In winter, read "A trip in the cold" in `guide/cold.md` first.

## When a piece failed
1. `PLAY routine clear`
2. `no way leads closer`: go 30 blocks sideways, then send the rest.
3. `no place to stand`: its end is in the air or in the ground. Change the end by some blocks, then send the rest.
4. Don't send the same piece again unchanged.
5. If the status says "In a cave" or "under the ground", or light is 0, stop and see "Out of a hole".
6. "goal lies N below": that way may go through a cave. Go another way.

## Out of a hole
1. `PLAY use climb`. It walks back the way you came [seen], or builds steps [player].
2. If that did not work, stand at a solid wall and `PLAY use dig stairs on east 20 up 20`.
3. "No ground to step on" means there is air. Turn to another wall and try again.
Down a cliff: `PLAY use climb down`.

## Water
To swim, send `go … swim`. You can't drink sea water, and you can't eat in the water.
With a horse, see "Cross water" in `guide/horses.md`. With other animals, see "Lead animals across water" in `guide/animals.md`.
