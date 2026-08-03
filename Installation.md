# Installation

## Requirements

| | |
|---|---|
| **Java** | 16 or later |
| **Server** | Bukkit, Spigot, Paper or Purpur, Minecraft 1.16 → 1.21 |
| **[LuckPerms](https://luckperms.net/)** | **Required.** Declared as `depend` in `plugin.yml`; the server refuses to enable FPerk without it. |
| **[Vault](https://www.spigotmc.org/resources/vault.34315/)** | Recommended. |
| **Database** | SQLite (single server, no setup) or MySQL / MariaDB (multi-server). |
| **[PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/)** | Optional. See [[FAQ and Troubleshooting]] about the console message when it is absent. |

Paper is recommended: custom head textures in the GUI are applied through the Paper profile API and
are silently skipped on plain Spigot.

## Steps

1. Download the latest jar from the [releases page](https://github.com/Florianpal1/FPerk/releases) or
   from [Modrinth](https://modrinth.com/plugin/fperk).
2. Drop `FPerk-x.x.x.jar` into `plugins/`.
3. Start the server once. FPerk writes its default files and creates its table.
4. Edit the files (see below), then run `/perk admin reload`.
5. **Grant a perk quota.** Without it no player can enable anything — see [[Player limit]]:
   ```
   /lp group default meta set fperk.maxperk 3
   ```
6. Grant the perk permissions you want, for instance `/lp group default permission set fperk.fly true`.

Continue with **[[Getting Started]]**.

## Generated files

```
plugins/FPerk/
├── config.yml
├── database.yml
├── perk.yml
├── skill.yml
├── lang_en.yml
├── database.db        (SQLite only)
└── gui/
    └── mainGui.yml
```

| File | Contents | Reference |
|---|---|---|
| `config.yml` | Language, status labels | [[Configuration]] |
| `database.yml` | Storage backend | [[Database]] |
| `perk.yml` | The perks players toggle | [[Perks]] |
| `skill.yml` | The behaviours perks are made of | [[Skills]] |
| `lang_en.yml` | Messages | [[Messages and Translations]] |
| `gui/mainGui.yml` | Layout of the `/perk` menu | [[GUI Customization]] |

Only the language file matching `lang:` in `config.yml` is written, and only at startup.

## Upgrading

Replace the jar and restart. FPerk never rewrites a file that already exists, so new options added by
a release do not appear in your existing configuration — check the release notes and add them by hand,
or move a file aside to have the current default regenerated.
