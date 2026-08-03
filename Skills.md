# `skill.yml`

A skill is one behaviour: flying, a potion effect, keeping your inventory. Skills are never toggled
directly — a [[perk|Perks]] references them by id and applies them all at once.

```yaml
skills:
  "fly":
    displayName:
      - "Fly"
    type: FLY
    effect: ""
    level: 1
```

The key (`fly`) is the id you list under `skills:` in `perk.yml`.

## Options

| Option | Type | Description |
|---|---|---|
| `displayName` | list of Strings | Lines added to the perk's lore in the GUI. Colour codes supported. |
| `type` | String | Which behaviour to apply. See [[Skill Types]]. Case insensitive, surrounding spaces ignored. |
| `effect` | String | Free-form parameter. For `type: EFFECT`, the potion effect name. |
| `level` | number | Free-form parameter, read as a **decimal** — `0.5` and `2.5` are valid. For `type: EFFECT`, the amplifier. |

`effect` and `level` mean whatever the skill type decides. The two builtins that use them are `EFFECT`
(potion name + amplifier) and `FLY_SPEED` (`level` = flight speed). An addon may read them for anything
— see [[Creating Addon Skills|Creating-Addon-Skills#skillcontext]]. Leave them at `""` and `1` for the
types that ignore them.

## Potion effects

With `type: EFFECT`, `effect` takes a Bukkit
[PotionEffectType](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/potion/PotionEffectType.html)
name, in lower or upper case:

```yaml
  "regeneration":
    displayName:
      - "&aRegeneration II"
    type: EFFECT
    effect: "regeneration"
    level: 2

  "night_vision":
    displayName:
      - "&9Night Vision"
    type: EFFECT
    effect: "night_vision"
    level: 1
```

`level` is the level as a player reads it: `1` is the plain effect, `2` is the `II` variant.

Instantaneous effects such as `instant_heal` fire once on activation. Pair them with a short `time` in
`perk.yml`, or with `persistant: true` if you only want the one-shot heal.

## Where the display name shows up

The `displayName` lines of every skill of a perk are inserted into the perk's lore, at the position of
the `{skills}` placeholder. A perk bundling three skills shows all three descriptions.

Each line is wrapped in the `skillFormat` of `gui/mainGui.yml`, `"- {DisplayName}"` by default — so keep
the shared prefix there and only the wording here. See
[[GUI Customization|GUI-Customization#the-perk-icon]].

## Bundling several skills

Nothing stops a perk from combining skills, builtin and addon ones alike:

```yaml
# skill.yml
skills:
  "fly":
    displayName: ["&bFlight"]
    type: FLY
    effect: ""
    level: 1
  "fly_speed":
    displayName: ["&bDouble flight speed"]
    type: FLY_SPEED
    effect: ""
    level: 0.2
  "no_fall":
    displayName: ["&bNo fall damage"]
    type: BROKEN_FALL
    effect: ""
    level: 1
```

```yaml
# perk.yml
perks:
  "aviator":
    displayName: "&bAviator"
    material: "ELYTRA"
    skills:
      - "fly"
      - "fly_speed"
      - "no_fall"
    delais: 0
    ignoreDelais: true
    time: 600
    persistant: false
    permission: "fperk.aviator"
```

`FLY_SPEED` needs `FLY` to have any effect, which is exactly what bundling is for.

## Adding your own types

The `type` field is deliberately free-form: it is resolved against the registry at activation time, so
a plugin can add its own behaviours and server owners use them like builtins. See
[[Creating Addon Skills]].
