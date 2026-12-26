---
title: "Chess"
icon: guide/nav
nav_emoji: "♟️"
---

# ♟️ Chess

**Where to play:** Discord
{ .where-to-play }

Chess against the bot or against another player. Chess has its own leaderboards (all-time and monthly).

**Where:** `/start` → **Activities** → **Chess**.

## Against the bot (Singleplayer)

**Chess** → **Singleplayer**: pick your side (white, black or random) and a difficulty, then start the game and play against the bot. Pick your move from the menus or type it (SAN Input); the bot answers each move. A move typed wrong is refused on your board (with the moves you can play) and the bot doesn't move. When your king is in check the board says so and offers only the moves that answer it; a piece with more than 25 moves lists the rest in a second menu.

The bot is the Stockfish chess engine, at the strength of the difficulty:

| Difficulty | The bot plays like | It looks |
|---|---|---|
| easy | a beginner (rated 800) | 3 moves ahead, 0.15 seconds a move |
| medium | a strong club player (rated 2100) | 11 moves ahead, about 2 seconds a move |
| hard | at full strength | 30 moves ahead, up to 25 seconds a move |

The bot sees the whole game, every move played so far, not only the board as it stands: like a player at the table, it knows when a position has come up before.

If the engine doesn't answer in time (its thinking time and 5 seconds more), it plays the best move it had found when it had looked far enough ahead; otherwise your move isn't made either, your board says "Something went wrong: your move wasn't made. Try again in a moment.", and the game is as it was. The same if the bot's database has a problem as your winning move is paid: the move isn't made, nothing is paid, and your board says so; play it again. A move the bot has to answer, made in the last seconds before the bot restarts, isn't made either: your board says "The bot is restarting: your move wasn't made. Try again in a minute.", and the game is as it was; a game you start as black then says "The bot is restarting: the game didn't start. Try again in a minute." and no game is made.

A move clicked twice at once, or from two devices, is played once with the bot's answer; the other click shows "The board changed: here it is now. That move wasn't played." with the board as it is now. While the bot thinks (up to 25 seconds on hard), other players' games go on and anyone can start a new one.

A game you start as black (or the random side makes you black) opens with the bot's first move: your board comes once the bot has moved (up to 25 seconds on hard), and meanwhile other players can start theirs. A start that can't go ahead yet (your last game unfinished, or too soon after it: see below) says so at once, without waiting for anyone else's game.

**Forfeit** asks first (**Cancel** keeps playing); a forfeited game is a loss.

- **Only a win pays:** experience, credits and maybe scrap (table below), and chess points on the leaderboards:

  | Difficulty | Experience | Chess points |
  |---|---|---|
  | easy | 15 | 2 |
  | medium | 20 | 3 |
  | hard | 35 | 5 |

