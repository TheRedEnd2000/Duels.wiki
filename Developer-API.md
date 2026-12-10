# 🧩 Developer API

> Use Duels in your own plugin: check players, read parties and listen to events.

[🏠 Home](Home) | [👥 Parties](Parties) | [🔄 Placeholders](Placeholders)

---

## 📦 Setup

### plugin.yml
```yaml
depend: [ Duels ]
# or
softdepend: [ Duels ]
```

### Maven
Install the Duels jar into your local repository:
```
mvn install:install-file -Dfile=Duels.jar -DgroupId=de.theredend2000 -DartifactId=duels -Dversion=2.0.0 -Dpackaging=jar
```
```xml
<dependency>
    <groupId>de.theredend2000</groupId>
    <artifactId>duels</artifactId>
    <version>2.0.0</version>
    <scope>provided</scope>
</dependency>
```

### Gradle
```groovy
dependencies {
    compileOnly files('libs/Duels.jar')
}
```

---

## 🔧 DuelsAPI

All methods are static: `de.theredend2000.duels.api.DuelsAPI`

| Method | Returns |
|---|---|
| `isInMatch(Player)` | `true` if the player is in a match |
| `getMatch(Player)` | The `Match` of the player or `null` |
| `isInQueue(Player)` | `true` if the player is queued |
| `isSpectating(Player)` | `true` if the player is spectating |
| `isBusy(Player)` | `true` if the player is in a match, spectating, in the kit editor or watching a replay |
| `isInParty(Player)` | `true` if the player is in a party |
| `getParty(Player)` | The `Party` of the player or `null` |
| `getPartyLeader(Player)` | UUID of the leader or `null` |
| `isPartyLeader(Player)` | `true` if the player leads a party |
| `getPartyMembers(Player)` | UUIDs of all members (empty if no party) |
| `getOnlinePartyMembers(Player)` | Online members (empty if no party) |

> ℹ️ Party methods also work when the [Parties](Parties) plugin is used — Duels returns the party of that plugin.

### Example
```java
import de.theredend2000.duels.api.DuelsAPI;

if (DuelsAPI.isBusy(player)) {
    player.sendMessage("You can't do that during a duel!");
    return;
}

if (DuelsAPI.isPartyLeader(player)) {
    for (Player member : DuelsAPI.getOnlinePartyMembers(player)) {
        member.teleport(eventLocation);
    }
}
```

---

## 📣 Events

All events are in `de.theredend2000.duels.api` and are normal Bukkit events.

### Match events
| Event | Called when | Getters |
|---|---|---|
| `MatchStartEvent` | A match starts | `getMatch()` |
| `MatchEndEvent` | A match ends | `getMatch()`, `getWinner()` (`null` = draw), `getReason()` |

### Party events
Only called for parties of the built-in party system.

| Event | Called when | Getters |
|---|---|---|
| `PartyCreateEvent` | A party is created | `getParty()`, `getLeader()` |
| `PartyJoinEvent` | A player joins | `getParty()`, `getPlayer()` |
| `PartyLeaveEvent` | A player leaves, is kicked or quits | `getParty()`, `getPlayer()`, `getReason()` (`LEFT`, `KICKED`, `QUIT`) |
| `PartyLeaderChangeEvent` | The leader changes | `getParty()`, `getOldLeader()`, `getNewLeader()` |
| `PartyDisbandEvent` | The party is disbanded | `getParty()` |

### Example
```java
import de.theredend2000.duels.api.MatchEndEvent;
import de.theredend2000.duels.match.MatchTeam;

@EventHandler
public void onMatchEnd(MatchEndEvent event) {
    MatchTeam winner = event.getWinner();
    if (winner == null) return;
    for (UUID uuid : winner.getMembers()) {
        Player player = Bukkit.getPlayer(uuid);
        if (player != null) player.sendMessage("GG!");
    }
}
```

---

## 🧱 Useful Classes

### `Match`
| Method | Description |
|---|---|
| `getId()` | Match id |
| `getType()` | `UNRANKED`, `RANKED`, `DUEL`, `PARTY_QUEUE`, `PARTY_DUEL`, `PARTY_SPLIT` |
| `getState()` | `STARTING`, `RUNNING`, `ENDING`, `FINISHED` |
| `getKit()` / `getArena()` | Kit and arena |
| `getTeamA()` / `getTeamB()` | Both teams |
| `getTeam(UUID)` / `getOpponentTeam(UUID)` | Team of a player / the other team |
| `getPlayers()` / `getAlivePlayers()` | Players of the match |
| `isAlive(UUID)` | `true` if the player is still alive |
| `isSolo()` | `true` for 1v1 |
| `getBet()` | Bet per player |

### `Party`
| Method | Description |
|---|---|
| `getLeader()` / `getLeaderName()` / `getLeaderPlayer()` | Leader |
| `isLeader(UUID)` | `true` if the UUID is the leader |
| `getMembers()` | UUIDs of all members |
| `getOnlineMembers()` | Online members |
| `size()` | Number of members |
| `isOpen()` | `true` if anyone can join |

---

## 💡 Tips
- Use `isBusy` before teleporting players or opening other menus
- Placeholders are often easier than the API, see [Placeholders](Placeholders)
