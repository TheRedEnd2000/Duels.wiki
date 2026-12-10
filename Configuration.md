# ⚙️ Configuration

> Complete reference for `config.yml`

[🏠 Home](Home) | [📜 Commands](Commands) | [🔑 Permissions](Permissions)

---

## 📄 Full config.yml

```yaml
config-version: 6

# Language file in plugins/Duels/messages/ (en, de or your own messages_xx.yml)
language: en

storage:
  # SQLITE, MYSQL, MARIADB or YAML
  type: SQLITE
  # Table prefix for SQLITE / MYSQL / MARIADB
  table-prefix: "duels_"
  # Auto save interval in minutes
  autosave-minutes: 5
  # Delete ELO and layouts of a kit when the kit is deleted
  delete-kit-stats-with-kit: false
  mysql:
    host: localhost
    port: 3306
    database: duels
    username: root
    password: ""
    use-ssl: false
    pool:
      maximum-pool-size: 8
      minimum-idle: 2
      connection-timeout: 10000
      max-lifetime: 1800000

lobby:
  # Send players back to their old location instead of the lobby
  return-to-previous-location: false
  # Teleport players to the lobby when they join the server
  teleport-on-join: false

match:
  countdown:
    seconds: 5
    title: true
    chat: false
    # Freeze players during the countdown
    freeze: true
    # Items that can be used during the countdown
    allowed-items:
      - "GOLDEN_APPLE"
      - "ENCHANTED_GOLDEN_APPLE"
      - "POTION"
      - "SPLASH_POTION"
      - "LINGERING_POTION"
      - "COOKED_BEEF"
  # Maximum match duration in seconds (-1 = no limit)
  max-duration: 600
  ending:
    # Seconds between the result and sending everyone back
    seconds: 15
    fireworks:
      enabled: true
      # Fireworks per wave, interval in ticks (20 = 1 second)
      amount: 4
      interval: 15
  rematch:
    enabled: true
    # Rematches after ranked matches are unranked
    ranked-stays-ranked: false
    # Use the same arena for the rematch
    same-arena: false
  # TELEPORT_BACK, ELIMINATE or NONE
  leave-region: TELEPORT_BACK
  # Allow PvP in arenas even if a protection plugin denies it
  override-pvp-protection: true
  # Minutes the post match inventories can be viewed
  inventory-view-minutes: 5
  chat:
    # Separate chat for players in a match
    isolate: false

queue:
  # Action bar while queued
  action-bar: true
  # Give a "leave queue" item while queued
  give-leave-item: true

ranked:
  default-elo: 1000
  k-factor: 32
  min-change: 1
  max-change: 50
  # Unranked wins required before ranked queues can be joined (0 = disabled)
  required-unranked-wins: 0
  # ELO range for ranked matchmaking
  elo-range:
    start: 100
    increase: 10
    every-seconds: 5
    max: 1000

party:
  # AUTO, DUELS or PARTIES
  provider: AUTO
  max-size: 8
  invite-expiry-seconds: 60
  # Team size of the party queue (2 = 2v2)
  queue-team-size: 2
  # Party members may still join solo queues
  allow-solo-queue: false
  disband-when-alone: false
  # Messages starting with this go to the party chat
  chat-prefix: "@"

requests:
  expiry-seconds: 60

bets:
  # Needs Vault + an economy plugin
  enabled: false
  step: 10
  max: 10000
  # Tax in percent
  tax-percent: 0

rewards:
  # Placeholders: %player% %opponent% %kit% %arena% %elo_change% %type%
  default:
    win:
      money: 0
      commands: []
    loss:
      money: 0
      commands: []
  ranked:
    win:
      money: 0
      commands: []
    loss:
      money: 0
      commands: []

rules:
  # No damage ticks in combo mode (vanilla 20)
  combo-no-damage-ticks: 3
  # Sumo: blocks below spawn height that count as fallen off
  sumo-fall-distance: 3

regeneration:
  # Milliseconds per tick for arena resets
  max-ms-per-tick: 15

replays:
  # Needs the free plugin PacketEvents
  enabled: true
  # Replays are deleted when they are older than this many days (0 = never)
  keep-days: 7
  # Only the last X matches of every player are kept (0 = no limit)
  keep-per-player: 20
  # Recording stops after this many minutes
  max-length-minutes: 30

spectate:
  announce: true
  # Spectators go back to where they started spectating
  return-to-previous-location: true

scoreboard:
  enabled: true
  update-ticks: 20
  # Show a scoreboard in the lobby too
  lobby: false
  # Coloured name tags: own team / enemies
  team-colors: true
  own-team-color: "&a"
  enemy-team-color: "&c"
  health-below-name: true

leaderboards:
  size: 10
  refresh-seconds: 300

stats:
  match-history-size: 280
  date-format: "dd.MM.yyyy HH:mm"

restrictions:
  # Worlds in which nobody can duel / queue
  disabled-worlds:
    - "banned_world_name_here"
  commands:
    # BLACKLIST or WHITELIST
    mode: BLACKLIST
    list:
      - "spawn"
      - "lobby"
      - "hub"
      - "home"
      - "sethome"
      - "back"
      - "tpa"
      - "tpaccept"
      - "tpahere"
      - "heal"
      - "feed"
      - "kit"
      - "kits"
      - "ec"
      - "enderchest"
      - "invsee"
      - "fly"
      - "gamemode"
      - "gm"
      - "vault"
      - "pv"
    # Always allowed (besides /duel and /duels)
    always-allowed:
      - "msg"
      - "r"
      - "tell"

menus:
  click-sound: true
  default-kit-icon: IRON_SWORD
  default-arena-icon: GRASS_BLOCK
  # Colour of kit and arena names
  kit-name-color: "&b"
  arena-name-color: "&a"
  # Word to cancel chat input (names, search, bets)
  cancel-word: "cancel"
  chat-input-timeout-seconds: 60

items:
  # Names and lore are in the language file
  rematch:
    enabled: true
    material: PAPER
    slot: 1
  leave-match:
    enabled: true
    material: RED_BED
    slot: 8
  spectator-teleport:
    enabled: true
    material: COMPASS
    slot: 0
  spectator-leave:
    enabled: true
    material: RED_BED
    slot: 8
  queue-leave:
    enabled: true
    material: RED_DYE
    slot: 8
  wand:
    enabled: true
    material: BLAZE_ROD
    slot: 0

sounds:
  menu-click: UI_BUTTON_CLICK
  countdown: BLOCK_NOTE_BLOCK_HAT
  match-start: ENTITY_ENDER_DRAGON_GROWL
  victory: UI_TOAST_CHALLENGE_COMPLETE
  defeat: ENTITY_VILLAGER_NO

update-checker:
  enabled: true
```

