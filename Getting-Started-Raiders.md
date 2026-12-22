This page is for anyone who raids, whether you're a guild regular or a PUG. Mostly you need to know how to check your points and how to bid.

## Do I need the addon?

No. You can bid, check your DKP and ask for standby with chat commands. With the addon you also get the roster, the history and a bid window that pops up on its own. To install it, see [Installation and First Launch](Installation-and-First-Launch).

## Joining a guild's DKP

1. Be in the guild and install the addon.
2. Open `/dkp` and select the **Guild** tab.
3. An officer needs to add you to the DKP table. Once you're on it and the data reaches you, you'll see your points.

There's no code to enter. If your guild has several raid teams, use the **Team:** dropdown at the bottom of the window. If you're on only one team's roster, the addon picks it for you when you log in.

A red status dot in the bottom-left corner means your copy is out of date. Ask an officer to broadcast.

## Joining a Community Team

You can do this with or without a guild.

### With a Team Code

1. Open `/dkp` and click **Community Teams**.
2. Click **Join via Team Code**. If you're already on a team, click the team name in the bar and choose **Join via Team Code…**
3. Paste the whole code, including the `@` and the name after it, and click **Join**.
4. Wait for an officer to approve you. You can close the window while you wait.

If no officer answers, your request is kept for 7 days and retried when you log in. You can also join their raid.

![The Join via Team Code window with a team code pasted in](https://raw.githubusercontent.com/Vapok/CommunityDKPForever/main/Media/community-join-by-code.png)

### From a raid prompt

When you're in a raid with a team you're not on, you may be asked to join it. Choose **Join**, **Not Now** or **Never** for that leader. Prompts wait until you're out of combat. If you leave one unanswered, a dot on the minimap button shows something is waiting. Right-click the button to see it.

If you're already on the team but looking at something else, you may be offered **Switch** or **Stay**.

## Checking your DKP

With the addon, find yourself in the roster. Without it, whisper an officer:

| Type | You get |
|---|---|
| `!dkp` | Your DKP |
| `!dkp First Last` | That player's DKP (a Community Team can turn this off) |

## Bidding

### With the bid window

When an officer starts an auction, the bid window opens. If you untick **Auto Open Bid Window**, open it yourself with `/dkp bid`.

![The player bidding window](https://raw.githubusercontent.com/Vapok/CommunityDKPForever/main/Media/Player%20Bidding%20Window.png)

- Type an amount, or use **+1**, **+5**, **HALF** or **MAX**.
- Click **Submit Bid** to bid.
- Click **Cancel Bid** to take it back.
- Click **Pass** if you don't want the item.

In a Community Team, check that the window names the team you expect.

### With chat commands

Whisper the officer running the loot. The auction announcement tells you which other channels are accepted.

| Type | What it does |
|---|---|
| `!bid 50` | Bid 50 DKP |
| `!bid` | In fixed-price setups, say you want the item |
| `!bid cancel` | Take your bid back (not for rolls) |
| `!bid os 50` or `!bid 50 os` | Off Spec bid. A plain `!bid` counts as Main Spec |
| `!lc bis` (or `major`, `minor`, `os`, `pass`) | Loot Council pick, with an optional short note after it |

You'll normally get a whisper telling you whether your bid was accepted, and why if it wasn't. To pass, don't bid.

Community Teams don't take bids from Guild chat. Use whisper or raid chat.

If you're told you aren't listed in the DKP table, you're not on the roster yet. Ask an officer to add you, then bid again.

### Roll-based loot

1. Whisper `!dkp` to the officer to get your roll range.
2. When bidding opens, `/random` with that range, for example `/random 1-250`.

A roll can't be cancelled, and only your first roll counts. If you roll outside your range, you get a whisper with the right numbers. If you whisper `!bid` during a roll auction, the reply tells you to use `/random` with your range.

If you tie for the highest roll, your row turns gold in the bid window. The officer will tell you how the tie gets settled.

Roll auctions also run in Zero Sum. The highest roll wins, only the winner pays, and everyone else keeps their DKP.

Bidding is paused during boss fights. Wait until the fight is over.

## Non-DKP loot

Some raids run a Non-DKP looting mode instead of DKP bids. Your DKP is safe either way.

- **MS > OS +1:** Main Spec players roll `/roll 100`, and Off Spec players roll `/roll 99`. Main Spec always beats Off Spec. Among Main Spec rollers, the lowest +1 count wins, then the highest roll.
- **Loot Council:** a response window asks you to pick BiS, Major, Minor, Off Spec or Pass. Your equipped gear for that slot goes with your pick. The council votes, and the Master Looter awards the item. No DKP is spent. Without the addon, whisper `!lc` with your pick, such as `!lc bis`.

See [Looting Modes Explained](DKP-Modes-Explained) for the full rules.

## Going on standby

If the raid is full and you're waiting to swap in, standby can still earn you DKP, if your leaders have that turned on. Officers can put you on standby themselves. Some groups also ask you to opt in after a boss kill, and you have **2 minutes** to answer:

- **Guild:** type `!standby` in Guild chat, or whisper it to the raid leader. On an alt, type `!standby MainName` with your main's exact name.
- **Community Team:** whisper the raid leader `!standby`. If you're on a different character from the one on the roster, whisper `!standby First Last` with the rostered name.

You need to already be on the roster. The standby list is cleared at each of these boss kills, so answer every time you're asked.

## Raiding without the addon

1. Make sure an officer adds your full character name (**First Last**) to the roster.
2. Whisper `!dkp` to see your points.
3. When an item you want is up, whisper `!bid 50` (or just `!bid` for fixed prices), or `/random` in roll-based raids.
4. Whisper `!standby` when asked, if you're on the bench.

If you install the addon later, your name and points are already on the roster. For a Community Team, join with the Team Code or the raid prompt.
