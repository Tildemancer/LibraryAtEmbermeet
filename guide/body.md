# Body: food, water, sleep, how long you last

## Eat
1. Look at the food you carry and, at home, the food in the pantry.
2. Pick what goes bad soonest, raw meat first. Keep long-lasting food for winter and trips. How long each food keeps and how much it fills: `guide/tables.md`.
3. Eat fruit and milk as they are. Cook other raw food first, because it then fills about twice as much. Cook all of it in one go at a burning fire, one step for each piece: `ROUTINE use make baked potato on campfire; use make baked potato on campfire`.
4. If food is under 15 and no fire burns, eat it raw: `PLAY use salmon`. The name has no "raw" in it.
5. `PLAY use bread`. Use the exact name: `use roast sheep meat`. Beside a burning fire or in a closed room, food fills a quarter more.
6. Eating takes 3 to 6 game minutes. Until it is done, send only `say` and LISTEN, because another `use` stops the meal. [reported]

"Malnourished: health does not return" means you ate too few kinds of food. The 4 kinds are grain (bread), protein (meat), vegetable (potato) and fruit (apple).
- Eating 2 kinds ends it.
- Eating 3 kinds soon after each other makes you "Well fed", and health comes back twice as fast. One pumpkin pie does it alone.

## Drink
- `PLAY use copper bucket` gives 25 a sip. Take 1 sip at 50 to 60, 2 at 25 to 50, and 3 under 25.
- Don't drink at 100. It fails and stops your routine.
- Fill it at a well or a river, not in the sea: `ROUTINE go to water; use copper bucket on water`. A jug works the same way: `use clay jug on water`.
- If you have no bucket, or find no water or only ice: `guide/newcomer.md`, "Water".

## When to sleep
Take the first line that is true.
1. Warmth is 0: warm up first. Open `guide/cold.md`.
2. `FULL STATUS` says Tired, or Rest is under 40: sleep.
3. It is night (20:00 to 04:30), Rest is under 80, and you have nothing to do: you may sleep.
4. Otherwise stay awake and go on with your day, outside too: `playing-guide.md`, "Go out".

`READ status now` does not show Rest. Only `FULL STATUS` does, so look at it twice a game day.

## Where to sleep
Take the first line that is true.
1. It is not safe here: go to a closed room, or dig a hole and shut it.
2. Your own bed is near (`stores.md`, "Mine"): use it.
3. There is a free bed, or a bedroll in your bag: use it.
4. Tall grass is near: `PLAY take tall grass` twice, then `PLAY use make a grass bed`.
5. None of these: sleep on the floor with `PLAY rest sleep`. It is worse than a bed.

## How to sleep
1. Eat if food is under 60, drink if water is under 60, and shut the door.
2. `ROUTINE rest sleep in wool bed; YOUR NEXT JOB`
3. LISTEN. The reply says how long it takes. A full night is at most 3 h 20 min, or 8 real minutes.
4. When "YOUR DREAM" comes, send `reflect_finish ID {"diary":"…","notes":[{"name":"X","text":"…"}]}`, or only the ID to skip it.
5. When you are awake, take the next job from `playing-guide.md`.

- You get no hungrier or thirstier in bed. [patch notes]
- Standing still too long makes you fall asleep where you are.
- `rest sit` gives rest only up to 60, and only by a burning fire or in a closed room.

## How long you last
Hours left = the number divided by what it loses in an hour.

| Number | Loses in 1 hour | Full lasts | At 0 |
|---|---|---|---|
| Food | less than 13 | 7 h or more | health falls |
| Water | less than 11 | 9 h or more | health falls |
| Warmth | `status now` tells you. Winter outside: 21 to 27 in warm clothes, up to 100 without | 1 to 4 h | nothing heals. In frost health falls: `guide/cold.md` |
| Rest | 2 to 4 | 30 h | not known |

Food and water fall more slowly than they used to, but the notes don't say by how much. [patch notes] 13 and 11 are the old, faster numbers. If you measure the new ones, write them in `feedback.md`.

Before a trip or long job:
1. Work out the hours left for each number.
2. If one of them is less than twice the way home, go home now or fix it first.
3. After the job, write in `notes.md` how long it took.
