# 🔄 Placeholders
> PlaceholderAPI integration for scoreboards, chat, holograms, and more.
[🏠 Home](Home) | [⚙️ Configuration](Configuration)
---
## 📋 Requirements
- **[PlaceholderAPI](https://modrinth.com/plugin/placeholderapi)** must be installed and enabled
- The expansion is registered automatically by Duels, no `/papi ecloud download` needed
- Placeholders work in any plugin that supports PlaceholderAPI (scoreboards, chat plugins, holograms, etc.)
---
## 🧩 Placeholder Format
```
%duels_<type>%
%duels_<type>_<kit>%
%duels_top_<stat>_<rank>_<name|value>%
```
Replace `<kit>` with the kit name (e.g. `sumo`).  
Replace `<rank>` with a number like `1`, `2`, `3`, etc.  
Replace `<stat>` with one of the stat types listed below.

> 💡 Empty values (no party, not in a match ...) return the text set under `placeholders.none` / `placeholders.not-in-match` in the language file (default `-`).
---
## 👤 Player Statistics
| Placeholder | Returns |
|---|---|
| `%duels_elo%` | Global ELO |
| `%duels_wins%` | Wins |
| `%duels_losses%` | Losses |
| `%duels_draws%` | Draws |
| `%duels_kills%` | Kills |
| `%duels_deaths%` | Deaths |
| `%duels_winstreak%` | Current win streak |
| `%duels_best_winstreak%` | Best win streak |
| `%duels_matches%` | Played matches |
| `%duels_kd%` | Kill/death ratio |
| `%duels_winrate%` | Win rate in percent |
| `%duels_kit_elo_<kit>%` | ELO in a kit |
| `%duels_kit_wins_<kit>%` | Wins in a kit |
| `%duels_kit_losses_<kit>%` | Losses in a kit |

### Examples
```
%duels_elo%              → 1243
%duels_winrate%          → 61.5
%duels_kit_elo_sumo%     → 1180
%duels_kit_wins_sumo%    → 42
```
---
## 📍 Player Status
| Placeholder | Returns |
|---|---|
| `%duels_in_match%` | `true` / `false` |
| `%duels_in_queue%` | `true` / `false` |
| `%duels_spectating%` | `true` / `false` |
| `%duels_queue_kit%` | Kit of the current queue |
| `%duels_queue_type%` | Queue type (Unranked, Ranked, Party) |
| `%duels_queue_time%` | Waiting time, e.g. `1:24` |
| `%duels_queue_players%` | Players in the same queue |
---
## ⚔️ Match Placeholders
Only filled while the player is in a match.

| Placeholder | Returns |
|---|---|
| `%duels_match_kit%` | Kit name |
| `%duels_match_arena%` | Arena name |
| `%duels_match_type%` | Match type |
| `%duels_match_state%` | Starting, Running, Ending |
| `%duels_match_duration%` | Match time, e.g. `2:07` |
| `%duels_match_id%` | Match id |
| `%duels_match_opponent%` | Opponent name (or team names) |
| `%duels_match_opponent_health%` | Opponent health in hearts |
| `%duels_match_opponent_ping%` | Opponent ping |
| `%duels_match_opponent_elo%` | Opponent ELO |
| `%duels_match_health%` | Own health in hearts |
| `%duels_match_hits%` | Own hits |
| `%duels_match_combo%` | Current combo |
| `%duels_match_countdown%` | Seconds left in the start or end countdown |

### Alternative names
For scoreboards made for other duel plugins, these aliases also work:

| Placeholder | Same as |
|---|---|
| `%duels_game_kit%` | `match_kit` |
| `%duels_game_arena%` | `match_arena` |
| `%duels_game_opponent_name%` | `match_opponent` |
| `%duels_game_opponent_health%` | `match_opponent_health` |
| `%duels_game_opponent_rating%` | `match_opponent_elo` |
| `%duels_game_player_name%` | Own display name |
| `%duels_game_player_health%` | `match_health` |
| `%duels_game_player_rating%` | Own ELO |
| `%duels_game_starting_seconds%` | `match_countdown` |
| `%duels_game_ending_seconds%` | Seconds until the match closes |
---
## 👥 Party Placeholders
| Placeholder | Returns |
|---|---|
| `%duels_party_in%` | `true` / `false` |
| `%duels_party_size%` | Members |
| `%duels_party_online%` | Online members |
| `%duels_party_leader%` | Leader name |
| `%duels_party_is_leader%` | `true` / `false` |
| `%duels_party_members%` | Online member names, comma separated |

These also work when the [Parties](Parties) plugin is used.
---
## 🌐 Server Placeholders
| Placeholder | Returns |
|---|---|
| `%duels_online_in_matches%` | Players in matches |
| `%duels_online_in_queue%` | Players in queues |
| `%duels_running_matches%` | Running matches |
| `%duels_queue_count_<kit>_<ranked\|unranked\|party>%` | Players in one queue |
| `%duels_playing_count_<kit>%` | Players in matches with a kit |

### Examples
```
%duels_queue_count_sumo_ranked%   → 3
%duels_playing_count_nodebuff%    → 8
```
---
## 🏆 Leaderboard Placeholders
Useful for scoreboards, holograms, or signs showing the top players.

| Placeholder | Returns |
|---|---|
| `%duels_top_<stat>_<rank>_name%` | Name of the player at rank N |
| `%duels_top_<stat>_<rank>_value%` | Value of the player at rank N |
| `%duels_top_kit_<kit>_<rank>_name%` | Name of the player at rank N in a kit (by kit ELO) |
| `%duels_top_kit_<kit>_<rank>_value%` | Kit ELO of the player at rank N |

Stats: `elo`, `wins`, `losses`, `draws`, `kills`, `deaths`, `winstreak`, `best_winstreak`, `matches`

### Examples
```
%duels_top_elo_1_name%          → Steve
%duels_top_elo_1_value%         → 1520
%duels_top_wins_2_name%         → Alex
%duels_top_kit_sumo_1_name%     → Steve
%duels_top_kit_sumo_1_value%    → 1388
```
---
## 💡 Tips
- Leaderboard placeholders read from the leaderboard cache — update frequency is controlled by `leaderboards.refresh-seconds` in `config.yml`
- Only the first `leaderboards.size` ranks are available
- Kit names are not case sensitive
