How to build a Community Team's roster and run its raids. Roles and who's allowed to do what are in [Community Teams Management](Community-Teams-Management).

## Adding players

Go to **Manage DKP Roster** with your team selected. The Leader and Co-Leaders can make roster changes.

| Button | Who it adds | Starts as |
|---|---|---|
| **Add Current Raid** | Everyone in your group who isn't on the roster | Active |
| **Add Target** | The player you've targeted | **Standby**, unless **Add as active** is ticked |
| The arrow next to Add Target (**Add Player**) | Someone you type in by their full **First Last** name | **Standby**, unless **Add as active** is ticked |

In the **Add Player** pop-up, the button reads **Add to Standby** or **Add**, depending on the **Add as active** box. Your choice there also applies to **Add Target**. Names from your raid, friends and recent whispers are suggested as you type.

**Example:** eight regulars are in your raid, so you click **Add Current Raid**. Bob can only make it now and then, so you type his name into **Add Player** and leave him on Standby.

![The Add Player pop-up on the Manage DKP Roster tab](https://raw.githubusercontent.com/Vapok/CommunityDKPForever/main/Media/community-roster-add-player.png)

## Right-click actions

Right-click a player in the roster (or select several first):

- **Promote to active**
- **Move to standby**
- **Remove from roster…**

You can also hover a Standby player's row and click **Promote**. A removed player's balance and entry are archived, and adding them again brings them back.

![The right-click menu on a roster row, with Promote to active, Move to standby and Remove from roster under Manage Lists](https://raw.githubusercontent.com/Vapok/CommunityDKPForever/main/Media/community-roster-right-click.png)

## Standby in teams vs. in Guild Mode

| | Community Team | Guild Mode |
|---|---|---|
| **What it is** | A status on the roster. Each player is either active or Standby | A separate bench list you fill for raid night |
| **How you see it** | A **Standby** tag after the name | **View Standby List** on the right-click menu |
| **How you change it** | **Promote to active** and **Move to standby** | **Manage Standby List** |
| **New players** | May start on Standby, depending on how you add them | Not on the bench until you add them |

Standby players only earn timer and boss DKP when **Include Standby** is ticked. See [Guild Mode Roster and Awards](Guild-Mode-Roster-and-Awards) for the guild bench.

**Standby Opt In** (on the **Options** tab of `/dkp modes`) works in teams too. After each boss kill the standby list is **cleared**, which removes every Standby tag, and players have 2 minutes to whisper the raid leader `!standby`, or `!standby First Last` if they're on another character. If you use Standby to mean "not a regular", leave this option off.

## Addon icons

Small icons in the roster show who has the addon. Hover a player to see it in words.

| Marker | Meaning |
|---|---|
| **Addon: Yes** | Uses CommunityDKP Forever |
| **!bid only** | Bids by chat. This updates when that character shows up with the addon |
| **Standby** tag | On the team's standby list |

Team members who are grouped together also share their **Spec**, **Role** and addon **Version** with each other. You don't need to do anything, and the info stays after a reload or a roster update. The roster's **Rank** column shows Team Rank (**Leader**, **Officer** or **Member**). Hover it for the exact role, like **Co-Leader** or **Master Looter**. See [History, Pricing and Exports](History-Pricing-and-Exports) for switching the column.

The **Filters** tab can narrow the roster to **Standby** or **!bid only** players.

## Someone off the roster bids

If a player in your group who isn't listed sends `!bid`, officers running bids get a prompt.

- **Add to Roster** adds them. Their first bid doesn't count, so **ask them to bid again**.
- **Ignore** dismisses it.
- With several unlisted bidders, **Review** lists them so you can handle each one.

**What you'll see:** a small prompt pops up on your screen naming the player who sent `!bid`, with two buttons, **Add to Roster** and **Ignore**. Click **Add to Roster** if they're one of yours, then ask them to type `!bid` again. Click **Ignore** if it was a stray bidder you don't want on the team.

## Running a raid

1. Select your team in the bar at the top.
2. Form a **raid group** and add any new faces with **Add Current Raid**.
3. On **Adjust DKP**, set up the **Raid Timer** and click **Initialize Raid**. This tells addon users in the group which team is running.
4. Run loot as described in [Bidding and Loot](Bidding-and-Loot).
5. Click **End Raid** when you're finished.

Have the Leader or a Co-Leader be raid leader with the timer running. Only the raid leader's addon pays out timer and boss kill DKP. For automatic boss DKP, tick **Auto Award DKP** on the **Options** tab of the DKP Modes window.

Confirmation boxes name the team and say **(Community Team)**. Read them before you click Yes.

### Dungeons and bosses are remembered

When you kill a boss in a 5-man dungeon or raid you haven't visited before, the addon saves that instance and its bosses to your boss lists for good. This doesn't hand out boss DKP by itself. Boss awards still follow your normal raid settings. Regular mobs that aren't bosses stay in **Recent Kills**.

## Prompts raiders may see

| Prompt | When | Choices |
|---|---|---|
| **Join "Team Name"?** | The raid belongs to a team you're not on | **Join**, **Not Now**, or **Never** for that leader |
| **Raid active: Team Name** | You're on the team but looking at something else | **Switch** or **Stay** |
| **Two teams claim this raid** | More than one team has announced itself | Pick one, or **Neither**. Nothing switches until you choose |

Prompts wait while you're in combat. Ones you don't answer move to a waiting list: a dot appears on the minimap button, and right-clicking it shows **Waiting for you**. Hit **Never** by mistake? Use **Undo**, or unblock the leader later on the **Options** tab.

**What you'll see:** when you land in a team's raid, a prompt appears with the team name and the leader's name, plus three buttons. **Join** puts you on the team. **Not Now** closes it and lets it ask again later. **Never for** that leader's name stops prompts from them until you unblock them.

## Guild chat is never used

Community Teams talk through **raid chat, raid warnings, party chat and whispers**. They never post to Guild or Officer chat, and they don't take `!bid`, `!dkp` or `!standby` from Guild chat. This is true even if your whole team happens to be in one guild.

## Zero Sum payouts

In a raid, the bank is split among raid members on the roster. Outside a raid, a Community Team can still pay it out to its **active** players, plus Standby players if **Include Standby** is ticked. Details and an example are in [DKP Modes Explained](DKP-Modes-Explained).
