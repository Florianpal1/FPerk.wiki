# Config.yml

```
lang: "en"

status:
  activated: "&2Enabled"
  desactived: "&cDisabled"
```

## Lang
Values : en or fr <br/>
Default : en <br/>
Description : Define language of lang file <br/>

## Status.activated
Values : String <br/>
Default : &2Enabled <br/>
Description : Define the status of a perk <br/>

## Status.desactived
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
