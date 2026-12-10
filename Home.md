# ⚔️ Duels Wiki

> 1v1, ranked, party and team duels with kits, arenas, automatic arena regeneration and replays!

[🏠 Home](Home) | [⚙️ Configuration](Configuration) | [📜 Commands](Commands) | [🔑 Permissions](Permissions) | [🔄 Placeholders](Placeholders) | [🏟️ Arenas](Arenas) | [🎒 Kits](Kits) | [📋 Menus](Menu-Overview)

---

## 🌟 Overview

**Duels** adds a complete PvP duel system to your Minecraft server.  
Players challenge each other, join unranked or ranked queues, fight in parties, watch running matches and rewatch their fights as replays. Everything is set up in-game through menus.

---

## 📋 Requirements

| Dependency | Required | Notes |
|---|---|---|
| [PacketEvents](https://modrinth.com/plugin/packetevents) | Optional | Required for [Replays](Replays) |
| [PlaceholderAPI](https://modrinth.com/plugin/placeholderapi) | Optional | Enables placeholders in scoreboards, holograms etc. |
| [Vault](https://www.spigotmc.org/resources/vault.34315/) + economy plugin | Optional | Required for [bets](Configuration#bets) and money rewards |
| [Parties](https://www.spigotmc.org/resources/parties.3709/) | Optional | Use Parties instead of the built-in party system |

---

## 🚀 Quick Start

1. Drop `Duels.jar` (and optionally `PacketEvents.jar`) into your `/plugins` folder
2. Restart the server
3. Set the lobby: `/duels lobby set`
4. Create an arena: `/duels arena create <name>` and set both spawns and the arena area in the editor (see [Arenas](Arenas))
5. Put the kit items into your inventory and create a kit: `/duels kit create <name>` (see [Kits](Kits))
6. Players open the menu with `/duel` and start fighting!

---

## ✨ Features

- ⚔️ Duel requests with kit, arena and bet selection
- 🏆 Unranked, ranked (ELO) and party queues
- 👥 Built-in party system with party duels, party queue and party split, or support for the **Parties** plugin
- 🎒 Kits with modes (Classic, Sumo, Boxing, Combo, Build UHC), rules, effects and block interaction settings
- ✏️ Kit editor: players arrange their own kit layouts
- 🏟️ Arenas with automatic regeneration after every match
- 👁️ Spectator mode with teleport menu
- 🎬 Replays of every match (with PacketEvents)
- 📊 Statistics, match history and leaderboards (global and per kit)
- 🎆 Fireworks, titles and sounds at the end of every match
- 🔁 Rematch item after 1v1 matches
- 🪧 Signs and lobby hotbar items
- 📋 Scoreboard for matches, queues and the lobby
- 🌍 Multi-language support (EN, DE)
- 💾 SQLite, MySQL, MariaDB and YAML storage with migration
- 🔌 PlaceholderAPI integration and a developer API

---

## 🔧 Version Compatibility

| Minecraft Version | Support |
|---|---|
| 1.20.5 – latest | ✅ Supported via version-specific platform modules |
| 1.13.x – 1.20.4 | ✅ Supported |
| 1.9.4 – 1.12.2 | ℹ️ Legacy support |
| 1.8.8 | ℹ️ Legacy support |

---

## 🌍 Supported Languages

| Code | Language |
|---|---|
| `en` | English (default) |
| `de` | German |

You can add your own language by copying `messages/messages_en.yml` to `messages/messages_<code>.yml` and setting `language: <code>` in `config.yml`.

---

## 📚 Documentation

### Core
- [⚙️ Configuration](Configuration) — Full config.yml reference
- [💾 Storage and Migration](Storage-Migration) — Storage backends and migration
- [📜 Commands](Commands) — All player & admin commands
- [🔑 Permissions](Permissions) — All permission nodes
- [🔄 Placeholders](Placeholders) — PlaceholderAPI integration

### Setup
- [🏟️ Arenas](Arenas) — Create and set up arenas
- [🎒 Kits](Kits) — Create and configure kits
- [📏 Kit Rules](Kit-Rules) — All kit rules and modes
- [🪧 Signs and Lobby Items](Signs-Lobby-Items) — Signs and hotbar items

### Gameplay
- [🏆 Queues and Ranked](Queues-Ranked) — Queues, ELO and matchmaking
- [👥 Parties](Parties) — Party system and Parties plugin support
- [👁️ Spectating](Spectating) — Watching running matches
- [🎬 Replays](Replays) — Recording and watching replays

### Menus
- [📋 Menu Overview](Menu-Overview) — All GUI menus
- [🛠️ Settings](Settings) — Personal player settings

### Developers
- [🧩 Developer API](Developer-API) — API and events

---

## 🆘 Support

- 💬 Join the [Discord](https://discord.gg/7x2fzYKucZ) for help & bug reports
- 🐛 **Do NOT report bugs as reviews on SpigotMC**
- 📖 Check this wiki first before asking
