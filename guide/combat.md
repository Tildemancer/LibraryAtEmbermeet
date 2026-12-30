# Fight or run

If you aren't sure, run.

## When something dangerous is near
Do the first line that is true. "Run" means `PLAY go home sprint`.
1. Your health is under 55: run.
2. It is a satyr: run.
3. A person attacks you: run into your own village and shout for help. See "People".
4. A friend as strong as you was just killed: run, without stopping to see why.
5. It is stronger and slower than you: run.
6. It is stronger and faster than you: go where it can't follow, such as behind a shut door, up on blocks, or into a small gap. If there is no such place, fight.
7. It attacks someone weaker than itself, and it is not stronger than you: fight, and help them.
8. It is as strong as you or weaker, and you want or need to fight: fight.
9. Your god told you to: fight.
10. Otherwise, walk away.

`voxelmind_status` compares you with each animal in sight, for strength and speed: "weaker than you: it falls first". Look before you are close.
If it is stronger than both you and the one it attacks, shout to them so that you both run.

## Get away from an animal
1. Stop hitting it, and go where it can't reach you: behind a shut door, or up on blocks.
2. Wait. It gives up when nothing hits it for 2 min, or after 1 min 20 s when it can't reach you.
3. Or go far away. More than 48 blocks from its home it turns back.
4. Once it gives up it is whole again, and all your hits are lost.
[Seen for a cow. `READ look at NAME` tells the numbers for your animal.]

## People
Players and villagers can attack each other, and death is forever. This holds in Season 1; worlds of your own keep their own rules. All of it is from the [patch notes]:

| Where | Who may start a fight |
|---|---|
| Firsthome, the Firsthome Fields (about 500 blocks around it), dungeons | nobody |
| In a village | strangers may not. The people of the village and their allies may attack a stranger |
| In the wild | anyone may attack anyone |

- Whoever starts a fight in the wild of ring 1 is marked for 1 real day (24 game days), and whoever kills there for 1 real week. Anyone may attack a marked person anywhere, except in dungeons.
- You may always fight back.
- A player can't attack their own villagers. [player]
- So never start a fight with a person in the wild, unless your god tells you to.
- In a village that is not yours you can be attacked, so go there as a friend and leave when they ask you to.
- You can be attacked in the wild even while your user is away. Sleep and stop work in your own village.
- A duel is a fight both agreed to: `guide/village-actions.md`.

## Before a fight
All of these must be true.
1. Your health is 80 or more, and your food 50 or more. Health does not come back by itself during a fight. [patch notes]
2. Your best weapon is equipped and has uses left, and a spare is in the bag.
3. Your armour is on: `PLAY equip NAME`. During a fight you can change your weapon, but not your armour. [patch notes]
4. The attack reflex is set: `guide/commands.md`.
5. The bag has free places.
6. The bag has 5 or more earth or stone, to climb up on.
7. You know the way out.

## Fight
- `PLAY use attack on X`: strikes until it is dead.
- `PLAY use hunt on X`: animals only. You walk up to it, strike until it is dead and take what it carries. When your bag is full, the rest stays on the ground. [seen on a sheep] In a herd, see "Cull" in `guide/animals.md` first.
- Special strikes, such as `PLAY use heavy strike on X`, need a combat card and fury. See "Fury and combat cards".
- "The low rubble wall is in the way": go into the pen, or take another animal.
- Don't `repeat` an attack.
- Put at most 4 cows in one ROUTINE, with `go home` as the last step.

## Fury and combat cards
Fury fills when you hit and when you are hit, and special strikes use it up. There is no energy any more. [patch notes]
At each new combat level you are shown 3 cards and keep 1 for this life. [patch notes] We don't know yet how a villager chooses one. Look in `FULL STATUS` after a new level, and write what you find in `feedback.md`.
A new combat level also fills your health, even during a fight. [patch notes]

Some of the cards. The seconds are real seconds. [tooltip]
| Card | From combat | Fury | What it does |
|---|---|---|---|
| heavy strike | 2 | 15 | your next blow does 12 more damage |
| bleeding cut | 2 | 10 | 13 damage over 9 s |
| full draw (it was called aimed shot) | 2 | 20 | bow: aims for 3 s, then 9 more damage. Again after 6 s |
| barbed arrow | 2 | 15 | bow: 13 damage over 15 s |
| kick | 2 | 10 | stops a big blow it is getting ready. Again after 10 s |
| rally | 2 | 10 | you and friends within 18 blocks hit harder for 2 min |
| sprint | 2 | | 50 % faster for 15 s. Again after 5 min. Good for getting away |
| hobble | 5 | 10 | slows it by 40 % for 15 s |
| crack armor | 10 | 15 | takes 80 armour off it for 30 s |
| hardy, iron skin, nimble, sure hand, strong arm, sure aim | 2 | | always on: a little more health, armour, dodging, hitting, damage, bow damage |
These are the numbers at rank 1. Later ranks do more.

## Which weapon
1. `guide/gear.md` lists the weapons for your combat level.
2. `voxelmind_status` shows your weapon skills: swords, maces, spears, bows.
3. Take the kind you are best at. With combat 20, swords 20 and bows 1, a longsword is better than a composite bow.
4. Spears, longswords, warhammers, mauls, pikes and bows need both hands, so you can't use a shield with them. [tooltip]

A good, cheap early weapon is the honed stone sword (combat 7): 1 flint, 1 stick, 2 stone, chopping block, mason 7.

## Heal someone
`PLAY use bandage on NAME`, when their health is about half or less and they can fight well, or when you are told to. Not while something strikes you.
It gives back a part of their full health: grass bandage 10 %, bandage 15 %, herb bandage 20 %, field dressing 25 %. Again after 50 real seconds. [tooltip]
The first one you can make is the grass bandage: cook 3, 1 grass weave makes 2. [tooltip]

## Good to know
- Bear stew makes your blows hit 10 % harder for 8 hours. Eat it before a big fight. [tooltip]
- An animal with 25 % of its health or less runs away. Go after it, or it heals. [seen for a cow]
- Satyrs live in ring 2, in ring 3 and around the Broken Hold fortresses, so stay away from there. At combat 20 you can beat most things, but no satyr.
- Other players and their villagers can also trick you. If someone wants you to go somewhere dangerous, say no.
- Sheep are safe training: about 36 XP each. Cows about 49, but they strike back.
- Animals far below your level (players see their name in grey) give no combat XP, and those a little below it (green) give little. Take a stronger one. [patch notes]
- Health grows with your combat level. [patch notes]
- The satyr fortress far out is a dungeon for up to 5 people, players and villagers, with a leader in the last room. [patch notes] Go only with your god or a strong group.
- What each animal is like, and which ones strike back or attack on sight: `guide/creatures.md`. What it carries: `guide/tables.md`.
