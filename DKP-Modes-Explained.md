CommunityDKP Forever has **six looting modes**. Four are **DKP modes**, and two are **Non-DKP modes**. You pick one in **Looting Modes** (`/dkp modes` or `/dkp lootmodes`). Officer edits there wait behind **Save** and **Discard** buttons. See [Looting Modes and the Quick Menu](Looting-Modes-and-Quick-Menu).

**Switching modes never wipes your stored DKP.** Loot history and +1 counts stay put too. The Non-DKP modes simply hide the DKP tabs and controls until you switch back.

> **[Screenshot Needed: `looting-modes-dropdown-six-modes`]** — *The Looting Modes mode dropdown open, showing the four DKP modes and the two Non-DKP modes (MS > OS +1 and Loot Council).*

## Which mode should we choose?

| Mode | Type | Good for | The catch |
|---|---|---|---|
| **Minimum Bid Values** | DKP | Groups that like the market to set prices | Bidding takes longer, and rich players can outbid everyone |
| **Static Item Values** | DKP | Quick, predictable loot nights | Someone has to decide the prices |
| **Roll Based Bidding** | DKP | Groups that want some luck, with DKP still counting | A new player can still beat a veteran on a lucky roll |
| **Zero Sum** | DKP | Keeping the total amount of DKP from ballooning | A bit more bookkeeping, since you have to pay out the bank |
| **MS > OS +1** | Non-DKP | Raid-style loot where Main Spec comes first and the +1 count keeps it fair | Everyone needs v2.0.0, and the +1 counts only make sense for the same raid group |
| **Loot Council** | Non-DKP | Gear-based loot where the council decides on upgrades | Someone has to run the council vote, and no DKP is spent |

If you're unsure, **Minimum Bid Values** is the familiar DKP choice. If you want to keep DKP out of loot entirely, try **MS > OS +1** or **Loot Council**.

Whichever mode you use, the officer running loot picks the winner and can change the cost before awarding. [Bidding and Loot](Bidding-and-Loot) covers the windows and commands.

---

# Part 1: DKP modes (4)

Minimum Bid Values, Static Item Values, Roll Based Bidding and Zero Sum all spend DKP.

## Minimum Bid Values

Every gear slot has a starting price, and you can give single items their own. Players bid that much or more.

Set the defaults on the **Options** tab of the main window, under **Default Minimum Bid Values** and **Default Maximum Bid Values**.

