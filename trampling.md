# Horse Trampling

Trampling lets ridden mounts **damage and knock back nearby players and mobs** as they move through them.

It activates automatically when the mount moves fast enough. No ability key or special trait is required.

---

## Enable Trampling

Trampling is **disabled by default**. Enable it in `config.yml`:

```yaml
trample:
  enabled: true
```

By default, trampling is available for normal horses, skeleton horses, and zombie horses. Other mount types can be enabled under `trample.mount-types`, provided their general mount support is also enabled.

See [Trample Mount Types](https://github.com/Luis-GameDev/Minecraft-Better-Horses-Plugin/wiki/config.yml#trample-mount-types).

---

# How It Works

While riding, move toward a target within the configured detection range. Targets in front of the mount receive damage and are pushed away.

The rider and their own mount are excluded. When enabled, trampling can affect other players and friendly animals as well as hostile mobs.

Each target has a cooldown before it can be trampled again.

---

# Default Settings

| Setting | Default | Effect |
|---|---|---|
| `damage` | `4.0` | Base damage of 4 HP, or 2 hearts, before damage adjustments. |
| `knockback` | `1.5` | Strength of the push. |
| `radius` | `1.2` | Detection range around the mount. |
| `cooldown-ticks` | `20` | One second between hits on the same target at normal server speed. |
| `affect-players` | `true` | Allows trampling other players. |
| `affect-mobs` | `true` | Allows trampling mobs. |
| `hit-angle-degrees` | `90.0` | Limits targets to a 90° cone in front of the mount. |
| `min-speed` | `0.15` | Minimum movement of 0.15 blocks per tick. |

Setting `min-speed` to `0` removes the minimum speed threshold, but the mount must still move.

See [Trample Settings](https://github.com/Luis-GameDev/Minecraft-Better-Horses-Plugin/wiki/config.yml#trample-settings) for configuration details.

---

# Permissions

The rider needs `betterhorses.trample`, which is enabled for players by default.

See [Permissions](https://github.com/Luis-GameDev/Minecraft-Better-Horses-Plugin/wiki/Permissions).