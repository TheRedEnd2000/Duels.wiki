# 💾 Storage and Migration

> Choose a storage backend and migrate Duels player data between YAML, SQLite, MySQL and MariaDB.

[🏠 Home](Home) | [⚙️ Configuration](Configuration) | [📜 Commands](Commands)

---

## 📌 Supported Storage Types

| Type | Use Case |
|---|---|
| `YAML` | Small servers, simple manual inspection, file-based storage |
| `SQLITE` | Default option, single-file database, no external server needed |
| `MYSQL` | Larger servers or several servers sharing statistics |
| `MARIADB` | Same as MySQL, with the MariaDB driver |

The active backend is configured in `config.yml`:
```yaml
storage:
  type: SQLITE
```

---

## ⚙️ Storage Configuration

### YAML and SQLite

Both need no connection settings. Data is stored inside the plugin folder.

### MySQL / MariaDB

MySQL and MariaDB use the `storage.mysql.*` section:
```yaml
storage:
  type: MYSQL
  table-prefix: "duels_"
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
```

| Key | Description |
|---|---|
| `table-prefix` | Prefix for every table, useful if several plugins share one database |
| `pool.maximum-pool-size` | Maximum open connections |
| `pool.minimum-idle` | Connections kept open while idle |
| `pool.connection-timeout` | Milliseconds to wait for a connection |
| `pool.max-lifetime` | Milliseconds before a connection is renewed |

---

## 🗄️ What is stored where

Only **player data** uses the storage backend. Everything set up by admins is always stored in files.

| Data | Location |
|---|---|
| Statistics, kit ELO, kit layouts, settings | Storage backend |
| Match history | Storage backend |
| Kits | `plugins/Duels/kits/` |
| Arenas | `plugins/Duels/arenas/` |
| Lobby location | `plugins/Duels/locations.yml` |
| Lobby hotbar items | `plugins/Duels/lobby-items.yml` |
| Replays | `plugins/Duels/replays/` |
| Saved inventories (crash protection) | `plugins/Duels/data/states/` |

### Database tables

| Table | Content |
|---|---|
| `duels_players` | Global statistics and settings |
| `duels_kit_stats` | ELO, wins and losses per kit |
| `duels_layouts` | Kit layouts from the kit editor |
| `duels_matches` | Match history |
| `duels_match_players` | Players of every match |
| `duels_schema` | Database version |

### YAML layout

| Path | Purpose |
|---|---|
| `data/players/<uuid>.yml` | All data of one player, including match history |

---

## 🔁 Migration

Run:
```
/duels migrate <yaml|sqlite|mysql|mariadb>
```

What happens:
1. All player data is copied from the current backend to the target backend
2. `storage.type` in `config.yml` is changed to the target automatically
3. **Restart the server** to use the new backend

> ⚠️ For `mysql` and `mariadb`, fill in `storage.mysql.*` **before** running the command. The connection settings are used for the target.

### Safety
- Only one migration can run at a time
- Migrating to the backend that is already active is blocked
- The old data is **not deleted** — you can switch back by changing `storage.type`
- Make a backup of the plugin folder and the database before migrating

---

## 💡 Tips
- Start with `SQLITE`, switch to `MYSQL` later with `/duels migrate mysql`
- Use the same MySQL database on several servers to share statistics and leaderboards
- `storage.autosave-minutes` controls how often data is saved — data is also saved when a player leaves
