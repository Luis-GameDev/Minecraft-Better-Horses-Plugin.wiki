# Vanilla Fixes

BetterHorses includes two small fixes that make horses easier to use. Both are **enabled by default**.

---

## Step Height Fix

Allows ridden horses to step smoothly from dirt paths onto full blocks without needing to jump.

```yaml
settings:
  fix-step-height: true
```

The fix adjusts step height while a supported mount is ridden and restores its original value when dismounted.

See [Step Height Configuration](https://github.com/Luis-GameDev/Minecraft-Better-Horses-Plugin/wiki/config.yml#step-height-fix).

---

## Mountable Skeleton Horses

Automatically marks newly spawned skeleton horses as tamed so players can mount them, including skeleton horses created with spawn eggs.

```yaml
settings:
  mountable-skeleton-horses: true
```

This applies when a skeleton horse spawns. Normal mounting permissions still apply.

See [Skeleton Horse Mounting](https://github.com/Luis-GameDev/Minecraft-Better-Horses-Plugin/wiki/config.yml#skeleton-horse-mounting).

---

## Applying Changes

Edit the existing entries under `settings` in `config.yml`, save the file, and use `/horse reload`.

After changing the step height setting, dismount and remount to apply it. The skeleton horse setting takes effect on subsequent spawns.