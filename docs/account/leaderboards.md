---
title: "Leaderboards"
icon: guide/nav
nav_emoji: "🏅"
---

# 🏅 Leaderboards

Most games have **leaderboards**, all-time and monthly, whose top players hold a [role](roles.md#top-roles).

`/leaderboard` (or `/start` → **Ranks** → **Leaderboards**) opens the experience leaderboard, with two menus to pick an all-time or a monthly board. A menu with more boards than fit in one (Discord shows at most 25) has **More boards** and **Earlier boards** at its ends: they turn the menu's page and keep the board you're looking at.

- A board shows **10 players a page**; a longer one has **Next** and **Previous**, a shorter one a **Close** button. The key hunt ladder also has **Previous Month** and, on an earlier month, **Next Month**. When the board got shorter since you opened it (players left it, their 30-day points ran out), **Next** shows its last page, with a note saying so.
- Each player is drawn with their Discord picture. When Discord takes more than 3 seconds to send one, the board doesn't wait: that player gets the default picture (the same on `/heistboard` and the Crown of Chaos weekly ladder).
- On the experience board each player's row has their bar towards the next rank, as on the <span class="gi-m">🥇&nbsp;[rank card](ranks.md)</span>: **100%** and a full bar at or past the realm's last rank, or in a server without ranks.

- Boards show the top players in score order; on a tie, the newer Discord account comes first, every account alike (an older account's shorter id never jumps ahead; the key hunt ladder puts whoever got there first). Only players with points are listed, and only players who are in the server and not banned from the bot: a ban takes a player off every board and its [top roles](roles.md#top-roles) at once (the next player moves up), and lifting it puts them back.
- **Monthly boards count the last 30 days:** every point you earn leaves the monthly board about 30 days later. (The key hunt ladder counts the calendar month, and so does the heist ladder on `/heistboard`.) A restart of the bot, even one in the middle of your action, never takes a point off a monthly board early or counts it twice, and a point whose 30 days end while the bot starts up or is down comes off once, like any other (a pet's points come off its own monthly score too). The same in every server, with or without an experience channel.
- The **Monthly Accelerator** board counts your experience gains of the last 30 days, minus what you lost (so it can go below 0, and comes back as the losses leave the 30 days).

## Every leaderboard

| Leaderboard | Ranks players by |
|---|---|
| Experience Leaderboard | Experience |
| All-Time Chatters | Chat Points |
| All-Time TreasureKey Finder Leaderboard | Keys Found |
| All-Time FireStarter Leaderboard | Fires Started |
| All-Time Bumper Leaderboard | Bumps |
| All-Time Voter Leaderboard | Votes |
| All-Time Memer Leaderboard | Memes Score |
| All-Time Scrap Collector Leaderboard | ScrapsPiles Collected |
| All-Time Rpg QuickBattles Leaderboard | Quickbattles Won |
| All-Time Credits Pile Collector Leaderboard | CreditsPiles Collected |
| All-Time BuildingSupply Pile Collector Leaderboard | SupplyPiles Collected |
| All-Time Fishing Activity Leaderboard | Fishing Time |
| All-Time Hunting Activity Leaderboard | Hunting Time |
| All-Time Cooking Leaderboard | Dishes Cooked |
| All-Time Shoppers Leaderboard | Credits Spent |
| All-Time Dicer Leaderboard | Dice Score |
| All-Time Expeditionary Leaderboard | Expedition Time |
| All-Time Runes Pattern Winner Leaderboard | Wins |
| All-Time Crown of Chaos Points | CoC Points |
| All-Time Wordle Points | Wordle Points |
| All-Time Pet Points | Pet Points |
| All-Time Chess Points | Chess Points |
| All-Time Hnefatafl Points | Hnefatafl Points |
| All-Time Loot Reel Spins | Reel Spins |
| Monthly Most Active Chatters | Chat Points in the last 30 days |
| Monthly TreasureKey Hunt Ladder | Key hunt points this calendar month |
| Monthly Voter Leaderboard | Votes in the last 30 days |
| Monthly Bumper Leaderboard | Bumps in the last 30 days |
| Monthly FireStarters Leaderboard | FireStarts in the last 30 days |
| Monthly Fisher Leaderboard | Fishing Time in the last 30 days |
| Monthly Hunter Leaderboard | Hunting Time in the last 30 days |
| Monthly Scrap Collector Leaderboard | ScrapCollects in the last 30 days |
| Monthly CreditsPile Collector Leaderboard | CreditsCollects in the last 30 days |
| Monthly BuildingSupply Collector Leaderboard | BuildingSupplyCollects in the last 30 days |
| Monthly QuickBattler Leaderboard | QuickBattles in the last 30 days |
| Monthly Cooking Leaderboard | Cooks in the last 30 days |
| Monthly Shoppers Leaderboard | Credits Spent in the last 30 days |
| Monthly Dicers Leaderboard | Dice Score in the last 30 days |
| Monthly Expeditionary Leaderboard | Expedition Time in the last 30 days |
| Monthly Accelerator Leaderboard | Exp Gains in the last 30 days |
| Monthly Runes Pattern Winner Leaderboard | Wins in the last 30 days |
| Monthly Crown of Chaos Points | CoC Points in the last 30 days |
| Monthly Wordle Points | Wordle Points in the last 30 days |
| Monthly Pet Points | Pet Points in the last 30 days |
| Monthly Chess Points | Chess Points in the last 30 days |
| Monthly Hnefatafl Points | Hnefatafl Points in the last 30 days |
| Monthly Loot Reel Spins | Reel Spins in the last 30 days |

## Tips

- Monthly boards forget points after 30 days: keep playing to keep your place.
