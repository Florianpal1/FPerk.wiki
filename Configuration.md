# Configuration

FPerk splits its configuration across several files, one page each:

| File | Contents |
|---|---|
| `config.yml` | Language and status labels — **this page** |
| `perk.yml` | The perks players toggle → [[Perks]] |
| `skill.yml` | The behaviours perks are made of → [[Skills]] |
| `gui/mainGui.yml` | Layout of the `/perk` menu → [[GUI Customization]] |
| `lang_<code>.yml` | Messages → [[Messages and Translations]] |
| `database.yml` | Storage backend → [[Database]] |

## What `/perk admin reload` actually reloads

| File | Reloaded | Notes |
|---|---|---|
| `config.yml` | Yes | |
| `perk.yml` | Yes | |
| `skill.yml` | Yes | |
| `gui/mainGui.yml` | Yes | Menus already open keep the old layout until reopened. |
| `lang_<code>.yml` | **No** | The message file is read once at startup. Restart to apply. |
| `database.yml` | **No** | The connection is opened at startup. Restart to apply. |

Registered skill types are *not* affected by a reload: addons keep their handlers, and a perk whose
`type` no longer resolves is logged and ignored rather than breaking the reload.

---

# `config.yml`

```yaml
lang: "en"

status:
  enabled: "&2Enabled"
  disabled: "&cDisabled"
```

## `lang`

| | |
|---|---|
| **Type** | String |
| **Default** | `en` |
| **Shipped values** | `en`, `fr` |

Selects the message file. `lang: "fr"` makes FPerk load `lang_fr.yml`, extracting it from the jar on
first start if it is missing.

Any other value works too, provided you create `lang_<value>.yml` in `plugins/FPerk/` yourself — the
jar only contains `en` and `fr`, so nothing can be extracted for an unknown code. See
[[Messages and Translations]].

Changing this value requires a **server restart**, not a reload.

## `status.enabled` / `status.disabled`

| | |
|---|---|
| **Type** | String, colour codes supported |
| **Defaults** | `&2Enabled` / `&cDisabled` |

The two labels substituted into the `{IsEnabled}` placeholder of a perk's lore in the GUI. A perk with
no stored state for the player counts as disabled.

Both `&`-codes and `{#RRGGBB}` hex colours are supported — see
[[Messages and Translations|Messages-and-Translations#colours]].
