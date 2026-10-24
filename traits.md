# Horse Traits

Horse traits give mounts special abilities, including fire resistance, temporary speed boosts, water freezing, and protection from fatal damage.

Each horse can have **one trait**. Traits can activate through a key press, work automatically while riding, or respond to events such as jumping or taking damage.

---

## How It Works

Traits are randomly selected when a horse is bred or a new horse item is created without a specified trait. A horse can also receive no trait.

Each offspring receives its own random roll. The parents' traits do not influence the result.

The trait is saved when a horse is despawned into an item and restored when it is spawned again. Spawning and despawning do not reroll the trait.

Other enabled mount types can also carry traits. Jump abilities depend on the mount supporting horse jump controls. See [Mount Types](https://github.com/Luis-GameDev/Minecraft-Better-Horses-Plugin/wiki/config.yml#mount-types) for configuration.

---

# Using Traits

For abilities activated by a key:

1. Ride a horse that has an active trait.
2. Press **F**, or your configured **Swap Item With Offhand** key.
3. Wait for the cooldown before using the ability again.

Hellmare, Dash Boost, Kickback, Ghost Horse, and Revenant Curse use this control. Cooldowns begin when the ability is activated and are tracked per horse.

Fireheart, Feather Hooves, and Frost Hooves apply automatically while riding and moving. Skyburst and Heaven Hooves use the horse's jump controls. Undead responds automatically to fatal damage and can also activate while the horse is unmounted.

---

# Available Traits

The values below are the plugin's default settings. Your server configuration may use different values.

| Trait | Config Key | Activation | Default Chance Setting |
|---|---|---|---|
| [Hellmare](#hellmare) | `hellmare` | F / Swap Hands | `0.005` — 0.5% |
| [Fireheart](#fireheart) | `fireheart` | Passive while riding | `0.01` — 1% |
| [Dash Boost](#dash-boost) | `dashboost` | F / Swap Hands | `0.01` — 1% |
| [Feather Hooves](#feather-hooves) | `featherhooves` | Passive while riding | `0.01` — 1% |
| [Frost Hooves](#frost-hooves) | `frosthooves` | Passive while riding | `0.005` — 0.5% |
| [Kickback](#kickback) | `kickback` | F / Swap Hands | `0.005` — 0.5% |
| [Ghost Horse](#ghost-horse) | `ghosthorse` | F / Swap Hands | `0.005` — 0.5% |
| [Skyburst](#skyburst) | `skyburst` | Horse jump control | `0.003` — 0.3% |
| [Revenant Curse](#revenant-curse) | `revenantcurse` | F / Swap Hands | `0.005` — 0.5% |
| [Undead](#undead) | `undead` | Fatal damage | `0.01` — 1% |
| [Heaven Hooves](#heaven-hooves) | `heavenhooves` | Horse jump control | `0.001` — 0.1% |

> **Note:** These are the configured roll chances. Enabled traits are checked in their configuration order, and selection stops at the first successful roll. Later traits are only checked if earlier rolls fail.

---

## Hellmare

Creates fire around the horse for a short time, leaving a trail as it moves. The horse and rider receive Fire Resistance for the ability's duration.

**Defaults:** 5-second duration, 90-second cooldown, radius `2`.

The flames are normal Minecraft fire. They follow normal fire rules and are not automatically removed when the ability ends.

---

## Fireheart

Refreshes Fire Resistance on the horse and rider while riding and moving, protecting them from fire and lava damage.

This passive trait has no activation key or configured cooldown.

---

## Dash Boost

Temporarily increases the horse's movement speed to **150%** of its normal value. The original speed is restored when the boost ends.

**Defaults:** 10-second duration, 30-second cooldown.

---

## Feather Hooves

Applies **Slow Falling** to the horse and rider while riding and moving, allowing a slower descent from heights.

This passive trait has no activation key or configured cooldown.

---

## Frost Hooves

Turns water beneath the horse into temporary frosted ice while riding and moving, creating a surface to cross water.

**Default radius:** `3`. Created ice is scheduled to return to water after 15 seconds.

This passive trait has no activation key or configured cooldown.

---

## Kickback

Pushes nearby living entities away from the horse. This can affect players and friendly mobs as well as hostile mobs; the rider is excluded.

**Defaults:** radius `4`, knockback strength `6`, 20-second cooldown.

---

## Ghost Horse

Applies **Invisibility** to both the horse and rider for a short time.

**Defaults:** 5-second duration, 30-second cooldown.

---

## Skyburst

Launches nearby living entities upward when the horse lands after a jump. The horse and rider are excluded from the effect.

**Default radius:** `4`. Use the horse's normal jump control to trigger this trait. It has no configured cooldown.

---

## Revenant Curse

Activates a temporary curse. During this time, living entities that directly attack the horse or its mounted rider receive **Blindness IV**, **Nausea IV**, and **Slowness VII** for 1.5 seconds per hit.

**Defaults:** 10-second curse duration, 30-second cooldown.

The retaliation requires a direct attack from a living entity. Projectile hits do not trigger it.

---

## Undead

When a non-skeleton mount takes fatal damage, it transforms into a **Skeleton Horse** with full health instead of dying from that hit.

The transformation preserves its stats, ownership, name, and BetterHorses data. Armor and chest contents are stored for restoration. The skeleton form can still take damage and die.

To restore the original mount, right-click the transformed Skeleton Horse with the configured restoration item in your main hand. One item is consumed, and the mount returns to its original form with full health.

**Default restoration item:** `ENCHANTED_GOLDEN_APPLE`.

The restored mount keeps the Undead trait and can transform again after another fatal hit.

See [Undead Trait Configuration](https://github.com/Luis-GameDev/Minecraft-Better-Horses-Plugin/wiki/config.yml#undead-trait) for the restoration item and animation settings.

---

## Heaven Hooves

Replaces the normal horse jump with an upward and forward boost. The horse also receives **Slow Falling** to soften its descent.

Use the horse's jump control to activate it. Jump charge contributes to the upward boost.

**Default strength:** `0.4`. Jump particles are enabled by default. This trait has no configured cooldown.

---

# Configuration

Trait settings are stored under `traits:` in `config.yml`. See [Trait Configuration](https://github.com/Luis-GameDev/Minecraft-Better-Horses-Plugin/wiki/config.yml#traits) for the full reference.

Edit the existing sections when applying the examples below.

---

## Enable / Disable

```yaml
traits:
  enabled: true
```

Set `traits.enabled` to `false` to disable the trait system. Individual traits have their own toggle:

```yaml
traits:
  enabled: true
  hellmare:
    enabled: false
```

This disables Hellmare while leaving other enabled traits available.

---

## Trait Chance

Each trait has a `chance` value between `0.0` and `1.0`.

| Value | Chance per Roll |
|---|---|
| `0.001` | 0.1% |
| `0.005` | 0.5% |
| `0.01` | 1% |
| `0.1` | 10% |
| `1.0` | 100%, if this trait is reached during selection |

Changing a chance affects future rolls. Existing horses keep their stored trait.

See [Trait Chance](https://github.com/Luis-GameDev/Minecraft-Better-Horses-Plugin/wiki/config.yml#trait-chance) and [Breeding Settings](https://github.com/Luis-GameDev/Minecraft-Better-Horses-Plugin/wiki/config.yml#breeding-settings) for related configuration.

---

## Ability Settings

The available options depend on the trait.

| Option | Description |
|---|---|
| `enabled` | Enables or disables the trait. |
| `chance` | Controls its random selection roll. |
| `particle` | Selects the trait's particle type where used. |
| `duration` | Sets the ability's duration in seconds. |
| `cooldown` | Sets the delay between activations in seconds. |
| `radius` | Controls the affected area around the horse. |
| `strength` | Controls Kickback's push strength or Heaven Hooves' upward boost. |

For example, the default Hellmare settings are:

```yaml
traits:
  hellmare:
    enabled: true
    chance: 0.005
    particle: FLAME
    duration: 5
    cooldown: 90
    radius: 2
```

Only options implemented for that trait affect its behavior. See [Common Trait Options](https://github.com/Luis-GameDev/Minecraft-Better-Horses-Plugin/wiki/config.yml#common-trait-options) for the general reference.

---

## Particle Indicator

```yaml
settings:
  trait-particle-indicator: true
```

Controls the ambient particle indicators around traited horses. Ability-specific effects can have separate particle behavior, such as Heaven Hooves' `particles` setting.

See [Trait Particle Indicator](https://github.com/Luis-GameDev/Minecraft-Better-Horses-Plugin/wiki/config.yml#trait-particle-indicator).

---

## Cooldown Display

```yaml
settings:
  cooldown-display:
    enabled: true
    show-bossbar-indicator: false
    show-hotbar-indicator: true
```

When an ability is attempted during its cooldown, the remaining time can be displayed above the hotbar or in a bossbar.

See [Cooldown Display](https://github.com/Luis-GameDev/Minecraft-Better-Horses-Plugin/wiki/config.yml#cooldown-display).

---

# Horse Item Integration

Include `trait` in `settings.horse-item-lore-layout` to display the horse's trait on its item.

Example layout:

```yaml
settings:
  horse-item-lore-layout:
    - gender
    - health
    - speed
    - jump
    - blank
    - trait
```

Removing the `trait` entry hides the lore line while preserving the stored trait and its abilities.

See [Horse Item Lore Layout](https://github.com/Luis-GameDev/Minecraft-Better-Horses-Plugin/wiki/config.yml#horse-item-lore-layout) for layout options, and [Trait Names & Messages](https://github.com/Luis-GameDev/Minecraft-Better-Horses-Plugin/wiki/language.yml#trait-names--messages) for customizing names and activation messages.

---

# Creating a Horse With a Specific Trait

Players with `betterhorses.create` can choose a trait when creating a new horse item:

```text
/horsecreate <health> <speed> <jump> <gender> <name> <trait>
```

Example:

```text
/horsecreate 30 0.25 0.7 male Ember hellmare
```

This creates a horse item named Ember with the Hellmare trait. Both the trait system and Hellmare must be enabled.

Use the config keys from the trait table, such as `featherhooves` or `revenantcurse`. Omitting the trait argument uses random selection based on the configured chances.

Plugins can also create traited horse items through the [BetterHorses API](https://github.com/Luis-GameDev/Minecraft-Better-Horses-Plugin/wiki/API#betterhorses-api).

---

# Permissions

| Permission | Purpose |
|---|---|
| `betterhorses.trait.use` | Allows using trait abilities. |
| `betterhorses.trait.receive` | Allows receiving a randomly selected trait through breeding. |
| `betterhorses.trait.<key>` | Allows the corresponding trait to be used and received through breeding. |
| `betterhorses.create` | Allows creating horse items with `/horsecreate`. |

For example, Hellmare use requires both `betterhorses.trait.use` and `betterhorses.trait.hellmare`. Receiving it through breeding requires `betterhorses.trait.receive` and `betterhorses.trait.hellmare`.

The trait permissions are enabled for players by default; `betterhorses.create` defaults to operators.

See [Trait Permissions](https://github.com/Luis-GameDev/Minecraft-Better-Horses-Plugin/wiki/Permissions#trait-permissions) for the permission reference.

---

# Frequently Asked Questions

### Can one horse have multiple traits?

A horse stores one trait at a time.

---

### Are traits inherited from the parents?

Each offspring rolls independently using the enabled traits and configured chances. Matching parental traits do not increase the chance.

---

### Why does pressing F do nothing?

Check the trait's activation method first. Passive traits work while riding and moving; jump traits use jump controls; Undead responds to fatal damage.

For key-activated traits, check the cooldown, enabled settings, and your permissions. Use your configured swap-hands key if it differs from F.

---

### Does despawning the horse remove its trait?

The trait is stored in the horse item and restored when the horse is spawned again.

---

### How do I apply configuration changes?

Save the relevant file and use `/horse reload`. See [Configuration](https://github.com/Luis-GameDev/Minecraft-Better-Horses-Plugin/wiki/configuration) for general setup guidance.