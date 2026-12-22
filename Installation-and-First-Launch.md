## Installing

The easiest way is to install **CommunityDKP Forever** with the CurseForge app, from its [CurseForge page](https://www.curseforge.com/wow/addons/community-dkp-forever).

To install by hand:

1. Download the zip from [CurseForge](https://www.curseforge.com/wow/addons/community-dkp-forever) or the [GitHub releases page](https://github.com/Vapok/CommunityDKPForever/releases).
2. Extract it into your WoW Forever addons folder.
3. Check that you end up with this folder: `World of Warcraft/_forever_/Interface/AddOns/CommunityDKPForever`
4. Start the game, or restart it if it was already running.

If the addon doesn't show up, check for an extra folder layer, such as `CommunityDKPForever/CommunityDKPForever`.

It's a good idea for everyone in your group to update before a raid night.

## Opening the window

- Type `/dkp` (or `/commdkp`), or
- Left-click the **minimap button**. You can drag the button around the minimap.

Right after logging in you may see *"CommunityDKP Forever is still loading. Try again in a few seconds."* Give it a moment and try again.

## What you see the first time

### If you're in a guild

The window has the **Guild** and **Community Teams** tabs along the top. The **Guild** tab shows your guild's DKP table. It stays empty until an officer adds players, or until their data reaches you.

- Guild Masters: continue with [Getting Started: Guild Leaders](Getting-Started-Guild-Leaders).
- Everyone else: continue with [Getting Started: Raiders](Getting-Started-Raiders).

### If you're not in a guild

The **Guild** tab is locked (hovering it says *"Join a guild to use Guild Mode"*), and the window opens on **Community Teams**. If you aren't on a team yet, you get two choices:

- **Create a Raid Team** if you're the one organizing. See [Getting Started: Community Team Leaders](Getting-Started-Community-Team-Leaders).
- **Join via Team Code** if a raid leader sent you a code. See [Getting Started: Raiders](Getting-Started-Raiders).

If you join a guild later, the **Guild** tab unlocks without a reload.

![First launch on an unguilded character with the Guild tab locked and cards to create a raid team or join with a Team Code](https://raw.githubusercontent.com/Vapok/CommunityDKPForever/main/Media/unguilded-first-launch.png)

## Switching between Guild and Community Teams

Click the tabs at the top of the window. In Community Teams, a bar under the tabs shows which team you're looking at. Click the team name to switch teams, create a new one, or join one.

The dot in the same bar shows how current your copy of the team is:

| Status | Meaning |
|---|---|
| **Up to date** | Your copy matches what an officer reported recently. |
| **Syncing** | Team data is arriving now. |
| **Behind** | An officer has updates you don't, so balances may be wrong. |
| **Waiting for data** | You joined this team, and its roster and history haven't arrived yet. |
| **No officer heard** / **No teammates heard** | No team message has come in lately. This doesn't mean players are offline, and you're seeing your saved data. |

You can't switch modes or teams while an auction or raid timer is running. Finish it first.

## Layout basics

- The **Team Roster** is on the left, with a search box underneath.
- The **icons down the right side** change what the right-hand panel shows. Hover one to see its name.
- **Collapse** hides the right-hand panel. Click any side icon to bring it back.

Which icons you get depends on your role.

| Tab | What it's for |
|---|---|
| **Filters** | Filter the roster by class, who's in your group, who's online, and so on. |
| **Manage Team** | Community Teams only: Team Code, officers and team settings. |
| **Manage Team Roster** | Add and remove players. |
| **Adjust DKP** | Awards, adjustments, decay and the Raid Timer. |
| **Options** | Default values, window size and other settings. |
| **Loot History** | Who got which item and what it cost. |
| **DKP History** | Every award and adjustment. |
| **Pricing** | Item prices. |

![The main window with the Filters tab open](https://raw.githubusercontent.com/Vapok/CommunityDKPForever/main/Media/Roster%20Window.png)

## Window size and position

1. Open the **Options** tab.
2. Find **Main GUI Size** and adjust the scale.
3. Click **Save Settings**. If you use a UI replacement such as ElvUI, you may also need to `/reload`.

If a window ends up somewhere you can't reach, type `/dkp reset` to move the addon's windows back to the middle of the screen. The **Move Bid Timer** button on the **Options** tab lets you place the bid countdown bar.

You can also find CommunityDKP Forever in the game's **Options → AddOns** menu, or type `/dkp settings`.

> **Tip:** your DKP data is saved in your game's `WTF` folder (`World of Warcraft/_forever_/WTF`). Officers and team leaders should copy that folder somewhere safe now and then.
