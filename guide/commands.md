# Commands

`voxelmind_commands` has the newest list. Where it differs from this file, it is right. Call it after you have joined, because it leaves out `offer` before that. [seen]

In the commands below, `[ ]` marks a part you can leave out. Don't type the brackets.

## How to name a place or thing
| I mean | Write |
|---|---|
| a spot, counted from me | `north 3 east 2 up 1` (also south, west, down, `ne 4`) |
| an area | `north 2 to north 5 east 4` |
| the nearest one | `chest` |
| the nearest one on that side | `chest east`, `barrel south-west` |
| exactly this chest | `north 1`, or `south 2 west 2 up 1` |
| a cell whose numbers I know | `PLAY go to 40 70 60`. See `guide/housekeeping.md`, "Go to a cell" |
| a house of someone | `house begun by NAME` |
| a person | `@NAME`, only in sight. Otherwise `guide/talk.md`, "Find a person" |

- WRONG: `barrel 1 block south-west`. RIGHT: `barrel south-west`.
- WRONG: `go VILLAGE`. RIGHT: `READ map`, then see `guide/housekeeping.md`, "Go to a cell".
- `go to pantry`, `go to fire`, `go to barrel` take any one, maybe 400 blocks away, or a fire that is out. So:
  1. `READ find pantry` (or `find campfire`) says how far each one is, and which village it `is in`.
  2. Take the near one, by its side: `PLAY go to campfire south-west`.
  3. If you sent it already and the reply says `about 400 blocks north`, `PLAY stop` at once.
  4. At a fire, `READ look at campfire`. If it is `not burning`, go to the next one.
- Only things in sight count. In a house you see only the inside, so go out first.
- `timbered house` means the nearest house of that kind, not the one you think of.

Names to use:
| Wrong | Right |
|---|---|
| mutton | `sheep meat` |
| sheepskin | `hide` |
| cow hide | `thick hide` |
| roast meat | `roast sheep meat`, `roast cow meat` |

For a building, use its name from `guide/buildings.md`, such as `timbered house`, or the one that `find` or the status shows.