![The Options tab with award values and minimum bids](https://raw.githubusercontent.com/Vapok/CommunityDKPForever/main/Media/DKP%20Options.png)

**Example:** a chest has a minimum of 50. Thrall bids 55, Jaina bids 70. A bid of 40 is turned down.

### Open or sealed bidding

- **Open:** tick **Broadcast Bids** under **Looting Modes** so raiders see all bids in their bid window. **Announce Highest Bid** also posts each new high bid to the raid, with **Include Bidder** if you want to say who.
- **Sealed:** untick **Broadcast Bids** and **Announce Highest Bid**, leave **Decline Low Bids** off (its refusal tells the bidder the current high bid), and ask people to bid by whisper. A bid typed in raid chat is there for everyone to read.

![Looting Modes window on the Options tab with auto award, bid announcement, standby, and eligibility checkboxes](https://raw.githubusercontent.com/Vapok/CommunityDKPForever/main/Media/dkp-modes-window-options-tab.png)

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

Players use `/random`, and the range they're allowed to roll depends on your settings. Open `/dkp modes` and look at **Roll Settings**. Roll Based Bidding and Zero Sum with the Roll bid method share the same settings.

| Setting | What it does |
|---|---|
| **Minimum Roll** | The bottom of the range |
| **Maximum Roll** | The top of the range. `0` scales each player's top roll to their current DKP. A number above 0 gives everyone the same fixed top |
| **Use Percentage for Rolls** | Treats the two numbers as percentages of the player's DKP |
| **Add to Max Roll** | A flat bonus added to the top of each player's range, so a player at 0 or below still gets a playable roll. The range never drops below 1-1 |

When **Maximum Roll** is above 0, a short grey note appears in the window: rolls ignore DKP balance because the maximum is fixed. **Use Percentage for Rolls** and **Add to Max Roll** only do anything while **Maximum Roll** is 0.

The **Roll Sub Mode** dropdown has two choices. **Default** uses the Roll Settings described here. **Ni Karma** is an old preset kept so setups carried over from classic CommunityDKP still load. Its "Max Karma to add" value is saved, but it doesn't change how rolls are resolved, so pick **Default** unless you have a reason not to.

**Examples:**

- Minimum 1, maximum blank: a player with 300 DKP rolls `/random 1-300`, a player with 100 rolls `/random 1-100`.
- The same with **Add to Max Roll** at 500: a player with 80 DKP rolls `/random 1-580`.
- **Use Percentage for Rolls** with 70 and 100: a player with 1000 DKP rolls `/random 700-1000`.

**Checking your range:** anyone, including a PUG without the addon, can whisper `!dkp` to the officer running loot and get their range back. A roll outside your allowed range is refused, and you get a whisper with the right numbers. Only your first accepted roll counts.

**Cost:** the item has a price (a number or a percent) that the winner pays. Without **Sub Zero Bidding**, a roll from someone who can't afford a number price is refused.

**Duplicates:** only a player's first roll counts. Extra rolls are ignored.

**Ties:** when two or more players tie for the highest roll, their rows turn **gold** in both the Officer Bidding Window and the Player Bidding Window. The person running the auction also gets a chat line in their own chat window naming the tied players and the roll. The addon doesn't break the tie for you. Decide your rule before the raid. A simple one is to clear the window, start again and have only the tied players roll. The officer can also remove a roll that shouldn't count by right-clicking it, or just award the item to one of the tied players.

[Bidding and Loot](Bidding-and-Loot) shows what the roll windows look like.

## Zero Sum

When someone buys an item, the DKP they pay goes into the **Zero Sum Bank**. Later you split the bank back among the group. Points move from the buyers to everyone, and the buyer gets a share too.

**Zero Sum Item Costs** sets the **Bid Method**, which has three choices:

- **Static:** fixed price, players say they want it.
- **Minimum Bid:** players bid, as above.
- **Roll:** players `/random` and the highest roll wins. See below.

Guild officers pick this in `/dkp modes`. On a Community Team, the Leader picks it under **Manage Team**, then **DKP Rules**.

**Example:** in a 20-player raid, Uther pays 100 for a sword. The bank holds 100. When you distribute it, all 20 players get 5, including Uther.

### Zero Sum with Roll

With the **Roll** bid method, everyone who wants the item uses `/random` and the **highest roll wins**. The roll range comes from the **Roll Settings** described under Roll Based Bidding, including **Add to Max Roll** so players at 0 or negative DKP can still take part.

Only the winner pays. The cost is the item's preset flat price, taken from your slot defaults or the Price List. That DKP goes into the **Zero Sum Bank**, and you pay the bank out to the raid as usual. Everyone who rolled and lost pays nothing.

**Example:** a sword has a flat price of 100. Five players roll, and Uther's 87 is the highest. Uther pays 100 into the bank. The other four pay nothing. When you distribute the bank in a 20-player raid, everyone gets 5.

Ties show in gold and the auctioneer gets a chat notice, the same as in Roll Based Bidding.

Set **DKP Rounding** to one or two decimal places. With whole numbers, rounding can create or lose a few points on each payout.

### Paying out the bank

The **Zero Sum Bank** window opens beside the Officer Bidding Window. It shows the **Balance**, the items that were banked, and a **Distribute DKP** button.

1. Check the balance. You can edit it.
2. Tick **Include Standby** if standby players should get a share. This makes each share smaller.
3. Click **Distribute DKP** and confirm. The bank empties.

**Inflation**, under **Looting Modes**, adds a flat amount on top of every share. With a bank of 100, 20 players and an Inflation of 2, each gets 7. Leave it at 0 for a true zero sum.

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

---

# Part 2: Non-DKP modes (2)

MS > OS +1 and Loot Council don't spend DKP on loot. Your DKP stays put. The DKP tools step back while you use them, and switching back brings them all back.

## MS > OS +1

MS > OS +1 is for raid-style loot. Main Spec always beats Off Spec, and the lowest +1 count decides the rest.

**How it works:**

1. An item is up. Players who want it roll. Main Spec players roll `/roll 100`, and Off Spec players roll `/roll 99`. Players without the addon roll the same way.
2. Main Spec always beats Off Spec, no matter the roll.
3. Among the Main Spec rollers, the **lowest +1 count** wins. If two Main Spec players are tied on +1s, the **highest roll** wins.
4. The winner gets an MS +1 added to their count.

**Example:** Thrall has 0 MS +1s and rolls 61. Jaina has 2 MS +1s and rolls 98. Thrall wins. Jaina's higher roll doesn't matter, because Thrall has fewer +1s.

**Track separate OS +1** is off by default. Turn it on under **Looting Modes** to count Off Spec wins as an OS +1 too. While it's off, Off Spec wins are free and don't add to anyone's count.

**Adjust +1, Post +1s and Reset +1s:** under MS > OS +1, the **Adjust DKP** tab becomes **Adjust +1**. Use it to:

- **Post +1s** to add or fix the +1 counts for a player.
- **Reset +1s** to clear every MS and OS +1 for the team or guild you're viewing. Check the team name before you click it.

**Disenchants:** the **Item Prices** tab becomes **Disenchants**. It shows the items that have been disenchanted, with no DKP column.

**What hides:** **DKP History** hides, and the DKP award and cost cards in Options hide. DKP chat commands and boss kill awards pause. None of this changes your DKP, and switching back brings it all back.

**Ties:** when two rollers tie for the top spot, their rows turn **gold** in the bidding windows and the auctioneer gets a chat notice. The addon doesn't pick for you. Re-roll between them or award the item yourself.

**Good to know:**

- Older versions don't show +1 badges, so keep your raid on v2.0.0.
- Each Community Team and guild keeps its own +1 counts. Switching modes never wipes them.

## Loot Council

Loot Council is for gear-based loot. Raiders pick what they want, and a council votes. No DKP is spent.

**How it works:**

1. The item is up. Raiders pick one of five responses: **BiS**, **Major**, **Minor**, **Off Spec** or **Pass**.
2. Your equipped items for that slot go with your pick, so the council can compare your gear.
3. The council votes in the **Council Voting** window.
4. The Master Looter awards the item to the winner.

**Responding without the addon:** players can whisper `!lc` with their pick and a short note, for example `!lc bis` or `!lc os`. The valid picks are `bis`, `major`, `minor`, `os` and `pass`. A plain `!lc` with no pick gets a reply telling them what to type.

**Choosing the council:** officers add council members from the **Loot Council** card in **Team Information** (under Officers in Community Teams, under Raiding Schedule in Guild Mode), or from the roster right-click menu with **Add to Loot Council**. This works the same in Guild Mode and Community Teams. **Remove from Loot Council** takes someone off the list.

**Tiebreak roll:** if the council vote ends in a tie, you can turn on a tiebreak roll under the Loot Council settings. It's off by default. Pick one method:

- **Auto roll:** the Master Looter's client rolls `1-100` for each tied candidate and posts the results to raid chat.
- **Players /roll:** the tied players roll `/roll 100`, and the addon takes each player's first roll.

The item owner can Roll, Re-roll or Clear a tiebreak.

**What you'll see:**

- Each candidate's **loot count for the last 30 days**, so the council can see who has had loot lately.
- **Loot History** shows the award reason for each Loot Council item.
- The Disenchants tab counts disenchant awards.
- The DKP column on the roster hides while Loot Council is on.

**Good to know:**

- Everyone should be on v2.0.0 before you use Loot Council. Older builds can pause on council changes.
- Loot Council doesn't touch your DKP. Your balances stay put, and switching back to a DKP mode brings the DKP column back.

---

# Switching modes

You can switch looting modes at any time, between raids. What happens:

- **DKP, Loot History and +1 counts stay put.**
- The DKP tabs and controls hide under MS > OS +1 and Loot Council, and come back when you switch to a DKP mode.
- You don't need to `/reload`. The bidding window updates by itself, and the same goes for switching between Guild Mode and Community Teams.
- Finish any running auction or raid timer first.

In Guild Mode, click **Save Settings**, then **Broadcast Settings** after you change any Roll or Zero Sum settings, so every officer and raider uses the same rules (see [Guild Mode Management](Guild-Mode-Management)).

## Other settings in Looting Modes

- **DKP Rounding:** how many decimal places DKP uses.
- **MAX Bid button behavior:** what the **MAX** button fills in: your DKP, the item's maximum, or the smaller of the two.
- **Anti Snipe:** adds this many seconds to the bid timer when a bid arrives in the last 10 seconds. 0 turns it off.
- **Command Channels:** where `!bid` and `!dkp` are accepted. Replies are always whispers.
- **Main Spec / Off Spec bids:** turns MS and OS bidding on or off for every looting mode.
