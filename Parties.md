# 👥 Parties

> Play together with friends: party duels, party queue, party split — with the built-in party system or the Parties plugin.

[🏠 Home](Home) | [📜 Commands](Commands) | [🏆 Queues and Ranked](Queues-Ranked)

---

## 🔌 Party Provider

Duels can use its own party system or the **[Parties](https://www.spigotmc.org/resources/parties.3709/)** plugin by AlessioDP.

```yaml
party:
  # AUTO, DUELS or PARTIES
  provider: AUTO
```

| Value | Behaviour |
|---|---|
| `AUTO` | Uses Parties if it is installed, otherwise the built-in system |
| `DUELS` | Always the built-in system |
| `PARTIES` | Always Parties (falls back to the built-in system if Parties is missing) |

### With the Parties plugin
- Players create and manage parties with the commands of **Parties** (`/party ...`)
- Duels uses these parties automatically for party duels, the party queue and party split
- The leader in Parties is the leader in Duels
- Creating, inviting, kicking and promoting through Duels is disabled, the party menu shows a hint instead
- The Duels party chat (`@`) is disabled, use the chat of Parties

---

## 🎉 Built-in Party System

### Creating a party
1. `/duel party create` or *Party* in the main menu → *Create party*
2. Invite players with `/duel party invite <player>` or the *Invite* button
3. Invited players accept with `/duel party accept <leader>` or by clicking the chat message

### Open parties
The leader can **open** the party (`/duel party open` or the button in the menu).  
Open parties are shown in *Party → Open parties* and anyone can join with `/duel party join <leader>`.

### Party chat
Start a message with `@` (`party.chat-prefix`) or use `/duel party chat <message>`.

### Party menu
| Item | Who | Description |
|---|---|---|
| Members | Everyone | Right click: kick, shift + left click: make leader *(leader only)* |
| Invite | Leader | Invite a player |
| Party queue | Leader | Join the party queue |
| Party duel | Leader | Challenge another party |
| Split | Leader | Split the party into two teams |
| Open / closed | Leader | Allow everyone to join |
| Disband / Leave | Everyone | Disband (leader) or leave the party |

---

## ⚔️ Party Fights

| Fight | Description |
|---|---|
| **Party queue** | Join a queue with your party, matched against another party of the same size (`party.queue-team-size`) |
| **Party duel** | Challenge another party leader with `/duel party duel <leader>`. Kit and arena are chosen in the duel menu |
| **Party split** | Your party is split into two random teams that fight each other |

- Only the leader can start party fights
- All members must be online and not busy (in a match, queue, kit editor or spectating)
- Team members can't hurt each other unless the kit rule *Friendly fire* is on

---

## ⚙️ Configuration

| Key | Description |
|---|---|
| `party.provider` | `AUTO`, `DUELS` or `PARTIES` |
| `party.max-size` | Maximum members |
| `party.invite-expiry-seconds` | How long invites are valid |
| `party.queue-team-size` | Team size of the party queue (`2` = 2v2, `3` = 3v3 ...) |
| `party.allow-solo-queue` | Party members may still join solo queues |
| `party.disband-when-alone` | Disband the party when only the leader is left |
| `party.chat-prefix` | Prefix for the party chat |

---

## 🧩 For other plugins

Duels parties can be used by other plugins:
- **Placeholders** like `%duels_party_leader%`, see [Placeholders](Placeholders#-party-placeholders)
- **API and events** like `PartyJoinEvent`, see [Developer API](Developer-API)

---

## 💡 Tips
- Players can block party invites in their [settings](Settings)
- Set `party.queue-team-size: 3` for a 3v3 party queue
- Party split is great for events: one party, everyone fights everyone in two teams
