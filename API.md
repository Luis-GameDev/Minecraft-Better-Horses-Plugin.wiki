<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🐎 BetterHorses Developer API</h1><blockquote><p>The BetterHorses API provides public developer-facing hooks for creating, inspecting, modifying, converting, and reacting to BetterHorses mounts without directly accessing internal plugin implementation details.</p></blockquote><h3>Packages</h3><pre><code class="language-java">me.luisgamedev.betterhorses.api
me.luisgamedev.betterhorses.api.events
</code></pre><hr><h2>📖 API Reference</h2>

| Reference | Description |
|---|---|
| [`BetterHorsesAPI`](#-betterhorsesapi) | Main entry point for creating, converting, checking, and managing mounts |
| [`BetterHorse`](#-betterhorse) | Wrapper for an in-world BetterHorses mount |
| [`BetterHorseItem`](#-betterhorseitem) | Wrapper for a BetterHorses horse item |
| [`HorseItemTextureData`](#-horseitemtexturedata) | Texture and model information |
| [`BetterHorseKeys`](#-betterhorsekeys) | Stable PDC `NamespacedKey` constants |
| [`BetterHorseSpawnEvent`](#betterhorsespawnevent) | Mount spawn event |
| [`BetterHorseDespawnEvent`](#betterhorsedespawnevent) | Mount-to-item conversion event |
| [`BetterHorseBreedEvent`](#betterhorsebreedevent) | Custom breeding event |
| [`BetterHorseNeuterEvent`](#betterhorseneuterevent) | Horse neutering event |
| [`BetterHorseAbilityUseEvent`](#betterhorseabilityuseevent) | Trait ability activation event |
| [Usage Examples](#-usage-examples) | Common API implementation examples |
| [Important Notes](#-important-api-notes) | Conversion, nullability, PDC, and event behavior |

---

<h3>Value normalization</h3><p>The class automatically normalizes its values:</p><ul><li><p><code inline="">null</code> strings remain <code inline="">null</code></p></li><li><p>Empty strings become <code inline="">null</code></p></li><li><p>Whitespace-only strings become <code inline="">null</code></p></li><li><p>Strings are trimmed</p></li><li><p>Custom Model Data values <code inline="">&lt;= 0</code> become <code inline="">null</code></p></li></ul><p>Create completely empty texture data with:</p><pre><code class="language-java">HorseItemTextureData texture = HorseItemTextureData.empty();
</code></pre><hr><h1>🔑 <code inline="">BetterHorseKeys</code></h1><p><code inline="">BetterHorseKeys</code> exposes the stable <code inline="">NamespacedKey</code> constants used by BetterHorses.</p><p>These keys are intended to remain stable for backwards compatibility.</p><blockquote><p>[!TIP]<br>Prefer <code inline="">BetterHorse</code>, <code inline="">BetterHorseItem</code>, and <code inline="">BetterHorsesAPI</code> whenever they expose the functionality you need. Direct PDC access should generally be reserved for advanced integrations.</p></blockquote><h2>Core Mount Data</h2><pre><code class="language-java">BetterHorseKeys.GENDER
BetterHorseKeys.CURRENT_HEALTH
BetterHorseKeys.HEALTH
BetterHorseKeys.SPEED
BetterHorseKeys.JUMP
BetterHorseKeys.OWNER
BetterHorseKeys.NAME
BetterHorseKeys.STYLE
BetterHorseKeys.COLOR
BetterHorseKeys.GROWTH_STAGE
BetterHorseKeys.MOUNT_TYPE
BetterHorseKeys.TRAIT
BetterHorseKeys.NEUTERED
BetterHorseKeys.COOLDOWN
</code></pre><h2>Equipment</h2><pre><code class="language-java">BetterHorseKeys.SADDLE
BetterHorseKeys.ARMOR
BetterHorseKeys.ARMOR_DATA
</code></pre><h2>Chested Mounts</h2><pre><code class="language-java">BetterHorseKeys.CHESTED
BetterHorseKeys.CHEST_CONTENTS
</code></pre><h2>Base Stats</h2><pre><code class="language-java">BetterHorseKeys.BASE_HEALTH
BetterHorseKeys.BASE_SPEED
BetterHorseKeys.BASE_JUMP
</code></pre><h2>Training</h2><pre><code class="language-java">BetterHorseKeys.TRAINING_RIDING_UNITS
BetterHorseKeys.TRAINING_BRUSHING_UNITS
BetterHorseKeys.TRAINING_FEEDING_UNITS

BetterHorseKeys.TRAINING_BRUSH_COOLDOWN
BetterHorseKeys.TRAINING_FEED_COOLDOWN
</code></pre><h2>Texture / Model Data</h2><pre><code class="language-java">BetterHorseKeys.TEXTURE_CUSTOM_MODEL_DATA
BetterHorseKeys.TEXTURE_ITEM_MODEL
BetterHorseKeys.TEXTURE_CIT_STRING
BetterHorseKeys.TEXTURE_MODEL_STRING
</code></pre><h2>Undead Transformation Data</h2><pre><code class="language-java">BetterHorseKeys.UNDEAD_SKELETON
BetterHorseKeys.UNDEAD_ORIGINAL_TYPE
BetterHorseKeys.UNDEAD_ORIGINAL_HEALTH
BetterHorseKeys.UNDEAD_ORIGINAL_SPEED
BetterHorseKeys.UNDEAD_ORIGINAL_JUMP
BetterHorseKeys.UNDEAD_ORIGINAL_COLOR
BetterHorseKeys.UNDEAD_ORIGINAL_STYLE
BetterHorseKeys.UNDEAD_ARMOR_DATA
BetterHorseKeys.UNDEAD_CHESTED
BetterHorseKeys.UNDEAD_CHEST_CONTENTS
</code></pre><blockquote><p>[!CAUTION]<br>Undead transformation keys preserve internal restoration state. Avoid modifying them unless your plugin intentionally integrates with BetterHorses' undead transformation system.</p></blockquote><hr><h1>⚡ Events</h1><p>All BetterHorses API events are located under:</p><pre><code class="language-java">me.luisgamedev.betterhorses.api.events
</code></pre><p>They use Bukkit's standard event system and can be registered like any other Bukkit event.</p><pre><code class="language-java">public class HorseListener implements Listener {

    @EventHandler
    public void onHorseSpawn(BetterHorseSpawnEvent event) {
        AbstractHorse horse = event.getHorse();

        // Your logic
    }
}
</code></pre><hr><h2><code inline="">BetterHorseSpawnEvent</code></h2><blockquote><p><strong>Cancellable</strong></p></blockquote><p>Fired whenever BetterHorses handles the spawning of a BetterHorses mount, either from an item or through a natural spawn.</p><h3>Methods</h3><pre><code class="language-java">@NotNull AbstractHorse getHorse()
@NotNull SpawnCause getCause()
@Nullable ItemStack getSourceItem()
</code></pre><h3>Spawn Causes</h3><pre><code class="language-java">BetterHorseSpawnEvent.SpawnCause.ITEM
BetterHorseSpawnEvent.SpawnCause.NATURAL
</code></pre><p><code inline="">getSourceItem()</code> may return <code inline="">null</code> when the spawn has no source item.</p><pre><code class="language-java">@EventHandler
public void onHorseSpawn(BetterHorseSpawnEvent event) {
    if (/* condition */) {
        event.setCancelled(true);
    }
}
</code></pre><hr><h2><code inline="">BetterHorseDespawnEvent</code></h2><blockquote><p><strong>Cancellable</strong></p></blockquote><p>Fired when a BetterHorses mount is about to be converted back into an item.</p><h3>Methods</h3><pre><code class="language-java">@NotNull AbstractHorse getHorse()
@Nullable ItemStack getResultItem()
</code></pre><p><code inline="">getResultItem()</code> contains the item that will be given to the player when available.</p><p>It may be <code inline="">null</code> if the mount has not yet been converted when the event is fired.</p><p>Cancelling prevents the corresponding BetterHorses despawn/conversion operation from continuing.</p><hr><h2><code inline="">BetterHorseBreedEvent</code></h2><blockquote><p><strong>Cancellable · Mutable</strong></p></blockquote><p>Fired after BetterHorses calculates the resulting stats of a newly bred foal but <strong>before</strong> those values are applied.</p><p>Listeners can modify the breeding result.</p><h3>Mounts</h3><pre><code class="language-java">@NotNull AbstractHorse getChild()
@NotNull AbstractHorse getFather()
@NotNull AbstractHorse getMother()
</code></pre><h3>Mutable Result</h3><pre><code class="language-java">double getHealth()
void setHealth(double health)

double getSpeed()
void setSpeed(double speed)

double getJump()
void setJump(double jump)

@NotNull String getGender()
void setGender(@NotNull String gender)

@Nullable String getTrait()
void setTrait(@Nullable String trait)
</code></pre><h3>Example</h3><pre><code class="language-java">@EventHandler
public void onHorseBreed(BetterHorseBreedEvent event) {
    // Increase calculated health by 10%
    event.setHealth(event.getHealth() * 1.10);

    // Remove the resulting trait
    event.setTrait(null);
}
</code></pre><p>Cancelling stops the corresponding BetterHorses breeding operation.</p><hr><h2><code inline="">BetterHorseNeuterEvent</code></h2><blockquote><p><strong>Cancellable · Mutable</strong></p></blockquote><p>Fired before a BetterHorses horse item is neutered using:</p><pre><code class="language-text">/horse neuter
</code></pre><h3>Methods</h3><pre><code class="language-java">@NotNull Player getPlayer()

@NotNull ItemStack getHorseItem()
void setHorseItem(@NotNull ItemStack horseItem)
</code></pre><p><code inline="">setHorseItem(...)</code> allows listeners to replace the target item before the operation continues.</p><pre><code class="language-java">@EventHandler
public void onHorseNeuter(BetterHorseNeuterEvent event) {
    if (/* condition */) {
        event.setCancelled(true);
    }
}
</code></pre><p>Cancelling prevents the neutering operation from being applied.</p><hr><h2><code inline="">BetterHorseAbilityUseEvent</code></h2><blockquote><p><strong>Cancellable · Mutable</strong></p></blockquote><p>Fired when a rider attempts to activate a BetterHorses trait ability.</p><p>Examples include:</p><ul><li><p>Dash Boost</p></li><li><p>Hellmare</p></li><li><p>Ghost Horse</p></li></ul><p>The event supports all BetterHorses <code inline="">AbstractHorse</code> mount types.</p><h3>Player</h3><pre><code class="language-java">@NotNull Player getPlayer()
</code></pre><h3>Mount</h3><pre><code class="language-java">@NotNull AbstractHorse getMount()
</code></pre><p><code inline="">getMount()</code> is the recommended accessor because BetterHorses supports mount types other than regular horses.</p><p>For compatibility and horse-specific integrations:</p><pre><code class="language-java">Horse getHorse()
</code></pre><p><code inline="">getHorse()</code> returns the mount when it is a regular Bukkit <code inline="">Horse</code>, otherwise <code inline="">null</code>.</p><h3>Trait</h3><pre><code class="language-java">@NotNull String getTraitKey()
void setTraitKey(@NotNull String traitKey)
</code></pre><p>Listeners may change the trait key before the ability continues.</p><h3>Example</h3><pre><code class="language-java">@EventHandler
public void onAbilityUse(BetterHorseAbilityUseEvent event) {
    if (/* condition */) {
        event.setCancelled(true);
    }
}
</code></pre><blockquote><p>[!NOTE]<br>Cancelling prevents the ability from executing and preserves the previous cooldown state.</p></blockquote><hr><h1>💡 Usage Examples</h1><h2>Modify an In-World Mount</h2><pre><code class="language-java">if (!(entity instanceof AbstractHorse horse)) {
    return;
}

BetterHorsesAPI.getBetterHorse(horse).ifPresent(betterHorse -&gt; {
    double currentSpeed = betterHorse.getSpeed();

    betterHorse.setSpeed(currentSpeed + 0.01);
});
</code></pre><hr><h2>Read a Horse Item</h2><pre><code class="language-java">BetterHorsesAPI.getBetterHorse(item).ifPresent(horseItem -&gt; {

    horseItem.getHealth().ifPresent(health -&gt; {
        // Use health
    });

    horseItem.getMountType().ifPresent(mountType -&gt; {
        // Use mount type
    });
});
</code></pre><hr><h2>Change a Trait</h2><pre><code class="language-java">BetterHorsesAPI.getBetterHorse(horse).ifPresent(betterHorse -&gt; {
    betterHorse.setTrait("hellmare");
});
</code></pre><p>Remove it with:</p><pre><code class="language-java">betterHorse.setTrait(null);
</code></pre><hr><h2>Apply Custom Texture Data</h2><pre><code class="language-java">HorseItemTextureData textureData = new HorseItemTextureData(
    1001,
    "betterhorses:custom_horse",
    "custom_horse",
    "custom_horse_model"
);

BetterHorsesAPI.getBetterHorse(item).ifPresent(horseItem -&gt; {
    horseItem.setTextureData(textureData);
});
</code></pre><hr><h2>Convert an Item into a Mount</h2><pre><code class="language-java">AbstractHorse horse = BetterHorsesAPI.toHorse(item, player);

if (horse == null) {
    return;
}

// toHorse() does not consume the original item.
// Remove it here if your mechanic requires it.
</code></pre><p>With the BetterHorses spawn event:</p><pre><code class="language-java">AbstractHorse horse = BetterHorsesAPI.toHorse(item, player);

if (horse == null) {
    return;
}

BetterHorsesAPI.callSpawnEvent(
    horse,
    item,
    BetterHorseSpawnEvent.SpawnCause.ITEM
);
</code></pre><hr><h2>Convert a Mount into an Item</h2><pre><code class="language-java">ItemStack result = BetterHorsesAPI.toItem(horse, player);

if (result == null) {
    return;
}

// toItem() does not remove the original horse.
</code></pre><p>With the BetterHorses despawn event:</p><pre><code class="language-java">ItemStack result = BetterHorsesAPI.toItem(horse, player);

if (result == null) {
    return;
}

if (BetterHorsesAPI.callDespawnEvent(horse, result)) {
    return;
}

// Give the item to the player and remove the horse.
</code></pre><hr><h1>⚠️ Important API Notes</h1><blockquote><p>[!IMPORTANT]<br>These behaviors are especially relevant when implementing custom spawn/despawn mechanics.</p></blockquote><h3>Conversion is non-destructive</h3><pre><code class="language-java">BetterHorsesAPI.toHorse(item, player);
</code></pre><p>does <strong>not</strong> consume the source item.</p><pre><code class="language-java">BetterHorsesAPI.toItem(horse, player);
</code></pre><p>does <strong>not</strong> remove the source entity.</p><p>Your plugin remains responsible for inventory and entity removal.</p><h3>Conversion and events are separate</h3><p>The conversion methods do not automatically fire:</p><pre><code class="language-java">BetterHorseSpawnEvent
BetterHorseDespawnEvent
</code></pre><p>Use:</p><pre><code class="language-java">BetterHorsesAPI.callSpawnEvent(...)
BetterHorsesAPI.callDespawnEvent(...)
</code></pre><p>when your custom mechanics should participate in BetterHorses' event system.</p><h3>Handle <code inline="">Optional</code> values</h3><p>The following wrapper methods may contain no value:</p><pre><code class="language-java">BetterHorse.getTrait()
BetterHorse.getGrowthStage()

BetterHorseItem.getHealth()
BetterHorseItem.getSpeed()
BetterHorseItem.getJump()
BetterHorseItem.getMountType()
</code></pre><p>Handle them as <code inline="">Optional</code> rather than assuming metadata is always present.</p><h3>Handle nullable conversions</h3><p>Both conversion operations may fail:</p><pre><code class="language-java">@Nullable AbstractHorse BetterHorsesAPI.toHorse(...)
@Nullable ItemStack BetterHorsesAPI.toItem(...)
</code></pre><p>Always verify the returned value before continuing.</p><h3>Prefer API wrappers over direct PDC access</h3><p>For example:</p><pre><code class="language-java">betterHorse.setSpeed(0.3);
</code></pre><p>is preferable to directly modifying:</p><pre><code class="language-java">BetterHorseKeys.SPEED
</code></pre><p>because <code inline="">BetterHorse#setSpeed(...)</code> keeps the Bukkit attribute and BetterHorses PDC metadata synchronized.</p><hr><h1>📦 Common Imports</h1><h3>Core API</h3><pre><code class="language-java">import me.luisgamedev.betterhorses.api.BetterHorsesAPI;
import me.luisgamedev.betterhorses.api.BetterHorse;
import me.luisgamedev.betterhorses.api.BetterHorseItem;
import me.luisgamedev.betterhorses.api.BetterHorseKeys;
import me.luisgamedev.betterhorses.api.HorseItemTextureData;
</code></pre><h3>Events</h3><pre><code class="language-java">import me.luisgamedev.betterhorses.api.events.BetterHorseSpawnEvent;
import me.luisgamedev.betterhorses.api.events.BetterHorseDespawnEvent;
import me.luisgamedev.betterhorses.api.events.BetterHorseBreedEvent;
import me.luisgamedev.betterhorses.api.events.BetterHorseNeuterEvent;
import me.luisgamedev.betterhorses.api.events.BetterHorseAbilityUseEvent;
</code></pre><hr><h1>🔒 Compatibility</h1><p>The public API should be preferred over directly accessing BetterHorses internal implementation classes.</p><p><code inline="">BetterHorseKeys</code> centralizes the PDC keys used by BetterHorses and is designed to keep those metadata identifiers stable for backwards compatibility.</p><p>Using the public API wherever possible provides the safest integration path across future BetterHorses versions.</p></body></html><!--EndFragment-->
</body>
</html># 🐎 BetterHorses Developer API

> The BetterHorses API provides public developer-facing hooks for creating, inspecting, modifying, converting, and reacting to BetterHorses mounts without directly accessing internal plugin implementation details.

### Packages

```java
me.luisgamedev.betterhorses.api
me.luisgamedev.betterhorses.api.events
```

---

## 📖 API Reference

| Reference                                                   | Description                                                              |
| :---------------------------------------------------------- | :----------------------------------------------------------------------- |
| [`[BetterHorsesAPI](https://chatgpt.com/c/6a803ca4-33a4-83ed-a556-2245dc74fea7#-betterhorsesapi)`](#-betterhorsesapi)                      | Main entry point for creating, converting, checking, and managing mounts |
| [`[BetterHorse](https://chatgpt.com/c/6a803ca4-33a4-83ed-a556-2245dc74fea7#-betterhorse)`](#-betterhorse)                              | Wrapper for an in-world BetterHorses mount                               |
| [`[BetterHorseItem](https://chatgpt.com/c/6a803ca4-33a4-83ed-a556-2245dc74fea7#-betterhorseitem)`](#-betterhorseitem)                      | Wrapper for a BetterHorses horse item                                    |
| [`[HorseItemTextureData](https://chatgpt.com/c/6a803ca4-33a4-83ed-a556-2245dc74fea7#-horseitemtexturedata)`](#-horseitemtexturedata)            | Texture and model information                                            |
| [`[BetterHorseKeys](https://chatgpt.com/c/6a803ca4-33a4-83ed-a556-2245dc74fea7#-betterhorsekeys)`](#-betterhorsekeys)                      | Stable PDC `NamespacedKey` constants                                     |
| [`[BetterHorseSpawnEvent](https://chatgpt.com/c/6a803ca4-33a4-83ed-a556-2245dc74fea7#betterhorsespawnevent)`](#betterhorsespawnevent)           | Mount spawn event                                                        |
| [`[BetterHorseDespawnEvent](https://chatgpt.com/c/6a803ca4-33a4-83ed-a556-2245dc74fea7#betterhorsedespawnevent)`](#betterhorsedespawnevent)       | Mount-to-item conversion event                                           |
| [`[BetterHorseBreedEvent](https://chatgpt.com/c/6a803ca4-33a4-83ed-a556-2245dc74fea7#betterhorsebreedevent)`](#betterhorsebreedevent)           | Custom breeding event                                                    |
| [`[BetterHorseNeuterEvent](https://chatgpt.com/c/6a803ca4-33a4-83ed-a556-2245dc74fea7#betterhorseneuterevent)`](#betterhorseneuterevent)         | Horse neutering event                                                    |
| [`[BetterHorseAbilityUseEvent](https://chatgpt.com/c/6a803ca4-33a4-83ed-a556-2245dc74fea7#betterhorseabilityuseevent)`](#betterhorseabilityuseevent) | Trait ability activation event                                           |
| [[Usage Examples](https://chatgpt.com/c/6a803ca4-33a4-83ed-a556-2245dc74fea7#-usage-examples)](#-usage-examples)                          | Common API implementation examples                                       |
| [[Important Notes](https://chatgpt.com/c/6a803ca4-33a4-83ed-a556-2245dc74fea7#-important-api-notes)](#-important-api-notes)                    | Conversion, nullability, PDC, and event behavior                         |

---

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

Creates a fully tagged BetterHorses item using the plugin's configured horse-item material, lore formatting, and texture settings.

The generated item contains the metadata required to reconstruct the mount:

| Data           | Description                          |
| :------------- | :----------------------------------- |
| **Health**     | Maximum and current health           |
| **Speed**      | Movement speed                       |
| **Jump**       | Jump strength                        |
| **Gender**     | Mount gender                         |
| **Owner**      | Owner UUID when supplied             |
| **Name**       | Custom display name                  |
| **Appearance** | Horse color and style                |
| **Growth**     | Current growth stage                 |
| **Mount Type** | Horse, donkey, mule, etc.            |
| **Trait**      | Optional BetterHorses trait          |
| **Neutered**   | Neutered state                       |
| **Training**   | Initialized training metadata        |
| **Texture**    | Configured texture/model information |

#### Parameter behavior

**`owner`**

May be `null`. When supplied, its UUID is stored as the owner of the created horse item.

**`targetInventory`**

When supplied, BetterHorses attempts to place the generated item directly into this inventory.

**`dropIfFull`**

If the target inventory cannot accept the item and this value is `true`, the item is dropped at the location associated with the provided `targetInventory`.

> `owner` is **not** used to determine the drop location.

**`growthStage`**

Valid range:

```text
1 - 10
```

Values outside this range default to `10`.

**`mountType`**

May be `null`. `SupportedMountType.HORSE` is used by default.

**`traitOverride`**

When provided, BetterHorses attempts to assign the specified trait if:

* Traits are enabled globally
* The specified trait exists
* The specified trait is enabled

Using `"none"` prevents a trait override from being assigned.

When `traitOverride` is `null`, an enabled trait may be randomly selected according to its configured chance.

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

Creates a horse item while explicitly supplying its texture/model information.

Supported values:

* **Custom Model Data**
* **Item Model**
* **CIT string**
* **Model string**

The regular `createHorseItem(...)` overload automatically uses the texture data configured in [BetterHorse](https://chatgpt.com/c/6a803ca4-33a4-83ed-a556-2245dc74fea7#-betterhorse)s.

#### Texture override behavior

The following configuration option controls how custom texture data is resolved:

```yaml
settings:
  texture:
    override-texture-data: false
```

| Setting | Behavior                                                                                 |
| :------ | :--------------------------------------------------------------------------------------- |
| `false` | Explicit/stored values are preferred. Missing values fall back to the configured values. |
| `true`  | BetterHorses' configured texture data takes precedence.                                  |

---

## Getting API Wrappers

### Entity → `BetterHorse`

```java
Optional<BetterHorse> getBetterHorse(AbstractHorse horse)
```

Attempts to wrap an in-world mount as a [`BetterHorse`](#-betterhorse).

```java
BetterHorsesAPI.getBetterHorse(horse).ifPresent(betterHorse -> {
    double health = betterHorse.getMaxHealth();
    double speed = betterHorse.getSpeed();
    double jump = betterHorse.getJump();
});
```

Returns `Optional.empty()` if the supplied entity is not recognized as a BetterHorses mount.

---

### ItemStack → `[BetterHorseItem](https://chatgpt.com/c/6a803ca4-33a4-83ed-a556-2245dc74fea7#-betterhorseitem)`

```java
Optional<BetterHorseItem> getBetterHorse(ItemStack item)
```

Attempts to wrap an item as a [`BetterHorseItem`](#-betterhorseitem).

```java
BetterHorsesAPI.getBetterHorse(item).ifPresent(horseItem -> {
    Optional<Double> health = horseItem.getHealth();
    Optional<Double> speed = horseItem.getSpeed();
    Optional<Double> jump = horseItem.getJump();
});
```

Returns `Optional.empty()` if the supplied item is not recognized as a BetterHorses horse item.

---

## Item ↔ Entity Conversion

### Horse Item → Entity

```java
@Nullable AbstractHorse toHorse(
    @Nonnull ItemStack item,
    @Nonnull Player player
)
```

Spawns an in-world BetterHorses mount from the metadata stored on a horse item.

The mount is spawned at the supplied player's location and the player becomes its owner.

The conversion restores applicable data including:

* Maximum and current health
* Speed and jump strength
* Base stats
* Gender
* Growth stage and scale
* Mount type
* Trait
* Neutered state
* Ability cooldown
* Custom name
* Horse color and style
* Saddle and armor
* Chested state and chest contents
* Training progress
* Training cooldowns
* Texture/model metadata
* Undead transformation metadata

Returns `null` if the mount cannot be reconstructed or spawned.

> [!IMPORTANT]
> `toHorse(...)` does **not** consume the supplied `ItemStack`. Your plugin is responsible for removing the source item when appropriate.

> [!NOTE]
> `toHorse(...)` does not automatically fire `BetterHorseSpawnEvent`. Use [`[callSpawnEvent(...)](https://chatgpt.com/c/6a803ca4-33a4-83ed-a556-2245dc74fea7#callspawnevent)`](#callspawnevent) when implementing a custom spawn mechanic that should expose the BetterHorses event.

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

* Stats and current health
* Ownership
* Growth
* Traits
* Equipment
* Training data
* Texture data
* Chest data
* BetterHorses-specific metadata

When `ownerOverride` is supplied, its UUID becomes the stored owner. Otherwise, the existing Bukkit owner is used when available.

Returns `null` if the mount cannot be converted.

Chested mounts cannot be converted when:

```yaml
settings:
  allow-chested-mount-despawn: false
```

> [!IMPORTANT]
> `toItem(...)` does **not** remove the supplied entity. Your plugin is responsible for removing it after a successful conversion.

> [!NOTE]
> `toItem(...)` does not automatically fire `BetterHorseDespawnEvent`. Use [`[callDespawnEvent(...)](https://chatgpt.com/c/6a803ca4-33a4-83ed-a556-2245dc74fea7#calldespawnevent)`](#calldespawnevent) when implementing a custom despawn mechanic.

---

## Item / Entity Checks

### `isBetterHorse(...)`

```java
boolean isBetterHorse(Entity entity)
```

Returns whether an entity is recognized as a BetterHorses mount.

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

Returns whether an `ItemStack` contains BetterHorses horse metadata.

```java
if (BetterHorsesAPI.isHorseItem(item)) {
    // BetterHorses horse item
}
```

Use this for lightweight checks when a full `BetterHorseItem` wrapper is unnecessary.

---

## Event Utility Methods

### `callSpawnEvent(...)`

```java
void callSpawnEvent(
    AbstractHorse horse,
    ItemStack sourceItem,
    BetterHorseSpawnEvent.SpawnCause cause
)
```

Manually fires `BetterHorseSpawnEvent`.

```java
BetterHorsesAPI.callSpawnEvent(
    horse,
    sourceItem,
    BetterHorseSpawnEvent.SpawnCause.ITEM
);
```

Use this for custom spawn mechanics that should integrate with BetterHorses event listeners.

---

### `callDespawnEvent(...)`

```java
boolean callDespawnEvent(
    AbstractHorse horse,
    ItemStack resultItem
)
```

Manually fires `BetterHorseDespawnEvent`.

Returns `true` if a listener cancelled the event.

```java
if (BetterHorsesAPI.callDespawnEvent(horse, resultItem)) {
    return;
}

// Continue despawn
```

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

Passing `null` clears the texture/model values handled by this method.

---

# 🐴 `BetterHorse`

`BetterHorse` wraps an in-world `AbstractHorse` and provides synchronized access to BetterHorses mount data.

> [!TIP]
> Prefer `BetterHorsesAPI.getBetterHorse(horse)` over directly constructing the wrapper. This verifies that the entity is actually managed by BetterHorses.

## Method Reference

| Method                 | Return                 | Description                          |
| :--------------------- | :--------------------- | :----------------------------------- |
| `getHandle()`          | `AbstractHorse`        | Returns the underlying Bukkit entity |
| `getMaxHealth()`       | `double`               | Gets maximum health                  |
| `setMaxHealth(double)` | `void`                 | Changes maximum health               |
| `getSpeed()`           | `double`               | Gets movement speed                  |
| `setSpeed(double)`     | `void`                 | Changes movement speed               |
| `getJump()`            | `double`               | Gets jump strength                   |
| `setJump(double)`      | `void`                 | Changes jump strength                |
| `getTrait()`           | `Optional<String>`     | Gets the current trait key           |
| `setTrait(String)`     | `void`                 | Changes or removes the trait         |
| `getGrowthStage()`     | `Optional<Integer>`    | Gets the stored growth stage         |
| `setGrowthStage(int)`  | `void`                 | Changes the stored growth stage      |
| `getTextureData()`     | `HorseItemTextureData` | Gets texture/model metadata          |
| `setTextureData(...)`  | `void`                 | Changes texture/model metadata       |

### Stats

The stat setters synchronize the corresponding Bukkit attribute and BetterHorses PDC value:

```java
betterHorse.setMaxHealth(30.0);
betterHorse.setSpeed(0.3);
betterHorse.setJump(0.8);
```

### Traits

```java
betterHorse.setTrait("hellmare");
```

`null` or a blank value removes the trait:

```java
betterHorse.setTrait(null);
```

Non-empty trait keys are stored in lowercase.

### Growth

```java
Optional<Integer> stage = betterHorse.getGrowthStage();

betterHorse.setGrowthStage(8);
```

> [!WARNING]
> `setGrowthStage(...)` changes the stored growth metadata only. It does not automatically update the mount's scale or age.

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

Passing `null` to `setTextureData(...)` removes the stored texture values.

---

# 🎒 `BetterHorseItem`

`BetterHorseItem` wraps an `ItemStack` containing BetterHorses metadata.

> [!TIP]
> Prefer `BetterHorsesAPI.getBetterHorse(item)` so the item is verified before being wrapped.

## Method Reference

| Method                | Return                 | Description                 |
| :-------------------- | :--------------------- | :-------------------------- |
| `getHandle()`         | `ItemStack`            | Returns the underlying item |
| `getHealth()`         | `Optional<Double>`     | Gets stored maximum health  |
| `getSpeed()`          | `Optional<Double>`     | Gets stored movement speed  |
| `getJump()`           | `Optional<Double>`     | Gets stored jump strength   |
| `getMountType()`      | `Optional<String>`     | Gets the stored entity type |
| `getTextureData()`    | `HorseItemTextureData` | Gets texture/model data     |
| `setTextureData(...)` | `void`                 | Changes texture/model data  |

### Example

```java
BetterHorsesAPI.getBetterHorse(item).ifPresent(horseItem -> {

    horseItem.getHealth().ifPresent(health -> {
        // Use health
    });

    horseItem.getMountType().ifPresent(type -> {
        // Use mount type
    });
});
```

---

# 🎨 `HorseItemTextureData`

`HorseItemTextureData` represents the texture/model references associated with a BetterHorses item or mount.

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

| Method                 | Return                 | Description                  |
| :--------------------- | :--------------------- | :--------------------------- |
| `getCustomModelData()` | `Integer` or `null`    | Custom Model Data            |
| `getItemModel()`       | `String` or `null`     | Item Model                   |
| `getCitString()`       | `String` or `null`     | CIT reference                |
| `getModelString()`     | `String` or `null`     | Model reference              |
| `isEmpty()`            | `boolean`              | Whether all values are unset |
| `empty()`              | `HorseItemTextureData` | Creates empty texture data   |

### Value normalization

The class automatically normalizes its values:

* `null` strings remain `null`
* Empty strings become `null`
* Whitespace-only strings become `null`
* Strings are trimmed
* Custom Model Data values `<= 0` become `null`

Create completely empty texture data with:

```java
HorseItemTextureData texture = HorseItemTextureData.empty();
```

---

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
BetterHorseKeys.MOUNT_TYPE
BetterHorseKeys.TRAIT
BetterHorseKeys.NEUTERED
BetterHorseKeys.COOLDOWN
```

## Equipment

```java
BetterHorseKeys.SADDLE
BetterHorseKeys.ARMOR
BetterHorseKeys.ARMOR_DATA
```

## Chested Mounts

```java
BetterHorseKeys.CHESTED
BetterHorseKeys.CHEST_CONTENTS
```

## Base Stats

```java
BetterHorseKeys.BASE_HEALTH
BetterHorseKeys.BASE_SPEED
BetterHorseKeys.BASE_JUMP
```

## Training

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
BetterHorseKeys.UNDEAD_ARMOR_DATA
BetterHorseKeys.UNDEAD_CHESTED
BetterHorseKeys.UNDEAD_CHEST_CONTENTS
```

> [!CAUTION]
> Undead transformation keys preserve internal restoration state. Avoid modifying them unless your plugin intentionally integrates with BetterHorses' undead transformation system.

---

# ⚡ Events

All BetterHorses API events are located under:

```java
me.luisgamedev.betterhorses.api.events
```

They use Bukkit's standard event system and can be registered like any other Bukkit event.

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

```java
@EventHandler
public void onHorseSpawn(BetterHorseSpawnEvent event) {
    if (/* condition */) {
        event.setCancelled(true);
    }
}
```

---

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

## `BetterHorseBreedEvent`

> **Cancellable · Mutable**

Fired after BetterHorses calculates the resulting stats of a newly bred foal but **before** those values are applied.

Listeners can modify the breeding result.

### Mounts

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
    // Increase calculated health by 10%
    event.setHealth(event.getHealth() * 1.10);

    // Remove the resulting trait
    event.setTrait(null);
}
```

Cancelling stops the corresponding BetterHorses breeding operation.

---

## `BetterHorseNeuterEvent`

> **Cancellable · Mutable**

Fired before a BetterHorses horse item is neutered using:

```text
/horse neuter
```

### Methods

```java
@NotNull Player getPlayer()

@NotNull ItemStack getHorseItem()
void setHorseItem(@NotNull ItemStack horseItem)
```

`setHorseItem(...)` allows listeners to replace the target item before the operation continues.

```java
@EventHandler
public void onHorseNeuter(BetterHorseNeuterEvent event) {
    if (/* condition */) {
        event.setCancelled(true);
    }
}
```

Cancelling prevents the neutering operation from being applied.

---

## `BetterHorseAbilityUseEvent`

> **Cancellable · Mutable**

Fired when a rider attempts to activate a BetterHorses trait ability.

Examples include:

* Dash Boost
* Hellmare
* Ghost Horse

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

For compatibility and horse-specific integrations:

```java
Horse getHorse()
```

`getHorse()` returns the mount when it is a regular Bukkit `Horse`, otherwise `null`.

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

# 💡 Usage Examples

## Modify an In-World Mount

```java
if (!(entity instanceof AbstractHorse horse)) {
    return;
}

BetterHorsesAPI.getBetterHorse(horse).ifPresent(betterHorse -> {
    double currentSpeed = betterHorse.getSpeed();

    betterHorse.setSpeed(currentSpeed + 0.01);
});
```

---

## Read a Horse Item

```java
BetterHorsesAPI.getBetterHorse(item).ifPresent(horseItem -> {

    horseItem.getHealth().ifPresent(health -> {
        // Use health
    });

    horseItem.getMountType().ifPresent(mountType -> {
        // Use mount type
    });
});
```

---

## Change a Trait

```java
BetterHorsesAPI.getBetterHorse(horse).ifPresent(betterHorse -> {
    betterHorse.setTrait("hellmare");
});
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

BetterHorsesAPI.getBetterHorse(item).ifPresent(horseItem -> {
    horseItem.setTextureData(textureData);
});
```

---

## Convert an Item into a Mount

```java
AbstractHorse horse = BetterHorsesAPI.toHorse(item, player);

if (horse == null) {
    return;
}

// toHorse() does not consume the original item.
// Remove it here if your mechanic requires it.
```

With the BetterHorses spawn event:

```java
AbstractHorse horse = BetterHorsesAPI.toHorse(item, player);

if (horse == null) {
    return;
}

BetterHorsesAPI.callSpawnEvent(
    horse,
    item,
    BetterHorseSpawnEvent.SpawnCause.ITEM
);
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

# ⚠️ Important API Notes

> [!IMPORTANT]
> These behaviors are especially relevant when implementing custom spawn/despawn mechanics.

### Conversion is non-destructive

```java
BetterHorsesAPI.toHorse(item, player);
```

does **not** consume the source item.

```java
BetterHorsesAPI.toItem(horse, player);
```

does **not** remove the source entity.

Your plugin remains responsible for inventory and entity removal.

### Conversion and events are separate

The conversion methods do not automatically fire:

```java
BetterHorseSpawnEvent
BetterHorseDespawnEvent
```

Use:

```java
BetterHorsesAPI.callSpawnEvent(...)
BetterHorsesAPI.callDespawnEvent(...)
```

when your custom mechanics should participate in BetterHorses' event system.

### Handle `Optional` values

The following wrapper methods may contain no value:

```java
BetterHorse.getTrait()
BetterHorse.getGrowthStage()

BetterHorseItem.getHealth()
BetterHorseItem.getSpeed()
BetterHorseItem.getJump()
BetterHorseItem.getMountType()
```

Handle them as `Optional` rather than assuming metadata is always present.

### Handle nullable conversions

Both conversion operations may fail:

```java
@Nullable AbstractHorse BetterHorsesAPI.toHorse(...)
@Nullable ItemStack BetterHorsesAPI.toItem(...)
```

Always verify the returned value before continuing.

### Prefer API wrappers over direct PDC access

For example:

```java
betterHorse.setSpeed(0.3);
```

is preferable to directly modifying:

```java
BetterHorseKeys.SPEED
```

because `BetterHorse#setSpeed(...)` keeps the Bukkit attribute and BetterHorses PDC metadata synchronized.

---

# 📦 Common Imports

### Core API

```java
import me.luisgamedev.betterhorses.api.BetterHorsesAPI;
import me.luisgamedev.betterhorses.api.BetterHorse;
import me.luisgamedev.betterhorses.api.BetterHorseItem;
import me.luisgamedev.betterhorses.api.BetterHorseKeys;
import me.luisgamedev.betterhorses.api.HorseItemTextureData;
```

### Events

```java
import me.luisgamedev.betterhorses.api.events.BetterHorseSpawnEvent;
import me.luisgamedev.betterhorses.api.events.BetterHorseDespawnEvent;
import me.luisgamedev.betterhorses.api.events.BetterHorseBreedEvent;
import me.luisgamedev.betterhorses.api.events.BetterHorseNeuterEvent;
import me.luisgamedev.betterhorses.api.events.BetterHorseAbilityUseEvent;
```

---

# 🔒 Compatibility

The public API should be preferred over directly accessing BetterHorses internal implementation classes.

`BetterHorseKeys` centralizes the PDC keys used by BetterHorses and is designed to keep those metadata identifiers stable for backwards compatibility.

Using the public API wherever possible provides the safest integration path across future BetterHorses versions.