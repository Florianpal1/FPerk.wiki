# Commands and Permissions

Every command is a subcommand of `/perk`. Tab completion is available.

| Command | Permission | Description |
|---|---|---|
| `/perk` | `fperk.show` | Opens the perk menu. |
| `/perk help` | — | Lists the commands the sender may use. |
| `/perk modify <perk> <true\|false>` | `fperk.modify` | Turns one of your own perks on or off without opening the menu. |
| `/perk admin toggle <player>` | `fperk.admin.toggle` | Opens another player's menu, to edit their perks. |
| `/perk admin reload` | `fperk.admin.reload` | Reloads the configuration. |

No permission is granted by default: give at least `fperk.show` to your players, plus the per-perk
permissions declared in [[perk.yml|Perks]].

```
/lp group default permission set fperk.show true
/lp group default permission set fperk.fly true
/lp group admin permission set fperk.admin.reload true
```

> Granting `fperk.show` is not enough on its own — a player also needs a perk quota, or every activation
> is refused. See [[Player limit]].

## Notes per command

### `/perk`

Player-only; the console cannot open an inventory. Activating a perk from the menu checks, in order: the
perk's `permission`, the cooldown (`delais`, unless `ignoreDelais`), then the quota
(`fperk.maxperk`, unless the perk's `permissionBypass` applies).

### `/perk modify <perk> <true|false>`

Player-only. `<perk>` is the **id** — the key in `perk.yml` — not the display name. Unknown ids answer
with the `not_found` message.

The second argument is the state you want: `true` enables, `false` disables. Asking for the state the
perk is already in does nothing and simply confirms. It is not a toggle — a script may call it
repeatedly without flipping the perk back and forth.

Same checks as the menu: the perk's own `permission`, the cooldown and the quota all apply. This is not
an admin bypass.

### `/perk admin toggle <player>`

Opens the target's menu in the sender's screen; clicks apply to the target. Useful for support.

The target must be **online** — nothing happens, and no message is sent, for an offline player.

The sender needs `fperk.admin.toggle`, but toggling still enforces the **target's** permissions,
cooldowns and quota.

### `/perk admin reload`

Rereads `config.yml`, `perk.yml`, `skill.yml` and `gui/mainGui.yml`.

Does **not** reread `database.yml` or the language files, and does not re-register skill types — see
[[Configuration|Configuration#what-perk-admin-reload-actually-reloads]]. Player-only.

## Permission reference

| Permission | Grants |
|---|---|
| `fperk.show` | `/perk` |
| `fperk.modify` | `/perk modify` |
| `fperk.admin.toggle` | `/perk admin toggle` |
| `fperk.admin.reload` | `/perk admin reload` |
| *(per perk)* | The `permission` of each entry in [[perk.yml|Perks]], e.g. `fperk.fly`. |
| *(per perk)* | The optional `permissionBypass` of each entry, which waives the [[Player limit]]. |

Perk permissions are re-checked on join and on respawn: a player who loses one has the perk turned off
rather than restored.
