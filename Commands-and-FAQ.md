Quick reference for commands, a raid night checklist and answers to common questions.

## Slash commands

`/commdkp` works the same as `/dkp`.

| Command | What it does |
|---|---|
| `/dkp` | Opens or closes the main window |
| `/dkp ?` | Lists commands in chat |
| `/dkp modes` | Opens Looting Modes (officers). `/dkp lootmodes` does the same |
| `/dkp loot` | Reopens the last boss's Loot Drops window. `/dkp lootdrops` does the same. The window only opens on its own when you're the Master Looter in a Master Loot group, but this command works either way |
| `/dkp settings` | Opens the addon in the game's **Options -> AddOns** menu (not in combat) |
| `/dkp bid` | Opens the window that fits your looting mode: your bid or roll window, or the council flow in Loot Council. Officers: starts bidding there too. With nothing to bid on in Loot Council or MS > OS +1, you'll see "Nothing to bid on." |
| `/dkp bid [item link]` | Officers: opens bidding with that item filled in |
| `/dkp award [item link]` | Officers: awards an item without an auction |
| `/dkp timer 120 Bio Break` | Shows a countdown bar to the raid (seconds, then a title) |
| `/dkp lockouts` | Shows when raid lockouts reset |
| `/dkp export` | Opens the export window |
| `/dkp reset` | Resets the window's position and size |
| `/dkp test` | Guild Leader: runs the addon's self-test |
| `/dkp trace` | Troubleshooting: logs sync messages to chat until you log out |

## Chat and whisper commands

These work without the addon. Whisper the officer running loot unless noted.

