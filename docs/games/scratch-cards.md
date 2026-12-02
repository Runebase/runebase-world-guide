---
title: "Scratch cards"
icon: guide/nav
nav_icon: "assets/icons/emoji/goldcard.webp"
---

# ![Scratch Card](../assets/icons/emoji/goldcard.webp){ .gi .gi-title width="64" height="64" loading="lazy" } Scratch cards

**Where to play:** Discord
{ .where-to-play }

`/scratchcard` in the scratch card channel. A card costs **one <span class="gi-m">![](../assets/icons/item/mystery-card.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Mystery Card](../items/keys-and-cards/cards-and-relics.md#mystery-card)</span>** (a scratch credit, from your pouch). Scratch all three fields, then **Collect**: the card pays its combination once. `/scratchcard` twice at the same moment with one Mystery Card deals one card; the other is told you have no Scratch Cards left.

- <span class="gi-m">![](../assets/icons/currency/runes.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[RUNES](../account/credits-and-runes.md#runes-prizes)</span> prizes are a share of the realm's RUNES wallet, sent to you as a tip. Other prizes go to your pouch, your basket or your experience (a <span class="gi-m">![](../assets/icons/item/gold-key.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Gold Key](../items/keys-and-cards/treasure-keys.md#gold-key)</span>, a <span class="gi-m">![](../assets/icons/item/runes-pattern-card.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Runes Pattern Card](../items/keys-and-cards/cards-and-relics.md#runes-pattern-card)</span>, a new Mystery Card…).
- **Scratch cards are dealt in every <span class="gi-m">🌍&nbsp;[realm](../account/realms.md)</span>** (every server the bot plays in), from the Mystery Cards of that server's pouch; their <span class="gi-m">![](../assets/icons/currency/runes.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[RUNES](../account/credits-and-runes.md#runes-prizes)</span> prizes come from **that server's own RUNES wallet** (the odds show them from it), and none when it's empty.
- No card is dealt without a Mystery Card, outside the scratch card channel, on a server whose admins haven't set a scratch card channel, or when you already have 100 cards open (the bot says so, and your Mystery Card is kept). Every refusal is told only to you.
- `/scratchcard` and **Scratch again** answer at once, even when the bot is busy: in the scratch card channel you see the bot thinking, then your card; a refusal replaces that with a note only you see.
- **Activities → Scratch Card** shows your Mystery Cards and the odds; **New Scratch Card** deals a card right there, to scratch and collect on the menu. Under a card you collected in the channel, **Scratch again** deals your next one (only yours: anyone else pressing it is told privately it isn't for them). When the menu can't deal a card (no Mystery Card left, 100 cards open, the tipbot offline, no scratch card channel on the server), only you are told why and your menu stays as it was.
- A card's buttons are its owner's: anyone else pressing them is told, only to them, that it isn't their card.
- A card waits for you when the bot restarts: scratch the rest and collect it afterwards; it pays once.
- If Hermes, the tipbot that pays the RUNES prizes, is offline (also when the bot can't read the realm's RUNES wallet), no card is dealt and your Mystery Card is kept: you're told "Hermes Is Offline". If it goes offline before you press **Collect**, or in the moment Collect is being paid, you are told (on the menu, or only you under a card in the channel), the card waits, and it pays once when Hermes is back.
- **When the realm's RUNES wallet holds 1 RUNES or less, cards are still dealt and collected:** the odds show the RUNES combinations as **no RUNES**, and such a card pays nothing, shown as **not paid: the realm's RUNES wallet is empty**.
- **The same in a server whose RUNES prizes aren't connected yet** (every server but the Runebase server, until after the update): the odds show the RUNES combinations as **no RUNES: RUNES prizes aren't connected in this server yet**, and such a card pays nothing, shown as **not paid**.
- A card pays once, also when it's shown twice (in the channel and in **Activities → Scratch Card**) or a field is clicked twice: a field scratches once, and a collected card pays nothing more (**Collect** on the menu for a card collected elsewhere says so on the menu, which keeps its buttons back; **Collect** under the card in the channel after you collected it on the menu says so on that card, with **Scratch again** while you have Mystery Cards).
- **Collect** pressed twice within 2 seconds, or **Scratch again** more than twice in 3 seconds: the extra click gets a private **Slow down!**, and the card still pays once.
- **Collect** before all three fields are scratched tells you to scratch them first (on the menu, or only you under a card in the channel).
- The result shows the prize with the combination's chance per card, as in the table below. Every combination is played in the tests and pays exactly what it shows.
- A prize your pouch has no room for isn't paid, and the result says so. FRE and AES give one of each key: a key whose pouch is full isn't paid, the others are, and the result names each key.
- If something goes wrong while you collect, scratch or get a card, you are told (on the menu, or only you under a card in the channel), nothing is spent or paid, and the card waits for you: collect or scratch again. In the menu, no Mystery Card or 100 open cards are said on the menu too.

<span class="gi-m">![](../assets/icons/item/mystery-card.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Mystery Cards](../items/keys-and-cards/cards-and-relics.md#mystery-card)</span> come from the <span class="gi-m">![](../assets/icons/building/party-store.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Party Store](../account/buildings.md#what-each-building-does)</span>, <span class="gi-m">![](../assets/icons/game/heists.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[heists](heists-and-clans/index.md)</span>, <span class="gi-m">![](../assets/icons/emoji/bronzekey.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[chests](treasure-chests.md)</span>, <span class="gi-m">🎰&nbsp;[Loot Reels](loot-reels.md)</span>, <span class="gi-m">🗝️&nbsp;[treasure key](piles-and-key-hunt.md)</span> finds (the 6th Bronze, 4th Silver or 2nd Gold Key within 4 hours of your first of that kind) and other prize tables. The HUG combination pays a Mystery Card and 1 experience (the table below).

| Three of | Prize | Chance per card |
|---|---|---|
| BAG | ![RUNES](../assets/icons/currency/runes.webp){ .gi .gi-inline width="24" height="24" loading="lazy" } 0.44% of the realm's RUNES wallet | 0.00218% |
| ZOD | ✨ 750 experience | 0.00435% |
| OHM | ✨ 200 experience | 0.0435% |
| FAL | ✨ 115 experience | 0.087% |
| SOL | ✨ 45 experience | 0.653% |
| RAL | ✨ 8 experience | 2.18% |
| EOH | ![Gold Key](../assets/icons/item/gold-key.webp){ .gi .gi-inline width="24" height="24" loading="lazy" } 1 [Gold Key](../items/keys-and-cards/treasure-keys.md#gold-key) | 0.435% |
| FEH | ![Silver Key](../assets/icons/item/silver-key.webp){ .gi .gi-inline width="24" height="24" loading="lazy" } 1 [Silver Key](../items/keys-and-cards/treasure-keys.md#silver-key) | 0.87% |
| GAL | ![Bronze Key](../assets/icons/item/bronze-key.webp){ .gi .gi-inline width="24" height="24" loading="lazy" } 1 [Bronze Key](../items/keys-and-cards/treasure-keys.md#bronze-key) | 1.31% |
| FRE | 2 of each key (<span class="gi-m">![](../assets/icons/item/bronze-key.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Bronze](../items/keys-and-cards/treasure-keys.md#bronze-key)</span>, <span class="gi-m">![](../assets/icons/item/silver-key.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Silver](../items/keys-and-cards/treasure-keys.md#silver-key)</span>, <span class="gi-m">![](../assets/icons/item/gold-key.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Gold](../items/keys-and-cards/treasure-keys.md#gold-key)</span>) | 0.218% |
| AES | 1 of each key (<span class="gi-m">![](../assets/icons/item/bronze-key.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Bronze](../items/keys-and-cards/treasure-keys.md#bronze-key)</span>, <span class="gi-m">![](../assets/icons/item/silver-key.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Silver](../items/keys-and-cards/treasure-keys.md#silver-key)</span>, <span class="gi-m">![](../assets/icons/item/gold-key.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Gold](../items/keys-and-cards/treasure-keys.md#gold-key)</span>) | 0.435% |
| JIL | ![Runes Pattern Card](../assets/icons/item/runes-pattern-card.webp){ .gi .gi-inline width="24" height="24" loading="lazy" } 3 [Runes Pattern Card](../items/keys-and-cards/cards-and-relics.md#runes-pattern-card) | 0.218% |
| BAR | ![Runes Pattern Card](../assets/icons/item/runes-pattern-card.webp){ .gi .gi-inline width="24" height="24" loading="lazy" } 2 [Runes Pattern Card](../items/keys-and-cards/cards-and-relics.md#runes-pattern-card) | 0.87% |
| BEL | ![Runes Pattern Card](../assets/icons/item/runes-pattern-card.webp){ .gi .gi-inline width="24" height="24" loading="lazy" } 1 [Runes Pattern Card](../items/keys-and-cards/cards-and-relics.md#runes-pattern-card) | 2.18% |
| CHS | ![Chaos Relic](../assets/icons/item/chaos-relic.webp){ .gi .gi-inline width="24" height="24" loading="lazy" } 3 [Chaos Relic](../items/keys-and-cards/cards-and-relics.md#chaos-relic) | 0.87% |
| LIR | ![Mystery Card](../assets/icons/item/mystery-card.webp){ .gi .gi-inline width="24" height="24" loading="lazy" } 2 [Mystery Card](../items/keys-and-cards/cards-and-relics.md#mystery-card) | 3.48% |
| HUG | ![Mystery Card](../assets/icons/item/mystery-card.webp){ .gi .gi-inline width="24" height="24" loading="lazy" } 1 [Mystery Card](../items/keys-and-cards/cards-and-relics.md#mystery-card) and 1 experience | 6.53% |
| BER | ![RUNES](../assets/icons/currency/runes.webp){ .gi .gi-inline width="24" height="24" loading="lazy" } 0.0533% of the realm's RUNES wallet | 0.00435% |
| EIR | ![RUNES](../assets/icons/currency/runes.webp){ .gi .gi-inline width="24" height="24" loading="lazy" } 0.0023% of the realm's RUNES wallet | 3.48% |
| ELD | ![RUNES](../assets/icons/currency/runes.webp){ .gi .gi-inline width="24" height="24" loading="lazy" } 0.0015% of the realm's RUNES wallet | 10.88% |
| SAS | ![RUNES](../assets/icons/currency/runes.webp){ .gi .gi-inline width="24" height="24" loading="lazy" } 0.00093% of the realm's RUNES wallet | 21.76% |
| RUN | ![RUNES](../assets/icons/currency/runes.webp){ .gi .gi-inline width="24" height="24" loading="lazy" } 0.00053% of the realm's RUNES wallet | 43.51% |

