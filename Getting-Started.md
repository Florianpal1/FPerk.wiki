# Getting Started

Building a perk from scratch, end to end. The example: a **Miner** perk that auto-smelts ore and gives
Haste II for 10 minutes.

Assumes FPerk is installed and running — see [[Installation]].

## The model in one paragraph

A **skill** is one behaviour, declared in `skill.yml`. A **perk** is what the player toggles in the
menu, declared in `perk.yml`, and it references one or more skills. So you always write the skills
first, then the perk that bundles them.

## 1. Declare the skills

In `plugins/FPerk/skill.yml`, add two entries. The keys (`auto_smelt`, `haste`) are the ids you will
reference next:

```yaml
skills:
  # ... existing entries ...

  "auto_smelt":
    displayName:
      - "&6Ore smelted on mining"
    type: AUTO_SMELT
    effect: ""
    level: 1

  "haste":
    displayName:
      - "&eHaste II"
    type: EFFECT
    effect: "fast_digging"
    level: 2
```

`type` picks the behaviour — see [[Skill Types]] for the full list. `AUTO_SMELT` needs no parameter;
`EFFECT` reads the potion name from `effect` and the level from `level`.

The `displayName` lines are what players see in the perk's lore, each wrapped in the `skillFormat` of
`gui/mainGui.yml` (`"- {DisplayName}"` by default) — so put the wording and the colours here, and the
shared prefix there.

## 2. Declare the perk

In `plugins/FPerk/perk.yml`:

```yaml
perks:
  # ... existing entries ...

  "miner":
    displayName: "&6Miner"
    material: "DIAMOND_PICKAXE"
    skills:
      - "auto_smelt"
      - "haste"
    delais: 900000       # 15 minutes from activation, in MILLISECONDS
    ignoreDelais: false
    time: 600            # 10 minutes of duration, in SECONDS
    persistant: false
    permission: "fperk.miner"
```

> The two units differ: `delais` is in **milliseconds**, `time` is in **seconds**.
>
> `delais` counts from the **activation**, so 15 minutes here means the perk becomes available again 5
> minutes after the 10-minute duration ran out. A `delais` below `time` × 1000 would have no visible
> effect at all. See [[Perks]].

## 3. Reload

```
/perk admin reload
```

Watch the console. A wrong `type`, an unknown material or a missing skill id is reported there.

## 4. Grant the permission

```
/lp group default permission set fperk.miner true
```

## 5. Grant a quota — the step everyone forgets

A player with no `fperk.maxperk` metadata cannot enable **anything**, whatever their permissions:

```
/lp group default meta set fperk.maxperk 3
```

Three perks at a time. See [[Player limit]].

## 6. Try it

Run `/perk`. The Miner icon should be there, showing *Disabled* and the two skill lines. Click it: the
lore switches to *Enabled*, you get Haste II, and mined ore drops ingots. Ten minutes later it turns
itself off, and five minutes after that you may turn it on again.

---

## Choosing `persistant`

The perk above is timed — a bonus the player spends. Some behaviours make no sense on a timer, because
the player cannot predict when they will need them: keeping their inventory on death, a totem effect,
auto-replanting. Those want `persistant: true`, which makes `time` irrelevant:

```yaml
  "keep_inventory":
    displayName: "&eKeep Inventory"
    material: "CHEST"
    skills:
      - "keep_inventory"
    delais: 0
    ignoreDelais: true
    time: 0              # ignored when persistant
    persistant: true
    permission: "fperk.keep_inventory"
```

They still count against the player's quota while enabled, which is the point: the player chooses what
to keep on.

## Where to go next

| I want to… | Page |
|---|---|
| Know every option of a perk | [[Perks]] |
| See every available behaviour | [[Skill Types]] |
| Rearrange the menu, change the icons | [[GUI Customization]] |
| Translate or reword the messages | [[Messages and Translations]] |
| Share perks across several servers | [[BungeeCord Setup]] |
| Add a behaviour FPerk does not have | [[Creating Addon Skills]] |
