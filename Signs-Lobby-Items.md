# 🪧 Signs and Lobby Items

> Let players join queues and open menus with signs and hotbar items.

[🏠 Home](Home) | [🏆 Queues and Ranked](Queues-Ranked) | [⚙️ Configuration](Configuration)

---

## 🪧 Signs

### Creating a sign
Place a sign and write:

| Line | Content |
|---|---|
| 1 | `[duels]` |
| 2 | Action: `unranked`, `ranked`, `party`, `menu` or `leave` |
| 3 | Kit name *(only for unranked, ranked and party)* |
| 4 | *(empty)* |

The sign is formatted automatically, for example:
```
[Duels]
Ranked
Sumo
sumo
```

Creating signs needs `duels.admin.signs`.

### Actions
| Action | Right click does |
|---|---|
| `unranked` | Join the unranked queue of the kit |
| `ranked` | Join the ranked queue of the kit |
| `party` | Join the party queue of the kit *(party leader)* |
| `menu` | Open the main menu |
| `leave` | Leave the queue |

The texts of the signs can be changed in the language file under `signs`.

> ⚠️ If you change `signs.header` or `signs.action.*` later, old signs stop working and must be placed again.

---

## 🎒 Lobby Items

Hotbar items that players get in the lobby. They are configured in `plugins/Duels/lobby-items.yml`.

```yaml
enabled: false
# Clear the inventory before giving the items
clear-inventory-on-join: false
# Only give the items in these worlds (empty = all worlds)
worlds: []

items:
  unranked:
    material: IRON_SWORD
    slot: 0
    name: "&a&lUnranked &7(Right click)"
    lore:
      - "&7Play casual 1v1 duels."
    action: "menu:unranked"
  ranked:
    material: DIAMOND_SWORD
    slot: 1
    name: "&b&lRanked &7(Right click)"
    action: "menu:ranked"
    glow: true
```

### Options
| Key | Description |
|---|---|
| `enabled` | Turn lobby items on |
| `clear-inventory-on-join` | Clear the inventory before the items are given |
| `worlds` | Only give the items in these worlds (empty = all) |
| `items.<id>.material` | Item material |
| `items.<id>.slot` | Hotbar slot (0-8) |
| `items.<id>.name` / `lore` | Name and lore |
| `items.<id>.glow` | Enchantment glow |
| `items.<id>.action` | What happens on click, see below |

### Actions
| Action | Description |
|---|---|
| `menu:<menu>` | Open a menu: `main`, `unranked`, `ranked`, `party-queue`, `duel`, `party`, `spectate`, `kit-editor`, `leaderboard`, `stats`, `settings` |
| `command:<command>` | Run a command as the player (without `/`) |

Examples:
```yaml
action: "menu:leaderboard"
action: "command:duel stats"
action: "command:spawn"
```

### When are items given?
- When a player joins
- When a player comes back from a match

Players in a match, queue, kit editor or spectator mode don't get the items.

---

## 💡 Tips
- Use `menu:` actions with NPC plugins too: `/duel menu <menu>` opens the same menus
- Set `worlds` to your lobby world so the items don't appear in survival worlds
