# Changelog

[← Back to the wiki](README.md)

## 0.7.5

- Ore UI staff screens (KoroUI 0.4.9+; Bedrock players and older KoroUI keep the normal menus):
  - `/reports`: reported players with their face, newest reason and open count; a player's page with a face card,
    their open reports, the action buttons and Resolve all / Dismiss all; a report's page with every detail. New
    optional `short-label` per action in `modules/reports.yml` for the smaller buttons.
  - `/mutes`: muted players with the time left and a Shadow tag; a mute's page (Unmute, History) and the history.
  - `/jails`: each jail with how many jailed players are online in it; click to go there.
  - Holograms: the list (distance on the right, nearest first), a hologram's page with a text preview, Edit /
    Teleport there / Move here / Delete (asks first), and the editor menu.

## 0.7.4

- Ore UI settings pages: `/sellsettings`, `/boostersettings` and `/chatsettings` show a small game screen on top
  that previews exactly what each switch does (the sale line in chat, the amount over the hotbar, the title, the
  booster's boss bar, the "mentioned you" line and the sounds), then the switches. Turning a switch off removes its
  part from the preview. Needs KoroUI 0.5.1; Bedrock players and older KoroUI keep the normal menus.

## 0.7.3

- Ore UI chat colours: `/chatcolor` shows a small chat window with your message in your colour between two other
  players' lines, then a tile for every colour and gradient (your server's own styles too, drawn from their colours),
  then Bold, Italic and Underlined switches and Reset. Locked styles are dimmed with a lock. Needs KoroUI 0.5.0;
  Bedrock players and older KoroUI keep the normal menu.

## 0.7.2

- Ore UI payment and sell histories: no more icon on every row. Each row shows what happened and the time, with the
  amount on the right (green in, red out). The top card shows your balance and a small bar for each of the last 7 days
  (today brightest; the payment history also shows money out as red bars going down), plus your best day. The "last 7
  days" totals now count today and the 6 days before. Money in that isn't the main currency uses that currency's
  colour (e.g. "+25 shards" in purple); money out stays red. Needs KoroUI 0.4.9; older versions keep the previous look.

## 0.7.1

- Ore UI sell history: `/sellhistory` shows your balance with what you earned from selling in the last 7 days, then
  your sales grouped by day (what was sold, the amount and the time). A sale opens as a receipt: every item with its
  total and the price each, biggest first. Staff opening `/sellhistory <player>` see an Admin tag. Bedrock players and
  players without the pack keep the normal menus.
- Ore UI balance top: your own place is now the first row, like the players below it (your head lines up with
  theirs), with your balance and how far behind the next player you are. Places are numbers in front of the heads,
  gold, silver and bronze for the top three and grey after, instead of tags (needs KoroUI 0.4.8; older KoroUI shows
  "#1 ·" at the start of the amount line). Profiles show each currency's place in front of the amount.
- Extra currencies (like shards) now have a purple cut gem badge in the Ore UI menus instead of the blue gem; the main
  currency keeps the gold coin.
- New in `modules/sell.yml`: `ore.history-per-page` (6) and `ore.sale-items-per-page` (8).
- Fixed: going past the last page of the sell history, or opening a sale that was deleted, talked about payments.

## 0.7.0

- Ore UI money screens: the balance top (`/baltop`, `/baltop shards`, `/shards top`) puts your own wallet first (your
  face, balance in big letters, rank and how far behind the next player you are), then the richest players with gold,
  silver and bronze tags for the top three, 5 per page. Profiles show the player's face, online or last seen, first
  joined and every currency with their rank. The payment history shows your balance with the money in and out over the
  last 7 days and groups payments by day; one payment opens its own page (with Pay back), and big payments get an Ore UI
  confirm page. Bedrock players and players without the pack keep the normal menus.
- New in `modules/economy.yml`: `ore.top-per-page` (5), `ore.history-per-page` (6), and `ore:` per currency (its badge:
  `money`, `gem` or `bag`).
- Silver and bronze tags, the face at the top of the balance top and big `$` amounts need KoroUI 0.4.7.

## 0.6.9

- Ore UI kits: `/kits` is a Bedrock-style list (badge, name, description, and a coloured tag with the state: green
  Claim, grey time left, Claimed, red Locked; colours need KoroUI 0.4.6), 5 per page with Previous / Next. A kit's page
  shows its price and cooldown with Preview items and Claim; admins get Edit kit with an icon picker, name,
  description, cooldown, price, the three switches, Set items from inventory and Delete kit. Bedrock players and
  players without the pack keep the normal menus.
- Kits can now get a description in the editor (the line under the name, up to 80 letters, `description-max`).
- New kit icons: Sword, Axe, Pickaxe, Shovel, Golden apple, Book, Nether star, Totem (each with an Ore UI badge). A
  `modules/kits.yml` that still has exactly the old 18 icons gets the new 8 once at startup, after a copy in
  `backups/`; edited lists are left alone, and kits keep their icon.
- New in `modules/kits.yml`: `description-max` (80), `ore.kits-per-page` (5) and `ore:` per icon choice.

## 0.6.8

- Ore UI teleport requests: "Ignore <player>" now opens a confirm page first (Cancel goes back to the request), so a
  misclick no longer ignores anyone.

