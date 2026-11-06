# 🐎 BetterHorses Developer API

The BetterHorses API provides public developer-facing hooks for creating, inspecting, modifying, converting, and reacting to BetterHorses mounts without directly accessing internal plugin implementation details.
### Packages

```java
me.luisgamedev.betterhorses.api
me.luisgamedev.betterhorses.api.events
```

---
<a id="api-reference"></a>
## 📖 API Reference
- [`BetterHorsesAPI`](#betterhorses-api) — Main API entry point
- [`BetterHorse`](#better-horse) — Wrapper for an in-world BetterHorses mount
- [`BetterHorseItem`](#better-horse-item) — Wrapper for a BetterHorses horse item
- [`HorseItemTextureData`](#horse-item-texture-data) — Texture and model data container
- [`BetterHorseKeys`](#better-horse-keys) — Stable BetterHorses PDC keys
- [Events](#events)
  - [`BetterHorseSpawnEvent`](#better-horse-spawn-event)
  - [`BetterHorseDespawnEvent`](#better-horse-despawn-event)
  - [`BetterHorseBreedEvent`](#better-horse-breed-event)
  - [`BetterHorseNeuterEvent`](#better-horse-neuter-event)
  - [`BetterHorseAbilityUseEvent`](#better-horse-ability-use-event)
  - [`HorseTrampleEvent`](#horse-trample-event)
- [Usage Examples](#usage-examples)
- [Important API Notes](#important-api-notes)
- [Common Imports](#common-imports)
- [Compatibility](#compatibility)
---
<a id="betterhorses-api"></a>
# 🔧 `BetterHorsesAPI`

`BetterHorsesAPI` is the primary entry point for interacting with BetterHorses.

```java
import me.luisgamedev.betterhorses.api.BetterHorsesAPI;
```
## Creating Horse Items
### `createHorseItem(...)`
```java
ItemStack createHorseItem(
    @Nonnull double health,
    @Nonnull double speed,
    @Nonnull double jump,
    @Nonnull String gender,
    @Nullable String name,
    @Nullable Player owner,
    @Nullable Inventory targetInventory,
    @Nullable boolean dropIfFull,
    @Nullable String traitOverride,
    @Nonnull boolean isNeutered,
    @Nonnull Integer growthStage,
    @Nullable SupportedMountType mountType
)
```
Creates a fully tagged BetterHorses item using the configured horse-item material, lore formatting, and texture settings.
The generated item contains the metadata required to reconstruct the mount, including:

- Maximum and current health
- Movement speed
- Jump strength
- Gender
- Owner UUID, when supplied
- Display name
- Horse color and style
- Growth stage
- Hidden individual size multiplier
- Mount type
- Trait
- Neutered state
- Training data
- Texture/model data
### Parameter Behavior
#### `owner`

May be `null`.

When supplied, the player's UUID is stored as the owner of the generated horse item.

The owner parameter is **not** used to determine where the item is dropped if the target inventory is full.
#### `targetInventory`

When supplied, BetterHorses attempts to insert the generated horse item directly into this inventory. The method still returns the generated item; do not give that return value to the player again after successful insertion.
#### `dropIfFull`
If the target inventory cannot accept the generated item and `dropIfFull` is `true`, the item is dropped at the location associated with the provided `targetInventory`. This requires an inventory with a non-null world location. For inventories without a world location, pass `null` for `targetInventory` and handle inventory insertion and leftovers yourself.

`dropIfFull` is a primitive `boolean`; pass `true` or `false`, not `null`.
#### `growthStage`

Valid range:

```text
1 - 10
```

A `null` value defaults to `10`. Explicit values outside this range throw `IllegalArgumentException`.

The stat values must be finite and positive, and `gender` must be `male` or `female`; invalid data also throws `IllegalArgumentException`.
#### `isNeutered`

The requested neutered flag is applied only when `horse-neutering.enabled` is `true`. Disabling that setting prevents newly created items from being neutered, even when `isNeutered` is `true`. Existing neutered mounts keep their saved status.
#### `mountType`

May be `null`.

When no mount type is supplied, BetterHorses defaults to:

```java
SupportedMountType.HORSE
```
#### `traitOverride`

When provided, BetterHorses attempts to assign the specified trait if:

- Traits are enabled globally
- The requested trait exists
- The requested trait is enabled

Using:

```text
none
```

prevents the supplied override from assigning a trait.
When `traitOverride` is `null`, BetterHorses may randomly select an enabled trait according to its configured chance.
---
### `createHorseItem(...)` with Texture Data
```java
ItemStack createHorseItem(
    @Nonnull double health,
    @Nonnull double speed,
    @Nonnull double jump,
    @Nonnull String gender,
    @Nullable String name,
    @Nullable Player owner,
    @Nullable Inventory targetInventory,
    @Nullable boolean dropIfFull,
    @Nullable String traitOverride,
    @Nonnull boolean isNeutered,
    @Nonnull Integer growthStage,
    @Nullable SupportedMountType mountType,
    @Nullable HorseItemTextureData textureData
)
```
Creates a horse item while explicitly supplying texture/model information.
Supported texture values are:

- Custom Model Data
- Item Model
- CIT string
- Model string

The regular `createHorseItem(...)` overload uses BetterHorses' configured texture data automatically.
### Texture Override Behavior

The following configuration option controls how custom texture data is resolved:

```yaml
settings:
  texture:
    override-texture-data: false
```
| Value | Behavior |
|---|---|
| `false` | Explicit/stored values are preferred. Missing values fall back to configured values. |
| `true` | BetterHorses' configured texture data takes precedence. |

---
## Getting API Wrappers
### Entity → `BetterHorse`

```java
@Nullable BetterHorse getBetterHorse(AbstractHorse horse)
```

Attempts to wrap an in-world mount as a [`BetterHorse`](#better-horse).

```java
BetterHorse betterHorse = BetterHorsesAPI.getBetterHorse(horse);
if (betterHorse != null) {
    double health = betterHorse.getMaxHealth();
    double speed = betterHorse.getSpeed();
    double jump = betterHorse.getJump();
}
```
Returns `null` if the supplied entity is not recognized as a BetterHorses mount.

---
### ItemStack → `BetterHorseItem`

```java
@Nullable BetterHorseItem getBetterHorse(ItemStack item)
```

Attempts to wrap an item as a [`BetterHorseItem`](#better-horse-item).
```java
BetterHorseItem horseItem = BetterHorsesAPI.getBetterHorse(item);
if (horseItem != null) {
    Optional<Double> health = horseItem.getHealth();
    Optional<Double> speed = horseItem.getSpeed();
    Optional<Double> jump = horseItem.getJump();
}
```

Returns `null` if the item is not recognized as a BetterHorses horse item.

---
## Item ↔ Entity Conversion
### Horse Item → Entity

```java
@Nullable AbstractHorse toHorse(
    @Nonnull ItemStack item,
    @Nonnull Player player
)
```
Spawns an in-world BetterHorses mount using the metadata stored on a horse item.

The mount is spawned at the supplied player's location. A valid saved owner UUID is preserved; the supplied player becomes the owner only when the saved owner is missing or invalid.
Applicable stored data is restored, including:
- Maximum and current health
- Speed
- Jump strength
- Base stats
- Gender
- Growth stage
- Growth scale
- Hidden individual size multiplier
- Mount type
- Trait
- Neutered state
- Breeding cooldown
- Persistent ability cooldowns
- Custom name
- Horse color and style
- Saddle
- Armor
- Chested state and chest contents
- Training progress
- Training cooldowns
- Texture/model metadata
- Undead transformation metadata
The method returns `null` when the item cannot be converted or the mount cannot be spawned.
> [!IMPORTANT]
> `toHorse(...)` does **not** consume or remove the supplied `ItemStack`.
>
> Your plugin is responsible for removing the source item when appropriate.
> [!NOTE]
> `toHorse(...)` does not automatically fire `BetterHorseSpawnEvent`.
>
> Use [`callCancellableSpawnEvent(...)`](#call-cancellable-spawn-event) when your custom spawn mechanic should expose the BetterHorses spawn event and respect cancellation. If it returns `true`, remove the newly spawned mount and keep the source item.

---
### Entity → Horse Item

```java
@Nullable ItemStack toItem(
    @Nonnull AbstractHorse horse,
    @Nullable Player ownerOverride
)
```
Creates a BetterHorses horse item representing an in-world mount.

Applicable mount data is preserved, including:

- Stats
- Current health
- Ownership
- Growth
- Traits
- Equipment
- Training data
- Texture data
- Chest data
- BetterHorses metadata

The mount's existing Bukkit owner is stored when available. `ownerOverride` supplies a fallback owner only when the mount has no Bukkit owner; it does not replace an existing native owner.
The method returns `null` if the mount cannot be converted, including when its inventory cannot be serialized safely. Keep the source mount when conversion fails.

Chested mounts cannot be converted while the following setting is disabled:

```yaml
settings:
  allow-chested-mount-despawn: false
```
> [!IMPORTANT]
> `toItem(...)` does **not** remove the supplied entity.
>
> Your plugin is responsible for removing the mount after a successful conversion.
> [!NOTE]
> `toItem(...)` does not automatically fire `BetterHorseDespawnEvent`.
>
> Use [`callDespawnEvent(...)`](#call-despawn-event) when your custom despawn mechanic should expose the BetterHorses despawn event.

---
## Item / Entity Checks
### `isBetterHorse(...)`

```java
boolean isBetterHorse(Entity entity)
```

Checks whether an entity is recognized as a BetterHorses mount.

```java
if (BetterHorsesAPI.isBetterHorse(entity)) {
    // BetterHorses-managed mount
}
```

The method also recognizes older BetterHorses metadata layouts that may not contain the newer mount-type key.

---
### `isHorseItem(...)`

```java
boolean isHorseItem(ItemStack item)
```

Checks whether an `ItemStack` contains BetterHorses horse metadata.
```java
if (BetterHorsesAPI.isHorseItem(item)) {
    // BetterHorses horse item
}
```

Use this for lightweight checks when a full `BetterHorseItem` wrapper is unnecessary.

---
## Event Utility Methods

<a id="call-spawn-event"></a>
### `callSpawnEvent(...)`

```java
void callSpawnEvent(
    AbstractHorse horse,
    ItemStack sourceItem,
    BetterHorseSpawnEvent.SpawnCause cause
)
```

Manually fires a `BetterHorseSpawnEvent`.
```java
BetterHorsesAPI.callSpawnEvent(
    horse,
    sourceItem,
    BetterHorseSpawnEvent.SpawnCause.ITEM
);
```

This helper returns `void` and does not report cancellation or perform rollback. Use the cancellation-returning helper below when the result controls whether a custom spawn should continue. Choose one helper per attempt; do not dispatch both.

<a id="call-cancellable-spawn-event"></a>
### `callCancellableSpawnEvent(...)`
```java
boolean callCancellableSpawnEvent(
    AbstractHorse horse,
    @Nullable ItemStack sourceItem,
    BetterHorseSpawnEvent.SpawnCause cause
)
```

Manually fires `BetterHorseSpawnEvent` and returns `true` if a listener cancelled it. The helper itself does not remove the spawned mount or consume the source item.

```java
if (BetterHorsesAPI.callCancellableSpawnEvent(
        horse,
        sourceItem,
        BetterHorseSpawnEvent.SpawnCause.ITEM)) {
    horse.remove();
    return;
}
// Continue the successful spawn and consume exactly one source item.
```

---
<a id="call-despawn-event"></a>
### `callDespawnEvent(...)`

```java
boolean callDespawnEvent(
    AbstractHorse horse,
    ItemStack resultItem
)
```

Manually fires a `BetterHorseDespawnEvent`.

Returns `true` if a listener cancelled the event.

```java
if (BetterHorsesAPI.callDespawnEvent(horse, resultItem)) {
    return;
}

// Continue despawn logic
```

---
## Shader Refresh Utilities
```java
void refreshShaders(Player player)
void refreshMountShaders(Entity mount)
```

`refreshShaders(player)` requests a rule refresh after another plugin silently changes a placeholder, permission, or player state. It can be called from any thread; BetterHorses schedules the update on the player's owning thread.

`refreshMountShaders(mount)` refreshes the mount's riders after a direct mount-data change. Call it on the mount's owning thread.
See [Postprocessing Shaders](https://github.com/Luis-GameDev/Minecraft-Better-Horses-Plugin/wiki/postprocessing‐shaders#integration-refreshes).

---
## Texture Utilities
### `getConfiguredTextureData()`

```java
HorseItemTextureData getConfiguredTextureData()
```

Returns BetterHorses' currently configured texture/model information.

---
### `getTextureData(...)`

```java
HorseItemTextureData getTextureData(@Nonnull ItemStack item)
```

Reads BetterHorses texture/model information from an item.

```java
HorseItemTextureData texture =
        BetterHorsesAPI.getTextureData(item);
Integer customModelData = texture.getCustomModelData();
String itemModel = texture.getItemModel();
```

---
### `applyTextureData(...)`

```java
void applyTextureData(
    @Nonnull ItemStack item,
    @Nullable HorseItemTextureData textureData
)
```

Applies texture/model information to an existing item.

```java
HorseItemTextureData texture = new HorseItemTextureData(
    1001,
    "betterhorses:horse",
    null,
    null
);

BetterHorsesAPI.applyTextureData(item, texture);
```
Passing `null` clears the texture/model values handled by the API.

---

<a id="better-horse"></a>
# 🐴 `BetterHorse`
`BetterHorse` wraps an in-world `AbstractHorse` and provides convenient access to BetterHorses mount data.
> [!TIP]
> Prefer `BetterHorsesAPI.getBetterHorse(horse)` over directly constructing the wrapper so the entity is verified first.
## Method Reference
| Method | Return Type | Description |
|---|---|---|
| `getHandle()` | `AbstractHorse` | Returns the underlying Bukkit entity |
| `getMaxHealth()` | `double` | Gets maximum health |
| `setMaxHealth(double)` | `void` | Changes maximum health |
| `getSpeed()` | `double` | Gets movement speed |
| `setSpeed(double)` | `void` | Changes movement speed |
| `getJump()` | `double` | Gets jump strength |
| `setJump(double)` | `void` | Changes jump strength |
| `getTrait()` | `Optional<String>` | Gets the current trait key |
| `setTrait(String)` | `void` | Changes or removes the trait |
| `getGrowthStage()` | `Optional<Integer>` | Gets the stored growth stage |
| `setGrowthStage(int)` | `void` | Validates the stage and reconciles age and scale when custom growth is enabled |
| `getTextureData()` | `HorseItemTextureData` | Gets texture/model metadata |
| `setTextureData(...)` | `void` | Changes texture/model metadata |
### Stats
The stat setters synchronize the corresponding Bukkit attribute and BetterHorses PDC value.

```java
betterHorse.setMaxHealth(30.0);
betterHorse.setSpeed(0.3);
betterHorse.setJump(0.8);
```
### Trait

```java
betterHorse.setTrait("hellmare");
```

Passing `null` or a blank value removes the trait:

```java
betterHorse.setTrait(null);
```

Non-empty trait keys are stored in lowercase.
### Growth Stage

```java
Optional<Integer> stage = betterHorse.getGrowthStage();

betterHorse.setGrowthStage(8);
```
> [!IMPORTANT]
> Valid stages are `1` to `10`; other values throw `IllegalArgumentException`. With custom growth enabled for the mount, the setter immediately updates age, age lock, and size, including the saved individual size multiplier. Lowering an adult below the riding/breeding threshold clears love mode and ejects passengers. With custom growth disabled, the setter updates the saved stage without forcing the mount's vanilla age.
### Texture Data
```java
HorseItemTextureData texture = betterHorse.getTextureData();

betterHorse.setTextureData(new HorseItemTextureData(
    1001,
    "betterhorses:horse",
    null,
    null
));
```

Passing `null` removes the stored texture/model values.

---

<a id="better-horse-item"></a>
# 🎒 `BetterHorseItem`

`BetterHorseItem` wraps an `ItemStack` containing BetterHorses metadata.
> [!TIP]
> Prefer `BetterHorsesAPI.getBetterHorse(item)` so the item is verified before being wrapped.
## Method Reference
| Method | Return Type | Description |
|---|---|---|
| `getHandle()` | `ItemStack` | Returns the underlying item |
| `getHealth()` | `Optional<Double>` | Gets stored maximum health |
| `getSpeed()` | `Optional<Double>` | Gets stored movement speed |
| `getJump()` | `Optional<Double>` | Gets stored jump strength |
| `getMountType()` | `Optional<String>` | Gets the stored entity type |
| `getTextureData()` | `HorseItemTextureData` | Gets texture/model data |
| `setTextureData(...)` | `void` | Changes texture/model data |
### Example
```java
BetterHorseItem horseItem = BetterHorsesAPI.getBetterHorse(item);
if (horseItem != null) {
    horseItem.getHealth().ifPresent(health -> {
        // Use health
    });

    horseItem.getMountType().ifPresent(mountType -> {
        // Use mount type
    });
}
```

---

<a id="horse-item-texture-data"></a>
# 🎨 `HorseItemTextureData`

`HorseItemTextureData` represents texture/model references associated with BetterHorses items and mounts.
## Constructor
```java
HorseItemTextureData(
    @Nullable Integer customModelData,
    @Nullable String itemModel,
    @Nullable String citString,
    @Nullable String modelString
)
```

Example:

```java
HorseItemTextureData texture = new HorseItemTextureData(
    1001,
    "betterhorses:horse",
    "custom_horse",
    "horse_model"
);
```
## Method Reference
| Method | Return Type | Description |
|---|---|---|
| `getCustomModelData()` | `Integer` or `null` | Custom Model Data |
| `getItemModel()` | `String` or `null` | Item Model |
| `getCitString()` | `String` or `null` | CIT reference |
| `getModelString()` | `String` or `null` | Model reference |
| `isEmpty()` | `boolean` | Checks whether all values are unset |
| `empty()` | `HorseItemTextureData` | Creates empty texture data |
### Value Normalization
`HorseItemTextureData` automatically normalizes supplied values:

- `null` strings remain `null`
- Empty strings become `null`
- Whitespace-only strings become `null`
- Strings are trimmed
- Custom Model Data values `<= 0` become `null`

Create empty texture data with:

```java
HorseItemTextureData texture = HorseItemTextureData.empty();
```

---

<a id="better-horse-keys"></a>
# 🔑 `BetterHorseKeys`
`BetterHorseKeys` exposes the stable `NamespacedKey` constants used by BetterHorses.
These keys are intended to remain stable for backwards compatibility.

> [!TIP]
> Prefer `BetterHorse`, `BetterHorseItem`, and `BetterHorsesAPI` whenever they expose the functionality you need. Direct PDC access should generally be reserved for advanced integrations.
## Core Mount Data
```java
BetterHorseKeys.GENDER
BetterHorseKeys.CURRENT_HEALTH
BetterHorseKeys.HEALTH
BetterHorseKeys.SPEED
BetterHorseKeys.JUMP
BetterHorseKeys.OWNER
BetterHorseKeys.NAME
BetterHorseKeys.STYLE
BetterHorseKeys.COLOR
BetterHorseKeys.GROWTH_STAGE
BetterHorseKeys.VANILLA_AGE
BetterHorseKeys.MOUNT_TYPE
BetterHorseKeys.CAMEL_HUSK
BetterHorseKeys.TRAIT
BetterHorseKeys.NEUTERED
BetterHorseKeys.COOLDOWN
```
## Individual Size Data

```java
BetterHorseKeys.RANDOM_SIZE_MULTIPLIER
BetterHorseKeys.RANDOM_SIZE_APPLIED_SCALE
```

`RANDOM_SIZE_MULTIPLIER` stores the persistent individual multiplier as a `DOUBLE`. It is preserved by item/entity conversion and is not inherited by foals or displayed in item lore or inspection text.

`RANDOM_SIZE_APPLIED_SCALE` is an internal runtime marker for the last applied size. Avoid modifying this marker directly.
## Equipment Data

```java
BetterHorseKeys.SADDLE
BetterHorseKeys.SADDLE_DATA
BetterHorseKeys.ARMOR
BetterHorseKeys.ARMOR_DATA
```
## Chested Mount Data

```java
BetterHorseKeys.CHESTED
BetterHorseKeys.CHEST_CONTENTS
```

## Llama Data

```java
BetterHorseKeys.LLAMA_STRENGTH
BetterHorseKeys.LLAMA_COLOR
BetterHorseKeys.LLAMA_DECOR
```

## Base Stats

```java
BetterHorseKeys.BASE_HEALTH
BetterHorseKeys.BASE_SPEED
BetterHorseKeys.BASE_JUMP
```
## Training Data

```java
BetterHorseKeys.TRAINING_RIDING_UNITS
BetterHorseKeys.TRAINING_BRUSHING_UNITS
BetterHorseKeys.TRAINING_FEEDING_UNITS

BetterHorseKeys.TRAINING_BRUSH_COOLDOWN
BetterHorseKeys.TRAINING_FEED_COOLDOWN
```
## Texture / Model Data

```java
BetterHorseKeys.TEXTURE_CUSTOM_MODEL_DATA
BetterHorseKeys.TEXTURE_ITEM_MODEL
BetterHorseKeys.TEXTURE_CIT_STRING
BetterHorseKeys.TEXTURE_MODEL_STRING
```
## Undead Transformation Data
```java
BetterHorseKeys.UNDEAD_SKELETON
BetterHorseKeys.UNDEAD_ORIGINAL_TYPE
BetterHorseKeys.UNDEAD_ORIGINAL_HEALTH
BetterHorseKeys.UNDEAD_ORIGINAL_SPEED
BetterHorseKeys.UNDEAD_ORIGINAL_JUMP
BetterHorseKeys.UNDEAD_ORIGINAL_COLOR
BetterHorseKeys.UNDEAD_ORIGINAL_STYLE
BetterHorseKeys.UNDEAD_ORIGINAL_AGE
BetterHorseKeys.UNDEAD_ORIGINAL_AGE_LOCK
BetterHorseKeys.UNDEAD_ORIGINAL_LLAMA_STRENGTH
BetterHorseKeys.UNDEAD_ORIGINAL_LLAMA_COLOR
BetterHorseKeys.UNDEAD_ARMOR_DATA
BetterHorseKeys.UNDEAD_CHESTED
BetterHorseKeys.UNDEAD_CHEST_CONTENTS
```
> [!CAUTION]
> Undead transformation keys preserve BetterHorses restoration state. Avoid modifying them unless your plugin intentionally integrates with the undead transformation system.
---

<a id="events"></a>
# ⚡ Events

BetterHorses API events are located under:

```java
me.luisgamedev.betterhorses.api.events
```

They use Bukkit's standard event system.

```java
public class HorseListener implements Listener {
    @EventHandler
    public void onHorseSpawn(BetterHorseSpawnEvent event) {
        AbstractHorse horse = event.getHorse();

        // Your logic
    }
}
```

---

<a id="better-horse-spawn-event"></a>
## `BetterHorseSpawnEvent`

> **Cancellable**
Fired whenever BetterHorses handles the spawning of a BetterHorses mount, either from an item or through a natural spawn.
### Methods

```java
@NotNull AbstractHorse getHorse()
@NotNull SpawnCause getCause()
@Nullable ItemStack getSourceItem()
```
### Spawn Causes

```java
BetterHorseSpawnEvent.SpawnCause.ITEM
BetterHorseSpawnEvent.SpawnCause.NATURAL
```

`getSourceItem()` may return `null` when the spawn has no source item.
### Example

```java
@EventHandler
public void onHorseSpawn(BetterHorseSpawnEvent event) {
    if (/* condition */) {
        event.setCancelled(true);
    }
}
```

---

<a id="better-horse-despawn-event"></a>
## `BetterHorseDespawnEvent`

> **Cancellable**
Fired when a BetterHorses mount is about to be converted back into an item.
### Methods

```java
@NotNull AbstractHorse getHorse()
@Nullable ItemStack getResultItem()
```

`getResultItem()` contains the item that will be given to the player when available.

It may be `null` if the mount has not yet been converted when the event is fired.

Cancelling prevents the corresponding BetterHorses despawn/conversion operation from continuing.

---

<a id="better-horse-breed-event"></a>
## `BetterHorseBreedEvent`
> **Cancellable · Mutable**
Fired after BetterHorses calculates the resulting stats of a newly bred foal but before those values are applied.

Listeners may modify the resulting stats, gender, or trait.
### Mount Access

```java
@NotNull AbstractHorse getChild()
@NotNull AbstractHorse getFather()
@NotNull AbstractHorse getMother()
```
### Mutable Result

```java
double getHealth()
void setHealth(double health)

double getSpeed()
void setSpeed(double speed)

double getJump()
void setJump(double jump)

@NotNull String getGender()
void setGender(@NotNull String gender)

@Nullable String getTrait()
void setTrait(@Nullable String trait)
```
### Example

```java
@EventHandler
public void onHorseBreed(BetterHorseBreedEvent event) {
    event.setHealth(event.getHealth() * 1.10);
    event.setTrait(null);
}
```
Cancelling stops the corresponding BetterHorses breeding operation.

---

<a id="better-horse-neuter-event"></a>
## `BetterHorseNeuterEvent`

> **Cancellable · Mutable**

Fired before a BetterHorses horse item is neutered using `/horse neuter`, or before a live mount is neutered through the optional shears interaction.
### Methods

```java
@NotNull Player getPlayer()
@NotNull TargetType getTargetType()
boolean isItem()
boolean isEntity()
@Nullable ItemStack getHorseItem()
void setHorseItem(@NotNull ItemStack horseItem)

@Nullable AbstractHorse getHorse()
@NotNull EquipmentSlot getHand()
```

`TargetType` is either `ITEM` or `ENTITY`. Check `isItem()` or `isEntity()` before using the corresponding target:
- For item targets, `getHorseItem()` returns the item and `getHorse()` returns `null`.
- For entity targets, `getHorse()` returns the live mount and `getHorseItem()` returns `null`.
- `setHorseItem(...)` replaces an item target. Calling it for an entity target throws `IllegalStateException`.
- `getHand()` identifies the interaction hand; the built-in interactions use `EquipmentSlot.HAND`.

Existing item-only listeners must guard their target:
```java
@EventHandler
public void onItemNeuter(BetterHorseNeuterEvent event) {
    if (!event.isItem()) {
        return;
    }

    ItemStack target = event.getHorseItem();
    if (target == null) {
        return;
    }

    // Apply item-specific checks here.
}
```
The built-in live interaction dispatches the deprecated `BetterHorseEntityNeuterEvent` compatibility subtype once. It shares handlers and cancellation with `BetterHorseNeuterEvent`; new integrations should listen to the unified event and check the target type.
### Example

```java
@EventHandler
public void onHorseNeuter(BetterHorseNeuterEvent event) {
    if (/* condition */) {
        event.setCancelled(true);
    }
}
```
Cancelling prevents the neutering operation from being applied. For live shears neutering, cancellation also prevents tool wear and success feedback. Built-in neutering requires `horse-neutering.enabled`; the live shears interaction is available in both Standard and Folia.

---

<a id="better-horse-ability-use-event"></a>
## `BetterHorseAbilityUseEvent`

> **Cancellable · Mutable**

Fired when a rider attempts to activate a BetterHorses trait ability.
Examples include abilities associated with traits such as:
- Dash Boost
- Hellmare
- Ghost Horse

The event supports all BetterHorses `AbstractHorse` mount types.
### Player

```java
@NotNull Player getPlayer()
```
### Mount

```java
@NotNull AbstractHorse getMount()
```

`getMount()` is the recommended accessor because BetterHorses supports mount types other than regular horses.

A compatibility accessor is also available:

```java
Horse getHorse()
```

`getHorse()` returns the mount as a Bukkit `Horse` when applicable, otherwise `null`.
### Trait

```java
@NotNull String getTraitKey()
void setTraitKey(@NotNull String traitKey)
```

Listeners may change the trait key before the ability continues.
### Example

```java
@EventHandler
public void onAbilityUse(BetterHorseAbilityUseEvent event) {
    if (/* condition */) {
        event.setCancelled(true);
    }
}
```

> [!NOTE]
> Cancelling prevents the ability from executing and preserves the previous cooldown state.

---

<a id="horse-trample-event"></a>
## `HorseTrampleEvent`

> **Cancellable · Mutable**

Fired for each trample target before damage, knockback, or the hit cooldown is applied.
### Methods

```java
@NotNull Player getPlayer()
@NotNull Player getRider()
@NotNull AbstractHorse getHorse()
@NotNull LivingEntity getTarget()

double getDamage()
void setDamage(double damage)

@NotNull Vector getKnockback()
void setKnockback(@NotNull Vector knockback)

int getCooldownTicks()
void setCooldownTicks(int cooldownTicks)
```
`getPlayer()` and `getRider()` return the same rider. Damage must be finite and nonnegative, cooldown ticks must be nonnegative, and all knockback components must be finite; invalid setter values throw `IllegalArgumentException`.

Knockback vectors are copied on input and output. To change knockback, pass the modified vector back through `setKnockback(...)`.
```java
@EventHandler
public void onTrample(HorseTrampleEvent event) {
    event.setDamage(event.getDamage() * 0.5);
    event.setKnockback(event.getKnockback().multiply(0.5));
}
```

Cancelling prevents damage, knockback, and the hit cooldown for that attempt. On Folia, the event runs on the region owning the rider, mount, and target; a pending hit is discarded if ownership changes before application.

---

<a id="usage-examples"></a>
# 💡 Usage Examples
## Modify an In-World Mount
```java
if (!(entity instanceof AbstractHorse horse)) {
    return;
}

BetterHorse betterHorse = BetterHorsesAPI.getBetterHorse(horse);
if (betterHorse != null) {
    double currentSpeed = betterHorse.getSpeed();
    betterHorse.setSpeed(currentSpeed + 0.01);
}
```

---
## Read a Horse Item

```java
BetterHorseItem horseItem = BetterHorsesAPI.getBetterHorse(item);
if (horseItem != null) {
    horseItem.getHealth().ifPresent(health -> {
        // Use health
    });
    horseItem.getMountType().ifPresent(mountType -> {
        // Use mount type
    });
}
```

---
## Change a Trait

```java
BetterHorse betterHorse = BetterHorsesAPI.getBetterHorse(horse);
if (betterHorse != null) {
    betterHorse.setTrait("hellmare");
}
```

Remove it with:

```java
betterHorse.setTrait(null);
```

---
## Apply Custom Texture Data

```java
HorseItemTextureData textureData = new HorseItemTextureData(
    1001,
    "betterhorses:custom_horse",
    "custom_horse",
    "custom_horse_model"
);
BetterHorseItem horseItem = BetterHorsesAPI.getBetterHorse(item);
if (horseItem != null) {
    horseItem.setTextureData(textureData);
}
```

---
## Convert an Item into a Mount

```java
AbstractHorse horse = BetterHorsesAPI.toHorse(item, player);

if (horse == null) {
    return;
}

// toHorse() does not consume the original item.
```

With the BetterHorses spawn event:

```java
AbstractHorse horse = BetterHorsesAPI.toHorse(item, player);

if (horse == null) {
    return;
}
if (BetterHorsesAPI.callCancellableSpawnEvent(
        horse,
        item,
        BetterHorseSpawnEvent.SpawnCause.ITEM)) {
    horse.remove();
    return;
}

// The spawn was accepted. Verify the original inventory slot,
// then consume exactly one source item.
```

---
## Convert a Mount into an Item

```java
ItemStack result = BetterHorsesAPI.toItem(horse, player);

if (result == null) {
    return;
}

// toItem() does not remove the original horse.
```

With the BetterHorses despawn event:
```java
ItemStack result = BetterHorsesAPI.toItem(horse, player);

if (result == null) {
    return;
}

if (BetterHorsesAPI.callDespawnEvent(horse, result)) {
    return;
}

// Give the item to the player and remove the horse.
```

---
<a id="important-api-notes"></a>
# ⚠️ Important API Notes
### Conversion Is Non-Destructive

`BetterHorsesAPI.toHorse(item, player)` does **not** consume the source item.

`BetterHorsesAPI.toItem(horse, player)` does **not** remove the source entity.
Your plugin remains responsible for inventory and entity removal.
### Conversion and Events Are Separate

The conversion methods do not automatically fire `BetterHorseSpawnEvent` or `BetterHorseDespawnEvent`.

Use:

```java
BetterHorsesAPI.callCancellableSpawnEvent(...)
BetterHorsesAPI.callDespawnEvent(...)
```
when your custom mechanics should participate in BetterHorses' event system. Both helpers return `true` when cancelled. A custom spawn must then remove its newly spawned mount and retain the source item; a custom despawn must retain the source mount and discard the uncommitted result item.
### Handle Nullable Wrappers
`BetterHorsesAPI.getBetterHorse(horse)` returns a nullable `BetterHorse`, and `BetterHorsesAPI.getBetterHorse(item)` returns a nullable `BetterHorseItem`. Check for `null` before using either wrapper. These wrapper lookups do not return `Optional`.
### Handle `Optional` Values

The following methods may contain no value:

```java
BetterHorse.getTrait()
BetterHorse.getGrowthStage()

BetterHorseItem.getHealth()
BetterHorseItem.getSpeed()
BetterHorseItem.getJump()
BetterHorseItem.getMountType()
```

Handle the returned `Optional` rather than assuming the metadata is always present.
### Handle Nullable Conversion Results

Both conversion operations may fail:
```java
@Nullable AbstractHorse BetterHorsesAPI.toHorse(...)
@Nullable ItemStack BetterHorsesAPI.toItem(...)
```

Always verify the returned value before continuing.
### Prefer API Wrappers Over Direct PDC Access

For example:

```java
betterHorse.setSpeed(0.3);
```

is preferable to directly modifying:

```java
BetterHorseKeys.SPEED
```

because `BetterHorse#setSpeed(...)` synchronizes the Bukkit attribute and BetterHorses PDC value.

---

<a id="common-imports"></a>
# 📦 Common Imports
## Core API
```java
import me.luisgamedev.betterhorses.api.BetterHorsesAPI;
import me.luisgamedev.betterhorses.api.BetterHorse;
import me.luisgamedev.betterhorses.api.BetterHorseItem;
import me.luisgamedev.betterhorses.api.BetterHorseKeys;
import me.luisgamedev.betterhorses.api.HorseItemTextureData;
import me.luisgamedev.betterhorses.utils.SupportedMountType;
```
## Events
```java
import me.luisgamedev.betterhorses.api.events.BetterHorseSpawnEvent;
import me.luisgamedev.betterhorses.api.events.BetterHorseDespawnEvent;
import me.luisgamedev.betterhorses.api.events.BetterHorseBreedEvent;
import me.luisgamedev.betterhorses.api.events.BetterHorseNeuterEvent;
import me.luisgamedev.betterhorses.api.events.BetterHorseAbilityUseEvent;
import me.luisgamedev.betterhorses.api.events.HorseTrampleEvent;
```

---

<a id="compatibility"></a>
# 🔒 Compatibility
### Calling Thread and Folia Ownership

Entity and inventory operations must run on their owning server thread. On Standard Bukkit/Spigot/Paper, use the main server thread. On Folia, use the relevant entity or region scheduler and access only entities and inventories owned by that thread.

In particular:
- `toHorse(item, player)` must run on the supplied player's owning thread.
- `toItem(horse, ownerOverride)` must run on the mount's owning thread.
- Folia conversion calls made from the wrong region throw `IllegalStateException`.
- Wrapper reads/writes, inventory insertion, entity removal, and manual event dispatch must also respect ownership.
- `refreshShaders(player)` is explicitly safe from any thread; this does not make the other API methods thread-safe.
The examples on this page assume the correct calling thread. On Folia, schedule through `Entity#getScheduler()` or the appropriate region scheduler rather than Bukkit's main-thread scheduler.

The public API should be preferred over directly accessing BetterHorses internal implementation classes.

`BetterHorseKeys` centralizes the PDC keys used by BetterHorses and is designed to keep those metadata identifiers stable for backwards compatibility.
Using the public API wherever possible provides the safest integration path across future BetterHorses versions.
