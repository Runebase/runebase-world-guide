---
title: "Heists and clans"
icon: guide/nav
nav_icon: "assets/icons/game/heists.webp"
---

# Heists and clans

**Where to play:** Discord
{ .where-to-play }

![Runebase Heisting](../../assets/icons/header/heists.webp){ .gi .gi-banner width="320" height="182" loading="lazy" }

In a heist you steal **experience** from another player, not credits. Buffs, gear, pets, a building and a clan change the odds. Every heist counts on a monthly ladder; its best players win a role, and the ladder can pay <span class="gi-m">![](../../assets/icons/currency/runes.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[RUNES](../../account/credits-and-runes.md#runes-prizes)</span> prizes.

**Where:** `/heist` (pick the player and one of its attack types: any other is refused, privately, and nothing is spent), or `/start` → **Activities** → **Heist** for the heist menu (joining, buffs, gear, clans, the attack guide). `/heistboard` shows the ladders, `/browseclans` lists the clans.

## Joining and leaving

- **Join** from the heist menu (**Join** → **Confirm join**). You need a minimum amount of experience, which the menu shows ("You need at least … experience to join the heist games!"). Only players who joined can heist and be heisted.
- If your experience drops below that minimum after a heist, you lose your place in the heist game.
- **Leaving puts you in a protective bubble:** nobody can heist you, and you can't heist. The bubble has limits:

| Rule | Limit |
|---|---|
| Leaving the heist (a bubble), per calendar month | 3 |
| Earliest bubble after joining | 2 days |
| No bubble in the last days of the month | 3 days |
| Waiting time to rejoin after bubble 1 of the month | 24 hours |
| Waiting time to rejoin after bubble 2 of the month | 48 hours |
| Registering a clan | 15,000 credits |
| Members in a clan | at most 5 |
| Accepted joins per clan per month | at most 10 |

- After your **3rd** bubble of a month you can't rejoin until the next month begins: the heist menu's join button stays locked, and `/rolepanel` (the public panel) refuses privately.
- Joining stays open in the month's last 3 days; only leaving is closed then.
- Left in an earlier month, or lost your place to low experience? You can rejoin right away once you have enough experience again, also in a new month. Every rejoin starts a new week (see below) and a new 2-day stay, however you lost the role.
- `/rolepanel` (the heist role's Earn or Remove button) does the same: leaving within 2 days of joining, or rejoining before the wait is over, is refused with the time you can: privately under the public role panel, on the heist menu from its join and leave screens.
- **Confirm join** and **Confirm leave** act once: pressed twice, or from a screen opened before the other, the second says you're already in the heist games (or already left them), and a leave counts one bubble.
- A join or leave the bot was stopped in the middle of (a restart) is finished when it starts again: you're in the heist, or out of it, as your join or leave was recorded.
- If Discord doesn't let the bot change your heist role (the bot is missing a permission), your join or leave still counts and the screen says so: a leave puts you in your bubble (nobody can heist you, you can't heist, and the bubble counts), and the bot takes the role off when it next starts; after a join it gives you the role then, and until then you can't heist or be heisted.
- Left, but the role is still on you that way? An attack tells you that you left the heist games. **Leave** again (the heist menu, or `/rolepanel`) takes the leftover role off at once: no second bubble and no 2 days' wait. If Discord still doesn't let the bot take it off, the screen says so: no bubble is counted, and the bot takes the role off when it next starts. Before the update the leaver could still attack, and the second Leave waited 2 days and counted another bubble.
- On a server whose heist role was taken off its role panel or deleted in Discord, every heist button (Attack, Join or Leave and their confirmation, MímisBrunnr, Tactical Shift, Back to Heist Menu) says heists aren't set up on the server, and nothing changes; an eye sacrificed at the moment the role goes is still said above it. Clans still list and show their details there, without Request to Join.
- Heist buttons on another player's screen aren't yours: pressing one tells you so, privately, and changes nothing.
- Being heisted is no bubble: you stay in the heist, protected only by the 6 hits a day.
- **A week without an attack and you leave the heist:** 7 days after you join, and 7 days after each of your attacks, you're out of the heist if you haven't attacked since (being heisted doesn't count). It isn't a bubble: you can rejoin at once, and from your rejoin you have a new week. The heist channel names the players who left.

## Energy and hits

- You have **3 heist energy** a day, and you can be heisted **6 times** a day. Both refill at 00:00 UTC, when the bot's midnight refill runs (a few seconds after midnight it may still count the old day). A heist counts on the ladder of the month it's made in: 23:59:59 on the last day is that month, 00:00:00 on the 1st the new one.
- An attack costs 1 energy (unless you recover it: [one heist](attacks-and-defence/index.md#one-heist)). Every heist on you uses one of your 6 daily hits, also a blocked one.
- **Mímisbrunnr** (in the heist menu): sacrifice an eye, once a month, to refill your heist energy and your daily hits. It costs nothing else (experience, credits, buffs and your score stay as they are), counts for your clan too, and is told in the heist channel. It's closed in the last 3 days of the month, from their first second. Once the eye is given, the menu's MímisBrunnr (1/1) is off, and the well opened from an older menu has no Confirm. A second eye the same month, or one from outside the heist, is refused on the heist menu; a double click takes one eye; an eye that can't be taken (the bot's database failing) changes nothing and the menu says so: it's still yours to give. So is one from a player who left the heist while Discord didn't let the bot take the heist role off (the role is left over): the well takes no eye from them until they join again.

A heist is refused, and nothing changes, when you're out of energy, when you target yourself, a bot, a player in a bubble or who never joined, a player who left the server, a player banned from the bot ("can no longer play"), a player already hit 6 times today, or a member of your own clan; also when the player bubbles or leaves the server while your heist is starting, and when the heist would pay you more than 15,000 experience at once (with a big backlog of heist quests: see <span class="gi-m">![](../../assets/icons/emoji/quest.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[quests](../../account/quests.md)</span>). If you haven't joined, `/heist` tells you heists aren't enabled for you; on a server not set up for heists (no heist role, or no heist channel for the heists' log), it says so. Every refusal is private, also from the heist menu's attack guide. A double click on the guide's Attack button attacks once: the second click is told the attack was already made.

A member who holds the heist role but has never played on the server (a server admin gave them the role) can be heisted with `/heist` on the first try: the bot opens their account first, with the starting Anchovies every new player gets. Having no experience yet, they lose the heist role right after, like anyone heisted below its minimum. The attack guide's victim picker shows them as their new account would be (every heist number 0, 3/3 energy, 0/6 hits) with an **Attack** button, as any player: looking opens nothing, and the account is opened when you attack. Clicked twice at once, it opens one account and makes one heist.

Many heists at the same moment (a busy start of the month, when everyone's first heist of the month opens their ladder row) can make a heist wait a few seconds longer while the bot sorts them out; each one happens once, its energy, hit and experience counted once.

The buttons under every heist log (Heist, the monthly ladders, Legend) work for anyone and answer only the one who clicks.

## In this section

| Page | What you'll find |
|---|---|
| <span class="gi-m">🗡️&nbsp;[Attacks and defence](attacks-and-defence/index.md)</span> | one heist step by step, the attack types, blocks, counter-attacks, deflections, the heist's prize |
| <span class="gi-m">💪&nbsp;[Buffs](buffs/index.md)</span> | charges, super buffs, earned buffs, a page per buff |
| <span class="gi-m">🛡️&nbsp;[Gear](gear/index.md)</span> | slots, Tactical Shift, a page per item |
| <span class="gi-m">⚡&nbsp;[Clans](clans.md)</span> | registering, joining, leading a clan |
| <span class="gi-m">🏆&nbsp;[The ladder](ladder.md)</span> | the heist score, the monthly ladders, roles and RUNES prizes |

## Tips

- Every charge that applies to your side is used on every heist: eat buffs for the heists you're about to do.
- A clan protects you (1 less experience lost) and keeps clanmates from heisting you.
- Super buffs are limited to 5 a month.
