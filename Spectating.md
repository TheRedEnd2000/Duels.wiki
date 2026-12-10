# 👁️ Spectating

> Watch running matches live.

[🏠 Home](Home) | [🎬 Replays](Replays) | [📋 Menus](Menu-Overview)

---

## 🚀 How to Spectate

- Main menu → *Spectate* → click a match
- `/duel spectate` — opens the list of running matches
- `/duel spectate <player>` — watch the match of a player

The list shows the teams, kit, arena, state, time and number of spectators of every match.

---

## 🎮 While Spectating

| Item | Description |
|---|---|
| Compass | Teleport to a player of the match |
| Bed | Stop spectating |

- Spectators are invisible to the players and can fly
- They can't interact with the arena, items or players
- When the match ends, spectators are sent back automatically
- `/duel leave` also stops spectating

With `spectate.return-to-previous-location: true`, spectators go back to where they started spectating. Otherwise they go to the lobby.

---

## 🔒 Privacy

Players can disable spectators for their own matches in the [settings](Settings).  
Staff with `duels.spectate.bypass` can still watch.

| Permission | Description |
|---|---|
| `duels.spectate` | Spectate matches |
| `duels.spectate.bypass` | Spectate even if a player disabled spectators |
| `duels.spectate.silent` | Spectate without the announcement |

`spectate.announce: true` tells the players in the match when someone starts spectating.

---

## 🛠️ Admin Match List

In the admin menu (`/duels` → *Matches*) admins see all running matches.  
**Shift + right click** a match to end it. The same works with `/duels match end <id>`.

---

## 💡 Tips
- Items for spectators can be changed in `config.yml` under `items.spectator-teleport` and `items.spectator-leave`
- To rewatch a match after it ended, use [Replays](Replays)
