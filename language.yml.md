# Language Configuration

The `language.yml` file controls **all player-facing text** inside BetterHorses.

This includes:

- Command messages
- Horse item names
- Horse lore
- Trait names
- Trait activation messages
- Training progress displays
- Cooldown messages
- Debug output (`/horse info`)

This file is fully customizable and supports:

- **MiniMessage formatting**
- **PlaceholderAPI placeholders**
- **Built-in BetterHorses placeholders**
---
# File Structure
The file is split into several sections:

- `prefix` → Global plugin prefix
- `messages` → General messages and command feedback
- `messages.horse-info` → Debug formatting for `/horse info`
- `horse-inspection` → Private inspection text and values
- `traits` → Trait names and trait activation messages
- `training-lore` → Training lore formatting and progress bars

---
# Prefix

The prefix is added to most plugin messages.

Example:

```yaml
prefix: "&7[&6BetterHorses&7] "
```
Output:
```text
[BetterHorses] Your horse has been despawned.
```

You can completely customize this.

---
# Messages Section

The `messages:` section contains all standard plugin messages.

Example:

```yaml
messages:
  horse-despawned: "Your %mount% has been successfully despawned."
```

This allows full customization of wording.

Examples:
```yaml
messages:
  horse-despawned: "Your loyal %mount% has returned to your inventory."
  cant-spawn: "You cannot summon your %mount% here."
```
The chest-restoration failure message uses `messages.cant-spawn-chested`.

Use `%subcommands%` in command usage messages so they reflect the currently available commands, including the debug and neutering toggles:

```yaml
messages:
  horse-usage: "Usage: /horse <%subcommands%>"
  unknown-subcommand: "Unknown subcommand. Use /horse <%subcommands%>"
```
---
## Neutering Messages
```yaml
messages:
  already-castrated: "This horse is already castrated."
  successfully-castrated: "You castrated the horse. It can no longer breed."
  neutering-requires-tamed: "You can only neuter a tamed horse."
```

`neutering-requires-tamed` is used by the optional shears-neutering interaction.

---
# Horse Item Display

BetterHorses uses the language file for horse item names and lore.
Example:
```yaml
messages:
  horse-item-name: "<gold>%name% %gender%</gold>"
  lore-speed: "Speed: %value%"
  lore-jump: "Jump: %value%"
  lore-health: "Health: %value% / %max%"
```
This means you can fully redesign the horse item appearance.
Example:
```yaml
messages:
  horse-item-name: "<gradient:gold:yellow>%name%</gradient> %gender%"
  lore-speed: "<gray>⚡ Speed:</gray> <white>%value%</white>"
  lore-jump: "<gray>⬆ Jump:</gray> <white>%value%</white>"
  lore-health: "<gray>❤ Health:</gray> <red>%value%</red>/<dark_red>%max%</dark_red>"
```

---
# Trait Names & Messages

Traits can be renamed here.

Example:

```yaml
traits:
  hellmare: "Hellmare"
  dashboost: "Dash Boost"
```
You can rename them:
```yaml
traits:
  hellmare: "Infernal Steed"
  dashboost: "Burst Sprint"
```

Trait activation messages can also be customized:

```yaml
traits:
  dashboost-message: "Dash Boost activated!"
```

---
# Training Lore

This controls the horse training progress display.

Example:

```yaml
training-lore:
  title: "&6Training"
```

Progress bar customization:
```yaml
training-lore:
  progress-bar:
    filled-char: "■"
    empty-char: "■"
    filled-color: "&b"
    empty-color: "&8"
```
You can completely redesign this.

Example:

```yaml
training-lore:
  progress-bar:
    filled-char: "▰"
    empty-char: "▱"
    filled-color: "&a"
    empty-color: "&7"
```

Result:

```text
▰▰▰▱▱▱▱▱
```

---
# Horse Info Debug

The `/horse info` command is fully customizable.

There are multiple debug views:

- Item debug
- Mounted horse debug
- No target message

Example:
```yaml
messages:
  horse-info:
    mounted-horse:
      - "&eHealth: &f%health%"
      - "&eSpeed: &f%speed%"
```
You can add or remove lines as you like.

