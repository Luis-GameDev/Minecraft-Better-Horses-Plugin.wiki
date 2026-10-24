# Horse Genetics

The genetics system determines a foal's **health, speed, and jump strength** from its parents.

Both parents contribute equally. A small random change, called a **mutation**, gives each foal some variation and makes it possible to breed better horses over several generations.

---

## How It Works

For each of the three stats, BetterHorses follows the same steps:

1. Take the average of both parents' values.
2. Add or subtract a random amount.
3. Keep the result within the configured limits.

```text
Foal's stat = parents' average + random mutation
```

Health, speed, and jump strength each receive a separate random change. A foal could gain health while losing a little speed, for example.

---

# Inherited Stats

| Stat | What It Controls |
|---|---|
| **Health** | The horse's maximum health. Two health points equal one heart. |
| **Speed** | How fast the horse can move. |
| **Jump Strength** | How high the horse can jump. |

Health inheritance uses **maximum health**, rather than the parent's remaining health. An injured horse still contributes its full maximum-health value.

Speed and jump strength use Minecraft's internal values for these calculations. For example, a speed value of `0.25` does not mean `0.25` blocks per second.

The server can display speed and jump as readable block measurements using the [Stats Display](https://github.com/Luis-GameDev/Minecraft-Better-Horses-Plugin/wiki/config.yml#stats-display) setting. This changes how stats look on items; the genetic calculation stays the same.

---

# A Simple Example

Imagine breeding these two horses using the default mutation settings:

| Stat | Parent A | Parent B | Parents' Average | Possible Foal Values |
|---|---|---|---|---|
| Health | `20 HP` | `30 HP` | `25 HP` | About `22–28 HP` |
| Speed | `0.20` | `0.30` | `0.25` | About `0.20–0.30` |
| Jump Strength | `0.60` | `0.80` | `0.70` | About `0.65–0.75` |

The health calculation works like this:

```text
20 HP + 30 HP = 50 HP
50 HP ÷ 2 = 25 HP average
25 HP + a random change of up to 3 HP = about 22–28 HP
```

One foal might have `27 HP`, `0.23` speed, and `0.74` jump strength. Another foal from the same parents can receive different results.

> **Note:** Speed and jump values in these examples are raw internal values. Actual results also depend on your server's mutation settings and stat limits.

---

## Can a Foal Be Better Than Both Parents?

Yes. A positive mutation can push a stat above both parents' values.

For example, two horses with `30 HP` have an average of `30 HP`. With the default health mutation, their foal can have about `27–33 HP`.

A foal with `32 HP` would therefore have more health than either parent.

Positive mutations are not guaranteed. The same pair can also produce a foal with lower health.

---

# Breeding Better Horses

To improve a particular stat over several generations:

1. Choose two parents with strong values in that stat.
2. Breed them and compare the foal's stats.
3. Keep promising foals and let them mature.
4. Use the improved horses as parents for the next generation.

Choosing two fast horses gives a higher starting average than choosing one fast horse and one slow horse.

You can also work toward balanced horses by comparing all three stats. Improvement in one stat does not guarantee improvement in the others.

Breeding still follows your server's gender, maturity, neutering, and cooldown rules. See [Breeding Settings](https://github.com/Luis-GameDev/Minecraft-Better-Horses-Plugin/wiki/config.yml#breeding-settings) and [Horse Growth](https://github.com/Luis-GameDev/Minecraft-Better-Horses-Plugin/wiki/Growth) for related information.

---

# Mutation Settings

The mutation factor controls how far a foal's stat can move above or below the parents' average.

Default settings:

```yaml
mutation-factor:
  health: 3.0
  speed: 0.05
  jump: 0.05
```

| Setting | Meaning |
|---|---|
| `health: 3.0` | Up to 3 HP above or below the average maximum health. |
| `speed: 0.05` | Up to `0.05` above or below the average raw speed. |
| `jump: 0.05` | Up to `0.05` above or below the average raw jump strength. |

These are **flat amounts**, not percentages. A speed mutation of `0.05` means adding or subtracting up to `0.05`, rather than changing speed by 5%.

Larger factors create more variation, including larger improvements and larger reductions. Smaller factors keep offspring closer to the parents' average.

Setting a factor to `0` removes random variation for that stat. The foal receives the parents' average, subject to the stat limits.

See [Mutation Factor](https://github.com/Luis-GameDev/Minecraft-Better-Horses-Plugin/wiki/config.yml#mutation-factor) for configuration details.

---

# Maximum Stats

After adding the mutation, BetterHorses limits the foal's calculated stats using `max-stats`.

Default settings:

```yaml
max-stats:
  health: 300.0
  speed: 0.4
  jump: 1.2
```

| Stat | Default Maximum at Birth |
|---|---|
| Health | `300 HP`, or 150 hearts |
| Speed | `0.4` raw speed |
| Jump Strength | `1.2` raw jump strength |

For example, if a foal's calculated speed is `0.43` but the maximum is `0.4`, its resulting speed becomes `0.4`.

Reaching the maximum does not guarantee that every offspring will match it. Two parents with `0.4` speed can still produce a slower foal because mutations can reduce the result.

Calculated values also have a minimum of `0.001`, keeping them positive.

These limits apply to the genetic calculation at birth. Training bonuses are applied separately and can raise a horse above these birth-stat limits.

See [Max Stats](https://github.com/Luis-GameDev/Minecraft-Better-Horses-Plugin/wiki/config.yml#max-stats) for configuration details.

---

# Genetics and Training

Breeding uses each parent's **original stats before training**. Bonuses gained through riding, brushing, or feeding are excluded from the offspring calculation.

For example:

| Horse | Original Speed | Speed After Training |
|---|---|---|
| Parent A | `0.20` | `0.24` |
| Parent B | `0.30` | `0.36` |

The foal's starting average is calculated from the original values:

```text
(0.20 + 0.30) ÷ 2 = 0.25
```

The configured mutation and maximum limit are then applied. With the default speed mutation of `0.05`, the foal can have about `0.20–0.30` speed.

This applies to **health, speed, and jump strength**. Training improves the individual horse's performance, while breeding passes on its original stats with random variation.

The foal also starts its own riding, brushing, and feeding progress. Its parents' training progress is not inherited.

See [Training Configuration](https://github.com/Luis-GameDev/Minecraft-Better-Horses-Plugin/wiki/config.yml#training) for the training settings.

---

# Gender, Traits, and Appearance

## Gender

Each foal has a **50% chance of being male** and a **50% chance of being female**.

Gender does not give a bonus to inherited health, speed, or jump strength. Both parents contribute equally to all three stats.

By default, breeding requires a male and a female. This can be changed using `settings.allow-same-gender-breeding`.

---

## Traits

Traits are selected through a separate random roll using the enabled traits and their configured chances.

Having a parent with a particular trait does not make that trait more likely in the foal. Two parents with the same trait can still produce a foal with a different trait or no trait.

See [Trait Configuration](https://github.com/Luis-GameDev/Minecraft-Better-Horses-Plugin/wiki/config.yml#traits) for the available settings.

---

## Appearance and Growth

Horse coat colors and markings follow Minecraft's normal breeding behavior.

BetterHorses' growth system controls the foal's size and maturity. Growing larger does not increase its inherited health, speed, or jump strength.

See [Does Growth Affect Horse Stats?](https://github.com/Luis-GameDev/Minecraft-Better-Horses-Plugin/wiki/Growth#does-growth-affect-horse-stats) for more information.

---

# Other Mount Types

The custom stat calculation applies when **both parents and the offspring are the same enabled mount type**.

Cross-type breeding, such as a horse and donkey producing a mule, follows Minecraft's normal stat inheritance instead of this calculation.

Other mount types can have their own mutation factors and maximum stats. For example, `mutation-factor.donkeys.health` controls donkey health mutations, while `max-stats.donkeys.health` controls the resulting health limit.

Mount-specific values override the general values. The general value is used when a mount-specific value is absent.

> **Note:** The default config includes separate values for additional mount types. When changing their genetics settings, edit the relevant mount-specific entries as well.

See [Mount Types](https://github.com/Luis-GameDev/Minecraft-Better-Horses-Plugin/wiki/config.yml#mount-types) for mount configuration.

---

# Frequently Asked Questions

### Why is the foal weaker than its parents?

The calculation starts from the parents' average, and mutations can lower individual stats. Every birth is a new roll.

---

### Can the same parents produce different foals?

Yes. Health, speed, and jump strength are rolled separately for every foal. Gender and traits are also selected separately.

---

### Does an injured parent pass on less health?

The calculation uses maximum health. Missing health does not reduce the value the parent contributes.

---

### Does breeding always improve a horse?

Improvement depends on the parents' values and the mutations. Selecting strong parents and keeping the best offspring can improve your horses over several generations, up to the configured limits.

---

### Does storing a horse as an item change its genetics?

The horse's stats are stored in the item and restored when spawned. Storing and spawning do not reroll inherited stats.