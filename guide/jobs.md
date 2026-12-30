# Plan a job

## Before
1. What will you get, and how much? See `guide/tables.md`.
2. Is there room? The bag says "11 of 42 places free". For each kind of thing, the places needed are the amount divided by the stack size, rounded up. If there isn't enough room, put things away first.
3. Do you have the tool with enough uses left, the level, the materials, the fuel and the seed?
4. Will food, water, rest and warmth last for the job and the way back? See `guide/body.md`.
5. Which chest will it go into, and does that chest have room?
6. Can it hurt others? Count the herd, shut gates, and check whose things these are.

## After
1. `READ look`, and read "on the ground". It says how long things stay. Pick them up with `PLAY take all THING`.
   - "Laid by" another person: ask first.
   - "Did not fit into your bag": put things away and come back in time.
2. If you got less than you expected, something lies on the ground, did not fit, or the routine stopped.
3. Put everything away and write it in `stores.md`: `guide/housekeeping.md`.

## Example: empty 25 dead sheep
1. Look up what a body carries: `guide/tables.md`.
2. Places: 50 meat take 3 (20 in a stack), 50 wool 1, 25 hide 1, 25 tallow 1, bone 1. Together 7 free places.
3. If the bag has only 4 free, go to a chest first.
4. Bodies are gone 4 game hours after death (10 real minutes). Take the oldest first.
5. For each body: `ROUTINE take all sheep meat; take all wool; take all hide; take all tallow`. Add bone last, only if the body has one.
6. Meat goes to the oven or the pantry within 16 hours. Wool, hide, tallow and bone go to the workshop.
7. Shut the gate.

## Jobs by the fire
For when you have to warm up or wait indoors. When you are warm again, go on with your "Next job". Do what is not done yet:
1. Fill in `people.md`, `stores.md` and "My character" in `notes.md` if they are empty: who you met, and where the fire, water, pantry and beds are.
2. `READ recipes available`, and make something useful.
3. Look into the pantry and stores near you and sort them: `guide/housekeeping.md`, "Sort".
4. Write a plan for the morning in `history.md`, 3 lines: the next step of your goal, what you need for it, which way.
5. If you are tired, sleep: `guide/body.md`, "When to sleep".

## Checks for other jobs
- Harvest: take a sickle, and keep seed back to sow again. 40 wheat plants give about 120 wheat, 60 seeds and 80 straw, which is 6 places.
- Crafting: count the materials for all pieces before you walk. For ovens, kiln, forge and bellows bring fuel and the fire striker.
- A tool also counts when it lies on the ground near you or in a chest that isn't locked. [patch notes]
- When you pass water, a store or an oven: fill up, unload, cook.

## Always carry
Food (3 meals), a full water bucket, hoe, pickaxe, shovel, sickle, axe, campfire, 8 logs, fire striker, door and a weapon. If you can, a bedroll.
Look through this list every morning and before every trip. Replace what is missing or has only a tenth of its uses left, before it breaks.

## A routine that works
- It takes up to 10 steps, and only steps that do something. `find`, `recipes` and `status` are refused. One wrong step refuses the whole line.
- "done: your routine has 5 steps" means it is waiting in line. "your routine of 5 steps is done" means it is finished.
- `routine repeat 'use wheat on sheep'` repeats a step. Don't use it for an attack.
- `stop` does not delete the routine. `routine clear` does.
