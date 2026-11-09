# Configuration

This page explains the `config.yml` file of BetterHorses.

The config controls horse stats, breeding mutations, mount types, horse items, traits, training, trample, cooldowns, and gameplay features.

---
## World Filter

```yaml
world-filter:
  mode: BLACKLIST
  worlds:
    - PlaceholderWorld
```
Controls which worlds can use BetterHorses. `BLACKLIST` disables the listed worlds; `WHITELIST` enables only the listed worlds.
Entries accept world names or UUIDs, ignoring case. BetterHorses commands are hidden and blocked in disabled worlds.

---
## Stats Display

```yaml
stats:
  display-mode: RAW
```
Controls how horse stats are displayed in horse item lore.
| Value | Description |
|---|---|
| `RAW` | Shows internal Minecraft values for speed and jump strength.|
| `BLOCKS` | Converts speed to blocks per second and jump strength to jump height in blocks.|
<img width="495" height="373" alt="image" src="https://github.com/user-attachments/assets/82562077-a6b5-4e48-9e91-964e002c9932" />
<img width="492" height="377" alt="image" src="https://github.com/user-attachments/assets/387a74c7-4390-4a39-b86e-59f61a71628e" />

---
## Command Aliases
```yaml
command-aliases:
  - bh
  - horses
```

Adds custom aliases for `/horse`.

---
## Debug Mode

```yaml
debug:
  enabled: false
```

When enabled, BetterHorses writes detailed debug logs to console and enables `/horse info`.

---
## Horse Inspection

```yaml
horse-inspection:
  enabled: true
  only-tamed: true
  duration-seconds: 10
  height-offset: 0.5
  view-range: 16
```
Sneak and right-click a supported tamed mount with an empty main hand to view its stats. Set `only-tamed` to `false` to allow inspecting untamed mounts. Requires `betterhorses.inspect`.
Only the inspecting player sees the display. It follows the mount and is not saved to the world. Inspections close before mounting or breeding and are unavailable during love mode. Marked leftovers from older versions are also removed when their entities load.
| Option | Description |
|---|---|
| `enabled` | Enables private inspection. Defaults to `true`. |
| `only-tamed` | Restricts inspection to tamed mounts. Defaults to `true`; set to `false` to allow untamed mounts. |
| `duration-seconds` | How long the display remains visible. |
| `height-offset` | Additional height above the mount's passenger position, from `0` to `8` blocks. |
| `view-range` | Maximum distance before the display closes, from `1` to `64` blocks. |
Text and colors are configured under `horse-inspection` in `language.yml`.

