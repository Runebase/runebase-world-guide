---
title: "Dice"
icon: guide/nav
nav_icon: "assets/icons/emoji/diceroll.webp"
---

# ![Dice](../assets/icons/emoji/diceroll.webp){ .gi .gi-title width="64" height="64" loading="lazy" } Dice

**Where to play:** Discord
{ .where-to-play }

A quick game of luck: roll two dice for experience, a <span class="gi-m">![](../assets/icons/currency/runes.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[RUNES](../account/credits-and-runes.md#runes-prizes)</span> prize and a prize draw.

`/roll` in the dice channel. A roll pays **experience by the sum you roll** (the rarer the sum, the more), a **RUNES prize** tipped to you (also by the sum), and **one** prize draw from the dice prize table (below). Then the dice wait **2 hours** (the bot tells you when you can roll again); after that you roll again and are paid again. <!-- The cooldown is production's; the tests run with 5 seconds. -->

- The RUNES prize is a share of the realm's RUNES wallet at the moment you roll, the percentage in the table below for your sum: with 1,000,000 RUNES in the wallet, a 7 pays 1.6 RUNES and a double six 9.6 RUNES.
- Each <span class="gi-m">🌍&nbsp;[realm](../account/realms.md)</span> has its own dice: a roll in one server doesn't start the cooldown in another, each posts its results in its own dice channel, and each server's dice menu shows your last roll there.
- A server whose admins haven't set a dice channel (or whose dice channel is gone from the server): the dice roll and pay as anywhere else (`/roll`, the dice menu and the **Roll Dice** button), and the result is shown only to you: there's no channel to post it in.
- Every roll's result has a **Roll Dice** button: anyone can press it to roll their own dice (during your cooldown it rolls nothing and tells you, privately, when you can roll again). You can also roll from `/start` → **Activities** → **Dice**.
- A roll outside the dice channel answers you privately and posts the result in the dice channel. That's true of the **Roll Dice** button too: pressed outside the dice channel (under a result only you see), it rolls privately and posts in the dice channel, and when it can't roll (your cooldown, the tipbot offline) only you see why: nothing appears in the channel, not even for a moment. `/roll` outside the dice channel refuses the same way.
- If Hermes, the tipbot that pays the RUNES prizes, is offline, the roll says so ("Hermes Is Offline": nothing was spent, try again in a few minutes), only to you, and nothing changes; also when the bot can't read the realm's RUNES wallet (it lost Hermes for over a minute, or Hermes lists no RUNES wallet for the realm, or one without its balance), and when Hermes doesn't answer at all (the roll shows "thinking…" for about 10 seconds, then says Hermes is offline); and when the bot loses the realm's RUNES wallet in the moment between its check and the roll itself (nothing is rolled, the same words).
- **When the realm's RUNES wallet holds 1 RUNES or less, the dice still roll:** you get the experience and the prize draw, and the cooldown starts, but no RUNES. The result shows the RUNES prize as **not paid: the realm's RUNES wallet is empty**, its table shows no RUNES, and the dice menu says rolls pay no RUNES for now.
- **The same in a server whose RUNES prizes aren't connected yet** (every server but the Runebase server, until after the update): the dice roll and pay everything but RUNES, shown as **not paid: RUNES prizes aren't connected in this server yet**, and the dice menu says so.
- Two rolls at the same moment: one is paid, the other gets the cooldown, also from two devices (`/roll` and the dice menu).
- The cooldown survives a restart of the bot, and the dice menu always counts down to the time a roll would be refused until. It ends to the second: a roll a second before its end is refused, a roll at its end rolls.
- The **dice leaderboards** count each roll's dice score.
- If something goes wrong while rolling (a database problem), you're told **Something went wrong while rolling dice.**, on your dice menu or privately under a roll, and nothing is paid or spent: no cooldown starts and no rank change is announced, so you can roll again at once. If Discord loses the bot's answer to a roll, the roll still counts and is paid once.
- In the rarest case, the database saves your roll but its answer to the bot is lost on the way: you're told it went wrong, yet the roll counts (its experience, prize and cooldown are yours). What the bot does after a roll waits instead: the result isn't posted, and a rank you reached is given with your next experience (without a "Level Up!" post). The RUNES prize is tipped to you all the same, once, at once or within a few minutes ([a tip is never sent twice](../account/credits-and-runes.md#runes-prizes)).

| Sum of the two dice | Chance | Experience | RUNES prize (% of the realm's RUNES wallet) | Dice score |
|---|---|---|---|---|
| 2 | 2.78% | 27 | 0.00096% | 6 |
| 3 | 5.56% | 14 | 0.00048% | 5 |
| 4 | 8.33% | 9 | 0.00032% | 4 |
| 5 | 11.11% | 7 | 0.00024% | 3 |
| 6 | 13.89% | 5 | 0.000192% | 2 |
| 7 | 16.67% | 5 | 0.00016% | 1 |
| 8 | 13.89% | 5 | 0.000192% | 2 |
| 9 | 11.11% | 7 | 0.00024% | 3 |
| 10 | 8.33% | 9 | 0.00032% | 4 |
| 11 | 5.56% | 14 | 0.00048% | 5 |
| 12 | 2.78% | 27 | 0.00096% | 6 |

Prize tables are without utilities: a <span class="gi-m">🪓&nbsp;[Wood Axe](expeditions.md#utilities-wood-axe-skinning-knife-mining-pick)</span>, <span class="gi-m">🔪&nbsp;[Skinning Knife](expeditions.md#utilities-wood-axe-skinning-knife-mining-pick)</span> or <span class="gi-m">⛏️&nbsp;[Mining Pick](expeditions.md#utilities-wood-axe-skinning-knife-mining-pick)</span> raises the scrap rows, 0.05 points a level (a Skinning Knife at level 40: <span class="gi-m">![](../assets/icons/item/leather-scrap.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Leather Scrap](../items/materials/scrap.md#leather-scrap)</span> 27%). The rows add up to 98.5%, so together your utilities can add 1.5 points before the last row, <span class="gi-m">![](../assets/icons/item/wood-scrap.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Wood Scrap](../items/materials/scrap.md#wood-scrap)</span>, reaches 100%; past that, raising one scrap takes from Wood Scrap. `/loottables` shows the chances for you, utilities included.

| Prize | Chance per roll |
|---|---|
| ![Credits](../assets/icons/currency/credits.webp){ .gi .gi-inline width="24" height="24" loading="lazy" } 1 to 15 credits | 8% |
| ![Runes Pattern Card](../assets/icons/item/runes-pattern-card.webp){ .gi .gi-inline width="24" height="24" loading="lazy" } 1 [Runes Pattern Card](../items/keys-and-cards/cards-and-relics.md#runes-pattern-card) | 1% |
| ![Nail](../assets/icons/item/nail.webp){ .gi .gi-inline width="24" height="24" loading="lazy" } 1 [Nail](../items/materials/building-supplies.md#nail) | 2% |
| ![Rope](../assets/icons/item/rope.webp){ .gi .gi-inline width="24" height="24" loading="lazy" } 1 [Rope](../items/materials/building-supplies.md#rope) | 0.5% |
| ![Engraving Tool](../assets/icons/item/engraving-tool.webp){ .gi .gi-inline width="24" height="24" loading="lazy" } 1 [Engraving Tool](../items/materials/hack-and-slash-crafting-materials.md#engraving-tool) | 3.5% |
| ![Chaos Relic](../assets/icons/item/chaos-relic.webp){ .gi .gi-inline width="24" height="24" loading="lazy" } 10 [Chaos Relic](../items/keys-and-cards/cards-and-relics.md#chaos-relic) | 5% |
| ![Common Pet Token](../assets/icons/item/common-pet-token.webp){ .gi .gi-inline width="24" height="24" loading="lazy" } 1 [Common Pet Token](../items/pet-items/pet-tokens.md#common-pet-token) | 1% |
| 1 <span class="gi-m">📦&nbsp;[Pet Token](../items/pet-items/pet-tokens.md)</span> (Uncommon, Rare, Epic, Legendary, Mythical) | 0.5% each |
| ![Leather Scrap](../assets/icons/item/leather-scrap.webp){ .gi .gi-inline width="24" height="24" loading="lazy" } 1 [Leather Scrap](../items/materials/scrap.md#leather-scrap) | 25% |
| ![Metal Scrap](../assets/icons/item/metal-scrap.webp){ .gi .gi-inline width="24" height="24" loading="lazy" } 1 [Metal Scrap](../items/materials/scrap.md#metal-scrap) | 25% |
| ![Wood Scrap](../assets/icons/item/wood-scrap.webp){ .gi .gi-inline width="24" height="24" loading="lazy" } 1 [Wood Scrap](../items/materials/scrap.md#wood-scrap) | 25% |
| nothing | 1.5% |

## Tips

- Roll the dice whenever the cooldown is over: every roll pays experience, and a RUNES prize while the realm's RUNES wallet holds more than 1 RUNES.