## 0.6.7

- Ore UI teleport requests: the player picker (`/tpa` or `/tpahere` without a name), the send confirm, your waiting
  requests, one request (Deny / Accept, plus "Ignore <player>") and the ignored list (with the date) are Bedrock-style
  screens with player faces (faces need KoroUI 0.3.9). Bedrock and players without the pack keep the normal menus.
- New in `modules/teleport.yml`: `ore.players-per-page` (5) and `ore.colors`.

## 0.6.6

- Warp icons have short names that match their Ore UI badges: Warp, Shop, Arena, Mine, Farm, Fishing, Forest, Rules,
  Map, Town, Campfire, Totem, Beacon, Nether, The End. A `modules/warps.yml` that still has exactly the old names
  (nobody edited them) is switched once at startup, after a copy in `backups/`; edited lists are left alone.
- Ore UI tags are written like Bedrock's: "Admin" and "Permission" instead of all caps (new message keys
  `homes.ore.tag-admin` and `warps.ore.tag-permission`).
- With KoroUI 0.3.8, names too long for their place end in "..." on the same line as the rest.

## 0.6.5

- Ore UI warps: `/warps` and `/editwarp` open a Bedrock-style list (A to Z, icon and description, 5 per page with
  Previous / Next) and an Ore UI page per warp for admins (Teleport, Icon, Description, Open to everyone, Move here,
  Delete warp). Permission-only warps show a PERMISSION tag to admins (with KoroUI 0.3.7).
- 15 new warp badges for Ore UI; each icon choice in `modules/warps.yml` can set its badge with `ore:`.
- New in `modules/warps.yml`: `ore.warps-per-page` (5) and `ore.colors`. The default "Ender pearl" icon is now named
  "Warp" (existing files keep their names).

## 0.6.4

- Ore UI homes: with more than 5 homes the list is split into pages, with "Page 1 of 2" and Previous / Next
  under the list (the same pager as Claimora). Going back from a home's page returns to the page that home is on.
- New in modules/homes.yml: `ore.homes-per-page` (default 5).

## 0.6.3

- Ore UI homes: the top of the list is now just the text "3 of 3 homes used", without the row of boxes or bar.

## 0.6.2

- Ore UI homes are listed A to Z within each dimension, so they no longer move around as you walk.
- No more stray dot after a home's coordinates, and no "other dimension" text: the dimension heading already says
  where the home is. Homes in another world of the same kind still say "other world".
- With KoroUI 0.3.6, a big home limit (more than 10) shows one bar instead of a row of tiny boxes, so
  "3 of 20 homes used" is no longer cut off.

## 0.6.1

- Ore UI homes no longer show how far away a home is or which way ("34 m north"); the list and a home's page show
  its coordinates, and "other dimension" for homes in another world. Homes are still listed nearest first.
- A home's page: **Move here** and **Delete home** are now two full buttons side by side at the bottom (Bedrock style),
  instead of a small Move button inside a row.

## 0.6.0

- Ore UI homes now match their design: the meter and each dimension's homes sit in their own framed card with space
  between them, the meter has proper cells, and the count after "OVERWORLD" no longer touches it.
- Picking an icon keeps the icon picker open (with the new icon selected), so you can try a few; the back arrow
  returns to the home's page.
- **Move here** on a home's page is now a **Move** button instead of a row that looked like it opened another page.
- Needs KoroUI 0.3.5 or newer for the Ore UI screens (older KoroUI: the normal menus are used).

## 0.5.9

- **Ore UI homes.** With KoroUI 0.3.4 or newer installed, `/homes` opens Bedrock-style menus for Java players who
  accepted KoroUI's resource pack: homes grouped by dimension, nearest first, with distance and direction; click a home
  to teleport, **Edit** for its page (teleport, icon, rename, **Move here**, delete), an icon picker and a delete
  confirmation. Everyone else keeps the normal menus. `ore-ui: false` in `config.yml` turns it off.
- **New home icons.** 12 icons (Home, Farm, Mine, Diamond, Storage, Forest, Fishing, Library, Workshop, Explore,
  Nether, The End) replace the 17 old ones, the same in Ore UI, on Java and on Bedrock (Bedrock shows the Ore UI
  pictures). An untouched old icon list is replaced once, with a backup; homes keep their icon.
- Fixed: after the staff resolved or dismissed a report, its reporter still got "You already reported ..." for up to
  10 minutes when reporting that player again. Handled reports no longer block a new one (the cooldown between any two
  reports stays).

## 0.5.8

- `/nametags own` is replaced by **`/nametags preview`**: it shows your own nametag (F5) for a few seconds
  (`preview-seconds`, 5) and then hides it again. The 0.5.7 version followed you with a visible delay; the preview is
  attached to you, so it doesn't lag. While the preview lasts you can't be pushed (a Minecraft rule for anything
  carrying a passenger), so it's kept short. Your own chat bubble shows only during a preview too. The `show-own`
  setting is gone (an old line in nametags.yml is simply ignored); saved `/nametags own` choices are no longer used.
