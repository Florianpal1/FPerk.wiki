# Config.yml

```
lang: "en"

status:
  enabled: "&2Enabled"
  disabled: "&cDisabled"
```

## Lang
Values : en or fr <br/>
Default : en <br/>
Description : Define language of lang file <br/>

## Status.enabled
Values : String <br/>
Default : &2Enabled <br/>
Description : Define the status of a perk <br/>

## Status.disabled
Values : String <br/>
Default : &cDisabled <br/>
Description : Define the status of a perk <br/>


# Database.yml

## For SQLite
    database:
      type: SQLite
      url: "jdbc:sqlite:database.db"
      user: "root"
      password: ""

## For Mysql
    database:
      type: MySQL
      url: "jdbc:mysql://localhost:3306/test"
      user: "root"
      password: ""

# perk.yml

Example 
```
  "fly":
    displayName: "Fly" # DisplayName in gui
    material: "ELYTRA" # Item in gui
    skills: # Skills (see skill.yml)
      - "fly" 
    delais: 500 # In MilliSeconds, Time between each activation
    ignoreDelais: true # Ignore time between earch activation
    time: 500 # In MilliSeconds # activation time
    persistant: false # Ignore time
    permission: "fperk.fly" # Permission
    bannedWorld: []

```

# skill.yml

Example 
```
  "heal":
    displayName:
     - "Heal" # DisplayName/Description in gui
    type: EFFECT # type of skill
    effect: "instant_heal" # effect only if is EFFECT type
    level: 1 # level, only on effect
```

type available: 
- FLY # keep fly
- KEEP_INVENTORY # keep inventory
- KEEP_EXPERIENCE # keep experience
- EFFECT # add effect to player
- PACIFICATION # mobs no longer attack the player
- ANTI_PHANTOM # phantom no longer attack the player
- FLY_SPEED # add fly speed. need fly
- AUTO_SMELT # Auto smelt ore
- ANTI_KNOCKBACK # No knockback
- CURE_EFFECT # remove all negative effect
- SECOND_CHANCE # totem
- BROKEN_FALL # Remove fall damage
- VACCUM # sucks up items around the player