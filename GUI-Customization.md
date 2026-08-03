# GUI Customization — `gui/mainGui.yml`

Everything in the `/perk` menu is configurable: size, title, which slots hold perks, which hold
decoration, the pagination arrows, the close button and the "disable everything" button.

Reloaded by `/perk admin reload`. Menus already open keep the old layout until they are reopened.

## Table of contents

- [Overall shape](#overall-shape)
- [The perk icon](#the-perk-icon)
- [Slots](#slots)
- [`utility: perk`](#utility-perk)
- [`utility: barrier`](#utility-barrier)
- [`utility: next` and `utility: previous`](#utility-next-and-utility-previous)
- [`utility: close`](#utility-close)
- [`utility: action`](#utility-action)
- [Custom heads](#custom-heads)
- [Placeholders](#placeholders)
- [Colours](#colours)
- [Gotchas](#gotchas)

---

## Overall shape

```yaml
gui:
  size: 45
  name: "Perk (Page {Page}/{TotalPage})"
```

| Option | Description |
|---|---|
| `gui.size` | Number of slots. Must be a multiple of 9, between 9 and 54. |
| `gui.name` | Inventory title. Supports `{Page}` and `{TotalPage}` only, and **no colour codes** — Minecraft inventory titles are set before FPerk's colour formatting runs. |

Slot indexes run from `0` to `size - 1`, left to right then top to bottom.

## The perk icon

Separate from the slots: this describes what a perk *looks like*, wherever it lands.

```yaml
skillFormat: "- {DisplayName}"
perk:
  title: "&3Perk: &a{Name}"
  description:
    - "&3Name: &a{Name}"
    - "Is Enabled : &a{IsEnabled}"
    - "Skills :"
    - "{skills}"
```

| Option | Description |
|---|---|
| `perk.title` | Item name. Placeholders: `{Name}`, `{Page}`, `{TotalPage}`. |
| `perk.description` | Lore lines. Placeholders: `{Name}`, `{IsEnabled}`, `{skills}`, `{Page}`, `{TotalPage}`. |
| `skillFormat` | Wraps each skill line inserted by `{skills}`. Placeholder: `{DisplayName}`. Leave it empty to insert the `displayName` lines verbatim. |

The material comes from the perk itself (`material` in [[perk.yml|Perks]]), not from this file.

`{IsEnabled}` expands to `status.enabled` / `status.disabled` from [[Configuration]].

`{skills}` expands to every `displayName` line of every skill the perk carries, one lore line each, each
run through `skillFormat`. So the shared prefix belongs in `skillFormat`, and the wording in
`displayName`:

```yaml
# gui/mainGui.yml
skillFormat: "&7- {DisplayName}"
```

```yaml
# skill.yml
  "fly":
    displayName:
      - "&bFlight"
```

gives the lore line `- Flight`. To take full control per skill instead, blank the format and write the
whole line in `displayName`:

```yaml
skillFormat: ""
```

> Upgrading from a version before 1.2.6? `skillFormat` used to be ignored, so a `displayName` that
> already carries its own prefix now gets the format's prefix on top. Either strip the prefix from your
> skills, or blank `skillFormat`.

## Slots

Every entry under `block` is one slot, keyed by its index, and `utility` says what it does:

| `utility` | Purpose |
|---|---|
| `perk` | Holds one perk from the list. |
| `barrier` | Decoration. Not clickable. |
| `next` | Next page. |
| `previous` | Previous page. |
| `close` | Closes the menu. |
| `action` | Runs an action, see below. |

Any slot with no entry stays empty. A slot with an unknown `utility` is ignored.

Except for `perk`, every block takes the same four fields:

```yaml
  '44':
    utility: close
    material: BARRIER
    title: "&cClose"
    description:
      - "&7Click here to close the menu"
```

| Field | Required | Description |
|---|:---:|---|
| `material` | yes | Bukkit material name, upper case. An invalid name aborts the loading of the file. |
| `title` | yes | Item name. |
| `description` | yes | Lore lines. Use `description: {}` for none. |
| `texture` | no | Base64 head texture, only with `material: PLAYER_HEAD`. |

### `utility: perk`

Needs nothing else — the icon comes from the perk:

```yaml
  '10':
    utility: perk
```

The **number** of `perk` slots is the page size. Declare 21 of them and 21 perks show per page; the
`{TotalPage}` count and the arrows follow automatically. Perks fill these slots in the order they are
declared in `perk.yml`, following ascending slot index.

At least one `perk` slot is required. With none, the menu cannot compute its pagination.

### `utility: barrier`

Pure decoration — filler panes, an information item. Clicks are cancelled.

```yaml
  '40':
    utility: barrier
    material: NETHER_STAR
    title: "&eInformation"
    description:
      - "&7You have &a{ActivatedPerk}&7 perks enabled"
```

To leave a visible hole, use `material: AIR`.

### `utility: next` and `utility: previous`

These take an extra `replacement` block, shown instead of the button when there is no page to go to:

```yaml
  '41':
    utility: next
    material: ARROW
    title: "&5Next Page"
    description:
      - "&eClick here to go to the next page"
    replacement:
      material: AIR
      title: "-"
      description: {}
```

`replacement` needs `material`, `title` and `description`, and accepts `texture`. It is **required**
for `next` and `previous` — the file fails to load without it.

> **The `replacement` material must differ from the button material.** The click handler compares the
> two to decide whether the arrow is currently active; if both are `ARROW`, the next-page button does
> nothing. Use `AIR`, or a greyed-out item.

### `utility: close`

Closes the menu on click.

### `utility: action`

Runs a named action. One `type` exists today:

```yaml
  '43':
    utility: action
    material: TNT
    type: RESET_ALL
    title: "&cDisable all your perks"
    description:
      - "&7Turns every perk off at once"
```

| `type` | Effect |
|---|---|
| `RESET_ALL` | Turns off every perk of the player, closes the menu, clears their potion effects, and resets flight and flight speed. Addon skills are notified through `onDisable` first, so they can undo their own changes. |

`type` is required on an `action` block, and an unknown value aborts the loading of the file.

> `RESET_ALL` removes **all** of the player's active potion effects, including those granted by other
> plugins, not only the ones FPerk applied.

## Custom heads

Set `material: PLAYER_HEAD` and paste the base64 `textures` value in `texture` — the "Value" field on
sites like [minecraft-heads.com](https://minecraft-heads.com):

```yaml
  '40':
    utility: barrier
    material: PLAYER_HEAD
    texture: "eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly8uLi4ifX19"
    title: "&eInformation"
    description: {}
```

Requires **Paper**. On Spigot the texture is skipped and a plain head is shown.

Perk icons use the `texture` field of their own entry in [[perk.yml|Perks]] instead.

## Placeholders

Which placeholder works where:

| Placeholder | `gui.name` | `perk.title` / `perk.description` | `block.*.title` / `.description` |
|---|:---:|:---:|:---:|
| `{Page}` | ✔ | ✔ | |
| `{TotalPage}` | ✔ | ✔ | |
| `{Name}` | | ✔ | |
| `{IsEnabled}` | | ✔ | |
| `{skills}` | | ✔ (description only) | |
| `{ActivatedPerk}` | | | ✔ |

`{ActivatedPerk}` is the number of perks the player currently has enabled.

## Colours

Both notations work everywhere **except in `gui.name`**:

- Legacy codes: `&a`, `&c`, `&l`…
- Hex colours: `{#RRGGBB}`, for instance `{#ff8800}Orange`.

## Gotchas

- **Don't write the word "skills" in a lore line unless you mean the placeholder.** A
  `perk.description` line is treated as the skills line as soon as it *contains* the substring
  `skills` — so `"Your skills:"` is replaced by the skill list instead of being shown as a header.
  Keep the header on its own line, as the default file does:
  ```yaml
      - "Skills :"     # header, no lowercase "skills"
      - "{skills}"     # the list
  ```
  `{IsEnabled}` is also left unexpanded on such a line.
- **A slot may only have one role.** Two entries for the same index are read in file order and the last
  one to be registered wins on click.
- **`gui.size` must cover your highest slot.** A block at index 50 in a 45-slot menu throws at open
  time.
- **Button labels are not part of the language files.** The close, information and reset buttons are
  configured here, so switching `lang:` does not translate them — translate them in this file. Files
  generated before 1.2.6 have French labels regardless of `lang:`; the current default is English.