- **Reports** (new `reports` module, on by default): `/report <player>` opens a form with a reason and an optional
  note; with our chat on, hovering a chat line says "Click to report" and attaches that message. Staff get an alert,
  `/reports` lists reported players (most reports first) with their reports and action buttons (mute, shadow mute,
  jail, teleport, inventory and your own commands in reports.yml), and reporters are told when it was handled
  (never by whom). Cooldown, no duplicates, no self-reports; handled reports are deleted after 30 days.
- **Discord alerts** for reports: paste a webhook address into reports.yml and every report (and, if you like, every
  handled one) is posted to your channel. Player text can't ping anyone.
- Chat filter: signs, books, anvils and item names have their own warning lines (for example "Please keep your sign
  friendly") instead of the chat one. New keys `moderation.filter.warn-swear-signs` and so on in messages.yml.

## 0.5.7

- Fixed: with `/nametags own` on (or `show-own: true`), players couldn't be pushed by other players. Minecraft never
  pushes an entity that carries a passenger, and your own tag rode you on your screen. Your own tag (and your own chat
  bubble) now follows you instead of riding you; everyone else's tags still ride.
- Nametags: fewer "ghost" tags. After a long teleport your own tag is placed again at the new spot, other players get
  the tag's attachment again one tick after someone teleports, and a tag disappears at once when its player is hidden
  (vanish or another plugin), instead of at the next check.
- Shadow mute: a shadow-muted player now sees their own chat bubble (hiding it from them too gave the mute away).
  Nobody else sees it.
- `/chatcolor`: two columns on Java (`chat-colors.columns`), a live preview line at the top in your current style, and
  the Bold/Italic/Underlined toggles shown in your colour. Bedrock keeps its list.
- `/mutes` is a menu for players (dialog on Java, form on Bedrock): muted players with time left and [SM] for shadow
  mutes; click one for who, why, when and how long, with Unmute and History buttons. `/mutes <player>` shows their
  history as a list. The console still gets text.
- Chat filter: split words like `fuc k`, `sh it`, `fu cking` and `bit ch` are caught. Only joins that are exactly one of
  the strong words (`inside-words`) count, so "pen is" or "is hit" stay clean.
- Chat filter on **signs**, **books** (pages and title), **anvil names** (checked when the item is taken out) and
  `/itemname` / `/itemlore`, with the same warnings and staff alerts (`filter.also-check` in moderation.yml).
- `/spawn <player>` (`koroessentials.spawn.others`, op): sends an online player to their world's spawn at once (no
  countdown or cooldown), tells them who sent them, and `/back` still works. Works from the console.
- `/coords [player]` (`koroessentials.info.coords` for everyone, `.others` for op): "Steve: 120, 64, -300 in the
  Overworld"; click to copy (`info.coords.copy` in messages.yml sets what's copied). Vanished players you can't see
  count as not found. Bedrock chat can't be clicked.

## 0.5.6

