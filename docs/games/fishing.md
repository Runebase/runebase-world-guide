---
title: "Fishing"
icon: guide/nav
nav_icon: "assets/icons/emoji/fishin.webp"
---

# ![Fish](../assets/icons/emoji/fishin.webp){ .gi .gi-title width="64" height="64" loading="lazy" } Fishing

**Where to play:** Discord
{ .where-to-play }

An idle activity: you spend energy, wait while your trip runs, and come back to a catch. Fishing fills your basket with fish for <span class="gi-m">![](../assets/icons/emoji/unstartedcampfire.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[cooking](cooking.md)</span>. <span class="gi-m">🏹&nbsp;[Hunting](hunting.md)</span> and <span class="gi-m">🧭&nbsp;[expeditions](expeditions.md)</span> work the same way.

**Where:** `/fish` goes on a one-energy trip straight away. `/start` → **Activities** → **Fish** lets you pick how much energy to spend, and holds the crafting, equipment and buff menus.

## How a trip works

1. You choose how much energy to spend. Each energy is **10 seconds** of trip.
2. While the trip runs you're busy: you can't start another fishing trip, hunt or expedition until it's over (the bot tells you that you're already busy and until when: privately after `/fish`, on the menu after its button).
3. Every second of the trip is one roll for a catch, and one roll on the trip's extra prizes (scrap, pet items, tokens and more; the table is at the end of this page).
   - Each scrap found is its own prize: when your pouch is full, the scrap that still fits is paid and the rest isn't. The result lists what was paid and, apart, what your pouch had no room for (**Unable to loot Pouch full**); **Today's loot** on the fishing menu counts only what was paid (with the trips' experience and quest rewards).
4. At the end you get your catch, your experience and your quest progress, and the trip counts on the leaderboards.

A trip pays exactly once. Clicking twice, or using two devices, starts one trip and spends the energy once. If the bot restarts during your trip, the trip is finished once its time is up (within a few minutes after, if the bot came back before the end; at once if it came back after), and paid once. If something goes wrong just as your trip finishes (the bot can't save it), the menu says so: the trip isn't lost, and the bot finishes and pays it within a few minutes, once (if it keeps going wrong, at the bot's next start). If the bot finishes it at the very moment your own trip does, it's still paid once, and your menu says the trip was already completed.

## Energy

| Activity | Energy each day | Most energy | Seconds per energy |
|---|---|---|---|
| Fishing | 10 + Fishing Club level | 22 (level 12, rank 96) | 10 (+2 per Fishing Beer) |

- Energy refills at **00:00 UTC** every day. The refill sets your energy to the day's full amount; it doesn't add to what you had left.
- A trip that runs over midnight still pays once.
- **Out of fishing energy?** A **<span class="gi-m">![](../assets/icons/item/pan-fried-trout-with-lemon-and-dill.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Pan-Fried Trout with Lemon and Dill](../items/consumables/fish-dishes.md#pan-fried-trout-with-lemon-and-dill)</span>** pays for one more energy of fishing. It's only used for the energy your daily energy doesn't cover, never while you still have energy. Without one, the trip doesn't start and nothing is spent: `/fish` tells you so privately, with your fishing menu (your energy, when it refills), and a **Go Fishing** button on a menu from earlier tells you privately and leaves the menu as it was.

## Experience, quests and leaderboards

A fishing trip pays **1 experience per energy**: a 10-energy trip pays 10.

Trips also move your <span class="gi-m">![](../assets/icons/emoji/quest.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[quests](../account/quests.md#every-quest)</span>: the Fishing quest counts the energy you spend, and the quest for each fish counts what you catch of it (Fishing - Cod counts your <span class="gi-m">![](../assets/icons/item/cod.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[cod](../items/ingredients/fish.md#cod)</span>). A quest that reaches its goal completes on its own and pays its reward once.

The fishing leaderboards count the seconds of your trips (beer seconds included).

## Rods

You craft them in the **Fish** menu (**Craft Fishing Pole**) for scrap from your pouch. You can own one of each. Without one, you only catch <span class="gi-m">![](../assets/icons/item/anchovy.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Anchovy](../items/ingredients/fish.md#anchovy)</span>.

| Item | Crafting cost (wood / metal / leather scrap) | Catches, chance each second |
|---|---|---|
| ![no rod](../assets/icons/activity-gear/no-rod.webp){ .gi .gi-inline width="24" height="24" loading="lazy" } no rod | – | <span class="gi-m">![](../assets/icons/item/anchovy.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Anchovy](../items/ingredients/fish.md#anchovy)</span> 5% |
| ![Skathi's Rod](../assets/icons/activity-gear/skathis-rod.webp){ .gi .gi-inline width="24" height="24" loading="lazy" } Skathi's Rod | 6 / 1 / 2 | <span class="gi-m">![](../assets/icons/item/anchovy.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Anchovy](../items/ingredients/fish.md#anchovy)</span> 5%, <span class="gi-m">![](../assets/icons/item/mackerel.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Mackerel](../items/ingredients/fish.md#mackerel)</span> 5%, <span class="gi-m">![](../assets/icons/item/sardines.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Sardines](../items/ingredients/fish.md#sardines)</span> 5% |
| ![Gaul's Glimmer](../assets/icons/activity-gear/gauls-glimmer.webp){ .gi .gi-inline width="24" height="24" loading="lazy" } Gaul's Glimmer | 41 / 16 / 20 | <span class="gi-m">![](../assets/icons/item/cod.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Cod](../items/ingredients/fish.md#cod)</span> 5%, <span class="gi-m">![](../assets/icons/item/tuna.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Tuna](../items/ingredients/fish.md#tuna)</span> 5%, <span class="gi-m">![](../assets/icons/item/tilapia.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Tilapia](../items/ingredients/fish.md#tilapia)</span> 5% |
| ![Freyja's Spar](../assets/icons/activity-gear/freyjas-spar.webp){ .gi .gi-inline width="24" height="24" loading="lazy" } Freyja's Spar | 200 / 50 / 60 | <span class="gi-m">![](../assets/icons/item/eel.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Eel](../items/ingredients/fish.md#eel)</span> 5%, <span class="gi-m">![](../assets/icons/item/trout.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Trout](../items/ingredients/fish.md#trout)</span> 5%, <span class="gi-m">![](../assets/icons/item/swordfish.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Swordfish](../items/ingredients/fish.md#swordfish)</span> 5% |

- Equip a rod in the Fish menu. **The one equipped when the trip ends decides the catch**, so a swap during a trip counts.
- With more than one rod you can turn on **rotative** fishing: each second of the trip rolls on the next one in turn, starting from the rod equipped when the trip ends (two rods take every other second), and the rod after the last second stays equipped. With none equipped, the trip's first second rolls without a rod, then your first rod takes over. A trip started with rotation on takes turns to its end even if you switch rotation off meanwhile; then the rod you have equipped stays equipped. With only one, the switch isn't offered and a trip never rotates. The switch does what it says: pressed twice (a double click), or from an older menu or another device, it stays as its first press left it and the menu says it's already on (or off).
- Crafting costs exactly the scrap shown. With a scrap short, or a rod you already own, the Craft button is off. A double click crafts one rod, and an older screen whose Craft button is still on crafts nothing once the scrap is gone, and the crafting screen says why. The same for an enhancement upgrade, and for a utility's credits. If something goes wrong while crafting, the crafting screen comes back saying so, and nothing is spent or made.

### Enhancements

Each rod has its own enhancement, upgraded from the crafting screen for scrap. Every level adds **0.1 percentage points** to each of that rod's three catches (not to your other rods). The crafting screen's "Chance: 5.3% per Second" (<span class="gi-m">![](../assets/icons/activity-gear/skathis-rod.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Skathi's Rod](#rods)</span> at enhancement level 3) is exactly what a trip rolls. Each level needs a rank of twice the level (the crafting screen shows it as "User Level"): below it the upgrade button is off, and a click on an older one upgrades nothing and the crafting screen tells you the rank you need. Level 50 is the last: the crafting screen says so and nothing upgrades it further. The crafting screen shows exactly what an upgrade takes (each scrap of the enhancement's cost × (1 + its growth × the level), rounded down; <span class="gi-m">![](../assets/icons/activity-gear/gauls-glimmer.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Gaul's Glimmer](#rods)</span>'s Moonlit Mirage level 9 takes 64 wood, 25 metal and 32 leather), and with that much it upgrades. The costs below are wood / metal / leather scrap.

| Item | Enhancement | Each level | Level 1 (rank 2) | Level 2 (rank 4) | Level 10 (rank 20) | Level 25 (rank 50) | Level 50 (rank 100) |
|---|---|---|---|---|---|---|---|
| ![Skathi's Rod](../assets/icons/activity-gear/skathis-rod.webp){ .gi .gi-inline width="24" height="24" loading="lazy" } Skathi's Rod | Glacier Glider | +0.1 points on each of its catches | 5 / 1 / 3 | 7 / 2 / 5 | 27 / 9 / 18 | 63 / 21 / 42 | 123 / 41 / 82 |
| ![Gaul's Glimmer](../assets/icons/activity-gear/gauls-glimmer.webp){ .gi .gi-inline width="24" height="24" loading="lazy" } Gaul's Glimmer | Moonlit Mirage | +0.1 points on each of its catches | 16 / 6 / 8 | 22 / 8 / 11 | 70 / 28 / 35 | 160 / 64 / 80 | 310 / 124 / 155 |
| ![Freyja's Spar](../assets/icons/activity-gear/freyjas-spar.webp){ .gi .gi-inline width="24" height="24" loading="lazy" } Freyja's Spar | Runebound Rouser | +0.1 points on each of its catches | 52 / 22 / 15 | 70 / 30 / 20 | 210 / 90 / 60 | 472 / 202 / 135 | 910 / 390 / 260 |

## Utilities: Wood Axe and Mining Pick

Crafted for credits in `/start` → **Inventory** → **Utilities**. Every level adds **0.05 percentage points** to the chance of finding its scrap: in fishing's extra prizes (<span class="gi-m">⛏️&nbsp;[Mining Pick](expeditions.md#utilities-wood-axe-skinning-knife-mining-pick)</span> for <span class="gi-m">![](../assets/icons/item/metal-scrap.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Metal Scrap](../items/materials/scrap.md#metal-scrap)</span>, <span class="gi-m">🪓&nbsp;[Wood Axe](expeditions.md#utilities-wood-axe-skinning-knife-mining-pick)</span> for <span class="gi-m">![](../assets/icons/item/wood-scrap.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Wood Scrap](../items/materials/scrap.md#wood-scrap)</span>), on its expedition (<span class="gi-m">🧭&nbsp;[expeditions](expeditions.md)</span>), and in the other prize tables that have that scrap (votes, bumps, chat, dice, heists, treasure chests and more). With exactly the price in your wallet you can craft it. **Level n needs rank n** (the screen shows it as "User Level"): below it the craft button is off, and a click on an older one crafts nothing and the screen tells you the rank you need. The third utility, the <span class="gi-m">🔪&nbsp;[Skinning Knife](hunting.md#utilities-skinning-knife)</span>, raises <span class="gi-m">![](../assets/icons/item/leather-scrap.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Leather Scrap](../items/materials/scrap.md#leather-scrap)</span> (<span class="gi-m">🏹&nbsp;[hunting](hunting.md)</span>).

| Utility | Raises | Each level | Level 1 | Level 2 | Level 3 | Level 5 | Level 10 | Level 25 | Level 50 |
|---|---|---|---|---|---|---|---|---|---|
| 🪓 Wood Axe | Wood Scrap | +0.05 points | 350 credits | 612 credits | 875 credits | 1,400 credits | 2,712 credits | 6,650 credits | 13,212 credits |
| ⛏️ Mining Pick | Metal Scrap | +0.05 points | 350 credits | 612 credits | 875 credits | 1,400 credits | 2,712 credits | 6,650 credits | 13,212 credits |

## Buffs

| Buff | Where it comes from | Used by |
|---|---|---|
| ![Fishing Beer](../assets/icons/item/fishing-beer.webp){ .gi .gi-inline width="24" height="24" loading="lazy" } [Fishing Beer](../items/consumables/store-consumables.md#fishing-beer) | 3 credits in the store; the Party Store | fishing |
| ![Pan-Fried Trout with Lemon and Dill](../assets/icons/item/pan-fried-trout-with-lemon-and-dill.webp){ .gi .gi-inline width="24" height="24" loading="lazy" } [Pan-Fried Trout with Lemon and Dill](../items/consumables/fish-dishes.md#pan-fried-trout-with-lemon-and-dill) | cooked: 2 <span class="gi-m">![](../assets/icons/item/trout.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Trout](../items/ingredients/fish.md#trout)</span> + 4 <span class="gi-m">![](../assets/icons/item/dill.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Dill](../items/ingredients/spices.md#dill)</span> + 1 <span class="gi-m">🍋&nbsp;[Lemon](../items/ingredients/spices.md#lemon)</span> | fishing, when the energy is gone |

- **<span class="gi-m">![](../assets/icons/item/fishing-beer.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Fishing Beer](../items/consumables/store-consumables.md#fishing-beer)</span>** (bought from the store, also from the fishing menu, or collected at the <span class="gi-m">![](../assets/icons/building/party-store.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Party Store](../account/buildings.md#what-each-building-does)</span>): each one adds **2 seconds** to one energy of a trip, so a trip uses **one per energy**, at most. A 3-energy trip with 2 beers lasts 34 seconds. The extra seconds roll for catches and extra prizes like any other second, and count on the leaderboard. Experience and the Fishing quest count energy, so the extra seconds add none; a fish caught in them counts for its fish quest like any other.
- The fishing menu shows the buffs you have and the trip time they give.

## Pets

Your active pet helps while it's **awake** and cared for (see <span class="gi-m">🐾&nbsp;[Pets](../account/pets.md)</span> for every pet, its perks and when they work). Its fishing perk adds its points to one fish. A perk for a fish your rod doesn't catch does nothing: a <span class="gi-m">![](../assets/icons/item/mackerel.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Mackerel](../items/ingredients/fish.md#mackerel)</span> perk needs <span class="gi-m">![](../assets/icons/activity-gear/skathis-rod.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Skathi's Rod](#rods)</span>. Asleep, or below the perk's conditions, the pet adds nothing. The pet counts if it's active and awake when the trip ends: a pet changed during the trip gives its perks, one put to sleep gives none.

## Buildings that help

In <span class="gi-m">🏗️&nbsp;[Buildings](../account/buildings.md)</span>: the **<span class="gi-m">![](../assets/icons/building/fishing-club.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Fishing Club](../account/buildings.md#what-each-building-does)</span>** gives +1 fishing energy a day per level.

Everything adds up once: a rod enhancement, a pet perk, beer and the <span class="gi-m">![](../assets/icons/building/fishing-club.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Fishing Club](../account/buildings.md#what-each-building-does)</span> on one trip each count exactly once.

## Extra prizes, every second

Without utilities, pets or buildings. Each second rolls once on this table (at most one prize a second).

| Prize | Chance each second |
|---|---|
| ![Chaos Relic](../assets/icons/item/chaos-relic.webp){ .gi .gi-inline width="24" height="24" loading="lazy" } 6 [Chaos Relic](../items/keys-and-cards/cards-and-relics.md#chaos-relic) | 0.15% |
| ![Common Pet Token](../assets/icons/item/common-pet-token.webp){ .gi .gi-inline width="24" height="24" loading="lazy" } 1 [Common Pet Token](../items/pet-items/pet-tokens.md#common-pet-token) | 0.5% |
| 1 <span class="gi-m">📦&nbsp;[Pet Token](../items/pet-items/pet-tokens.md)</span> (Uncommon, Rare, Epic, Legendary, Mythical) | 0.25% each |
| 1 <span class="gi-m">🍖&nbsp;[Pet Food](../items/pet-items/pet-food.md)</span> (Common, Uncommon, Rare, Epic, Legendary, Mythical) | 0.5% each |
| 1 <span class="gi-m">💊&nbsp;[Pet Cure](../items/pet-items/pet-cures.md)</span> (Common, Uncommon, Rare, Epic, Legendary, Mythical) | 0.5% each |
| 1 <span class="gi-m">🛁&nbsp;[Pet Wash Kit](../items/pet-items/pet-wash-kits.md)</span> (Common, Uncommon, Rare, Epic, Legendary, Mythical) | 0.5% each |
| ![Metal Scrap](../assets/icons/item/metal-scrap.webp){ .gi .gi-inline width="24" height="24" loading="lazy" } 1 [Metal Scrap](../items/materials/scrap.md#metal-scrap) | 0.15% |
| ![Wood Scrap](../assets/icons/item/wood-scrap.webp){ .gi .gi-inline width="24" height="24" loading="lazy" } 1 [Wood Scrap](../items/materials/scrap.md#wood-scrap) | 0.15% |
| nothing | 88.8% |

## Tips

- Spend the day's energy before 00:00 UTC: the refill doesn't carry leftovers over.
- A rod's enhancement only helps its own three fish, and a pet perk only helps a fish your rod catches: match your pet to your rod.
- Beer is used one per energy: a 10-energy trip uses 10.
