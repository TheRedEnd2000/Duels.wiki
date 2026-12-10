# 📋 Menu Overview

> All in-game GUI menus and how to access them.

[🏠 Home](Home) | [📜 Commands](Commands)

---

## 👤 Player Menus

| Menu | Command | Permission |
|---|---|---|
| Main menu | `/duel` | `duels.use` |
| Duel setup | `/duel <player>` | `duels.use` |
| Unranked queue | `/duel menu unranked` | `duels.use` |
| Ranked queue | `/duel menu ranked` | `duels.queue.ranked` |
| Party | `/duel party` | `duels.party` |
| Spectate | `/duel spectate` | `duels.spectate` |
| Kit editor | `/duel editkit` | `duels.use` |
| Leaderboard | `/duel top` | `duels.use` |
| Statistics | `/duel stats [player]` | `duels.use` |
| Replays | `/duel replays [player\|all]` | `duels.replay` |
| Settings | `/duel settings` | `duels.use` |

## 🛠️ Admin Menus

| Menu | Command | Permission |
|---|---|---|
| Admin menu | `/duels` | `duels.admin` |
| Arena list | `/duels arena` | `duels.admin` |
| Arena editor | `/duels arena edit <arena>` | `duels.admin` |
| Kit list | `/duels kit` | `duels.admin` |
| Kit menu | `/duels kit edit <kit>` | `duels.admin` |

---

## 📖 Menu Descriptions

### Main Menu
The start page for players: your profile (ELO, wins, win rate ...) at the top, then *Unranked*, *Ranked*, *Duel*, *Party*, *Spectate*, *Kit editor*, *Leaderboard*, *Statistics* and *Settings*.

Buttons for things that can't be used are hidden — for example *Ranked* if no ranked kit has a ready arena. The other buttons move to the middle.

### Duel Setup
Opens when you challenge a player. Choose the **kit**, the **arena** and the **bet**. Without a choice, a random kit or arena is used.  
The bet button is only shown if [bets](Configuration#bets) are enabled.

### Queue Menus
All kits of the queue with the number of players fighting and waiting. Click a kit to join, click again to leave. See [Queues and Ranked](Queues-Ranked).

### Party Menu
Create or join a party, see the members and start party fights. See [Parties](Parties).

### Spectate Menu
All running matches. Click to watch. See [Spectating](Spectating).

### Kit Editor
Choose a kit and arrange its items. See [Kits](Kits#️-kit-editor).

### Leaderboard
Top players by ELO, wins, kills and more, or by the ELO of one kit. See [Queues and Ranked](Queues-Ranked#-leaderboards).

### Statistics
Your statistics or those of another player: ELO, wins, losses, K/D, win streak, matches and the ELO of every kit.

| Button | Description |
|---|---|
| Match history | The last matches with result, kit, arena, type, duration and ELO change. Click a match to watch its replay |
| Replays | Replays of this player *(only with PacketEvents and permission)* |
| Search | Left click: search a player, right click: back to your own statistics |

### Replays
All replays of a player. Click to watch, shift + right click to delete (with `duels.replay.delete`). See [Replays](Replays).

### Settings
Personal settings like duel requests and spectators. See [Settings](Settings).

### Post-Match Inventory
After a match, click a player name in the chat summary to see their inventory and armor at the end of the match, plus health, food, potion effects, potions left and match statistics (hits, longest combo, damage dealt).  
Available for `match.inventory-view-minutes`.

### Admin Menu
| Button | Description |
|---|---|
| Arenas | Arena list and editor, see [Arenas](Arenas) |
| Kits | Kit list and kit menu, see [Kits](Kits) |
| Matches | Running matches. Click to spectate, shift + right click to end |
| Wand | Get the arena selection wand |
| Reload | Reload config and language files |

---

## 🧭 Navigation

All menus use:
- **Back buttons** to return to the previous menu
- **Next / Previous page** buttons for long lists (shift click skips 10 pages)
- **Chat input** for names, searches and bets — type `cancel` (`menus.cancel-word`) to cancel

> ℹ️ All texts of the menus can be changed in the language file under `gui`.