- New **moderation** module (on by default): `/mute`, `/shadowmute`, `/unmute`, `/mutes` (with 90 days of history),
  `/chatmute`, and a **chat filter** for swear words (tricks like `sh1t`, `fuuuck`, `f.u.c.k` caught; 29 languages
  bundled, English on), ads (IPs, other servers' domains, phone numbers) and floods, with staff alerts and auto-mute.
- `/chatcolor`: Bold, Italic and Underlined toggles; aliases `/chatcolors`, `/color`, `/colors` (existing chat.yml files
  keep their alias list: add them under `commands.chatcolor.aliases` if you want them). Chat bubbles use the chat colour.
- `[item]` shows `[My Sword x1]` (one pair of brackets, light blue); a filled shulker is one clickable tag ("Click to
  view") and its preview shows the shulker's own name.
- Fixed `/staffchat` showing "chat.staff.on"; the staff chat line now looks like normal chat with a [Staff] tag.
- Worth line amounts and the "+" after selling use the currency's colour; "sold 1 kind of item".
- Sell multipliers count only when the permission is given (LuckPerms), so ops sell at normal prices. A server that
  gave bonuses only through op needs to give the permission instead.

## 0.5.5

- New **chat** module (off by default, `chat: true` in config.yml): formats per rank with a hover card, colours by
  permission, `[item]` `[inv]` `[ender]` `[balance]` `[pos]` `[ping]`, mentions by name with a sound, emojis,
  clickable links (`allowed-domains` for everyone), `/staffchat` mode, `/clearchat`, `/chatsettings`, `/ignore` for
  public chat and anti-spam. Steps aside when another chat plugin is installed.
- **`/chatcolor`**: a menu of chat colours (solid, gradients, rainbow) set in chat.yml, each with its own permission so
  they can be rank perks. Tags, mentions and links keep their own colours. Admins: `/chatcolor <player> <style>`.
- `/prices` has a **search** button: type part of a name ("iron", "log") to list only matching items.
- Fixed: servers that updated to 0.5.4 got an empty `dynamic-pricing.groups` in sell.yml, so iron blocks, ingots and
  ores didn't share a price. It's filled with the default groups on the next start. (Want no groups? Write
  `groups: {none: []}`.) The same mistake could leave other owner-managed lists empty when an update added them.

## 0.5.4

- **Sell for other currencies**: a price can pay in any currency, e.g. `diamond: "5 shards"` or `/setworth 5 shards`.
  Sales pay each currency separately and `/sellhistory` shows each. `unboosted-currencies` keeps rank bonuses and
  boosters off a currency.
- **`/prices`**: a chest listing everything that sells with your own price and a full stack's price, sortable by
  name, highest, lowest or biggest drop.
- **Dynamic prices** (off by default, `dynamic-pricing.enabled: true`): the more of an item the server sells, the
  lower its price (down to 40%); it climbs back over time (10% of the drop per hour). Cheap items need many more sold
  than expensive ones, and related items share a price (iron blocks count as 9 iron). "▼ 12%" on the worth line,
  `/worth` and `/prices`; `/prices reset [item|all]` for admins.

## 0.5.3

- **Legacy colour codes everywhere**: `&a`, `&l`, `&#FF8800`, `&x&F&F...` and `§`, also mixed with MiniMessage.
- New **AFK** module (on by default): `/afk [reason]`, automatic AFK after 5 minutes, announcements, AFK players
  don't block sleeping, optional kick (off), `<afk>` in the tab list/sidebar/nametags and `%koroessentials_afk%`.
- Tab list: a name format per group (`names:`) and `afk-at-bottom` (off by default).
- Nametags: formats can set `prefix`/`suffix` for `simple` mode.
- `/tablist import tab` brings a TAB plugin setup over (header/footer, animations, sorting, prefixes, scoreboards,
  nametags), after backing up your files.

## 0.5.2

- **Colour effects** for the tab list, sidebar, nametags and holograms: `<wave>` (moving rainbow or your colours),
  `<pulse:#colour>` (fades brighter and dimmer) and `<glitch>` (flickering letters). Strobe is a two-frame animation;
  see the server owner guide.
- Nametags: `scale` for everyone or per format; `look-distance` / `look-angle` (far tags only while you look at that
  player); admins can give one player their own tag with `/nametags set <player> lines|scale`, `reset` and `view`.
- Nametags: tags follow players' size (scale attribute); a custom hat (ItemsAdder, Nexo) lifts the tag (`hat-offset`);
  formats can have `pages:` that take turns, with conditions; **chat bubbles** (`chat-bubbles`, off by default) float
  the last chat message above the speaker.
- `effects-speed: normal|slow` in `config.yml` (slow = fewer effect updates, lighter).
- Fixed: your own nametag (`/nametags own`) disappeared after changing worlds or respawning.

## 0.5.1

- New **nametags** module (off by default: `nametags: true` in `config.yml`, then restart; needs PacketEvents).
  `display` mode puts floating text above players (several lines, rank formats by permission or LuckPerms group,
  background, shadow, height, animations); `simple` mode keeps the vanilla tag with the rank prefix and suffix, coloured
  by the prefix. Bedrock players see the simple tag. Sneaking dims tags and walls hide them, like vanilla; vanished,
  invisible, spectating and dead players have none; `view-distance` and `max-shown` keep busy places light. Players:
  `/nametags` hides tags from their own view until they leave, `/nametags own` shows their own tag (remembered).
  Other plugins' teams always win. Settings in `modules/nametags.yml`.

## 0.5.0

- New **sidebar** module (off by default: `sidebar: true` in `config.yml`, then restart; needs PacketEvents): a title
  and up to 15 lines with the same values, placeholders and animations as the tab list, different boards by world,
  permission or sneaking, and `/sidebar` or `/sb` for players (remembered; `hidden-by-default: true` keeps it off until
  a player turns it on). Drawn only on each player's screen, so the server's scoreboard and other plugins' teams are
  untouched. Settings in `modules/sidebar.yml`; see the server owner guide.

## 0.4.9

- Tab list: lighter on the main thread. Players are spread across ticks instead of all at once, lines with nothing
  that changes are built once, and the text is built on its own thread; the main thread only reads values, runs
  PlaceholderAPI and sends what changed. New `placeholders-async` option (off: PlaceholderAPI stays on the main
  thread, which is safe for every expansion).
- Tab list: TAB's placeholder names work without PlaceholderAPI (`%online%`, `%maxplayers%`, `%ping%`, `%tps%`,
  `%mspt%`, `%world%`, `%player%`, `%displayname%`), and there's a new `<mspt>` value.
- Settings that updates add to your config files now come with their comments (only new settings; to get a comment for
  one added before, delete its line and restart).
- Hologram editor titles show the part first ("Text · welcome").

## 0.4.8

- New **tab list** module (off by default: `tab: true` in `config.yml`, then restart): header and footer with
  placeholders, names with prefixes and suffixes from your permissions plugin (through Vault), players sorted by rank
  (`groups:`), optional views by world or permission, and animations. Settings in `modules/tab.yml`; see the
  server owner guide. `/tablist check` shows what's loaded. Views can also switch on sneaking (`sneaking: true`) and
  empty the player list (`hide-players: true`), e.g. sneak while holding Tab to see your stats. Next to TAB or CMI the
  module stays off unless `ignore-other-plugins: true`.
- Holograms are now on by default. `/holo`, `/hologram` and `/holograms` give way to another hologram plugin that
  uses them (`yield-to-other-plugins` in `holograms.yml`); the new `/koroholo` always works. Command aliases in every
  module with `yield-to-other-plugins` now give way too, not only the main name.
- Bedrock: light gray text on menu buttons is now dark gray, so it's readable on Bedrock's light buttons.
- Bedrock: the hologram Text and Clicks parts and `/itemlore` show one box per line (plus three empty ones), because
  Bedrock text boxes can't hold several lines.

## 0.4.7

- Fixed: the hologram editor's Clicks part still showed the old long label on servers that kept their messages.yml,
  and its help text turned green from the first example on. Both texts have new keys (`holograms.edit.clicks-label`,
  `holograms.edit.bodies.clicks-help`), so no reset is needed; the old `clicks` keys can be deleted.
- Hologram menus have icons, like the kits and homes menus: the list (by hologram type), the hologram page and the
  editor menu. Change them with `java-icons` / `bedrock-icons` in `holograms.yml` (`show-java-icons: false` for none
  on Java).

## 0.4.6

- Fixed: clicking a hologram did nothing. Since Minecraft 26.1, clicks on entities arrive in a new form that 0.4.5
  didn't read; left and right clicks both work now.
- The hologram editor (`/holo edit`) is now a short menu, **Text** (or Item/Block), **Look**, **Position**, **Clicks**
  and **Visibility**, plus Rename and Delete. Each part opens a small dialog that saves on its own, so no more
  scrolling. The Clicks part shows the action examples above the box (the box is no longer pushed sideways by its
  long label).
- Clickable text holograms get a narrower click box: at most `click-box-max-width` (1.5 blocks, `holograms.yml`).
  Click boxes are square from above, so a box as wide as a long line was just as deep and got in the way of breaking or
  using blocks nearby. Longer lines are clickable in their middle.

## 0.4.5

- Kits: `/kit reset <player> all`; better icons (items and most blocks get the right picture, 3D blocks get none
  instead of a purple square) and a **Change icon** picker in the kit editor with checked icons (`icons.choices`).
- Kits: `/kit import playerkits2` and `/kit import essentials`.
- Holograms: `/holo center`, `/holo rotate <yaw> [pitch]`, `/holo brightness <0-15|default>`, `/holo rename`, also in
  the editor.
- Holograms: pages (a `---` line in the editor; `pages:` and `page-seconds:` in the file) and click actions
  (`player:`, `console:`, `message:`, `sound:`).
- Holograms: `/holo import fancyholograms` and `/holo import decentholograms`.

## 0.4.4

- New `holograms` module (**off by default**, needs PacketEvents): floating text, item and block holograms as
  client-side displays. `/holo create`, a dialog editor (`/holo edit`: text, facing, size, alignment, background,
  shadow, see-through, view distance, permission), `/holo list` and `/holo near` menus, `movehere`, `copy`, `tp`,
  `delete` and `reload`. `<player>` and PlaceholderAPI placeholders, refreshed only for viewers and only when changed.
  Saved in `modules/holograms.yml`, which can be edited by hand (`/holo reload`).
- Fixed: `/kit create` and the kit editor failed with an error instead of opening the editor.
- The `/itemname` and `/itemlore` editors just say colours and styles can be used (no examples).
- Fixed: the `/sellsettings` dialog showed "Title: <state>" as its title instead of "Sell settings".

## 0.4.3

- New `kits` module (on by default): `/kit` and `/kits` open a kits menu (dialog on Java, form with icons on Bedrock)
  with each kit's status; a kit page lists its contents, cooldown and price, with Claim and a read-only preview chest.
  `/kit <name>` claims straight away.
- Kits can have a cooldown or be one-time, need a permission, cost money in any currency, put armour on, run console
  commands and play a sound. A first-join kit is given to new players.
- `/kit create <name>` copies your inventory exactly; `/kit edit <name>` is a dialog editor; also `setitems`,
  `delete`, `give` and `reset`. Hand-written kit lines take enchantments and potion types
  (`diamond_sword 1 sharpness:5`).
- Database schema v13 (kit claims), added automatically with a backup.
- `/itemname` and `/itemlore` (tools module): rename the held item or edit its lore by command, or in a text box
  (multi-line for lore). Colours with `koroessentials.tools.itemedit.format`. Aliases `/itemrename`, `/rename`, `/lore`,
  `/ilore`.

## 0.4.2

- Cleaner booster boss bar: "Coal ×2.0 · 0:54", all white except the multiplier, which takes the bar's colour
  (`<bar-color>` in booster messages). The chat lines got the same look.
- `/booster start` refuses while a booster runs; `/booster replace` swaps it.
- `/boostersettings`: each player can hide the booster boss bar, the start sound and the chat lines.
- The default booster start sound is `block.beacon.power_select`.

## 0.4.1

- Sell boosters: a category can boost one random item instead of all of them (`pick: one-item`), and can have its
  own `multiplier` range and boss bar `color` (the global ones stay the defaults); `names:` gives items (mainly custom
  ones) a display name. `/booster start <category> <multiplier> <time> [item]` can pick the item.
- `/sellsettings` has a Sound toggle. Turning off the chat line no longer turns off the sell sound.
- `/announcements show <id>` and `/announcements preview <id>` (`koroessentials.announcements.admin`); messages can
  have an `id:`.
- The boss bar drain of announcements is smoother (every 2 ticks, `drain-ticks`).

## 0.4.0

- Automatic announcements: `text:` can be a list of lines, one per entry. Chat shows every line; a title uses line 1
  and line 2 as title and subtitle; actionbar and boss bar join them with spaces.
- Boss bar announcements now empty as their time runs out (`drain: true`, the default; `false` keeps the bar full).
- The default announcements use several lines.

## 0.3.9

- New: automatic announcements (chat, actionbar, title or boss bar) at an interval, shuffled; players can hide them
  with `/announcements toggle`. Configured under `auto:` in `modules/announcements.yml`.
- New: admins can manage other players' homes, also offline: `/homes <player>` (teleport, rename, delete, change
  icon), `/home <player>:<home>`, `/delhome <player>:<home>` (`koroessentials.homes.admin`).
