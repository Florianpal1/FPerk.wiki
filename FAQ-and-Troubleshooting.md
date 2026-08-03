# FAQ and Troubleshooting

## Table of contents

- [Nothing can be enabled](#nothing-can-be-enabled)
- [Console messages](#console-messages)
- [The plugin does not load](#the-plugin-does-not-load)
- [The menu](#the-menu)
- [Perks and durations](#perks-and-durations)
- [Messages](#messages)
- [Known limitations](#known-limitations)

---

## Nothing can be enabled

**Every click answers "You have reached the maximum number of perks simultaneously".**

The player has no `fperk.maxperk` metadata. Without it FPerk uses `-1`, which refuses everything:

```
/lp group default meta set fperk.maxperk 3
```

This is the single most common installation problem. See [[Player limit]].

**A specific perk answers "You do not have permission".**

The player lacks the `permission` declared on that perk in `perk.yml`. Note that `fperk.show` only
opens the menu; each perk needs its own permission.

---

## Console messages

**`The perk 'x' uses the skill type 'Y', which no plugin provides. It is ignored. Known types: [...]`**

The `type` in `skill.yml` matches no registered handler. Check the spelling against [[Skill Types]] —
the message lists every id actually available. If `Y` comes from an addon, check that the addon
enabled: it prints `Skill 'Y' registered by MyAddon` on success.

**`The perk 'x' uses the skill type '<missing skill entry>'`**

`x` lists a skill id under `skills:` that has no entry in `skill.yml`. The other skills of the perk still
apply.

**`Error : PlaceholderAPI not found !`**

Harmless, and mislabelled as an error. PlaceholderAPI is optional and FPerk exposes no placeholders yet
— the `fperk` expansion is registered but returns nothing. Ignore it, or install PlaceholderAPI to
silence it.

**`The skill 'Y' provided by SomePlugin failed during onEnable()`**

An addon's handler threw. FPerk catches it, skips that skill and applies the rest of the perk. Report it
to the addon author with the stack trace that follows.

**`java.lang.IllegalStateException: The skill type 'Y' is already provided by ...`**

Two addons claim the same skill id. See
[[Creating Addon Skills|Creating-Addon-Skills#rules-and-gotchas]].

---

## The plugin does not load

**`/perk` says unknown command, and FPerk is not in `/plugins`.**

Read the startup log from the top. The usual causes:

| Cause | Log line |
|---|---|
| LuckPerms missing | `Unknown/missing dependency plugins: [LuckPerms]` |
| Database unreachable | a `SEVERE` line with the JDBC error, then FPerk disables itself |
| A bad material name | `IllegalArgumentException: No enum constant org.bukkit.Material.XXX` |
| A bad `database.type` | `No enum constant ...SQLType.mysql` — the value is case sensitive, write `MySQL` or `SQLite` |
| Java too old | `UnsupportedClassVersionError` — FPerk needs Java 16+ |

**A material name that used to work now fails.** Material names change between Minecraft versions. Check
the [Material list](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html) for your version.

---

## The menu

**The "next page" arrow does nothing.**

Its `replacement.material` is the same as its `material`. FPerk compares the two to know whether the
arrow is active, so they must differ — use `AIR` for the replacement. See
[[GUI Customization|GUI-Customization#utility-next-and-utility-previous]].

**A lore line disappeared and was replaced by the skill list.**

Any `perk.description` line *containing* the substring `skills` is treated as the `{skills}` placeholder.
Reword the line — `"Abilities :"` instead of `"Your skills :"`.

**Colour codes show up literally in the window title.**

Expected: `gui.name` is applied before FPerk's colour formatting and cannot be coloured. Colours work
everywhere else.

**Custom heads show as a plain Steve head.**

`texture` requires Paper. On Spigot the texture is skipped.

**The menu is in French although `lang: "en"`.**

The close, information and reset buttons come from `gui/mainGui.yml`, not from the language files, so
`lang:` has no effect on them. Defaults generated before 1.2.6 were French — translate them in place, or
move the file aside and restart to get the current English default.

**Editing `gui/mainGui.yml` changed nothing.**

Run `/perk admin reload`, then reopen the menu — an already-open inventory keeps the old layout.

---

## Perks and durations

**A perk lasts far longer than configured.**

`time` is in **seconds**. Files generated before 1.2.6 carry an `# In MilliSeconds` comment on that line
which was wrong: `time: 500` is 500 seconds, i.e. 8 minutes and 20 seconds. `delais`, on the other hand,
really is in milliseconds. See [[Perks]].

**A perk expires immediately, or turns off on join.**

For a non-persistent perk, FPerk recomputes the remaining duration from the activation date, so a
duration keeps running down while the player is offline — by design, otherwise disconnecting would bank
it. If the perk should never expire, set `persistant: true`, which makes `time` irrelevant.

Installations that ran a version before 1.2.6 may hold stale activation dates, written when the row was
last touched rather than at activation. Those rows correct themselves the next time the perk is toggled.

**A perk can be re-enabled straight after it expired, despite `delais`.**

The cooldown runs from the perk's last **activation**, not from when it turned off, so a `delais` shorter
than `time` has already elapsed by the time the perk expires. Set `delais` above `time` × 1000 — see
[[Perks|Perks#delais]].

**A player lost a perk that was enabled.**

Their `permission` for it was revoked. On join and respawn, an enabled perk without its permission is
turned off and the change persisted.

**A perk vanished from a player's list after a rename.**

States are stored by perk id, so renaming the key in `perk.yml` orphans the rows. Rename it in the
database too — see [[Database|Database#table]].

**`RESET_ALL` removed potion effects from another plugin.**

Expected: the button clears *all* of the player's active potion effects, not only FPerk's, and resets
flight and flight speed.

---

## Messages

**A message shows a raw key like `fperk.databaseerror`.**

The key is missing from your language file. `databaseerror` was absent from the files shipped before
1.2.6, and existing files are never overwritten — add it by hand. See
[[Messages and Translations|Messages-and-Translations#if-you-upgraded-from-an-older-version]].

**The literal text `{NewStatus}` appears in chat.**

Fixed in 1.2.6. On earlier versions the code substituted `{Status}` while the language files wrote
`{NewStatus}`; either upgrade, or rename the placeholder in your file to `{Status}`.

**Editing `lang_en.yml` changed nothing.**

Language files are only read at startup. `/perk admin reload` does not reload them — restart the server.

**`{#RRGGBB}` shows up literally in chat.**

Hex colours only work in the GUI files. Use `&` codes in chat messages.

---

## Known limitations

Current behaviour, worth knowing before you design around it. Track them on the
[issue tracker](https://github.com/Florianpal1/FPerk/issues).

- **The cooldown runs from the activation, not from the deactivation.** `delais` shorter than `time` has
  already elapsed by the time a perk expires. Size it against the duration.
- **`bannedWorld` does nothing.** Not read by the plugin — perks cannot be restricted per world; use a
  per-world permission plugin. Removed from the default `perk.yml` in 1.2.6, ignored if still in yours.
- **One skill line format for the whole menu.** `skillFormat` applies to every skill of every perk;
  per-skill formatting has to go in `displayName`.
- **No live cross-server sync.** Perk state is read on join, not pushed. See [[BungeeCord Setup]].
- **One language per server.** Messages do not follow the player's client locale.
- **PlaceholderAPI exposes nothing yet.** The expansion is registered but returns no placeholders.
