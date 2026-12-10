# 🎒 Kits

> Create kits, configure them in the kit menu and let players arrange their own layouts.

[🏠 Home](Home) | [📏 Kit Rules](Kit-Rules) | [🏟️ Arenas](Arenas)

---

## 🚀 Creating a Kit

1. Put the items and armor of the kit into your inventory
2. Run `/duels kit create <name>` — your inventory becomes the kit and the kit menu opens
3. Choose the **mode** and the **rules**
4. Enable **Ranked** and/or **Unranked** so the kit appears in the queues

> ℹ️ A kit is only shown to players if it is enabled, has items, the player has the kit permission (if set) and at least one [arena](Arenas) is ready for it.

---

## 🧭 Kit Menu

Open it with `/duels kit edit <name>`, from the kit list (`/duels kit`) or the admin menu (`/duels`).

### Contents
| Item | Description |
|---|---|
| Set contents | Your current inventory becomes the kit contents |
| Load | Puts the kit into your inventory, to change it |
| Effects | Potion effects given at the start of every match |

### Appearance
| Item | Description |
|---|---|
| Icon | Item shown in all menus (pick from your inventory or search) |
| Name | Rename the kit. Statistics are kept |
| Description | Lines shown below the kit name in menus. Colour codes allowed |

### Game
| Item | Description |
|---|---|
| Mode | How the kit is played, see [Kit Rules](Kit-Rules#-modes) |
| Rules | Building, hunger, fall damage, countdown ... see [Kit Rules](Kit-Rules) |
| Arenas | Arenas this kit can be played in. **No selection = all arenas** |

### Queues & Access
| Item | Description |
|---|---|
| Ranked | Kit can be played in the ranked queue |
| Unranked | Kit can be played in the unranked queue |
| Editable | Players can arrange the items in the [kit editor](#️-kit-editor) |
| Permission | Only players with this permission see the kit. Suggested: `duels.kit.<name>` |
| Enabled | Disabled kits can't be selected anywhere |
| Delete | Deletes the kit (with confirmation) |

> 💡 Duel requests and party fights can use every enabled kit, even if Ranked and Unranked are off.

---

## 🧪 Effects

In the effects menu you can add potion effects to the kit:

| Click | Action |
|---|---|
| Click (inactive effect) | Add the effect |
| Left click | Remove the effect |
| Right click | Raise the level |
| Shift click | Change the duration (or the whole match) |

Use *Search* to find effects by name and *Show only active* to hide the others.

Effects are given when the match starts and removed afterwards.

---

## ✏️ Kit Editor

Players can arrange the items of editable kits:

1. `/duel editkit [kit]` or the *Kit editor* button in the main menu
2. The kit is put into the inventory — move the items to the wanted slots
3. Click **Save**, **Reset** (default layout) or **Cancel**

The layout is used in every match with this kit. Adding or removing items is not possible — the layout must contain exactly the kit items.

> ℹ️ The player's inventory is saved before and restored after the kit editor.

---

## 🗂️ Kit Files

Every kit is saved in `plugins/Duels/kits/<name>.yml`.  
Kit ELO and layouts are stored in the [storage backend](Storage-Migration). Set `storage.delete-kit-stats-with-kit: true` to remove them when a kit is deleted.

---

## 💡 Tips
- Use `/duels kit save <name>` to quickly update the items without opening the menu
- Use `/duels kit seticon <name>` with an item in your hand to set the icon
- Give special kits a permission and sell it in your store
- Leaderboards per kit are based on the kit ELO, see [Queues and Ranked](Queues-Ranked)