- New: sell boosters. A random category sells for a random multiplier for a while, with a boss bar countdown, a sound
  and chat lines; included in prices and the worth line. `/booster`, and for admins `/booster start` / `stop`.
  Configured under `boosters:` in `modules/sell.yml`.
- New: sell feedback. After selling, a chat line and an actionbar line (`+32.50K`) by default; each player turns chat,
  actionbar and title on or off in `/sellsettings`.
- Database schema v12 (two new columns; backed up and upgraded automatically).

## 0.3.8

- The jail boss bar now empties as the time runs out (players jailed before 0.3.8 keep a full bar until released).
- `/jail` suggests reasons after the time (list in `reasons:` in `modules/jail.yml`; any other reason still works).
- Database schema v11 (one new column; backed up and upgraded automatically).
- Fixed: a vanished player could still show in the tab list after rejoining (for example after a restart), when
  another plugin (a login or tab plugin) re-added them with its own packets. With PacketEvents installed,
  KoroEssentials now removes vanished players from every tab-list update sent to players who can't see them.

## 0.3.7

- New module `jail`: `/jail <player> <jail> [time] [reason]` (also offline players), `/unjail`, `/setjail`,
  `/deljail`, `/jails` (menu), `/jailtime`. Time counts only while online, with a boss bar countdown. Jailed players
  stay in the jail (join, respawn, teleports, radius check every second), can chat but can't use commands (except a
  configurable list), blocks or combat, and go back to where they were when released. Staff notices.
