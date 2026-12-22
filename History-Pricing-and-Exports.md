Where to look things up, fix mistakes and get your numbers out of the game. These tools work in both Guild Mode and Community Teams, and show whichever one you're viewing.

## Loot History

Every awarded item: who got it, what it cost, and the boss and zone.

![The loot history tab](https://raw.githubusercontent.com/Vapok/CommunityDKPForever/main/Media/Loot%20History%20Window.png)

When the Master Looter handled the loot, the boss column shows the name of the mob that dropped the item, with **(+N more)** if several corpses were looted together.

Under Loot Council, each entry also shows the award reason. The Disenchants tab counts disenchant awards, and the Roster's DKP column hides while Loot Council is on.

Use the filters at the top to narrow the list by player or item, or by zone and boss. **Deleted Entries** shows what has been removed, and **No Filter** brings everything back. **Shift+Click** links an item in chat and **Alt+Click** links the whole line. Hover an item to see its tooltip.

### Fixing a loot entry

Officers can right-click an entry.

- **Edit Entry** reopens the award confirmation. To give the item to someone else, select that one player in the roster first, then right-click the entry and choose **Edit Entry**. With nobody selected, you can correct the cost for the original winner.
- **Delete Entry** removes it and refunds the DKP.

**Example:** the wrong "Tom" got the ring. Select the right one in the roster, right-click the ring in Loot History, choose **Edit Entry** and confirm.

In Community Teams, deleting entries is for the Leader and Co-Leaders.

## DKP History

Every bonus, adjustment and decay.

![The DKP history tab](https://raw.githubusercontent.com/Vapok/CommunityDKPForever/main/Media/DKP%20History.png)

Filter by player or by reason (including boss kill bonuses and other reasons), or pick **Deleted Entries** to see what's been removed. DKP History is hidden while you're in MS > OS +1 or Loot Council, since those modes don't use DKP. Switching back brings it all back.

To undo an entry, an officer right-clicks it and chooses **Delete DKP Entry**. The DKP is refunded or removed for every player on that entry. Read the confirmation: deleting a raid-wide bonus changes everyone who received it.

**Example:** you paid the on-time bonus twice. Right-click one of the two entries, delete it, and the extra points come back off.

**How to find it:** open the **DKP History** tab, point at any entry row and right-click. A small menu opens with **Delete DKP Entry**. Click it, read the confirmation box, and confirm.

## Pricing

The **Pricing** tab lists saved item prices and how many times each item has been disenchanted. Click a column header to sort.

![The item price list](https://raw.githubusercontent.com/Vapok/CommunityDKPForever/main/Media/Price%20Listing.png)

The count goes up when an officer clicks **DE** in the bidding window. If **Decrease Disenchant Value** is ticked on the **Options** tab, an item that has been disenchanted 3 times has its value halved on later disenchants, down to a minimum of 5 DKP. Setting custom prices is covered in [Bidding and Loot](Bidding-and-Loot). Under MS > OS +1 this tab is called **Disenchants**, and it has no DKP column.

## Filtering the roster

![The roster with the filters panel](https://raw.githubusercontent.com/Vapok/CommunityDKPForever/main/Media/Roster%20Window.png)

| Tool | What it does |
|---|---|
| **Search** | Matches name, class, spec, rank or role |
| Class checkboxes | Show only the classes you want, or **All Classes** |
| **In Party/Raid** | Only people in your group |
| **Online** | Only people who are online |
| **Not In Raid** | Only people who aren't in your raid |
| **Standby** (Community Teams) | Only standby players |
| **!bid only** (Community Teams) | Only players who bid by chat |
| **Class Distribution** | A bar chart of the classes on your roster, under the filters |

In Guild Mode, see the bench by right-clicking the roster and choosing **Manage Standby List**, then **View Standby List**.

![Filters tab with class checkboxes, raid and online filters, and the class distribution chart](https://raw.githubusercontent.com/Vapok/CommunityDKPForever/main/Media/filters-tab-class-distribution.png)

### Changing the middle column

The dropdown in the middle column header switches between **Class**, **Spec**, **Rank**, **Role** and **Version** (the addon version each player has).

In a Community Team, the **Rank** view shows each player's Team Rank (**Leader**, **Officer** or **Member**) instead of a guild rank. Hover it for the exact role, such as **Co-Leader** or **Master Looter**. **Spec**, **Role** and **Version** fill in by themselves for team members who are grouped together and running the addon. They're shared automatically and are still there after a reload or when the roster updates.

> **[Screenshot Needed: `team-roster-rank-column`]** — *A Community Team roster with the middle column set to Rank, and the tooltip on a Co-Leader or Master Looter.*

Hover a player to see more, including recent history and lifetime DKP earned and spent. **Tooltip History Count** on the **Options** tab sets how many recent entries are listed.

## Display options

On the **Options** tab:

| Setting | What it does |
|---|---|
| **Main GUI Size** | Scales the window from 50% to 200% |
| **Timer Size** and **Move Bid Timer** | Resize and place the countdown bar |
| **Tooltip History Count** | Number of recent entries in tooltips |
| **Loot History Limit** and **DKP History Limit** | Maximum history entries stored |
| **Auto Open Bid Window** | Opens your bid window when an auction starts |
| **Suppress Addon Notifications** | Quiets the addon's notifications |
| **Suppress Automatic Whispers** | Hides automatic bidding whispers |

Click **Save Settings** after making changes. If a window ends up off screen, type `/dkp reset`.

## Minimap button

- **Click** to open or close the main window.
- **Drag** to move the button.
- **Right-click** for the quick menu: **Open DKP Window**, **General Options**, **Looting Modes**, **Loot Drops**, and **Pending Invites** when a dot is showing. It also brings back a bid or council window you closed, and **Zero Sum Bank** for officers in Zero Sum mode. See [Looting Modes and the Quick Menu](Looting-Modes-and-Quick-Menu).

## Exporting your data

Type `/dkp export`. It exports what you're currently viewing, and for a Community Team the window shows the team name.

1. Choose a format.
2. Click **1) Generate DKP Table**, **2) Generate DKP History** or **3) Generate Loot History**.
3. Click **Select All**, press **Ctrl+C** and paste it into a text file or spreadsheet.

| Format | Good for |
|---|---|
| **HTML** | A web page. Generate all three in order and paste them one after another into one file |
| **CSV** | Spreadsheets and tools that read comma-separated data |
| **XML** | Websites or programs built to read XML |

Large histories can freeze the screen for a few seconds, so don't export mid-pull. HTML history and loot exports are limited to the most recent 200 entries each.

**What you'll see:** the **Export DKP** window has a format dropdown at the top and a big text box in the middle. Along the bottom are **Select All** on the left and the three generate buttons on the right, numbered 1 to 3. Click a generate button and the text box fills with the output. Use **Select All** to highlight it, then copy.
