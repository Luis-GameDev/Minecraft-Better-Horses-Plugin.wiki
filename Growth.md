# Horse Growth

The Horse Growth system allows horses to grow from young foals into fully grown adults over time. Unlike vanilla Minecraft, BetterHorses can gradually increase the physical size of supported mounts while they mature.

> **Note:** This feature requires **Paper 1.20.6+** and **Java 21+**.

---

## How It Works

When a horse is born, it starts at its baby size and gradually grows until it reaches adulthood.

The growth system affects:

- Visual size
- Growth progress shown on the horse item
- All supported BetterHorses mechanics

The following mount types are supported:

- Horse
- Skeleton Horse
- Zombie Horse
- Mule
- Donkey

Camels can also be supported but are disabled by default.

---

# Configuration

The growth feature is configured under:

```yaml
horse-growth-settings:
```

---

## Enable / Disable

```yaml
horse-growth-settings:
  enabled: true
```

Master toggle for the entire growth system.

| Value | Description |
|---|---|
| `true` | Enables custom horse growth. |
| `false` | Disables the feature completely. Horses remain vanilla-sized. |

---

## Supported Mount Types

```yaml
mount-types:
  skeleton-horses: true
  zombie-horses: true
  camels: false
  mules: true
  donkeys: true
```

Controls which mount types use the BetterHorses growth system.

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

Determines how many **minutes** it takes for a newborn horse to become fully grown.

Example:

```yaml
time-until-adult: 10
```

The horse will need 10 minutes to reach adulthood and therefore be mountable.

---

## Maximum Size

```yaml
max-size: 1.3
```

Controls how large an adult horse becomes.

`1.0` is exactly the vanilla adult size.

Examples:

| Value | Result |
|---|---|
| `1.0` | Vanilla size |
| `1.1` | 10% larger |
| `1.2` | 20% larger |
| `1.3` | 30% larger *(default)* |
| `1.5` | 50% larger |

---

# Growth Progress

Every horse stores its own growth progress.

Growth is measured in steps from 1 to 10, each step passed represents 10% towards the maximum growth.

The current growth percentage can be displayed on the horse item if the growth lore line is enabled.

Example:

```text
Growth: 40%
```

Once a horse reaches adulthood, it will remain at its maximum size permanently.

---

# Horse Item Integration

The horse item's lore can display the current growth progress.

This is controlled through the horse item lore layout in `config.yml`.

Example:

```yaml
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

```yaml
horse-growth-settings:
  enabled: false
```

or

```yaml
horse-growth-settings:
  enabled: true
  max-size: 1.0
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

Growth only changes the horse's visual size and displayed growth progress. Health, speed, jump strength, traits, and training are unaffected.

---

### Does growth continue while the horse is stored as an item?

No.

---

### Can I make horses smaller than vanilla?

Yes.

Setting `max-size` below `1.0` will make fully grown horses smaller than vanilla.

Example:

```yaml
max-size: 0.9
```