- Database schema v10 (two new tables; backed up and upgraded automatically).

## 0.3.6

- Fixed: players who joined while you were vanished still couldn't see you after `/vanish` was turned off.
- Fixed: vanished players still showed on other players' locator bar (`hide-from-locator-bar` in `modules/vanish.yml`).

## 0.3.5

- Fixed: vanished players could still be seen by players who joined later when a login plugin (such as nLogin) shows
  everyone again after the password is typed. KoroEssentials now hides them again whenever another plugin shows them,
  and never lets the world start showing them to players who can't see vanished players.
- Fixed: after a player started joining and cancelled, their offline inventory couldn't be edited for a few minutes
  ("is joining right now").
- Changed: `/invsee` on an online player now shows armor and offhand too (it used to show only the 36 main slots).
  The view stays in step with the real inventory every tick while it's open; changes on either side are never
  overwritten.

## 0.3.4

- New module `invsee`: `/invsee <player>` and `/enderchest <player>` (alias `/endersee`) for online and offline
  players. Online: the real inventory (with armor and offhand), live. Offline: read from the save file and, with edit
  permission, saved back on close; a player logging in meanwhile waits until it's saved. Separate view, edit, offline,
  exempt and bypass permissions. Gives way to another plugin's `/invsee`.
- Changed: changing items in another player's ender chest now needs `koroessentials.tools.enderchest.edit` (op by
  default); `.others` alone only lets you look.
- Fixed: `/vanish` showed "vanish.on" / "vanish.off" instead of its message (the keys are now `vanish.enabled` and
  `vanish.disabled`; leftover `'true'` / `'false'` entries under `vanish:` in messages.yml can be deleted).
- Fixed: players who joined after someone vanished could still see them. Vanished players are now hidden from every
  player who joins.
- Vanish keeps working even if a future Paper removes the metadata system other plugins use to detect vanish.

## 0.3.3

- Fixed: `/rules` failed with an error instead of opening (a dialog with no buttons besides Close).
- New: `/midnight` and `/ptime midnight`.
- New module `vanish`: `/vanish [player]` (alias `/v`), `/vanish pickup`, `/vanish list`. Hidden from players
  without `koroessentials.vanish.see` everywhere (world, tab, suggestions, server list, KoroEssentials commands and
  placeholders), marked for other plugins, kept after relog and restart. Mobs ignore you; no damage, pushing, sculk,
  pressure plates, mob spawning or sleep counting; fake leave/join lines; silent chests, barrels, shulker boxes and
  ender chests (full editing with PacketEvents). Every part can be switched off in `modules/vanish.yml`.
- Database schema v9 (one new column; the database is backed up and upgraded automatically).

## 0.3.2

