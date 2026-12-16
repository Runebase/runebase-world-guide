---
title: "Bumps"
icon: guide/nav
nav_emoji: "⛰️"
---

# ⛰️ Bumps

Bump the server with Disboard's `/bump` (or Discord Home's). The bumper gets **10 experience**, a roll on the bump prize table and the **bumper role for 2 hours**, announced in the experience channel.

- Your bumper role follows your 2 hours: if the bot was down when you bumped, or giving you the role failed, its role check (at the bot's start and at set times every day) gives it to you for what's left of them and says how long; once they're over, the check takes it back.
- A server can be bumped **once every 2 hours on each bump service** (Disboard, Discord Home): a `/bump` answered in that window pays nobody, and the bot says the server was already bumped. Disboard's own "Please wait another N minutes" never pays, also in the last seconds of its 2 hours.
- A player banned from the bot gets nothing for a bump (no experience, prize or role); their bump still starts the server's 2 hours. The same for every bump of a server banned from the bot: nobody is paid, and the bump still starts the server's 2 hours.
- Two members' bumps answered at the same moment pay only one of them.
- The bumper role is taken back when its 2 hours are over (also across a bot restart). In a server that gives one role for both bump services, it stays while either of your bumps' 2 hours runs, and goes with the last.
- In a server that hasn't set an experience channel, a bump pays all the same (the experience, the prize, the role); only the announcement is left out, and the role is still taken back when its time is over.
- In a server that hasn't set the bumper role (or whose role was deleted), a bump pays all the same (the experience, the prize, the boards) and is announced; only the role is left out.

The prize table is without utilities (a <span class="gi-m">🪓&nbsp;[Wood Axe](../games/expeditions.md#utilities-wood-axe-skinning-knife-mining-pick)</span>, <span class="gi-m">🔪&nbsp;[Skinning Knife](../games/expeditions.md#utilities-wood-axe-skinning-knife-mining-pick)</span> or <span class="gi-m">⛏️&nbsp;[Mining Pick](../games/expeditions.md#utilities-wood-axe-skinning-knife-mining-pick)</span> raises the scrap rows). A payout rolls its table once and pays at most one row, so the chances add up to at most 100%. The scrap rows come last: a utility makes them likelier and never takes anything from the other prizes (the <span class="gi-m">![](../assets/icons/item/engraving-tool.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Engraving Tool](../items/materials/hack-and-slash-crafting-materials.md#engraving-tool)</span>, the <span class="gi-m">![](../assets/icons/item/chaos-relic.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Chaos Relic](../items/keys-and-cards/cards-and-relics.md#chaos-relic)</span>, the pet tokens and the credits keep their chances at every utility level); past 100% the last scrap row, <span class="gi-m">![](../assets/icons/item/wood-scrap.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Wood Scrap](../items/materials/scrap.md#wood-scrap)</span>, gives up what the other two gain. `/loottables` shows each prize's real chance for you. Every row of this table is played in the tests and pays exactly what it shows.

| Prize | Chance per bump |
|---|---|
| ![Credits](../assets/icons/currency/credits.webp){ .gi .gi-inline width="24" height="24" loading="lazy" } 5 to 15 credits | 8% |
| ![Nail](../assets/icons/item/nail.webp){ .gi .gi-inline width="24" height="24" loading="lazy" } 1 [Nail](../items/materials/building-supplies.md#nail) | 2% |
| ![Rope](../assets/icons/item/rope.webp){ .gi .gi-inline width="24" height="24" loading="lazy" } 1 [Rope](../items/materials/building-supplies.md#rope) | 0.4% |
| ![Common Pet Token](../assets/icons/item/common-pet-token.webp){ .gi .gi-inline width="24" height="24" loading="lazy" } 1 [Common Pet Token](../items/pet-items/pet-tokens.md#common-pet-token) | 1% |
| 1 <span class="gi-m">📦&nbsp;[Pet Token](../items/pet-items/pet-tokens.md)</span> (Uncommon, Rare, Epic, Legendary, Mythical) | 0.5% each |
| ![Chaos Relic](../assets/icons/item/chaos-relic.webp){ .gi .gi-inline width="24" height="24" loading="lazy" } 1 [Chaos Relic](../items/keys-and-cards/cards-and-relics.md#chaos-relic) | 5% |
| ![Engraving Tool](../assets/icons/item/engraving-tool.webp){ .gi .gi-inline width="24" height="24" loading="lazy" } 1 [Engraving Tool](../items/materials/hack-and-slash-crafting-materials.md#engraving-tool) | 8% |
| ![Leather Scrap](../assets/icons/item/leather-scrap.webp){ .gi .gi-inline width="24" height="24" loading="lazy" } 1 [Leather Scrap](../items/materials/scrap.md#leather-scrap) | 24.35% |
| ![Metal Scrap](../assets/icons/item/metal-scrap.webp){ .gi .gi-inline width="24" height="24" loading="lazy" } 1 [Metal Scrap](../items/materials/scrap.md#metal-scrap) | 24.35% |
| ![Wood Scrap](../assets/icons/item/wood-scrap.webp){ .gi .gi-inline width="24" height="24" loading="lazy" } 1 [Wood Scrap](../items/materials/scrap.md#wood-scrap) | 24.35% |
| nothing | 0.05% |

## Tips

- Bump when the 2-hour window is over: only the first bump in a window pays.