> ⚠️ Never change `config-version`. New options are added automatically when the plugin updates.

---

## 📖 Section Reference

### General
| Key | Description |
|---|---|
| `language` | Language file from `plugins/Duels/messages/` (`en`, `de` or your own `messages_xx.yml`) |
| `update-checker.enabled` | Notify admins about new versions on join |

### Storage
| Key | Description |
|---|---|
| `storage.type` | `SQLITE`, `MYSQL`, `MARIADB` or `YAML` |
| `storage.table-prefix` | Prefix for all database tables |
| `storage.autosave-minutes` | How often player data is saved |
| `storage.delete-kit-stats-with-kit` | Delete kit ELO and layouts when a kit is deleted |
| `storage.mysql.*` | Connection settings for MySQL / MariaDB |

See [Storage and Migration](Storage-Migration).

### Lobby
| Key | Description |
|---|---|
| `lobby.return-to-previous-location` | After a match, players go back to where they were instead of the lobby |
| `lobby.teleport-on-join` | Teleport players to the lobby when they join |

> ℹ️ If no lobby is set, players are sent back to the location where they started.

### Match
| Key | Description |
|---|---|
| `match.countdown.seconds` | Countdown before the fight starts (kits can override this, see [Kit Rules](Kit-Rules)) |
| `match.countdown.title` / `chat` | Show the countdown as title / in chat |
| `match.countdown.freeze` | Players can't move during the countdown |
| `match.countdown.allowed-items` | Items that can be used during the countdown |
| `match.max-duration` | Maximum match length in seconds, then it ends as a draw (`-1` = no limit) |
| `match.ending.seconds` | Seconds between the result and sending everyone back |
| `match.ending.fireworks.enabled` | Fireworks around the winner until the match is over |
| `match.ending.fireworks.amount` | Fireworks per wave |
| `match.ending.fireworks.interval` | Ticks between waves (20 = 1 second) |
| `match.rematch.enabled` | Give a rematch item after 1v1 matches |
| `match.rematch.ranked-stays-ranked` | Rematches after ranked matches are ranked too |
| `match.rematch.same-arena` | Use the same arena for the rematch |
| `match.leave-region` | What happens if a player leaves the arena area: `TELEPORT_BACK`, `ELIMINATE` or `NONE` |
| `match.override-pvp-protection` | Allow PvP in arenas even if a protection plugin (e.g. WorldGuard) denies it |
| `match.inventory-view-minutes` | How long the post-match inventories can be opened from the chat |
| `match.chat.isolate` | Players in a match only see the chat of their match |

