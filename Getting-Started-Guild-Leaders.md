This page takes a Guild Master from a fresh install to the end of the first raid night. Everything here happens on the **Guild** tab of the window.

If you want to run a group that isn't tied to your guild, see [Getting Started: Community Team Leaders](Getting-Started-Community-Team-Leaders) instead.

## Who can change DKP?

As Guild Master you always can. By default, so can anyone whose guild rank is allowed to edit officer notes. You can narrow that down with the whitelist in step 6.

## Step 1: Choose a looting mode

Type `/dkp modes` and pick your looting mode. There are six: four DKP modes and two Non-DKP modes. The Non-DKP modes don't spend DKP on loot. See [Looting Modes Explained](DKP-Modes-Explained) for all six.

| Mode | In short | Example |
|---|---|---|
| **Minimum Bid Values** | Items have a starting price and players bid up from there. | A chest starts at 70. Two players bid 80 and 95, and you pick the winner. |
| **Static Item Values** | Every item has a set price. Players say they want it. | A ring costs 40. Three players type `!bid`, and you choose who gets it. |
| **Roll Based Bidding** | Players `/random` in a range you set up, which can be tied to their DKP. | If you base the top of the range on DKP, a player with 300 rolls 1-300 and one with 100 rolls 1-100. |
| **Zero Sum** | DKP spent on an item goes into a bank that you split among the raid. Items can use a fixed price, bids or rolls. | Someone pays 100 for a weapon, and that 100 is shared out afterwards. With the Roll bid method, the highest roll wins and only the winner pays. |
| **MS > OS +1** (Non-DKP) | Main Spec always beats Off Spec. Among Main Spec rollers, the lowest +1 count wins. Your DKP stays put. | Two Main Spec players roll `/roll 100`. The one with fewer +1s wins. |
| **Loot Council** (Non-DKP) | Raiders pick BiS, Major, Minor, Off Spec or Pass, and the council votes. No DKP is spent. | A raider picks BiS, the council sees their equipped gear, and the Master Looter awards the item. |

In **Looting Modes**, **Command Channels** controls where chat commands are accepted (whisper, raid, guild). Look through the other rules too, then click **Save Settings**. You don't need a `/reload` after changing your mode.

## Step 2: Set your default values

Open `/dkp`, go to the **Options** tab and fill in:

- **Default DKP Award Values**: On Time Bonus, Boss Kill Bonus, New Boss Kill Bonus, Raid Completion Bonus, Unexcused Absence (a negative number) and Decay Amount.
- **Default Minimum Bid Values** for each gear slot, and **Default Maximum Bid Values** if you want a cap. A maximum of 0 means no cap. In fixed-price setups you set item costs here instead.

Click **Save Settings**.

![The Options tab with award values and minimum bids](https://raw.githubusercontent.com/Vapok/CommunityDKPForever/main/Media/DKP%20Options.png)

## Step 3: Share the settings

Open `/dkp modes` again and click **Broadcast Settings**. This sends your mode, rules and values out so everyone runs loot the same way. Do this while your officers are online, and again whenever you change something important. That includes any Roll or Zero Sum Roll settings, so officers and raiders see the same ranges.

## Step 4: Add your raiders

Go to the **Manage Team Roster** tab.

- **By guild rank:** choose a rank under **Select Rank**, then click **Add Guild Members**. For example, add everyone ranked "Raider" in one go, then repeat for "Trial".
- **By raid:** while grouped, click **Add Raid Members** to add anyone in the group who isn't listed yet.
- **By target:** target a player and click **Add Target**. This works for someone outside your guild too, such as a regular guest.

To remove players, select them in the roster (Shift+Click for several) and click **Remove Entries**.

![The roster management tab](https://raw.githubusercontent.com/Vapok/CommunityDKPForever/main/Media/Manage%20Roster%20Window.png)

![Manage Team Roster tab in Guild Mode with add and remove buttons, Whitelist Settings, and the Teams section](https://raw.githubusercontent.com/Vapok/CommunityDKPForever/main/Media/guild-manage-dkp-roster.png)

## Step 5: Extra raid teams (optional)

If your guild runs more than one raid group, each can have its own DKP table.

1. On **Manage Team Roster**, find the **Teams** section.
2. Click **Add new team**. To rename one, select it, type the new name and click **Rename team**.
3. Use the **Team:** dropdown at the bottom of the window to choose whose table you're looking at, then add that team's players.

Only the Guild Master can add or rename teams, and a team **can't be deleted** once created, so don't make extras just to try it out.

These guild raid teams are not the same thing as **Community Teams**. Guild raid teams live inside your guild. Community Teams are separate groups that anyone can create.

## Step 6: Officer whitelist (optional)

Skip this if you're happy for all your officers to manage DKP.

1. In the roster, select the officers you trust with DKP.
2. In **Whitelist Settings**, click **Set Whitelist**.
3. Click **Send Whitelist** while your officers are online.
4. **View Whitelist** shows who is on it.

To clear it, click **Set Whitelist** with nobody selected, then send it again.

## Step 7: Run your first raid night

### Before the first pull

1. Check the **Team:** dropdown is set to tonight's team.
2. Invite everyone, then click **Add Raid Members** to catch anyone missing.

### Start the Raid Timer

1. Open the **Adjust DKP** tab and find **Raid Timer**.
2. Set **Interval** (minutes between payouts) and **Bonus** (DKP per payout).
3. Tick **Give On Time Bonus**, **Give End Bonus** and **Include Standby** as you like.
4. Click **Initialize Raid**.

For example, an interval of 30 and a bonus of 5 pays the raid 5 DKP every half hour. Only the raid leader's addon actually pays it out, so the raid leader should have the timer running. Use **Pause Raid** and **Continue Raid** for breaks.

![The Adjust DKP tab with the Raid Timer](https://raw.githubusercontent.com/Vapok/CommunityDKPForever/main/Media/Adjust%20DKP%20Window.png)

### Boss kills and loot

- To pay the Boss Kill Bonus automatically, open `/dkp modes`, go to its **Options** tab and tick **Auto Award DKP**.
- To auction an item, hover it and press **Shift + Alt**, or type `/dkp bid` and Shift+Click the item into chat.
- Set the bid timer, click **Start Bidding**, select the winner, check the cost and click **Award Item**. Click **DE** if nobody wants it.
- Loot can't be bid on or awarded during a boss fight. Wait for the fight to end.

![The officer bidding window with bids coming in](https://raw.githubusercontent.com/Vapok/CommunityDKPForever/main/Media/Officer%20Bidding%20Window%20%28with%20Bids%29.png)

### Wrapping up

1. Click **End Raid**.
2. Click the small status dot in the bottom-left corner of the window to open the broadcast window. Tick **Guild** and **Merge Last 2 Weeks**, then click **Broadcast**. This catches up anyone who disconnected.

**Merge Last 2 Weeks** only fills in entries people are missing. **Full Broadcast** replaces everyone's tables with yours, so use it only when you're sure your copy is the right one.

## Before next week

- A green status dot means your tables are current. Red means you're out of date, so ask an up-to-date officer to broadcast before you change anything.
- If your guild uses decay, apply **Weekly DKP Decay** on the **Adjust DKP** tab. It can't be undone, so check the percentage first.
- Send your raiders to [Getting Started: Raiders](Getting-Started-Raiders).
