# 🛠️ Settings

> Personal settings every player can change for themselves.

[🏠 Home](Home) | [📋 Menus](Menu-Overview)

---

## 🚀 Opening the Settings

- `/duel settings`
- Main menu → *Settings*

Click a setting to turn it on or off. Settings are saved per player in the [storage backend](Storage-Migration).

---

## ⚙️ Available Settings

| Setting | Default | Description |
|---|---|---|
| Duel requests | On | Others can send you duel requests |
| Party invites | On | Others can invite you to parties |
| Spectators | On | Others may watch your matches |
| Scoreboard | On | Shows the Duels scoreboard |

### Hidden settings
Some settings are only shown when they can be used:

| Setting | Hidden when |
|---|---|
| Party invites | The [Parties](Parties) plugin manages parties |
| Scoreboard | `scoreboard.enabled: false` in `config.yml` |

The remaining settings are centered automatically.

---

## 💡 Tips
- Staff with `duels.spectate.bypass` can watch matches even if spectators are disabled
- The texts of the settings can be changed in the language file under `gui.settings`
