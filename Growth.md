# Horse Growth

The Horse Growth system allows horses to grow from young foals into fully grown adults over time. Unlike vanilla Minecraft, BetterHorses can gradually increase the physical size of supported mounts while they mature.

> **Note:** Java 21+ is required. Visible size scaling requires a server exposing Minecraft's `SCALE` attribute, which is unavailable on Minecraft 1.20.4.

---
## How It Works

When a horse is born, it starts at its baby size and gradually grows until it reaches its fully grown size.

The growth system affects:

- Visual size
- Growth progress shown on the horse item
- When a mount becomes rideable and breedable

The following mount types are supported:

- Horse
- Skeleton Horse
- Zombie Horse
- Mule
- Donkey

Camels and llamas can also be supported but are disabled by default.

---

# Configuration

The growth feature is configured under:

```yaml
horse-growth-settings:
```

The growth settings below belong inside this section unless another parent section is shown.

---
## Enable / Disable

```yaml
horse-growth-settings:
  enabled: true
```

Master toggle for the custom growth system.

| Value | Description |
|---|---|
| `true` | Enables custom horse growth. |
| `false` | Disables custom growth and returns to vanilla aging. The separate random-size feature can still affect size. |

---
## Supported Mount Types

```yaml
mount-types:
  skeleton-horses: true
  zombie-horses: true
  camels: false
  llamas: false
  mules: true
  donkeys: true
```

Controls which mount types use the BetterHorses growth system. Their general support under `settings.mount-types` must also be enabled.

Example:

```yaml
mount-types:
  camels: true
```

Enables custom growth for camels.

---
## Growth Time

```yaml
time-until-adult: 3
```

Determines how many **minutes** it takes for a newborn horse to progress from stage 1 to fully grown stage 10, through nine equal time intervals.

Example:

```yaml
time-until-adult: 10
```

The horse will need approximately 10 minutes to reach stage 10. With the default riding and breeding threshold of stage 7, it becomes rideable and breedable after approximately 6 minutes and 40 seconds, while visual growth continues.

Growth pauses while the mount is ridden or carrying passengers.

---
## Riding and Breeding Threshold

```yaml
ride-and-breed-threshhold: 7
```

Controls the growth stage at which a horse becomes rideable and breedable. Valid stages are `1` to `10`.

The configuration key is spelled `ride-and-breed-threshhold`.

Reaching this threshold does not finish growth. With the default value of `7`, the horse continues growing through stages 8, 9, and 10.

---
## Maximum Size

```yaml
max-size: 1.3
```

Controls the baseline size of a fully grown horse before individual random-size variation is applied.

`1.0` is the vanilla adult baseline size.

Examples:

| Value | Result before random-size variation |
|---|---|
| `1.0` | Vanilla size |
| `1.1` | 10% larger |
| `1.2` | 20% larger |
| `1.3` | 30% larger *(default)* |
| `1.5` | 50% larger |

---
## Individual Random Size

Individual size variation is configured separately at the top level of `config.yml`:

```yaml
random-size-factor:
  enabled: true
  factor: 0.1
```

This feature is enabled by default. A factor of `0.1` allows each mount to be up to **10% smaller or larger** than its calculated size.

The individual multiplier is applied after the growth-stage size calculation. For example, a fully grown baseline of `1.3` can result in a size between approximately `1.17` and `1.43`.

Each mount receives its own random value. Foals do not inherit their parents' size variation, and existing mounts without saved size data receive a value when processed.

The value is saved on the mount and its horse item. Despawning and spawning the mount preserves it. It is not displayed in horse item lore or the inspection display.

Changing `factor` affects newly assigned values; it does not reroll existing ones. Setting `enabled` to `false` disables the variation while retaining saved values for later reuse.

Random-size variation also works when custom growth is disabled. On servers without the `SCALE` attribute, the data is retained without visible size variation.

---
# Growth Progress

Every horse stores its own growth progress.

Growth is measured in stages from 1 to 10. Before individual random-size variation, visible size starts at 50% of `max-size` at stage 1 and increases evenly across nine intervals to 100% at stage 10.

The current growth percentage can be displayed on the horse item if the growth lore line is enabled. This percentage represents the growth stage multiplied by 10, rather than the horse's physical size relative to an adult.

Example:

```text
Growth: 40%
```

Becoming rideable and breedable does not immediately give the horse its maximum size. It continues growing until stage 10.

---
# Horse Item Integration

The horse item's lore can display the current growth progress.

This is controlled through the horse item lore layout in `config.yml`.

Example:

```yaml
settings:
  horse-item-lore-layout:
    - stats:
        - gender
        - health
        - speed
        - jump
        - growth
```

Removing `growth` from the layout simply hides the growth percentage from the item's lore. The growth system itself continues to function normally.

---
# Recommended Settings

The default settings are recommended for maximum realism.

### Vanilla Experience

To use vanilla aging and size, disable both custom growth and individual size variation:

```yaml
horse-growth-settings:
  enabled: false

random-size-factor:
  enabled: false
```

Or keep custom growth with a vanilla-sized adult baseline and no individual variation:

```yaml
horse-growth-settings:
  enabled: true
  max-size: 1.0

random-size-factor:
  enabled: false
```

---

### Slightly Larger Horses (Default)

```yaml
horse-growth-settings:
  enabled: true
  time-until-adult: 3
  max-size: 1.3
```

---
### Slow Progression

```yaml
horse-growth-settings:
  enabled: true
  time-until-adult: 30
  max-size: 1.2
```

Ideal for RPG and survival servers where horses mature over a longer period.

---

# Frequently Asked Questions

### Does growth affect horse stats?

No.

Growth changes size, displayed growth progress, and when a mount becomes rideable and breedable. Health, speed, jump strength, traits, and training are unaffected.

---

### Does growth continue while the horse is stored as an item?

No.

---
### Can I make horses smaller than vanilla?

Yes.

Setting `max-size` below `1.0` reduces the fully grown baseline size. Individual random-size variation is applied afterward if enabled.

Example:

```yaml
max-size: 0.9
```