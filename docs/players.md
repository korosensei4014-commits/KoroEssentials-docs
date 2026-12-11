# Player guide

[← Back to the wiki](README.md)

Which commands you can use depends on your server's permissions. Most feedback appears just above your hotbar
(the actionbar) instead of in chat.

## Contents

- [Homes](#homes)
- [Warps](#warps)
- [Teleport requests](#teleport-requests)
- [Money](#money)
- [Spawn](#spawn)
- [Back](#back)
- [Ping](#ping)
- [Seen](#seen)
- [Coordinates](#coordinates)
- [Selling](#selling)
- [Kits](#kits)
- [Private messages](#private-messages)
- [Reporting a player](#reporting-a-player)
- [Handy commands](#handy-commands)
- [Staff and VIP commands](#staff-and-vip-commands)

## Homes

Save places you want to come back to.

| Command | What it does |
| --- | --- |
| `/sethome <name>` | Save a home where you stand (just `/sethome` names it `home`). Using a name you already have moves that home here. |
| `/home <name>` | Teleport to that home |
| `/home` or `/homes` | Open your homes menu: click a home to teleport, or choose **Manage homes** to see a home's details, change its icon, rename or delete it |
| `/delhome <name>` | Delete a home |
| `/renamehome <old> <new>` | Rename a home |

Names are up to 16 letters, numbers, `_` or `-`. How many homes you can have depends on your rank.

If the server uses Ore UI (Bedrock-style menus) and you accepted its resource pack, `/homes` looks different: your
homes are grouped by dimension, A to Z, with their coordinates (5 per page, with Previous / Next when you have
more). Click a home to teleport;
**Edit** opens its page, where you can teleport, change its icon, rename it, move it to where you stand (**Move
here**) or delete it. Each home has one of 12 icons: Home, Farm, Mine, Diamond, Storage, Forest, Fishing, Library,
Workshop, Explore, Nether and The End.

Teleports may have a short countdown on the actionbar: stand still, and don't get hurt, until it finishes.

## Warps

`/warp` (or `/warps`) opens the server's warps: click one to teleport there. `/warp <name>` goes straight there.

With Ore UI (Bedrock-style menus, after accepting the server's resource pack) the warps are one A to Z list with
each warp's icon and description, 5 per page with Previous / Next when there are more.

## Teleport requests

| Command | What it does |
| --- | --- |
| `/tpa <player>` | Ask to teleport to a player. Just `/tpa` lets you pick from a list. |
| `/tpahere <player>` | Ask a player to teleport to you |
| `/tpaccept` / `/tpdeny` | Answer a request. On Java you can also click **[Accept]** or **[Deny]** in chat. |
| `/tpacancel` | Cancel the request you sent |
| `/tptoggle` | Stop (or allow again) requests from other players |
| `/tpablock <player>` | Quietly ignore one player's requests (they aren't told). `/tpaunblock <player>` or `/tpablocklist` to undo. |

With Ore UI (Bedrock-style menus, after accepting the server's resource pack) the player picker, your waiting
requests, each request (Deny / Accept, and Ignore below) and your ignored players open as Ore UI screens, with each
player's face. Ignore asks you to confirm first.

Requests expire after a minute. When you send a request, you'll see which dimension the other player is in.

## Money

| Command | What it does |
| --- | --- |
| `/balance` (or `/bal`, `/money`) | Show your balance. `/balance <player>` shows someone else's. |
| `/pay <player> <amount>` | Send money. You can type `1500`, `1,500.50` or `1.5k`. Big payments ask you to confirm first. |
| `/baltop` | See the richest players and your own rank. Click a player to see their profile. |
| `/payhistory` | See the money you sent and received. Click a payment for details, or to pay someone back. |
| `/paymute` | Stop (or bring back) the message when someone pays you |
| `/paytoggle` | Stop (or allow again) other players paying you |

Your server may have other currencies too, each with its own command (for example `/shards`, and `/shards top` for
its richest players).

With Ore UI (Bedrock-style menus, after accepting the server's resource pack) the balance top starts with your own
row (your balance and how far behind the next player you are), then the richest players, each with their place in
front of their head: gold, silver and bronze for the top three. The payment history shows your balance with the money in and out over the
last 7 days and a small bar for each day (green up for money in, red down for money out, today brightest), then your
payments grouped by day with the amount on the right.

## Spawn

`/spawn` takes you back to the server's spawn.

## Back

`/back` returns you to where you were before your last teleport (if your server gives you this command).

## Ping

`/ping` shows your connection latency in milliseconds.

## Seen

`/seen <player>` shows when that player was last online.

## Coordinates

`/coords` shows where you are, for example "You: 120, 64, -300 in the Overworld". On Java, click the line to copy the
numbers (to paste them into chat or a waypoint mod). Staff can use `/coords <player>`.

## Selling

| Command | What it does |
| --- | --- |
| `/sell` | Open the sell chest and put items in. When you close it, everything with a price is sold and the rest comes back. |
| `/sell hand` | Sell the stack in your hand |
| `/worth` | See what the item in your hand sells for |
| `/prices` | See what every item sells for (sort by name or price, or search by name) |
| `/sellhistory` | See your sales from the last 90 days; click one to see what you sold |

With Ore UI (Bedrock-style menus, after accepting the server's resource pack) the sell history shows your balance with
what you earned from selling in the last 7 days, a green bar for each day and your best day, then your sales grouped by
day with the amount on the right. Click a sale to see every item with its total and the price each.

Items with a price show "Worth: $…" when you hover them. Named, enchanted, damaged or custom items can't be sold.
A shulker box sells only if everything inside has a price; you get the empty box back.

Some items may pay in another currency (for example shards); the worth line and `/worth` show which. On many servers
prices drop when lots of players sell the same item ("▼ 12%" next to the price) and climb back over time, so selling
something rare pays more than selling what everyone farms.

## Kits

| Command | What it does |
| --- | --- |
| `/kit` or `/kits` | Open the kits menu: each kit shows Claim (ready to claim), the time left, Claimed or Locked |
| `/kit <name>` | Claim a kit straight away |

Click a kit to see its cooldown and price, then **Claim** it or **Preview items** to look at the exact items. With
the server's resource pack (Ore UI) the kits menu is a Bedrock-style list with a coloured tag after each kit's name. Some kits can only be claimed once, some cost money, and some need a rank.

## Private messages

| Command | What it does |
| --- | --- |
| `/msg <player> <message>` | Send a private message (also `/m`) |
| `/r <message>` | Reply to the last person you talked with |
| `/ignore <player>` | Stop (or start again) getting someone's private messages. `/ignore` lists who you ignore. |

## Reporting a player

`/report <player>` opens a short form: pick what they did and add a note if you like. If the server uses our chat,
you can also hover over someone's chat message and click it to report that message. You'll be told when the staff
have looked at your report. Please only report real problems: you can send one report a minute.

## AFK

`/afk` (or `/afk <reason>`) tells everyone you're away. Moving, looking around, chatting or using a command brings you
back. If you stand still long enough, you turn AFK on your own.

## Chat

If the server uses the chat module:

- Type `[item]` to show what you're holding, `[inv]` or `[ender]` to share your inventory (others click it to look;
  on Bedrock type the `/chatview` number shown), `[balance]`, `[pos]` or `[ping]`.
- Typing someone's name pings them. `/chatsettings` turns the ping sound or message off for you.
- `:heart:`, `:star:`, `:skull:` and more become symbols.
- `/clearchat self` clears your own chat.
- `/chatcolor` lets you pick a colour and bold, italic or underlined for your messages (locked ones come with ranks).
  With Ore UI it shows a small chat window with your message in your style, then a tile for every colour and gradient.
  The line at the top shows how your messages look right now.
- Swear words and ads are also checked on signs, in books, in anvil names and in item names, if the server's chat
  filter is on.

## Handy commands

Depending on your rank: `/trash` (throw items away), `/workbench`, `/enderchest`, `/hat` (wear the item in your hand),
`/near` (players close to you) and `/nick <name>` (`/nick off` to remove it).

If the server has a sidebar (the board on the right of the screen), `/sidebar` (or `/sb`) hides or shows it for you, and
it stays that way when you come back.

`/nametags` hides everyone's nametags from your screen (handy for screenshots) until you leave; type it again to bring
them back. `/nametags preview` shows your own nametag for a few seconds (press F5 to see it). If the server has chat bubbles on, what you
say in chat floats above your head for a few seconds.

## Staff and VIP commands

Servers often give these to staff or ranks. Each one works on yourself, or on another player if you add their name.

| Command | What it does |
| --- | --- |
| `/gmc`, `/gms`, `/gmsp`, `/gma` | Switch to creative, survival, spectator or adventure mode |
| `/heal` | Restore health, put out fire and remove harmful effects |
| `/feed` | Fill your hunger |
| `/fly` | Turn flight on or off (some worlds may not allow it) |
| `/god` | Turn damage immunity on or off (switched off when you leave) |
| `/sunrise`, `/day`, `/noon`, `/sunset`, `/night`, `/midnight` | Set the time in your world (add a world name for another one) |
| `/ptime <time\|reset>`, `/pweather <clear\|rain\|reset>` | Time or weather only you see (resets when you leave) |
| `/anvil`, `/grindstone`, `/loom`, `/stonecutter`, `/smithingtable`, `/cartographytable` | Open that workstation anywhere |
| `/condense` | Turn ingots, gems and the like into blocks (`/condense hand` for just the held item) |
| `/repair` | Repair the item in your hand (`/repair all` for everything) |
| `/itemname`, `/itemlore` | Rename the item in your hand or edit its lore (alone: open an editor) |
| `/rules` | Read the server rules |
| `/sellsettings` | Choose how you're told what you earned when selling (chat, actionbar, title, sound) |
| `/boostersettings` | Choose whether you see the booster boss bar, hear its sound and get its chat lines |
| `/booster` | See the running sell booster (a category, or one item from it, that sells for more for a while) |
| `/announcements toggle` | Hide or show the automatic announcements |
| `/jailtime` | How long you're in jail for (time only counts down while you're online) |

With Ore UI these settings pages (and `/chatsettings`) show a small game screen with a preview of what each switch does.
