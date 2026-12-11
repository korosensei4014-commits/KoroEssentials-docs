# Server owner guide

[← Back to the wiki](README.md)

## Contents

- [Installing](#installing)
- [Updating](#updating)
- [Modules](#modules)
- [Teleports](#teleports)
- [Homes](#homes)
- [Warps](#warps)
- [Spawn](#spawn)
- [Teleport requests](#teleport-requests)
- [Economy](#economy)
- [Selling](#selling)
- [Messages, tools and nicknames](#messages-tools-and-nicknames)
- [Join, leave and death messages](#join-leave-and-death-messages)
- [Vanish](#vanish)
- [Invsee and other ender chests](#invsee-and-other-ender-chests)
- [Jail](#jail)
- [Kits](#kits)
- [Holograms](#holograms)
- [Tab list](#tab-list)
- [Sidebar](#sidebar)
- [Nametags](#nametags)
- [Colour effects](#colour-effects)
- [Legacy colour codes](#legacy-colour-codes)
- [AFK](#afk)
- [Chat](#chat)
- [Moderation](#moderation)
- [Reports](#reports)
- [Moving from TAB](#moving-from-tab)
- [Commands](#commands)
- [Permissions](#permissions)
- [Config files](#config-files)
- [Messages](#messages)

## Installing

1. Download `KoroEssentials-<version>.jar` from Releases and put it in `plugins/`.
2. Restart the server. `plugins/KoroEssentials/` is created with `config.yml`, `messages.yml`, a `modules/` folder
   and `data/koroessentials.db`.

Requires Paper 26.1.2 to 26.3 or a Paper fork (not Spigot or Folia), Java 25.

Optional: with [Floodgate](https://geysermc.org/wiki/floodgate/) installed, Bedrock players can get native Bedrock
menus with icons. Without it, Bedrock players (through Geyser) see the normal dialogs.

Optional: with **KoroUI** 0.3.5 or newer installed, screens that have an Ore UI design (Bedrock-style menus: homes,
warps, teleport requests, kits, money and the sell history) use it for Java players who accepted KoroUI's resource pack. Everyone else, and Bedrock players, keep the normal
menus. `ore-ui: false` in `config.yml` turns it off (restart needed).

## Updating

Replace the jar and restart. New settings are added to your files automatically with their defaults; values you
changed are kept. Before the database is upgraded to a new format, a copy is saved in `data/backups/` (the newest 5
are kept).

## Modules

Each feature area is a module, switched on or off in `config.yml`:

```yaml
modules:
  gamemode: true
  utilities: true
  info: true
  homes: true
  warps: true
  spawn: true
  teleport: true
  economy: true
  sell: true
  messaging: true
  tools: true
  nick: true
  announcements: true
  vanish: true
  invsee: true
  jail: true
  kits: true
  holograms: true
  tab: false
  sidebar: false
  nametags: false
```

A switched-off module registers no commands or listeners and its saved data is kept. **Changing a switch needs a
restart**; `/ke reload` reloads everything else.

## Teleports

Every teleport command (homes, spawn, `/back`) shares the settings in `config.yml`:

```yaml
teleport:
  delay-seconds: 3        # countdown on the actionbar; 0 = instant
  cancel-on-move: true    # moving to another block cancels it
  cancel-on-damage: true
  cooldown-seconds: 0
```

Staff with `koroessentials.teleport.bypass.delay` teleport instantly; `koroessentials.teleport.bypass.cooldown` skips
the cooldown.

## Homes

Players save homes with `/sethome <name>` and open their homes menu with `/home` or `/homes`. Java players get a
dialog; Bedrock players get a native Bedrock menu with pictures on the buttons when Floodgate is installed (otherwise
the same dialog, through Geyser).

Home limits (in `modules/homes.yml`): everyone gets `limits.default`; a player with
`koroessentials.homes.group.<name>` gets the number set for that group under `limits.groups`; a player with
`koroessentials.homes.limit.<number>` gets that number. The highest wins, and `koroessentials.homes.unlimited` removes
the limit. Players who lose a permission keep their extra homes but can't add more until they're under the limit.

A home in a world that was deleted stays saved and shows as unavailable, so it comes back if the world does.

Each home has an icon, picked by the player with **Change icon** on the home's manage page. The choices are under
`icons.choices` in `modules/homes.yml`: each has a `name`, an `ore` icon for the Ore UI menus (one of `home`, `farm`,
`mine`, `diamond`, `storage`, `forest`, `fishing`, `library`, `workshop`, `explore`, `nether`, `end`), a `java`
texture (an item texture like `item/red_bed` or a block texture like `block/barrel_side`, shown inside the button on
Minecraft 1.21.9+), a `bedrock` picture (a Bedrock texture path or an `https://` address, shown beside the button with
Floodgate), an optional `permission` (players without it see the icon locked) and an optional `tag` (a short word on a
locked icon in the Ore UI picker, like `VIP`). Remove or add entries freely; removed defaults are not added back.
`show-java-icons: false` turns the Java pictures off. The default Bedrock pictures are the Ore UI icons, loaded from the
public KoroEssentials docs.

Since 0.5.9 there are 12 default icons (Home, Farm, Mine, Diamond, Storage, Forest, Fishing, Library, Workshop,
Explore, Nether, The End) instead of 17. If your `icons.choices` was still exactly the old default list, the update
replaces it with the new one once and saves a copy of the old file in `backups/`. A list you changed is left alone.
Homes keep the icon they had; an old icon (like `oak_door` or `iron_pickaxe`) shows as the nearest new one in Ore UI.

With Ore UI, the homes list groups homes by dimension (heading colours under `ore.colors` in `modules/homes.yml`),
A to Z, `ore.homes-per-page` (5) per page with a pager below when there are more, and a home's page has **Move here** (save the home where the player stands). The texts are under
`homes.ore` in `messages.yml`.

## Warps

Admins (`koroessentials.warps.admin`) create a warp with `/setwarp <name>` where they stand and edit it with
`/editwarp`: icon, description, location, and access. A warp open to everyone needs only
`koroessentials.warps.use`; a permission-only warp also needs `koroessentials.warps.use.<name>` (lower-case), and
players without it don't see it at all. Icon choices are in `modules/warps.yml`, in the same format as home icons.

With Ore UI, `/warps` and `/editwarp` open one A to Z list (`ore.warps-per-page`, 5, with a pager below); warp admins
see every warp with an Edit cell, and permission-only warps carry a yellow "Permission" tag (needs KoroUI 0.3.7; older
KoroUI shows the list without it). A warp's page has Teleport, Icon, Description, an "Open to everyone" switch, Move
here and Delete warp. Each icon choice has an `ore` badge (`warp`, `coin`, `sword`, `pickaxe`, `wheat`, `fish`,
`tree`, `book`, `map`, `bell`, `campfire`, `totem`, `beacon`, `nether`, `end`); the defaults already have one.
Dimension colours are under `ore.colors`, texts under `warps.ore` in `messages.yml`. Since 0.6.6 the icons have short
names matching their badges (Warp, Shop, Arena...); an unedited old list is renamed once at startup, after a backup.

## Spawn

`/setspawn` saves the server spawn where you stand; `/spawn` teleports there. `/spawn <player>`
(`koroessentials.spawn.others`, op, also from the console) sends an online player to the spawn of the world they're in
at once, with no countdown or cooldown; they're told who sent them and `/back` takes them back. With `per-world: true` in
`modules/spawn.yml`, `/setspawn` sets the spawn of the world you're in and `/spawn` goes to your current world's spawn
(or the server spawn). New players are sent to spawn on their first join once a spawn is set, and
`respawn-at-spawn-without-bed` sends players who die without a bed or anchor to spawn.

## Teleport requests

`/tpa <player>` asks to go to a player; `/tpahere <player>` asks them to come to you. Without a name, both open a
player picker. The receiver gets an actionbar message, a sound and a chat line with clickable Accept / Deny on Java;
Bedrock players can't click chat, so they type `/tpaccept` or `/tpdeny` (with several requests this opens a menu).
After accepting, the normal teleport countdown runs. `/tptoggle` blocks all incoming requests and is remembered
(players with `koroessentials.teleport.tptoggle.bypass`, which OPs don't get automatically, can still send).
`/tpablock <player>` silently ignores one player: their requests look sent but never arrive. A second request to the
same player while one is waiting is refused, and a player who wasn't accepted waits `deny-cooldown-seconds` before
asking that player again.

Settings in `modules/teleport.yml` under `tpa:`: expiry (60 s), cooldown, most requests waiting per player (5),
whether to show the other player's dimension, opening the menu for Bedrock players automatically, and the face
picture address for Bedrock (`bedrock-head-url`, empty for none).

With Ore UI the picker, the request inbox, the request page (Deny / Accept, and "Ignore <player>", the silent
`/tpablock`) and the ignored list (with the date each player was ignored) are Ore UI screens; player faces need
KoroUI 0.3.9. `ore.players-per-page` (5) and `ore.colors` are in `modules/teleport.yml`, texts under
`teleport.tpa.ore` in `messages.yml`. Java players still get the clickable chat buttons and no screen pops up.

## Economy

Balances are kept in memory and saved in the background, so `/balance`, Vault and placeholders never wait on the
database. Every player gets an account (with `starting-balance`) the first time they join.

- `/balance [player]`, `/pay <player> <amount>`, `/eco give|take|set|reset <player> <amount> [currency]`,
  `/eco hide|show <player>` (hide someone, e.g. staff, from the balance top). Amounts accept `1,500.25`, `1.5k`, `2m`.
- Payments of at least `pay.confirm-above` ask for confirmation in a dialog; `pay.cooldown-seconds` limits how often a
  player can pay.
- Shortened amounts (`$1.4k`) are always rounded down, so nobody sees more than they have. Switch them off with
  `format.abbreviate: false`.
- **Extra currencies**: add an entry under `currencies:` in `modules/economy.yml` (there's a commented `shards`
  example). Each gets `/<command>` to see the balance, `/<command> <player>`, and `/<command> pay` only with
  `transferable: true`. Admins use `/eco give Steve 50 shards`. Choose `decimals` once: changing it later changes
  everyone's balance.
- **Vault**: when Vault (or VaultUnlocked) is installed, other plugins use the main currency through it. With
  VaultUnlocked, plugins written for it can also use every extra currency. The economy
  registers before any plugin starts, so shops that look for an economy only once at startup always find it. If another
  economy plugin is installed too, `vault-priority` decides which one plugins get.
- **PlaceholderAPI**: `%koroessentials_balance%` (plain number), `%koroessentials_balance_formatted%` (`$1,400.50`),
  `%koroessentials_balance_short%` (`$1.4k`), `%koroessentials_balance_colored%` and `_short_colored` (with the
  currency's colour); add `_<currency>` for another currency, e.g.
  `%koroessentials_balance_formatted_shards%`. With `short-placeholders: true` you also get `%shards_balance%` and so on.
- **Colours**: each currency has a `color:` (a name like `green` or `light_purple`, or `#RRGGBB`) used for its amounts
  in messages and menus. Older configs keep green until you add it.
- **Paying you**: `/paymute` hides payment messages; `/paytoggle` blocks `/pay` to that player. Admin `/eco` and other
  plugins still work. A failed payment plays `pay.error-sound`.
- **Balance top and history menus**: `/baltop [currency]` (or `/<currency command> top`) and `/payhistory [player]`.
  Settings under `menus:` in `modules/economy.yml`: rows per page, how long the balance top is reused (60 s),
  faces and the date format.
- **Ore UI** (with KoroUI): the balance top (one per currency), profiles, the payment history, one payment and the
  pay confirm are Bedrock-style screens. The balance top starts with the player's own row (balance and how far behind
  the next player), then the richest players with their place in front of their head (gold / silver / bronze for the
  top three, grey after), `ore.top-per-page` (5) per page. The payment history shows the balance with the money in and out over the last 7 days (today
  and the 6 days before; one small database read when it opens) and groups payments by day, `ore.history-per-page` (6)
  per page. With KoroUI 0.4.9 the top card has no picture but a bar per day (green up = in, red down = out) and the
  day with the most money in, and the rows have no icons, just the amount on the right (same for the sell history);
  the weekday letters and wording are under `economy.ore.history` in messages.yml. Older KoroUI keeps the badges. Each currency can
  pick its badge with `ore:` (`money` gold coin, `gem` purple cut gem, `bag` money bag); by default the main currency
  gets the coin and every other currency the gem, whatever it's called. Place numbers in front of the rows need KoroUI 0.4.8
  (older versions show the place at the start of the amount line); faces in top cards and big `$` amounts need 0.4.7. Bedrock players and players without the pack keep the normal menus.
- **History**: payments and admin changes are kept for `history.retention-days` (90) and then deleted automatically.
  Deposits and withdrawals by other plugins are only recorded with `history.log-other-plugins: true`.

## Selling

`/sell` is a plain chest (`menu.rows`, 4 by default, 1 to 6): whatever has a price is sold when it closes (also when the player leaves or dies),
everything else is given back. Prices live in `modules/sell.yml` under
`prices:` (price of one item: a number in the main currency, or e.g. `"5 shards"`). Only listed items sell; named, enchanted, damaged and custom items
never do. The defaults (about 200 items) aim at $1,000–3,000 per hour of active play and a few hundred per hour from AFK
farms; crafted items are left out so crafting can never pay more than the ingredients. `/setworth <price>` while
holding an item changes its price and saves it to the file (`/setworth <price> <currency>` for another currency);
`/setworth remove` takes it out.

- **Other currencies**: a price can pay in any currency from economy.yml: `diamond: "5 shards"` in sell.yml, or
  `/setworth 5 shards` while holding the item (a plain number is the main currency). The sell chest pays each currency
  separately ("+$120 + 7 Shards") and the history shows each one. Rank bonuses and boosters raise every currency,
  except those listed in `unboosted-currencies: [shards]`.
- **Price list**: `/prices` (alias `/pricelist`, everyone) opens a chest of everything that sells, 45 per page, with a
  sort button (name, highest, lowest, biggest drop) and a search button (matches the item's id, so "iron" finds
  iron ingots, blocks and ores). Each player sees their own price (rank bonus, booster and dynamic
  price included) and the price of a full stack. Custom items show as a name tag with their id
  (`price-menu.custom-items`). Nothing runs while it's open and nothing can be taken out.
- **Dynamic prices** (off by default, `dynamic-pricing.enabled: true` to switch on): the more of an item the whole
  server sells, the lower its price, down to `minimum-percent` (40). Cheap items need many more sold than expensive
  ones (`base-items / √price`): with the defaults 1% comes off for about 1,400 wheat, 450 iron, 64 diamonds or 8
  netherite ingots. 10% of the drop comes back every hour (`recover-percent-per-hour`), so a price crashed in the
  evening is mostly back the next day. `groups:` make related items share one price (an iron block counts as 9 iron,
  raw iron and ores as iron), so crafting blocks can't dodge a lowered price. `per-item: {diamond: 100}` sets a fixed
  step for one item or group; `exclude: [diamond]` keeps an item's price fixed. The worth line, `/worth` and `/prices`
  show "▼ 12%" (`show-trend`). Custom items keep a fixed price unless `custom-items: true`.
  `/prices reset [item|all]` (`koroessentials.sell.prices`, op) puts lowered prices back. Prices are saved, so a
  restart doesn't reset them.
- **Custom items** (Nexo, Oraxen…): hold one and use `/setworth <price>`. KoroEssentials reads the plugin's item id
  (`custom-items.id-keys`, else a non-Minecraft item model) and saves the price under `custom-prices:` as e.g.
  `"nexo:ruby": 50`. `/setworth` shows the id it found. Custom items don't get the worth line.
- **Worth line missing?** Hold the item and use `/worth check`. It shows whether the worth line is running, whether
  you're skipped (creative mode, or Bedrock with `worth-lore.bedrock: false`), what a shulker sells for and what stops
  it, and the line the item would get.
- **Sell history**: `/sellhistory [player]` shows sales from the last `history.retention-days` (economy.yml) with
  the item list of each sale (sales made before 0.2.7 show only their total). Sales aren't listed in `/payhistory`.
  With Ore UI (KoroUI) it's a Bedrock-style screen: the balance with the last 7 days of sales (one small database read
  when it opens), sales grouped by day, `ore.history-per-page` (6) per page; a sale opens as a receipt, every item
  with its total and the price each, `ore.sale-items-per-page` (8) per page. Bedrock players and players without the
  pack keep the normal menus.
- **Rank bonuses**: `multipliers:` (e.g. `vip: 1.25`) with `koroessentials.sell.multiplier.<name>`; the highest wins.
  The permission has to be given (LuckPerms); being op doesn't count, so ops sell at normal prices.
- **Daily limit** (off by default): `daily-limit:` caps how many of each item a player sells per day at full price;
  past it they sell at `after-limit-multiplier` (0 = not at all). Counts reset at midnight and on restart.
- **Worth line**: priced items show "Worth: $…" for the whole stack. It's added only to what the player sees (the real
  item never changes), so stacking and other plugins are unaffected. Needs PacketEvents. Each kind of item and stack
  size is prepared once and reused, so busy inventories stay cheap. It includes the player's rank bonus
  (`worth-lore.rank-bonus`, re-checked every 5 minutes). `worth-lore.shulkers: true` also shows what a filled shulker
  sells for; that reads the box's contents each time it's shown, so it's off by default. Never shown in creative mode;
  off for Bedrock players by default (`worth-lore.bedrock`).
- **Safety**: the plugin never moves items while the chest is open. On close the sale counts the real contents, pays
  first, then removes what was paid for, and gives the rest back once (what doesn't fit drops at the player's feet).
  On server shutdown everything is given back unsold. Shulkers sell
  all-or-nothing, one level deep; a shulker or bundle inside makes the whole box unsellable.

## Messages, tools and nicknames

- `/msg`, `/reply` (`/r`), `/ignore` (at most `max-ignores`, 100) and `/socialspy` for staff. Ignored players see their
  message as sent, but it never arrives. You can't message players you can't see (vanished staff).
- `/workbench`, `/enderchest [player]` (another player's needs the invsee module, see below), `/trash`, `/hat`,
  `/near [radius]` (`near.max-radius`, raised by `koroessentials.tools.near.radius.<number>`).
- Workstations (`/anvil`, `/cartographytable`, `/grindstone`, `/loom`, `/stonecutter`, `/smithingtable`) open
  anywhere, like `/workbench`.
- `/condense` turns ingots, gems, nuggets, wheat and the like into blocks. It reads the game's own recipes and only uses
  those that also craft back (so never clay or snow), and only plain items (no names or enchantments).
- `/repair [hand|all] [player]`: free, with `repair.cooldown-seconds` in `tools.yml` (only when repairing your own). Items from custom item plugins (Nexo and
  others, `repair.custom-item-namespaces`) are skipped unless `repair.custom-items: true`.
- `/itemname <name>` renames the held item and `/itemname` alone opens a text box (leave it empty to remove the name).
  `/itemlore add <text>`, `set <line> <text>`, `remove <line>`, `clear`, or `/itemlore` alone for a multi-line editor.
  Colours, gradients and styles (MiniMessage or `&` codes) need `koroessentials.tools.itemedit.format`; others get
  plain text. Names and lore aren't italic unless asked for; lore lines without a colour are gray (`item-edit` in
  `tools.yml`, with the length and line limits). Aliases: `/itemrename`, `/rename`, `/lore`, `/ilore`.
- **Sell boosters** (`boosters:` in `modules/sell.yml`): now and then one category (crops, ores, mob drops, or your
  own) sells for more, with a random multiplier, duration and gap between boosters within your ranges. Everyone sees
  a boss bar countdown and hears the sound; prices, `/worth` and the worth line include it, and it stacks with rank
  bonuses. `/booster` shows the running one; admins (`koroessentials.sell.booster`) use
  `/booster start <category> <multiplier> <time> [item]`, `/booster replace` (same arguments) and `/booster stop`.
  `/booster start` refuses while a booster is running; `/booster replace` ends the running one (with its "ended"
  line) and starts the new one. Players can hide the boss bar, the start sound or the chat lines in
  `/boostersettings`. The default start sound is `block.beacon.power_select`.
  Each category can also set:
  - `pick: one-item`: the booster boosts one random item from the list instead of all of them (the boss bar and chat
    show the item, e.g. "×2.6 Wheat booster"). `/booster start crops 2 10m wheat` picks the item yourself, for any
    category.
  - `multiplier:` with its own `min`/`max`, used instead of the global `multiplier` (which stays the default for
    categories without one). Useful because one item at ×3 is about as strong as a whole category at ×1.5.
  - `color:` for its boss bar (pink, blue, red, green, yellow, purple, white), instead of the global `color`.
  - `names:` for item names, mainly custom items, which have no game name: `names: { "nexo:ruby": "<red>Ruby</red>" }`.
    Without one, vanilla items show their name in each player's game language and custom items show their id.

  How a one-item booster is named in messages is `sell.booster.item-label` in `messages.yml` (`<item>`, and
  `<category>` for the category name). Booster messages can use `<bar-color>…</bar-color>`, the text colour that
  matches the boss bar (blue bar: aqua, green: green, red: red, yellow: yellow, pink: light pink, purple: purple,
  white: white).
- **Sell feedback**: after selling, players get a chat line, an actionbar line (`+32.50K`) and the sell sound by
  default, and can turn each of chat, actionbar, title and sound on or off in `/sellsettings`. The sound is
  `sell.sold.sound` in `messages.yml`.
- `/rules` shows the lines under `info.rules` in `messages.yml`. KoroEssentials leaves `/rules` to plugins that
  register it the classic way; menu plugins such as DeluxeMenus register theirs differently, so to keep their menu set
  `commands.rules.enabled: false` in `modules/info.yml` (restart needed).
- `/nick <name|off> [player]`: shown as the display name (most chat plugins use it), as `%koroessentials_nickname%`
  (`_plain` without colours), and in the tab list with `set-tab-name: true`. Colours need `koroessentials.nick.color`;
  a nickname can't be another player's real name.
- **Giving way to other plugins**: with `yield-to-other-plugins: true` (default) in `messaging.yml`, `tools.yml`,
  `nick.yml` and `sell.yml`, a command another plugin already owns is left to it (a console line says so). This
  catches plugins that declare their commands the classic way; otherwise set `enabled: false` for that command.

## Join, leave and death messages

The `announcements` module replaces Minecraft's join, leave and death messages. The lines are in `messages.yml` under
`announcements` (an empty line `""` shows nothing), the switches in `modules/announcements.yml`.

- **Join and leave**: `→ AgentKoro` in green and `← AgentKoro` in red by default. `<player>` is the name, `<nick>` the
  display name (nickname).
- **Per rank**: add a format under `formats:` in `modules/announcements.yml` and give the rank the permission
  `koroessentials.announcements.format.<name>` in your permission plugin (e.g. LuckPerms:
  `/lp group vip permission set koroessentials.announcements.format.vip`). The first matching format from the top wins,
  so put the highest rank first. Being op alone doesn't count, so admins don't all get the VIP line.
- **First join**: a welcome line with `<count>`, the number of different players who have joined.
- **Silent**: players with `koroessentials.announcements.silent` (nobody by default) join and leave without a message.
  Ops don't get it, but a LuckPerms group with `*` does: set `koroessentials.announcements.silent` to `false` for such
  groups if they should still have join messages.
- **Automatic announcements** (`auto:` in `modules/announcements.yml`): every `interval-seconds` one message from the
  list, as chat, actionbar, title (with subtitle) or boss bar (shown for `seconds`, in `color`; with `drain: true`, the default, the bar empties as the time runs out). Shuffled so every
  message shows once before any repeats, skipped while nobody is online. `<player>` is the player's name and
  `%placeholders%` work with PlaceholderAPI. Players can hide them with `/announcements toggle`. The drain is updated
  every `drain-ticks` (2 by default, smooth).
  Admins (`koroessentials.announcements.admin`) can send one now with `/announcements show <id>` (everyone who didn't
  hide announcements; the timer's order isn't changed) or see it alone with `/announcements preview <id>`. `<id>` is
  the message's `id:`, its number in the list (1 = first) or `random`.
  For several lines, write `text:` as a list, one line per entry (YAML block text with `|` also works):
  ```yaml
  - type: chat
    text:
      - <gold>━━━━━━ Server News ━━━━━━</gold>
      - <gray>Vote daily with <aqua>/vote</aqua></gray>
      - <gray>Join our Discord: <aqua>/discord</aqua></gray>
  ```
  Chat shows every line. A title shows line 1 as the title and line 2 as the subtitle. Actionbar and boss bar can
  only show one line, so the lines are joined with spaces. Put quotes around a line that contains ` #` (YAML reads
  the rest as a comment) or starts with a symbol such as `&`, `*`, `!`, `%`, `@`, `{` or `[`.
- **Deaths**: one line per cause (player with or without a weapon, mob, fall, lava, fire, drowning, void, explosion,
  starving, freezing, lightning, cactus, suffocation, magic, wither), and `other` for everything else, which shows
  Minecraft's own message. Everyone sees them, like vanilla; the `showDeathMessages` game rule still turns them off.
- If another plugin (a chat plugin, for example) also sets these messages, switch the part you don't want here off.

## Vanish

`/vanish` (alias `/v`) hides you from players without `koroessentials.vanish.see`: in the world, the tab list, name
suggestions, `/msg`, `/tpa`, `/near`, `/seen`, placeholders and the server list. Vanish stays on after a relog or a
restart, and a purple boss bar reminds you. Other plugins (TAB, DiscordSRV and most others) recognise vanished players
through the usual `vanished` metadata.

While vanished, by default (each switchable in `modules/vanish.yml`):
- You take no damage, mobs ignore you and you don't push entities.
- You don't show on other players' locator bar.
- With PacketEvents installed, you stay out of the tab list even if another plugin (a login or tab plugin) tries to
  add you back.
- Sculk, the Warden, pressure plates and tripwires don't notice you; you don't cause mob spawns and aren't counted
  for sleeping.
- You don't pick up items (`/vanish pickup` turns pickups on until you leave).
- Death and advancement messages are hidden. Players who can't see you get your normal leave line when you vanish
  and your join line when you reappear; staff get a short notice instead.
- **Silent containers**: chests, barrels, shulker boxes and ender chests open with no sound or animation for others.
  With PacketEvents you can take and put items normally; without it a read-only copy opens. Sneak-click to open
  normally. Limits: a trapped chest still gives a redstone signal, and a barrel may look open to someone who loads
  that chunk while you're inside.

`/vanish list` (staff) shows who is vanished; `/vanish <player>` vanishes someone else.

## Invsee and other ender chests

`/invsee <player>` and `/enderchest <player>` (alias `/endersee`) open another player's inventory or ender chest.

- **Online players**: their inventory opens with hotbar, inventory, armor and offhand, kept in step with the real one
  every tick. If you and the player change the same slot at the same moment, the player's version wins, so nothing is
  duplicated or lost. Their ender chest opens directly (the real one). If they leave, your view closes.
- **Offline players** (needs `koroessentials.invsee.offline` / `koroessentials.tools.enderchest.offline`): their save
  file is read and shown as a copy. With edit permission your changes are written back when you close it; only the
  inventory or ender chest part of the file changes, and the previous file is kept as `<uuid>.dat_old`.
- **Safety**: if the player logs in while you're editing them, the login waits a moment while your view is closed and
  saved, so they always load the saved version. A save file from an older Minecraft version (the player hasn't joined
  since an update) opens view-only, and so does a second admin opening the same offline player.
- **Permissions**: `view` lets you look, `edit` lets you change items. Players with `exempt` can't be looked into
  while online (permission plugins don't answer for offline players, so offline access is for admins only).
- Per-world inventory plugins keep their own copies; offline views show the normal Minecraft save.
- With `yield-to-other-plugins: true` (default) in `modules/invsee.yml`, another plugin's `/invsee` (e.g. InvSee++)
  is left alone. `/invsee check` tests the save-file code and shows where save files are kept.

## Managing other players' homes

Admins with `koroessentials.homes.admin` can open anyone's homes, online or offline:
- `/homes <player>` opens their homes menu: teleport, rename, delete and change icons (any icon, whatever its
  permission). Their home limit isn't checked by admins.
- `/home <player>:<home>` teleports you to one of their homes; `/delhome <player>:<home>` deletes one.
- Offline players' homes are read from the database and kept for 10 minutes after you last use them. If the player
  joins meanwhile, their live homes are used from then on and your changes are already saved.

## Jail

- `/setjail <name> [radius]` creates a jail where you stand (radius from `default-radius` in `modules/jail.yml` if
  not given). `/deljail <name>` deletes it; `/jails` lists them (click one to go there).
- `/jail <player> <jail> [time] [reason]`: time like `30m`, `2h`, `1d`, `1h30m` or `permanent` (the default); reasons
  from `reasons:` in `modules/jail.yml` are suggested while typing (any other text works too). Works
  on offline players too: they're jailed when they next join. `/unjail <player>` releases them early.
- Jail time counts down **only while the player is online**, so logging off doesn't serve it. A red boss bar shows
  the time left and the reason, and empties as the time runs out; `/jailtime` shows it too.
- While jailed: they're put back in jail when they join or respawn, teleports out are cancelled, and once a second
  anyone further than the jail's radius is put back. They can chat, but can't use commands (except
  `allowed-commands`), break, place or use blocks, or hurt or be hurt.
- When released they go back to where they were jailed from (or where they logged in, if jailed while offline);
  spawn if that world is gone. The jail record is deleted.
- Staff with `koroessentials.jail.notify` (and the console) see jail and release notices.
- **Ore UI** (with KoroUI 0.4.9+, `ore-ui: true`): `/jails` is a Bedrock-style list for Java players: each jail's
  place and radius, and how many jailed players are online in it on the right. Click one to go there
  (`koroessentials.jail.set`).

## Kits

`/kit` (or `/kits`) opens a menu of kits with their status (Claim when it can be claimed, time left, Claimed, Locked); a dialog on Java, a
form with icons on Bedrock. Clicking a kit shows what's in it, its cooldown and price, with **Claim**, **Preview
items** (a read-only chest) and, for admins, **Edit kit**. `/kit <name>` claims straight away.

Kits live in `modules/kits.yml` (three examples: a one-time starter kit, a daily iron kit with a price, a weekly VIP
kit). Each kit can have:

- `cooldown` (`30m`, `12h`, `1d`, `7d`), or `one-time: true` for once ever
- `permission: true`: only players with `koroessentials.kit.<name>` can claim it
- `price`: `500` in the main currency, or `"50 shards"` in another one (needs the economy module)
- `auto-equip: true`: armour goes straight into empty armour slots
- `commands`: console commands run on claim (`<player>`, `<uuid>`)
- `sound`, `name`, `description`, `icon` (plus `java-icon` / `bedrock-icon` to override the pictures)
- `items`: hand-written lines, `<item> [amount] [enchantment:level ...] [potion type]`, for example
  `diamond_sword 1 sharpness:5 unbreaking:3`, `splash_potion 2 strong_healing` or `bread 32`
- `items-data`: exact copies of items (enchantments, names, lore, custom items), written by `/kit create` and
  `/kit setitems`; not meant to be edited by hand

Making and editing kits in game (`koroessentials.kits.admin`):

- `/kit create <name>` copies your whole inventory (with armour and off hand) into a new kit and opens the editor.
- `/kit edit <name>`: a dialog for the name, description, cooldown, price, icon, one-time, permission and
  auto-equip, plus **Set items from my inventory** and **Delete kit**. The description is the line shown under the
  kit's name (up to `description-max` letters, 80; colour tags don't count). `/kit setitems <name>` and `/kit delete <name>` do the same as commands.
- `/kit give <player> <kit>` gives a kit for free (no cooldown, no price). `/kit reset <player> [kit|all]` clears their
  cooldowns (all kits, or one), online or offline.
- **Icons:** a kit's `icon` is either an id from `icons.choices` in `kits.yml` (8 by default: Sword, Axe, Pickaxe,
  Shovel, Golden apple, Book, Nether star, Totem; each with Java and Bedrock pictures and an `ore` badge: `sword`,
  `axe`, `pickaxe`, `shovel`, `apple`, `book`, `star` or `totem`; add or remove entries freely) or any item, which gets
  a best-guess picture (and the nearest badge in Ore UI). If a picture shows as a purple and black square, use
  **Change icon** in the editor to pick a checked one. A `kits.yml` that still has exactly the 18 icons from before
  0.6.9 gets the new 8 once at startup, after a copy in `backups/`; kits keep their icon.
- **Ore UI** (with KoroUI): `/kits` is a Bedrock-style list (badge, name, description and a coloured tag: Claim,
  time left, Claimed or Locked; coloured tags need KoroUI 0.4.6), `ore.kits-per-page` (5) per page with Previous /
  Next. A kit's page shows its price and cooldown with **Preview items** and **Claim**; admins get **Edit kit**, a page
  with the icon picker, name, description, cooldown, price, the three switches, **Set items from inventory** and
  **Delete kit** (asks first). It replaces the edit dialog for players who see Ore UI.
- **Importing:** `/kit import playerkits2` reads `plugins/PlayerKits2/kits/`, and `/kit import essentials` reads
  `plugins/Essentials/kits.yml` (or the `kits:` part of its `config.yml`). Kits with a name that's already taken are
  skipped, `kits.yml` is backed up first, and anything that couldn't be carried over (extra requirements, some item
  data, actions other than console commands) is listed in chat and the console. EssentialsX kits keep needing a
  permission: give `koroessentials.kit.<name>` where you gave `essentials.kits.<name>`.

Other settings in `modules/kits.yml`: `full-inventory` (`refuse`, the default, gives nothing when the kit doesn't fit;
`drop` drops the rest at the player's feet), `first-join-kit` (given free to new players; `""` for none),
`show-locked` (show kits a player can't claim, marked Locked), `preview` and `new-kit-cooldown`. After editing the file
by hand, run `/ke reload`.

Claims are saved in the database (one row per player per kit, updated in place). Admins see and can claim every kit;
`koroessentials.kits.bypass.cooldown` and `koroessentials.kits.bypass.price` skip the cooldown or the price.

## Holograms

Floating text, items and blocks. **Off by default**: set `holograms: true` under `modules:` in `config.yml` and
restart. Needs PacketEvents; holograms are client-side displays, so nothing is added to the world and nothing can be
broken or pushed.

- Holograms are on by default (`holograms: true` in `config.yml`) and need PacketEvents to show. With
  `yield-to-other-plugins: true` in `holograms.yml`, `/holo`, `/hologram` and `/holograms` are left to another
  hologram plugin that uses them (FancyHolograms, DecentHolograms...); `/koroholo` always works and does the same.
- `/holo create <name> [text|item|block]` makes one just above you (an item or block hologram uses the item in your
  hand) and opens the editor.
- `/holo edit <name>` opens the editor, a menu of parts that each open a small dialog and save on their own:
  - **Text** (or **Item** / **Block**): the text (several lines, MiniMessage) and seconds per page, or the item or block.
  - **Look:** how it faces you, size, text alignment, background (`default`, `none`, `#RRGGBB` or `#RRGGBBAA`), text
    shadow, visible through walls, brightness.
  - **Position:** yaw and pitch, plus **Center on block** and **Move here**.
  - **Clicks:** the click actions, with examples. Each part's title shows the part first, e.g. "Text · welcome".
  - On Bedrock, where text boxes have only one line, the Text and Clicks parts show one box per line plus three empty
    ones: fill an empty box to add a line, empty a box to remove its line (a box with only a space is an empty line).
    Saving brings back three new empty boxes. `/itemlore` works the same way.
  - **Visibility:** view distance, an optional permission and placeholder refresh.
  - **Rename** and **Delete** are on the menu too.
- The hologram menus show icons (inside the button on Java, beside it on Bedrock); change them with `java-icons` and
  `bedrock-icons` in `holograms.yml`, or set `show-java-icons: false`.
- `/holo list` and `/holo near [radius]` open a menu of holograms (teleport, edit, move, delete);
  `/holo movehere`, `/holo copy <name> <new>`, `/holo tp`, `/holo delete` do the same as commands.
- **Ore UI** (with KoroUI 0.4.9+, `ore-ui: true`): for Java players the list is a Bedrock-style screen (type, place,
  clicks and placeholders, the distance on the right; nearest first, then other worlds; `menu.ore-per-page`, 6). A
  hologram's page shows where it is, who sees it and a preview of its text (in colour with KoroUI 0.5.0+), then Edit,
  Teleport there, Move here and Delete (which asks first). Edit opens a menu of the same parts; each part and Rename
  still open their small dialog.
- `/holo center <name>` moves it to the middle of its block. `/holo rotate <name> <yaw> [pitch]` turns it (only visible
  when Facing isn't "Always faces you"). `/holo brightness <name> <0-15|default>` lights it up in dark places.
  `/holo rename <name> <new>` changes its id. All four are in the editor too (Position, Look and Rename).
- **Pages:** in the editor's Text box, a line with only `---` starts the next page; pages turn every "Seconds per page"
  (in the file: `pages:` and `page-seconds:`).
- **Click actions:** one per line in the editor's Clicks part (`click:` in the file): `player: spawn` (the player runs it),
  `console: give <player> diamond 1`, `message: <green>Hello`, `sound: entity.experience_orb.pickup`. A click (left or
  right) runs them once; players must be near the hologram. The click box of a text hologram is at most
  `click-box-max-width` wide (1.5 blocks by default, in `holograms.yml`): click boxes are square from above, so a wider
  one would also reach far in front of and behind the text. Longer lines are clickable in their middle.
- **Importing:** `/holo import fancyholograms` (its `data/holograms` JSON files or the older `holograms.yml`) and
  `/holo import decentholograms` (`holograms/*.yml`, with pages and page actions). Names already taken are skipped,
  `holograms.yml` is backed up first, and anything left out (traits, heads and entity lines, shown-to-chosen-players)
  is listed.
- Text can use `<player>` and, with PlaceholderAPI, `%placeholders%`. Those holograms refresh every `update-ticks`
  (20 = once a second), only for players who can see them, and only send something when the text changed for them.
- Holograms are saved in `modules/holograms.yml`. You can edit it by hand: run `/holo reload` afterwards (and before
  changing holograms in game, or the game's change saves over yours). A broken entry only skips that hologram, with a
  console line saying why.

Permission: `koroessentials.holograms.admin` (op). Bedrock players may see text holograms only partly, and item and
block holograms may not show at all; don't put anything important only in a hologram.

## Tab list

Off by default: set `tab: true` under `modules:` in `config.yml` and restart. Everything lives in `modules/tab.yml`;
the default file is enough for most servers (change the server name, the address and your group names).
`names:` gives a group (LuckPerms primary group) its own name format; `afk-at-bottom: true` sorts AFK players last.

- **Header and footer:** lines of MiniMessage above and below the player list. Values: `<player>` (with their
  nickname), `<name>`, `<online>` (players they can see), `<max>`, `<tps>`, `<mspt>`, `<ping>`, `<world>`,
  `<balance>`, `<afk>`. TAB's names work too, without PlaceholderAPI: `%online%`, `%maxplayers%`, `%ping%`, `%tps%`, `%mspt%`,
  `%world%`, `%player%`, `%displayname%`. Any other `%placeholder%` needs PlaceholderAPI and its expansion (for example
  `/papi ecloud download Server`). They update every `refresh-seconds` (2).
- **Performance:** players are spread across ticks (at 100 players and a 2 s refresh, about 3 per tick), lines with
  nothing that changes are built once, and the text is built on the tab list's own thread. The main thread only reads
  the values, runs PlaceholderAPI and sends what changed. `placeholders-async: true` runs PlaceholderAPI on that thread
  too; use it only if every placeholder you use is safe off the main thread.
- **Names:** `name: "<prefix><player><suffix>"`. The prefix and suffix come from your permissions plugin (LuckPerms)
  through Vault; LuckPerms prefixes with `&` codes or MiniMessage both work.
- **Order:** list your groups top to bottom under `groups:`. Players are sorted by their primary group (through Vault),
  then A to Z; groups that aren't listed go last. Without Vault everyone is sorted A to Z.
- **Views:** a different header or footer for some players. The first view a player matches is used; a view can set
  only the header or only the footer (the other stays global). Conditions: `worlds:` and `permission:` (each one name
  or a list) and `sneaking: true`; `match: all` (default) needs every kind, `match: any` needs one.
  `hide-players: true` empties the player list for players in that view (only the header and footer show; nobody is
  hidden in the world, and vanished players stay hidden when the list comes back). A sneak view switches the moment
  Shift is pressed or released.

  ```yaml
  views:
    staff:
      permission: koroessentials.tab.staff
      footer:
        - "<red>Staff · TPS <tps>"
    hub:
      worlds: [hub, lobby]
      header:
        - "<aqua>Welcome to the Hub"
    # put sneak first if it should win over the views above
    sneak:
      sneaking: true
      hide-players: true
      header:
        - "<gold><bold>Your stats</bold></gold>"
        - "<gray>Balance: <white><balance></white>"
      footer:
        - "<gray>Let go of sneak to go back</gray>"
  ```
- **Animations:** frames that take turns, used anywhere with `<animation:name>`. `interval` is seconds per frame (0.5
  or more). While an animation is shown, the tab list updates at its speed, but only the lines with an animation are
  rebuilt.

  ```yaml
  animations:
    rainbow:
      interval: 0.5
      frames:
        - "<red>My Server"
        - "<gold>My Server"
  header:
    - "<animation:rainbow>"
  ```
- `/tablist check` (`koroessentials.tab.admin`) shows what's loaded. Changes to `tab.yml` apply with `/ke reload`.
- Bedrock players see names, prefixes and order; Bedrock doesn't show a tab list header or footer.
- If TAB or CMI is installed, the tab module stays off and says so in the console; set `ignore-other-plugins: true` to
  run it anyway (both would change the tab list).
- Bedrock players can't sneak with their player list open, so sneak views are Java only.

## Sidebar

Off by default: set `sidebar: true` under `modules:` in `config.yml` and restart. Needs PacketEvents. Settings in
`modules/sidebar.yml`.

- **Title and lines:** up to 15 lines of MiniMessage, with the same values as the tab list (`<balance>`, `<prefix>`,
  `%online%`, PlaceholderAPI...). Updated every `refresh-seconds` (2); only lines that changed are sent.
- **Boards:** a different sidebar by world, permission or sneaking (`worlds:`, `permission:`, `sneaking: true`,
  `match: all|any`), first match wins. A board can change only the title or only the lines; `lines: []` shows no
  sidebar to those players.
- **Animations:** `<animation:name>`, from `sidebar.yml` or `tab.yml` (the sidebar's own win on the same name).
- **Players:** `/sidebar` or `/sb` (or `/sidebar toggle`; `koroessentials.sidebar.toggle`, everyone) shows or hides their own sidebar, and it's
  remembered. With `hidden-by-default: true`, nobody sees it until they turn it on.
- `/sidebar check` (`koroessentials.sidebar.admin`) shows what's loaded. Changes apply with `/ke reload`.
- The sidebar exists only on each player's screen (packets); the server's real scoreboard, teams and other plugins'
  boards are untouched. It's built the same light way as the tab list (players spread across ticks, text built on its
  own thread). A vanilla `/scoreboard objectives setdisplay sidebar` would cover ours.
- Bedrock players see it too, though Bedrock may show numbers on the right.

## Nametags

Off by default: set `nametags: true` under `modules:` in `config.yml` and restart. Needs PacketEvents. Settings in
`modules/nametags.yml`.

- **Modes:** `display` (default) puts floating text above each player: several lines, background, shadow, height, and
  animations. `simple` keeps the vanilla tag with the prefix and suffix from your permissions plugin (LuckPerms through
  Vault); the name takes the prefix's last colour (`&c[Owner] ` makes a red name). Bedrock players always see the
  simple tag.
- **Lines:** the same values as the tab list (`<prefix>`, `<player>`, `<balance>`, `%online%`, PlaceholderAPI...).
  `formats:` give ranks their own lines: a player gets a format through `koroessentials.nametag.<name>` (set for them
  or their group; op alone doesn't count) or a LuckPerms primary group with that name; the highest `priority` wins.
- **Like vanilla:** sneaking dims the tag and walls hide it; vanished (for players who can't see them), invisible,
  spectating and dead players have none.
- **Busy places:** tags further than `view-distance` aren't shown, and each player sees at most `max-shown` tags,
  nearest first. With `look-distance` (0 = off), tags further than that only show while you look towards that player
  (within `look-angle`, 60°).
- **Size:** `scale` (1.0; 0.25 to 3) for everyone, or `scale:` in a format for that rank. The tag grows upwards; raise
  `height` a little for big tags. Floating tags only. Players made bigger or smaller (the scale attribute) get a tag
  that grows or shrinks with them, and a custom hat (ItemsAdder, Nexo: a helmet with its own model) lifts the tag by
  `hat-offset` (0.3).
- **Pages:** instead of `lines:`, a format (or the default) can have `pages:` that take turns, each with `seconds` and
  optional conditions like tab list views (`worlds`, `permission`, `sneaking`, `match`); pages whose conditions fail
  are skipped.

  ```yaml
  formats:
    mvp:
      priority: 20
      pages:
        - seconds: 5
          lines: ["<aqua>[MVP]</aqua> <player>"]
        - seconds: 3
          worlds: [arena]
          lines: ["<red>Kills: %statistic_player_kills%"]
  ```
- **Chat bubbles** (`chat-bubbles: enabled: true`, off by default): the last chat message floats above the speaker for
  `seconds` (5), cut at `max-length` (60), styled by `format` (`<message>`, `<player>`). Shown to Java players near
  enough to see the speaker; a new message replaces the old bubble. A shadow-muted player sees their own bubble (so the
  mute stays hidden); nobody else does.
- **One player:** `/nametags set <player> lines <line 1\nline 2>` (`\n` starts a new line) and
  `/nametags set <player> scale <size>` give one player their own tag, above any format; `/nametags reset <player>`
  removes it, `/nametags view <player>` shows where their tag comes from. Works for offline players too (applies when
  they join). `koroessentials.nametags.admin`.
- **Players:** `/nametags` hides every nametag from their own view until they leave (for screenshots); `/nametags preview`
  shows their own tag in third person for `preview-seconds` (5); they can't be pushed while it shows. `koroessentials.nametags.toggle`, everyone.
- In `simple` mode (and for Bedrock viewers) a format can set its own `prefix:` and `suffix:` instead of the
  permission plugin's.
- `hide-all: true` removes everyone's tag; `collision: false` stops players pushing each other.
- `/nametags check` (`koroessentials.nametags.admin`) shows what's loaded. Changes apply with `/ke reload`.
- Tags exist only on each player's screen (packets): the server's real teams are untouched. If another plugin puts a
  player in its own team (minigames, glowing colours), that plugin wins: the player has no tag from us for those
  viewers until it lets go. If the TAB plugin also does nametags, switch one of them off.

## Colour effects

Moving colours for the tab list, sidebar, nametags and holograms, in any line:

- `<wave>text</wave>`: a rainbow flowing along the text (one loop every 3 s); `<wave:#ff5dd6:#ff9cbf>text</wave>` uses
  your colours.
- `<pulse:#00ff00>text</pulse>`: the colour fades brighter and dimmer every 1.5 s.
- `<glitch>text</glitch>`: about a third of the letters flicker to random colours; `<glitch:#ff00ff:#00ffff>` picks
  the colours.
- Strobe (hard switching between colours) is an animation with two frames:

  ```yaml
  animations:
    strobe:
      interval: 0.5
      frames:
        - "<red>EVENT"
        - "<white>EVENT"
  ```

`effects-speed` in `config.yml`: `normal` (about 7 updates a second) or `slow` (about 2.5; lighter on the network).
At `normal`, a line with an effect is rebuilt about every 0.15 s while someone sees it (the rest of the text still updates every
`refresh-seconds`), and holograms with an effect update every 2 ticks instead of 10. Effects cost the most of anything
in these modules, `<glitch>` above all: keep them short, like a rank tag or a title, not every line.

## Legacy colour codes

Every message and line (messages.yml, tab list, sidebar, nametags, holograms, kits, announcements) reads the old codes
too, mixed with MiniMessage if you like: `&0`-`&f` colours, `&l` bold, `&o` italic, `&n` underline, `&m` strikethrough,
`&k` scrambled, `&r` reset, `&#FF8800` and `&x&F&F&8&8&0&0` hex colours, and `§` instead of `&`. As in the old
plugins, a colour code ends bold/italic. Only `&` followed by a real code changes, so "Tom & Jerry" stays as written,
but "Q&A" turns into Q in green: write `Q<white>&</white>A` or `Q and A` there.

## AFK

On by default (`afk: true` in `config.yml`), settings in `modules/afk.yml`.

- `/afk [reason]` (`koroessentials.afk`, everyone) marks you AFK; doing anything brings you back.
- After `auto-afk-minutes` (5) without moving, looking around, chatting, typing a command or clicking, players turn
  AFK on their own. They come back within about a second of moving or looking around.
- `announce: true` tells everyone who can see the player (vanished players stay silent). Texts are under `afk:` in
  messages.yml.
- `kick-minutes` (0 = off) kicks after that long AFK; `koroessentials.afk.kick-exempt` (op) is never kicked.
- `ignore-sleep: true`: AFK players don't stop the others from sleeping through the night.
- `<afk>` in the tab list, sidebar and nametags shows `tag` (`<gray>[AFK]</gray> `) while a player is AFK;
  `afk-at-bottom: true` in tab.yml moves AFK players to the bottom of the list. For other plugins:
  `%koroessentials_afk%` (yes/no) and `%koroessentials_afk_reason%`.
- Cost: no move listener. Everyone is checked every 5 seconds, AFK players every second.

## Chat

Off by default: `chat: true` in `config.yml`, then restart. Settings in `modules/chat.yml`. If another chat plugin is
installed (LPC, ChatControl, VentureChat, CarbonChat, ZelChat, EssentialsChat...) the module does nothing, unless
`ignore-other-plugins: true`.

- **Format**: `format: "<prefix><player> <dark_gray>→</dark_gray> <white><message>"`. `<prefix>`/`<suffix>` come from
  LuckPerms (through Vault), `<player>` is the nickname, `<name>` the account name, `<world>`. `formats:` gives ranks
  their own line: a format named `admin` is used for players with `koroessentials.chat.format.admin` or the LuckPerms
  group `admin`; the highest `priority` wins. Hovering a name shows a card (rank, balance, ping, AFK; `chat.card` in
  messages.yml), clicking it suggests `/msg`.
- **Colours** in messages need permissions: `koroessentials.chat.color` (& codes and colour tags), `.format` (bold,
  italic...), `.hex` (`&#FF8800`), `.gradient` (gradients, rainbow). All op by default. Click, hover and other tags
  are never allowed; a player typing them sees them as plain text.
- **Tags** (`koroessentials.chat.tags`, everyone; each can be switched off under `tags:`): `[item]` shows the item in
  hand (hover to see it; a shulker box gets "[open]"), `[inv]` and `[ender]` a clickable copy of the inventory or
  ender chest, `[balance]`, `[pos]` (with the dimension) and `[ping]`. Copies are taken when the message is sent and
  kept `snapshots.minutes` (5), at most `snapshots.max` (50); `/chatview <id>` opens them read-only. Bedrock players
  can't click chat, so they see "(type /chatview 12)" after the line.
- **Mentions** (`koroessentials.chat.mention`): typing a player's name (or `@name`) highlights it and pings them with a
  sound and an action bar line. Only whole words, only players you can see (never vanished staff), names shorter than
  `min-length` (3) need `@`, one ping sound per sender every `cooldown-seconds` (3). Players turn the sound or the line
  off with `/chatsettings`.
- **Links**: `https://...` and `site.com/...` become clickable for `koroessentials.chat.links` (op); links to
  `allowed-domains` (and their subdomains) are clickable for everyone. Minecraft asks before opening a link.
- **Emojis** (`koroessentials.chat.emoji`): `:heart:` → ❤ and about 20 more under `emojis:`; add your own.
- **Staff chat**: `/staffchat` (`/sc`, `koroessentials.chat.staff`) switches staff chat mode on; everything you type
  goes to staff only until you run it again (forgotten when you log out).
- **/clearchat** (`/cc`): `koroessentials.chat.clear` clears everyone's chat (`koroessentials.chat.clear.bypass` keeps
  theirs) or one player's (`/clearchat <player>`); `/clearchat self` (`koroessentials.chat.clear.self`, everyone).
- **Chat colours**: `/chatcolor` (alias `/chatcolour`, everyone) opens a menu of the styles under
  `chat-colors.styles` (solid colours, gradients, rainbow; add your own with MiniMessage or & codes). Each style needs
  `koroessentials.chatcolor.<id>` (op only until you give it out, e.g. to ranks); locked styles show with a lock
  (`show-locked: false` hides them). Java shows the buttons in `columns` (2) columns with a preview line at the top. `/chatcolor <style|reset>` picks directly; `/chatcolor <player> <style|reset>`
  (`koroessentials.chatcolor.others`, op) sets someone else's, online or offline. The colour goes on the message text
  only: tags, mentions and links keep their colours, the text after a tag keeps the chat colour, a gradient flows
  across the whole message, and a player's own & codes win from where they type them. Public chat only (not staff
  chat or /msg). Bedrock menu buttons show a gradient's name in its first colour. `chat-colors.enabled: false` turns
  it off (e.g. with another chat colour plugin; ours also steps aside when another plugin owns `/chatcolor`).
- **Styles**: the `/chatcolor` menu also has Bold, Italic and Underlined toggles (`koroessentials.chatcolor.bold`,
  `.italic`, `.underlined`, op by default), on their own or with a colour. Chat bubbles (nametags module) use the
  player's chat colour and style too.
- **Ore UI chat colours** (KoroUI 0.5.0, `ore-ui: true`): Java players get a screen with a small chat window showing
  their line in their style between two sample lines (`chat.color.ore.*` in messages.yml), then a swatch tile for every
  style, plain colours under "Colours" and gradients and rainbows under "Gradients". Tiles are drawn from the colours
  in chat.yml, so your own styles (any hex colour, gradients with any number of colours) get tiles with no pictures
  or pack rebuild; long names are cut on the tile but shown whole under the chat window. Then the Bold / Italic /
  Underlined switches and Reset. Bedrock players and older KoroUI keep the menu above.
- **/ignore** also hides that player's public chat.
- **Anti-spam** (`anti-spam:`): a pause between messages (`cooldown-ms`), the same message twice blocked, mostly
  CAPITALS turned into lower case. `koroessentials.chat.spam.bypass` (op) skips it.
- Cost: one chat listener on Paper's chat thread; each line is built once for everyone. The main thread is only used
  for a quick copy when a message has `[item]`, `[inv]`, `[ender]` or `[pos]`. No repeating task.

## Moderation

On by default (`moderation: true` in `config.yml`), settings in `modules/moderation.yml`. It's its own module, so mutes
and the filter work next to any chat plugin.

- **Mutes**: `/mute <player> [time] [reason]` (`10m`, `2h`, `1d`, `1h30m`; no time = permanent) and `/unmute`
  (`koroessentials.mute`). Saved in the database, so they last through relogs and restarts; the time also runs while
  the player is offline; offline players can be muted. `koroessentials.mute.exempt` (op) can't be muted, except from the
  console. Staff with `koroessentials.mute.notify` are told. A muted player can't chat, `/msg` or `/reply`, or use
  `mute.blocked-commands` (`me`, `say`, `tell`, `mail`...).
- **Shadow mutes**: `/shadowmute <player> [time] [reason]` (`koroessentials.shadowmute`). Their chat looks normal to
  them, but nobody else gets it; `/msg` looks sent but never arrives. They're never told. Staff with
  `koroessentials.shadowmute.see` see their messages greyed out with `[SM]`.
- **`/mutes`** (`koroessentials.mutes`) lists active mutes; `/mutes <player>` shows their last 10 mutes (who, why, how
  long, and how each ended). For players both are menus (a dialog on Java, a form on Bedrock): click a muted player for
  the details and an Unmute button (needs `koroessentials.mute` or `.shadowmute`); the console gets text. Past mutes
  are kept `history-days` (90), then deleted automatically.
- **Ore UI** (with KoroUI 0.4.9+, `ore-ui: true`): `/mutes` is a Bedrock-style list for Java staff (face, who muted
  them and why, the time left on the right, a "Shadow" tag for shadow mutes; `ore.per-page`, 6, with a pager). A mute's
  page has Unmute and History; the history shows each past mute's length, who, why and how it ended.
- **`/chatmute`** (`/lockchat`, `koroessentials.chatmute`) locks chat for everyone except
  `koroessentials.chatmute.bypass`; run it again to unlock. It isn't remembered after a restart.
- **Chat filter** (also for `/msg`, `private-messages`; `koroessentials.filter.bypass`, op, skips it):
  - **Swear words** (`action: censor`, or `block`/`none`): starred out as `****`. The tricks are caught: leetspeak
    (`sh1t`), stretched words (`fuuuck`), separators (`f.u.c.k`, `f u c k`), accents and look-alike letters. Word lists
    for 29 languages are bundled from the
    [List of Dirty, Naughty, Obscene and Otherwise Bad Words](https://github.com/LDNOOBW/List-of-Dirty-Naughty-Obscene-and-Otherwise-Bad-Words)
    (CC BY 4.0); `languages: [en]` by default, since a swear word in one language can be a normal word in another.
    `words:` adds your own, `inside-words:` is the short list also caught inside longer words, and `whitelist:` is
    never flagged ("assassin", "class", "Scunthorpe", "suck", "escort"...). Words split by a space (`fuc k`, `fu cking`)
    are joined back, but only count when the result is exactly an `inside-words` word (or its -s, -ing, -er, -ed form),
    so normal sentences like "the pen is mightier" stay clean.
  - **Signs, books, anvils and item names** (`also-check: [signs, books, anvils, item-names]`): the same rules,
    warnings (their own lines, `warn-swear-signs` etc.) and alerts (the alert says where). Signs are checked as one text across the four lines; a blocked sign is
    left empty. A blocked book keeps its old pages (a swear word in the title stops the signing). Anvil names are
    checked when the item is taken out (a blocked one stays in the anvil). `item-names` covers `/itemname` and
    `/itemlore`; a censored name loses its colours.
  - **Ads** (`action: block`): IP addresses (also written with spaces or "(dot)"), other servers' domains
    (`play.otherserver.gg`) and phone numbers. Your chat.yml `allowed-domains` and `ads.allowed-domains` are fine.
  - **Floods**: runs of one character are cut to `max-repeat` (6).
  - `warn` tells the player, `alert` tells staff with `koroessentials.filter.alerts`: a line with the player, what was
    caught and what happened; hover shows the whole message, clicking puts `/mute <player> 10m ` in the chat box.
    `/filteralerts` hides alerts for yourself until you log out.
  - **Auto-mute**: `hits` (5) filter hits within `window-minutes` (10) mute for `mute-minutes` (10).
- Cost: two cheap chat listeners and one command listener (set lookups), no repeating task. Mutes are kept in memory
  only for online players.

## Moving from TAB

`/tablist import tab` (`koroessentials.tab.admin`) reads `plugins/TAB` (config.yml, groups.yml, animations.yml)
and writes our tab.yml, sidebar.yml and nametags.yml. Your current three files are copied to
`backups/tab-import-<time>/` first. The sections it brings over are replaced; every other setting stays.

| TAB | KoroEssentials |
| --- | --- |
| header-footer designs | `header`/`footer`; designs with `%world%=...` become `views` |
| animations.yml | `animations` (no faster than 0.5 s), `%animation:Name%` becomes `<animation:name>` |
| `GROUPS:` sorting | `groups` |
| groups.yml tabprefix / customtabname / tabsuffix | `names` per group (`_DEFAULT_` = `name`) |
| groups.yml tagprefix / tagsuffix | nametag `formats` with `prefix`/`suffix`, `mode: simple` |
| scoreboard-teams enable-collision / invisible-nametags | `collision` / `hide-all` |
| scoreboards | sidebar `title`/`lines`; `%world%=...` ones become `boards`; `hidden-by-default` |

`%luckperms-prefix%` and `%luckperms-suffix%` become `<prefix>`/`<suffix>`, and TAB's `<#aaaaaa>text</#bbbbbb>`
gradients become MiniMessage gradients. The command lists what it couldn't bring over (other conditions, users.yml,
per-world groups, layouts, boss bars, the right side of `||` sidebar lines). Then switch TAB off, set `tab`,
`sidebar` and `nametags` to true in config.yml and restart.

## Reports

`modules/reports.yml`. On by default; works next to any chat plugin (only "Click to report" needs our chat module).

- **Players:** `/report <player>` (`koroessentials.report`, everyone) opens a short form: a reason from `reasons:` and
  an optional note (`note-max-length`, 100). With the chat module on, hovering someone's chat line shows
  "Click to report", and the report then includes that message (`chat-click`; the last `evidence.max` (200) lines are
  kept for `evidence.minutes` (10), in memory only). Players can't report themselves, can send one report every
  `cooldown-seconds` (60), and can't report the same player again within `duplicate-minutes` (10).
- **Staff** (`koroessentials.reports`, op) get an alert with a sound for every report (hover for the note and message,
  click to open). `/reports` lists reported players, most reports first; click one for their page: their open
  reports (click one for all the details, including where they were) and the action buttons. The console gets the
  same lists as text (`/reports`, `/reports <player>`).
- **Actions** (`actions:`, yours to change): mute 10 minutes, 1 hour, 1 day, shadow mute, jail 30 minutes (in your
  first jail), teleport to them and view their inventory, plus any command of your own (for example a ban plugin's,
  run by the console, shown only to staff with its `permission`). Commands run as the staff member by default, so
  their own permissions still apply. After an action with `resolve: true` the player's open reports are marked
  resolved. Resolve and Dismiss buttons are on every page too.
- **Ore UI** (with KoroUI 0.4.9+, `ore-ui: true`): Java staff get Bedrock-style screens. The list shows each reported
  player's face, the newest reason (in its colour) and the number of open reports on the right (`ore.per-page`, 6, with
  a pager). A player's page shows a face card (online or offline, first joined), the open reports, the action buttons
  three to a row and Resolve all / Dismiss all; a report's page shows who sent it, the note, the message, where, the
  actions and Resolve / Dismiss. Buttons use each action's `short-label` (e.g. `Mute 10m`) when it has one.
- **Reporters are told** when their report was handled ("The staff looked at your report about Steve"), never who
  handled it or how; players who were offline are told at their next join (`notify-reporter`).
- **History:** handled reports are kept `retention-days` (30), then deleted automatically. Open reports stay until
  someone handles them.

### Discord alerts

Paste a webhook address into `discord.webhook-url` (Discord: channel settings > Integrations > Webhooks > New Webhook
> Copy Webhook URL) and run `/ke reload`. Every report then posts a message with the reason, reporter, note, reported
message, location and how many open reports that player has; `handled-messages: true` also posts when staff resolve
or dismiss them. Player text can never ping anyone (@everyone and roles are switched off for these messages), and
alerts are sent one at a time in the background, so a busy moment can't slow the server or get the webhook blocked.
Keep the address secret: anyone who has it can post in that channel. It is never written to the server log.

## Commands

| Command | Permission | What it does |
| --- | --- | --- |
| `/gmc` `/gms` `/gmsp` `/gma` `[player]` | `koroessentials.gamemode.<mode>` (+ `.others`) | Change game mode |
| `/afk [reason]` | `koroessentials.afk` | Go AFK |
| `/staffchat` | `koroessentials.chat.staff` | Staff chat mode on/off |
| `/clearchat [player\|self]` | `koroessentials.chat.clear` (`.self`) | Clear the chat |
| `/chatsettings` | `koroessentials.chat.settings` | Mention sound and message on/off |
| `/chatview <id>` | `koroessentials.chat.view` | Open an inventory shown in chat |
| `/chatcolor [style\|reset]` | `koroessentials.chatcolor` (+ `.<id>` per style) | Choose a chat colour |
| `/chatcolor <player> <style\|reset>` | `koroessentials.chatcolor.others` | Set someone's chat colour |
| `/mute <player> [time] [reason]`, `/unmute <player>` | `koroessentials.mute` | Mute or unmute |
| `/shadowmute <player> [time] [reason]` | `koroessentials.shadowmute` | Mute without them knowing |
| `/mutes [player]` | `koroessentials.mutes` | Active mutes, or one player's history |
| `/report <player>` | `koroessentials.report` | Report a player to the staff |
| `/reports [player]` | `koroessentials.reports` | Reported players, their reports and actions |
| `/chatmute` | `koroessentials.chatmute` | Lock or unlock the chat |
| `/filteralerts` | `koroessentials.filter.alerts` | Hide or show filter alerts |
| `/tablist import tab` | `koroessentials.tab.admin` | Import the TAB plugin's setup |
| `/heal [player]` | `koroessentials.utilities.heal` (+ `.others`) | Restore health, put out fire, clear configured effects |
| `/feed [player]` | `koroessentials.utilities.feed` (+ `.others`) | Fill hunger |
| `/fly [player]` | `koroessentials.utilities.fly` (+ `.others`) | Toggle flight |
| `/god [player]` | `koroessentials.utilities.god` (+ `.others`) | Toggle damage immunity |
| `/sunrise`, `/day`, `/noon`, `/sunset`, `/night`, `/midnight` `[world]` | `koroessentials.utilities.time` | Set the time in your world (or the one named) |
| `/ptime <sunrise\|day\|noon\|sunset\|night\|midnight\|reset> [player]` | `koroessentials.utilities.ptime` (+ `.others`) | Time only that player sees (resets when they leave) |
| `/pweather <clear\|rain\|reset> [player]` | `koroessentials.utilities.pweather` (+ `.others`) | Weather only that player sees (resets when they leave) |
| `/sudo <player> <command\|c:message>` | `koroessentials.utilities.sudo` | Run a command or chat as a player (not on players with `.sudo.exempt`, except from the console) |
| `/anvil`, `/cartographytable`, `/grindstone`, `/loom`, `/stonecutter`, `/smithingtable` | `koroessentials.tools.<name>` | Open that workstation anywhere |
| `/condense [hand]` | `koroessentials.tools.condense` | Turn items into blocks (only recipes that craft back) |
| `/repair [hand\|all] [player]` | `koroessentials.tools.repair` (+ `.all`, `.others`) | Repair the held item, or everything, yours or another online player's |
| `/itemname [name]` | `koroessentials.tools.itemname` | Rename the held item (no name: editor) |
| `/itemlore [add\|set\|remove\|clear]` | `koroessentials.tools.itemlore` | Edit the held item's lore (no arguments: editor) |
| `/rules` | `koroessentials.info.rules` | Show the server rules |
| `/homes <player>`, `/home <player>:<home>`, `/delhome <player>:<home>` | `koroessentials.homes.admin` | Another player's homes (also offline) |
| `/booster`, `/booster start <category> <multiplier> <time> [item]`, `/booster replace …`, `/booster stop` | `koroessentials.sell.use` / `koroessentials.sell.booster` | Sell boosters |
| `/sellsettings` | `koroessentials.sell.settings` | Choose chat, actionbar, title and sound after selling |
| `/boostersettings` | `koroessentials.sell.boostersettings` | Hide sell booster boss bars, start sounds or chat lines |
| `/announcements toggle` | `koroessentials.announcements.toggle` | Hide or show automatic announcements |
| `/announcements show <id>`, `/announcements preview <id>` | `koroessentials.announcements.admin` | Send an automatic announcement now, or see it alone |
| `/vanish [player]`, `/vanish pickup`, `/vanish list` | `koroessentials.vanish.use` (+ `.others`; `.see` for the list) | Hide from other players |
| `/ping [player]` | `koroessentials.info.ping` (+ `.others`) | Show latency |
| `/coords [player]` | `koroessentials.info.coords` (+ `.others`) | Show coordinates (click to copy on Java) |
| `/seen <player>` | `koroessentials.info.seen` | When a player was last online |
| `/balance [player]` | `koroessentials.economy.balance` (+ `.others`) | Show a balance |
| `/pay <player> <amount>` | `koroessentials.economy.pay` | Send money |
| `/eco give\|take\|set\|reset\|hide\|show ...` | `koroessentials.economy.admin` | Manage balances |
| `/baltop [currency]` | `koroessentials.economy.top` | Richest players |
| `/payhistory [player]` | `koroessentials.economy.history` (+ `.others`) | Payment history |
| `/paymute` / `/paytoggle` | `koroessentials.economy.paymute` / `.paytoggle` | Hide payment messages / block payments to you |
| `/offlinetp <player>` (`/otp`) | `koroessentials.teleport.offline` | Teleport to where a player logged out |
| `/<currency command> [player]` / `pay <player> <amount>` | `koroessentials.economy.balance` / `.pay` | Extra currency balance / payment (if transferable) |
| `/home [name]` | `koroessentials.homes.use` | Teleport to a home, or open the homes menu |
| `/homes` | `koroessentials.homes.use` | Open the homes menu |
| `/sethome [name]` | `koroessentials.homes.use` | Save a home (default name `home`); an existing name is moved here |
| `/delhome <name>` | `koroessentials.homes.use` | Delete a home |
| `/renamehome <old> <new>` | `koroessentials.homes.use` | Rename a home |
| `/spawn [player]` | `koroessentials.spawn.use` (+ `.others`) | Teleport to spawn, or send a player there |
| `/setspawn` | `koroessentials.spawn.set` | Set spawn where you stand |
| `/back` | `koroessentials.teleport.back` | Return to where you were before your last teleport |
| `/warp [name]` | `koroessentials.warps.use` | Teleport to a warp, or open the warps menu |
| `/warps` | `koroessentials.warps.use` | Open the warps menu |
| `/setwarp <name>` | `koroessentials.warps.admin` | Create a warp here, or move an existing one here |
| `/delwarp <name>` | `koroessentials.warps.admin` | Delete a warp |
| `/editwarp [name]` | `koroessentials.warps.admin` | Edit warps (icon, description, access, location) |
| `/tpa [player]` | `koroessentials.teleport.tpa` | Ask to teleport to a player (no name: picker) |
| `/tpahere [player]` | `koroessentials.teleport.tpahere` | Ask a player to teleport to you |
| `/tpaccept [player]` / `/tpdeny [player]` | `koroessentials.teleport.tpa` | Answer a request (no name: the only one, or a menu) |
| `/tpacancel` | `koroessentials.teleport.tpa` | Cancel your request |
| `/tptoggle` | `koroessentials.teleport.tptoggle` | Block or allow incoming requests |
| `/tpablock <player>` | `koroessentials.teleport.tpablock` | Silently ignore a player's requests |
| `/tpaunblock [player]` / `/tpablocklist` | `koroessentials.teleport.tpablock` | Stop ignoring someone / see who you ignore |
| `/sell` / `/sell hand` / `/worth` | `koroessentials.sell.use` / `.hand` / `.worth` | Sell items, see prices |
| `/setworth <price\|remove> [currency]` | `koroessentials.sell.setworth` | Set the price of the item in your hand |
| `/prices` | `koroessentials.sell.pricelist` | See what every item sells for |
| `/prices reset [item\|all]` | `koroessentials.sell.prices` | Put lowered dynamic prices back |
| `/worth check` | `koroessentials.sell.setworth` | Why the item in your hand does or doesn't show the worth line |
| `/sellhistory [player]` | `koroessentials.sell.history` (+ `.others`) | Sales and what was sold |
| `/msg` `/reply` | `koroessentials.messaging.msg` | Private messages |
| `/ignore [player]` | `koroessentials.messaging.ignore` | Ignore a player's private messages |
| `/socialspy` | `koroessentials.messaging.socialspy` | See private messages |
| `/workbench` `/enderchest` `/trash` `/hat` `/near` | `koroessentials.tools.<command>` | Utility commands |
| `/jail <player> <jail> [time] [reason]`, `/unjail <player>` | `koroessentials.jail.jail` / `.unjail` | Jail and release |
| `/setjail <name> [radius]`, `/deljail <name>`, `/jails` | `koroessentials.jail.set` / `.list` | Manage jails |
| `/jailtime [player]` | everyone (`koroessentials.jail.time.others` for others) | Time left in jail |
| `/tablist check` | `koroessentials.tab.admin` | Tab list |
| `/sidebar` or `/sb` (or `/sidebar toggle`) | `koroessentials.sidebar.toggle` | Show or hide your sidebar |
| `/sidebar check` | `koroessentials.sidebar.admin` | Sidebar status |
| `/nametags` / `/nametags preview` | `koroessentials.nametags.toggle` | Hide nametags in your view / see your own for a few seconds |
| `/nametags check` | `koroessentials.nametags.admin` | Nametags status |
| `/nametags set <player> lines\|scale ...`, `reset`, `view` | `koroessentials.nametags.admin` | One player's own nametag |
| `/koroholo` | `koroessentials.holograms.admin` | Same as `/holo` (always available) |
| `/holo create\|edit\|movehere\|copy\|delete\|tp\|list\|near\|reload\|center\|rotate\|brightness\|rename\|import` | `koroessentials.holograms.admin` | Holograms |
| `/kit [kit]`, `/kits` | `koroessentials.kits.use` | Kits menu, claim a kit |
| `/kit create <name>`, `edit`, `setitems`, `delete`, `give <player> <kit>`, `reset <player> [kit\|all]`, `import <plugin>` | `koroessentials.kits.admin` | Make, edit and manage kits |
| `/invsee <player>` | `koroessentials.invsee.view` (+ `.edit`, `.offline`) | Another player's inventory, online or offline |
| `/enderchest <player>` | `koroessentials.tools.enderchest.others` (+ `.edit`, `.offline`) | Another player's ender chest, online or offline |
| `/nick <name\|off> [player]` | `koroessentials.nick.use` (+ `.others`, `.color`) | Nicknames |
| `/ke version` | none | Show the running version |
| `/ke reload` | `koroessentials.admin` | Reload config.yml, messages.yml and modules/ |
| `/ke memory` | `koroessentials.admin` | Show the size of everything kept in memory |

`/ke` and `/essentials` are short for `/koroessentials` (change them with `admin-command-aliases` in `config.yml`, restart needed). From the console, commands that act on a player need a player name.

## Permissions

| Permission | Default | Allows |
| --- | --- | --- |
| `koroessentials.admin` | op | `/ke reload` and `memory` |
| `koroessentials.gamemode.creative` / `survival` / `spectator` / `adventure` | op | `/gmc` / `/gms` / `/gmsp` / `/gma` |
| `koroessentials.gamemode.others` | op | Change another player's game mode |
| `koroessentials.utilities.heal` / `feed` / `fly` / `god` | op | The command on yourself |
| `koroessentials.utilities.<command>.others` | op | The command on another player |
| `koroessentials.utilities.fly.bypass-worlds` | op | Fly in worlds listed in `fly.blocked-worlds` |
| `koroessentials.utilities.bypass.cooldown` | op | Skip `/heal` and `/feed` cooldowns |
| `koroessentials.info.ping` | everyone | `/ping` |
| `koroessentials.info.ping.others` | op | `/ping <player>` |
| `koroessentials.info.coords` / `.coords.others` | everyone / op | `/coords` / `/coords <player>` |
| `koroessentials.info.seen` | everyone | `/seen` |
| `koroessentials.economy.balance` | everyone | `/balance` and extra currency balances |
| `koroessentials.economy.balance.others` | everyone | Another player's balance |
| `koroessentials.economy.pay` | everyone | `/pay` |
| `koroessentials.economy.pay.bypass-cooldown` | op | Skip the pay cooldown |
| `koroessentials.economy.admin` | op | `/eco` |
| `koroessentials.economy.top` | everyone | `/baltop`, `/<currency> top` |
| `koroessentials.economy.history` | everyone | `/payhistory` |
| `koroessentials.economy.history.others` | op | `/payhistory <player>` |
| `koroessentials.economy.paymute` / `paytoggle` | everyone | `/paymute` / `/paytoggle` |
| `koroessentials.teleport.offline` | op | `/offlinetp` |
| `koroessentials.sell.use` / `hand` / `worth` | everyone | `/sell`, `/sell hand`, `/worth` |
| `koroessentials.sell.setworth` | op | `/setworth` |
| `koroessentials.sell.pricelist` | everyone | `/prices` |
| `koroessentials.sell.prices` | op | `/prices reset` |
| `koroessentials.sell.history` / `history.others` | everyone / op | `/sellhistory`, of other players |
| `koroessentials.sell.multiplier.<name>` | - | Sell bonus from `multipliers:` in sell.yml |
| `koroessentials.messaging.msg` / `ignore` | everyone | `/msg` `/reply`, `/ignore` |
| `koroessentials.messaging.socialspy` / `ignore-exempt` | op | `/socialspy` / can't be ignored |
| `koroessentials.tools.trash` | everyone | `/trash` |
| `koroessentials.tools.workbench` / `enderchest` / `hat` / `near` | op | Those commands |
| `koroessentials.tools.enderchest.others` | op | Look into someone else's ender chest |
| `koroessentials.tools.enderchest.edit` / `offline` | op | Change it / offline players |
| `koroessentials.tools.enderchest.exempt` / `bypass-exempt` | nobody / op | Can't be opened by others / open them anyway |
| `koroessentials.jail.jail` / `unjail` / `set` / `list` / `time.others` | op | Jail commands |
| `koroessentials.jail.exempt` / `notify` | op | Can't be jailed / see jail notices |
| `koroessentials.holograms.admin` | op | `/holo` |
| `koroessentials.tab.admin` | op | `/tablist check` |
| `koroessentials.sidebar.toggle` | everyone | `/sidebar toggle` |
| `koroessentials.sidebar.admin` | op | `/sidebar check` |
| `koroessentials.nametags.toggle` | everyone | `/nametags`, `/nametags preview` |
| `koroessentials.nametags.admin` | op | `/nametags check`, `set`, `reset`, `view` |
| `koroessentials.afk` | everyone | `/afk` |
| `koroessentials.chat.color` / `.format` / `.hex` / `.gradient` | op | Colours and styles in chat |
| `koroessentials.chat.links` | op | Clickable links in chat |
| `koroessentials.chat.tags` / `.mention` / `.emoji` | everyone | Chat tags, mentions, emojis |
| `koroessentials.chat.format.<name>` | - | Use the chat format `<name>` |
| `koroessentials.chat.staff` | op | `/staffchat` and reading staff chat |
| `koroessentials.chat.clear` / `.clear.bypass` | op | `/clearchat`; keep your chat when it's cleared |
| `koroessentials.chat.spam.bypass` | op | Not slowed down by anti-spam |
| `koroessentials.chatcolor` | everyone | `/chatcolor` |
| `koroessentials.chatcolor.<id>` | op | Use the chat colour `<id>` |
| `koroessentials.chatcolor.others` | op | Set other players' chat colour |
| `koroessentials.chatcolor.bold` / `.italic` / `.underlined` | op | Chat styles in /chatcolor |
| `koroessentials.mute` / `.mute.exempt` / `.mute.notify` | op | Mute; can't be muted; told about mutes |
| `koroessentials.shadowmute` / `.shadowmute.see` | op | Shadow mute; see shadow-muted chat |
| `koroessentials.mutes`, `koroessentials.chatmute` / `.chatmute.bypass` | op | Mute list; lock chat; chat while locked |
| `koroessentials.report` | everyone | `/report` |
| `koroessentials.reports` | op | `/reports` and report alerts |
| `koroessentials.filter.bypass` / `.filter.alerts` | op | Skip the filter; filter alerts |
| `koroessentials.afk.kick-exempt` | op | never kicked for being AFK |
| `koroessentials.nametag.<name>` | nobody | The nametag format `<name>` from nametags.yml |
| `koroessentials.kits.use` | everyone | `/kit`, `/kits` |
| `koroessentials.kit.<name>` | - | Claim a kit that has `permission: true` |
| `koroessentials.kits.admin` | op | Make and edit kits; sees and claims every kit |
| `koroessentials.kits.bypass.cooldown` / `bypass.price` | nobody | Claim kits without the cooldown / price |
| `koroessentials.invsee.view` / `edit` / `offline` | op | `/invsee`, change items, offline players |
| `koroessentials.invsee.exempt` / `bypass-exempt` | nobody / op | Can't be looked into / look anyway (and `/invsee check`) |
| `koroessentials.tools.near.radius.<number>` | - | A larger `/near` radius |
| `koroessentials.nick.use` / `others` / `color` | op | `/nick`, on others, with colours |
| `koroessentials.utilities.time` | op | `/sunrise`, `/day`, `/noon`, `/sunset`, `/night`, `/midnight` |
| `koroessentials.utilities.ptime` / `pweather` (+ `.others`) | op | `/ptime`, `/pweather` |
| `koroessentials.utilities.sudo` / `sudo.exempt` | op | `/sudo` / can't be targeted by players |
| `koroessentials.tools.anvil` / `cartographytable` / `grindstone` / `loom` / `stonecutter` / `smithingtable` | op | Those workstations |
| `koroessentials.tools.condense` | op | `/condense` |
| `koroessentials.tools.repair` / `repair.all` / `repair.others` / `repair.bypass-cooldown` | op | `/repair`, `/repair all`, on others, no cooldown |
| `koroessentials.tools.itemname` / `itemlore` / `itemedit.format` | op | `/itemname`, `/itemlore`, colours in them |
| `koroessentials.info.rules` | everyone | `/rules` |
| `koroessentials.homes.admin` | op | Other players' homes (also offline) |
| `koroessentials.sell.booster` | op | Start, replace and stop sell boosters |
| `koroessentials.sell.boostersettings` | everyone | `/boostersettings` |
| `koroessentials.announcements.admin` | op | `/announcements show` and `preview` |
| `koroessentials.sell.settings` / `koroessentials.announcements.toggle` | everyone | `/sellsettings` / `/announcements toggle` |
| `koroessentials.vanish.use` / `others` | op | `/vanish`, on others |
| `koroessentials.vanish.see` | op | See vanished players, `/vanish list`, vanish notices |
| `koroessentials.announcements.format.<name>` | - | That join/leave format from `modules/announcements.yml` (must be given; op alone doesn't count) |
| `koroessentials.announcements.silent` | nobody | Join and leave without a message |
| `koroessentials.homes.use` | everyone | The home commands and menu |
| `koroessentials.homes.group.<name>` | - | The home limit of that group in `modules/homes.yml` |
| `koroessentials.homes.limit.<number>` | - | That many homes |
| `koroessentials.homes.unlimited` | op | No home limit |
| `koroessentials.spawn.use` | everyone | `/spawn` |
| `koroessentials.spawn.others` | op | `/spawn <player>` |
| `koroessentials.spawn.set` | op | `/setspawn` |
| `koroessentials.teleport.back` | op | `/back` |
| `koroessentials.warps.use` | everyone | Public warps |
| `koroessentials.warps.use.<name>` | - | A permission-only warp |
| `koroessentials.warps.admin` | op | Create, edit and delete warps; use every warp |
| `koroessentials.teleport.tpa` | everyone | `/tpa`, `/tpaccept`, `/tpdeny`, `/tpacancel` |
| `koroessentials.teleport.tpahere` | everyone | `/tpahere` |
| `koroessentials.teleport.tptoggle` | everyone | `/tptoggle` |
| `koroessentials.teleport.tptoggle.bypass` | nobody | Send requests to players who used `/tptoggle` |
| `koroessentials.teleport.tpablock` | everyone | `/tpablock`, `/tpaunblock`, `/tpablocklist` |
| `koroessentials.teleport.tpa.bypass-cooldown` | op | Skip the request cooldown |
| `koroessentials.teleport.bypass.delay` | op | Teleport without the countdown |
| `koroessentials.teleport.bypass.cooldown` | op | Skip the teleport cooldown |

## Config files

| File | Controls |
| --- | --- |
| `config.yml` | Which modules are on, teleport delay and cooldown, and the aliases of `/koroessentials` |
| `modules/gamemode.yml` | Per-command on/off and aliases |
| `modules/utilities.yml` | Heal (fire, effects, also feed, cooldown), feed (saturation, cooldown), fly (blocked worlds, off on quit), per-command on/off and aliases |
| `modules/info.yml` | Per-command on/off and aliases |
| `modules/homes.yml` | Home limits, default name, single-home teleport, page size, date format, icon choices, button pictures |
| `modules/spawn.yml` | Per-world spawns, first-join teleport, respawn at spawn |
| `modules/warps.yml` | Page size, description length, icon choices, button pictures |
| `modules/economy.yml` | Currencies, number format, pay confirmation and cooldown, history, menus, Vault priority, placeholders |
| `modules/sell.yml` | Prices, rank bonuses, daily limit, worth line, chest buttons |
| `modules/messaging.yml` | Ignore limit, giving way to chat plugins |
| `modules/tools.yml` | `/near` radius, repair, item name and lore limits, giving way to other plugins |
| `modules/nick.yml` | Nickname length, characters, prefix, tab list |
| `modules/jail.yml` | Default radius, commands allowed in jail |
| `modules/holograms.yml` | The holograms, default view distance and placeholder refresh |
| `modules/tab.yml` | Tab list header, footer, names, group order, views and animations |
| `modules/sidebar.yml` | Sidebar title, lines, boards, animations, hidden by default |
| `modules/nametags.yml` | Nametag mode, lines, rank formats, look, limits, animations |
| `modules/kits.yml` | The kits, full-inventory rule, first-join kit, locked kits, preview, new-kit cooldown |
| `modules/invsee.yml` | Giving way to another invsee plugin |
| `modules/vanish.yml` | What vanish blocks (damage, mobs, pushing, sculk, plates, spawning, sleep, server list), silent containers, fake messages |
| `modules/announcements.yml` | Join, leave, first-join and death messages on or off; join/leave formats per rank |
| `modules/teleport.yml` | `/back` and deaths; teleport request expiry, cooldown, limits, dimension display, Bedrock options |

Every module file has a `commands:` section. Set `enabled: false` for a command another plugin should own, or add
`aliases`. Command changes apply after a restart.

A wrong value (e.g. text where a number belongs) is reported in the console with the file and key, and the default
is used instead.

## Messages

All text is in `messages.yml` ([MiniMessage](https://docs.advntr.dev/minimessage/format.html) format). A message can
be plain text (shown in chat) or a section that also sets where it shows and a sound:

```yaml
changed:
  text: "<gray>Game mode: <aqua><mode></aqua></gray>"
  display: actionbar      # chat, actionbar, title or none
  sound: "entity.experience_orb.pickup 0.4 1.4"   # sound, volume, pitch (optional)
```
