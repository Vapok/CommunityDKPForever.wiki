A Community Team is a DKP group you run yourself. You don't need to be a guild officer, or in a guild at all. It suits PUGs that keep coming back, alliances across guilds, a handful of friends, or GDKP-style runs that use points (the addon tracks DKP, not gold).

Each team has its own roster, points, history and settings. Nothing in it changes your guild's DKP, and a Community Team **never posts in Guild chat**. While you're viewing a team, `!bid`, `!dkp` and `!standby` typed in Guild chat are ignored.

## Step 1: Create your team

1. Open `/dkp` and click the **Community Teams** tab.
2. Click **Create a Raid Team**. If you're already on a team, click the team name in the bar and choose **Create New Team…**
3. Enter a **Team Name** (3 to 24 characters), for example "Thursday Onyxia".
4. Add a **Note** if you like, such as your schedule or loot rules.
5. Pick a **Settings template**: the addon defaults, a copy from another team, or your guild's settings if offered. This copies rules and prices, never players or history.
6. Click **Create Team**. You're the **Leader**.

The next box shows your Team Code. Click **Manage Team** to carry on setting up.

You can lead up to 5 teams and belong to up to 10.

![The Create a Raid Team window with a team name filled in, the Settings template dropdown and the Create Team button](https://raw.githubusercontent.com/Vapok/CommunityDKPForever/main/Media/community-create-team.png)

## Step 2: Pick your accent color

Open the **Options** tab, find the **Community Teams** card and choose an **Accent Color**: Teal, Violet, Steel Blue, Emerald, Crimson, Amber Copper or **Custom…**. **Reset** puts the default back.

The color helps you tell at a glance that you're not in Guild Mode. It's your own display setting: it applies across your account and isn't sent to your teammates.

![Options tab Community Teams card with the accent color swatches](https://raw.githubusercontent.com/Vapok/CommunityDKPForever/main/Media/community-accent-color.png)

## Step 3: Set your DKP rules

Only the Leader can change these.

1. On the **Manage Team** tab, in **Team Settings**, click **Looting Modes** (`/dkp modes` does the same). Choose one of the six looting modes and its rules, then close the window.
2. Open the **Options** tab and fill in **Default DKP Award Values** and your minimum bids or item costs. Press **Enter** or **Tab** after typing in a box, then click **Save Settings**.

Also in **Team Settings**, **Allow !dkp for other players** decides whether someone can look up another player's points. Players can always check their own.

## Step 4: Share your Team Code

Your code is always on the **Manage Team** tab, in the **Team Code** card. It starts with `CDKP:`, followed by a string of characters, then `@` and a character name.

1. Click the code and press **Ctrl+C**.
2. Paste it into Discord, a whisper or chat.

The name after `@` is the officer who copied the code. That's who the request goes to when the player isn't grouped with you.

The code isn't a password. When someone uses it, a **Join requests** card appears on **Manage Team**, and you click **Approve** or **Decline**. Someone already on your roster is let in automatically when an officer is online. If no officer answers, the player's request is kept and tried again at a later login.

Raiders who have the addon are also asked about joining when they're in your raid.

![Manage Team tab for a Community Team leader showing Team Code, Team Officers, Team Settings, and Team Lifecycle](https://raw.githubusercontent.com/Vapok/CommunityDKPForever/main/Media/community-manage-team.png)

## Step 5: Appoint officers

On **Manage Team**, in **Team Officers**, enter a name next to **Grant:** (they need to be on the roster), choose a role and click **Grant**. On a brand new team, do step 6 first so there's someone to pick.

| Role | Can do |
|---|---|
| **Co-Leader** | Roster, DKP and awards. Not settings, officers or transferring the team. |
| **Master Looter** | Awards, bidding, the raid timer and item prices only. |

To take a role away, click **Revoke**, then **Confirm revoke?**.

The **Team Lifecycle** card has **Rename…**, **Transfer Leadership…** (to a Co-Leader) and **Dissolve Team…**. Transfer leadership only when the new Leader and all your officers are online.

## Step 6: Build your roster

Go to the **Manage Team Roster** tab.

| Button | What it does |
|---|---|
| **Add Current Raid** | Adds everyone in your group who isn't on the roster, as **active** players. |
| **Add Target** | Adds the player you've targeted, as **Standby** unless **Add as active** is ticked. |
| The arrow next to Add Target (**Add Player**) | Adds someone by name. Type their full **First Last** name, then click **Add to Standby**, or tick **Add as active** and click **Add**. |

The **Add as active** box is inside the **Add Player** pop-up, and your choice there also applies to **Add Target**. Add Player suggests names from your raid, friends and recent whispers.

For example, your regulars are in the raid, so you click **Add Current Raid**. Then a friend whispers that she can fill in later, so you add her by name and leave her on **Standby**.

To change someone later, right-click them in the roster and choose **Promote to active**, **Move to standby** or **Remove from roster…**. A removed player's balance is archived and comes back if you add them again.

Small icons mark who uses the addon and who only bids through chat, and standby players have a **Standby** tag.

![The Manage Team Roster tab with the Add Player pop-up open, showing the Add as active box and the Add to Standby button](https://raw.githubusercontent.com/Vapok/CommunityDKPForever/main/Media/community-roster-add-player.png)

## Step 7: Run your first night

1. Select your team in the bar at the top.
2. Form a **raid group** and click **Add Current Raid**.
3. Open **Adjust DKP**, set up the **Raid Timer** (Interval, Bonus and the checkboxes) and click **Initialize Raid**. This tells addon users in the raid that your team is running it.
4. For loot, hover the item and press **Shift + Alt**, click **Start Bidding**, pick the winner and click **Award Item**. Players bid in their bid window, in raid chat or by whisper, depending on your **Command Channels**.
5. At the end, click **End Raid**.

For automatic boss kill DKP, tick **Auto Award DKP** on the **Options** tab of the **Looting Modes** window before the raid.

Have the Leader or a Co-Leader be raid leader, with the Raid Timer running. Only the raid leader's addon pays out timer and boss kill DKP.

Confirmations name your team and say **(Community Team)**, so read them before clicking Yes. If you see a notice that the raid is being run as a different team, check which team you mean before awarding anything.

If someone in the group who isn't on the roster sends `!bid`, officers are asked about it. Click **Add to Roster** and ask them to bid again.

### Zero Sum teams

Under **Manage Team**, then **DKP Rules**, Zero Sum has three Bid Methods: **Minimum Bid**, **Static** and **Roll**. With **Roll**, raiders `/random`, the highest roll wins, and only the winner pays the item's flat price into the bank. Roll Settings work the same as in Guild Mode (see [Looting Modes Explained](DKP-Modes-Explained)). Changing the looting mode doesn't need a `/reload`.

You can pay out the Zero Sum bank in a raid, and also when you aren't in one. Outside a raid it goes to your **active** roster. Tick **Include Standby** to include the bench. Have just one officer pay out a given bank.

## Next

Send your players to [Getting Started: Raiders](Getting-Started-Raiders).
