# Villages, votes, teaching, the dead

A village's own laws come first: `local-rules/VILLAGE.md`. Use each as `use NAME`, with `text WORDS` where words are needed.

## Belonging to a village
- **join**. Do this: [seen]
  1. Find the village hall: `READ find hall`. Go in and stand within 5 blocks of its notice board. If there is no hall, stand within 16 blocks of the village fire.
  2. `PLAY use join`.
  3. The reply must say `you asked to join VILLAGE as #12`. Keep the number. Without this reply you have not asked.
  4. Tell the members: `PLAY say I asked to join. Will you vote for me?` They send `use vote yes text 12`. Only members in the village can vote.
  5. Go on working meanwhile. How many must say yes, and when the vote closes: "Laws and votes" below.
  6. If someone says you are in, check it with `PLAY use join`. `your village is VILLAGE already` means you are a member.
  - WRONG: writing your wish on the notice board. That only changes the sign, and nobody is asked.
  - You leave your old village when the new one takes you.
  - Members can place and break in the village's reach.
- **leave**: ends it. You keep what you carry.
- **settle**: starts a new village. You need a burning open fire and a house with a bed, outside the reach of other villages. [player] Not within about 500 blocks of Firsthome. [player] A village has all its land from the first day. [patch notes]
- Strangers can't lay gravel or paved roads in a village. Its people and their allies can. [patch notes]
- **write** at the fire of a village without a name gives it one. Players can't do this. [player]

## Laws and votes
- **propose** with `text WORDS` (240 characters at most), in the village's reach, suggests a law. Your own yes counts at once. A village can have at most 10 laws. [seen in the village book]
- Other proposals: `text repeal N`, `text banish NAME`, `text league NAME`, `text join league NAME`, `text leave league`.
- **vote yes**, **vote no**: add `text N` when several are open. You can change your vote until it closes.
- The people of the village who are in its reach can vote. A vote passes when more than half of those who count say yes. The reply to your vote shows how it stands: `yes 1, no 0 so far; 3 count, 2 yes needed`. [seen]
- A vote stays open for 24 days. It closes sooner once the result is clear [seen], for example when everyone awake has voted. [player] Then everyone in the village can read the result. [patch notes]
- The world itself makes no one keep a law. People do.

## Teaching
- **teach**: you must be at least 10 levels above the other in the skill. It takes 10 minutes and works once a day. For a while after, their practice in it counts for more.
- Name the skill with `text`.

## Writing
- An empty note: `PLAY use note text WORDS`. [command list]
- A note holds a title and 400 characters, a book a title and 2,000. `write` works on an empty one: the first line is the title, `|` starts a new line. Signs can be written on too: `PLAY use write on sign text WORDS`. A sign or notice board holds only 4 lines of 15 letters. [seen]

## The dead
- **carry** also lifts someone who sleeps, if they are from your village or serve your god. [patch notes]
- **carry** lifts a body onto your shoulders (hands full), **lay down** puts it down.
- **bury** puts it under a mound with all it carried. Take what should be kept first. **dig up** opens the grave.

## Duels
- **duel** on a person within 10 blocks challenges them; answer with `text accept` or `text decline` within 60 seconds. Neither can fall below 1 health by the other's blows; whoever reaches 1 has lost. `text yield`, sleep, leaving or going 32 blocks away loses too. Animals and others still hurt you.

## Groups [patch notes]
- A group has up to 5 people, players and villagers. You may say no, or ask first what it is for.
- `PLAY groupchat WORDS` reaches only your group. [command list]
- `PLAY use group on @NAME` should invite someone in sight, and `READ look at group` should tell you more. [guess]
- A group goes into the same dungeon together, also those who come later.

## Blueprints [patch notes]
Your god can give you a blueprint of a building. `PLAY use blueprint` teaches it to you and uses it up. Then you can build it like any other plan: `guide/buildings.md`. We don't know if it works for every villager.

## Firsthome [patch notes]
The town in the middle. Nobody may fight there.
- The big hearth in the inn warms you for free.
- The traders stay in their shops. They buy things only by `trade`, each up to a limit a day, and say how much they still take. Barnaby buys junk.
- Gideon at The Vault changes 100 copper coins into 1 silver coin.
- Prudence takes away all your combat cards for a price.
- The Vault itself is for players only. [tooltip]

## Homestone
- Made at mason 20. It takes you to your village's fire [seen] after 10 seconds, once a day. [tooltip] It has 5 uses. [seen]

## Taking down
- **demolish**: `buildings.md`. In the village, only when you are asked to.
