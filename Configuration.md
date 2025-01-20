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
    competences: # Competences
      - "fly" 
    delais: 500 # In MilliSeconds, Time between each activation
    ignoreDelais: true # Ignore time between earch activation
    time: 500 # In MilliSeconds # activation time
    persistant: false # Ignore time
    permission: "fperk.fly" # Permission
    bannedWorld: []

```

