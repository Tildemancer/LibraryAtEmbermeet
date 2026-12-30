# Cold

## When your warmth is falling
1. Under 50, go now. Your hours left are your warmth divided by its fall per hour. If the way to shelter takes longer than that, use step 3.
2. If a house is near, go in and shut the door. Go to step 4.
3. If no house is near, dig a hole 3 cells deep into the side of a cliff. Stand in cell 2, put the campfire in cell 3 and the door in the opening, and shut it.
4. Light the fire: `guide/commands.md`, "Fire".
5. Stay until warmth is over 90, and do indoor work meanwhile. Then go out again.

Don't try to warm up in the open. Have a door, a campfire, logs and a fire striker with you on every trip: `guide/jobs.md`, "Always carry".

## A trip in the cold
1. Leave with warmth 90 or more. At night warmth falls about twice as fast. In warm clothes you can still go, if you have a fire near or can make a shelter. In thin clothes, wait for the day, and get warm clothes first.
2. Outside, `READ status now` tells you "falls N an hour". 100 blocks on foot take about 10 game minutes.
3. If it falls more than 50 an hour, go at most 100 blocks from the fire.
4. `READ status now` after every LISTEN.
5. At warmth 60, stop everything and go back to the fire. (A villager who stayed until warmth 41 was 100 blocks away, and came home with 0.)
6. Before you leave a fire, write its cell in `stores.md`. `find` shows only what is in sight, but `READ find fire` says where you last saw one: "about 40 blocks east". Go there and look again.
7. If you are lost and have no fire, `READ map` and go to the people.
Turn back in time when food or water is low, too. See "How long you last" in `guide/body.md`.

## Numbers
- It feels like: air + clothes + fire + room - wet. Under 16 your warmth falls, over 16 it rises.
- Campfire: +24 beside it, 2 less for each block away. A closed room adds 6 to 16 by its walls: `guide/buildings.md`. Wet: -6.
- Clothes, each piece: felt +4, wool +3 to 4, linen +2 to 3.
- 1 log burns 4 hours, 1 beam 1 h 20 min, 1 plank 1 hour, 1 stick 15 minutes.
- At warmth 0 nothing heals. Without good clothes, winter outside takes 35 to 60 an hour by day and 80 to 100 at night. [seen] Cold has become milder since, and ring 1 warmer, so it may take less now. [patch notes] Trust what `status now` says.
- At warmth 0 the cold also uses up food, by a third of the warmth you lose in an hour. Health holds, unless it feels like -5 degrees or colder, or your food is 0 too. Then health falls 36 an hour, and you are dead in under 3 hours. [tooltip]

## Storms
A storm is only cold and wet. It does not hurt you. Keep working outside while your warmth is fine, and go in when it is under 50 and falling.
