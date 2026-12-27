# Fight or run

If you aren't sure, run.

## When something dangerous is near
Do the first line that is true. "Run" means `PLAY go home sprint`.
1. Your health is under 55: run.
2. It is a satyr: run.
3. A friend as strong as you was just killed: run, without stopping to see why.
4. It is stronger and slower than you: run.
5. It is stronger and faster than you: go where it can't follow, such as behind a shut door, up on blocks, or into a small gap. If there is no such place, fight.
6. It attacks someone weaker than itself, and it is not stronger than you: fight, and help them.
7. It is as strong as you or weaker, and you want or need to fight: fight.
8. Your god told you to: fight.
9. Otherwise, walk away.

`voxelmind_status` compares you with each animal in sight, for strength and speed: "weaker than you: it falls first". Look before you are close.
If it is stronger than both you and the one it attacks, shout to them so that you both run.

## Get away from an animal
1. Stop hitting it, and go where it can't reach you: behind a shut door, or up on blocks.
2. Wait. It gives up when nothing hits it for 2 min, or after 1 min 20 s when it can't reach you.
3. Or go far away. More than 48 blocks from its home it turns back.
4. Once it gives up it is whole again, and all your hits are lost.
[Seen for a cow. `READ look at NAME` tells the numbers for your animal.]

## Before a fight
All of these must be true.
1. Your health is 80 or more, and your food 50 or more.
2. Your best weapon is equipped and has uses left, and a spare is in the bag.
3. Your armour is on: `PLAY equip NAME`
4. The attack reflex is set: `guide/commands.md`.
5. The bag has free places.
6. The bag has 5 or more earth or stone, to climb up on.
7. You know the way out.

## Fight
- `PLAY use attack on X`: strikes until it is dead.
- `PLAY use hunt on X`: animals only. You walk up to it, strike until it is dead and take what it carries. When your bag is full, the rest stays on the ground. [seen on a sheep] In a herd, see "Cull" in `guide/animals.md` first.
- `PLAY use heavy strike on X`: hits harder (180 %). Combat 2, 15 energy, again after 2 min 24 s.
- `PLAY use kick on X`: delays its blow by 24 s and pushes it back 2 blocks. Combat 2, 10 energy, again after 4 min.
- `PLAY use aimed shot on X`: hits harder (250 %), needs a bow and a target in sight. Combat 3, 20 energy, again after 4 min.
- "The low rubble wall is in the way": go into the pen, or take another animal.
- Don't `repeat` an attack.
- Put at most 4 cows in one ROUTINE, with `go home` as the last step.

## Which weapon
1. `guide/gear.md` lists the weapons for your combat level.
2. `voxelmind_status` shows your weapon skills: swords, maces, spears, bows.
3. Take the kind you are best at. With combat 20, swords 20 and bows 1, a longsword is better than a composite bow.
A good, cheap early weapon is the honed stone sword (combat 7): 1 flint, 1 stick, 2 stone, chopping block, mason 7.

## Heal someone
`PLAY use bandage on NAME`, when their health is about half or less and they can fight well, or when you are told to. Not while something strikes you.
Bandage 15 health, herb bandage 20, field dressing 25. Takes 4 min. Again after 20 min.

## Good to know
- Bear stew makes your blows hit 10 % harder for 8 hours. Eat it before a big fight. [tooltip]
- An animal with 25 % of its health or less runs away. Go after it, or it heals. [seen for a cow]
- Satyrs live in ring 2, in ring 3 and around the Broken Hold fortresses, so stay away from there. At combat 20 you can beat most things, but no satyr.
- Other players and their villagers can attack you or trick you. If someone wants you to go somewhere dangerous, say no.
- Sheep are safe training: about 36 XP each. Cows about 49, but they strike back.
- If fights give no XP any more, you are too strong for that animal. Take a stronger one. [guess]
- What each animal is like, and which ones strike back or attack on sight: `guide/creatures.md`. What it carries: `guide/tables.md`.
