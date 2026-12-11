# Developer guide

[← Back to the wiki](README.md)

## Building

Java 25. `./gradlew build` puts `KoroEssentials-<version>.jar` in `build/libs/`.

Every push to `main` or a `test/**` branch is built by GitHub Actions, which then starts a real Paper 26.3 server
with the jar, types the commands in `.github/test/commands.txt` and checks the log for the lines in
`.github/test/expect.txt`. Changing `version` in `build.gradle.kts` publishes a GitHub Release from `main`.

## API

### Economy

Use Vault: KoroEssentials registers a `net.milkbowl.vault.economy.Economy` provider when Vault or VaultUnlocked is
installed. It is registered in `onLoad`, before any plugin is enabled, so it is there when your `onEnable` looks it
up. It covers the main currency only (Vault knows one currency) and has no banks. It works from any thread and
never waits on the database. Name-based methods only find players who have joined before.

With VaultUnlocked installed, a `net.milkbowl.vault2.economy.Economy` provider is registered too (also from
`onLoad`). It supports every currency (by id, e.g. `shards`, or by name); there are no shared accounts, worlds are
ignored and `deleteAccount` always answers false. A KoroEssentials API through Bukkit's ServicesManager comes later.

### Vanish

Vanished players carry the usual `vanished` metadata (`player.getMetadata("vanished")` holds `true`), the same one
EssentialsX and SuperVanish set, and are hidden with Paper's own visibility API, so `viewer.canSee(target)` is false
for players without `koroessentials.vanish.see`.

### Placeholders

`%koroessentials_vanished%` is `true` or `false`; `%koroessentials_online%` counts online players who aren't vanished.

`%koroessentials_nickname%` (with colours) and `%koroessentials_nickname_plain%` return the nickname or the real name.

With PlaceholderAPI: `%koroessentials_balance%`, `%koroessentials_balance_formatted%`, `%koroessentials_balance_short%`, `%koroessentials_balance_colored%`, `%koroessentials_balance_short_colored%`,
and the same with `_<currency>` at the end.
