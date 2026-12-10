# 📏 Kit Rules

> Modes and rules decide how a kit is played.

[🏠 Home](Home) | [🎒 Kits](Kits) | [⚙️ Configuration](Configuration)

---

## 🎮 Modes

The mode is chosen in the kit menu (*Mode*). Changing the mode loads the default rules of that mode.

| Mode | Description |
|---|---|
| **Classic** | Normal fight to the death |
| **Sumo** | No damage — whoever falls off or into water loses |
| **Boxing** | No damage — first to land the set number of hits wins |
| **Combo** | Almost no hit delay, fast combos |
| **Build UHC** | Fight with building, lava and water, no natural regeneration |

### Mode presets
| Mode | Changed rules |
|---|---|
| Classic | Default rules |
| Sumo | Hunger off, fall damage off, drop items off, pick up items off |
| Boxing | Hunger off, fall damage off, hits to win = 100 |
| Combo | Hunger off, fall damage off |
| Build UHC | Building on, natural regeneration off, drop items on, ender pearl cooldown 0 |

### Mode settings in `config.yml`
| Key | Description |
|---|---|
| `rules.combo-no-damage-ticks` | Hit delay in Combo mode (vanilla 20) |
| `rules.sumo-fall-distance` | Blocks below the spawn height that count as fallen off in Sumo |

---

## 📋 Rules

Open the rules menu from the kit menu (*Rules*). The rules are sorted into four categories.

### ⚔️ Combat
| Rule | Type | Default | Description |
|---|---|---|---|
| 1.8 combat | On/Off | Off | 1.8 style combat, no attack cooldown |
| Friendly fire | On/Off | Off | Team members can hit each other |
| Max health | Number (2–100) | 20 | Maximum health in half hearts |
| Ender pearl cooldown | Number (0–60) | 0 | Seconds between two pearls |
| Hits to win | Number (1–1000) | 100 | Hits to win, added up in teams *(Boxing only)* |

### 🌍 World
| Rule | Type | Default | Description |
|---|---|---|---|
| Building | On/Off | On | Players can place blocks |
| Break map | On/Off | Off | Players can break the arena itself, not only placed blocks |
| Fall damage | On/Off | On | Players take fall damage |
| Death in water | On/Off | Off | Falling into water loses *(not in Sumo, there it's always on)* |
| Block interaction | Menu | Nothing | Which blocks can be used, see below |

### 🧍 Player
| Rule | Type | Default | Description |
|---|---|---|---|
| Hunger | On/Off | On | The hunger bar goes down |
| Natural regeneration | On/Off | On | Health regenerates by itself |
| Drop items | On/Off | Off | Items can be dropped |
| Pick up items | On/Off | On | Items can be picked up |

### ⏱️ Flow
| Rule | Type | Default | Description |
|---|---|---|---|
| Countdown | Number (0–30) | Config | Seconds until the fight starts. Shows the value of `match.countdown.seconds` until it is changed |

### Clicks
| Click | On/Off rules | Number rules |
|---|---|---|
| Left click | Toggle | +1 |
| Right click | Toggle | −1 |
| Shift click | — | ±10 |

The **Reset** button sets all rules back to the preset of the current mode.

> ℹ️ Placed blocks can always be broken when *Building* is on. *Break map* additionally allows breaking blocks of the arena. Everything is reset after the match, see [Regeneration](Arenas#️-regeneration).

---

## 🚪 Block Interaction

By default players can't use any blocks (doors, chests ...). In the *Block interaction* menu you can allow groups:

| Group | Examples |
|---|---|
| Doors | Oak door, iron door |
| Trapdoors | All trapdoors |
| Fence gates | All fence gates |
| Buttons | Stone button, wooden buttons |
| Levers | Lever |
| Pressure plates | Pressure plates, tripwire |
| Containers | Chest, barrel, shulker box, furnace ... |
| Workstations | Crafting table, anvil, enchanting table ... |
| Beds | All beds |
| Redstone | Repeater, comparator, note block ... |
| Other | Everything else that can be clicked |

Use *Allow everything* / *Block everything* to change all groups at once.

---

## 💡 Tips
- Build UHC kits need an arena area that includes enough space for building
- Set *Max health* to 40 for longer fights, or to 2 for one-hit kits
- Use *Countdown* 0 for kits that should start instantly
