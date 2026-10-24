# Horse Breeding

Breeding produces foals with stats based on their parents, random mutations, and a chance to receive a trait.

---

## How to Breed Horses

1. Bring two **tamed horses** close together.
2. Make sure both are mature enough to breed, are not neutered, and have finished any breeding cooldown.
3. Use a **male and female**, unless same-gender breeding is enabled.
4. Feed each horse a **golden carrot or golden apple**. They will enter love mode and produce a foal.

You can check gender on the horse item's lore when the gender line is enabled.

With custom growth enabled, horses become breedable at the configured growth threshold, which defaults to **stage 7**. See [Horse Growth](https://github.com/Luis-GameDev/Minecraft-Better-Horses-Plugin/wiki/Growth).

---

# The Foal

Each foal receives:

- **Health, speed, and jump strength** calculated from the parents' original, untrained stats, with random mutations and configured limits.
- A randomly assigned **gender**, with equal chances of male or female.
- A separate chance to receive a **trait**. Parents' traits do not influence this roll.

The foal starts its own training progress.

See [Genetics](https://github.com/Luis-GameDev/Minecraft-Better-Horses-Plugin/wiki/genetics) for the inheritance calculations and examples.

> **Note:** Custom inheritance applies when both parents and the offspring are the same enabled mount type. Crossbreeding a horse and donkey to produce a mule uses Minecraft's normal stat inheritance.

---

# Breeding Settings

Default settings in `config.yml`:

```yaml
settings:
  allow-same-gender-breeding: false
  breeding-cooldown: 300
  male-ignore-cooldown: true
```

| Setting | Effect |
|---|---|
| `allow-same-gender-breeding` | Allows two horses of the same gender to breed when set to `true`. |
| `breeding-cooldown` | Waiting time between breeding attempts, in seconds. Set to `0` to remove the cooldown. |
| `male-ignore-cooldown` | Allows male horses to breed again without waiting. |

With these defaults, females wait **5 minutes** after breeding, while males ignore the cooldown.

See [Breeding Configuration](https://github.com/Luis-GameDev/Minecraft-Better-Horses-Plugin/wiki/config.yml#breeding-settings).

---

# Neutering

To permanently prevent a horse from breeding, hold its **horse item in your main hand** and use:

```text
/horse neuter
```

The neutered status remains when the horse is spawned again. Neutering cannot be undone through the plugin's normal commands.

---

# Permissions

Players need `betterhorses.feed` and `betterhorses.breed` to feed and breed horses. Both are enabled by default.

`betterhorses.cooldown.bypass` allows breeding without waiting for the cooldown.

See [Permissions](https://github.com/Luis-GameDev/Minecraft-Better-Horses-Plugin/wiki/Permissions) for the full reference.