---
## Horse Neutering
```yaml
horse-neutering:
  enabled: true
  shears-enabled: false
```
`enabled` is available in both versions. Setting it to `false` blocks all new neutering throughout the plugin. After `/horse reload`, `/horse neuter` is removed from available commands, help, and tab completion. Existing neutered mounts keep their permanent status.
`shears-enabled` is available in both versions and defaults to `false`. When enabled, players can sneak and right-click their tamed mount with shears in the main hand. Requires `betterhorses.neuter`; `betterhorses.bypass` allows using it on another owner's mount. Normal durability rules apply, including Unbreaking, unbreakable tools, and Creative mode.
See [/horse neuter](https://github.com/Luis-GameDev/Minecraft-Better-Horses-Plugin/wiki/command_neuter).

---
## Postprocessing Shaders
```yaml
postprocessing-shaders:
  enabled: false
  default-namespace: minecraft
  rules: {}
```

Optional client screen effects. Requires Minecraft **26.3** and the supported Paper/Folia post-effects API. It remains inactive on unsupported servers.
See [Postprocessing Shaders](https://github.com/Luis-GameDev/Minecraft-Better-Horses-Plugin/wiki/postprocessing‐shaders) for rule syntax, conditions, and resource-pack requirements.

---
## Mutation Factor
```yaml
mutation-factor:
  health: 3.0
  speed: 0.05
  jump: 0.05
```

Controls how much a child mount can mutate when bred.
Example: `health: 3.0` means the child can have up to `±3 HP` compared to the average health of both parents.
Each supported mount type can also have separate mutation settings:
```yaml
mutation-factor:
  skeleton-horses:
    health: 3.0
    speed: 0.05
    jump: 0.05
  zombie-horses:
    health: 3.0
    speed: 0.05
    jump: 0.05
  camels:
    health: 3.0
    speed: 0.05
    jump: 0.05
  llamas:
    health: 3.0
    speed: 0.05
    jump: 0.05
  mules:
    health: 3.0
    speed: 0.05
    jump: 0.05
  donkeys:
    health: 3.0
    speed: 0.05
    jump: 0.05
```
---
## Max Stats
```yaml
max-stats:
  health: 300.0
  speed: 0.4
  jump: 1.2
```

Defines the highest base stats offspring can receive at birth. Training bonuses are applied separately and can exceed these limits.

Each supported mount type can have separate limits.

---
# Horse Item Configuration

Horse items are the items players receive when despawning a mount. They store the mount’s stats, gender, trait, training progress, texture data, and other BetterHorses data.
In the following horse-item and general-settings sections, examples without their parent section are fragments of the existing `settings` section. Individual texture fields belong under `settings.texture`, and lore entries belong inside `settings.horse-item-lore-layout`.

---
## Horse Item Material
```yaml
settings:
  horse-item: SADDLE
```

Controls which Minecraft item is used as the base item for stored horses.

Example:

```yaml
settings:
  horse-item: LEATHER_HORSE_ARMOR
```
Use any valid Bukkit material name.

---
## Horse Item Texture / Model Settings
```yaml
settings:
  texture:
    override-texture-data: false
    custom-model-data: 0
    item-model: ""
    cit-string: ""
    model-string: ""
```
This section controls custom resource pack integration for horse items.
| Option | Description |
|---|---|
| `custom-model-data` | Applies CustomModelData to the horse item. |
| `item-model` | Applies a modern item model reference where supported. |
| `cit-string` | Stores a CIT-compatible texture string. |
| `model-string` | Stores a custom model string. |
---
## CustomModelData

```yaml
custom-model-data: 1001
```

Useful for resource packs that use CustomModelData.
If set to `0`, no CustomModelData is applied.

---
## Item Model

```yaml
item-model: "betterhorses:warhorse"
```

Used for modern item model systems.

Leave empty to disable it:

```yaml
item-model: ""
```

---
## CIT String

```yaml
cit-string: "warhorse"
```

Can be used by external CIT/resource pack systems.

Leave empty to disable it:

```yaml
cit-string: ""
```

---
## Model String
```yaml
model-string: "betterhorses/warhorse"
```

Stores a custom model identifier on the horse item.

Leave empty to disable it.

---
## Override Texture Data

```yaml
override-texture-data: false
```
Controls whether config-defined texture data should override texture data stored on horse items or provided through the API.
| Value | Behavior |
|---|---|
| `false` | Config acts as a default. API/item texture data can override it. |
| `true` | Config texture values always override stored/API texture data. |

Use `true` if you want all horse items to always use the same configured appearance.
---
## Horse Item Lore Layout
```yaml
settings:
  horse-item-lore-layout:
    - stats:
        - gender
        - health
        - speed
        - jump
        - growth
        - blank
    - training:
        - riding
        - brushing
        - feeding
        - blank
    - trait
    - neutered
```
Controls which lore lines are shown on horse items and in what order.
| Entry | Description |
|---|---|
| `gender` | Shows the mount gender. |
| `health` | Shows health. |
| `speed` | Shows speed. |
| `jump` | Shows jump strength. |
| `growth` | Shows growth progress. |
| `training` | Parent section for training lines. |
| `riding` | Shows riding training. |
| `brushing` | Shows brushing training. |
| `feeding` | Shows feeding training. |
| `trait` | Shows the mount trait. |
| `neutered` | Shows whether the mount is castrated. |
| `blank` | Adds an empty lore line. |
---
## Custom Literal Lore Lines
You can add custom lore lines using:

```yaml
- literal:&7Your custom text
```

Example:

```yaml
horse-item-lore-layout:
  - literal:&8Special Mount
  - stats:
      - gender
      - health
      - speed
      - jump
  - blank
  - trait
```

---
## Nested Lore Sections

Nested sections make sure child lines only appear if the parent section resolves to a visible line.

Example:

```yaml
- training:
    - riding
    - brushing
    - feeding
```

---
# Mount Types
```yaml
settings:
  mount-types:
    skeleton-horses: true
    zombie-horses: true
    camels: false
    llamas: false
    mules: true
    donkeys: true
```

Controls which mount types BetterHorses should manage.
| Option | Description |
|---|---|
| `skeleton-horses` | Enables skeleton horse support. |
| `zombie-horses` | Enables zombie horse support. |
| `camels` | Enables camel support. |
| `llamas` | Enables llama support. |
| `mules` | Enables mule support. |
| `donkeys` | Enables donkey support. |
Normal horses are always supported.

---
## Chested Mount Despawn

```yaml
allow-chested-mount-despawn: false
```
Controls whether chest-capable mounts like donkeys and mules can be despawned while carrying a chest.

When enabled, the chest and its contents are stored in the horse item and restored when spawned again.

This feature is disabled by default to prevent this from being abused as an advanced storage method.

---
## Breeding Settings
```yaml
allow-same-gender-breeding: false
breeding-cooldown: 300
male-ignore-cooldown: true
```
| Option | Description |
|---|---|
| `allow-same-gender-breeding` | Allows two mounts of the same gender to breed. |
| `breeding-cooldown` | Time in seconds before a mount can breed again. |
| `male-ignore-cooldown` | If true, male mounts ignore the breeding cooldown. |

Set cooldown to `0` to disable breeding cooldowns.

---
## Mount Ownership
```yaml
restrict-mounting-to-owner: false
```
If enabled, mounting and despawning a tamed mount are restricted to its owner. Players with `betterhorses.bypass` can bypass the riding restriction; `/horse despawn` still requires ownership.

---
## Skeleton Horse Mounting

```yaml
mountable-skeleton-horses: true
```

Makes skeleton horses mountable like vanilla horses, including skeleton horses spawned from spawn eggs.

---
## Right-Click Spawning

```yaml
allow-rightclick-spawn: true
```

Allows players to spawn stored horse items by right-clicking them.

---
## Automatic Mounting and Storage
```yaml
settings:
  allow-automatic-mounting: false
  allow-automatic-dismount: false
```
Both settings are disabled by default and available in Standard and Folia.

With `allow-automatic-mounting`, an eligible adult mount is boarded after a successful right-click or `/horse spawn`. Hold sneak to spawn without boarding. Requires `betterhorses.automaticmounting` and `betterhorses.mount`. Growth riding thresholds, enabled mount types, owner restrictions, world filtering, and native mount-event cancellation still apply.

With `allow-automatic-dismount`, starting to sneak while riding stores the mount as a horse item after the sneak event is accepted. Requires `betterhorses.automaticdismounting` and `betterhorses.despawn`, and uses the same ownership, chest-storage, world-filter, and API-event checks as `/horse despawn`. Teleportation, death, and forced exits do not automatically store the mount.

---
## Rider Invulnerability

```yaml
rider-invulnerable: false
```

If enabled, players riding a mount cannot be damaged.

---
## Step Height Fix

```yaml
fix-step-height: true
```

Fixes a vanilla issue where mounted horses cannot smoothly climb from path blocks onto full blocks.

Only applies to mounted horses.

---
## Mounted Damage Boost
```yaml
mounted-damage-boost:
  enabled: false
  percentage: 25.0
```

Increases melee damage while riding a mount.

Example: `25.0` means the rider deals `25%` more melee damage while mounted.

---
## Block Speed Effects
```yaml
settings:
  block-speed-effects:
    enabled: false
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
Applies the configured speed or slowness effect while a ridden mount stands on a matching block. The default entries affect normal horses; add entries for other enabled mount types as needed.
Supported effects are `SLOWNESS_I`, `SLOWNESS_II`, `SPEED_I`, `SPEED_II`, and `SPEED_III`. The old `sand-slowness` setting is no longer used.

See [Block Speed Effects](https://github.com/Luis-GameDev/Minecraft-Better-Horses-Plugin/wiki/block‐speed‐effects).

---
## Trait Particle Indicator
```yaml
trait-particle-indicator: true
```

Shows particles around traited horses.

Disabling this can slightly improve performance.

---
## Cooldown Display
```yaml
cooldown-display:
  enabled: true
  show-bossbar-indicator: false
  show-hotbar-indicator: true
```

Controls how trait cooldowns are displayed.
| Option | Description |
|---|---|
| `enabled` | Enables or disables cooldown display completely. |
| `show-bossbar-indicator` | Shows cooldown as a bossbar. |
| `show-hotbar-indicator` | Shows cooldown above the hotbar. |

---
# Horse Growth Settings
```yaml
horse-growth-settings:
  enabled: true
  time-until-adult: 3
  ride-and-breed-threshhold: 7
  max-size: 1.3
```
Controls custom horse growth.
Java `21+` is required. Visible size scaling requires the server's `SCALE` attribute, which is unavailable on Minecraft `1.20.4`.
| Option | Description |
|---|---|
| `enabled` | Enables custom growth scaling. |
| `time-until-adult` | Minutes from newborn stage 1 to fully grown stage 10, through nine equal time intervals. Growth pauses while occupied. |
| `ride-and-breed-threshhold` | Growth stage at which riding and breeding become possible. Defaults to `7`; growth continues to stage 10. |
| `max-size` | Stage-10 baseline size before individual random-size variation. |
Example:

```yaml
max-size: 1.3
```
The stage-10 baseline is `30%` larger than vanilla size. Individual random-size variation is applied afterward.

Additional growth toggles for optional mount types belong under `horse-growth-settings.mount-types`. Their general support must also be enabled.

See [Horse Growth](https://github.com/Luis-GameDev/Minecraft-Better-Horses-Plugin/wiki/Growth).

---
## Individual Random Size

This is a separate top-level section:
```yaml
random-size-factor:
  enabled: true
  factor: 0.1
```
Enabled by default. A factor of `0.1` allows each mount to be up to `10%` smaller or larger than its growth-calculated size. The effective factor is bounded to `0.0`–`0.99`.
Each mount receives its own persistent multiplier, saved on the mount and its horse item. Missing values are assigned once; foals receive independent values rather than inheriting their parents' size. The multiplier is applied after the growth-stage calculation and is not displayed in item lore or the inspection display.
Changing `factor` affects new assignments. Disabling the feature retains saved values for later reuse. It also works with vanilla aging when custom growth is disabled; visible variation requires the `SCALE` attribute.
---
# Trample

```yaml
trample:
  enabled: false
```

Trample allows ridden mounts to damage and knock back entities they run through.

An event check allows for protection plugins like WorldGuard to prevent trampling in certain areas.

---
## Trample Mount Types

```yaml
trample:
  mount-types:
    horse: true
    skeleton-horses: true
    zombie-horses: true
    camels: false
    llamas: false
    mules: false
    donkeys: false
```

Controls which mount types can use trample.
---
## Trample Settings
```yaml
damage: 4.0
knockback: 1.5
radius: 1.2
cooldown-ticks: 20
affect-players: true
affect-mobs: true
hit-angle-degrees: 90.0
min-speed: 0.15
```
| Option | Description |
|---|---|
| `damage` | Damage dealt to trampled entities. |
| `knockback` | Knockback strength. |
| `radius` | Detection radius around the mount. |
| `cooldown-ticks` | Cooldown per target. |
| `affect-players` | Whether players can be trampled. |
| `affect-mobs` | Whether mobs can be trampled. |
| `hit-angle-degrees` | Forward cone angle for detecting targets. |
| `min-speed` | Minimum movement speed required. |
Set `min-speed` to `0` to remove the minimum speed threshold. The mount must still move.
---
# Traits

```yaml
traits:
  enabled: true
```

Master toggle for the trait system.

If this is set to `false`, all traits are disabled.

---
## Common Trait Options
Most traits use these options:
| Option | Description |
|---|---|
| `enabled` | Enables or disables the trait. |
| `chance` | Chance to receive the trait through breeding. |
| `particle` | Particle shown for the trait. |
| `duration` | Duration of the trait effect. |
| `cooldown` | Cooldown before the trait can be used again. |
| `radius` | Radius of the trait effect. |
| `strength` | Strength of the effect. |

---
## Trait Chance

Example:

```yaml
chance: 0.005
```
Means `0.5%`.
| Value | Chance |
|---|---|
| `0.01` | `1%` |
| `0.005` | `0.5%` |
| `0.001` | `0.1%` |
---
## Available Traits
| Trait | Description |
|---|---|
| `hellmare` | Creates a fire trail around the horse while active and grants Fire Resistance to the horse and rider. |
| `fireheart` | Applies Fire Resistance to the horse and rider while ridden. |
| `dashboost` | Becomes significantly faster when activated. |
| `featherhooves` | Applies Slow Falling to the horse and rider while ridden. |
| `frosthooves` | Turns nearby water into ice. |
| `kickback` | Knocks nearby living entities away when activated. |
| `ghosthorse` | Becomes invisible when pressed. |
| `skyburst` | Launches nearby living entities upward when landing after a jump. |
| `revenantcurse` | Applies Blindness, Nausea, and Slowness to direct attackers while active. |
| `undead` | Transforms into a skeleton horse instead of dying from a fatal hit. |
| `heavenhooves` | Replaces jumps with upward and forward boosts and grants Slow Falling. |
---
## Undead Trait
```yaml
undead:
  enabled: true
  chance: 0.01
  particle: SOUL
  transform-back-item: ENCHANTED_GOLDEN_APPLE
  transform-back-animation: true
```
The Undead trait allows a non-skeleton mount to transform into a skeleton horse instead of dying from a fatal hit. The skeleton form can still take damage and die.

The transformed skeleton horse can be changed back using the configured item.

---
# Training

```yaml
training:
  enabled: true
```

Master toggle for the horse training system.
Training allows mounts to improve over time through riding, brushing, and feeding.

---
## Training Lore

```yaml
training:
  lore:
    enabled: true
```
Controls whether training progress is shown on horse item lore.

---
## Training Progress Bar

The following fragment belongs under `training.lore`:

```yaml
progress-bar:
  length: 15
  hide-on-complete: true
  combine-all-complete: true
```
| Option | Description |
|---|---|
| `length` | Length of the progress bar. |
| `hide-on-complete` | Replaces completed bars with “Complete”. |
| `combine-all-complete` | Combines all finished categories into one complete message. |

---
## Riding Training
The following fragment belongs under `training.categories`:

```yaml
riding:
  enabled: true
  units-per-percent: 100.0
  bonus-percent-per-progress-percent: 0.2
```

Riding training increases speed.
| Option | Description |
|---|---|
| `units-per-percent` | Blocks ridden required for 1% progress. |
| `bonus-percent-per-progress-percent` | Speed bonus gained per 1% progress. |

---
## Brushing Training

The following fragment belongs under `training.categories`:
```yaml
brushing:
  enabled: true
  item: BRUSH
  cooldown-seconds: 180
  units-per-use: 2.0
  units-per-percent: 1.0
  bonus-percent-per-progress-percent: 0.2
```
Brushing training increases jump strength.
| Option | Description |
|---|---|
| `item` | Item used for brushing. |
| `cooldown-seconds` | Cooldown between brushing uses. |
| `units-per-use` | Training units gained per brush use. |
| `units-per-percent` | Units required for 1% progress. |
| `bonus-percent-per-progress-percent` | Jump bonus gained per 1% progress. |
---
## Feeding Training

The following fragment belongs under `training.categories`:
```yaml
feeding:
  enabled: true
  cooldown-seconds: 180
  units-per-percent: 2.0
  bonus-percent-per-progress-percent: 0.2
```

Feeding training increases max health.

---
## Food Values

The following fragment belongs under `training.categories.feeding`:
```yaml
food-values:
  WHEAT: 1.0
  APPLE: 1.0
  CARROT: 1.0
  SUGAR: 1.0
  HAY_BLOCK: 2.0
  GOLDEN_CARROT: 3.0
  GOLDEN_APPLE: 5.0
  ENCHANTED_GOLDEN_APPLE: 8.0
```
Controls how much training value each food item gives after a successful feed. The mount must accept the food and feeding must cause an actual effect. Adding a food value does not make a mount accept that food; for example, plain carrots do not count for normal horses.

---
# Recommended Defaults

For a mostly vanilla-friendly setup:
```yaml
stats:
  display-mode: BLOCKS

settings:
  restrict-mounting-to-owner: true
  allow-rightclick-spawn: true
  rider-invulnerable: false
  breeding-cooldown: 300
trample:
  enabled: false

training:
  enabled: true
```

---
# Notes

- Always use valid Bukkit material names.
- Unknown particle names and particles requiring additional data use a safe fallback.
- Keep backups before changing large config sections.
- Restart the server or reload BetterHorses after editing the config.