### Queue
| Key | Description |
|---|---|
| `queue.action-bar` | Show the queue status in the action bar |
| `queue.give-leave-item` | Give a "leave queue" item while queued |

### Ranked
| Key | Description |
|---|---|
| `ranked.default-elo` | Starting ELO of every player |
| `ranked.k-factor` | How strong ELO changes are |
| `ranked.min-change` / `max-change` | Limits for one ELO change |
| `ranked.required-unranked-wins` | Unranked wins needed before ranked can be played (`0` = off) |
| `ranked.elo-range.*` | Matchmaking range: starts at `start`, grows by `increase` every `every-seconds`, up to `max` |

See [Queues and Ranked](Queues-Ranked).

### Party
| Key | Description |
|---|---|
| `party.provider` | `AUTO`, `DUELS` or `PARTIES` (see [Parties](Parties)) |
| `party.max-size` | Maximum members |
| `party.invite-expiry-seconds` | How long invites are valid |
| `party.queue-team-size` | Team size of the party queue (`2` = 2v2) |
| `party.allow-solo-queue` | Party members may still join solo queues |
| `party.disband-when-alone` | Disband the party when only the leader is left |
| `party.chat-prefix` | Messages starting with this go to the party chat |

### Requests
| Key | Description |
|---|---|
| `requests.expiry-seconds` | How long duel requests are valid |

### Bets
| Key | Description |
|---|---|
| `bets.enabled` | Allow bets in duel requests (needs Vault + economy plugin) |
| `bets.step` | Amount added / removed per click |
| `bets.max` | Maximum bet |
| `bets.tax-percent` | Part of the pot that is removed |

> ℹ️ If bets are disabled, the bet button is not shown in the duel menu.

### Rewards
At the end of a match, rewards from `config.yml` are given to the winners and losers.  
Duels looks for a section named like the match type and uses `default` if there is none:

| Section | Used for |
|---|---|
| `rewards.unranked` | Unranked queue |
| `rewards.ranked` | Ranked queue |
| `rewards.duel` | Duel requests |
| `rewards.party-queue` | Party queue |
| `rewards.party-duel` | Party duels |
| `rewards.party-split` | Party split |
| `rewards.default` | Every type without its own section |

No rewards are given for draws.

| Key | Description |
|---|---|
| `*.win.money` / `*.loss.money` | Money for winners / losers (needs Vault) |
| `*.win.commands` / `*.loss.commands` | Console commands |

Placeholders in commands: `%player%`, `%opponent%`, `%kit%`, `%arena%`, `%elo_change%`, `%type%`

```yaml
rewards:
  ranked:
    win:
      money: 50
      commands:
        - "give %player% diamond 1"
```

### Rules
| Key | Description |
|---|---|
| `rules.combo-no-damage-ticks` | No damage ticks in Combo mode (vanilla is 20) |
| `rules.sumo-fall-distance` | Blocks below the spawn height that count as fallen off in Sumo |