- New: `/anvil`, `/cartographytable`, `/grindstone`, `/loom`, `/stonecutter`, `/smithingtable`.
- New: `/condense [hand]` turns items into blocks, using only recipes that craft back.
- New: `/repair [hand|all] [player]` with an optional cooldown; custom plugin items are skipped by default.
- New: `/ptime` and `/pweather` (only that player sees it; resets when they leave), `/sudo`, and `/rules` (a dialog,
  text in `messages.yml`; gives way to another plugin's `/rules`).

## 0.3.1

- New: `/sunrise`, `/day`, `/noon`, `/sunset`, `/night` `[world]` (`koroessentials.utilities.time`), with an actionbar
  message and a sound. The time moves forward, so days and moon phases keep counting.
- New module `announcements`: join and leave messages (`→ name` / `← name` by default), per-rank formats through
  `koroessentials.announcements.format.<name>`, a first-join welcome with the player count, silent join for
  `koroessentials.announcements.silent`, and death messages per cause. All lines are in `messages.yml`.

## 0.3.0

- Fixed: the worth line still never appeared on shulker boxes. Every item counts as having (empty) lore, and the
  check meant to skip boxes with text of their own skipped all of them. Now only boxes with real lore lines are skipped.
- New: `/worth check` (admins, `koroessentials.sell.setworth`). Hold an item to see why it does or doesn't get the
  worth line: the settings that apply to you, what a shulker sells for and why not, and the line the item would get.

## 0.2.9

- Fixed: the worth line didn't appear on shulker boxes with `worth-lore.shulkers: true`. Shulker contents are now
  read in a way that works while items are being sent to players.
- The worth line now logs its first error to the console instead of failing silently.

## 0.2.8

- Fixed: dying with items in the sell chest lost the items that couldn't be sold. Priced items are now sold and the
  rest is added to the death drops (or kept, with keepInventory).
- Fixed: after splitting a stack, both halves showed the old stack's worth. Totals now update right after the click.
- `/worth` no longer shows the custom item id; `/setworth` still does (admins only).
- The worth line now shows each player their own price with their rank bonus (`worth-lore.rank-bonus`, checked on
  join and every 5 minutes).
- Optional: the worth line on filled shulker boxes (`worth-lore.shulkers`, off by default).

## 0.2.7

- Fixed: items with a worth line flickered and jumped when clicked (Minecraft 1.21.5+ compares what the player sees
  with the real item after every click). The worth line no longer causes a mismatch.
- `/sell` is now a plain chest with no buttons (4 rows by default, `menu.rows` in sell.yml, 1 to 6): whatever has a price is sold when you close it, the rest is
  given back. New title "ᴘʟᴀᴄᴇ ɪᴛᴇᴍѕ ʜᴇʀᴇ ᴛᴏ ѕᴇʟʟ" (servers updating keep their old title in messages.yml until they
  change `sell.menu.title`).
- The worth line is cheaper: shown items are prepared once per item and stack size and reused.
- New: `/sellhistory [player]` lists your sales from the last 90 days with the total; click a sale to see what was
  sold. Sales no longer appear in `/payhistory` (it keeps payments between players and admin changes).
- Custom items (e.g. from Nexo) can be priced: hold one and use `/setworth <price>`. They're recognised by their
  custom id (shown to admins by `/worth`) and saved under `custom-prices` in `modules/sell.yml`.

## 0.2.6

- New: `/sell` opens a chest: put items in, check the total (hover the sunflower) and press Sell. Unsellable items go
  back to you, and everything comes back if you close it. Shulker boxes sell all-or-nothing and the empty box is
  returned. `/sell hand` sells what you hold; `/worth` shows its price.
- About 200 default prices, balanced so items from AFK farms are worth little and rare items a lot. Admins change a
  price with `/setworth <price>` (or `/setworth remove`) while holding the item; it's saved to `modules/sell.yml`.
- Rank bonuses (`koroessentials.sell.multiplier.vip` etc.) and an optional daily sell limit per item.
- Priced items show "Worth: $…" for the whole stack. Only the player sees it (the real item never changes). Needs
  PacketEvents; off for Bedrock players by default and never shown in creative mode.
- New: `/msg` (`/m`), `/reply` (`/r`), `/ignore` and `/socialspy`.
- New: `/workbench`, `/enderchest`, `/trash`, `/hat` and `/near`.
- New: `/nick` (`/nickname`), shown as the display name, optionally in the tab list, and as
  `%koroessentials_nickname%`.
- If a chat or utility plugin already has one of these commands, KoroEssentials leaves it to that plugin
  (`yield-to-other-plugins` in each module file).

## 0.2.5

- Click a player in `/baltop` to see their profile: online or last seen, first joined, rank and every balance.
- `/shards top` (and other extra currencies) is titled with the currency's name, e.g. "Shards top".
- Currencies have a colour (`color:` in `modules/economy.yml`), used for their amounts everywhere. New placeholders
  with the colour: `%koroessentials_balance_colored%` and `_short_colored` (plus `_<currency>`).
- A failed payment plays an error sound (`pay.error-sound`).
- New: `/paymute` hides the message when someone pays you; `/paytoggle` stops other players paying you (admins and
  other plugins can still give you money).
- New: `/offlinetp <player>` (`/otp`) teleports admins to where an offline player logged out.
- `/otp`, `/pay`, `/balance`, `/payhistory`, `/eco` and `/seen` now also suggest offline players' names while you type.
- Bedrock: player faces now load (new default picture address, minotar.net). Bedrock-only players show a generic
  icon. The old default address is replaced automatically.
- Plugins made for VaultUnlocked can now use every currency, not only the main one (needs VaultUnlocked installed).

## 0.2.4

- New: `/baltop` shows the richest players in a menu (10 per page, player faces, your rank and the server total).
  `/baltop shards` or `/shards top` for other currencies. Players hidden with `/eco hide` and empty balances are left
  out.
- New: `/payhistory` lists your payments and admin changes from the last 90 days; click one for details and a
  **Pay back** button. Admins can see anyone's history with `/payhistory <player>`.
- Fixed: shop plugins such as EconomyShopGUI could start before KoroEssentials, find no economy in Vault and switch
  themselves off. The economy now registers with Vault before any plugin starts, so every Vault plugin finds it.

## 0.2.3

- Economy: `/balance` (`/bal`, `/money`), `/pay <player> <amount>` and `/eco give|take|set|reset|hide|show` for
  admins. Amounts can be typed as `1500`, `1,500.25` or `1.5k`. Large balances show short (`$1.4k`) with the exact
  amount next to it. Payments above `pay.confirm-above` ($10,000) ask for confirmation first.
- Extra currencies (e.g. shards) can be added in `modules/economy.yml`, each with its own command (`/shards`) and
  placeholders. They can't be sent between players unless you set `transferable: true`.
- Other plugins (shops, jobs) can use the economy through Vault. Placeholders for PlaceholderAPI:
  `%koroessentials_balance%`, `_formatted`, `_short` and the same with `_<currency>`.
- Payments and admin changes are kept for 90 days (for the payment history coming next).
- New: `/seen <player>` shows when someone was last online.
- Teleport requests can't be spammed any more: a second request to the same player while one is waiting is refused,
  and after a player doesn't accept your request you wait before asking them again (`tpa.deny-cooldown-seconds`, 60
  by default).
