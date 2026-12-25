---
title: "Super stakers"
icon: guide/nav
nav_emoji: "🧱"
---

# 🧱 Super stakers

A super staker is a Runebase wallet that stakes for others: holders delegate their RUNES to it, and it produces blocks with their weight. Register yours with the bot and the server can see how reliably it produces blocks: every 8 hours it earns a point if it did, and a reliable one with delegations holds the super staker role.

Open it from `/start` → **Activities** → **Super Stakers**, or with the **Super Stakers** button under the server's Runebase network info post (that one opens the list only for you).

## The list

**Super Stakers** lists every registered super staker that is verified (one still waiting for its verification isn't listed): its address, its owner, its delegates, its **score** (its points out of its cycles, as a percentage: 3 points in 4 cycles is **75% (3/4)**; a staker with no cycle yet shows **0%**) and the blocks it produced. **How to become a Super Staker** and **How to Delegate** walk you through the wallet's setup.

Pick one in **Select a Super Staker** to see it on its own: its address, its note and its delegations, **5 a page** (each delegate with its weight, fee and the block it started at), with **Next** and **Previous**; **Back to Super Stakers Overview** returns to the list.

## Registering yours

1. **My Super Staker** → **Register Super Staker Address**, and type your super staker's address. An address the Runebase node calls invalid is refused ("You entered an invalid address!"), and nothing is registered.
2. The screen then asks you to **verify** it: send **any amount of RUNES from that address** to the deposit address it shows (your own deposit address, the same as **Pouch → Buy Credits**).
3. Only a payment **from the super staker's address** verifies it; one from any other address doesn't. Once it's verified the bot tells you by DM, and your super staker is in the list. If another player had that address verified, theirs is switched off then: the payment shows you hold the address. Registering someone else's address without paying from it changes nothing for them.

The RUNES you sent aren't lost: like any [deposit](credits-and-runes.md#deposits), they become credits in your wallet at 20 confirmations.

The bot hears of your payment twice, when it's sent and when it's in a block: if it missed the first (a restart), the second verifies your super staker. A payment the bot missed both times (it was down then, an upgrade say) is still credited, but verifies nothing: still asked to verify a few minutes after the payment's first confirmation? Send another payment from the super staker's address.

## Your note, and disabling it

On **My Super Staker**, **Edit Note** opens a box with your super staker's public note; what you save is shown with it in the list. **Disable Super Staker** asks first (**Cancel** keeps it); once you confirm, it leaves the list and you can register an address again.

When nothing could be saved, **My Super Staker** says why, under the screen as it is: you already have a super staker (registered from another screen, also at the same moment), your super staker was disabled since the screen was drawn (so there's no note to edit, or nothing left to disable: **Confirm** pressed twice says so), or the bot couldn't save it (try again later). A note saved from two screens at once keeps the one saved last.

A registration the bot was stopped in the middle of (a restart) is there or it isn't, never half: **My Super Staker** shows which.

## A point every 8 hours

At **00:00, 08:00 and 16:00 UTC** every verified super staker gets a **cycle**, and a **point** if it produced a block in the last 8 hours. Your score is your points out of your cycles. **Each cycle counts once:** should the cycle ever run twice within the same 8 hours, the second run counts nothing and posts nothing. **A restart at a cycle's time** (the bot stopping just before 00:00, 08:00 or 16:00 and back just after) doesn't cost it: the bot counts that cycle once as soon as it's back, a few minutes late; a cycle is missed only after a crash, when it was down past the next cycle too (the latest one is counted), or when the Runebase node was too slow to answer about your staker before the bot stopped.

The results are posted in the server's experience channel: who earned a point, who failed to produce a block in the past 8 hours, and who got or lost the role.

## The super staker role

At each cycle:

- **You get the role** when your super staker has at least one delegation and produced a block within the last **72 hours**.
- **You lose it** when it has no delegations left, or produced no block for more than 72 hours.

So a super staker that stops producing blocks keeps the role for 3 days, but gets no points meanwhile; one whose delegators all left loses it at the next cycle.

## Tips

- Keep your super staker's wallet online and staking: every 8 hours without a block is a cycle without a point.
- Verify from the super staker's own address: a payment from any other address does nothing for the verification (it's still credited as a deposit).