| Type | What it does |
|---|---|
| `!bid 50` | Bid 50 DKP |
| `!bid` | Fixed prices: say you want the item |
| `!bid cancel` | Take your bid back (rolls can't be cancelled; in a roll auction you get a whisper saying so) |
| `!bid os 50` or `!bid 50 os` | Main Spec / Off Spec bid. A plain `!bid` counts as Main Spec |
| `!lc bis` (or `major`, `minor`, `os`, `pass`) | Loot Council pick, with an optional short note after it |
| `!dkp` | Your DKP, plus your roll range in roll-based setups |
| `!dkp First Last` | Another player's DKP (a Community Team can turn this off) |
| `!standby` | Opt in to standby after a boss kill (2 minutes) |
| `!standby MainName` | Guild Mode, on an alt: opt in your main |
| `!standby First Last` | Community Teams, on another character: opt in the rostered one |
| `/random 1-250` | Roll, using your own range |

**Where they're heard:** Guild Mode can accept whispers, raid chat or Guild chat, depending on **Command Channels**. Community Teams use whispers and raid or party chat, never Guild chat. For standby, Guild Mode players type it in Guild chat or whisper the raid leader. Community Team players whisper the raid leader.

## Raid night officer checklist

### Before the raid

| Guild Mode | Community Teams |
|---|---|
| Check the status dot in the bottom-left of `/dkp`. Green is current, red is out of date | Select your team in the bar and check the sync indicator. **Up to date** is what you want |
| If red, ask for a **Merge Last 2 Weeks** broadcast | If behind, group with the Leader or a Co-Leader and wait |
| Pick the raid team in the **Team:** dropdown | Check **Join requests** on **Manage Team** |

### Start of the raid

| Guild Mode | Community Teams |
|---|---|
| Add new faces with **Add Raid Members** | Add new faces with **Add Current Raid** |
| Set up the standby list | Check who's **Standby** and who's active |
| **Adjust DKP**, then **Initialize Raid** | The same. Have the Leader or a Co-Leader be raid leader |

### During the raid

| Guild Mode | Community Teams |
|---|---|
| Run loot between pulls | Run loot between pulls and check the team name on the window |
| Give standby to one officer to manage | Answer unlisted `!bid` prompts and have them bid again |
| Only the raid leader's addon pays timer and boss DKP | The same |

### End of the raid

| Guild Mode | Community Teams |
|---|---|
| Click **End Raid** | Click **End Raid** |
| Pay out the Zero Sum bank, if you use it | The same, with one officer doing it |
| Click the status dot, tick **Guild** and **Merge Last 2 Weeks**, then **Broadcast** | No broadcast needed. Stay grouped a moment so teammates catch up |

### Weekly

| Guild Mode | Community Teams |
|---|---|
| Apply **Weekly DKP Decay** if you use it (it can't be undone) | The same, by the Leader or a Co-Leader |
| Remove players who've left with **Remove Entries** | Use **Remove from roster…** |
| `/dkp export` for a copy outside the game | `/dkp export` while viewing the team |

More detail: [Guild Mode Roster and Awards](Guild-Mode-Roster-and-Awards) and [Community Teams Roster and Raids](Community-Teams-Roster-and-Raids).

## FAQ

### What's the difference between the DKP and Non-DKP looting modes?

There are six looting modes. Four are DKP modes (Minimum Bid Values, Static Item Values, Roll Based Bidding and Zero Sum), and they spend DKP on loot. Two are Non-DKP modes: **MS > OS +1**, where Main Spec beats Off Spec and the lowest +1 count wins, and **Loot Council**, where raiders pick BiS, Major, Minor, Off Spec or Pass and the council votes. Neither Non-DKP mode spends DKP. See [Looting Modes Explained](DKP-Modes-Explained).

### Will switching to MS > OS +1 or Loot Council wipe my DKP?

No. Your DKP, loot history and +1 counts stay put. The DKP tabs and controls hide while you're in a Non-DKP mode, and they come back when you switch to a DKP mode.

### With Second Bidder, why did the winner pay 20 when they bid 21?

That's how **Second Bidder** works. If Anna bids 20 and Ben bids 21, Ben has the top bid and pays Anna's 20. With only one bid, that bidder pays their own bid. **Second Bidder or Min** charges a lone bidder the item minimum instead. The officer can always change the cost before awarding. See [DKP Modes Explained](DKP-Modes-Explained).

### Can PUGs raid with us without the addon?

Yes. Add them to the roster under their full **First Last** name. They can whisper `!dkp`, `!bid` and `!standby`, or `/random` in roll-based raids. If they install the addon later, their points are already there.

### Someone whispered a bid and it didn't count. Why?

Usually they aren't on the roster, bidding isn't running, the bid is too low or more than they're allowed, or a boss fight is in progress. They normally get a whisper with the reason. In a Community Team, if you add them from the unlisted bidder prompt, they need to bid again.

### Why does my Community Team never say anything in Guild chat?

On purpose. A team can include people from other guilds or none, and its loot isn't your guild's business. Everything goes to raid chat, raid warnings, party chat or whispers.

### Do I need to /reload after changing the looting mode?

No. Changing the looting mode, or switching between Guild Mode and Community Teams, updates the bidding window right away.

### How does Zero Sum with rolls work?

Set Zero Sum's Bid Method to **Roll**. Raiders `/random`, the highest roll wins, and only the winner pays the item's flat price into the Zero Sum Bank. Everyone else pays nothing. See [DKP Modes Explained](DKP-Modes-Explained).

### What happens if two players tie for the top roll?

Their rows turn gold in the bidding windows, and the person running the auction gets a chat notice naming them. The addon doesn't pick for you, so re-roll between them or award the item.

### Can I pay out the Zero Sum bank when we're not in a raid?

In a Community Team, yes: it's split among **active** players, plus Standby if **Include Standby** is ticked. Check the player count in the confirmation. In Guild Mode you need to be in a raid.

### I'm a guild officer. Why can't I edit DKP?

In Guild Mode, the Guild Master may have set a whitelist that doesn't include you. Ask them to check **Whitelist Settings**. See [Guild Mode Management](Guild-Mode-Management).

In a Community Team, guild rank doesn't matter. The team's Leader has to grant you **Co-Leader** or **Master Looter**.

### I'm a Master Looter. Why can't I add players or adjust DKP?

Master Looters handle awards, bidding, the raid timer and item prices. Roster and DKP adjustments need a Co-Leader or the Leader. See [Community Teams Management](Community-Teams-Management).

### My balance looks wrong in a Community Team.

Check the sync indicator. If it says **Behind** or **No officer heard**, group with an officer, or press **Sync Now**, and wait for **Up to date**. If it's still wrong, look through DKP History and Loot History for a missing or duplicate entry. See [Community Teams Syncing](Community-Teams-Syncing).

### Did my standby players disappear after a boss?

With **Standby Opt In** on, the standby list is cleared after each boss kill and people have to opt in again.

### Why can't I start bidding during a fight?

The game restricts addon messages during boss encounters. Wait until the kill or wipe.

### Can I use Guild Mode and Community Teams at the same time?

Yes. They keep separate rosters, points, history and settings. Switch with the tabs at the top of the window. Finish any running auction or timer first.

### Can I make a new Team Code?

No. Officers approve each new player, so simply decline anyone you don't know.
