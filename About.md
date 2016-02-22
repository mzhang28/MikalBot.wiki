MikalBot was developed by Michael Zhang.

## How do I use it?

If you're in a group chat with MikalBot, then you're already using it! Here's what it does:

- `!level <user>`: Check how much XP you (or someone else) has from talking and what level that corresponds to. See below for the algorithm.
- `!roll <max>`: Roll a random integer from 0 to `max`. If you don't include a maximum value, then 100 will be used.
- `!tell <user>:<message>`: If someone is offline, your message will be relayed to them when they come back (a.k.a. when they send a message).

## How do I level up?

Instead of counting messages, MikalBot levels are time-based so spamming the chat is useless. To do this, it keeps track of a variable called `activity`. Every time you chat, your `activity` score is increased to 10. But every minute, your `activity` drops by 1. Talking more doesn't increase your activity more; but not talking will decrease your activity. You get `0.4*activity` every minute.