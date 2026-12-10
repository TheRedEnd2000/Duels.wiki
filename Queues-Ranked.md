# 🏆 Queues and Ranked

> Unranked, ranked and party queues, ELO, matchmaking, rewards and leaderboards.

[🏠 Home](Home) | [🎒 Kits](Kits) | [👥 Parties](Parties) | [⚙️ Configuration](Configuration)

---

## 🎯 Match Types

| Type | How to start | ELO |
|---|---|---|
| **Unranked** | Unranked queue | ❌ |
| **Ranked** | Ranked queue | ✅ |
| **Duel** | `/duel <player>` request | ❌ |
| **Party queue** | Party queue (e.g. 2v2) | ❌ |
| **Party duel** | `/duel party duel <leader>` | ❌ |
| **Party split** | `/duel party split [kit]` | ❌ |

---

## 📥 Joining a Queue

- Main menu → *Unranked* or *Ranked* → click a kit
- `/duel queue <kit> [ranked|party]`
- [Signs](Signs-Lobby-Items) or [lobby items](Signs-Lobby-Items)

Players leave the queue with `/duel leave` or by clicking the kit again in the queue menu.

The queue menu shows for every kit how many players are fighting and waiting. While queued, the action bar shows the waiting time (`queue.action-bar`).

### Who sees which kits
Only kits that are **enabled**, have the **Unranked / Ranked** option on, can be used by the player (kit permission) and have a **ready arena** are shown. If no kit is available, the button is hidden in the main menu.

---

## 📈 Ranked and ELO

Every player has a **global ELO** and an **ELO per kit**. Both start at `ranked.default-elo`.

- Ranked matchmaking uses the **kit ELO**
- After a ranked match, the winner gains and the loser loses ELO
- The change depends on the ELO difference: beating a stronger player gives more

| Key | Description |
|---|---|
| `ranked.k-factor` | How strong ELO changes are (higher = bigger changes) |
| `ranked.min-change` | Minimum change per match |
| `ranked.max-change` | Maximum change per match |
| `ranked.required-unranked-wins` | Wins needed before ranked can be played (`0` = off) |

### Matchmaking range
Players are only matched if their ELO difference is inside the range of **both** players.  
The range grows while waiting, so nobody waits forever:

```yaml
ranked:
  elo-range:
    start: 100        # range when joining
    increase: 10      # added every ...
    every-seconds: 5  # ... seconds
    max: 1000         # never larger than this
```

Example: after 30 seconds the range is `100 + 6 × 10 = 160`.

---

## 👥 Party Queue

- Only the **party leader** can join
- The party needs exactly `party.queue-team-size` members (default `2` = 2v2)
- All members must be online and not busy

See [Parties](Parties).

---

## 🎁 Rewards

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

```yaml
rewards:
  default:
    win:
      money: 10
      commands:
        - "eco give %player% 10"
    loss:
      money: 0
      commands: []
  ranked:
    win:
      money: 50
      commands: []
    loss:
      money: 0
      commands: []
```

Placeholders: `%player%`, `%opponent%`, `%kit%`, `%arena%`, `%elo_change%`, `%type%`

---

## 🏁 End of a Match

- The winner gets a title, a sound and fireworks until everyone is sent back
- A summary is sent to the chat. Click a player name to see their inventory after the match
- After 1v1 matches, both players get a **rematch** item. If both click it, a new match starts
- After `match.ending.seconds`, everyone goes back to the lobby (or the arena lobby / previous location)

---

## 📊 Leaderboards

Open with `/duel top` or the main menu.

| Category | Sorted by |
|---|---|
| ELO, Wins, Losses, Draws, Kills, Deaths, Win streak, Best win streak, Matches | Global statistic |
| ELO per kit | Kit ELO (only ranked kits) |

Leaderboards are refreshed every `leaderboards.refresh-seconds` and show `leaderboards.size` players.  
For holograms and scoreboards use the [leaderboard placeholders](Placeholders#-leaderboard-placeholders).

---

## 💡 Tips
- Lower `ranked.k-factor` (e.g. 16) for slower ELO changes
- Raise `ranked.elo-range.increase` on small servers so players find matches faster
- Use `/duels stats setkitelo <player> <kit> <elo>` to fix ELO values
