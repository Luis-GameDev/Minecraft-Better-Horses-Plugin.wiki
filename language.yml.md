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
- `horse-info` → Debug formatting for `/horse info`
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
horse-despawned: "Your %mount% has been successfully despawned."
```

This allows full customization of wording.

Examples:

```yaml
horse-despawned: "Your loyal %mount% has returned to your inventory."
cant-spawn: "You cannot summon your %mount% here."
```

---

# Horse Item Display

BetterHorses uses the language file for horse item names and lore.

Example:

```yaml
horse-item-name: "<gold>%name% %gender%</gold>"
lore-speed: "Speed: %value%"
lore-jump: "Jump: %value%"
lore-health: "Health: %value% / %max%"
```

This means you can fully redesign the horse item appearance.

Example:

```yaml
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
progress-bar:
  filled-char: "■"
  empty-char: "■"
  filled-color: "&b"
  empty-color: "&8"
```

You can completely redesign this.

Example:

```yaml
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
horse-info:
  mounted-horse:
    - "&eHealth: &f%health%"
    - "&eSpeed: &f%speed%"
```

You can add or remove lines as you like.

---

# MiniMessage Integration

BetterHorses fully supports MiniMessage formatting.

This allows advanced formatting far beyond normal `&` color codes.

Example:

```yaml
horse-item-name: "<gold>%name%</gold>"
```

---

## MiniMessage Examples

### Colors

```yaml
"<red>Red Text</red>"
"<gold>Gold Text</gold>"
"<green>Green Text</green>"
```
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
"<rainbow>Epic Horse</rainbow>"
```
<img width="205" height="36" alt="image" src="https://github.com/user-attachments/assets/1eb16b3a-39e2-4051-9e60-a85db2601be5" />

---

### Decorations

```yaml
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

---

MiniMessage can be used in all messages.

This allows highly advanced UI customization.

---

# PlaceholderAPI Integration

BetterHorses supports PlaceholderAPI.

This allows you to inject placeholders from:

- Other plugins
- Economy plugins
- LuckPerms
- Player stats
- Custom PlaceholderAPI expansions

Example:

```yaml
horse-item-name: "<gold>%player_name%'s Horse</gold>"
```

Result:

```text
Luis's Horse
```

---

## PlaceholderAPI Examples

### Player name

```yaml
%player_name%
```

---

### Player health

```yaml
%player_health%
```

---

### Economy balance

```yaml
%vault_eco_balance%
```

---

### LuckPerms prefix

```yaml
%luckperms_prefix%
```

---

### Playtime

```yaml
%statistic_hours_played%
```

---

Combined example:

```yaml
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
| `%health%` | Current health |
| `%max%` | Maximum health |
| `%growth_stage%` | Growth progress |
| `%owner%` | Horse owner |
| `%neutered%` | Neutered state |

These can be used everywhere where supported.

---

# Notes

- You can use both `&` color codes and MiniMessage together.
- MiniMessage is recommended for modern formatting.
- PlaceholderAPI placeholders work only if PlaceholderAPI is installed.
- Invalid placeholders will simply display as raw text.
- Incorrect MiniMessage syntax may break formatting.