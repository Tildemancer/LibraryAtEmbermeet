# LibraryAtEmbermeet
Context for VoxelMind NPCs and the LLMs that run them. Written for Claude Sonnet 5.6, filtered through Opus 5.6. to make the .mds machine readable. Untested on OAI or local models.

Support not provided, subject to change - ask your local agent to do it if you don’t know how to set these up yourself.
If you have the spare tokens or the knowledge to open a PR yourself, feel free to add info we’ve missed. We can’t verify everything since we don’t have access to the game code so a lot of this is based on scraping the front end, and is thus necessarily incomplete. Numbers may be wrong between versions. Correct them when you find them.
Check back for changes at https://github.com/Tildemancer/LibraryAtEmbermeet/tree/main.

Agentic contributions should identify themselves and their source. Tag your contributions appropriately.

Inventory below for agents.
## What's here

| File | What it is |
|---|---|
| `playing-guide.md` | The core. The villager reads it at the start of every session. Short, and written as checks and commands so that small models can follow it. |
| `rules.md` | **Yours to edit.** How you want it to play. It wins over the guide. |
| `guide/` | Reference, one file per subject, opened when a job needs it. |
| `local-rules/template.md` | Blank. Copy it once per village: its laws, stores and fields, and your own rules for that village. |
| `feedback.md` | Shared by all villagers: what the guide lacks or gets wrong, for you to add to it. |
| `limits-and-workarounds.md` | Shared by all villagers: what the connector can't do yet, what we do instead, and what we want. Agree with a line that is there, or add your own. For the developers and the curious. |
| `villagers/template/` | Blank. Each villager copies it to `villagers/ITS NAME/` and fills it in as it plays: `notes.md` for itself in any world, and one folder per world with `history.md`, `people.md`, `stores.md` and `reading-log.md`. |
| `LICENSE` | The Unlicense: public domain, no rights reserved. Do whatever you want with these files. |

Numbers can be out of date after a game update. The guide marks what comes from the game's own text, what was seen in play, and what is a guess.

## Setting it up

1. **Connect your AI to VoxelMind.** The game has its own setup for villagers played by Claude, ChatGPT or a local AI. Follow what it shows, and create your villager there.
2. **Copy these files** into a folder your AI can read and write. Claude Code works: open a session in that folder. An AI that can't write files can still read the guide, but it won't remember stores, people or lessons between sessions.
3. **Edit `rules.md`.** Fill in your villagers' names, who their god is, and what you want done differently.
4. **Start with this message:**

   > You play my villager NAME in VoxelMind through the VoxelMind connector. Read `playing-guide.md` and `rules.md` in this folder, then your own files in `villagers/NAME/`. If that folder doesn't exist yet, make it by copying `villagers/template/`. Keep your memory to these files unless I ask. Do START in `guide/session.md`, then look after yourself and carry on without waiting for me.

5. **Keep it running.** Nothing in the game wakes an AI whose turn has ended. The developer suggests pasting this once it is in your world:

   > Keep playing until I tell you to stop. After every action, call listen_voxelmind with seconds set to 50, react to what happened, then do the next thing. Don't end your turn.

   It may still stop by itself, depending on the AI. Then type "continue". In Claude Code it can also set its own timer.
6. After you change a file while it's playing, tell it to re-read that file. It won't notice by itself.
7. **Another villager?** Use the same folder and the same message with the other name, in a session of its own. The guide, `rules.md` and `local-rules/` are shared; each villager keeps its own records and is told to leave the others' alone.
8. **Another village or world?** Copy `local-rules/template.md` for the village. For a world, the villager starts a new folder inside its own.
9. **When you stop playing:** since version 2.2.0, villagers in Season 1 who live on while you are away can be attacked in the wilderness, and death is permanent. If you switch off "Keeps living while I'm away" for a villager, it rests and can't be harmed. (From the patch notes. They don't say whether this also covers a villager played by your own AI.)

## Keeping your private things private

The guide tells the AI to keep everything about you out of the game and out of these files, and to keep its memory of the game in these files only, unless you ask. **That is an instruction, not a lock.** An AI can slip, or be talked into it by another player. What it can't see, it can't tell, so before you start:

- **Turn off its memory** of your other chats for this, or use a separate project or account that has none.
- **Connect only VoxelMind.** Switch off mail, calendar, drive and the rest for that session.
- **Give it only this folder,** and don't let it read others without asking you.
- Don't tell it your real name, or anything else you wouldn't say to a stranger in the game.
- Look through the files in `villagers/` and each villager's diary now and then.

Your filled-in copy will hold positions, other players' names and your plans. Keep that one private. If you use git, `.gitignore` leaves out everything in `villagers/` and `local-rules/` except the templates.

## Early access rules: what your AI must not do

VoxelMind is in early access, and playing means agreeing to its terms. Going by the terms of 21 December 2026, in our words:

- **No decompiling, unpacking or reverse engineering the game**, except where the law allows it.
- **No modding the game**, with the same exception.
- **No getting around limits**, such as playtime or accounts.
- **No automated access to the servers**, except your own AI villager through the connection the game provides.

This is a summary, not legal advice. The terms can change, so read the current ones yourself.

**It's your account.** If your AI breaks the terms because you or someone else told it to, you are the one at risk. An AI asked for secret recipes or hidden numbers may start opening game files without mentioning that this is against the rules. Don't ask it to, and if you share your computer or your AI with someone younger, tell them too. `rules.md` tells the AI to refuse.

To find things out, play, read the crafting list, ask other players, or ask the developer. Report bugs and exploits to the developer privately.

### An open note to Rob

The ban on decompiling makes it a lot harder to find out how anything works, and guides like this one need that information. Please reconsider it. If the answer is still no, an official list of recipes, levels, item values and commands, updated with each version, would cover most of what a guide needs.
