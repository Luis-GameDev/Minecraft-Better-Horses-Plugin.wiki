# /horse despawn

Converts the mount you are currently riding into a horse item, preserving its stats, training, traits, equipment, and other saved data.

**Permission:** `betterhorses.despawn` — enabled by default.

## Usage

```text
/horse despawn
```

The mount is removed and its item is placed in your inventory. If your inventory is full, the item drops at your location.

The mount type must be enabled. When `settings.restrict-mounting-to-owner` is enabled, another player's mount cannot be despawned.

Chest-carrying mounts require `settings.allow-chested-mount-despawn: true`.

Use [/horse spawn](https://github.com/Luis-GameDev/Minecraft-Better-Horses-Plugin/wiki/horse-spawn) to restore the mount.

See [Chested Mount Despawn](https://github.com/Luis-GameDev/Minecraft-Better-Horses-Plugin/wiki/config.yml#chested-mount-despawn).