### Regeneration
| Key | Description |
|---|---|
| `regeneration.max-ms-per-tick` | Time per tick for resetting arenas. Lower = less lag, slower resets |

### Replays
| Key | Description |
|---|---|
| `replays.enabled` | Record matches (needs PacketEvents) |
| `replays.keep-days` | Delete replays older than this (`0` = never) |
| `replays.keep-per-player` | Only keep the last X matches per player (`0` = no limit) |
| `replays.max-length-minutes` | Recording stops after this time |

### Spectate
| Key | Description |
|---|---|
| `spectate.announce` | Tell the players when someone starts spectating |
| `spectate.return-to-previous-location` | Spectators go back to where they started spectating |

### Scoreboard
| Key | Description |
|---|---|
| `scoreboard.enabled` | Show the Duels scoreboard (lines are in the language file) |
| `scoreboard.update-ticks` | Update interval |
| `scoreboard.lobby` | Show a scoreboard in the lobby too |
| `scoreboard.team-colors` | Coloured name tags for own team / enemies |
| `scoreboard.health-below-name` | Show health below the name in matches |

> ℹ️ If the scoreboard is disabled, the scoreboard toggle is hidden in the player settings.

### Leaderboards & Stats
| Key | Description |
|---|---|
| `leaderboards.size` | Players per leaderboard |
| `leaderboards.refresh-seconds` | How often leaderboards are recalculated |
| `stats.match-history-size` | Matches stored per player in the history |
| `stats.date-format` | Date format in menus |

### Restrictions
| Key | Description |
|---|---|
| `restrictions.disabled-worlds` | Worlds in which nobody can duel or queue |
| `restrictions.commands.mode` | `BLACKLIST` (block the listed commands) or `WHITELIST` (only allow them) in matches |
| `restrictions.commands.list` | Commands for the mode above |
| `restrictions.commands.always-allowed` | Always allowed (besides `/duel` and `/duels`) |

Players with `duels.bypass.commands` can use every command.

### Menus
| Key | Description |
|---|---|
| `menus.click-sound` | Play a sound on clicks |
| `menus.default-kit-icon` / `default-arena-icon` | Icon for new kits / arenas |
| `menus.kit-name-color` / `arena-name-color` | Colour of kit and arena names |
| `menus.cancel-word` | Word to cancel chat input (names, search, bets) |
| `menus.chat-input-timeout-seconds` | Chat input is cancelled after this time |

### Items
Hotbar items used in matches, queues and while spectating. Each item has `enabled`, `material` and `slot`.  
Names and lore are set in the language file under `items`.

| Item | Used for |
|---|---|
| `rematch` | Ask for a rematch after a 1v1 |
| `leave-match` | Leave after the match |
| `spectator-teleport` | Teleport to a player while spectating |
| `spectator-leave` | Stop spectating |
| `queue-leave` | Leave the queue |
| `wand` | Arena selection wand |

For the lobby hotbar see [Signs and Lobby Items](Signs-Lobby-Items).

### Sounds
| Event | Default Sound |
|---|---|
| `menu-click` | `UI_BUTTON_CLICK` |
| `countdown` | `BLOCK_NOTE_BLOCK_HAT` |
| `match-start` | `ENTITY_ENDER_DRAGON_GROWL` |
| `victory` | `UI_TOAST_CHALLENGE_COMPLETE` |
| `defeat` | `ENTITY_VILLAGER_NO` |

---

## 🌍 Language Files

All messages, menu names and lores, scoreboards and item names are in `plugins/Duels/messages/messages_<language>.yml`.

- Colour codes: `&a`, `&l` ... and hex colours `&#RRGGBB` (1.16+)
- `%prefix%` is replaced with the prefix of the file
- New keys are added automatically after updates

---

## 💡 Tips
- Use `/duels reload` after changing the config or language files
- Keep `regeneration.max-ms-per-tick` low on busy servers
- Set `storage.type: MYSQL` if several servers should share the statistics
- Add `restrictions.disabled-worlds` for worlds like the spawn or a creative world
