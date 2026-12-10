# 🔑 Permissions

> All permission nodes for Duels.

[🏠 Home](Home) | [📜 Commands](Commands)

---

## 👤 Player Permissions

These are granted to all players by default (`default: true`).

| Permission | Description |
|---|---|
| `duels.use` | Use `/duel` (menu, requests, queues, stats, kit editor, settings) |
| `duels.queue.ranked` | Join ranked queues |
| `duels.party` | Use parties |
| `duels.spectate` | Spectate matches |
| `duels.replay` | Watch replays of own matches |
| `duels.replay.others` | Watch replays of other players' matches |

---

## 🛠️ Admin Permissions

These default to **op only**.

| Permission | Description |
|---|---|
| `duels.admin` | All admin features (`/duels`) |
| `duels.admin.signs` | Create Duels signs |
| `duels.spectate.bypass` | Spectate players who disabled spectators |
| `duels.spectate.silent` | Spectate without being announced |
| `duels.bypass.commands` | Use every command during a match |
| `duels.replay.delete` | Delete replays in the replay menu |

---

## 🎒 Kit Permissions

Every kit can have its own permission. Set it in the kit settings menu (see [Kits](Kits)).  
The suggested node is `duels.kit.<kitname>`, but you can use any node.

Players without the permission do not see the kit in any menu.

---

## 📋 Permission Summary

| Feature | Permission | Default |
|---|---|---|
| Menu, requests, queues | `duels.use` | ✅ true |
| Ranked queues | `duels.queue.ranked` | ✅ true |
| Parties | `duels.party` | ✅ true |
| Spectate | `duels.spectate` | ✅ true |
| Own replays | `duels.replay` | ✅ true |
| Replays of others | `duels.replay.others` | ✅ true |
| Spectate bypass | `duels.spectate.bypass` | 🔒 op |
| Silent spectate | `duels.spectate.silent` | 🔒 op |
| All commands in match | `duels.bypass.commands` | 🔒 op |
| Delete replays | `duels.replay.delete` | 🔒 op |
| Create signs | `duels.admin.signs` | 🔒 op |
| Full admin | `duels.admin` | 🔒 op |

---

## 💡 Tips

- Use **[LuckPerms](https://luckperms.net/)** for fine-grained permission management
- All nodes are **lowercase**
- `duels.admin` includes `duels.admin.signs`, `duels.spectate.bypass`, `duels.bypass.commands` and `duels.replay.delete`
- Remove `duels.replay.others` if players should only see their own replays
