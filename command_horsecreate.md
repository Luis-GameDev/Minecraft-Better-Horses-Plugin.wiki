# /horsecreate

Creates a custom horse item in your inventory.

**Permission:** `betterhorses.create` — operators by default.
## Usage

```text
/horsecreate <health> <speed> <jump> [gender] [name] [trait] [growth] [mounttype] [neutered]
```

`< >` indicates required arguments; `[ ]` indicates optional arguments.

| Argument | Description |
|---|---|
| `health` | Maximum health in HP. Must be greater than `0`. |
| `speed` | Raw movement speed. Must be greater than `0`. |
| `jump` | Raw jump strength. Must be greater than `0`. |
| `gender` | `male` or `female`. Random if omitted. |
| `name` | A name without spaces. Defaults to the configured horse name. |
| `trait` | An enabled trait key, such as `hellmare`. Omitted or `none` uses random selection. |
| `growth` | Growth stage from `1` to `10`. Defaults to `10`. |
| `mounttype` | An enabled type, such as `horse`, `donkey`, or `skeleton_horse`. Defaults to `horse`. |
| `neutered` | `true` or `false`. Defaults to `false`. |

Arguments must stay in order. Each optional argument accepts `null` (case-insensitive) to use its default value, just as if it were omitted. This lets you keep earlier optional arguments at their defaults while specifying later ones. Use Tab completion for available values.
## Example

```text
/horsecreate 30 0.25 0.7 male Ember hellmare 10 horse false
```

Creates an adult horse item named Ember with the Hellmare trait. The trait system and selected trait must be enabled.

Hold the item and use [/horse spawn](https://github.com/Luis-GameDev/Minecraft-Better-Horses-Plugin/wiki/command_spawn) to spawn it.
See [Traits](https://github.com/Luis-GameDev/Minecraft-Better-Horses-Plugin/wiki/traits) and [Mount Configuration](https://github.com/Luis-GameDev/Minecraft-Better-Horses-Plugin/wiki/config.yml#mount-types).