---
title: "Chat points"
icon: guide/nav
nav_emoji: "🗣️"
---

# 🗣️ Chat points

You earn experience and prizes just by talking in the server.

- A message counts as a **chat point** when it has **5 or more words of at least 4 characters** that weren't in your last counted message. Short or repeated messages earn nothing. The same message sent twice at once counts once.
- Your **6th chat point within 12 hours** pays **12 experience** and a roll on the chat prize table, once, announced in the experience channel with your name. Later messages in those 12 hours only count chat points. When the 12 hours are over, a new round starts and pays again at its 6th point (always: before the update, a round that ended just as a message counted could stay open for good, and that player never earned the 12 experience again).
- **40 chat points in the last 30 days** make you an active chatter (a role); it goes again when old points drop out of the 30 days, also when they drop out while the bot is offline (the role goes at its next start). A restart of the bot, even one in the middle of your message, never takes a chat point off early or counts it twice.
- Chat points count on the chatter <span class="gi-m">🏅&nbsp;[leaderboards](leaderboards.md)</span>.
- A message the bot's database couldn't count (a hiccup) counts nothing; your next one counts as usual.
- In a server without an experience channel, chat points and their prizes count all the same, unannounced.
- In a server without the active and inactive chatter roles, chat points and their prizes count all the same; 40 in 30 days just gives no role there (before the update such a server counted no chat points at all).

The prize table is without utilities (a <span class="gi-m">🪓&nbsp;[Wood Axe](../games/expeditions.md#utilities-wood-axe-skinning-knife-mining-pick)</span>, <span class="gi-m">🔪&nbsp;[Skinning Knife](../games/expeditions.md#utilities-wood-axe-skinning-knife-mining-pick)</span> or <span class="gi-m">⛏️&nbsp;[Mining Pick](../games/expeditions.md#utilities-wood-axe-skinning-knife-mining-pick)</span> raises the scrap rows). A payout rolls its table once and pays at most one row, so the chances add up to at most 100%. The scrap rows come last: a utility makes them likelier and never takes anything from the other prizes (<span class="gi-m">![](../assets/icons/item/rope.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Rope](../items/materials/building-supplies.md#rope)</span>, <span class="gi-m">![](../assets/icons/item/nail.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Nail](../items/materials/building-supplies.md#nail)</span>, the pet tokens and the credits keep their chances at every utility level). This table adds up to exactly 100%, so from the first utility level the last scrap row, <span class="gi-m">![](../assets/icons/item/wood-scrap.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Wood Scrap](../items/materials/scrap.md#wood-scrap)</span>, gives up what the other two gain. `/loottables` shows each prize's real chance for you. Every row of this table is played in the tests and pays exactly what it shows.

| Prize | Chance per payout |
|---|---|
| ![Credits](../assets/icons/currency/credits.webp){ .gi .gi-inline width="24" height="24" loading="lazy" } 1 to 8 credits | 24.1% |
| ![Runes Pattern Card](../assets/icons/item/runes-pattern-card.webp){ .gi .gi-inline width="24" height="24" loading="lazy" } 1 [Runes Pattern Card](../items/keys-and-cards/cards-and-relics.md#runes-pattern-card) | 5% |
| ![Chaos Relic](../assets/icons/item/chaos-relic.webp){ .gi .gi-inline width="24" height="24" loading="lazy" } 1 [Chaos Relic](../items/keys-and-cards/cards-and-relics.md#chaos-relic) | 5% |
| ![Common Pet Token](../assets/icons/item/common-pet-token.webp){ .gi .gi-inline width="24" height="24" loading="lazy" } 1 [Common Pet Token](../items/pet-items/pet-tokens.md#common-pet-token) | 1% |
| 1 <span class="gi-m">📦&nbsp;[Pet Token](../items/pet-items/pet-tokens.md)</span> (Uncommon, Rare, Epic, Legendary, Mythical) | 0.5% each |
| ![Nail](../assets/icons/item/nail.webp){ .gi .gi-inline width="24" height="24" loading="lazy" } 1 [Nail](../items/materials/building-supplies.md#nail) | 2% |
| ![Rope](../assets/icons/item/rope.webp){ .gi .gi-inline width="24" height="24" loading="lazy" } 1 [Rope](../items/materials/building-supplies.md#rope) | 0.4% |
| ![Leather Scrap](../assets/icons/item/leather-scrap.webp){ .gi .gi-inline width="24" height="24" loading="lazy" } 1 [Leather Scrap](../items/materials/scrap.md#leather-scrap) | 20% |
| ![Metal Scrap](../assets/icons/item/metal-scrap.webp){ .gi .gi-inline width="24" height="24" loading="lazy" } 1 [Metal Scrap](../items/materials/scrap.md#metal-scrap) | 20% |
| ![Wood Scrap](../assets/icons/item/wood-scrap.webp){ .gi .gi-inline width="24" height="24" loading="lazy" } 1 [Wood Scrap](../items/materials/scrap.md#wood-scrap) | 20% |

A player banned from the bot earns no chat points (and so no prize or role from them) while banned. Nor does anyone in a server banned from the bot: chatting there counts nothing (no chat point, no 12-hour round, no prize, no role) until the ban is lifted, and counts again from the next message after it. A channel banned from the bot is only a channel where the bot's commands are refused: chatting there counts as anywhere.

## Spam control

From your **5th message within a minute** you get a warning; at the **8th** you're timed out for a day. Only the messages of the last minute count, by when you wrote them: a conversation at an ordinary pace, a message every 55 seconds say, is never warned (before the update your fifth message in a row was, when each came within a minute of the one before), nor are messages that reach the bot together after Discord kept them from it for a while. What Discord posts itself in your name (you pinned a message, boosted the server, joined) doesn't count, only what you write. A server's admins can set other numbers. Admins are exempt.

## Tips

- Talk in full sentences: five real words of four letters or more make a chat point.
