This page walks through running loot, from the drop to the award, and what raiders see. How prices and winners work in each system is covered in [DKP Modes Explained](DKP-Modes-Explained).

## For officers

### Starting bids

After a boss kill, the **Loot Drops** window lists what dropped and has an **Open Bidding** button on each item. It opens by itself only when the group uses Master Loot and you are the Master Looter. Any officer can still start bidding by hand with `/dkp bid` or Alt+Shift+Click. See [Loot Drops Window](Loot-Drops-Window).

`/dkp bid` opens the window that fits your current looting mode, and it still works after you've clicked **End Bidding**.

You have two other quick ways to open the Officer Bidding Window for an item:

- Hover the item and press **Shift + Alt**. This doesn't work while your mouse is over your action bars.
- Type `/dkp bid`, Shift+Click the item into the chat line and press Enter.

Then check the boss and prices, set the **Bid Timer** in seconds and click **Start Bidding**. Bids and rolls are only accepted while bidding is running.

![The officer bidding window](https://raw.githubusercontent.com/Vapok/CommunityDKPForever/main/Media/Officer%20Bidding%20Window.png)

### Picking a winner

Bids appear in the list as they arrive.

1. Select the winner.
2. Check the cost at the bottom and change it if you need to.
3. Click **Award Item** and confirm.

The award is announced, the DKP is taken off and the item goes into the loot history. In Zero Sum, the cost is added to the bank.

![The officer bidding window with bids coming in](https://raw.githubusercontent.com/Vapok/CommunityDKPForever/main/Media/Officer%20Bidding%20Window%20%28with%20Bids%29.png)

Use **Clear Window** to wipe the item and its bids. Starting a second round on the same item without clearing keeps the earlier bids.

### Awarding without an auction

For loot council calls, quick handouts or fixing a missed item:

- Hover the item and press **Shift + Ctrl** to open the award confirmation. The cost starts at 0, so fill it in.
- Or type `/dkp award` followed by a Shift+Clicked item. This fills in the item's saved or default price.

### Custom item prices

If you change an item's minimum or maximum from the slot default, the addon remembers that price for the item and shows a **Custom** checkbox next to it.

- Leave **Custom** ticked to keep using the saved price.
- Untick it and start bidding to delete the saved price and go back to the slot default.

**Example:** your default for weapons is 50, but you want a particular raid weapon to start at 150. Type 150 the first time it drops, and it starts at 150 next week too.

### Roll auctions

In Roll Based Bidding and in Zero Sum with the Roll bid method, raiders use `/random` instead of typing a bid.

In the Officer Bidding Window, each row shows the player's **Player Roll** (the number they rolled) and their **Expected Roll** range. Rows sort with the highest roll on top. The Player Bidding Window shows the **Roll** and the **Cost** of the item.

- Only a player's first roll counts. Duplicate rolls are ignored.
- A roll outside the player's allowed range is refused, and the player gets a whisper with the range they should use.
- If a player whispers `!bid` during a roll auction, they get a reply telling them to use `/random <min> <max>` with their own range. `!bid cancel` gets a reply saying rolls can't be cancelled. Not rolling is passing.
- When several players tie for the highest roll, their rows turn **gold** in both windows. You also get a chat line, visible only to you, naming the tied players. Re-roll between them or award the item yourself.

In MS > OS +1, Main Spec players roll `/roll 100` and Off Spec players roll `/roll 99`. Main Spec always beats Off Spec, then the lowest +1 count wins, then the highest roll. Ties show in gold, the same as above.

In Zero Sum Roll, the winner pays the item's flat price into the Zero Sum Bank and everyone else pays nothing. See [DKP Modes Explained](DKP-Modes-Explained) for the roll settings.

### Disenchanting

If nobody wants an item, click **DE** in the Officer Bidding Window. No DKP is charged. The addon announces that the item had no bids and will be disenchanted, and counts how many times that item has been disenchanted. You can't do this during a boss fight.

### Bid timer and Anti Snipe

Starting bids puts a countdown bar on screen for the raid. If **Anti Snipe** is set in `/dkp modes`, a bid in the last 10 seconds adds time to it.

### Community Teams

Community Teams use the same bidding window. It shows which team the auction belongs to, so check that before you start. Who can run loot depends on team roles: the Leader, Co-Leaders and Master Looters. If someone in your group tries to bid and isn't on the roster, the window lets you know.

In a team auction, the bidder lists in the Bidding and Submit Bid windows show each player's **Team Rank**: **Leader**, **Officer** or **Member**. Hover a rank to see the exact role, such as **Co-Leader** or **Master Looter**. Guild ranks aren't used there.

When the Master Looter loots, the Bidding window shows the real name of the mob that dropped the item, with **(+N more)** if several corpses were looted together.

![The Bidding window during a Community Team auction, with the team name shown in the top corner](https://raw.githubusercontent.com/Vapok/CommunityDKPForever/main/Media/community-team-bidding-window.png)

## For raiders

### The Player Bidding Window

It opens by itself when an officer starts an auction. If you untick **Auto Open Bid Window**, open it with `/dkp bid`. If you close it while the countdown bar is still running, the bar gives you a button to open it again.

![The player bidding window](https://raw.githubusercontent.com/Vapok/CommunityDKPForever/main/Media/Player%20Bidding%20Window.png)

| Button | What it does |
|---|---|
| **+1** / **+5** | Raises the number in the bid box |
| **HALF** | Fills in half of the MAX amount |
| **MAX** | Fills in your DKP, the item's maximum or the smaller of the two, depending on your group's setting |
| **Submit Bid** | Sends your bid |
| **Cancel Bid** | Takes your bid back |
| **Pass** | Says you don't want it and closes the window |

The number buttons only fill in the box. Nothing is sent until you click **Submit Bid**. In fixed-price and roll setups you won't be typing a bid amount.

### Confirmation that your bid went through

Once your bid is accepted, the window shows a line with your own bid only:

- **Bid accepted: N DKP** for a bid.
- **Roll accepted: N (lo-hi)** for a roll, with the range you rolled in.

You only ever see your own. In sealed or blind auctions, other people's bids stay hidden, and so does the confirmation of anyone but you. It works the same in every bidding mode, and for an officer bidding on an item themselves. The line goes away when you **Cancel Bid**, **Pass**, get your bid removed, or when it says **Bidding closed**. The **Loot Drops** window shows the same line on the item's row.

> **[Screenshot Needed: `submit-bid-accepted-line`]** — *The Submit Bid window after sending a bid, showing "Bid accepted: N DKP", and one after a roll showing "Roll accepted: N (lo-hi)".*

### Main Spec and Off Spec bids

When bids are open, you can choose **MS** (Main Spec) or **OS** (Off Spec) with each bid. Main Spec always outranks Off Spec, no matter the amount or the roll.

By whisper, use `!bid os 50` or `!bid 50 os`. A plain `!bid` counts as Main Spec. Your bid window shows MS or OS next to your bid. An officer can turn MS and OS bidding off under **Looting Modes**.

### Loot Council

In Loot Council, there are no bids. A **Loot Response** window opens for you and asks you to pick one (you can reopen it from the minimap menu):

- **BiS**, **Major**, **Minor**, **Off Spec** or **Pass**.

Your equipped items for that slot go with your pick, so the council can compare them. No DKP is spent. You can also answer by whisper with `!lc bis`, `!lc major`, `!lc minor`, `!lc os` or `!lc pass`, with a short note after it if you like. See [DKP Modes Explained](DKP-Modes-Explained) for how the council votes and the optional tiebreak roll work.

### Without the addon

PUGs and friends can take part with chat. Whisper the officer running loot, or use another channel the auction announcement lists.

| Type | What it does |
|---|---|
| `!bid 50` | Bid 50 DKP |
| `!bid` | Fixed prices: say you want the item. In a roll auction you get a whisper telling you to use `/random` |
| `!bid cancel` | Take your bid back (rolls can't be cancelled) |
| `!dkp` | Get your DKP, plus your roll range in roll-based setups |
| `/random 1-250` | Roll, using your own range |

You'll normally get a whisper saying whether your bid was accepted, and why if not. A new bid has to be higher than your last one. You need to be on the roster, under your full **First Last** name.

## Boss fights

The game restricts addon and chat messages during an active boss encounter, so bidding, awarding and disenchanting are unavailable until the fight ends. Announcements are held back or skipped, and syncing waits. If you see "Bidding is unavailable during an active encounter", try again after the kill or wipe.

## Where messages go

| Message | Guild Mode | Community Teams |
|---|---|---|
| Auction start and closing, winner | Raid warning if you're lead or assist, otherwise raid chat. Party chat in a party | Raid warning, raid or party chat, the same way |
| When you're not in any group | Guild chat if the Guild command channel is on, otherwise only you see it | Only you see it |
| New high bid (if turned on) | Raid chat or raid warning | Raid or party chat |
| Replies to `!bid` and `!dkp` | Whisper | Whisper |
| Award also posted to Guild chat | Only if **Announce Award to Guild** is ticked | Never |
| Where players can send commands | Whisper, raid or guild, as set in **Command Channels** | Whisper or raid. Never guild |

Community Teams never post in Guild chat, even if everyone in the team happens to be in your guild.
