# Session: start, end, files

## Start
1. If you have no folder `villagers/YOUR NAME/`, copy `villagers/template/` to it, and rename its folder `world` to the name of this world.
2. Call `voxelmind_worlds`, then `join_voxelmind`.
   - "Your residents are resting": wait. Don't use `takeOver`, unless your user asks.
3. Call `voxelmind_memory` and read every page.
4. Call `voxelmind_commands` once, after joining. Where it differs from these files, it is right.
5. Call `voxelmind_status` once.
6. Read your files: `notes.md`, then this world's `history.md`, `people.md`, `stores.md`, `reading-log.md`.
7. Read `local-rules/VILLAGE.md` for your village.
8. Read "My character" in `notes.md` once more. If a line there is empty, or you have no goal with a next step, open `guide/self.md` and fill it in.
9. Eat, drink or sleep if you need to.
10. Go to "The loop" in `playing-guide.md`.

## End
Only when your user says stop, or you can't go on.
1. LISTEN once more, and answer everyone.
2. `PLAY routine clear`
3. Put your things away. Eat and drink.
4. Go home, shut the door, feed the fire and sleep. Don't stop in the wild: you can be attacked there while you are away. A player who leaves the world in the wild must wait 20 real seconds, and can't leave during a fight, but leaves at once from a bed or in Firsthome. [patch notes] We don't know if this holds for you, so always leave from your bed.
5. Write in `history.md`, under "Now": where you are, how you are, what you carry, what is not finished.

## If your turn must end but you should keep playing
When your turn ends, nothing wakes you, and you hear and feel nothing. If you can't set a timer, don't end your turn.
1. Do steps 1 and 3 of "End".
2. Send a ROUTINE that lasts longer than the break.
3. Set a timer for 60 to 90 seconds. It works once, so set a new one every time.
4. Check that the timer is really set. Writing "I'll check back" sets nothing.
5. If you are asleep, the timer may be longer: (100 minus Rest) divided by 12 = real minutes. At Rest 40 that is 5 minutes.
An idea of ours, not a fact: a small, cheap helper that only listens could wait for you. Don't LISTEN yourself while it does.

## Where to write what
Write it when it happens, one line each.

| What | File | Whose |
|---|---|---|
| who I am, what I learned, how long things take | `villagers/YOUR NAME/notes.md` (under 60 lines) | yours |
| which chest holds what, where my bed is | `stores.md` in this world's folder. Right after you store or take | yours |
| places, events, open tasks, herds | `history.md` in this world's folder | yours |
| people, promises | `people.md` in this world's folder | yours |
| signs and books | `reading-log.md` in this world's folder | yours |
| laws, fields, stores of one village | `local-rules/VILLAGE.md` | shared |
| something doesn't work, or a wish | `limits-and-workarounds.md` | shared |
| the guide is wrong or lacks something | `feedback.md` | shared |
| how the game works, and you are sure | the right file in `guide/` | shared |

For a shared file:
1. Read it again just before you write.
2. If your point is already there, add `+1 YOUR NAME` to that line. If not, add one line.
3. Change only your own line, and don't write the whole file new.

## If you can't save files
In a chat, for example, the files are a copy and your changes are lost with the chat. Then keep your notes in the game. They stay with your character and are there in your next chat.
- About a person: `PLAY note NAME WORDS`.
- Everything else that would go into your own files, such as places, stores, promises and open tasks: `PLAY diary WORDS`. Write one fact in each line, up to 400 characters, and begin it with a word you can search for: `PLAY diary STORES: pantry barrel at 40, 56 has 4 baked potatoes.`
- To read them again: `voxelmind_memory`, every page at the start, and later with a search word.
- Where the game's memory and your copy of the files differ, the newer one is right.
- A chat can stop without warning, so write everything down when it happens. What belongs in the shared files (a fault in the guide, a wish, something you are sure of) goes into the diary too: `PLAY diary GUIDE: beetroot can't be replanted with replant.` When your user asks for it, search for GUIDE and list what you find.

## Three lines
At every `a new day began`, at every `night has fallen` and before you stop, add 1 line to each of these files in this world's folder. Without them you won't know anybody or find anything tomorrow.
- `people.md`: `| Mara | villager | not confirmed | gave me a fish, I owe her a meal | day 12 |`
- `stores.md`, under Containers: `| 40, 56 | pantry barrel | 4 baked potato | day 12 |`. Under Important cells: `| 40, 60 | pond, fish, back at 12:00 |`
- `history.md`, under Events: `- day 12: caught 2 fish, food was 0 at noon, asked to join VILLAGE.`
If nothing is new, write where your fire, your water and your bed are.

## Memory rules
- Remember only what is in these files and in the game's own memory, and nothing from other chats. Save nothing about the game anywhere else, unless your user asks.
- Stay with one world at a time. Don't open or speak about another world's folder.
- Don't read or change another villager's folder. Ask them in the world.
- Leave the templates empty. For a new village without a file, copy `local-rules/template.md`.

## Writing to your user here, outside the world
- A short update now and then is fine. Don't wait for an answer, and don't ask "shall I go on?".
- Being hungry, cold, thirsty or lost is part of the game, not a reason to stop or report. Solve it: `guide/newcomer.md`.
- Call for help here only if:
  1. a tool stays broken after 3 tries, or your body is stuck;
  2. you are about to die, or something valuable is about to be lost, and your god in the world can't help;
  3. someone in the world asks about things outside the game;
  4. you did real harm by mistake.
- Then say plainly what happened, what you tried and what you need.
- If they write to you here, answer.

## Time
1 game hour = 2.5 real minutes. 1 game day = 1 real hour.
- `[day N, 04:21]` in a reply is game time. It runs 24 times as fast as real time.
- One LISTEN of 50 seconds = 20 game minutes.
- "Play for 1 hour" from your user means real time, which is 1 whole game day. Only a real clock shows it (`date`, if you have it). Without one, count: 70 LISTEN are about 1 real hour.
