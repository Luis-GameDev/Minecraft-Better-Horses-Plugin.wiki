# Rider Buffs

Rider buffs provide protection and increased damage while riding a horse or another enabled mount type.

Both features are **disabled by default** and can be enabled separately in `config.yml`.

---

## Rider Invulnerability

Prevents the rider from taking damage while mounted. The mount can still take damage.

To enable:

```yaml
settings:
  rider-invulnerable: true
```

Requires `betterhorses.rider.invincible`.

See [Rider Invulnerability Configuration](https://github.com/Luis-GameDev/Minecraft-Better-Horses-Plugin/wiki/config.yml#rider-invulnerability).

---

## Mounted Damage Boost

Increases the rider's melee damage by the configured percentage while mounted.

To enable with the default **25% bonus**:

```yaml
settings:
  mounted-damage-boost:
    enabled: true
    percentage: 25.0
```

For example, an attack dealing `8` damage becomes `10` damage before armor and other damage adjustments.

Change `percentage` to adjust the bonus. Projectile attacks do not receive this boost.

Requires `betterhorses.rider.damageboost`.

See [Mounted Damage Boost Configuration](https://github.com/Luis-GameDev/Minecraft-Better-Horses-Plugin/wiki/config.yml#mounted-damage-boost).

---

## Applying Changes

Edit the existing entries under `settings`, save the file, and use `/horse reload`.

Both permissions are enabled for players by default. The corresponding feature must also be enabled in the config.

See [Permissions](https://github.com/Luis-GameDev/Minecraft-Better-Horses-Plugin/wiki/Permissions) for permission management.