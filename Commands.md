# 📜 Commands

> All available commands. See [Permissions](Permissions) for required permission nodes.

[🏠 Home](Home) | [🔑 Permissions](Permissions) | [⚙️ Configuration](Configuration)

---

## 🔤 Command Aliases

| Command | Aliases | Used for |
|---|---|---|
| `/duel` | `/1v1` | Players |
| `/duels` | `/dueladmin`, `/da` | Admins |

---

## 👤 Player Commands

| Command | Description | Permission |
|---|---|---|
| `/duel` | Open the main menu | `duels.use` |
| `/duel help` | Show available commands | `duels.use` |
| `/duel <player> [kit]` | Challenge a player | `duels.use` |
| `/duel accept <player>` | Accept a duel request | `duels.use` |
| `/duel deny <player>` | Deny a duel request | `duels.use` |
| `/duel queue <kit> [ranked\|party]` | Join a queue | `duels.use` (+ `duels.queue.ranked`) |
| `/duel leave` | Leave your queue, match or spectating | `duels.use` |
| `/duel spectate [player]` | Watch a match | `duels.spectate` |
| `/duel stats [player]` | Show statistics | `duels.use` |
| `/duel top` | Open the leaderboards | `duels.use` |
| `/duel editkit [kit]` | Arrange your kit layout | `duels.use` |
| `/duel settings` | Open your personal settings | `duels.use` |
| `/duel replays [player\|all]` | Open the replay list | `duels.replay` / `duels.replay.others` |
| `/duel replay <id>` | Watch a replay | `duels.replay` |
| `/duel menu <menu>` | Open a menu directly | `duels.use` |
| `/duel party ...` | Party commands, see below | `duels.party` |

---

## 👥 Party Commands

| Command | Description |
|---|---|
| `/duel party` | Open the party menu |
| `/duel party create` | Create a party |
| `/duel party invite <player>` | Invite a player |
| `/duel party accept <player>` | Accept an invite |
| `/duel party deny <player>` | Deny an invite |
| `/duel party join <leader>` | Join an open party |
| `/duel party leave` | Leave your party |
| `/duel party kick <player>` | Kick a member *(leader)* |
| `/duel party promote <player>` | Make a member the new leader *(leader)* |
| `/duel party disband` | Disband the party *(leader)* |
| `/duel party open` | Open or close your party *(leader)* |
| `/duel party duel <leader>` | Challenge another party *(leader)* |
| `/duel party split [kit]` | Split the party into two teams and fight *(leader)* |
| `/duel party chat <message>` | Write in the party chat (or start the message with `@`) |
| `/duel party info` | Show party members |

> ℹ️ If the [Parties](Parties) plugin is used, managing parties (create, invite, kick ...) is done with the commands of that plugin.

---

## 🛠️ Admin Commands

All admin commands need `duels.admin`.

| Command | Description |
|---|---|
| `/duels` | Open the admin menu |
| `/duels arena [create\|delete\|edit\|list] <arena>` | Manage arenas |
| `/duels arena setspawn <arena> <a\|b\|spectator\|lobby>` | Set a spawn to your position |
| `/duels arena setregion <arena>` | Use your wand selection as the arena area |
| `/duels arena rename <arena> <new name>` | Rename an arena |
| `/duels arena tp <arena>` | Teleport to an arena |
| `/duels arena enable\|disable <arena>` | Enable or disable an arena |
| `/duels kit [create\|save\|delete\|edit\|load\|seticon\|list] <kit>` | Manage kits |
| `/duels kit rename <kit> <new name>` | Rename a kit |
| `/duels lobby <set\|reset\|tp>` | Manage the lobby location |
| `/duels wand` | Get the arena selection wand |
| `/duels stats <get\|set\|add\|remove\|reset\|setkitelo> <player> ...` | View or change player statistics |
| `/duels match list` | List running matches |
| `/duels match end <id>` | End a running match |
| `/duels migrate <yaml\|sqlite\|mysql\|mariadb>` | Migrate data to another storage |
| `/duels reload` | Reload config and messages |

---

## 📝 Command Details

### `/duel <player> [kit]`
Opens the duel setup menu for the target player. There you can choose:
- the **kit** (or a random one)
- the **arena** (or a random one)
- the **bet** (only if [bets](Configuration#bets) are enabled)

The request expires after `requests.expiry-seconds`.

### `/duel queue <kit> [ranked|party]`
```
/duel queue nodebuff
/duel queue nodebuff ranked
/duel queue nodebuff party
```
Without a kit, the queue menu opens. See [Queues and Ranked](Queues-Ranked).

### `/duel menu <menu>`
Opens a menu directly. Useful for NPCs or other plugins.

| Menu | Opens |
|---|---|
| `main` | Main menu |
| `unranked` | Unranked queue |
| `ranked` | Ranked queue |
| `party-queue` | Party queue |
| `duel` | Player selection for a duel |
| `party` | Party menu |
| `spectate` | Running matches |
| `kit-editor` | Kit editor |
| `leaderboard` | Leaderboards |
| `stats` | Own statistics |
| `settings` | Personal settings |

### `/duels arena`
| Subcommand | Description |
|---|---|
| `(none)` | Open the arena list |
| `create <n>` | Create an arena and open the editor |
| `delete <n>` | Delete an arena (not while it is used) |
| `edit <n>` | Open the arena editor |
| `list` | List all arenas with status |
| `setspawn <n> <a\|b\|spectator\|lobby>` | Set a location to your position |
| `setregion <n>` | Set the arena area from your wand selection |
| `rename <n> <new>` | Rename the arena |
| `tp <n>` | Teleport to the arena |
| `enable <n>` / `disable <n>` | Enable or disable the arena |

### `/duels kit`
| Subcommand | Description |
|---|---|
| `(none)` | Open the kit list |
| `create <n>` | Create a kit from your inventory |
| `save <n>` | Replace the kit contents with your inventory |
| `delete <n>` | Delete the kit |
| `edit <n>` | Open the kit settings menu |
| `load <n>` | Put the kit into your inventory |
| `seticon <n>` | Use the item in your hand as icon |
| `rename <n> <new>` | Rename the kit |
| `list` | List all kits |

### `/duels stats`
```
/duels stats get <player>
/duels stats set <player> <stat> <value>
/duels stats add <player> <stat> <value>
/duels stats remove <player> <stat> <value>
/duels stats reset <player> [stat|all]
/duels stats setkitelo <player> <kit> <elo>
```
Stats: `elo`, `wins`, `losses`, `draws`, `kills`, `deaths`, `winstreak`, `best_winstreak`, `matches`

Examples:
- `/duels stats add Steve wins 5` — give Steve 5 wins
- `/duels stats reset Steve` — reset all stats of Steve, including kit ELO
- `/duels stats setkitelo Steve sumo 1200` — set Steve's Sumo ELO to 1200

### `/duels migrate`
Copies all player data to another storage type. See [Storage and Migration](Storage-Migration).
