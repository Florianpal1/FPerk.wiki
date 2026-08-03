# Skill Types

The values accepted by the `type` field of [[skill.yml|Skills]]. This page is the reference — other
pages link here rather than repeating the list.

Ids are case insensitive and trimmed, so `FLY`, `fly` and `Fly ` all resolve to the same handler.

## Builtin types

| Type | Uses `effect` | Uses `level` | Description |
|---|:---:|:---:|---|
| `FLY` | | | Lets the player fly. |
| `FLY_SPEED` | | ✔ | Sets the flight speed to `level`. Needs `FLY` on the same perk to be noticeable. |
| `EFFECT` | ✔ | ✔ | Applies the potion effect named in `effect`, at amplifier `level`. |
| `KEEP_INVENTORY` | | | The player keeps their inventory on death. |
| `KEEP_EXPERIENCE` | | | The player keeps their experience on death. |
| `PACIFICATION` | | | Hostile mobs stop targeting the player. |
| `ANTI_PHANTOM` | | | Phantoms stop targeting the player. |
| `HARVEST` | | | Replants a crop after harvesting it. |
| `AUTO_SMELT` | | | Drops the smelted ingot instead of the raw ore. |
| `ANTI_KNOCKBACK` | | | Prevents knockback. |
| `CURE_EFFECT` | | | Removes the player's negative effects. |
| `SECOND_CHANCE` | | | Acts as a totem of undying, consumed on use. |
| `BROKEN_FALL` | | | Removes fall damage. |
| `VACCUM` | | | Automatically picks up nearby items. |

`VACCUM` is spelled that way on purpose — the historical spelling is kept so existing configurations
keep working.

The types that use neither `effect` nor `level` still need the keys present in `skill.yml`; give them
`""` and `1`.

## Which ones want `persistant: true`

Death- and event-driven skills are usually wrong on a timer, because the player has no way to predict
when they will need them. Prefer `persistant: true` on the perks carrying `KEEP_INVENTORY`,
`KEEP_EXPERIENCE`, `SECOND_CHANCE`, `HARVEST`, `AUTO_SMELT` and `VACCUM`.

Timed perks (`persistant: false`) fit `FLY`, `EFFECT`, `PACIFICATION` and the like — they grant an
advantage the player consumes on demand.

## Addon types

Plugins can register their own types, which then behave exactly like the builtins in `skill.yml`. Every
builtin above is itself registered through the same public API. See [[Creating Addon Skills]].

To find out what is actually registered on your server, put a wrong type in `skill.yml` and reload: the
warning lists every known id.

```
[FPerk] The perk 'x' uses the skill type 'NOPE', which no plugin provides. It is ignored.
        Known types: [FLY, FLY_SPEED, EFFECT, ...]
```
