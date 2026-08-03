# `database.yml`

Where FPerk stores which perks each player has enabled.

> `database.yml` is **not** reloaded by `/perk admin reload`. The connection is opened at startup —
> restart the server after editing it.

## SQLite — single server

The default. Nothing to install, the file is created on first start.

```yaml
database:
  type: SQLite
  url: "jdbc:sqlite:plugins/FPerk/database.db"
  user: "root"
  password: ""
```

`user` and `password` are ignored by SQLite but must stay present.

## MySQL / MariaDB — multi-server

Required as soon as several servers must share perk states. See [[BungeeCord Setup]].

```yaml
database:
  type: MySQL
  url: "jdbc:mysql://localhost:3306/fperk"
  user: "fperk"
  password: "secret"
```

Use `type: MySQL` for MariaDB too, with the same `jdbc:mysql://` URL.

Create the database beforehand; FPerk creates its table but not the schema:

```sql
CREATE DATABASE fperk CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

## Options

| Option | Values | Description |
|---|---|---|
| `database.type` | `SQLite` or `MySQL` | **Case sensitive** — spell it exactly like that. An unknown value stops the plugin from loading. Defaults to `MySQL` when the key is missing. |
| `database.url` | JDBC URL | `jdbc:sqlite:<path>` or `jdbc:mysql://<host>:<port>/<database>` |
| `database.user` | String | Ignored by SQLite. |
| `database.password` | String | Ignored by SQLite. |

A connection failure at startup is logged as `SEVERE` and **disables the plugin** — check the console
first if `/perk` reports an unknown command.

## Table

FPerk creates `fperk_playerperk` on startup and never migrates it.

| Column | Type | Contents |
|---|---|---|
| `id` | INTEGER, primary key, auto increment | |
| `playerUUID` | VARCHAR(36) | Player UUID |
| `perk` | VARCHAR(36) | The perk **id**, i.e. the key used in `perk.yml` |
| `lastEnabled` | LONG | Unix timestamp in milliseconds of the last activation. The cooldown and the remaining duration of a timed perk are both measured from it. |
| `isEnabled` | TINYINT(1) | Current state |

Consequences worth knowing:

- A row is created the first time a player activates a perk, and then only updated. Nothing is ever
  deleted, including for perks removed from `perk.yml` — those are logged as unknown and ignored on
  join.
- Renaming a key in `perk.yml` orphans its rows. To carry the state over, rename it in the table too:
  ```sql
  UPDATE fperk_playerperk SET perk = 'new_id' WHERE perk = 'old_id';
  ```
- To wipe every player's state, truncate the table with the server stopped:
  ```sql
  TRUNCATE TABLE fperk_playerperk;
  ```
- `perk` is capped at 36 characters, so keep perk ids shorter than that.

## Migrating from SQLite to MySQL

1. Stop every server.
2. Let FPerk create `fperk_playerperk` in MySQL — start once with the MySQL configuration, then stop.
3. Copy the rows over, for instance by exporting `plugins/FPerk/database.db` with
   `sqlite3 database.db ".mode insert fperk_playerperk" "SELECT * FROM fperk_playerperk;"` and replaying
   the statements against MySQL.
4. Start the servers.