---
# Horse Inspection
Private inspection text is configured under the top-level `horse-inspection` section:
```yaml
horse-inspection:
  lines:
    - "<dark_gray>━━━━━━━━━━━━━━━━━━━━━━━━</dark_gray>"
    - "<gold><bold>%name%</bold></gold> <dark_gray>·</dark_gray> %gender%"
    - "%health_line%"
    - "%speed_line% <dark_gray>│</dark_gray> %jump_line%"
    - "%growth_line%"
    - "%trait_line%"
    - "%neutered_line%"
    - "%training_title%"
    - "%riding_line%"
    - "%brushing_line%"
    - "%feeding_line%"
    - "<dark_gray>━━━━━━━━━━━━━━━━━━━━━━━━</dark_gray>"
  values:
    unknown: "?"
    none: "None"
    "yes": "Yes"
    "no": "No"
    growth: "<gray>Growth: %growth_percent%% <dark_gray>(%growth_stage%/10)</dark_gray></gray>"
```
Reorder or remove lines as desired. Empty optional stat lines are omitted automatically. Formatted stat lines use the same labels, units, and enabled categories as horse item lore.
Formatted placeholders include `%health_line%`, `%speed_line%`, `%jump_line%`, `%growth_line%`, `%trait_line%`, `%neutered_line%`, `%training_title%`, `%riding_line%`, `%brushing_line%`, and `%feeding_line%`.
Additional inspection placeholders include `%name%`, `%gender%`, `%owner%`, `%mount_type%`, `%color%`, `%style%`, `%current_health%`, `%max_health%`, `%speed%`, `%jump%`, `%speed_blocks%`, `%jump_blocks%`, `%growth_stage%`, `%growth_percent%`, `%trait%`, `%neutered%`, `%riding_percent%`, `%brushing_percent%`, and `%feeding_percent%`.
The individual random-size multiplier is not displayed. Inspection behavior and duration are configured in [config.yml](https://github.com/Luis-GameDev/Minecraft-Better-Horses-Plugin/wiki/config.yml#horse-inspection).
---
# MiniMessage Integration

BetterHorses fully supports MiniMessage formatting. RGB colors and gradients are preserved in chat, horse/item names and lore, training text, private inspection, cooldown actionbars, and bossbar titles on Spigot, Paper, and Folia. Adventure is bundled; no separate Adventure plugin is required.

This allows advanced formatting far beyond normal `&` color codes.

Example:

```yaml
messages:
  horse-item-name: "<gold>%name%</gold>"
```

---
## MiniMessage Examples
### Colors

```text
"<red>Red Text</red>"
"<gold>Gold Text</gold>"
"<green>Green Text</green>"
```
RGB examples:
```text
"<#12ab34>Emerald Horse</#12ab34>"
"<color:#12ab34>Emerald Horse</color>"
"<gradient:#12ab34:#4477ff>%name%</gradient>"
```
Legacy `&` color codes remain supported, including hex colors such as `&#12ab34`.
<img width="179" height="149" alt="image" src="https://github.com/user-attachments/assets/6635a71c-5a8a-4183-a4eb-730d0054429f" />

---
### Gradients

```yaml
"<gradient:red:gold>Legendary Horse</gradient>"
```
<img width="292" height="35" alt="image" src="https://github.com/user-attachments/assets/47d59d78-1350-4722-9941-3c34a41e6467" />

Result:

Smooth gradient text.

---
### Rainbow
```yaml
"<rainbow>BetterHorses</rainbow>"
```
<img width="205" height="36" alt="image" src="https://github.com/user-attachments/assets/1eb16b3a-39e2-4051-9e60-a85db2601be5" />

---
### Decorations

```text
"<bold>Bold</bold>"
"<italic>Italic</italic>"
"<underlined>Underlined</underlined>"
"<strikethrough>Striked</strikethrough>"
```
<img width="169" height="207" alt="image" src="https://github.com/user-attachments/assets/931b037b-c12d-4778-811d-90bdd4e9bdad" />

---
### Combined formatting
```yaml
"<bold><gradient:gold:yellow>%name%</gradient></bold>"
```

---
### Hover text

```yaml
"<hover:show_text:'A mighty horse'>%name%</hover>"
```
<img width="337" height="87" alt="image" src="https://github.com/user-attachments/assets/87a97ce2-2de1-4642-9280-76b083ad9ea5" />

Hovering over the text shows additional info.

---
### Click events

```yaml
"<click:run_command:'/horse info'>Click here</click>"
```

Clicking executes a command.
Hover and click events apply to chat messages. They do not make horse item names or lore interactive.

---

MiniMessage can be used in all messages.

This allows highly advanced UI customization.

---
# PlaceholderAPI Integration
BetterHorses supports PlaceholderAPI. The relevant expansion or provider plugin must also be installed, and a player context must be available for player placeholders.

This allows you to inject placeholders from:
- Other plugins
- Economy plugins
- LuckPerms
- Player stats
- Custom PlaceholderAPI expansions

Example:

```yaml
messages:
  horse-item-name: "<gold>%player_name%'s Horse</gold>"
```

Result:

```text
Luis's Horse
```

---
## PlaceholderAPI Examples
### Player name

```text
%player_name%
```

---

### Player health

```text
%player_health%
```

---
### Economy balance

```text
%vault_eco_balance%
```

---
### LuckPerms prefix

```text
%luckperms_prefix%
```

---
### Playtime

```text
%statistic_hours_played%
```

---

Combined example:

```yaml
messages:
  horse-item-name: "<gold>%player_name%'s %name%</gold>"
```

---
# BetterHorses Built-in Placeholders
BetterHorses has many built-in placeholders:
| Placeholder | Description |
|---|---|
| `%name%` | Horse name |
| `%gender%` | Horse gender |
| `%mount%` | Horse type |
| `%trait%` | Current trait |
| `%speed%` | Speed value |
| `%jump%` | Jump value |
| `%health%` | Health value; mounted `/horse info` displays current and maximum health together |
| `%max%` | Maximum health in the health lore line |
| `%current_health%` | Current health in debug and inspection contexts |
| `%max_health%` | Maximum health in mounted debug and inspection contexts |
| `%value%` | The value for the current lore line, such as health, speed, jump, or growth stage |
| `%growth_stage%` | Growth stage from `1` to `10` in debug and inspection contexts |
| `%growth_percent%` | Growth stage multiplied by 10 in inspection text |
| `%owner%` | Horse owner |
| `%neutered%` | Neutered state |
| `%subcommands%` | Available subcommands in `/horse` usage messages |
Placeholders are specific to the field being formatted. For example, item names support `%name%` and `%gender%`, while ordinary stat lore uses `%value%` and health lore also supports `%max%`. Debug and inspection text provide their own additional placeholders; the full list is not available in every field.
---
# Notes
- The listed placeholders are only available in the betterhorses configuration and are not accessible via PlaceholderAPI directly.
- You can use both `&` color codes and MiniMessage together.
- MiniMessage is recommended for modern formatting.
- PlaceholderAPI placeholders work only if PlaceholderAPI is installed.
- Invalid placeholders will simply display as raw text.
- Incorrect MiniMessage syntax may break formatting.
