CommunityDKP Forever has four DKP systems. They differ in how an item gets its price and what happens to the points afterwards. You pick one with `/dkp modes`, on the **Modes** tab.

![DKP Modes window on the Modes tab with the dropdown open listing all four DKP modes](https://raw.githubusercontent.com/Vapok/CommunityDKPForever/main/Media/dkp-modes-window-modes-tab.png)

## Which mode should we choose?

| Mode | Good for | The catch |
|---|---|---|
| **Minimum Bid Values** | Groups that like the market to set prices | Bidding takes longer, and rich players can outbid everyone |
| **Static Item Values** | Quick, predictable loot nights | Someone has to decide the prices |
| **Roll Based Bidding** | Groups that want some luck, with DKP still counting | A new player can still beat a veteran on a lucky roll |
| **Zero Sum** | Keeping the total amount of DKP from ballooning | A bit more bookkeeping, since you have to pay out the bank |

If you're unsure, **Minimum Bid Values** is the familiar choice. If your raids run short on time, try **Static Item Values**.

Whichever mode you use, the officer running loot picks the winner and can change the cost before awarding. [Bidding and Loot](Bidding-and-Loot) covers the windows and commands.

## Minimum Bid Values

Every gear slot has a starting price, and you can give single items their own. Players bid that much or more.

Set the defaults on the **Options** tab of the main window, under **Default Minimum Bid Values** and **Default Maximum Bid Values**.

![The Options tab with award values and minimum bids](https://raw.githubusercontent.com/Vapok/CommunityDKPForever/main/Media/DKP%20Options.png)

**Example:** a chest has a minimum of 50. Thrall bids 55, Jaina bids 70. A bid of 40 is turned down.

### Open or sealed bidding

- **Open:** tick **Broadcast Bids** on the **Options** tab of the DKP Modes window so raiders see all bids in their bid window. **Announce Highest Bid** also posts each new high bid to the raid, with **Include Bidder** if you want to say who.
- **Sealed:** untick **Broadcast Bids** and **Announce Highest Bid**, leave **Decline Low Bids** off (its refusal tells the bidder the current high bid), and ask people to bid by whisper. A bid typed in raid chat is there for everyone to read.

![DKP Modes window on the Options tab with auto award, bid announcement, standby, and eligibility checkboxes](https://raw.githubusercontent.com/Vapok/CommunityDKPForever/main/Media/dkp-modes-window-options-tab.png)

### What the winner pays

**Cost Auto Update Value** decides what gets filled into the cost box while bids come in.

| Setting | Two bids: 20 and 21 | Only one bid: 35 (minimum 10) |
|---|---|---|
| **First Bidder** (the top bid) | The 21 bidder pays 21 | Pays 35 |
| **Second Bidder** | The 21 bidder pays 20 | Pays 35 |
| **Second Bidder or Min** | The 21 bidder pays 20 | Pays 10 |

You can always type over the cost before you award.

### Maximum bids and going below zero

- **Maximum bid:** bids over it are refused. A maximum of 0 means no cap.
- **Sub Zero Bidding:** lets players bid more than they have, so they can end up negative. The maximum bid still applies, so set one if you don't want anyone digging a deep hole.
- **Allow Negative Bidders:** lets players who are already below zero keep bidding.
- **Decline Low Bids:** refuses any bid that doesn't beat the current high bid.

## Static Item Values

Every item has a set price. There's no bidding war. Players type `!bid` (no number) to say they want it, or use their bid window.

The list sorts interested players by DKP, highest first. The usual rule is that the top player wins, but the officer makes the call.

**Example:** a ring costs 40. Anduin (210 DKP), Sylvanas (180) and Magni (30) all want it. Anduin is at the top and pays 40. Magni's request is refused because he doesn't have more DKP than the price, unless **Sub Zero Bidding** is on.

Prices come from your slot defaults, or from a custom price saved for that one item (see the **Custom** checkbox in [Bidding and Loot](Bidding-and-Loot)).

**Item Cost Types** can be set to **Integer** (a number of points) or **Percent** (a share of the winner's DKP). With a 20 percent item, a winner holding 300 pays 60.

## Roll Based Bidding

Players use `/random`, and the range they're allowed to roll depends on your settings. The roll settings are:

| Setting | What it does |
|---|---|
| **Minimum Roll** | The bottom of the range |
| **Maximum Roll** | The top of the range. Leave it blank (0) to use each player's own DKP |
| **Add to Max Roll** | Extra added to the top of everyone's range |
| **Use Percentage for Rolls** | Treats the two numbers as percentages of the player's DKP |

**Examples:**

- Minimum 1, maximum blank: a player with 300 DKP rolls `/random 1-300`, a player with 100 rolls `/random 1-100`.
- The same with **Add to Max Roll** at 500: a player with 80 DKP rolls `/random 1-580`.
- **Use Percentage for Rolls** with 70 and 100: a player with 1000 DKP rolls `/random 700-1000`.

**Checking your range:** anyone, including a PUG without the addon, can whisper `!dkp` to the officer running loot and get their range back. A roll outside your allowed range is refused, and you get a whisper with the right numbers. Only your first accepted roll counts.

**Cost:** the item has a price (a number or a percent) that the winner pays. Without **Sub Zero Bidding**, a roll from someone who can't afford a number price is refused.

**Ties:** the addon doesn't break them for you. Decide your rule before the raid. A simple one is to clear the window, start again and have only the tied players roll. The officer can also remove a roll that shouldn't count by right-clicking it.

## Zero Sum

When someone buys an item, the DKP they pay goes into the **Zero Sum Bank**. Later you split the bank back among the group. Points move from the buyers to everyone, and the buyer gets a share too.

**Zero Sum Item Costs** sets how items are priced: **Static** (fixed price, players say they want it) or **Minimum Bid** (players bid, as above).

**Example:** in a 20-player raid, Uther pays 100 for a sword. The bank holds 100. When you distribute it, all 20 players get 5, including Uther.

Set **DKP Rounding** to one or two decimal places. With whole numbers, rounding can create or lose a few points on each payout.

### Paying out the bank

The **Zero Sum Bank** window opens beside the Officer Bidding Window. It shows the **Balance**, the items that were banked, and a **Distribute DKP** button.

1. Check the balance. You can edit it.
2. Tick **Include Standby** if standby players should get a share. This makes each share smaller.
3. Click **Distribute DKP** and confirm. The bank empties.

**Inflation**, on the **Modes** tab, adds a flat amount on top of every share. With a bank of 100, 20 players and an Inflation of 2, each gets 7. Leave it at 0 for a true zero sum.

**What you'll see:** the top section holds the current **Balance** box, with the **Include Standby** checkbox right beside it, and the **Distribute DKP** button underneath. Below that is the **Loot Banked** list of items that were banked.

### Guild Mode and Community Teams pay out differently

| | Guild Mode | Community Teams |
|---|---|---|
| **In a raid** | Splits among raid members who are on the roster (plus standby if ticked) | The same |
| **Not in a raid** | Nothing is distributed. You have to be in a raid | Splits evenly across all active roster members. Standby players are included only if **Include Standby** is ticked |

**Community Team example, outside a raid:** the bank holds 120. The team has 8 active players and 2 on standby. With **Include Standby** unticked, the 8 active players get 15 each. Ticked, all 10 get 12 each.

Outside a raid the confirmation tells you how many players will be paid, so read it before clicking **Yes**. If you join or leave a raid while it's open, nothing is paid and you need to click **Distribute DKP** again.

On a Community Team, let one officer pay out a given bank. Two officers paying out the same bank can leave duplicate DKP on the roster, so agree on who does it before the raid ends.

In a raid, the **Online Only** and **In Same Zone** options also limit who gets a share.

## Other settings on the Modes tab

- **DKP Rounding:** how many decimal places DKP uses.
- **MAX Bid button behavior:** what the **MAX** button fills in: your DKP, the item's maximum, or the smaller of the two.
- **Anti Snipe:** adds this many seconds to the bid timer when a bid arrives in the last 10 seconds. 0 turns it off.
- **Command Channels:** where `!bid` and `!dkp` are accepted. Replies are always whispers.

After changing the mode, `/reload`. Guild officers should then share the settings with **Broadcast Settings** (see [Guild Mode Management](Guild-Mode-Management)).