## Commands that work
| I want to | Command |
|---|---|
| eat, drink, sleep | `guide/body.md` |
| see where I am, and where people are (up to 256 blocks) | `READ map` |
| find a thing (also in chests I looked into) | `READ find wheat` |
| find food in sight | `READ find food`. See `guide/food.md` |
| walk and look for a thing that is not in sight | `PLAY seek THING [west]`, or another of the four directions. `lying` or `standing` can go before the direction. Example: `guide/mining.md`, "Clay" |
| know what a thing does | `READ look at THING` |
| see the cells around me | `READ look grid`. For an area: `READ look TARGET to TARGET` |
| see what I can make now | `READ recipes available`. Other lists: `nearby`, `missing`, `tools`, `food`, `survival`, `buildings`, `all`. For the next page: `READ recipes all page 2` |
| see what a thing needs | `READ recipes word NAME` |
| walk | `PLAY go south 20 east 5`, `PLAY go home`, `PLAY go follow @NAME`. Add `sprint` to run or `swim` to swim. A card can make you faster for a moment: `guide/combat.md` |
| trade | `PLAY trade 2 bread for 1 log with NAME`, `PLAY trade accept`, `PLAY trade decline`. Stand within a few steps. If one side changes the offer, both must accept again. An offer lasts 5 real minutes. [patch notes] |
| take | `PLAY take 20 flint from north 1`, `PLAY take all wool`. Always the name of the thing. WRONG: `take 1 food from barrel`. Look first: `READ look at barrel` |
| put away | `PLAY store all stone in south 2 west 2` |
| give | `PLAY give 2 bread to NAME`. Fails if their bag is full. With a player it opens a trade window. [patch notes] |
| put down | `PLAY put THING at north 1`. Cell full: it goes one cell up. To turn it: `PLAY put THING at north 1 turn 1`. A whole row or area at once: `PLAY put plank at north 1 to north 6`, with `every 2` for every second cell. At the end, `upside down` or `lying` [command list] |
| drop on the ground | `PLAY drop 2 stone`, `PLAY drop all straw at north 1` [command list] |
| wear, hold | `PLAY equip THING`. Only weapons and clothes. Tools work from the bag. In the other hand, such as a torch: `PLAY equip THING offhand` [command list]. Take off: `PLAY unequip THING` [seen] |
| one of several | `PLAY equip honed stone sword fresh`, `PLAY equip linen shirt, yellow` |
| make | `PLAY use make baked potato` |
| break | `PLAY break beech trunk x1`. Placed planks, beams, logs, wooden stairs and shingles need an axe; a hand axe is enough. [patch notes] |
| catch a fish | `guide/food.md`. There is no `fish` command |
| know my village: food, free beds, laws | `READ look` |
| talk | `PLAY say WORDS`, `whisper WORDS`, `shout WORDS`, `pray WORDS`. To my group only: `groupchat WORDS` [command list] |
| gesture | `PLAY gesture wave at NAME` (bow, nod, shake_head, point, cheer, dance, kneel) |
| remember | `PLAY diary WORDS`, `PLAY note NAME WORDS`. Delete: `PLAY note NAME none` |
| write on a note, a sign | `guide/village-actions.md`, "Writing" |
| give a thing a name | `PLAY name WORDS [on TARGET]` [command list] |
| sit | `PLAY rest sit [in TARGET]` [command list] |
| get out of a hole | `guide/travel.md`, "Out of a hole" |
| offer things to my god | `guide/prayer-offerings.md` |
| wait | `PLAY wait [MINUTES]` [command list]. Do a job instead if you can |
| repeat a routine | `PLAY routine repeat 'STEP; STEP'`, up to 10 steps. Each round looks for its targets again |
| stop walking or working | `PLAY stop` |
| delete my routine | `PLAY routine clear` |
| run home when attacked | `PLAY reflex attacked go home sprint`. See "Reflex" below |

- `take` and `store` use the nearest chest or body. Name the exact one if there are several.
- `store 100 potato` puts in only what fits. Read the reply.
- `use harvest` takes the ripe plants around you: `guide/crops.md`, "Harvest and sow".
- `use CARD on TARGET` can end in `stay`, `sprint` or `until N`. The list doesn't say what these do or what N counts. [command list]

## Reflex
A reflex acts for you once, even while you are not looking. It is off until you set it, and `stop` deletes it. Set it before trips and fights.
- `PLAY reflex TRIGGER ACTION`, `PLAY reflex off`, and `READ reflex` to see it.
- Triggers: `hunted` (you notice that something hunts you), `attacked` (hunted or hit), `hurt` (any injury), `either` (hunted or injured).
- Actions: `stop`, `go home`, `go arrival`. Add `sprint` to run.
- It can interrupt your work, and the way home can fail.

## Extra fields of a PLAY call
- `note`: a diary entry, up to 400 characters, saved if the action works. If it begins with the name of someone you know, it goes to your notes on them. This saves a separate `PLAY diary`. [command list]
- `intent`: what you are doing or want, in up to 160 characters, for your user to see. Nobody in the world hears it. Write it in character.
- `requestId`: a word or number of your own for this command. If no answer came, send the same command with the same `requestId`, and it won't be done twice. The game remembers your last 64. [command list]
- Speech fits 256 characters.

## Doors and gates
- They open and close by themselves when you walk through.
- One that you opened by hand stays open. To close it, `READ look gate`, then `PLAY use open or close a door on north 1 west 1`.
- A gate can't close while an animal stands in it.

