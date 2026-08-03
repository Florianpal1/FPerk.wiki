# Creating Addon Skills

FPerk is extensible: any plugin can teach it a new **skill type**, and server owners can then use it
in `skill.yml` exactly like a builtin one.

You never write a perk in Java. A perk stays what it always was — a `perk.yml` entry with an icon, a
permission, a cooldown and a duration. What you provide is the *behaviour* a perk can be built from.

---

## Table of contents

- [The one class you extend](#the-one-class-you-extend)
- [Setting up the project](#setting-up-the-project)
- [A complete addon](#a-complete-addon)
- [Wiring it in the configuration](#wiring-it-in-the-configuration)
- [Lifecycle](#lifecycle)
- [SkillContext](#skillcontext)
- [Passive behaviour: listening to events](#passive-behaviour-listening-to-events)
- [Reading the state of other skills](#reading-the-state-of-other-skills)
- [Rules and gotchas](#rules-and-gotchas)
- [Builtin skill types](#builtin-skill-types)
- [Troubleshooting](#troubleshooting)

> New to the plugin? Read [[Getting Started]] first — it explains the perk/skill split this page builds
> on.

---

## The one class you extend

`fr.florianpal.fperk.api.SkillHandler`. It carries an id — the value written in the `type` field of
`skill.yml` — and three lifecycle methods, all optional:

```java
public class DoubleJumpSkill extends SkillHandler {

    public DoubleJumpSkill() {
        super("DOUBLE_JUMP");
    }

    @Override
    public void onEnable(SkillContext context) {
        context.getPlayer().setAllowFlight(true);
    }

    @Override
    public void onDisable(SkillContext context) {
        context.getPlayer().setAllowFlight(false);
    }
}
```

Register it once, from your `onEnable()`:

```java
FPerk fperk = (FPerk) getServer().getPluginManager().getPlugin("FPerk");
fperk.getSkillRegistry().register(this, new DoubleJumpSkill());
```

That is the whole contract. Your skill now inherits the GUI icon, the permission, the cooldown, the
duration and the activation flow of whatever perk references it.

---

## Setting up the project

### 1. Depend on FPerk

FPerk is not published to Maven Central. Two usual routes:

**JitPack** — works once the version you target exists as a tag on the repository:

```xml
<repositories>
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>

<dependencies>
    <dependency>
        <groupId>com.github.Florianpal1</groupId>
        <artifactId>FPerk</artifactId>
        <version>1.2.6</version>
        <scope>provided</scope>
    </dependency>
</dependencies>
```

**Local install** — install the jar you already run on your server:

```bash
mvn install:install-file \
  -Dfile=FPerk-1.2.6.jar \
  -DgroupId=fr.florianpal -DartifactId=FPerk -Dversion=1.2.6 -Dpackaging=jar
```

```xml
<dependency>
    <groupId>fr.florianpal</groupId>
    <artifactId>FPerk</artifactId>
    <version>1.2.6</version>
    <scope>provided</scope>
</dependency>
```

Always use `provided`: FPerk is on the server already, never shade it into your jar.

### 2. Declare the dependency in `plugin.yml`

```yaml
name: MyFPerkAddon
main: com.example.myaddon.MyAddon
version: 1.0.0
depend: [FPerk]
api-version: 1.16
```

`depend` — not `softdepend` — guarantees FPerk is enabled, and its registry built, before your
`onEnable()` runs.

---

## A complete addon

```java
package com.example.myaddon;

import fr.florianpal.fperk.FPerk;
import fr.florianpal.fperk.api.SkillContext;
import fr.florianpal.fperk.api.SkillHandler;
import org.bukkit.event.EventHandler;
import org.bukkit.event.Listener;
import org.bukkit.event.player.PlayerToggleFlightEvent;
import org.bukkit.plugin.java.JavaPlugin;

public class MyAddon extends JavaPlugin {

    @Override
    public void onEnable() {
        FPerk fperk = (FPerk) getServer().getPluginManager().getPlugin("FPerk");
        fperk.getSkillRegistry().register(this, new DoubleJumpSkill());
    }

    @Override
    public void onDisable() {
        FPerk fperk = (FPerk) getServer().getPluginManager().getPlugin("FPerk");
        if (fperk != null) {
            fperk.getSkillRegistry().unregisterAll(this);
        }
    }
}
```

```java
package com.example.myaddon;

public class DoubleJumpSkill extends SkillHandler implements Listener {

    public DoubleJumpSkill() {
        super("DOUBLE_JUMP");
    }

    @Override
    public void onEnable(SkillContext context) {
        context.getPlayer().setAllowFlight(true);
    }

    @Override
    public void onDisable(SkillContext context) {
        context.getPlayer().setAllowFlight(false);
    }

    @EventHandler
    public void onToggleFlight(PlayerToggleFlightEvent event) {
        if (!isActive(event.getPlayer())) {
            return;
        }

        event.setCancelled(true);
        event.getPlayer().setVelocity(event.getPlayer().getLocation().getDirection().multiply(1.5));
    }
}
```

---

## Wiring it in the configuration

See [[Skills]] and [[Perks]] for the full reference. Server owners declare a skill of your type in
`skill.yml`:

```yaml
skills:
  "double_jump":
    displayName:
      - "&bDouble jump"
    type: DOUBLE_JUMP   # the id you passed to super(...)
    effect: ""
    level: 1
```

then reference it from a perk in `perk.yml`:

```yaml
perks:
  "acrobat":
    displayName: "Acrobat"
    material: "FEATHER"
    skills:
      - "double_jump"
    delais: 500        # cooldown, in MILLISECONDS
    ignoreDelais: true
    time: 120          # duration in SECONDS, ignored when persistant is true
    persistant: false
    permission: "fperk.acrobat"
```

Nothing else is needed. The perk shows up in `/perk`, the permission is enforced, the cooldown is
enforced, and your handler is called when the player toggles it.

A single perk may combine several skills, yours and builtin ones alike. Each handler is called with
its own context.

---

## Lifecycle

| Method | When it runs |
|---|---|
| `onRegister()` | Once, right after registration. `getPlugin()` and `getRegistry()` become available. |
| `onEnable(ctx)` | The player turned the perk on, through the GUI or `/perk`. |
| `onDisable(ctx)` | The perk stopped applying: turned off, duration expired, reset, or the permission was lost. |
| `onRestore(ctx)` | The perk was already on and has to be applied again: join, respawn, server restart. Defaults to `onEnable(ctx)`. |
| `onUnregister()` | The handler was removed, typically when your addon is disabled. |

Override `onRestore` when re-applying differs from a fresh activation — to skip a one-shot animation,
an instant heal, or a message the player already saw:

```java
@Override
public void onRestore(SkillContext context) {
    // no welcome message this time, just the effect
    apply(context.getPlayer());
}
```

Timed perks are handled for you: FPerk schedules the expiry, and reschedules it with the remaining
duration when the player comes back.

---

## SkillContext

Everything the handler needs about the current invocation:

| Accessor | What it gives |
|---|---|
| `getPlayer()` | The player, always online. |
| `getPerk()` | The `perk.yml` entry that carries the skill: id, display name, permission, `getTime()`, `isPersistant()`… |
| `getSkill()` | The `skill.yml` entry that triggered the handler. |
| `getPlayerPerk()` | The stored state for that player: enabled flag, last activation date. |
| `getLevel()` | Shortcut for `getSkill().getLevel()`, a `float`. |
| `getEffect()` | Shortcut for `getSkill().getEffect()`. |

`level` and `effect` are the two free-form fields of `skill.yml`. Builtin skills use them for potion
levels and potion names, but nothing forces that — use them to parametrise your own skill. `level` is
read as a decimal, so fractional values work:

```yaml
  "big_jump":
    displayName: ["&bBig jump"]
    type: DOUBLE_JUMP
    effect: "forward"
    level: 2.5      # jump strength
```

```java
@Override
public void onEnable(SkillContext context) {
    this.strength.put(context.getPlayer().getUniqueId(), context.getLevel());
}
```

---

## Passive behaviour: listening to events

A handler that also implements `org.bukkit.event.Listener` is registered with Bukkit automatically,
**on behalf of your plugin**. You do not call `registerEvents` yourself, and disabling your addon
unhooks the events with it.

Inside an event, `isActive(player)` tells you whether the skill is currently running:

```java
@EventHandler
public void onDamage(EntityDamageEvent event) {
    if (!(event.getEntity() instanceof Player player) || !isActive(player)) {
        return;
    }
    event.setDamage(event.getDamage() / 2);
}
```

`isActive(UUID)` also answers for players who are not connected to this server, using the state
loaded from the database — useful on a BungeeCord setup.

---

## Reading the state of other skills

`fr.florianpal.fperk.api.BuiltinSkills` holds the ids of the skills shipped with FPerk:

```java
if (getRegistry().isActive(player.getUniqueId(), BuiltinSkills.FLY)) {
    // the player is flying thanks to FPerk
}
```

You can also look up another handler, yours or someone else's:

```java
SkillHandler other = getRegistry().get("SOME_OTHER_SKILL");
if (other != null && other.isActive(player)) {
    ...
}
```

---

## Rules and gotchas

- **Ids are unique and case insensitive.** They are normalised to upper case. Registering an id that
  is already taken throws `IllegalStateException` naming the plugin that owns it. Prefix yours if you
  publish an addon (`MYPLUGIN_DOUBLE_JUMP`) to avoid collisions.
- **`onDisable` must be idempotent.** It may be called several times in a row, and it may be called
  without a preceding `onEnable` — for a player who joins without the permission, for instance.
- **Lifecycle methods run on the main thread.** Do your I/O off it, and come back before touching the
  world or the player.
- **Exceptions are caught.** A handler that throws is logged and skipped; the other skills of the
  perk still apply. Do not rely on that for control flow.
- **Unregister on disable.** Call `unregisterAll(this)` in your `onDisable()` if your addon can be
  reloaded at runtime, otherwise a stale handler keeps answering for a class that no longer exists.
- **`/perk admin reload` reloads the configuration, not the handlers.** Your registration survives
  it. Skill types that no longer resolve are logged and ignored. Note that it reloads neither
  `database.yml` nor the language files — see
  [[Configuration|Configuration#what-perk-admin-reload-actually-reloads]].
- **`time` is in seconds**, and is ignored when the perk is `persistant`. `delais` is in
  *milliseconds* — the two fields of `perk.yml` do not share a unit.

---

## Builtin skill types

The full list lives on [[Skill Types]], and the ids are available at runtime through
`fr.florianpal.fperk.api.BuiltinSkills`.

Every one of them is a `SkillHandler` registered through the same `register()` your addon calls — there
is nothing a builtin skill can do that an addon cannot.

---

## Troubleshooting

**`The perk 'x' uses the skill type 'Y', which no plugin provides. It is ignored. Known types: [...]`**
The type in `skill.yml` does not match any registered id. Check the spelling, and check that your
addon really registered — the console prints `Skill 'Y' registered by MyAddon` on success.

**`java.lang.IllegalStateException: The skill type 'Y' is already provided by ...`**
Two handlers claim the same id. Rename yours, prefixed with your plugin name.

**Your `onEnable` never fires.**
The perk has to reference the skill in `perk.yml`, and the skill has to declare your `type` in
`skill.yml`. A skill listed in a perk but missing from `skill.yml` is logged and skipped.

**`NullPointerException` on `getPlugin()` inside your constructor.**
The plugin is injected at registration, not at construction. Use `onRegister()` instead.
