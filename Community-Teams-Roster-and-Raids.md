How to build a Community Team's roster and run its raids. Roles and who's allowed to do what are in [Community Teams Management](Community-Teams-Management).

## Adding players

Go to **Manage Team Roster** with your team selected. The Leader and Co-Leaders can make roster changes.

| Button | Who it adds | Starts as |
|---|---|---|
| **Add Current Raid** | Everyone in your group who isn't on the roster | Active |
| **Add Target** | The player you've targeted | **Standby**, unless **Add as active** is ticked |
| The arrow next to Add Target (**Add Player**) | Someone you type in by their full **First Last** name | **Standby**, unless **Add as active** is ticked |

In the **Add Player** pop-up, the button reads **Add to Standby** or **Add**, depending on the **Add as active** box. Your choice there also applies to **Add Target**. Names from your raid, friends and recent whispers are suggested as you type.

**Example:** eight regulars are in your raid, so you click **Add Current Raid**. Bob can only make it now and then, so you type his name into **Add Player** and leave him on Standby.

![The Add Player pop-up on the Manage Team Roster tab](https://raw.githubusercontent.com/Vapok/CommunityDKPForever/main/Media/community-roster-add-player.png)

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

**Standby Opt In** (on the **Options** tab of **Looting Modes**, opened with `/dkp modes`) works in teams too. After each boss kill the standby list is **cleared**, which removes every Standby tag, and players have 2 minutes to whisper the raid leader `!standby`, or `!standby First Last` if they're on another character. If you use Standby to mean "not a regular", leave this option off.

## Membership states

Every row on the roster shows whether that player has joined the team. Everyone on the team sees the same states.

| Marker | Meaning |
|---|---|
| **On team** | The player has joined, so the team is on their side too |
| **Not joined yet** | The player is on the roster, but hasn't joined the team yet |
| **!bid only** | Not joined, and no addon seen on that character yet. They bid by chat |
| **Standby** tag | On the team's standby list |

Hover a row to see its state in words. A player who has joined stays **On team** when they log off or you `/reload`. Players who had already synced team data before you updated count as **On team** straight away.

## Inviting players to your team

The Leader and Co-Leaders can invite roster players who haven't joined yet. Right-click a row marked **Not joined yet** or **!bid only**, or select several rows and right-click, then choose **Invite to team**. The option doesn't appear on rows already marked **On team**.

To invite everyone who's still missing in one go, right-click a **Not joined yet** row and choose **Invite all not joined**. It skips **!bid only** players. Each click sends up to 40 invites, so click again if you have more.

The player gets a prompt with the team name and the officer who sent it. Accepting joins them to the team, and their roster and DKP data follow. Clicking **Not Now** changes nothing, and the row stays **Not joined yet**.

**Example:** two regulars keep losing the team code, so you add them with **Add Current Raid**. Right-click both rows, choose **Invite to team**, and they accept the prompt. Both rows turn to **On team**.

### When the invite can't be delivered

If the player is offline, doesn't answer, or doesn't run the addon, you'll see an **Invite not delivered** box.

- The team code is in a box you can select and copy, for example to paste into Discord.
- **Whisper invite** sends a short whisper to that player. It explains how to install or update CommunityDKP Forever from CurseForge, then whisper back, or join your raid and accept the Join prompt. The whisper doesn't contain the team code. Click it once per player. It's unavailable while they're offline.

Players on an older version of the addon won't see the invite prompt at all, so use **Whisper invite** or have them join your raid and accept the Join prompt.

**Known limitation:** a player who leaves a team still shows **On team**, because leaving happens on their side only. If someone has left, remove them from the roster to clear the marker.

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

Have the Leader or a Co-Leader be raid leader with the timer running. Only the raid leader's addon pays out timer and boss kill DKP. For automatic boss DKP, tick **Auto Award DKP** on the **Options** tab of the Looting Modes window.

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

In a raid, the bank is split among raid members on the roster. Outside a raid, a Community Team can still pay it out to its **active** players, plus Standby players if **Include Standby** is ticked. Details and an example are in [Looting Modes Explained](DKP-Modes-Explained).
