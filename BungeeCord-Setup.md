# BungeeCord Setup

FPerk keeps perk states in a shared database, so a player who enables Fly on the survival server still
has it after switching to the mining server.

There is no plugin messaging involved: every server reads and writes the same table. Which means the
requirements are simple, and so are the failure modes.

## 1. Use MySQL, not SQLite

Mandatory. With SQLite, FPerk keeps everything in an in-memory cache and only writes to a local file, so
two servers would never see each other's changes.

Set the same `database.yml` on **every** backend server:

```yaml
database:
  type: MySQL
  url: "jdbc:mysql://10.0.0.5:3306/fperk"
  user: "fperk"
  password: "secret"
```

Create the database first; FPerk creates its table on the first start of the first server:

```sql
CREATE DATABASE fperk CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

See [[Database]] for the full reference.

## 2. Keep `perk.yml` and `skill.yml` identical

States are stored by perk **id** — the key in `perk.yml`. A server that does not know an id logs it as
unknown on join and ignores it, so the player silently loses the perk while they are there.

Copy `perk.yml` and `skill.yml` to every server, and keep them in sync on every change. The rest of the
configuration may differ freely per server: `gui/mainGui.yml`, `config.yml` and the language files are
local, so a lobby can show a different menu, or a different language, over the same perk set.

## 3. Install LuckPerms in MySQL mode too

FPerk reads the perk quota (`fperk.maxperk`) and the perk permissions from LuckPerms. If LuckPerms is
not itself sharing its data across your network, a player's quota changes from one server to the next.
See the [LuckPerms multi-server guide](https://luckperms.net/wiki/Storage-types).

## 4. Nothing else

No BungeeCord-side plugin, no configuration on the proxy.

## What happens on a server switch

1. The player quits server A. FPerk drops its local timers for them; the database row keeps
   `isEnabled` as it was.
2. The player joins server B. FPerk reads their rows and re-applies every perk that is enabled **and**
   whose permission they still hold. A timed perk gets its remaining duration rescheduled; one whose
   duration has run out is turned off and the change is written back.
3. A perk they no longer have the permission for is turned off rather than restored — handy when a rank
   expires while they are away.

Perks enabled by a player who is not connected to *this* server are still visible to addons, through
`isActive(UUID)`. See
[[Creating Addon Skills|Creating-Addon-Skills#passive-behaviour-listening-to-events]].

## Caveats

- **A perk toggled on server A is not pushed to server B live.** State is read on join, so a player
  connected to two servers at once — which should not happen behind a proxy — would see divergence, and
  the last write wins.
- **`/perk admin reload` is per server.** Run it on each backend, or reload from your proxy's console
  wrapper if you have one.
- **Timed perks keep running down while the player is offline**, since the remaining duration is
  computed from the stored activation date rather than from time actually spent in game. That is
  deliberate: otherwise a player could bank a duration by disconnecting.
- **Give each server its own SQLite file if you use SQLite anyway.** Pointing several servers at the
  same `.db` path over a shared filesystem does not work and will lose writes.
