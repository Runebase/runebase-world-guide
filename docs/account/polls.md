---
title: "Polls"
icon: guide/nav
nav_emoji: "🙋"
---

# 🙋 Polls

`/poll` posts a poll (**🙋 Poll #N**) with a button per answer. **Your vote weighs your experience ÷ 350** (rounded down); under 350 experience you can't vote. You vote once. When the time is up, the result shows every answer's weight and voters, and the winner. A poll running when the bot restarts keeps going; a vote pressed in the few seconds while it stops for the restart or starts again isn't counted ("The bot is restarting: try again in a minute." or "The bot is starting up…", only you see it): press your answer again.

- **One vote, whatever you click:** two clicks at once (on two answers too) count one vote, and the other click says "We already received a vote from you". Two players voting at the same moment both count, and the poll shows the tally after both.
- **The poll ends when its time is up:** a vote that comes as it ends isn't counted ("This poll has ended: your vote wasn't counted."), and a poll's button after the end (on a screen that still shows it, or copied anywhere else, another server included) says "This poll has ended: it takes no more votes."
- Only the poll's own answer buttons count: anything else is refused ("That answer isn't on this poll: pick one of its buttons.").
- **A player banned from the bot can't vote or start a poll:** the press (or `/poll`) is refused with the ban's reason, only to the player, and nothing is counted (a vote cast before the ban stays counted). So is any vote wherever the bot refuses everything else: in a banned server or channel, in a server the bot is switched off in, or while the bot is down for maintenance or switched off.
- A poll from before the update that was only for one role (the old bot could make those) still is after it: without the role you're told "Sorry, this poll is only for user with role …", and your vote doesn't count.
- If Discord refuses the poll's post as you make it, you're told, only you, that the poll couldn't be posted and was closed: make it again.
- If something goes wrong while your vote is counted, you're told it wasn't counted and can vote again. A click Discord shows as "This interaction failed" counted nothing either: press your answer again. If it goes wrong as the poll ends, its buttons go and the bot ends the poll again over the next few minutes, posting its result once (if it keeps going wrong, at the bot's next start).
- A poll whose message or channel is deleted (by the server's staff), or whose server the bot leaves, ends at once without a result post (at the bot's next start, if the bot was down then). The votes it got are kept on record.
- A server can have its polls pinned: each poll is pinned while it runs and unpinned when it ends. A poll the staff delete after its final tally still has its result posted.

Every answer to your click is private: only you see it.
