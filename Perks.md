# `perk.yml`

A perk is an entry in the `/perk` menu: an icon, a permission, a duration, a cooldown, and the list of
[[Skills|Skills]] it applies.

```yaml
perks:
  "fly":
    displayName: "Fly"
    material: "ELYTRA"
    skills:
      - "fly"
    delais: 30000
    ignoreDelais: false
    time: 300
    persistant: false
    permission: "fperk.fly"
```

The key (`fly` here) is the perk id. It is what gets stored in the database, so renaming a key orphans
the rows that referenced it — the old id is then logged as unknown on join and ignored.

Perks appear in the menu in the order they are declared.

---

## ⚠️ `delais` and `time` do not use the same unit

| Field | Unit |
|---|---|
| `delais` | **milliseconds** |
| `time` | **seconds** |

The default `perk.yml` shipped with the plugin uses `time: 500` with a `# In MilliSeconds` comment.
That comment is wrong: the value is read as **500 seconds**, i.e. a little over 8 minutes. Adjust your
own files accordingly.

---

## Options

| Option | Type | Required | Description |
|---|---|:---:|---|
| `displayName` | String | yes | Name shown on the icon, through the `{Name}` placeholder. Colour codes supported. |
| `material` | [Material](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html) name | yes | The icon. Must match a Bukkit material for your server version, exactly and in upper case. An invalid name aborts the loading of `perk.yml`. |
| `skills` | list of skill ids | yes | Ids declared in `skill.yml`. An id missing from `skill.yml` is logged and skipped; the other skills of the perk still apply. |
| `delais` | int, **ms** | yes | Cooldown before the perk may be turned on again. See below. |
| `ignoreDelais` | boolean | yes | `true` disables the cooldown check entirely. |
| `time` | int, **seconds** | yes | How long the perk stays on. Ignored when `persistant: true`. |
| `persistant` | boolean | yes | `true` = never expires on its own; the player has to turn it off. |
| `permission` | String | yes | Permission needed to toggle the perk, and to keep it. Losing it turns the perk off on the next join or respawn. |
| `permissionBypass` | String | no | Permission that exempts the player from the [[Player limit]]. Unset by default. |
| `texture` | String (base64) | no | Head texture, used only when `material: PLAYER_HEAD`. See below. |

### `permission`

Checked when the icon is clicked, and again on join and respawn. A player whose perk is enabled in the
database but who no longer holds the permission gets it disabled rather than restored — useful when a
rank expires while the player is offline.

### `permissionBypass`

A player holding this permission ignores the `fperk.maxperk` quota **for this perk**. It does not
replace `permission`: both are checked, `permission` to use the perk at all, `permissionBypass` to skip
the quota.

```yaml
    permission: "fperk.fly"
    permissionBypass: "fperk.fly.unlimited"
```

### `time` and `persistant`

- `persistant: false` — the perk expires after `time` seconds. FPerk schedules the expiry, and
  reschedules the remaining time when the player reconnects, so a duration keeps running down while
  the player is away.
- `persistant: true` — `time` is ignored, and no expiry is scheduled. This is the right setting for
  `KEEP_INVENTORY`, `KEEP_EXPERIENCE` or `HARVEST`, which make no sense on a timer.

### `delais`

Minimum wait, in milliseconds, before a perk that is currently off may be turned on. Skipped entirely
when `ignoreDelais: true`, which is what all the shipped defaults do.

The wait is counted from the perk's **last activation**, not from when it was turned off. So a perk with
`time: 600` and `delais: 60000` may be re-enabled 60 seconds after it was switched on — which, since it
stays on for 600 seconds, means immediately after it expires. Set `delais` higher than `time` × 1000 if
you want a real gap between two uses:

```yaml
    time: 600            # 10 minutes on
    delais: 900000       # ...then 5 more minutes before it can be used again
    ignoreDelais: false
```

### `texture`

When `material` is `PLAYER_HEAD`, the icon becomes a custom head built from the base64 `textures`
property — the value sites like [minecraft-heads.com](https://minecraft-heads.com) give you as
"Value".

```yaml
  "vip_fly":
    displayName: "&bVIP Fly"
    material: "PLAYER_HEAD"
    texture: "eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvLi4uIn19fQ=="
```

The field is ignored for every other material. Custom heads require **Paper**; on Spigot the icon
falls back to a plain head.

---

## Removed options

| Option | Status |
|---|---|
| `bannedWorld` | **Not implemented.** Nothing reads it — a perk cannot be restricted per world today. The key was dropped from the default `perk.yml`; if it is still in yours, it is simply ignored. Restrict access with a per-world permission plugin instead. |

---

## A complete example

```yaml
perks:
  # Timed, cooldown-gated flight
  "fly":
    displayName: "&bFly"
    material: "ELYTRA"
    skills:
      - "fly"
      - "fly_speed"
    delais: 60000        # 1 minute of cooldown (ms)
    ignoreDelais: false
    time: 600            # 10 minutes of flight (seconds)
    persistant: false
    permission: "fperk.fly"
    permissionBypass: "fperk.bypass.limit"

  # Permanent, no timer
  "keep_inventory":
    displayName: "&eKeep Inventory"
    material: "CHEST"
    skills:
      - "keep_inventory"
    delais: 0
    ignoreDelais: true
    time: 0              # ignored
    persistant: true
    permission: "fperk.keep_inventory"
```
