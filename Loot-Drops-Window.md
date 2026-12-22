When a boss drops loot, CommunityDKP Forever opens a **Loot Drops** window on its own. It lists the items as clickable links, so the raid can see what dropped and the officer running loot can start bids from one place. This page covers what's in the window, how to bring it back, and the optional raid chat announcements.

## Master Loot is required

The window only opens by itself when the group's loot method is **Master Loot** and **you are the Master Looter**. The same goes for sharing the drops with the rest of the raid through the addon, and for the Raid/Party chat announcements (more on those below). If the group uses Group Loot, Need Before Greed, Free For All, or someone else is the Master Looter, none of that happens on your end.

Nothing else is locked behind it. Any officer can still start an auction by hand:

- `/dkp bid <item>`
- **Alt+Shift+Click** on an item
- **Open Bidding** from the Loot Drops window, once it's open

And you can still bring the window up yourself with `/dkp loottest`, `/dkp loot`, or the minimap menu (see "Bringing the window back" below). Those work the same as before.

## What opens and when

Kill a boss as the Master Looter and the window appears with that boss's drops. You don't need to type anything.

- **It matches where you're raiding.** The window uses the Guild or Community Team colors, and a badge in the header says which one it belongs to.
- **A Master Looter bar** shows who is handling loot.
- **Items are links.** Hover one for the tooltip, or Shift+Click it into chat.

> **[Screenshot Needed: `loot-drops-window-overview`]** — *The Loot Drops window right after a boss kill: header badge, Master Looter bar and a few item rows. One shot in Guild colors, one with a Community Team.*

## For officers

Each item row has buttons for the officer running loot.

| Button | What it does |
|---|---|
| **Open Bidding** | Opens the Officer Bidding Window with that item filled in, ready to start |
| **Skip** | Marks the item as done without bidding on it, for example when it's going to a loot council or you're keeping it |
| **DE** | Disenchants the item. No DKP is charged |

**DE** works right away. You don't have to click **Open Bidding** or start a bid first. If bidding already ran and nobody bid, **DE** is still there.

**Open Bidding** starts the item in whatever looting mode you're using. In a DKP mode that's the usual bid or roll window. In MS > OS +1 it's the MS and OS rolls, and in Loot Council it's the council's response and vote. See [Looting Modes Explained](DKP-Modes-Explained).

Once bidding starts on an item, its row shows a live countdown. An item that closed with no bids shows **No bids**, and you can disenchant or skip it from there. The usual rules still apply: nothing can be started or awarded during a boss fight. See [Bidding and Loot](Bidding-and-Loot) for how bidding and awards work.

> **[Screenshot Needed: `loot-drops-officer-buttons`]** — *An officer's Loot Drops window with Open Bidding, Skip and DE on the rows, one row mid-countdown and one showing No bids.*

### Who dropped it

When the Master Looter loots a corpse, the window names the actual mob that dropped the items, not just a generic boss label. If you loot several corpses at once, you'll see the first name followed by how many others were looted with it, for example **Name (+2 more)**. The same name carries over to the Bidding window and to [Loot History](History-Pricing-and-Exports).

### The window closes itself

When every item has been awarded, disenchanted or skipped, the window closes after 10 seconds. If it closes sooner than you'd like, or you missed it, you can reopen it (next section).

## For raiders

You see the same list, with the same live countdowns. Only officers get the buttons. Your own bid window still opens the usual way when an auction starts.

When you've bid on an item, the row also shows a short confirmation of your own bid, the same line you see in your bid window (see [Bidding and Loot](Bidding-and-Loot)). Officers see it too when they bid on an item themselves. It disappears if you cancel or pass, if your bid is removed, or when bidding closes.

> **[Screenshot Needed: `loot-drops-bid-accepted`]** — *A Loot Drops row showing "Bid accepted: N DKP" under an item you've bid on.*

Each player needs the addon on their own computer to get the window, and the Master Looter needs the addon too, since that's who sends the drops out. Players without the addon can still follow along through the chat announcements below.

## Bringing the window back

Closed it by accident, or came back from a bathroom break?

- **Right-click the minimap button** and pick **Loot Drops**.
- Or type `/dkp loot`. `/dkp lootdrops` does the same thing.

You'll see the last boss's drops for the Guild or Community Team you're currently viewing. Each one keeps its own last boss, and it stays until that group's next boss drops something. With nothing to show, **Loot Drops** in the minimap menu is greyed out and says **No loot drops yet**.

## Raid and party loot announcements

Some raiders don't have the addon. To let them see what dropped, an officer can turn on **Raid/Party Loot Announcements** in **Looting Modes** (open it with `/dkp lootmodes`, `/dkp modes`, or from the minimap menu). The addon then posts the boss's drops to raid chat, or party chat in a party.

- **Master Looter only.** The lines are posted only when the loot method is Master Loot and you're the Master Looter. If you're an officer but someone else holds Master Loot, nothing is posted from your side, so you won't get doubled lines.

- **It's off by default.**
- It's a shared rule. In Guild Mode it goes out with the rest of your Looting Modes, and a Community Team's rules are shared with the team. See [Looting Modes and the Quick Menu](Looting-Modes-and-Quick-Menu).
- **No double lines for addon users.** Raid members who run CommunityDKP Forever don't see those chat lines, since they already have the window. The addon hides them for you. Players without the addon see them as normal.

> **[Screenshot Needed: `loot-announcements-toggle`]** — *The Raid/Party Loot Announcements checkbox in Looting Modes, with its Shared badge visible.*
