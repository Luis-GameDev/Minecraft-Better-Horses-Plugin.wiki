# Block Speed Effects

Block speed effects make mounts faster or slower depending on the block beneath them. Use them to create fast roads, difficult terrain, or different movement rules for each mount type.

The feature is **disabled by default**.

---

## How It Works

While riding over a configured block, the mount receives a **Speed** or **Slowness** effect.

Effects last **2 seconds** and refresh as you move over matching blocks. After leaving the surface, the effect expires unless another effect replaces or refreshes it.

---

# Configuration

Edit `settings.block-speed-effects` in `config.yml`:

```yaml
settings:
  block-speed-effects:
    enabled: true
    entries:
      - block: SAND
        effect: SLOWNESS_II
        mount-type: horse
      - block: RED_SAND
        effect: SLOWNESS_II
        mount-type: horse
      - block: SUSPICIOUS_SAND
        effect: SLOWNESS_II
        mount-type: horse
```

These default entries slow normal horses on sand, red sand, and suspicious sand when the feature is enabled.

Each entry contains:

| Option | Description |
|---|---|
| `block` | The block beneath the mount, using a Bukkit material name. |
| `effect` | The Speed or Slowness effect to apply. |
| `mount-type` | The mount type affected by this entry. |

Save the file and use `/horse reload` to apply changes.

---

## Available Effects

| Value | Effect |
|---|---|
| `SLOWNESS_I` | Slowness I |
| `SLOWNESS_II` | Slowness II |
| `SPEED_I` | Speed I |
| `SPEED_II` | Speed II |
| `SPEED_III` | Speed III |

---

## Mount Types

Supported values are:

`horse`, `skeleton-horses`, `zombie-horses`, `camels`, `llamas`, `mules`, and `donkeys`.

The mount type must also be enabled in the general [Mount Types configuration](https://github.com/Luis-GameDev/Minecraft-Better-Horses-Plugin/wiki/config.yml#mount-types).

Add separate entries to apply an effect to several mount types. If the same block and mount type appear more than once, the last entry is used.

---

## Example: Faster Roads

Add this entry under `entries` to give normal horses Speed II on stone bricks:

```yaml
- block: STONE_BRICKS
  effect: SPEED_II
  mount-type: horse
```