- A loss pays nothing, and neither does a draw or a forfeit. A game is drawn by a stalemate, insufficient material, the fifty-move rule, or **the same position a third time** (by your move or the bot's), and the screen says which.
- **Only the first 5 wins of a UTC day pay.** The next day pays again. A win counts for the day it was decided in: a win at 23:59:59 UTC is that day's, and the next day still has its 5.
- A new game can start **3 hours** after your last one started, and only once that game is over: a start pressed on an older screen, twice at once or from the web app while it isn't starts nothing, and the screen says to finish or forfeit it first and shows its board.
- Wins also complete the [Chess - Win quests](../account/quests.md#every-quest), which pay their own experience and rewards.
- A win pays once, even when the winning move is clicked twice.

| Difficulty | Credits (always) | Also, each on its own chance |
|---|---|---|
| easy | ![Credits](../assets/icons/currency/credits.webp){ .gi .gi-inline width="24" height="24" loading="lazy" } 15 to 25 credits | ![Leather Scrap](../assets/icons/item/leather-scrap.webp){ .gi .gi-inline width="24" height="24" loading="lazy" } 1 [Leather Scrap](../items/materials/scrap.md#leather-scrap) 25%, ![Metal Scrap](../assets/icons/item/metal-scrap.webp){ .gi .gi-inline width="24" height="24" loading="lazy" } 1 [Metal Scrap](../items/materials/scrap.md#metal-scrap) 25%, ![Wood Scrap](../assets/icons/item/wood-scrap.webp){ .gi .gi-inline width="24" height="24" loading="lazy" } 1 [Wood Scrap](../items/materials/scrap.md#wood-scrap) 25% |
| medium | ![Credits](../assets/icons/currency/credits.webp){ .gi .gi-inline width="24" height="24" loading="lazy" } 25 to 50 credits | ![Leather Scrap](../assets/icons/item/leather-scrap.webp){ .gi .gi-inline width="24" height="24" loading="lazy" } 2 [Leather Scrap](../items/materials/scrap.md#leather-scrap) 25%, ![Metal Scrap](../assets/icons/item/metal-scrap.webp){ .gi .gi-inline width="24" height="24" loading="lazy" } 2 [Metal Scrap](../items/materials/scrap.md#metal-scrap) 25%, ![Wood Scrap](../assets/icons/item/wood-scrap.webp){ .gi .gi-inline width="24" height="24" loading="lazy" } 2 [Wood Scrap](../items/materials/scrap.md#wood-scrap) 25% |
| hard | ![Credits](../assets/icons/currency/credits.webp){ .gi .gi-inline width="24" height="24" loading="lazy" } 50 to 85 credits | ![Leather Scrap](../assets/icons/item/leather-scrap.webp){ .gi .gi-inline width="24" height="24" loading="lazy" } 3 [Leather Scrap](../items/materials/scrap.md#leather-scrap) 25%, ![Metal Scrap](../assets/icons/item/metal-scrap.webp){ .gi .gi-inline width="24" height="24" loading="lazy" } 3 [Metal Scrap](../items/materials/scrap.md#metal-scrap) 25%, ![Wood Scrap](../assets/icons/item/wood-scrap.webp){ .gi .gi-inline width="24" height="24" loading="lazy" } 3 [Wood Scrap](../items/materials/scrap.md#wood-scrap) 25% |

Credits always come; each scrap rolls on its own.

## Against other players (Multiplayer)

**A multiplayer game pays nothing:** no credits, experience, chess points or quest progress. You play for the game.

### The challenge

**Chess** → **Multiplayer**: pick the member to challenge, then the settings:

- **Public** (the board is shown in the server's chess channel, for everyone to watch) or **Private** (only the two of you see it);
- **Normal** (3 minutes a move) or **Blitz**: a clock for each side, from 5 to 125 minutes.

**Challenge User** posts the challenge in the chess channel, mentioning you both, with **Accept** and **Decline**: only the challenged player can answer. Your screen says it's sent and has **Cancel Challenge** until they answer, and the way back (**Activities Menu**, **Chess Menu**): you can wait elsewhere, and when they accept, that screen shows the game. A challenge nobody answers expires after **5 minutes** (the channel and your screen say so). The challenged player can also accept it from **View Active Games**.

If the challenge's post is deleted (by the server's staff) as it's accepted, the game starts all the same: both of you get your boards.

You can't challenge yourself, a bot or someone who isn't in the server, and you can have one open challenge or game with the same player at a time (with other players, as many as you like). Only the game's two players can play it: a button for a game you aren't in is refused on your own screen, and never costs either player the game. A game belongs to the server it was started in: its buttons used in another server (a player of both servers, a copied button) say the game isn't found there and change nothing. Anything refused changes nothing and says why: on your own screen (your menu or your board) for a second click, a move out of turn or a Cancel after the game started; privately under the challenge's message or on a button that isn't yours.

### Playing

Sides are drawn at random; white moves first. On your turn your screen has your moves: pick a piece and a move and press **Execute Move** (a piece with more than 25 moves, a queen in an open position, lists the rest in a second menu, **Select a move (more moves)**), or type the move into **SAN Input** (`e4`, `Nf3`, `O-O`, `exd6`, `e8=Q`). Castling, en passant and promotion (to any piece) work both ways. A move that breaks the rules, or comes when it isn't your turn, is refused on your board, which says why and stays as it was. Your move shows on your opponent's screen with their moves, and a public game's board in the chess channel follows the game.

Discord lets the bot update your screen through your last click for 15 minutes, and a blitz game can run much longer. After that, a screen in the channel (the menu you challenged from) is still updated; a private one (the board **Accept** showed you) can't be: open **View Active Games** to see the board and your moves.

A game ends with a checkmate, a resignation, or in a draw by stalemate, insufficient material (a king against a king and a knight, for example), the fifty-move rule or **threefold repetition**: the same position a third time in the game ends it in a draw, whoever repeats it. A position is the same when the same pieces stand on the same squares with the same player to move, and the same castling and en passant captures possible (a king that walked out and back has lost its castling, so the position before isn't the same one). Both screens and the public board say how the game ended.

### Resigning

While a game runs, both players' screens have **Resign** (on your turn and on your opponent's). It asks first: **Cancel** brings your board back, **Yes, resign** ends the game at once as a loss for you. Your screen, your opponent's and the public board say who resigned and who won. A resigned game pays nothing, like every multiplayer game. **Yes, resign** clicked twice, or at the moment your opponent moves or a timer runs out, ends the game once (a second click is told privately that the game is already over).

### The timers

- **3 minutes a move:** when your time is up, the bot plays a random legal move for you, and both screens say so ("Timed out! Random move made: …"), and so does a public game's board in the chess channel.
- **12 minutes away** (no click of yours for 12 minutes) and you forfeit: your opponent wins, and both screens say so. Any click on your board starts your 12 minutes again, even one that lands the very moment they run out.
- **Blitz:** your clock runs only during your turns. When it runs out you lose on time. A move that lands the very moment it runs out still counts, but leaves you no time: you lose as your next turn starts. A random move the 3-minute timer plays for you takes its time off your clock too, and your clock starts again from what's left at your next turn.

Only your own moves count: when your move and the turn timer's random move land at the same moment, your move is played; a timer that fires as the game ends doesn't change the result.

If the server's chess channel is changed or removed during your game, the game goes on: your screens, the moves and the timers work as usual, and a public game's board keeps following the game in the channel it was posted in (a new channel set meanwhile gets nothing); a challenge you cancel after the change is marked canceled where it was posted. (A new challenge needs a chess channel.) If a moderator deletes the challenge or the board, nothing else changes: you can still cancel the challenge, it still expires, and the game goes on, on your screens.

**If the bot restarts during your game,** a restart never counts against you: the player to move gets a DM and **15 minutes** before any timer counts again (a blitz clock is paused through them). A challenge waiting at a restart expires once it's 5 minutes old, and its message in the chess channel then says so.

### Your games and your history

**View Active Games** lists your challenges and games (with none, the multiplayer menu says so): pick one to see your board again (your moves on your turn), to wait on (or cancel) a challenge you sent, or to accept one sent to you. It lists every one: the games in progress first, then the challenges sent to you, then the ones you sent, newest first; past 25 (Discord's limit for a list) the menu turns pages (**More games**, **Earlier games**), and the screen says how many you have. A challenge cancelled (or declined, or expired) after the list was drawn says so on that screen, with the way back, when you pick it.

**Chess History** (in the Chess menu) shows every game you played, single player and multiplayer, as white or black, move by move, newest first; its menu shows only your single-player or only your multiplayer games (picking one starts at its newest game). **Export FEN** gives you, privately, the position on the board at the move shown (finished games only).

## Tips

- Chess pays only 5 wins a day; a hard win pays the most.
