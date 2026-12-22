This page covers looking after a Community Team: who can do what, letting people in, changing leaders and closing a team down. To make your first team, start with [Getting Started: Community Team Leaders](Getting-Started-Community-Team-Leaders).

## The Manage Team tab

Open `/dkp`, click **Community Teams**, pick your team in the bar at the top, then open **Manage Team**. What you see depends on your role.

| Card | What it's for |
|---|---|
| **Join requests** | Approve or decline people asking to join |
| **Team Code** | The code you share to invite players |
| **Team Officers** | See who has a role. The Leader grants and revokes roles here |
| **Team Settings** | **Looting Modes** and **Allow !dkp for other players** |
| **Team Lifecycle** | Rename, transfer or dissolve the team, or leave it |

![Manage Team tab for a Community Team leader showing Team Code, Team Officers, Team Settings, and Team Lifecycle](https://raw.githubusercontent.com/Vapok/CommunityDKPForever/main/Media/community-manage-team.png)

The team's message of the day and Raiding Schedule are written on this same tab, in the Leader's and Co-Leaders' version of **Team Overview**. See [Team Overview and Raiding Schedules](Team-Overview-and-Raiding-Schedules).

## Roles

Every team has one **Leader**. The Leader can appoint two kinds of officer: **Co-Leaders** and **Master Looters** (shown as **ML** in places). Everyone else is a regular member, shown as **Raider**.

| What you can do | Leader | Co-Leader | Master Looter | Member |
|---|---|---|---|---|
| Add and remove players, approve join requests | Yes | Yes | No | No |
| Adjust DKP and decay | Yes | Yes | No | No |
| Run bidding and award loot | Yes | Yes | Yes | No |
| Run the raid timer and set item prices | Yes | Yes | Yes | No |
| Change team settings and DKP rules | Yes | No | No | No |
| Grant or revoke officers | Yes | No | No | No |
| Rename, transfer or dissolve the team | Yes | No | No | No |
| View the roster and history, and bid | Yes | Yes | Yes | Yes |

Being a guild officer gives you nothing extra in a Community Team. Only the team role counts.

## Creating a team

On the **Community Teams** tab, click **Create a Raid Team**, or click the team name in the bar and choose **Create New Team…** Give it a name of 3 to 24 characters, add a note if you like, pick a **Settings template** and click **Create Team**.

You can lead up to 5 teams and belong to up to 10.

## Team Codes

The **Team Code** card always has your team's join code. It looks like `CDKP:` followed by a string of characters, then `@` and a character name.

1. Click the code and press **Ctrl+C**.
2. Paste it into Discord, a whisper or chat.

The name after `@` is the officer who copied it, and that's who gets the request if the player isn't grouped with you. So have the officer who'll be online copy the code.

There's no button to generate a new code, and renaming the team doesn't change it. A code isn't a password: someone new only gets in when an officer clicks **Approve** under **Join requests**. If an old code is floating around, just **Decline** requests you don't recognize. If a different officer should receive requests, that officer copies the code from their own **Manage Team** tab and shares that one.

A player who is already on the roster is let in automatically when an officer is online.

## DKP Rules and Zero Sum Roll

The Leader sets the team's DKP rules on **Manage Team**, then **DKP Rules**. If you pick **Zero Sum**, choose a Bid Method: **Minimum Bid**, **Static** or **Roll**. With **Roll**, raiders `/random`, the highest roll wins, and only the winner pays the item's flat price into the Zero Sum Bank. The Roll Settings (**Minimum Roll**, **Maximum Roll**, **Use Percentage for Rolls** and **Add to Max Roll**) are explained in [DKP Modes Explained](DKP-Modes-Explained). You can change the looting mode or switch between teams and Guild Mode without a `/reload`. The team's looting mode can also be one of the two Non-DKP modes, MS > OS +1 or Loot Council. See [Looting Modes Explained](DKP-Modes-Explained).

## Appointing and removing officers

Only the Leader can do this.

1. On **Manage Team**, go to **Team Officers**.
2. Type a name next to **Grant:**. The player has to be on the roster.
3. Pick **Co-Leader** or **Master Looter** and click **Grant**.

To take a role away, click **Revoke**, then **Confirm revoke?**. To move a Co-Leader down to Master Looter, revoke first and then grant the new role. If one of your own alts is on the roster, you'll be offered **Make Co-Leader** for it.

### Changes from a removed officer

If a former officer made changes after their role was taken away (say they were offline and hadn't heard yet), those changes are held and not applied. **Manage Team** shows a notice with a **Review** button. See [Community Teams Syncing](Community-Teams-Syncing).

## Transferring leadership

1. Make sure the new Leader is already a **Co-Leader**.
2. In **Team Lifecycle**, click **Transfer Leadership…**
3. Choose them, type `TRANSFER` to confirm and click **Transfer**.

They become the Leader and you become a Co-Leader. Only the new Leader can hand it back. Do this when they and your other officers are online and grouped, so everyone hears about it right away.

**Example:** you're taking a month off. Make your most reliable officer a Co-Leader if they aren't one, transfer the team to them at the end of a raid, and carry on as a Co-Leader when you return.

## Renaming a team

The Leader clicks **Rename…** under **Team Lifecycle**, types the new name and clicks **Rename**.

## Leaving a team

Click **Leave Team** under **Team Lifecycle** and confirm. You keep a read-only copy of the history, and you can come back if an officer adds you again. The Leader has to transfer leadership first, or dissolve the team.

## Dissolving a team

This closes the team for everyone and **can't be undone**.

1. As Leader, click **Dissolve Team…**
2. Type the team name to confirm.
3. Click **Dissolve Team**.

Everyone keeps a read-only copy of the history, but nobody can award, adjust or edit anything in it again. [Export your standings](History-Pricing-and-Exports) first if you want a copy outside the game.

Teams you've left, been removed from or seen dissolved are listed as archived in the team list. **Delete Local Archive…** removes that copy from your computer only. It doesn't affect anyone else.

## Your Accent Color

On the **Options** tab, find the **Community Teams** card and choose an **Accent Color**: Teal, Violet, Steel Blue, Emerald, Crimson, Amber Copper or **Custom…**. **Reset** puts the default back.

It applies to all your characters, changes right away and is never sent to teammates. Picking something close to gold makes teams harder to tell apart from Guild Mode.

![Options tab Community Teams card with the accent color swatches](https://raw.githubusercontent.com/Vapok/CommunityDKPForever/main/Media/community-accent-color.png)

## Join prompt settings

The same card holds these choices. The raid prompts they control are explained in [Community Teams Roster and Raids](Community-Teams-Roster-and-Raids).

| Setting | What it does |
|---|---|
| **Ask before joining a raid's team** | When off, a join request is sent for you. Officers still approve anyone who isn't on their roster |
| **Auto-accept from guildmates** | Sends the request without asking when the team's raid is run by a guildmate. Only applies while asking is on |
| **Show raid-start switch toasts** | Offers to switch your view when a team you're on starts a raid |
| **Blocked leaders** | Leaders you chose **Never** for. Click **Unblock** to hear from them again. This list is per character |
