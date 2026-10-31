# Horse Training

Training improves a horse's **speed, jump strength, and maximum health** through riding, brushing, and feeding.

Each category has its own progress from **0% to 100%**. With the default settings, completing a category gives a **20% bonus** to its corresponding stat.

---
## Training Categories

| Category | How to Train | Improves | Default Progress |
|---|---|---|---|
| **Riding** | Travel while riding the horse. | Movement speed | 1% per 100 blocks |
| **Brushing** | Right-click the horse with a brush. | Jump strength | 2% per successful use |
| **Feeding** | Give a tamed, mature horse supported food. | Maximum health | Depends on the food |

Riding requires **10,000 blocks** to complete. Brushing requires **50 successful uses**.
Brushing and feeding each have a default **3-minute cooldown per horse**. These cooldowns are separate, so you can brush and feed the same horse without waiting between the two activities.

---
## Feeding Progress

Different foods provide different amounts of training progress.

The mount must accept the food, and feeding must cause an actual effect, such as healing or entering love mode. Outside Creative mode, one food item must also be consumed. Cancelled interactions and feeding attempts with no effect do not award progress.

| Food | Default Progress per Successful Training Feed |
|---|---|
| Wheat, Apple, Sugar | 0.5% |
| Hay Bale | 1% |
| Golden Carrot | 1.5% |
| Golden Apple | 2.5% |
| Enchanted Golden Apple | 4% |

Food acceptance depends on the mount type. Plain carrots are not accepted by normal horses.

Feeding again during the training cooldown does not award more progress. A breeding cooldown can also prevent feeding.

---
# Training Bonuses

Bonuses increase gradually as the horse trains.

| Category Progress | Default Stat Bonus |
|---|---|
| 25% | +5% |
| 50% | +10% |
| 75% | +15% |
| 100% | +20% |

For example, a horse with an original speed of `0.25` reaches `0.30` speed after completing riding training.

Each category affects only its corresponding stat. Completing riding training does not increase health or jump strength.
The jump bonus increases **jump strength**, rather than adding the same percentage directly to jump height.

---
# Progress and Horse Items

Training progress is saved when a horse is despawned into an item and restored when it is spawned again.

The horse item's lore can show progress bars for riding, brushing, and feeding. Completed categories can display completion text, and all completed categories can be combined into one line.

The stat-bonus gained from training is not displayed in the horses stats, it is silently applied without affecting the original stat display.
See [Horse Item Lore Layout](https://github.com/Luis-GameDev/Minecraft-Better-Horses-Plugin/wiki/config.yml#horse-item-lore-layout) for display settings.

---
# Training and Breeding

Training bonuses are **not inherited**. Breeding uses the parents' original stats before training, then applies mutations and stat limits.

Foals start with their own training progress.

See [Genetics and Training](https://github.com/Luis-GameDev/Minecraft-Better-Horses-Plugin/wiki/genetics#genetics-and-training) for an example.

---
# Configuration

Training is enabled by default:

```yaml
training:
  enabled: true
```

Each category can be enabled or disabled separately under `training.categories`.

Server owners can customize progress rates, bonuses, brushing items, food values, cooldowns, and progress displays.

See [Training Configuration](https://github.com/Luis-GameDev/Minecraft-Better-Horses-Plugin/wiki/config.yml#training) for the available settings.

---
# Permissions

Players need `betterhorses.training` to gain training progress. Feeding also requires `betterhorses.feed`.

Both permissions are enabled by default. See [Permissions](https://github.com/Luis-GameDev/Minecraft-Better-Horses-Plugin/wiki/Permissions).