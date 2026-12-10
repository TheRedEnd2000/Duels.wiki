# 🏟️ Arenas

> Create arenas, set spawns and the arena area, and understand automatic regeneration.

[🏠 Home](Home) | [🎒 Kits](Kits) | [📜 Commands](Commands)

---

## 🚀 Creating an Arena

1. Go to the place where the arena should be
2. Run `/duels arena create <name>` — the arena editor opens
3. Set **Spawn 1** and **Spawn 2**
4. Set the **arena area** (corner 1 and corner 2)
5. Optional: set the spectator spawn and the arena lobby
6. The info item at the top shows **✔ Ready** when everything is set

> ℹ️ Arenas that are not ready or disabled are **never shown to players** and never used for matches.  
> Kits without a ready arena are hidden from the queues and menus too.

---

## 🧭 Arena Editor

Open it with `/duels arena edit <name>`, from the arena list (`/duels arena`) or the admin menu (`/duels`).

| Row | Items |
|---|---|
| Top | Arena info with setup checklist and status |
| Spawns | Spawn 1 · Spawn 2 · Spectator spawn · Arena lobby |
| Arena area | Corner 1 · Corner 2 · Show area · Wand · Use selection |
| General | Icon · Name · Kits · Enabled |
| Bottom | Teleport · Back · Delete |

### Location items
| Click | Action |
|---|---|
| Left click | Set to your current position |
| Right click | Teleport there |
| Shift + right click | Remove *(only optional locations)* |

### Locations
| Location | Required | Description |
|---|---|---|
| Spawn 1 | ✅ Yes | Spawn of team 1 |
| Spawn 2 | ✅ Yes | Spawn of team 2 |
| Corner 1 + 2 | ✅ Yes | Opposite corners of the arena area |
| Spectator spawn | Optional | Where spectators appear. Without it, a spawn is used |
| Arena lobby | Optional | Where players go after a match in this arena. Without it, the normal lobby is used |

> 💡 Spawns are centered on the block and keep your view direction. Stand where the player should look.

---

## 📐 Arena Area

The arena area is the cuboid between corner 1 and corner 2. It is used for:
- **Regeneration** — blocks inside are reset after every match
- **Leave detection** — see `match.leave-region` in the [Configuration](Configuration#match)

### Setting the area
There are three ways:

**1. In the editor**  
Stand at one corner and left click *Corner 1*, then at the opposite corner and left click *Corner 2*.

**2. With the wand**  
1. Click *Wand* in the editor or use `/duels wand`
2. Left click a block = corner 1, right click a block = corner 2
3. Click *Use selection* in the editor or run `/duels arena setregion <name>`

**3. With commands**
```
/duels wand
/duels arena setregion <name>
```

### Show area
Click *Show area* in the editor to see the edges of the arena area with particles for a few seconds.

> 💡 Make the area large enough: include everything players can build or break, plus some space above for building kits.

---

## ♻️ Regeneration

Duels remembers every block that changes inside the arena area during a match (placed, broken, burned, exploded, liquids ...).  
After the match, only these blocks are reset. The arena shows the status **regenerating** until it is done.

| Status | Meaning |
|---|---|
| `ready` | Free and can be used |
| `in use` | A match is running |
| `regenerating` | Blocks are being reset |
| `disabled / incomplete` | Disabled or not fully set up |

`regeneration.max-ms-per-tick` limits how much time per tick is used for resetting, so big arenas don't cause lag.

> ℹ️ Arenas can't be edited, renamed or deleted while they are in use or regenerating.

---

## 🎒 Kits per Arena

Click *Kits* in the editor to choose which kits can be played in this arena.  
**No selection = all kits allowed.**

Kits can also limit their arenas, see [Kits](Kits). An arena is only used if both allow each other.

---

## 🗂️ Arena Files

Every arena is saved in `plugins/Duels/arenas/<name>.yml`.  
You can copy arena files between servers. The world must exist with the same name.

---

## 💡 Tips
- Build several copies of popular arenas so more matches can run at the same time
- Use `/duels arena list` to see the status of all arenas
- If an arena is in another world, that world must be loaded (e.g. with Multiverse) when the server starts
- Disable an arena with the *Enabled* button while you rebuild it
