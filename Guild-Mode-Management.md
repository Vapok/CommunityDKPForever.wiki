This page is for Guild Masters and officers looking after a guild's DKP on the **Guild** tab. For first-time setup, start with [Getting Started: Guild Leaders](Getting-Started-Guild-Leaders).

![Main window in Guild Mode with the Guild and Community Teams tabs on top, and the status dot and Team dropdown along the bottom](https://raw.githubusercontent.com/Vapok/CommunityDKPForever/main/Media/guild-mode-top-tabs.png)

## Who can manage DKP

- The **Guild Master** always can.
- By default, so can anyone whose guild rank is allowed to **edit officer notes**.
- The optional **Officer Whitelist** narrows that down to the officers you pick.

If someone should or shouldn't have access, the first thing to check is their guild rank permissions.

## Officer Whitelist

Use this if some ranks can edit officer notes but shouldn't touch DKP. If you're happy with all your officers, leave it empty. Only the Guild Master sets it up.

1. On **Manage Team Roster**, select the officers you trust.
2. Under **Whitelist Settings**, click **Set Whitelist**.
3. Click **Send Whitelist** while your officers are online.
4. Click **View Whitelist** to select everyone on it and check your work.

An officer who hasn't received the list still has full officer rights in their addon, so send it again if someone was offline. To remove the whitelist, click **Set Whitelist** with nobody selected, then **Send Whitelist**.

![The roster management tab](https://raw.githubusercontent.com/Vapok/CommunityDKPForever/main/Media/Manage%20Roster%20Window.png)

## Guild raid teams

If you run more than one raid group, each can have its own DKP table. For example, a "Tuesday" team and a "Weekend" team, so points earned on one night can't be spent on the other.

1. On **Manage Team Roster**, find the **Teams** section.
2. Click **Add new team**.
3. To rename a team, select it, type the new name and click **Rename team**.
4. Use the **Team:** dropdown at the bottom of the window to switch, then add players to that team.

Only the Guild Master can add or rename teams, and **teams can't be deleted**. Check the dropdown before awarding anything.

These are different from Community Teams, which are separate groups any player can create.

## Sharing your DKP rules

Open `/dkp modes`, make your changes and click **Broadcast Settings**. This sends the looting mode and rules, item values and bonus values (the ones on the **Options** tab) so everyone runs loot the same way.

Click **Save Settings** first, then **Broadcast Settings**. Broadcast again after changing the looting mode, prices, bonuses, or any Roll or Zero Sum Roll setting, so officers and raiders stay in sync. Settings and DKP tables are shared separately, so this button doesn't send anyone's points.

![Looting Modes window showing the Broadcast Settings button at the bottom](https://raw.githubusercontent.com/Vapok/CommunityDKPForever/main/Media/dkp-modes-broadcast-settings.png)

## The sync dot

The small dot in the bottom-left corner of the window tells you whether your copy is current.

| Dot | Meaning |
|---|---|
| **Green** | Your tables are up to date |
| **Red** | At least one table is out of date. Hover to see what you're missing |

If yours is red, get an up-to-date officer to broadcast to you **before** you change any DKP. Don't broadcast from an out-of-date copy. The addon blocks or warns about it, because it can wipe out newer data.

## Automatic catch-up between guildmates

You don't need a Discord bot or any outside server to stay current. If you were offline for a while, your Guild DKP history fills in from other guildmates who are online and running the addon. Nobody has to click anything.

Officer changes to Looting Modes spread the same way, and it holds up when two officers edit at once. The manual broadcasts below are still there for setting up a new install or fixing a bad copy.

## Broadcasting DKP

Officers can click the status dot to open the broadcast window.

1. Choose who to send to: **Guild**, or **Player** for one person.
2. Choose what to send.
3. Click **Broadcast**.

| Option | What it does | Use it when |
|---|---|---|
| **Merge Last 2 Weeks** | Sends the last two weeks and only adds entries the other person is missing | Wrapping up a raid night, or two officers ran separate raids |
| **Full Broadcast** | **Replaces** their tables with an exact copy of yours | Setting up a new install, or fixing a badly broken copy |

Anything the receiver has that you don't is **lost** with a Full Broadcast. If in doubt, merge.

### Catching up a late or disconnected raider

- Missed part of tonight, or a week: select **Player**, enter their name, tick **Merge Last 2 Weeks** and broadcast.
- Brand new, or away longer than two weeks: send a **Full Broadcast** to just that player, after checking your own dot is green.
- Several people had trouble: **Guild** plus **Merge Last 2 Weeks** after the raid catches them all.

The player needs to be online, and sending waits if you're in a boss fight.

## Next

Adding players and handing out points is covered in [Guild Mode Roster and Awards](Guild-Mode-Roster-and-Awards).
