# /horse neuter

Permanently prevents a stored mount from breeding.

**Permission:** `betterhorses.neuter` — enabled by default.
## Usage

```text
/horse neuter
```

Hold a valid horse item in your **main hand**, then run the command.

The neutered status is saved on the item and remains when the mount is spawned again. It cannot be undone through the plugin's normal commands.

## Enable / Disable Neutering

Neutering is enabled by default:

```yaml
horse-neutering:
  enabled: true
```

Setting `horse-neutering.enabled` to `false` blocks all new neutering throughout the plugin. After applying the change with `/horse reload`, `/horse neuter` is also removed from the available commands, help, and tab completion.

Horses that were already neutered keep their permanent status.

## Neutering with Shears

The plugin also supports neutering a live mount with shears. This interaction is disabled by default.

To enable it:

```yaml
horse-neutering:
  enabled: true
  shears-enabled: true
```

Hold shears in your **main hand**, then **sneak and right-click** your tamed mount. The mount type must be enabled, and BetterHorses must be enabled in that world.

You need `betterhorses.neuter` and must own the mount. Players with `betterhorses.bypass` can also neuter another player's mount.

Successful neutering normally uses one durability point. Unbreaking, unbreakable tools, and Creative mode are respected. An already neutered mount does not consume additional durability.

The neutered status is preserved when the mount is converted into a horse item and spawned again.

To convert a ridden mount into an item first, use [/horse despawn](https://github.com/Luis-GameDev/Minecraft-Better-Horses-Plugin/wiki/command_despawn).

See [Breeding](https://github.com/Luis-GameDev/Minecraft-Better-Horses-Plugin/wiki/breeding).