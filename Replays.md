# 🎬 Replays

> Every match is recorded automatically and can be watched again later.

[🏠 Home](Home) | [👁️ Spectating](Spectating) | [⚙️ Configuration](Configuration)

---

## 📋 Requirements

- **[PacketEvents](https://modrinth.com/plugin/packetevents)** must be installed
- `replays.enabled: true` in `config.yml`

Without PacketEvents, matches are not recorded and the replay buttons are hidden.

---

## 🚀 Watching a Replay

- `/duel replays` — your own replays
- `/duel replays <player>` — replays of another player
- `/duel replays all` — all replays
- Statistics menu → *Replays*
- Match history → click a match

Click an entry in the list to start the replay. The replay is shown in the arena where the match was played — the arena world must be loaded.

> ℹ️ A replay is available as soon as the match is over.

---

## 🎮 Controls

While watching, your hotbar is replaced with these items:

| Item | Description |
|---|---|
| Players | Teleport to a player of the replay |
| « 10 seconds | Rewind 10 seconds |
| Pause / Play | Pause or continue. At the end: start again |
| 10 seconds » | Skip 10 seconds |
| Speed | Switch between 0.25x, 0.5x, 1x, 2x and 4x |
| Leave replay | Stop watching |

The action bar shows the state, the time, the speed and the players.  
Eliminations are announced in the chat with the replay time.

After the replay you go back to where you started watching.

---

## ⚙️ Configuration

```yaml
replays:
  enabled: true
  keep-days: 7
  keep-per-player: 20
  max-length-minutes: 30
```

| Key | Description |
|---|---|
| `enabled` | Record matches |
| `keep-days` | Replays older than this are deleted (`0` = never) |
| `keep-per-player` | Only the last X matches of every player are kept (`0` = no limit) |
| `max-length-minutes` | Recording stops after this time |

Replays are stored in `plugins/Duels/replays/`.

---

## 🔑 Permissions

| Permission | Default | Description |
|---|---|---|
| `duels.replay` | ✅ true | Watch replays of own matches |
| `duels.replay.others` | ✅ true | Watch replays of other players |
| `duels.replay.delete` | 🔒 op | Delete replays (shift + right click in the list) |

---

## 💡 Tips
- Replays are a great tool for staff to check reports of cheating
- Remove `duels.replay.others` if players should only see their own replays
- Lower `keep-per-player` or `keep-days` if the replays folder gets too big
