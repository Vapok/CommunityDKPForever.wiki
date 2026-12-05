Day-to-day tools for guild officers: adding players, paying out DKP, standby, corrections and cleanup. Everything here is on the **Guild** tab. Check the **Team:** dropdown at the bottom of the window first if your guild has more than one raid team.

## Adding players

Go to **Manage DKP Roster**.

- **By guild rank:** pick a rank under **Select Rank**, then click **Add Guild Members**.
- **By raid:** while grouped, click **Add Raid Members** to add anyone who isn't listed yet.
- **By target:** target a player and click **Add Target**. They don't have to be in your guild, which is handy for a regular guest.

> **[Screenshot Needed: `guild-manage-dkp-roster`]** — *The current Manage DKP Roster tab in Guild Mode as Guild Master, with the Guild and Community Teams tabs visible at the top and the add/remove, Whitelist Settings and Teams sections shown.*

## Raid Timer

The Raid Timer pays DKP just for being there. You'll find it on the **Adjust DKP** tab. Set the bonus amounts on the **Options** tab.

![The Adjust DKP tab with the Raid Timer](https://raw.githubusercontent.com/Vapok/CommunityDKPForever/main/Media/Adjust%20DKP%20Window.png)

| Setting | What it does |
|---|---|
| **Interval** | Minutes between payouts. 0 turns interval payouts off |
| **Bonus** | DKP paid at each interval |
| **Give On Time Bonus** | Pays the On Time Bonus when you start |
| **Give End Bonus** | Pays the Raid Completion Bonus when you end |
| **Include Standby** | Standby players get these payouts too |

Click **Initialize Raid** to start. Use **Pause Raid** and **Continue Raid** around breaks, and **End Raid** when you're done.

**Example:** On Time Bonus 10, Interval 30, Bonus 5, Completion Bonus 15. A raider there from start to finish of a three-hour night gets 10, then 5 every half hour, then 15 at the end.

Other officers in the raid see the timer, but only the **raid leader's** addon pays. If the leader disconnects and loses the timer, pass raid lead to an officer who still has it running.

## Auto Award DKP for boss kills

To pay the **Boss Kill Bonus** automatically, open `/dkp modes`, go to its **Options** tab and tick **Auto Award DKP**.

For it to pay, you need to be in a raid, the Raid Timer has to be running (not paused), and the raid leader needs the addon. If you only want boss bonuses, start the timer with **Interval** at 0.

Bosses are recognised in:

- **The Barrow Deeps**
- **Hyjal Summit**
- **Onyxia's Lair**
- World bosses: **Azuregos**, **Lord Kazzak**, **Emeriss**, **Lethon**, **Ysondre**, **Taerar** and **Prince Thunderaan**

If the addon meets a raid encounter it doesn't know yet, it may tell you it discovered a new one, or ask you to report it.

To pay standby players the boss bonus too, tick **Include Standby** next to **Auto Award DKP**. If you aren't using Standby Opt In, also tick **Include Standby** on the Raid Timer.

### Who gets paid

On the same **Options** tab, **Online Only** skips offline players and **In Same Zone** skips anyone who isn't in your zone. They apply to timer payouts, boss bonuses and Zero Sum payouts in a raid. Only players on the roster are ever paid.

## Guild Standby List

Standby is for people waiting on the bench who should still earn DKP.

### Adding people yourself

Select players in the roster who aren't in the raid, right-click, and choose **Manage Standby List**, then **Add Selected Players to Standby List**. The same menu lets you view the list, remove players or clear it.

### Letting players opt in

Tick **Standby Opt In** on the **Options** tab of `/dkp modes`. With the raid timer running, after each boss kill:

1. The standby list is **cleared**, including anyone you added by hand.
2. The raid leader's addon asks in Guild chat for standby players to check in.
3. Players have **2 minutes** to type `!standby` in Guild chat or whisper it to the raid leader. On an alt, they type `!standby MainName` with the main's exact name.
4. The window closes. If standby is included in Auto Award DKP, those who opted in get the boss bonus now.

Players need to be on the roster already.

## Manual adjustments

1. Select one or more players in the roster.
2. Open the **Adjust DKP** tab.
3. Choose a **Reason for Adjustment**. The bonus reasons fill in your default amount, and the boss reasons let you pick the boss. **Other** lets you type your own.
4. Enter or check the points. Use a negative number to take DKP away.
5. Click **Adjust DKP**.

**Example:** someone was overcharged by 20 on last night's gloves. Select them, choose **Other**, type "Gloves refund", enter 20 and apply. Write reasons you'll still understand in a month.

## Weekly DKP Decay

Decay trims everyone's points by a percentage so old stockpiles slowly shrink.

> **Warning:** decay **cannot be undone**. Check the percentage, the team and the checkboxes before you apply it. Apply it from an up-to-date copy.

1. On the **Adjust DKP** tab, find **Weekly DKP Decay**.
2. Enter the percentage as a positive number.
3. Optionally tick **Selected Players Only** to decay just the players you highlighted.
4. Decide about **Add to Negative Values**. Ticked, players below zero also have their debt reduced by that percentage. Unticked, they're left alone.
5. Click **Apply Decay** and confirm.

**Example:** with 10 percent decay, 200 DKP becomes 180. A player at -50 stays at -50, or moves to -45 with **Add to Negative Values** ticked.

## Cleaning up the roster

| Button | What it removes |
|---|---|
| **Remove Entries** | The players you select (Shift+Click for several) |
| **Purge DKP List** | Everyone who has 0 DKP **and** no DKP history |

Both ask you to confirm. Use **Remove Entries** for people who've left, and **Purge DKP List** to clear out names you added that never earned anything.

![The DKP history tab](https://raw.githubusercontent.com/Vapok/CommunityDKPForever/main/Media/DKP%20History.png)

## After the raid

Click the status dot, send **Guild** with **Merge Last 2 Weeks**, and you're done. See [Guild Mode Management](Guild-Mode-Management) for more on syncing.