- New: `/tpablock <player>` silently ignores someone's teleport requests: their requests look sent on their side
  but never reach you. `/tpaunblock <player>` and `/tpablocklist` undo it.
- Accepted and not-accepted notices now show in chat (they were easy to miss on the actionbar).
- `koroessentials.teleport.tptoggle.bypass` is no longer given to OPs automatically, so `/tptoggle` also stops
  requests from OPs unless you give them that permission. Senders who bypass are told so.
- The home icon choices no longer include beds (Java has no flat bed picture, so they showed as wool). The default
  home icon is now the oak door. Bed choices kept in an older `homes.yml` show no picture on Java.
- The access button in the warp edit page showed a missing texture on Java; it now uses the iron door.

## 0.2.2

- Warps: `/warp`, `/warps`, `/setwarp`, `/delwarp` and `/editwarp`. The warps menu shows each warp's icon and
  description (hover on Java, under the name on Bedrock). Admins edit a warp's icon, description, access (everyone or
  a permission) and location from the menu.
- Teleport requests: `/tpa`, `/tpahere`, `/tpaccept`, `/tpdeny`, `/tpacancel` and `/tptoggle`. `/tpa` without a
  name opens a player picker with faces; requests show clickable Accept / Deny in chat on Java, and Bedrock players
  type `/tpaccept`, which opens a menu when there are several. The confirmation shows which dimension the other player
  is in (can be turned off).
- Dimension names are coloured everywhere: Overworld green, Nether red, The End purple (`dimensions:` in
  `messages.yml`).
- The teleport countdown ticks every second.
- Fixed: the red and blue bed home icons showed a missing texture on Java (Java has no flat bed picture, so they now
  use wool).

## 0.2.1

- Home icons: every home has a picture, shown inside the menu buttons on Java (Minecraft 1.21.9+, no resource pack)
  and beside them on Bedrock (with Floodgate). Players pick one with **Change icon** on the home's manage page.
  Server owners choose the available icons in `modules/homes.yml` (`icons:`), optionally per permission.
- The other homes menu buttons (manage, pages, teleport, rename, delete) have pictures too.
- A home's manage page lists its name, dimension, coordinates and creation date, one per line.
- Removed default icon choices and home limit groups are no longer added back to `homes.yml` on restart.

## 0.2.0

- Homes: `/sethome`, `/home`, `/homes`, `/delhome`, `/renamehome`, with a homes menu. Bedrock players get a native
  menu with pictures on the buttons when Floodgate is installed. Home limits by group or permission.
- Spawn: `/spawn`, `/setspawn`, optional per-world spawns, teleport on first join, respawn at spawn without a bed.
- `/back` to return to where you were before your last teleport (optionally where you died).
- Teleports share a countdown on the actionbar that cancels if you move or take damage, plus an optional cooldown
  (`teleport:` in `config.yml`).
- Floodgate is an optional dependency, used for the Bedrock menus.
- Removed the temporary `/ke dialogtest`.

## 0.1.0

- First development version: modules you can switch off, per-module config files, messages that can show on the
  actionbar with sounds, and an SQLite database with automatic backups before upgrades.
- Game modes: `/gmc`, `/gms`, `/gmsp`, `/gma` for yourself or another player.
- Player utilities: `/heal`, `/feed`, `/fly` (with blocked worlds), `/god`, with optional cooldowns.
- `/ping` for yourself or another player.
- Admin: `/koroessentials` (also `/ke` and `/essentials`, configurable) `version`, `reload`, `memory`, and `/ke dialogtest` to preview dialog layouts on Java and Bedrock.
