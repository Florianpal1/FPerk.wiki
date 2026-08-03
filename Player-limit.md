# Player limit

How many perks a player may have enabled **at the same time**. The quota comes from LuckPerms
metadata, under the key `fperk.maxperk`.

> ## ⚠️ Without this metadata, no player can enable any perk
>
> When `fperk.maxperk` is absent, FPerk falls back to `-1`, which refuses every activation with the
> `max_perk` message. Setting it is part of installing the plugin, not an optional refinement.
>
> ```
> /lp group default meta set fperk.maxperk 3
> ```

## Setting the quota

On a group:

```
/lp group <group> meta set fperk.maxperk <value>
```

On a single player:

```
/lp user <player> meta set fperk.maxperk <value>
```

The value is the number of perks that may be enabled simultaneously: `3` means three perks at once, and
a fourth activation is refused until one is turned off. `0` blocks everything.

Only **enabled** perks count. A player may own any number of perks and switch between them freely; what
is capped is how many are on at any moment. Permanent perks (`persistant: true`) count while they are
on, just like timed ones.

## How the value is resolved

FPerk reads a single value, LuckPerms' resolved one — it does **not** compute a maximum across the
player's groups itself. When a player inherits `fperk.maxperk` from several places, LuckPerms picks the
winner by node priority: a value set directly on the user beats an inherited one, and among inherited
groups the higher weight wins.

So to give a rank a larger quota, set the meta on that rank and give it a higher weight:

```
/lp group default   meta set fperk.maxperk 2
/lp group vip       meta set fperk.maxperk 5
/lp group vip       setweight 10
```

A player in `vip` then gets 5. If instead you need a player to exceed their rank, set it on the user:

```
/lp user Notch meta set fperk.maxperk 10
```

The value must be a whole number. A non-numeric value makes the activation fail with an error in the
console rather than a clean message.

## Exempting a perk from the quota

A perk may declare `permissionBypass` in [[perk.yml|Perks]]. A player holding that permission ignores
the quota **for that perk** — it can always be enabled, and it still counts towards the total for the
others.

```yaml
  "keep_inventory":
    permission: "fperk.keep_inventory"
    permissionBypass: "fperk.keep_inventory.free"
```

This is the usual way to make a permanent quality-of-life perk not eat into a player's budget of
combat perks.

To lift the limit for a whole rank instead, give that rank a large `fperk.maxperk`.

## Where the check applies

Every activation path enforces it: clicking an icon in the menu, `/perk modify`, and an admin acting
through `/perk admin toggle` — in the last case the **target's** quota is what counts, not the admin's.

Disabling a perk is never blocked, and neither is restoring one on join: a player whose quota was
lowered below what they already have on keeps those perks until they turn them off, and is then held to
the new value.

Related: [[Commands and Permissions]], [[Perks]].
