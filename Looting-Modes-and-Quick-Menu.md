This page covers the minimap right-click menu, how to tell which settings are shared and which are just yours, and how officers save changes to **Looting Modes**.

## The minimap right-click menu

Left-click the minimap button to open or close the main window, and drag it to move it. **Right-click** it for one menu that gets you to the main places:

| Entry | What it does |
|---|---|
| **Open DKP Window** | Opens the main window |
| **General Options** | Opens the Options tab |
| **Looting Modes** | Opens the Looting Modes window (officers) |
| **Loot Drops** | Reopens the last boss's drops. Greyed out with "No loot drops yet" until something drops. See [Loot Drops Window](Loot-Drops-Window) |
| **Bid or Roll Window**, **Auction Window**, **Loot Response**, **Council Voting** | Brings back a bidding or council window you closed. The list depends on your looting mode. |
| **Zero Sum Bank** | Officers in Zero Sum mode. Opens the bank on its own, even when nothing is up for bid or the bank is at 0 |
| **Pending Invites** | Only appears when you have Community Team invites waiting. See [Getting Started: Raiders](Getting-Started-Raiders) |

> **[Screenshot Needed: `minimap-quick-menu`]** — *The minimap right-click menu with the main entries, the reopen entries for a closed bid window, and a pending invite dot on the button.*

## Options: shared or only you?

The **Options** tab starts with a short **Shared rules vs Only-you** note. In plain terms:

- A setting with a **Shared with Guild** or **Shared with Team** badge is a rule the whole group uses. Changing it as an officer changes it for everyone.
- A setting with no badge only affects your own screen, like window size or how loud the addon is.

The badge changes with the tab you're looking at. On the Guild tab you'll see **Shared with Guild**, and on a Community Team you'll see **Shared with Team**.

A few more things you'll notice:

- **Open Looting Modes** is a button in the **Actions** section, so you don't need the slash command.
- The Community Teams options (like your accent color) are hidden while you're on the Guild tab, because they don't apply there.

> **[Screenshot Needed: `options-shared-vs-only-you`]** — *The top of the Options tab: the Shared rules vs Only-you note, a Shared with Guild badge on one setting, and the Actions section with Open Looting Modes.*

## Looting Modes

**Looting Modes** is where officers choose the looting mode and its rules. There are six: four DKP modes and two Non-DKP modes (MS > OS +1 and Loot Council). It used to be called DKP Modes, and `/dkp modes` still opens it. [Looting Modes Explained](DKP-Modes-Explained) covers what each mode does.

Open it with the minimap menu, the **Open Looting Modes** button, `/dkp lootmodes` or `/dkp modes`.

### The header strip

The top of the window has a strip that shows the rules active right now, such as your looting mode and bid method. If you have changes you haven't saved, it shows a marker saying so. Click an item in the strip to jump to that setting.

> **[Screenshot Needed: `looting-modes-header-strip`]** — *The Looting Modes header strip with the current rules listed, once clean and once with the unsaved-changes marker.*

### Save and Discard

Officer edits don't go live as you type. They wait until you decide.

1. Change what you need. The header strip shows you have unsaved changes.
2. Click **Save** to keep them, and share them with your group where the setting is shared.
3. Or click **Discard** to throw the edits away and go back to what was saved.

**Example:** you're halfway through changing Zero Sum prices when the raid starts. Click **Discard** and nothing has gone out to your guild or team.

Guild officers who still need to push everything to a new officer by hand can use **Broadcast Settings**, covered in [Guild Mode Management](Guild-Mode-Management).