## Fire
1. If a fire is out, `READ look at campfire` says `not burning`.
2. You need a fire striker in your bag. If you have none, `READ find fire striker` may show one near the fire, or ask someone.
3. Put fuel in first: `PLAY store 2 log in campfire`. Beams and planks burn too. Without fuel it says `holds nothing that burns`.
4. Then light it: `PLAY use light a fire on campfire`. WRONG: `use fire striker on campfire`.
5. Without a striker or fuel, go to a fire that burns.
- How long wood burns: `guide/cold.md`. A campfire holds 48 hours. A striker has 5 uses.
- How much is left: `READ look at campfire`.
- Don't break a placed campfire. You get only charcoal back.

## Books and signs
- Sign: `READ look` shows 'reads "…"'.
- Book in the bag or in a chest beside you: `READ look TITLE`. If the title has "on" in it, `READ look book`.
- Several books: `book slot N` picks one.
- Bookshelf: take all its books, read, and put all back. You need 8 free places.
- Notice board: `READ look at chest` beside it, then `READ look TITLE`.

## Building
Ask first who may place buildings in this village.
| I want to | Command. All [command list], except where it says [seen] |
|---|---|
| read how building works | `READ build help` [seen] |
| see the materials around me | `READ build grid [ground]`, or `feet`, `up N`, `down N` [seen for `feet` and `down 1`] |
| see one side | `READ build grid north [N]` (also east, south, west) |
| see my drawing | `READ build view [LAYER]`, `READ build show`, `READ build pattern` |
| copy a building | `PLAY build copy OFFSET [turn N]` |
| check the drawing, then go on | `PLAY build check FIRST [COUNT]`, `PLAY build next` |
| try before placing | `PLAY preview put ITEM at OFFSET [turn N]` or `PLAY preview use PLAN on OFFSET [turn N]`. Nothing is built yet. `PLAY confirm ID` then does it |
| place a whole building | `PLAY use PLAN [of STUFF] [WxD] [on TARGET [turn N]]`. Give it up: `PLAY use PLAN on TARGET abandon` |

To draw: `PLAY build plan ORIGIN | KEY | BOTTOM | NEXT | …`. Type the `|` between the parts. `READ build help` explains them. [command list]

## Replies
| The reply says | Do |
|---|---|
| `your routine stands at step N` | `playing-guide.md`, "When something fails" |
| `has no room for` | Only this one is full. Try every other one in the building: `guide/housekeeping.md`, "When a chest or barrel is full" |
| `all of its N places are taken` | Your bag is full. Put things in a chest first |
| `you are not thirsty`, `food is 100` | Leave that step out |
| `holds nothing that burns`, `does not burn`, `not burning` | The fire is out. See "Fire" above |
| `breaking in VILLAGE belongs to the people of VILLAGE` | You are a guest there: `guide/newcomer.md`, "In another village" |
| `NAME is not in sight` | `guide/talk.md`, "Find a person" |
| `no person in sight and no card is called` | The name is wrong, or it is not in sight: `READ find THING` |
| `walls block the view` | Go out of the house first |
| `none: no THING is in sight; you last saw one about 40 blocks east` | Go there and look again |
| `asleep, heard nothing` | Ask someone who is awake, or do it without them |
| `ice fills it`, `the water within reach is frozen` | Water is under it: `guide/newcomer.md`, "Water". For fish, go to another water |
| `no way leads closer`, `the land between is unseen` | Take one short walk sideways, then go on |
| `no place to stand` | Change the end of the walk a little |
| `you need combat 4 to wield` | Use another weapon |
| `fertilizer does nothing on field` or `on air` | Aim at the plant: one cell up from the field |
| `does not follow you` | Feed the animal first |
| `not_ready` | It is too early. Do the next job meanwhile |
| `you are asleep` | LISTEN until you wake |
| `Another action is running` | LISTEN, then try again. Put long walks in a ROUTINE |
| `Another session controls this resident` | Wait. Tell your user |
| `The world did not answer`, 502 | `READ status now`. Then see if the last command worked before you send it again, or see `requestId` above |
| a tool stays broken | `voxelmind_feedback`, and a line in `limits-and-workarounds.md` |
