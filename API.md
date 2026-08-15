# BetterHorses Developer API

The BetterHorses API provides public developer-facing hooks for creating, inspecting, modifying, spawning, and reacting to BetterHorses mounts without directly interacting with internal plugin implementation details.

The API is located under:

```java
me.luisgamedev.betterhorses.api
```

---

## BetterHorsesAPI

The main utility entry point is:

```java
me.luisgamedev.betterhorses.api.BetterHorsesAPI
```

### Creating a Horse Item

```java
createHorseItem(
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

Creates a fully tagged BetterHorses item using the material and lore formatting configured by the plugin.

The generated item stores all required BetterHorses metadata in its Persistent Data Container (PDC), including:

* Base health, speed, and jump stats
* Current health
* Owner UUID
* Display name
* Color and style defaults
* Gender and gender symbol
* Growth stage, clamped between `1` and `10`
* Mount type using `SupportedMountType`
* Neutered state
* Optional trait

If `traitOverride` is specified, that trait will be used. Otherwise, a trait may be randomly selected from the enabled traits according to the plugin configuration.

If `targetInventory` is provided, the item is added to that inventory. If the inventory is full and `dropIfFull` is `true`, the item is dropped at the owner's location.

The returned `ItemStack` already contains the localized BetterHorses lore, including its stats and trait information.

---

### Converting an AbstractHorse to BetterHorse

```java
Optional<BetterHorse> getBetterHorse(AbstractHorse horse)
```

Wraps an existing in-world mount as a `BetterHorse` if the entity contains valid BetterHorses metadata.

The resulting wrapper can be used to safely read or modify BetterHorses-specific data while keeping Bukkit attributes and plugin metadata synchronized.

Returns:

```java
Optional.empty()
```

if the supplied entity is not managed by BetterHorses.

---

### Converting an ItemStack to BetterHorseItem

```java
Optional<BetterHorseItem> getBetterHorse(ItemStack item)
```

Wraps an `ItemStack` as a `BetterHorseItem` if it contains valid BetterHorses metadata.

Use the returned wrapper to access stored horse information without manually reading its Persistent Data Container.

Returns `Optional.empty()` if the item is not a BetterHorses horse item.

---

### Checking Entities and Items

```java
boolean isBetterHorse(Entity entity)
```

Checks whether an entity is managed by BetterHorses by verifying the required persistent data.

```java
boolean isHorseItem(ItemStack item)
```

Checks whether an `ItemStack` is a BetterHorses horse item.

These methods are useful when you only need a lightweight check and do not require a full wrapper.

---

### Calling the Spawn Event

```java
void callSpawnEvent(
    AbstractHorse horse,
    ItemStack sourceItem,
    BetterHorseSpawnEvent.SpawnCause cause
)
```

Fires a `BetterHorseSpawnEvent`.

This can be used by external plugins when spawning BetterHorses mounts through custom mechanics while still allowing other plugins to react to or cancel the spawn.

---

### Calling the Despawn Event

```java
boolean callDespawnEvent(
    AbstractHorse horse,
    ItemStack resultItem
)
```

Fires a `BetterHorseDespawnEvent` before a mount is converted back into an item.

Returns `true` if the event was cancelled.

If the method returns `true`, further despawn or conversion processing should be aborted.

---

### Item to Horse Conversion

> Added in BetterHorses v5.8

```java
toHorse(
    @Nonnull ItemStack item,
    @Nonnull Player player
)
```

Converts a BetterHorses horse item into an in-world BetterHorses mount for the specified player.

This allows external plugins to use BetterHorses' normal item-to-entity conversion logic instead of manually spawning and reconstructing the horse.

---

### Horse to Item Conversion

> Added in BetterHorses v5.8

```java
toItem(
    @Nonnull AbstractHorse horse,
    @Nullable Player ownerOverride
)
```

Converts an in-world BetterHorses mount back into a BetterHorses horse item.

`ownerOverride` can be supplied to override the owner used during the conversion.

---

# Data Wrappers

## BetterHorse

`BetterHorse` is a wrapper around Bukkit's `AbstractHorse`.

It provides access to BetterHorses-specific data while keeping Bukkit attributes and persistent metadata synchronized.

### Health

```java
getMaxHealth()
setMaxHealth(...)
```

Reads or modifies the mount's maximum health.

### Movement Speed

```java
getSpeed()
setSpeed(...)
```

Reads or modifies the mount's movement speed.

### Jump Strength

```java
getJump()
setJump(...)
```

Reads or modifies the mount's jump strength.

### Trait

```java
getTrait()
setTrait(...)
```

Reads or modifies the mount's trait key.

The trait may be `null` when the horse does not have a trait.

### Growth Stage

```java
getGrowthStage()
setGrowthStage(...)
```

Reads or modifies the mount's current growth stage.

---

## BetterHorseItem

`BetterHorseItem` wraps an `ItemStack` containing BetterHorses metadata.

It provides a convenient way to inspect stored horse information without directly interacting with the item's Persistent Data Container.

### Available Methods

```java
getHealth()
getSpeed()
getJump()
```

Returns the horse's stored stats.

```java
getMountType()
```

Returns the stored mount type.

```java
getHandle()
```

Returns the underlying Bukkit `ItemStack`.

---

# Persistent Data Keys

## BetterHorseKeys

`BetterHorseKeys` provides centralized `NamespacedKey` constants for metadata used by BetterHorses entities and items.

Available metadata includes keys for:

* Gender
* Health
* Current health
* Speed
* Jump strength
* Owner UUID
* Display name
* Color
* Style
* Growth stage
* Mount type
* Trait
* Neutered state
* Cooldown markers
* Stored saddle
* Stored armor

Use these keys when direct Persistent Data Container access is required.

Whenever possible, prefer `BetterHorse` and `BetterHorseItem` over manually modifying PDC data, as the wrapper classes ensure that BetterHorses data and Bukkit attributes remain synchronized.

---

# Events

BetterHorses exposes Bukkit events that allow other plugins to react to or modify important mount actions.

Register listeners normally using Bukkit's event system.

## BetterHorseSpawnEvent

**Cancellable**

Called whenever a BetterHorses mount is spawned.

The event provides:

* The spawned `AbstractHorse`
* The spawn cause
* The source `ItemStack`, when applicable

### Spawn Causes

```java
BetterHorseSpawnEvent.SpawnCause.ITEM
BetterHorseSpawnEvent.SpawnCause.NATURAL
```

Cancel the event to prevent the mount from spawning.

---

## BetterHorseDespawnEvent

**Cancellable**

Called before a BetterHorses mount is converted back into an item.

The event provides:

* The `AbstractHorse` being despawned
* The resulting `ItemStack`, when available

Cancel the event to keep the mount in the world.

---

## BetterHorseBreedEvent

**Cancellable**

Called after BetterHorses calculates the offspring's stats but before those values are applied.

The event exposes:

* Child
* Mother
* Father
* Health
* Speed
* Jump strength
* Gender
* Trait

Listeners may modify the calculated values before they are applied to the child.

Cancel the event to prevent the breeding operation.

---

## BetterHorseNeuterEvent

**Cancellable**

Called when `/horse neuter` attempts to neuter a horse item.

The event provides access to:

* The initiating `Player`
* The affected `ItemStack`

Listeners may replace the target item or cancel the operation entirely.

---

## BetterHorseAbilityUseEvent

**Cancellable**

Called whenever a rider attempts to activate a BetterHorses trait ability.

Examples include abilities such as:

* Dash Boost
* Hellmare
* Ghost Horse

The event provides:

* The `Player` activating the ability
* The `Horse`
* The trait key

Cancelling the event prevents the ability from being executed and preserves its cooldown.

---

# Basic Usage

Import the required classes from the BetterHorses API package:

```java
import me.luisgamedev.betterhorses.api.*;
```

You can retrieve a `BetterHorse` wrapper for an entity like this:

```java
Optional<BetterHorse> betterHorse = BetterHorsesAPI.getBetterHorse(horse);

betterHorse.ifPresent(bh -> {
    double health = bh.getMaxHealth();
    double speed = bh.getSpeed();
    double jump = bh.getJump();
});
```

For horse items:

```java
Optional<BetterHorseItem> horseItem = BetterHorsesAPI.getBetterHorse(item);

horseItem.ifPresent(bh -> {
    double health = bh.getHealth();
    double speed = bh.getSpeed();
    double jump = bh.getJump();
});
```

Events can be handled using standard Bukkit listeners:

```java
@EventHandler
public void onHorseSpawn(BetterHorseSpawnEvent event) {
    AbstractHorse horse = event.getHorse();

    // Your logic here
}
```

Use the public API wherever possible instead of accessing BetterHorses' internal classes or modifying its metadata directly. This provides better compatibility with future BetterHorses versions.
