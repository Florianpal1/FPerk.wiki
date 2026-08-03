# FPerk

A 100 % GUI-driven perk plugin for Paper / Spigot servers, with multi-server support through a shared
database.

A **perk** is what a player toggles: an icon in `/perk`, a permission, a duration, a cooldown.
A **skill** is a behaviour a perk is built from — flying, a potion effect, keeping your inventory on
death. One perk may bundle several skills, and plugins can register skill types of their own.

> Documentation for **FPerk 1.2.6**. FPerk **requires** [LuckPerms](https://luckperms.net/) — it reads
> the per-player perk quota from LuckPerms metadata.

## Getting started

- **[[Installation]]** — requirements, files, first start
- **[[Getting Started]]** — build your first perk, step by step

## Configuration

| Page | File | Reloadable with `/perk admin reload` |
|---|---|---|
| [[Configuration]] | `config.yml` | Yes |
| [[Perks]] | `perk.yml` | Yes |
| [[Skills]] | `skill.yml` | Yes |
| [[GUI Customization]] | `gui/mainGui.yml` | Yes |
| [[Messages and Translations]] | `lang_en.yml`, `lang_fr.yml` | **No — restart** |
| [[Database]] | `database.yml` | **No — restart** |

[[Skill Types]] lists every behaviour shipped with the plugin.

## Usage

- **[[Commands and Permissions]]**
- **[[Player limit]]** — capping how many perks a player may enable at once
- **[[BungeeCord Setup]]** — sharing perk states across servers

## Developers

- **[[Creating Addon Skills]]** — add your own skill types from another plugin

## Help

- **[[FAQ and Troubleshooting]]**
