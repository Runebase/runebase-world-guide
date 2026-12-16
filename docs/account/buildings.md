---
title: "Buildings"
icon: guide/nav
nav_emoji: "🏗️"
---

# 🏗️ Buildings

Buildings are yours alone: 3 resource buildings and 23 facilities you build and upgrade with building supplies and scrap. Most work on their own, wherever their effect applies (more energy, longer expeditions, better store prices, stronger heists and battles). Some produce something every night or let you make something every day, which you pick up in the **Collect** menu.

**Where:** `/buildings` to build and upgrade. `/start` → **Activities** → **Collect** for <span class="gi-m">![](../assets/icons/building/the-inn.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[The Inn](#what-each-building-does)</span>, <span class="gi-m">![](../assets/icons/building/treasure-forge.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Treasure Forge](#what-each-building-does)</span>, <span class="gi-m">![](../assets/icons/building/party-store.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Party Store](#what-each-building-does)</span>, <span class="gi-m">![](../assets/icons/building/nail-factory.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Nail Factory](#what-each-building-does)</span>, <span class="gi-m">![](../assets/icons/building/rope-factory.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Rope Factory](#what-each-building-does)</span> and the <span class="gi-m">![](../assets/icons/building/iron-bank.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Iron Bank](#the-iron-bank)</span>.

## Building and upgrading

Pick the type and the building, then **Build** the next level.

- **Cost:** <span class="gi-m">![](../assets/icons/item/toolbox.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Toolbox](../items/materials/building-supplies.md#toolbox)</span>, <span class="gi-m">![](../assets/icons/item/nail.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Nail](../items/materials/building-supplies.md#nail)</span> and <span class="gi-m">![](../assets/icons/item/rope.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Rope](../items/materials/building-supplies.md#rope)</span> (building supplies) and <span class="gi-m">![](../assets/icons/item/wood-scrap.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Wood](../items/materials/scrap.md#wood-scrap)</span>, <span class="gi-m">![](../assets/icons/item/metal-scrap.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Metal](../items/materials/scrap.md#metal-scrap)</span> and <span class="gi-m">![](../assets/icons/item/leather-scrap.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Leather Scrap](../items/materials/scrap.md#leather-scrap)</span>. No credits. The screen shows exactly what the Build button takes.
- **Rank:** each building has a "rank per level": level 3 of a building with 5 ranks per level needs rank 15.
- **Last level:** 100 divided by the ranks per level, rounded down. A building at its last level can't go higher.
- With one resource short, or your rank too low, the Build button is off and nothing is taken. **Build** builds the level it names: a double click builds once and charges once, also with the resources for more levels, and so does a second device or an older screen once the building is past that level (nothing more is built or taken, and the buildings screen says the level it is now); a Build from an older screen that no longer fits takes nothing, and the buildings screen says why (not enough, your rank, the last level). A build or upgrade the bot restarts in the middle of happens once or not at all: never paid twice, never paid for nothing.
- At its last level a building's screen says so ("… is at its last level") and offers no level past it, whatever your rank.
- The **Preview** screen shows what a level gives (its perks, the numbers the building then works with) and its rank, starting at the level you have; the arrows step one level, **...** jumps to any level (a level that doesn't exist changes nothing: the preview keeps the level it showed and says which levels there are). It also shows the total cost from nothing to the last level.

Costs below are Toolbox / Nail / Rope / Wood / Metal / Leather. Level L costs the level 1 cost × (1 + the building's cost growth × (L − 1)), each rounded down.

| Building | Levels | Rank per level | Level 1 | Level 2 | Last level | All levels together |
|---|---|---|---|---|---|---|
| ![Lumber Yard](../assets/icons/building/lumber-yard.webp){ .gi .gi-inline width="24" height="24" loading="lazy" } Lumber Yard | 10 | 10 | 4 / 1,000 / 200 / 40 / 40 / 0 | 6 / 1,700 / 340 / 68 / 68 / 0 | 29 / 7,300 / 1,460 / 292 / 292 / 0 | 162 / 41,500 / 8,300 / 1,660 / 1,660 / 0 |
| ![Iron Mine](../assets/icons/building/iron-mine.webp){ .gi .gi-inline width="24" height="24" loading="lazy" } Iron Mine | 10 | 10 | 4 / 1,000 / 200 / 60 / 30 / 0 | 6 / 1,700 / 340 / 102 / 51 / 0 | 29 / 7,300 / 1,460 / 438 / 219 / 0 | 162 / 41,500 / 8,300 / 2,490 / 1,245 / 0 |
| ![Tannery](../assets/icons/building/tannery.webp){ .gi .gi-inline width="24" height="24" loading="lazy" } Tannery | 10 | 10 | 4 / 1,000 / 200 / 30 / 60 / 0 | 6 / 1,700 / 340 / 51 / 102 / 0 | 29 / 7,300 / 1,460 / 219 / 438 / 0 | 162 / 41,500 / 8,300 / 1,245 / 2,490 / 0 |
| ![Hunting Cabin](../assets/icons/building/hunting-cabin.webp){ .gi .gi-inline width="24" height="24" loading="lazy" } Hunting Cabin | 12 | 8 | 1 / 500 / 50 / 40 / 5 / 25 | 1 / 800 / 80 / 64 / 8 / 40 | 7 / 3,800 / 380 / 304 / 38 / 190 | 47 / 25,800 / 2,580 / 2,064 / 258 / 1,290 |
| ![Fishing Club](../assets/icons/building/fishing-club.webp){ .gi .gi-inline width="24" height="24" loading="lazy" } Fishing Club | 12 | 8 | 1 / 500 / 50 / 40 / 15 / 15 | 1 / 800 / 80 / 64 / 24 / 24 | 7 / 3,800 / 380 / 304 / 114 / 114 | 47 / 25,800 / 2,580 / 2,064 / 774 / 774 |
| ![The Inn](../assets/icons/building/the-inn.webp){ .gi .gi-inline width="24" height="24" loading="lazy" } The Inn | 100 | 1 | 0 / 75 / 15 / 3 / 3 / 3 | 0 / 150 / 30 / 6 / 6 / 6 | 0 / 7,500 / 1,500 / 300 / 300 / 300 | 0 / 378,750 / 75,750 / 15,150 / 15,150 / 15,150 |
| ![Training Grounds](../assets/icons/building/training-grounds.webp){ .gi .gi-inline width="24" height="24" loading="lazy" } Training Grounds | 20 | 5 | 1 / 350 / 50 / 20 / 25 / 15 | 1 / 612 / 87 / 35 / 43 / 26 | 15 / 5,337 / 762 / 305 / 381 / 228 | 155 / 56,870 / 8,120 / 3,250 / 4,055 / 2,430 |
| ![Traveler's Camp](../assets/icons/building/travelers-camp.webp){ .gi .gi-inline width="24" height="24" loading="lazy" } Traveler's Camp | 20 | 5 | 0 / 100 / 15 / 50 / 30 / 100 | 0 / 155 / 23 / 77 / 46 / 155 | 0 / 1,145 / 171 / 572 / 343 / 1,145 | 0 / 12,450 / 1,860 / 6,220 / 3,730 / 12,450 |
| ![Treasure Forge](../assets/icons/building/treasure-forge.webp){ .gi .gi-inline width="24" height="24" loading="lazy" } Treasure Forge | 7 | 14 | 1 / 250 / 15 / 100 / 150 / 75 | 2 / 562 / 33 / 225 / 337 / 168 | 8 / 2,125 / 127 / 850 / 1,275 / 637 | 31 / 8,311 / 496 / 3,325 / 4,986 / 2,491 |
| ![Trade Post](../assets/icons/building/trade-post.webp){ .gi .gi-inline width="24" height="24" loading="lazy" } Trade Post | 100 | 1 | 0 / 210 / 20 / 25 / 10 / 30 | 0 / 348 / 33 / 41 / 16 / 49 | 0 / 13,931 / 1,326 / 1,658 / 663 / 1,990 | 0 / 707,030 / 67,300 / 84,150 / 33,630 / 100,970 |
| ![Expedition Command Center](../assets/icons/building/expedition-command-center.webp){ .gi .gi-inline width="24" height="24" loading="lazy" } Expedition Command Center | 20 | 5 | 1 / 350 / 30 / 30 / 50 / 20 | 1 / 647 / 55 / 55 / 92 / 37 | 17 / 6,002 / 514 / 514 / 857 / 343 | 172 / 63,520 / 5,440 / 5,440 / 9,070 / 3,630 |
| ![Thieves Den](../assets/icons/building/thieves-den.webp){ .gi .gi-inline width="24" height="24" loading="lazy" } Thieves Den | 100 | 1 | 0 / 400 / 180 / 19 / 13 / 26 | 0 / 540 / 243 / 25 / 17 / 35 | 0 / 14,260 / 6,417 / 677 / 463 / 926 | 0 / 733,000 / 329,850 / 34,770 / 23,775 / 47,600 |
| ![Party Store](../assets/icons/building/party-store.webp){ .gi .gi-inline width="24" height="24" loading="lazy" } Party Store | 12 | 8 | 1 / 450 / 75 / 75 / 50 / 100 | 1 / 787 / 131 / 131 / 87 / 175 | 9 / 4,162 / 693 / 693 / 462 / 925 | 57 / 27,672 / 4,608 / 4,608 / 3,072 / 6,150 |
| ![Arcane Library](../assets/icons/building/arcane-library.webp){ .gi .gi-inline width="24" height="24" loading="lazy" } Arcane Library | 20 | 5 | 1 / 350 / 50 / 35 / 25 / 20 | 1 / 612 / 87 / 61 / 43 / 35 | 15 / 5,337 / 762 / 533 / 381 / 305 | 155 / 56,870 / 8,120 / 5,680 / 4,055 / 3,250 |
| ![Healing Spring](../assets/icons/building/healing-spring.webp){ .gi .gi-inline width="24" height="24" loading="lazy" } Healing Spring | 100 | 1 | 0 / 100 / 15 / 10 / 10 / 10 | 0 / 150 / 22 / 15 / 15 / 15 | 0 / 5,050 / 757 / 505 / 505 / 505 | 0 / 257,500 / 38,600 / 25,750 / 25,750 / 25,750 |
| ![Mana Well](../assets/icons/building/mana-well.webp){ .gi .gi-inline width="24" height="24" loading="lazy" } Mana Well | 100 | 1 | 0 / 100 / 15 / 10 / 10 / 10 | 0 / 150 / 22 / 15 / 15 / 15 | 0 / 5,050 / 757 / 505 / 505 / 505 | 0 / 257,500 / 38,600 / 25,750 / 25,750 / 25,750 |
| ![Fitness Foundry](../assets/icons/building/fitness-foundry.webp){ .gi .gi-inline width="24" height="24" loading="lazy" } Fitness Foundry | 33 | 3 | 1 / 180 / 25 / 14 / 18 / 13 | 1 / 306 / 42 / 23 / 30 / 22 | 23 / 4,212 / 585 / 327 / 421 / 304 | 388 / 72,468 / 10,057 / 5,623 / 7,234 / 5,220 |
| ![Nail Factory](../assets/icons/building/nail-factory.webp){ .gi .gi-inline width="24" height="24" loading="lazy" } Nail Factory | 11 | 9 | 0 / 400 / 50 / 100 / 120 / 80 | 0 / 720 / 90 / 180 / 216 / 144 | 0 / 3,600 / 450 / 900 / 1,080 / 720 | 0 / 22,000 / 2,750 / 5,500 / 6,600 / 4,400 |
| ![Rope Factory](../assets/icons/building/rope-factory.webp){ .gi .gi-inline width="24" height="24" loading="lazy" } Rope Factory | 11 | 9 | 0 / 200 / 100 / 100 / 80 / 120 | 0 / 360 / 180 / 180 / 144 / 216 | 0 / 1,800 / 900 / 900 / 720 / 1,080 | 0 / 11,000 / 5,500 / 5,500 / 4,400 / 6,600 |
| ![Cuisine Cottage](../assets/icons/building/cuisine-cottage.webp){ .gi .gi-inline width="24" height="24" loading="lazy" } Cuisine Cottage | 10 | 10 | 1 / 300 / 75 / 150 / 110 / 85 | 1 / 555 / 138 / 277 / 203 / 157 | 8 / 2,595 / 648 / 1,297 / 951 / 735 | 43 / 14,475 / 3,615 / 7,235 / 5,305 / 4,098 |
| ![Iron Bank](../assets/icons/building/iron-bank.webp){ .gi .gi-inline width="24" height="24" loading="lazy" } Iron Bank | 50 | 2 | 0 / 120 / 15 / 45 / 85 / 20 | 0 / 204 / 25 / 76 / 144 / 34 | 0 / 4,236 / 529 / 1,588 / 3,000 / 706 | 0 / 108,900 / 13,600 / 40,825 / 77,125 / 18,150 |
| ![Bastion of the Chosen](../assets/icons/building/bastion-of-the-chosen.webp){ .gi .gi-inline width="24" height="24" loading="lazy" } Bastion of the Chosen | 20 | 5 | 0 / 200 / 45 / 60 / 45 / 20 | 0 / 330 / 74 / 99 / 74 / 33 | 0 / 2,670 / 600 / 801 / 600 / 267 | 0 / 28,700 / 6,450 / 8,610 / 6,450 / 2,870 |
| ![Pillar of the Undying](../assets/icons/building/pillar-of-the-undying.webp){ .gi .gi-inline width="24" height="24" loading="lazy" } Pillar of the Undying | 20 | 5 | 0 / 200 / 45 / 50 / 70 / 30 | 0 / 330 / 74 / 82 / 115 / 49 | 0 / 2,670 / 600 / 667 / 934 / 400 | 0 / 28,700 / 6,450 / 7,170 / 10,040 / 4,300 |
| ![Temporal Nexus](../assets/icons/building/temporal-nexus.webp){ .gi .gi-inline width="24" height="24" loading="lazy" } Temporal Nexus | 50 | 2 | 0 / 75 / 15 / 20 / 10 / 15 | 0 / 123 / 24 / 33 / 16 / 24 | 0 / 2,463 / 492 / 657 / 328 / 492 | 0 / 63,450 / 12,675 / 16,925 / 8,450 / 12,675 |
| ![Pet Kennel](../assets/icons/building/pet-kennel.webp){ .gi .gi-inline width="24" height="24" loading="lazy" } Pet Kennel | 6 | 15 | 0 / 300 / 100 / 90 / 30 / 60 | 0 / 519 / 173 / 155 / 51 / 103 | 0 / 1,395 / 465 / 418 / 139 / 279 | 0 / 5,085 / 1,695 / 1,523 / 505 / 1,015 |
| ![Arcane Reliquary](../assets/icons/building/arcane-reliquary.webp){ .gi .gi-inline width="24" height="24" loading="lazy" } Arcane Reliquary | 33 | 3 | 0 / 100 / 15 / 20 / 20 / 20 | 0 / 150 / 22 / 30 / 30 / 30 | 0 / 1,700 / 255 / 340 / 340 / 340 | 0 / 29,700 / 4,447 / 5,940 / 5,940 / 5,940 |

## What each building does

<div class="guide-gallery" markdown>

<figure markdown="span">
![Lumber Yard](../assets/icons/building/lumber-yard.webp){ .gi .gi-gallery width="96" height="96" loading="lazy" }
<figcaption>Lumber Yard</figcaption>
</figure>

<figure markdown="span">
![Iron Mine](../assets/icons/building/iron-mine.webp){ .gi .gi-gallery width="96" height="96" loading="lazy" }
<figcaption>Iron Mine</figcaption>
</figure>

<figure markdown="span">
![Tannery](../assets/icons/building/tannery.webp){ .gi .gi-gallery width="96" height="96" loading="lazy" }
<figcaption>Tannery</figcaption>
</figure>

<figure markdown="span">
![Hunting Cabin](../assets/icons/building/hunting-cabin.webp){ .gi .gi-gallery width="96" height="96" loading="lazy" }
<figcaption>Hunting Cabin</figcaption>
</figure>

<figure markdown="span">
![Fishing Club](../assets/icons/building/fishing-club.webp){ .gi .gi-gallery width="96" height="96" loading="lazy" }
<figcaption>Fishing Club</figcaption>
</figure>

<figure markdown="span">
![The Inn](../assets/icons/building/the-inn.webp){ .gi .gi-gallery width="96" height="96" loading="lazy" }
<figcaption>The Inn</figcaption>
</figure>

<figure markdown="span">
![Training Grounds](../assets/icons/building/training-grounds.webp){ .gi .gi-gallery width="96" height="96" loading="lazy" }
<figcaption>Training Grounds</figcaption>
</figure>

<figure markdown="span">
![Traveler's Camp](../assets/icons/building/travelers-camp.webp){ .gi .gi-gallery width="96" height="96" loading="lazy" }
<figcaption>Traveler's Camp</figcaption>
</figure>

<figure markdown="span">
![Treasure Forge](../assets/icons/building/treasure-forge.webp){ .gi .gi-gallery width="96" height="96" loading="lazy" }
<figcaption>Treasure Forge</figcaption>
</figure>

<figure markdown="span">
![Trade Post](../assets/icons/building/trade-post.webp){ .gi .gi-gallery width="96" height="96" loading="lazy" }
<figcaption>Trade Post</figcaption>
</figure>

<figure markdown="span">
![Expedition Command Center](../assets/icons/building/expedition-command-center.webp){ .gi .gi-gallery width="96" height="96" loading="lazy" }
<figcaption>Expedition Command Center</figcaption>
</figure>

<figure markdown="span">
![Thieves Den](../assets/icons/building/thieves-den.webp){ .gi .gi-gallery width="96" height="96" loading="lazy" }
<figcaption>Thieves Den</figcaption>
</figure>

<figure markdown="span">
![Party Store](../assets/icons/building/party-store.webp){ .gi .gi-gallery width="96" height="96" loading="lazy" }
<figcaption>Party Store</figcaption>
</figure>

<figure markdown="span">
![Arcane Library](../assets/icons/building/arcane-library.webp){ .gi .gi-gallery width="96" height="96" loading="lazy" }
<figcaption>Arcane Library</figcaption>
</figure>

<figure markdown="span">
![Healing Spring](../assets/icons/building/healing-spring.webp){ .gi .gi-gallery width="96" height="96" loading="lazy" }
<figcaption>Healing Spring</figcaption>
</figure>

<figure markdown="span">
![Mana Well](../assets/icons/building/mana-well.webp){ .gi .gi-gallery width="96" height="96" loading="lazy" }
<figcaption>Mana Well</figcaption>
</figure>

<figure markdown="span">
![Fitness Foundry](../assets/icons/building/fitness-foundry.webp){ .gi .gi-gallery width="96" height="96" loading="lazy" }
<figcaption>Fitness Foundry</figcaption>
</figure>

<figure markdown="span">
![Nail Factory](../assets/icons/building/nail-factory.webp){ .gi .gi-gallery width="96" height="96" loading="lazy" }
<figcaption>Nail Factory</figcaption>
</figure>

<figure markdown="span">
![Rope Factory](../assets/icons/building/rope-factory.webp){ .gi .gi-gallery width="96" height="96" loading="lazy" }
<figcaption>Rope Factory</figcaption>
</figure>

<figure markdown="span">
![Cuisine Cottage](../assets/icons/building/cuisine-cottage.webp){ .gi .gi-gallery width="96" height="96" loading="lazy" }
<figcaption>Cuisine Cottage</figcaption>
</figure>

<figure markdown="span">
![Iron Bank](../assets/icons/building/iron-bank.webp){ .gi .gi-gallery width="96" height="96" loading="lazy" }
<figcaption>Iron Bank</figcaption>
</figure>

<figure markdown="span">
![Bastion of the Chosen](../assets/icons/building/bastion-of-the-chosen.webp){ .gi .gi-gallery width="96" height="96" loading="lazy" }
<figcaption>Bastion of the Chosen</figcaption>
</figure>

<figure markdown="span">
![Pillar of the Undying](../assets/icons/building/pillar-of-the-undying.webp){ .gi .gi-gallery width="96" height="96" loading="lazy" }
<figcaption>Pillar of the Undying</figcaption>
</figure>

<figure markdown="span">
![Temporal Nexus](../assets/icons/building/temporal-nexus.webp){ .gi .gi-gallery width="96" height="96" loading="lazy" }
<figcaption>Temporal Nexus</figcaption>
</figure>

<figure markdown="span">
![Pet Kennel](../assets/icons/building/pet-kennel.webp){ .gi .gi-gallery width="96" height="96" loading="lazy" }
<figcaption>Pet Kennel</figcaption>
</figure>

<figure markdown="span">
![Arcane Reliquary](../assets/icons/building/arcane-reliquary.webp){ .gi .gi-gallery width="96" height="96" loading="lazy" }
<figcaption>Arcane Reliquary</figcaption>
</figure>

</div>

L is the building's level.

| Building | What it gives | Where it counts |
|---|---|---|
| <span class="gi-m">![](../assets/icons/building/lumber-yard.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Lumber Yard](#what-each-building-does)</span>, <span class="gi-m">![](../assets/icons/building/iron-mine.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Iron Mine](#what-each-building-does)</span>, <span class="gi-m">![](../assets/icons/building/tannery.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Tannery](#what-each-building-does)</span> | <span class="gi-m">![](../assets/icons/item/wood-scrap.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Wood](../items/materials/scrap.md#wood-scrap)</span>, <span class="gi-m">![](../assets/icons/item/metal-scrap.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Metal](../items/materials/scrap.md#metal-scrap)</span> or <span class="gi-m">![](../assets/icons/item/leather-scrap.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Leather Scrap](../items/materials/scrap.md#leather-scrap)</span> every night (table below), and each energy of its expedition lasts 10 + L seconds | your pouch; [Woodland Logging, Deep Excavation, Nature Expedition](../games/expeditions.md#the-three-expeditions) |
| <span class="gi-m">![](../assets/icons/building/fishing-club.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Fishing Club](#what-each-building-does)</span>, <span class="gi-m">![](../assets/icons/building/hunting-cabin.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Hunting Cabin](#what-each-building-does)</span> | 10 + L fishing / hunting energy a day | <span class="gi-m">![](../assets/icons/emoji/fishin.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[fishing](../games/fishing.md#energy)</span>, <span class="gi-m">🏹&nbsp;[hunting](../games/hunting.md#energy)</span> |
| <span class="gi-m">![](../assets/icons/building/expedition-command-center.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Expedition Command Center](#what-each-building-does)</span> | 5 + L expedition energy a day | <span class="gi-m">🧭&nbsp;[expeditions](../games/expeditions.md#energy)</span> |
| <span class="gi-m">![](../assets/icons/building/the-inn.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[The Inn](#what-each-building-does)</span> | 4 × L experience a night into a pool of 7 nights (28 × L). When the pool is full, it stops until you collect (its Collect screen says so) | Collect |
| <span class="gi-m">![](../assets/icons/building/iron-bank.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Iron Bank](#the-iron-bank)</span> | stores credits and pays interest (below) | Collect |
| <span class="gi-m">![](../assets/icons/building/treasure-forge.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Treasure Forge](#what-each-building-does)</span> | 2 × L keys a day: a <span class="gi-m">![](../assets/icons/item/bronze-key.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Bronze](../items/keys-and-cards/treasure-keys.md#bronze-key)</span>, <span class="gi-m">![](../assets/icons/item/silver-key.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Silver](../items/keys-and-cards/treasure-keys.md#silver-key)</span> or <span class="gi-m">![](../assets/icons/item/gold-key.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Gold Key](../items/keys-and-cards/treasure-keys.md#gold-key)</span> for 1, 2 or 3 <span class="gi-m">![](../assets/icons/item/metal-scrap.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Metal Scrap](../items/materials/scrap.md#metal-scrap)</span> | Collect |
| <span class="gi-m">![](../assets/icons/building/party-store.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Party Store](#what-each-building-does)</span> | L collects a day: 1 <span class="gi-m">![](../assets/icons/item/leather-scrap.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Leather Scrap](../items/materials/scrap.md#leather-scrap)</span> for a <span class="gi-m">![](../assets/icons/item/mystery-card.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Mystery Card](../items/keys-and-cards/cards-and-relics.md#mystery-card)</span>, a <span class="gi-m">![](../assets/icons/item/fishing-beer.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Fishing Beer](../items/consumables/store-consumables.md#fishing-beer)</span> and a <span class="gi-m">![](../assets/icons/item/hunting-weed.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Hunting Weed](../items/consumables/store-consumables.md#hunting-weed)</span> | Collect |
| <span class="gi-m">![](../assets/icons/building/nail-factory.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Nail Factory](#what-each-building-does)</span> | L collects a day: 1 <span class="gi-m">![](../assets/icons/item/metal-scrap.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Metal Scrap](../items/materials/scrap.md#metal-scrap)</span> for 28 <span class="gi-m">![](../assets/icons/item/nail.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Nails](../items/materials/building-supplies.md#nail)</span> (at any level); counts toward the Collector - Nail quest | Collect |
| <span class="gi-m">![](../assets/icons/building/rope-factory.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Rope Factory](#what-each-building-does)</span> | L collects a day: 1 <span class="gi-m">![](../assets/icons/item/leather-scrap.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Leather Scrap](../items/materials/scrap.md#leather-scrap)</span> for 7 <span class="gi-m">![](../assets/icons/item/rope.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Ropes](../items/materials/building-supplies.md#rope)</span> (at any level); counts toward the Collector - Rope quest | Collect |
| <span class="gi-m">![](../assets/icons/building/trade-post.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Trade Post](#what-each-building-does)</span> | selling to the store pays 75% + 0.15% × L of the price | <span class="gi-m">🏪&nbsp;[the store](store.md)</span> |
| <span class="gi-m">![](../assets/icons/building/thieves-den.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Thieves Den](#what-each-building-does)</span> | +0.035% × L chance that a heist attack keeps its energy | <span class="gi-m">![](../assets/icons/game/heists.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[heists](../games/heists-and-clans/attacks-and-defence/index.md#pets-buildings-clans)</span> |
| <span class="gi-m">![](../assets/icons/building/cuisine-cottage.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Cuisine Cottage](#what-each-building-does)</span> | every dish you cook has an L% chance of one more | <span class="gi-m">![](../assets/icons/emoji/unstartedcampfire.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[cooking](../games/cooking.md#the-fire-and-cooking)</span> |
| <span class="gi-m">![](../assets/icons/building/arcane-reliquary.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Arcane Reliquary](#what-each-building-does)</span> | the expeditions' crafting materials, and Magic and Rare Hack & Slash drops, are 0.25% × L likelier (of their own chance) | <span class="gi-m">🧭&nbsp;[expeditions](../games/expeditions.md#the-three-expeditions)</span>, <span class="gi-m">⚔️&nbsp;[quick battles](../games/hack-and-slash/quick-battles.md)</span> |
| <span class="gi-m">![](../assets/icons/building/pet-kennel.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Pet Kennel](#what-each-building-does)</span> | holds L pets | <span class="gi-m">🐾&nbsp;[pets](pets.md#the-kennel)</span> |
| <span class="gi-m">![](../assets/icons/building/training-grounds.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Training Grounds](#what-each-building-does)</span> | +5% × L physical and throw damage | <span class="gi-m">👹&nbsp;[Hack & Slash](../games/hack-and-slash/gear-and-crafting.md#condition-repairs-and-gear)</span> |
| <span class="gi-m">![](../assets/icons/building/arcane-library.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Arcane Library](#what-each-building-does)</span> | +2% × L spell damage and +1% × L mana | <span class="gi-m">👹&nbsp;[Hack & Slash](../games/hack-and-slash/gear-and-crafting.md#condition-repairs-and-gear)</span> |
| <span class="gi-m">![](../assets/icons/building/healing-spring.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Healing Spring](#what-each-building-does)</span>, <span class="gi-m">![](../assets/icons/building/mana-well.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Mana Well](#what-each-building-does)</span> | 0.05% × L of your maximum health / mana back after every battle round | <span class="gi-m">👹&nbsp;[Hack & Slash](../games/hack-and-slash/gear-and-crafting.md#condition-repairs-and-gear)</span> |
| <span class="gi-m">![](../assets/icons/building/fitness-foundry.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Fitness Foundry](#what-each-building-does)</span> | +1.5% × L stamina | <span class="gi-m">👹&nbsp;[Hack & Slash](../games/hack-and-slash/gear-and-crafting.md#condition-repairs-and-gear)</span> |
| <span class="gi-m">![](../assets/icons/building/travelers-camp.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Traveler's Camp](#what-each-building-does)</span> | +L inventory slots | <span class="gi-m">👹&nbsp;[Hack & Slash](../games/hack-and-slash/gear-and-crafting.md#condition-repairs-and-gear)</span> |
| <span class="gi-m">![](../assets/icons/building/bastion-of-the-chosen.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Bastion of the Chosen](#what-each-building-does)</span> | +15 × L maximum health while you hold the Crown | <span class="gi-m">![](../assets/icons/game/crown-of-chaos.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Crown of Chaos](../games/crown-of-chaos/holding-the-crown.md#buildings)</span> |
| <span class="gi-m">![](../assets/icons/building/pillar-of-the-undying.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Pillar of the Undying](#what-each-building-does)</span> | while you hold the Crown, every 5th point heals 1 + 3 × L | <span class="gi-m">![](../assets/icons/game/crown-of-chaos.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Crown of Chaos](../games/crown-of-chaos/holding-the-crown.md#buildings)</span> |
| <span class="gi-m">![](../assets/icons/building/temporal-nexus.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Temporal Nexus](#what-each-building-does)</span> | while you hold the Crown, each attacker waits 15 + L seconds before attacking again | <span class="gi-m">![](../assets/icons/game/crown-of-chaos.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Crown of Chaos](../games/crown-of-chaos/holding-the-crown.md#buildings)</span> |

### Resource buildings

| Level | Rank needed | Scrap a day | Expedition seconds per energy |
|---|---|---|---|
| 1 | 10 | 3 | 11 |
| 2 | 20 | 3.6 | 12 |
| 3 | 30 | 4.2 | 13 |
| 4 | 40 | 4.8 | 14 |
| 5 | 50 | 5.4 | 15 |
| 6 | 60 | 6 | 16 |
| 7 | 70 | 6.6 | 17 |
| 8 | 80 | 7.2 | 18 |
| 9 | 90 | 7.8 | 19 |
| 10 | 100 | 8.4 | 20 |

## Every night: production

At **00:00 UTC** the [resource buildings](#resource-buildings) put their scrap in your pouch (up to its room), <span class="gi-m">![](../assets/icons/building/the-inn.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[The Inn](#what-each-building-does)</span> adds experience to its pool, and the <span class="gi-m">![](../assets/icons/building/iron-bank.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Iron Bank](#the-iron-bank)</span> adds interest to its pool. Each building produces once a day: if the bot restarts in the middle of the night's production, it finishes the day for exactly the buildings it hadn't reached, and pays nobody twice. If your building's production fails at midnight (the database gives up on it for a moment), the bot tries it again within the day, every 15 minutes, up to 5 times, without a restart: it still produces once, and the night's "A new day has started!" post isn't repeated. If the bot is down at midnight, the day is produced once when it's back; a day the bot was down for entirely isn't made up. Resource buildings keep the fraction of a scrap they couldn't give (3.6 a day pays 3 and keeps 0.6 for the next night), and the next night adds it to its own (0.5 kept and 3.6 make 4.1: 4 paid, 0.1 kept). On a night your pouch is full the whole scrap is lost, the fraction kept all the same.

## Collecting

In **Collect**, each building shows what's waiting and what a collect costs. When the pool is empty, the day's collects are used up, you're short of the scrap a collect costs, or your pouch has no room for what it gives (the <span class="gi-m">![](../assets/icons/building/party-store.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Party Store](#what-each-building-does)</span>'s Mystery Cards, the <span class="gi-m">![](../assets/icons/building/treasure-forge.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Treasure Forge](#what-each-building-does)</span>'s keys, each kind with its own room), the button is off and nothing happens. A double click, or two devices, collect once: a click that comes too late collects nothing, and the collect screen says why ("there's nothing to collect", today's collects used, the scrap it costs, no room in your pouch).

- **The day's collects start again at 00:00 UTC:** a collect at 23:59:59 UTC uses that day's, and at 00:00 UTC the next day's are there.
- A <span class="gi-m">![](../assets/icons/building/nail-factory.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Nail Factory](#what-each-building-does)</span> or <span class="gi-m">![](../assets/icons/building/rope-factory.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Rope Factory](#what-each-building-does)</span> collect that completes a Collector quest shows the quest's rewards on the collect screen.

| Key | Metal Scrap each |
|---|---|
| Bronze Key | 1 |
| Silver Key | 2 |
| Gold Key | 3 |

Keys, <span class="gi-m">![](../assets/icons/item/mystery-card.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Mystery Cards](../items/keys-and-cards/cards-and-relics.md#mystery-card)</span> and scrap go into your pouch, which has room for this much per pouch level:

| In the pouch | Room per pouch level |
|---|---|
| Wood Scrap | 100 |
| Metal Scrap | 100 |
| Leather Scrap | 100 |
| Mystery Cards (scratch cards) | 50 |
| Bronze Keys | 40 |
| Silver Keys | 20 |
| Gold Keys | 10 |

## The Iron Bank

The Iron Bank keeps credits for you and pays interest on them.

1. **Deposit** credits, up to what your level can store (a deposit of your whole wallet, or one that fills the bank exactly to what it stores, goes in).
2. Every night it adds **0.25%** of what's stored to its pool, rounded down to 0.00000001 credits (123.45679099 stored earn 0.30864197 a night; less than 0.000004 stored earns nothing), up to the pool's size. Its screen shows what's stored, the next night's interest and the pool, exactly as the bank holds them; when the pool is full it says that nothing is added until you collect, and when the pool has less room than a night's interest, how much the next night adds. **Collect** the pool for a few <span class="gi-m">![](../assets/icons/item/metal-scrap.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Metal Scrap](../items/materials/scrap.md#metal-scrap)</span>.
3. To take your credits out, **Unbound** them first. After the unbounding period you **Withdraw** them. Nothing is earned while they unbound (what's already in the pool can still be collected).

**A pool that holds more than its size** (one from before the pool's size was enforced) is paid whole: one Collect pays all of it, up to twice its size, for the usual Metal Scrap (the screen says the pool is above its size, and the Collect button says what it pays). Nothing is added at night while the pool is at or above its size. A pool above **twice** its size can't be collected until the staff have looked at it: its screen says so, a Collect says why and moves nothing, and the server's admins are told.

Every credit the Iron Bank moves is in your wallet's history. The Iron Bank's and <span class="gi-m">![](../assets/icons/building/the-inn.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[The Inn](#what-each-building-does)</span>'s screens in `/buildings` list their last 8 nights, collects, deposits and withdrawals, each with what the pool held; a night that found the pool full says **(Pool Full)**. A double click on Collect or Withdraw pays once, and a double click on Start Unbounding starts it once. The night's interest and your Collect at the same moment: the interest goes into the pool once, and every credit is collected once (in that collect, or left in the pool for the next). Start Unbounding just as the night's interest arrives: you get that night's interest if the night came first, and none if your unbounding did (credits that unbound earn nothing).

**When the bank says no, its screen says why** (as public or private as it is), and nothing moves: a deposit that isn't a positive amount (the smallest is 0.00000001 credits; [typed as a plain number](credits-and-runes.md#typing-an-amount), rounded down to 8 decimals: `1.000000009` deposits 1, and `0x10` or `1e3` is refused), more than your wallet holds (the screen says how much you asked for and how much you have, in plain decimals: 0.0000005 Credits) or more than the bank can still store; and anything an older screen still offers that no longer fits: a deposit while your credits unbound, unbounding when nothing is stored, a withdrawal before the unbounding period ends or when nothing unbounds. A second **Withdraw** (a double click, another device) is told there's nothing left to withdraw.

**If something goes wrong** while you deposit, start unbounding or withdraw, its screen says so ("Something went wrong, nothing was withdrawn."), nothing of it happened, and you can try again.

| Level | Rank needed | Credits it stores | Interest a day when full | Pool (collect at least this often) | Unbounding | Metal Scrap to collect |
|---|---|---|---|---|---|---|
| 1 | 2 | 20,000 | 50 credits | 350 credits (7 days) | 3 days | 1 |
| 2 | 4 | 40,000 | 100 credits | 800 credits (8 days) | 4 days | 1 |
| 5 | 10 | 100,000 | 250 credits | 2,750 credits (11 days) | 5 days | 2 |
| 10 | 20 | 200,000 | 500 credits | 8,000 credits (16 days) | 8 days | 3 |
| 25 | 50 | 500,000 | 1,250 credits | 38,750 credits (31 days) | 15 days | 6 |
| 50 | 100 | 1,000,000 | 2,500 credits | 140,000 credits (56 days) | 28 days | 11 |

## Tips

- Upgrading needs both the resources and the rank: check the Preview for what each level gives and the whole road to the last level.
- Collect <span class="gi-m">![](../assets/icons/building/the-inn.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[The Inn](#what-each-building-does)</span> and the <span class="gi-m">![](../assets/icons/building/iron-bank.webp){ .gi .gi-mention width="20" height="20" loading="lazy" }&nbsp;[Iron Bank](#the-iron-bank)</span> before their pools fill up: a full pool earns nothing more.
- Most buildings work without you doing anything; the energy buildings add their energy at the daily refill (00:00 UTC).
