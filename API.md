<html>
<body>
<!--StartFragment--><html><head></head><body><h1>BetterHorses Developer API</h1><p>The BetterHorses API provides public developer-facing hooks for creating, inspecting, modifying, converting, and reacting to BetterHorses mounts without directly interacting with internal plugin implementation details.</p><p>The API is located under:</p><pre><code class="language-java">me.luisgamedev.betterhorses.api
</code></pre><p>Events are located under:</p><pre><code class="language-java">me.luisgamedev.betterhorses.api.events
</code></pre><h2>API Overview</h2>
Reference | Description
-- | --
BetterHorsesAPI | Main API entry point for creating, converting, checking, and managing BetterHorses mounts and items
BetterHorse | Wrapper for an in-world BetterHorses mount
BetterHorseItem | Wrapper for a BetterHorses horse item
HorseItemTextureData | Container for CustomModelData, Item Model, CIT, and model references
BetterHorseKeys | Stable NamespacedKey constants used by BetterHorses
BetterHorseSpawnEvent | Fired when a BetterHorses mount spawns
BetterHorseDespawnEvent | Fired before a mount is converted back into an item
BetterHorseBreedEvent | Fired before calculated breeding results are applied
BetterHorseNeuterEvent | Fired before a horse item is neutered
BetterHorseAbilityUseEvent | Fired when a rider attempts to use a trait ability

<hr><h1>BetterHorsesAPI</h1><p><code inline="">BetterHorsesAPI</code> is the main utility entry point for interacting with BetterHorses.</p><pre><code class="language-java">import me.luisgamedev.betterhorses.api.BetterHorsesAPI;
</code></pre><h2>Creating Horse Items</h2><h3><code inline="">createHorseItem</code></h3><pre><code class="language-java">ItemStack createHorseItem(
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
</code></pre><p>Creates a fully tagged BetterHorses item using the plugin's configured horse-item material and texture settings.</p><p>The generated item contains the metadata required to reconstruct the mount, including:</p><ul><li><p>Health and current health</p></li><li><p>Speed</p></li><li><p>Jump strength</p></li><li><p>Gender</p></li><li><p>Owner UUID, when an owner is supplied</p></li><li><p>Display name</p></li><li><p>Default horse color and style</p></li><li><p>Growth stage</p></li><li><p>Mount type</p></li><li><p>Neutered state</p></li><li><p>Trait</p></li><li><p>Training data</p></li><li><p>Texture/model data</p></li></ul><p><code inline="">mountType</code> may be <code inline="">null</code>, in which case <code inline="">HORSE</code> is used.</p><p>The valid growth-stage range is <code inline="">1–10</code>. Values outside this range are set to <code inline="">10</code>.</p><p>If <code inline="">traitOverride</code> is provided, BetterHorses attempts to use the specified trait if traits are enabled and that trait exists and is enabled. <code inline="">"none"</code> prevents a trait override from being applied.</p><p>If <code inline="">traitOverride</code> is <code inline="">null</code>, BetterHorses may randomly assign one of the enabled traits according to its configured chance.</p><p>If <code inline="">targetInventory</code> is supplied, the generated item is automatically added to it. If the inventory cannot accept the item and <code inline="">dropIfFull</code> is <code inline="">true</code>, the item is dropped at the owner's location.</p><p>The generated <code inline="">ItemStack</code> is returned regardless of whether a target inventory was supplied.</p><blockquote><p><strong>Note:</strong> If <code inline="">dropIfFull</code> is enabled, an <code inline="">owner</code> should be supplied because the owner's location is used for dropping the item.</p></blockquote><hr><h3><code inline="">createHorseItem</code> with custom texture data</h3><pre><code class="language-java">ItemStack createHorseItem(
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
</code></pre><p>Creates a horse item while allowing explicit texture/model references to be supplied.</p><p>This overload supports:</p><ul><li><p>Custom Model Data</p></li><li><p>Item Model</p></li><li><p>CIT string</p></li><li><p>Model string</p></li></ul><p>The configured <code inline="">settings.texture.override-texture-data</code> setting determines how supplied/stored texture data interacts with the plugin configuration.</p><p>When override mode is disabled, explicitly supplied values are used where available and missing values fall back to the configured texture data.</p><p>When override mode is enabled, the configured texture data takes precedence.</p><p>The regular <code inline="">createHorseItem(...)</code> overload automatically uses BetterHorses' configured texture data.</p><hr><h1>Getting BetterHorse Wrappers</h1><h2>Entity → BetterHorse</h2><pre><code class="language-java">Optional&lt;BetterHorse&gt; getBetterHorse(AbstractHorse horse)
</code></pre><p>Attempts to wrap an in-world <code inline="">AbstractHorse</code> as a <code inline="">BetterHorse</code>.</p><p>Example:</p><pre><code class="language-java">Optional&lt;BetterHorse&gt; betterHorse = BetterHorsesAPI.getBetterHorse(horse);

betterHorse.ifPresent(bh -&gt; {
    double health = bh.getMaxHealth();
    double speed = bh.getSpeed();
    double jump = bh.getJump();
});
</code></pre><p>Returns <code inline="">Optional.empty()</code> if the entity is not recognized as a BetterHorses mount.</p><hr><h2>ItemStack → BetterHorseItem</h2><pre><code class="language-java">Optional&lt;BetterHorseItem&gt; getBetterHorse(ItemStack item)
</code></pre><p>Attempts to wrap an <code inline="">ItemStack</code> as a <code inline="">BetterHorseItem</code>.</p><p>Example:</p><pre><code class="language-java">Optional&lt;BetterHorseItem&gt; betterHorseItem = BetterHorsesAPI.getBetterHorse(item);

betterHorseItem.ifPresent(bh -&gt; {
    Optional&lt;Double&gt; health = bh.getHealth();
    Optional&lt;Double&gt; speed = bh.getSpeed();
    Optional&lt;Double&gt; jump = bh.getJump();
});
</code></pre><p>Returns <code inline="">Optional.empty()</code> if the supplied item is not recognized as a BetterHorses horse item.</p><hr><h1>Item / Entity Conversion</h1><h2>Horse Item → Entity</h2><pre><code class="language-java">@Nullable AbstractHorse toHorse(
    @Nonnull ItemStack item,
    @Nonnull Player player
)
</code></pre><p>Spawns an in-world BetterHorses mount using the metadata stored on the supplied horse item.</p><p>The mount is spawned at the supplied player's location and the player becomes its owner.</p><p>The method restores applicable stored data such as:</p><ul><li><p>Maximum and current health</p></li><li><p>Speed</p></li><li><p>Jump strength</p></li><li><p>Base stats</p></li><li><p>Gender</p></li><li><p>Growth stage</p></li><li><p>Mount type</p></li><li><p>Trait</p></li><li><p>Neutered state</p></li><li><p>Ability cooldown</p></li><li><p>Custom name</p></li><li><p>Horse color and style</p></li><li><p>Saddle</p></li><li><p>Armor and serialized armor data</p></li><li><p>Chest state and chest contents</p></li><li><p>Training progress and training cooldowns</p></li><li><p>Texture/model metadata</p></li><li><p>Undead transformation metadata</p></li></ul><p>Growth settings are also applied when growth is enabled for the mount type.</p><p>Returns <code inline="">null</code> if the item cannot be converted, for example if required metadata is missing, the mount type is disabled, or the entity cannot be spawned.</p><blockquote><p><strong>Important:</strong> <code inline="">toHorse(...)</code> does <strong>not</strong> consume or remove the supplied <code inline="">ItemStack</code>. If you are implementing your own item-to-horse mechanic, you are responsible for removing the source item when appropriate.</p></blockquote><blockquote><p><strong>Events:</strong> <code inline="">toHorse(...)</code> does not automatically call <code inline="">BetterHorseSpawnEvent</code>. Use <code inline="">callSpawnEvent(...)</code> if your custom mechanic should expose the BetterHorses spawn event.</p></blockquote><hr><h2>Entity → Horse Item</h2><pre><code class="language-java">@Nullable ItemStack toItem(
    @Nonnull AbstractHorse horse,
    @Nullable Player ownerOverride
)
</code></pre><p>Creates a BetterHorses horse item representing an in-world mount.</p><p>The generated item preserves applicable mount data, including stats, current health, ownership, growth, traits, equipment, training data, texture data, chest data, and other BetterHorses metadata.</p><p>If <code inline="">ownerOverride</code> is supplied, that player's UUID is stored as the owner of the resulting item. Otherwise, the existing Bukkit owner is used when available.</p><p>Returns <code inline="">null</code> when the mount cannot be converted.</p><p>For example, conversion can fail when the mount type is unsupported or disabled. Chested mounts also cannot be converted when:</p><pre><code class="language-yaml">settings.allow-chested-mount-despawn: false
</code></pre><blockquote><p><strong>Important:</strong> <code inline="">toItem(...)</code> does <strong>not</strong> remove the supplied entity. It only creates and returns its item representation. If you are implementing your own despawn mechanic, you are responsible for removing the entity after a successful conversion.</p></blockquote><blockquote><p><strong>Events:</strong> <code inline="">toItem(...)</code> does not automatically call <code inline="">BetterHorseDespawnEvent</code>. Use <code inline="">callDespawnEvent(...)</code> if your custom mechanic should expose the BetterHorses despawn event.</p></blockquote><hr><h1>Item / Entity Checks</h1><h2><code inline="">isBetterHorse</code></h2><pre><code class="language-java">boolean isBetterHorse(Entity entity)
</code></pre><p>Checks whether an entity is recognized as a BetterHorses mount.</p><p>Example:</p><pre><code class="language-java">if (BetterHorsesAPI.isBetterHorse(entity)) {
    // BetterHorses-managed mount
}
</code></pre><p>The method checks for BetterHorses persistent metadata and also supports older metadata layouts that may not contain the newer mount-type key.</p><hr><h2><code inline="">isHorseItem</code></h2><pre><code class="language-java">boolean isHorseItem(ItemStack item)
</code></pre><p>Checks whether an <code inline="">ItemStack</code> contains BetterHorses horse metadata.</p><p>Example:</p><pre><code class="language-java">if (BetterHorsesAPI.isHorseItem(item)) {
    // BetterHorses horse item
}
</code></pre><p>This is useful when only a lightweight check is required and a <code inline="">BetterHorseItem</code> wrapper is not needed.</p><hr><h1>Event Utility Methods</h1><h2><code inline="">callSpawnEvent</code></h2><pre><code class="language-java">void callSpawnEvent(
    AbstractHorse horse,
    ItemStack sourceItem,
    BetterHorseSpawnEvent.SpawnCause cause
)
</code></pre><p>Manually fires a <code inline="">BetterHorseSpawnEvent</code>.</p><p>This is useful for custom spawn mechanics that should integrate with plugins listening for BetterHorses spawns.</p><p>Example:</p><pre><code class="language-java">BetterHorsesAPI.callSpawnEvent(
    horse,
    sourceItem,
    BetterHorseSpawnEvent.SpawnCause.ITEM
);
</code></pre><p>Listeners may cancel the event.</p><hr><h2><code inline="">callDespawnEvent</code></h2><pre><code class="language-java">boolean callDespawnEvent(
    AbstractHorse horse,
    ItemStack resultItem
)
</code></pre><p>Manually fires a <code inline="">BetterHorseDespawnEvent</code>.</p><p>Returns <code inline="">true</code> when the event was cancelled.</p><p>Example:</p><pre><code class="language-java">if (BetterHorsesAPI.callDespawnEvent(horse, resultItem)) {
    return;
}

// Continue custom despawn logic
</code></pre><hr><h1>Texture API</h1><p>BetterHorses exposes texture/model information through <code inline="">HorseItemTextureData</code>.</p><h2>Get configured texture data</h2><pre><code class="language-java">HorseItemTextureData getConfiguredTextureData()
</code></pre><p>Returns the texture/model data currently configured in BetterHorses.</p><p>This includes:</p><ul><li><p>Custom Model Data</p></li><li><p>Item Model</p></li><li><p>CIT string</p></li><li><p>Model string</p></li></ul><p>Example:</p><pre><code class="language-java">HorseItemTextureData textureData =
        BetterHorsesAPI.getConfiguredTextureData();
</code></pre><hr><h2>Get texture data from an item</h2><pre><code class="language-java">HorseItemTextureData getTextureData(@Nonnull ItemStack item)
</code></pre><p>Reads BetterHorses texture/model information from an <code inline="">ItemStack</code>.</p><p>Example:</p><pre><code class="language-java">HorseItemTextureData texture =
        BetterHorsesAPI.getTextureData(item);

Integer customModelData = texture.getCustomModelData();
String itemModel = texture.getItemModel();
</code></pre><hr><h2>Apply texture data to an item</h2><pre><code class="language-java">void applyTextureData(
    @Nonnull ItemStack item,
    @Nullable HorseItemTextureData textureData
)
</code></pre><p>Applies BetterHorses texture/model information to an existing item.</p><p>Example:</p><pre><code class="language-java">HorseItemTextureData texture = new HorseItemTextureData(
    1001,
    "betterhorses:horse",
    null,
    null
);

BetterHorsesAPI.applyTextureData(item, texture);
</code></pre><p>Passing <code inline="">null</code> removes the BetterHorses texture/model values handled by this method.</p><hr><h1>Data Wrappers</h1><h1>BetterHorse</h1><p><code inline="">BetterHorse</code> wraps an in-world <code inline="">AbstractHorse</code> and provides convenient access to BetterHorses data.</p><pre><code class="language-java">BetterHorse betterHorse = new BetterHorse(horse);
</code></pre><p>When possible, prefer obtaining the wrapper through:</p><pre><code class="language-java">BetterHorsesAPI.getBetterHorse(horse)
</code></pre><p>so that the entity is verified first.</p><h2>Get underlying entity</h2><pre><code class="language-java">AbstractHorse getHandle()
</code></pre><p>Returns the underlying Bukkit <code inline="">AbstractHorse</code>.</p><hr><h2>Maximum health</h2><pre><code class="language-java">double getMaxHealth()
void setMaxHealth(double value)
</code></pre><p>Reads or modifies the mount's maximum health.</p><p><code inline="">setMaxHealth(...)</code> updates both the Bukkit attribute and the corresponding BetterHorses persistent metadata.</p><hr><h2>Movement speed</h2><pre><code class="language-java">double getSpeed()
void setSpeed(double value)
</code></pre><p>Reads or modifies the mount's movement speed.</p><p><code inline="">setSpeed(...)</code> updates both the Bukkit attribute and BetterHorses persistent metadata.</p><hr><h2>Jump strength</h2><pre><code class="language-java">double getJump()
void setJump(double value)
</code></pre><p>Reads or modifies the mount's jump strength.</p><p><code inline="">setJump(...)</code> updates both the Bukkit attribute and BetterHorses persistent metadata.</p><hr><h2>Trait</h2><pre><code class="language-java">Optional&lt;String&gt; getTrait()
void setTrait(String trait)
</code></pre><p>Returns the mount's trait key when one is present.</p><p>Setting the trait to <code inline="">null</code> or a blank string removes the stored trait.</p><p>Non-empty trait keys are stored in lowercase.</p><p>Example:</p><pre><code class="language-java">betterHorse.setTrait("hellmare");

betterHorse.getTrait().ifPresent(trait -&gt; {
    // Use trait
});
</code></pre><hr><h2>Growth stage</h2><pre><code class="language-java">Optional&lt;Integer&gt; getGrowthStage()
void setGrowthStage(int stage)
</code></pre><p>Reads or changes the stored growth stage.</p><blockquote><p><code inline="">setGrowthStage(...)</code> changes the BetterHorses metadata only. It does not automatically recalculate the entity's physical scale, age, or other growth-related properties.</p></blockquote><hr><h2>Texture data</h2><pre><code class="language-java">HorseItemTextureData getTextureData()
void setTextureData(HorseItemTextureData textureData)
</code></pre><p>Reads or changes the texture/model metadata stored on the mount.</p><p>Passing <code inline="">null</code> to <code inline="">setTextureData(...)</code> removes the stored texture values.</p><hr><h1>BetterHorseItem</h1><p><code inline="">BetterHorseItem</code> wraps an <code inline="">ItemStack</code> containing BetterHorses metadata.</p><pre><code class="language-java">BetterHorseItem horseItem = new BetterHorseItem(item);
</code></pre><p>When possible, prefer:</p><pre><code class="language-java">BetterHorsesAPI.getBetterHorse(item)
</code></pre><p>so that the item is verified first.</p><h2>Get underlying ItemStack</h2><pre><code class="language-java">ItemStack getHandle()
</code></pre><p>Returns the wrapped Bukkit <code inline="">ItemStack</code>.</p><hr><h2>Health</h2><pre><code class="language-java">Optional&lt;Double&gt; getHealth()
</code></pre><p>Returns the stored maximum health value.</p><hr><h2>Speed</h2><pre><code class="language-java">Optional&lt;Double&gt; getSpeed()
</code></pre><p>Returns the stored movement speed.</p><hr><h2>Jump strength</h2><pre><code class="language-java">Optional&lt;Double&gt; getJump()
</code></pre><p>Returns the stored jump strength.</p><hr><h2>Mount type</h2><pre><code class="language-java">Optional&lt;String&gt; getMountType()
</code></pre><p>Returns the stored mount-type identifier.</p><p>The value corresponds to the stored entity type.</p><hr><h2>Texture data</h2><pre><code class="language-java">HorseItemTextureData getTextureData()
void setTextureData(HorseItemTextureData textureData)
</code></pre><p>Reads or modifies the item's BetterHorses texture/model data.</p><p>Example:</p><pre><code class="language-java">BetterHorsesAPI.getBetterHorse(item).ifPresent(horseItem -&gt; {
    HorseItemTextureData texture = horseItem.getTextureData();

    horseItem.setTextureData(
        new HorseItemTextureData(
            1001,
            "betterhorses:horse",
            null,
            null
        )
    );
});
</code></pre><hr><h1>HorseItemTextureData</h1><p><code inline="">HorseItemTextureData</code> represents texture/model references used by BetterHorses horse items and mounts.</p><pre><code class="language-java">HorseItemTextureData(
    @Nullable Integer customModelData,
    @Nullable String itemModel,
    @Nullable String citString,
    @Nullable String modelString
)
</code></pre><p>Example:</p><pre><code class="language-java">HorseItemTextureData texture = new HorseItemTextureData(
    1001,
    "betterhorses:horse",
    "custom_horse",
    "horse_model"
);
</code></pre><h2>Available values</h2><pre><code class="language-java">@Nullable Integer getCustomModelData()
@Nullable String getItemModel()
@Nullable String getCitString()
@Nullable String getModelString()
</code></pre><p>All values may be <code inline="">null</code> when not configured.</p><p>Empty or whitespace-only strings are normalized to <code inline="">null</code>.</p><p>Custom Model Data values less than or equal to <code inline="">0</code> are also normalized to <code inline="">null</code>.</p><hr><h2>Empty texture data</h2><pre><code class="language-java">static HorseItemTextureData empty()
</code></pre><p>Creates a texture-data object with no configured values.</p><p>Equivalent to:</p><pre><code class="language-java">new HorseItemTextureData(
    null,
    null,
    null,
    null
);
</code></pre><hr><h2>Check whether texture data is empty</h2><pre><code class="language-java">boolean isEmpty()
</code></pre><p>Returns <code inline="">true</code> when none of the four supported texture/model values are configured.</p><p>Example:</p><pre><code class="language-java">HorseItemTextureData texture =
        BetterHorsesAPI.getTextureData(item);

if (!texture.isEmpty()) {
    // Item contains BetterHorses texture/model data
}
</code></pre><hr><h1>BetterHorseKeys</h1><p><code inline="">BetterHorseKeys</code> contains the stable <code inline="">NamespacedKey</code> constants BetterHorses uses to store metadata on entities and items.</p><p>These keys are intended to remain stable for backwards compatibility with mounts created by previous BetterHorses versions.</p><p>When possible, prefer <code inline="">BetterHorse</code>, <code inline="">BetterHorseItem</code>, and the utility methods in <code inline="">BetterHorsesAPI</code> over manually manipulating PDC data.</p><p>Direct access is available when more advanced integrations require it.</p><h2>Core mount data</h2><pre><code class="language-java">BetterHorseKeys.GENDER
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
</code></pre><hr><h2>Equipment data</h2><pre><code class="language-java">BetterHorseKeys.SADDLE
BetterHorseKeys.ARMOR
BetterHorseKeys.ARMOR_DATA
</code></pre><p><code inline="">ARMOR_DATA</code> can preserve serialized item data in addition to the armor material.</p><hr><h2>Chested mount data</h2><pre><code class="language-java">BetterHorseKeys.CHESTED
BetterHorseKeys.CHEST_CONTENTS
</code></pre><p>Used by supported chested mounts to preserve their chest state and stored contents.</p><hr><h2>Base stats</h2><pre><code class="language-java">BetterHorseKeys.BASE_HEALTH
BetterHorseKeys.BASE_SPEED
BetterHorseKeys.BASE_JUMP
</code></pre><p>These values store the mount's base stats independently from modifications such as training or temporary effects.</p><hr><h2>Training data</h2><pre><code class="language-java">BetterHorseKeys.TRAINING_RIDING_UNITS
BetterHorseKeys.TRAINING_BRUSHING_UNITS
BetterHorseKeys.TRAINING_FEEDING_UNITS

BetterHorseKeys.TRAINING_BRUSH_COOLDOWN
BetterHorseKeys.TRAINING_FEED_COOLDOWN
</code></pre><p>These keys store BetterHorses training progress and training-related cooldowns.</p><hr><h2>Texture/model data</h2><pre><code class="language-java">BetterHorseKeys.TEXTURE_CUSTOM_MODEL_DATA
BetterHorseKeys.TEXTURE_ITEM_MODEL
BetterHorseKeys.TEXTURE_CIT_STRING
BetterHorseKeys.TEXTURE_MODEL_STRING
</code></pre><p>Use <code inline="">HorseItemTextureData</code> and the texture methods exposed by the API when possible instead of manipulating these keys manually.</p><hr><h2>Undead trait data</h2><pre><code class="language-java">BetterHorseKeys.UNDEAD_SKELETON
BetterHorseKeys.UNDEAD_ORIGINAL_TYPE
BetterHorseKeys.UNDEAD_ORIGINAL_HEALTH
BetterHorseKeys.UNDEAD_ORIGINAL_SPEED
BetterHorseKeys.UNDEAD_ORIGINAL_JUMP
BetterHorseKeys.UNDEAD_ORIGINAL_COLOR
BetterHorseKeys.UNDEAD_ORIGINAL_STYLE
BetterHorseKeys.UNDEAD_ARMOR_DATA
BetterHorseKeys.UNDEAD_CHESTED
BetterHorseKeys.UNDEAD_CHEST_CONTENTS
</code></pre><p>These keys preserve information required by BetterHorses' undead transformation mechanics.</p><p>Plugins should generally avoid modifying these values unless they intentionally integrate with the undead transformation system.</p><hr><h1>Events</h1><p>BetterHorses exposes Bukkit events under:</p><pre><code class="language-java">me.luisgamedev.betterhorses.api.events
</code></pre><p>They can be handled using normal Bukkit listeners.</p><p>Example:</p><pre><code class="language-java">public class HorseListener implements Listener {

    @EventHandler
    public void onHorseSpawn(BetterHorseSpawnEvent event) {
        AbstractHorse horse = event.getHorse();

        // Your logic
    }
}
</code></pre><hr><h1>BetterHorseSpawnEvent</h1><pre><code class="language-java">BetterHorseSpawnEvent
</code></pre><p><strong>Cancellable</strong></p><p>Fired whenever BetterHorses handles the spawning of a BetterHorses mount, either from a horse item or through a natural spawn.</p><h2>Methods</h2><pre><code class="language-java">@NotNull AbstractHorse getHorse()
@NotNull SpawnCause getCause()
@Nullable ItemStack getSourceItem()
</code></pre><p><code inline="">getSourceItem()</code> may return <code inline="">null</code>, such as when no source item exists for the spawn.</p><h2>Spawn causes</h2><pre><code class="language-java">BetterHorseSpawnEvent.SpawnCause.ITEM
BetterHorseSpawnEvent.SpawnCause.NATURAL
</code></pre><h2>Cancelling</h2><pre><code class="language-java">@EventHandler
public void onHorseSpawn(BetterHorseSpawnEvent event) {
    if (/* condition */) {
        event.setCancelled(true);
    }
}
</code></pre><p>Cancelling the event allows the corresponding BetterHorses spawn operation to be blocked.</p><hr><h1>BetterHorseDespawnEvent</h1><pre><code class="language-java">BetterHorseDespawnEvent
</code></pre><p><strong>Cancellable</strong></p><p>Fired when a BetterHorses mount is about to be converted back into an item.</p><h2>Methods</h2><pre><code class="language-java">@NotNull AbstractHorse getHorse()
@Nullable ItemStack getResultItem()
</code></pre><p><code inline="">getResultItem()</code> represents the item that will be given to the player.</p><p>It may be <code inline="">null</code> when the horse has not yet been converted into an item at the time the event is fired.</p><h2>Cancelling</h2><pre><code class="language-java">@EventHandler
public void onHorseDespawn(BetterHorseDespawnEvent event) {
    if (/* condition */) {
        event.setCancelled(true);
    }
}
</code></pre><p>Cancelling prevents the corresponding BetterHorses despawn/conversion operation from continuing.</p><hr><h1>BetterHorseBreedEvent</h1><pre><code class="language-java">BetterHorseBreedEvent
</code></pre><p><strong>Cancellable</strong></p><p>Fired after BetterHorses calculates the resulting stats for a newly bred foal but before those values are applied.</p><p>This allows other plugins to inspect or modify the breeding result.</p><h2>Parent and child access</h2><pre><code class="language-java">@NotNull AbstractHorse getChild()
@NotNull AbstractHorse getFather()
@NotNull AbstractHorse getMother()
</code></pre><hr><h2>Health</h2><pre><code class="language-java">double getHealth()
void setHealth(double health)
</code></pre><hr><h2>Speed</h2><pre><code class="language-java">double getSpeed()
void setSpeed(double speed)
</code></pre><hr><h2>Jump strength</h2><pre><code class="language-java">double getJump()
void setJump(double jump)
</code></pre><hr><h2>Gender</h2><pre><code class="language-java">@NotNull String getGender()
void setGender(@NotNull String gender)
</code></pre><hr><h2>Trait</h2><pre><code class="language-java">@Nullable String getTrait()
void setTrait(@Nullable String trait)
</code></pre><p>A <code inline="">null</code> trait represents a foal without a trait.</p><hr><h2>Example</h2><pre><code class="language-java">@EventHandler
public void onHorseBreed(BetterHorseBreedEvent event) {
    // Increase the calculated health by 10%
    event.setHealth(event.getHealth() * 1.10);

    // Remove the resulting trait
    event.setTrait(null);
}
</code></pre><p>Cancelling the event stops the corresponding BetterHorses breeding operation.</p><hr><h1>BetterHorseNeuterEvent</h1><pre><code class="language-java">BetterHorseNeuterEvent
</code></pre><p><strong>Cancellable</strong></p><p>Fired when a BetterHorses item is about to be neutered through:</p><pre><code class="language-text">/horse neuter
</code></pre><h2>Methods</h2><pre><code class="language-java">@NotNull Player getPlayer()

@NotNull ItemStack getHorseItem()
void setHorseItem(@NotNull ItemStack horseItem)
</code></pre><p><code inline="">getPlayer()</code> returns the player performing the operation.</p><p><code inline="">getHorseItem()</code> returns the item currently targeted by the command.</p><p><code inline="">setHorseItem(...)</code> allows a listener to replace the target item before the operation continues.</p><h2>Example</h2><pre><code class="language-java">@EventHandler
public void onHorseNeuter(BetterHorseNeuterEvent event) {
    Player player = event.getPlayer();
    ItemStack item = event.getHorseItem();

    if (/* condition */) {
        event.setCancelled(true);
    }
}
</code></pre><p>Cancelling the event prevents the neutering operation from being applied.</p><hr><h1>BetterHorseAbilityUseEvent</h1><pre><code class="language-java">BetterHorseAbilityUseEvent
</code></pre><p><strong>Cancellable</strong></p><p>Fired when a rider attempts to activate a BetterHorses trait ability.</p><p>Examples include abilities associated with traits such as:</p><ul><li><p>Dash Boost</p></li><li><p>Hellmare</p></li><li><p>Ghost Horse</p></li></ul><p>The event supports all BetterHorses <code inline="">AbstractHorse</code> mount types.</p><h2>Player</h2><pre><code class="language-java">@NotNull Player getPlayer()
</code></pre><p>Returns the player attempting to activate the ability.</p><hr><h2>Mount</h2><pre><code class="language-java">@NotNull AbstractHorse getMount()
</code></pre><p>Returns the mount attempting to use the ability.</p><p>This should generally be preferred over <code inline="">getHorse()</code> because BetterHorses supports mount types other than regular horses.</p><hr><h2>Horse compatibility accessor</h2><pre><code class="language-java">Horse getHorse()
</code></pre><p>Returns the mount as a Bukkit <code inline="">Horse</code> when the current mount is actually a horse.</p><p>Returns <code inline="">null</code> for other supported <code inline="">AbstractHorse</code> types.</p><p>Example:</p><pre><code class="language-java">Horse horse = event.getHorse();

if (horse != null) {
    // Regular horse-specific logic
}
</code></pre><hr><h2>Trait key</h2><pre><code class="language-java">@NotNull String getTraitKey()
void setTraitKey(@NotNull String traitKey)
</code></pre><p>Returns or changes the trait key associated with the ability attempt.</p><p>Because the trait key is mutable, listeners may redirect the ability handling to another trait key when appropriate.</p><hr><h2>Cancelling</h2><pre><code class="language-java">@EventHandler
public void onAbilityUse(BetterHorseAbilityUseEvent event) {
    if (/* condition */) {
        event.setCancelled(true);
    }
}
</code></pre><p>Cancelling prevents the ability from executing and keeps the previous cooldown state intact.</p><hr><h1>Common Usage Examples</h1><h2>Check and modify an in-world mount</h2><pre><code class="language-java">if (!(entity instanceof AbstractHorse horse)) {
    return;
}

BetterHorsesAPI.getBetterHorse(horse).ifPresent(betterHorse -&gt; {
    double currentSpeed = betterHorse.getSpeed();

    betterHorse.setSpeed(currentSpeed + 0.01);
});
</code></pre><hr><h2>Read a BetterHorses item</h2><pre><code class="language-java">BetterHorsesAPI.getBetterHorse(item).ifPresent(horseItem -&gt; {

    horseItem.getHealth().ifPresent(health -&gt; {
        // Use health
    });

    horseItem.getMountType().ifPresent(mountType -&gt; {
        // Use mount type
    });
});
</code></pre><hr><h2>Modify a mount trait</h2><pre><code class="language-java">BetterHorsesAPI.getBetterHorse(horse).ifPresent(betterHorse -&gt; {
    betterHorse.setTrait("hellmare");
});
</code></pre><p>Remove the trait with:</p><pre><code class="language-java">BetterHorsesAPI.getBetterHorse(horse).ifPresent(betterHorse -&gt; {
    betterHorse.setTrait(null);
});
</code></pre><hr><h2>Apply custom texture data</h2><pre><code class="language-java">HorseItemTextureData textureData = new HorseItemTextureData(
    1001,
    "betterhorses:custom_horse",
    "custom_horse",
    "custom_horse_model"
);

BetterHorsesAPI.getBetterHorse(item).ifPresent(horseItem -&gt; {
    horseItem.setTextureData(textureData);
});
</code></pre><hr><h2>Convert an item into a mount</h2><pre><code class="language-java">AbstractHorse horse = BetterHorsesAPI.toHorse(item, player);

if (horse == null) {
    return;
}

// toHorse() does not consume the original item.
// Remove it here if your mechanic requires it.
</code></pre><p>If your custom mechanic should expose the BetterHorses spawn event:</p><pre><code class="language-java">AbstractHorse horse = BetterHorsesAPI.toHorse(item, player);

if (horse == null) {
    return;
}

BetterHorsesAPI.callSpawnEvent(
    horse,
    item,
    BetterHorseSpawnEvent.SpawnCause.ITEM
);
</code></pre><hr><h2>Convert a mount into an item</h2><pre><code class="language-java">ItemStack result = BetterHorsesAPI.toItem(horse, player);

if (result == null) {
    return;
}

// toItem() does not remove the original horse.
</code></pre><p>A custom despawn implementation can expose the BetterHorses event before continuing:</p><pre><code class="language-java">ItemStack result = BetterHorsesAPI.toItem(horse, player);

if (result == null) {
    return;
}

if (BetterHorsesAPI.callDespawnEvent(horse, result)) {
    return;
}

// Give result to the player and remove the horse
// according to your custom implementation.
</code></pre><hr><h1>API Usage Notes</h1><h3>Prefer wrappers over direct PDC access</h3><p><code inline="">BetterHorse</code> and <code inline="">BetterHorseItem</code> should be used whenever they expose the information you need.</p><p>For example:</p><pre><code class="language-java">betterHorse.setSpeed(0.3);
</code></pre><p>is preferable to manually modifying <code inline="">BetterHorseKeys.SPEED</code>, because the wrapper keeps the Bukkit attribute and BetterHorses metadata synchronized.</p><p>Use <code inline="">BetterHorseKeys</code> primarily for integrations that require metadata not currently exposed through a wrapper.</p><h3>Handle Optional values</h3><p>Several wrapper methods intentionally return <code inline="">Optional</code>:</p><pre><code class="language-java">Optional&lt;String&gt; BetterHorse.getTrait()
Optional&lt;Integer&gt; BetterHorse.getGrowthStage()

Optional&lt;Double&gt; BetterHorseItem.getHealth()
Optional&lt;Double&gt; BetterHorseItem.getSpeed()
Optional&lt;Double&gt; BetterHorseItem.getJump()
Optional&lt;String&gt; BetterHorseItem.getMountType()
</code></pre><p>Do not assume these values are always present, particularly when interacting with legacy or externally modified items/entities.</p><h3>Handle nullable conversion results</h3><p>Both conversion methods may fail:</p><pre><code class="language-java">@Nullable AbstractHorse BetterHorsesAPI.toHorse(...)
@Nullable ItemStack BetterHorsesAPI.toItem(...)
</code></pre><p>Always check their return value before continuing.</p><h3>Conversion is non-destructive</h3><p>The API deliberately separates data conversion from inventory/entity removal.</p><pre><code class="language-java">BetterHorsesAPI.toHorse(item, player);
</code></pre><p>does not consume <code inline="">item</code>.</p><p>Likewise:</p><pre><code class="language-java">BetterHorsesAPI.toItem(horse, player);
</code></pre><p>does not remove <code inline="">horse</code>.</p><p>This allows external plugins to control exactly how their own inventory and entity handling works.</p><h3>Conversion and events are separate</h3><p>The conversion methods do not automatically call:</p><pre><code class="language-java">BetterHorseSpawnEvent
BetterHorseDespawnEvent
</code></pre><p>For custom mechanics that should participate in the BetterHorses event system, use:</p><pre><code class="language-java">BetterHorsesAPI.callSpawnEvent(...)
BetterHorsesAPI.callDespawnEvent(...)
</code></pre><p>as part of your implementation.</p><hr><h1>Imports</h1><p>Common API imports:</p><pre><code class="language-java">import me.luisgamedev.betterhorses.api.BetterHorsesAPI;
import me.luisgamedev.betterhorses.api.BetterHorse;
import me.luisgamedev.betterhorses.api.BetterHorseItem;
import me.luisgamedev.betterhorses.api.BetterHorseKeys;
import me.luisgamedev.betterhorses.api.HorseItemTextureData;
</code></pre><p>Events:</p><pre><code class="language-java">import me.luisgamedev.betterhorses.api.events.BetterHorseSpawnEvent;
import me.luisgamedev.betterhorses.api.events.BetterHorseDespawnEvent;
import me.luisgamedev.betterhorses.api.events.BetterHorseBreedEvent;
import me.luisgamedev.betterhorses.api.events.BetterHorseNeuterEvent;
import me.luisgamedev.betterhorses.api.events.BetterHorseAbilityUseEvent;
</code></pre><p>For events, register listeners using Bukkit's standard event system.</p><hr><h1>Compatibility</h1><p>The public API and the keys exposed through <code inline="">BetterHorseKeys</code> should be preferred over accessing BetterHorses internal implementation classes.</p><p>The centralized PDC keys are designed to remain stable for backwards compatibility with BetterHorses mounts and items created by previous plugin versions.</p><p>Using the public API wherever possible reduces the chance that internal BetterHorses changes will break your integration.</p></body></html><!--EndFragment-->
</body>
</html># BetterHorses Developer API

The BetterHorses API provides public developer-facing hooks for creating, inspecting, modifying, converting, and reacting to BetterHorses mounts without directly interacting with internal plugin implementation details.

The API is located under:

```java
me.luisgamedev.betterhorses.api
```

Events are located under:

```java
me.luisgamedev.betterhorses.api.events
```

## API Overview

| Reference                                                   | Description                                                                                         |
| ----------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| [`[BetterHorsesAPI](https://chatgpt.com/c/6a803ca4-33a4-83ed-a556-2245dc74fea7#betterhorsesapi)`](#betterhorsesapi)                       | Main API entry point for creating, converting, checking, and managing [BetterHorse](https://chatgpt.com/c/6a803ca4-33a4-83ed-a556-2245dc74fea7#betterhorse)s mounts and items |
| [`BetterHorse`](#betterhorse)                               | Wrapper for an in-world BetterHorses mount                                                          |
| [`[BetterHorseItem](https://chatgpt.com/c/6a803ca4-33a4-83ed-a556-2245dc74fea7#betterhorseitem)`](#betterhorseitem)                       | Wrapper for a BetterHorses horse item                                                               |
| [`[HorseItemTextureData](https://chatgpt.com/c/6a803ca4-33a4-83ed-a556-2245dc74fea7#horseitemtexturedata)`](#horseitemtexturedata)             | Container for CustomModelData, Item Model, CIT, and model references                                |
| [`[BetterHorseKeys](https://chatgpt.com/c/6a803ca4-33a4-83ed-a556-2245dc74fea7#betterhorsekeys)`](#betterhorsekeys)                       | Stable `NamespacedKey` constants used by BetterHorses                                               |
| [`[BetterHorseSpawnEvent](https://chatgpt.com/c/6a803ca4-33a4-83ed-a556-2245dc74fea7#betterhorsespawnevent)`](#betterhorsespawnevent)           | Fired when a BetterHorses mount spawns                                                              |
| [`[BetterHorseDespawnEvent](https://chatgpt.com/c/6a803ca4-33a4-83ed-a556-2245dc74fea7#betterhorsedespawnevent)`](#betterhorsedespawnevent)       | Fired before a mount is converted back into an item                                                 |
| [`[BetterHorseBreedEvent](https://chatgpt.com/c/6a803ca4-33a4-83ed-a556-2245dc74fea7#betterhorsebreedevent)`](#betterhorsebreedevent)           | Fired before calculated breeding results are applied                                                |
| [`[BetterHorseNeuterEvent](https://chatgpt.com/c/6a803ca4-33a4-83ed-a556-2245dc74fea7#betterhorseneuterevent)`](#betterhorseneuterevent)         | Fired before a horse item is neutered                                                               |
| [`[BetterHorseAbilityUseEvent](https://chatgpt.com/c/6a803ca4-33a4-83ed-a556-2245dc74fea7#betterhorseabilityuseevent)`](#betterhorseabilityuseevent) | Fired when a rider attempts to use a trait ability                                                  |

---

# BetterHorsesAPI

`BetterHorsesAPI` is the main utility entry point for interacting with BetterHorses.

```java
import me.luisgamedev.betterhorses.api.BetterHorsesAPI;
```

## Creating Horse Items

### `createHorseItem`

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

Creates a fully tagged BetterHorses item using the plugin's configured horse-item material and texture settings.

The generated item contains the metadata required to reconstruct the mount, including:

* Health and current health
* Speed
* Jump strength
* Gender
* Owner UUID, when an owner is supplied
* Display name
* Default horse color and style
* Growth stage
* Mount type
* Neutered state
* Trait
* Training data
* Texture/model data

`mountType` may be `null`, in which case `HORSE` is used.

The valid growth-stage range is `1–10`. Values outside this range are set to `10`.

If `traitOverride` is provided, BetterHorses attempts to use the specified trait if traits are enabled and that trait exists and is enabled. `"none"` prevents a trait override from being applied.

If `traitOverride` is `null`, BetterHorses may randomly assign one of the enabled traits according to its configured chance.

If `targetInventory` is supplied, the generated item is automatically added to it. If the inventory cannot accept the item and `dropIfFull` is `true`, the item is dropped at the owner's location.

The generated `ItemStack` is returned regardless of whether a target inventory was supplied.

> **Note:** If `dropIfFull` is enabled, an `owner` should be supplied because the owner's location is used for dropping the item.

---

### `createHorseItem` with custom texture data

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

Creates a horse item while allowing explicit texture/model references to be supplied.

This overload supports:

* Custom Model Data
* Item Model
* CIT string
* Model string

The configured `settings.texture.override-texture-data` setting determines how supplied/stored texture data interacts with the plugin configuration.

When override mode is disabled, explicitly supplied values are used where available and missing values fall back to the configured texture data.

When override mode is enabled, the configured texture data takes precedence.

The regular `createHorseItem(...)` overload automatically uses BetterHorses' configured texture data.

---

# Getting BetterHorse Wrappers

## Entity → BetterHorse

```java
Optional<BetterHorse> getBetterHorse(AbstractHorse horse)
```

Attempts to wrap an in-world `AbstractHorse` as a `BetterHorse`.

Example:

```java
Optional<BetterHorse> betterHorse = BetterHorsesAPI.getBetterHorse(horse);

betterHorse.ifPresent(bh -> {
    double health = bh.getMaxHealth();
    double speed = bh.getSpeed();
    double jump = bh.getJump();
});
```

Returns `Optional.empty()` if the entity is not recognized as a BetterHorses mount.

---

## ItemStack → BetterHorseItem

```java
Optional<BetterHorseItem> getBetterHorse(ItemStack item)
```

Attempts to wrap an `ItemStack` as a `BetterHorseItem`.

Example:

```java
Optional<BetterHorseItem> betterHorseItem = BetterHorsesAPI.getBetterHorse(item);

betterHorseItem.ifPresent(bh -> {
    Optional<Double> health = bh.getHealth();
    Optional<Double> speed = bh.getSpeed();
    Optional<Double> jump = bh.getJump();
});
```

Returns `Optional.empty()` if the supplied item is not recognized as a BetterHorses horse item.

---

# Item / Entity Conversion

## Horse Item → Entity

```java
@Nullable AbstractHorse toHorse(
    @Nonnull ItemStack item,
    @Nonnull Player player
)
```

Spawns an in-world BetterHorses mount using the metadata stored on the supplied horse item.

The mount is spawned at the supplied player's location and the player becomes its owner.

The method restores applicable stored data such as:

* Maximum and current health
* Speed
* Jump strength
* Base stats
* Gender
* Growth stage
* Mount type
* Trait
* Neutered state
* Ability cooldown
* Custom name
* Horse color and style
* Saddle
* Armor and serialized armor data
* Chest state and chest contents
* Training progress and training cooldowns
* Texture/model metadata
* Undead transformation metadata

Growth settings are also applied when growth is enabled for the mount type.

Returns `null` if the item cannot be converted, for example if required metadata is missing, the mount type is disabled, or the entity cannot be spawned.

> **Important:** `toHorse(...)` does **not** consume or remove the supplied `ItemStack`. If you are implementing your own item-to-horse mechanic, you are responsible for removing the source item when appropriate.

> **Events:** `toHorse(...)` does not automatically call `BetterHorseSpawnEvent`. Use `callSpawnEvent(...)` if your custom mechanic should expose the BetterHorses spawn event.

---

## Entity → Horse Item

```java
@Nullable ItemStack toItem(
    @Nonnull AbstractHorse horse,
    @Nullable Player ownerOverride
)
```

Creates a BetterHorses horse item representing an in-world mount.

The generated item preserves applicable mount data, including stats, current health, ownership, growth, traits, equipment, training data, texture data, chest data, and other BetterHorses metadata.

If `ownerOverride` is supplied, that player's UUID is stored as the owner of the resulting item. Otherwise, the existing Bukkit owner is used when available.

Returns `null` when the mount cannot be converted.

For example, conversion can fail when the mount type is unsupported or disabled. Chested mounts also cannot be converted when:

```yaml
settings.allow-chested-mount-despawn: false
```

> **Important:** `toItem(...)` does **not** remove the supplied entity. It only creates and returns its item representation. If you are implementing your own despawn mechanic, you are responsible for removing the entity after a successful conversion.

> **Events:** `toItem(...)` does not automatically call `BetterHorseDespawnEvent`. Use `callDespawnEvent(...)` if your custom mechanic should expose the BetterHorses despawn event.

---

# Item / Entity Checks

## `isBetterHorse`

```java
boolean isBetterHorse(Entity entity)
```

Checks whether an entity is recognized as a BetterHorses mount.

Example:

```java
if (BetterHorsesAPI.isBetterHorse(entity)) {
    // BetterHorses-managed mount
}
```

The method checks for BetterHorses persistent metadata and also supports older metadata layouts that may not contain the newer mount-type key.

---

## `isHorseItem`

```java
boolean isHorseItem(ItemStack item)
```

Checks whether an `ItemStack` contains BetterHorses horse metadata.

Example:

```java
if (BetterHorsesAPI.isHorseItem(item)) {
    // BetterHorses horse item
}
```

This is useful when only a lightweight check is required and a `BetterHorseItem` wrapper is not needed.

---

# Event Utility Methods

## `callSpawnEvent`

```java
void callSpawnEvent(
    AbstractHorse horse,
    ItemStack sourceItem,
    BetterHorseSpawnEvent.SpawnCause cause
)
```

Manually fires a `BetterHorseSpawnEvent`.

This is useful for custom spawn mechanics that should integrate with plugins listening for BetterHorses spawns.

Example:

```java
BetterHorsesAPI.callSpawnEvent(
    horse,
    sourceItem,
    BetterHorseSpawnEvent.SpawnCause.ITEM
);
```

Listeners may cancel the event.

---

## `callDespawnEvent`

```java
boolean callDespawnEvent(
    AbstractHorse horse,
    ItemStack resultItem
)
```

Manually fires a `BetterHorseDespawnEvent`.

Returns `true` when the event was cancelled.

Example:

```java
if (BetterHorsesAPI.callDespawnEvent(horse, resultItem)) {
    return;
}

// Continue custom despawn logic
```

---

# Texture API

BetterHorses exposes texture/model information through `HorseItemTextureData`.

## Get configured texture data

```java
HorseItemTextureData getConfiguredTextureData()
```

Returns the texture/model data currently configured in BetterHorses.

This includes:

* Custom Model Data
* Item Model
* CIT string
* Model string

Example:

```java
HorseItemTextureData textureData =
        BetterHorsesAPI.getConfiguredTextureData();
```

---

## Get texture data from an item

```java
HorseItemTextureData getTextureData(@Nonnull ItemStack item)
```

Reads BetterHorses texture/model information from an `ItemStack`.

Example:

```java
HorseItemTextureData texture =
        BetterHorsesAPI.getTextureData(item);

Integer customModelData = texture.getCustomModelData();
String itemModel = texture.getItemModel();
```

---

## Apply texture data to an item

```java
void applyTextureData(
    @Nonnull ItemStack item,
    @Nullable HorseItemTextureData textureData
)
```

Applies BetterHorses texture/model information to an existing item.

Example:

```java
HorseItemTextureData texture = new HorseItemTextureData(
    1001,
    "betterhorses:horse",
    null,
    null
);

BetterHorsesAPI.applyTextureData(item, texture);
```

Passing `null` removes the BetterHorses texture/model values handled by this method.

---

# Data Wrappers

# BetterHorse

`BetterHorse` wraps an in-world `AbstractHorse` and provides convenient access to BetterHorses data.

```java
BetterHorse betterHorse = new BetterHorse(horse);
```

When possible, prefer obtaining the wrapper through:

```java
BetterHorsesAPI.getBetterHorse(horse)
```

so that the entity is verified first.

## Get underlying entity

```java
AbstractHorse getHandle()
```

Returns the underlying Bukkit `AbstractHorse`.

---

## Maximum health

```java
double getMaxHealth()
void setMaxHealth(double value)
```

Reads or modifies the mount's maximum health.

`setMaxHealth(...)` updates both the Bukkit attribute and the corresponding BetterHorses persistent metadata.

---

## Movement speed

```java
double getSpeed()
void setSpeed(double value)
```

Reads or modifies the mount's movement speed.

`setSpeed(...)` updates both the Bukkit attribute and BetterHorses persistent metadata.

---

## Jump strength

```java
double getJump()
void setJump(double value)
```

Reads or modifies the mount's jump strength.

`setJump(...)` updates both the Bukkit attribute and BetterHorses persistent metadata.

---

## Trait

```java
Optional<String> getTrait()
void setTrait(String trait)
```

Returns the mount's trait key when one is present.

Setting the trait to `null` or a blank string removes the stored trait.

Non-empty trait keys are stored in lowercase.

Example:

```java
betterHorse.setTrait("hellmare");

betterHorse.getTrait().ifPresent(trait -> {
    // Use trait
});
```

---

## Growth stage

```java
Optional<Integer> getGrowthStage()
void setGrowthStage(int stage)
```

Reads or changes the stored growth stage.

> `setGrowthStage(...)` changes the BetterHorses metadata only. It does not automatically recalculate the entity's physical scale, age, or other growth-related properties.

---

## Texture data

```java
HorseItemTextureData getTextureData()
void setTextureData(HorseItemTextureData textureData)
```

Reads or changes the texture/model metadata stored on the mount.

Passing `null` to `setTextureData(...)` removes the stored texture values.

---

# BetterHorseItem

`BetterHorseItem` wraps an `ItemStack` containing BetterHorses metadata.

```java
BetterHorseItem horseItem = new BetterHorseItem(item);
```

When possible, prefer:

```java
BetterHorsesAPI.getBetterHorse(item)
```

so that the item is verified first.

## Get underlying ItemStack

```java
ItemStack getHandle()
```

Returns the wrapped Bukkit `ItemStack`.

---

## Health

```java
Optional<Double> getHealth()
```

Returns the stored maximum health value.

---

## Speed

```java
Optional<Double> getSpeed()
```

Returns the stored movement speed.

---

## Jump strength

```java
Optional<Double> getJump()
```

Returns the stored jump strength.

---

## Mount type

```java
Optional<String> getMountType()
```

Returns the stored mount-type identifier.

The value corresponds to the stored entity type.

---

## Texture data

```java
HorseItemTextureData getTextureData()
void setTextureData(HorseItemTextureData textureData)
```

Reads or modifies the item's BetterHorses texture/model data.

Example:

```java
BetterHorsesAPI.getBetterHorse(item).ifPresent(horseItem -> {
    HorseItemTextureData texture = horseItem.getTextureData();

    horseItem.setTextureData(
        new HorseItemTextureData(
            1001,
            "betterhorses:horse",
            null,
            null
        )
    );
});
```

---

# HorseItemTextureData

`HorseItemTextureData` represents texture/model references used by BetterHorses horse items and mounts.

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

## Available values

```java
@Nullable Integer getCustomModelData()
@Nullable String getItemModel()
@Nullable String getCitString()
@Nullable String getModelString()
```

All values may be `null` when not configured.

Empty or whitespace-only strings are normalized to `null`.

Custom Model Data values less than or equal to `0` are also normalized to `null`.

---

## Empty texture data

```java
static HorseItemTextureData empty()
```

Creates a texture-data object with no configured values.

Equivalent to:

```java
new HorseItemTextureData(
    null,
    null,
    null,
    null
);
```

---

## Check whether texture data is empty

```java
boolean isEmpty()
```

Returns `true` when none of the four supported texture/model values are configured.

Example:

```java
HorseItemTextureData texture =
        BetterHorsesAPI.getTextureData(item);

if (!texture.isEmpty()) {
    // Item contains BetterHorses texture/model data
}
```

---

# BetterHorseKeys

`BetterHorseKeys` contains the stable `NamespacedKey` constants BetterHorses uses to store metadata on entities and items.

These keys are intended to remain stable for backwards compatibility with mounts created by previous BetterHorses versions.

When possible, prefer `BetterHorse`, `BetterHorseItem`, and the utility methods in `BetterHorsesAPI` over manually manipulating PDC data.

Direct access is available when more advanced integrations require it.

## Core mount data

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

---

## Equipment data

```java
BetterHorseKeys.SADDLE
BetterHorseKeys.ARMOR
BetterHorseKeys.ARMOR_DATA
```

`ARMOR_DATA` can preserve serialized item data in addition to the armor material.

---

## Chested mount data

```java
BetterHorseKeys.CHESTED
BetterHorseKeys.CHEST_CONTENTS
```

Used by supported chested mounts to preserve their chest state and stored contents.

---

## Base stats

```java
BetterHorseKeys.BASE_HEALTH
BetterHorseKeys.BASE_SPEED
BetterHorseKeys.BASE_JUMP
```

These values store the mount's base stats independently from modifications such as training or temporary effects.

---

## Training data

```java
BetterHorseKeys.TRAINING_RIDING_UNITS
BetterHorseKeys.TRAINING_BRUSHING_UNITS
BetterHorseKeys.TRAINING_FEEDING_UNITS

BetterHorseKeys.TRAINING_BRUSH_COOLDOWN
BetterHorseKeys.TRAINING_FEED_COOLDOWN
```

These keys store BetterHorses training progress and training-related cooldowns.

---

## Texture/model data

```java
BetterHorseKeys.TEXTURE_CUSTOM_MODEL_DATA
BetterHorseKeys.TEXTURE_ITEM_MODEL
BetterHorseKeys.TEXTURE_CIT_STRING
BetterHorseKeys.TEXTURE_MODEL_STRING
```

Use `HorseItemTextureData` and the texture methods exposed by the API when possible instead of manipulating these keys manually.

---

## Undead trait data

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

These keys preserve information required by BetterHorses' undead transformation mechanics.

Plugins should generally avoid modifying these values unless they intentionally integrate with the undead transformation system.

---

# Events

BetterHorses exposes Bukkit events under:

```java
me.luisgamedev.betterhorses.api.events
```

They can be handled using normal Bukkit listeners.

Example:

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

# BetterHorseSpawnEvent

```java
BetterHorseSpawnEvent
```

**Cancellable**

Fired whenever BetterHorses handles the spawning of a BetterHorses mount, either from a horse item or through a natural spawn.

## Methods

```java
@NotNull AbstractHorse getHorse()
@NotNull SpawnCause getCause()
@Nullable ItemStack getSourceItem()
```

`getSourceItem()` may return `null`, such as when no source item exists for the spawn.

## Spawn causes

```java
BetterHorseSpawnEvent.SpawnCause.ITEM
BetterHorseSpawnEvent.SpawnCause.NATURAL
```

## Cancelling

```java
@EventHandler
public void onHorseSpawn(BetterHorseSpawnEvent event) {
    if (/* condition */) {
        event.setCancelled(true);
    }
}
```

Cancelling the event allows the corresponding BetterHorses spawn operation to be blocked.

---

# BetterHorseDespawnEvent

```java
BetterHorseDespawnEvent
```

**Cancellable**

Fired when a BetterHorses mount is about to be converted back into an item.

## Methods

```java
@NotNull AbstractHorse getHorse()
@Nullable ItemStack getResultItem()
```

`getResultItem()` represents the item that will be given to the player.

It may be `null` when the horse has not yet been converted into an item at the time the event is fired.

## Cancelling

```java
@EventHandler
public void onHorseDespawn(BetterHorseDespawnEvent event) {
    if (/* condition */) {
        event.setCancelled(true);
    }
}
```

Cancelling prevents the corresponding BetterHorses despawn/conversion operation from continuing.

---

# BetterHorseBreedEvent

```java
BetterHorseBreedEvent
```

**Cancellable**

Fired after BetterHorses calculates the resulting stats for a newly bred foal but before those values are applied.

This allows other plugins to inspect or modify the breeding result.

## Parent and child access

```java
@NotNull AbstractHorse getChild()
@NotNull AbstractHorse getFather()
@NotNull AbstractHorse getMother()
```

---

## Health

```java
double getHealth()
void setHealth(double health)
```

---

## Speed

```java
double getSpeed()
void setSpeed(double speed)
```

---

## Jump strength

```java
double getJump()
void setJump(double jump)
```

---

## Gender

```java
@NotNull String getGender()
void setGender(@NotNull String gender)
```

---

## Trait

```java
@Nullable String getTrait()
void setTrait(@Nullable String trait)
```

A `null` trait represents a foal without a trait.

---

## Example

```java
@EventHandler
public void onHorseBreed(BetterHorseBreedEvent event) {
    // Increase the calculated health by 10%
    event.setHealth(event.getHealth() * 1.10);

    // Remove the resulting trait
    event.setTrait(null);
}
```

Cancelling the event stops the corresponding BetterHorses breeding operation.

---

# BetterHorseNeuterEvent

```java
BetterHorseNeuterEvent
```

**Cancellable**

Fired when a BetterHorses item is about to be neutered through:

```text
/horse neuter
```

## Methods

```java
@NotNull Player getPlayer()

@NotNull ItemStack getHorseItem()
void setHorseItem(@NotNull ItemStack horseItem)
```

`getPlayer()` returns the player performing the operation.

`getHorseItem()` returns the item currently targeted by the command.

`setHorseItem(...)` allows a listener to replace the target item before the operation continues.

## Example

```java
@EventHandler
public void onHorseNeuter(BetterHorseNeuterEvent event) {
    Player player = event.getPlayer();
    ItemStack item = event.getHorseItem();

    if (/* condition */) {
        event.setCancelled(true);
    }
}
```

Cancelling the event prevents the neutering operation from being applied.

---

# BetterHorseAbilityUseEvent

```java
BetterHorseAbilityUseEvent
```

**Cancellable**

Fired when a rider attempts to activate a BetterHorses trait ability.

Examples include abilities associated with traits such as:

* Dash Boost
* Hellmare
* Ghost Horse

The event supports all BetterHorses `AbstractHorse` mount types.

## Player

```java
@NotNull Player getPlayer()
```

Returns the player attempting to activate the ability.

---

## Mount

```java
@NotNull AbstractHorse getMount()
```

Returns the mount attempting to use the ability.

This should generally be preferred over `getHorse()` because BetterHorses supports mount types other than regular horses.

---

## Horse compatibility accessor

```java
Horse getHorse()
```

Returns the mount as a Bukkit `Horse` when the current mount is actually a horse.

Returns `null` for other supported `AbstractHorse` types.

Example:

```java
Horse horse = event.getHorse();

if (horse != null) {
    // Regular horse-specific logic
}
```

---

## Trait key

```java
@NotNull String getTraitKey()
void setTraitKey(@NotNull String traitKey)
```

Returns or changes the trait key associated with the ability attempt.

Because the trait key is mutable, listeners may redirect the ability handling to another trait key when appropriate.

---

## Cancelling

```java
@EventHandler
public void onAbilityUse(BetterHorseAbilityUseEvent event) {
    if (/* condition */) {
        event.setCancelled(true);
    }
}
```

Cancelling prevents the ability from executing and keeps the previous cooldown state intact.

---

# Common Usage Examples

## Check and modify an in-world mount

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

## Read a BetterHorses item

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

## Modify a mount trait

```java
BetterHorsesAPI.getBetterHorse(horse).ifPresent(betterHorse -> {
    betterHorse.setTrait("hellmare");
});
```

Remove the trait with:

```java
BetterHorsesAPI.getBetterHorse(horse).ifPresent(betterHorse -> {
    betterHorse.setTrait(null);
});
```

---

## Apply custom texture data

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

## Convert an item into a mount

```java
AbstractHorse horse = BetterHorsesAPI.toHorse(item, player);

if (horse == null) {
    return;
}

// toHorse() does not consume the original item.
// Remove it here if your mechanic requires it.
```

If your custom mechanic should expose the BetterHorses spawn event:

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

## Convert a mount into an item

```java
ItemStack result = BetterHorsesAPI.toItem(horse, player);

if (result == null) {
    return;
}

// toItem() does not remove the original horse.
```

A custom despawn implementation can expose the BetterHorses event before continuing:

```java
ItemStack result = BetterHorsesAPI.toItem(horse, player);

if (result == null) {
    return;
}

if (BetterHorsesAPI.callDespawnEvent(horse, result)) {
    return;
}

// Give result to the player and remove the horse
// according to your custom implementation.
```

---

# API Usage Notes

### Prefer wrappers over direct PDC access

`BetterHorse` and `BetterHorseItem` should be used whenever they expose the information you need.

For example:

```java
betterHorse.setSpeed(0.3);
```

is preferable to manually modifying `BetterHorseKeys.SPEED`, because the wrapper keeps the Bukkit attribute and BetterHorses metadata synchronized.

Use `BetterHorseKeys` primarily for integrations that require metadata not currently exposed through a wrapper.

### Handle Optional values

Several wrapper methods intentionally return `Optional`:

```java
Optional<String> BetterHorse.getTrait()
Optional<Integer> BetterHorse.getGrowthStage()

Optional<Double> BetterHorseItem.getHealth()
Optional<Double> BetterHorseItem.getSpeed()
Optional<Double> BetterHorseItem.getJump()
Optional<String> BetterHorseItem.getMountType()
```

Do not assume these values are always present, particularly when interacting with legacy or externally modified items/entities.

### Handle nullable conversion results

Both conversion methods may fail:

```java
@Nullable AbstractHorse BetterHorsesAPI.toHorse(...)
@Nullable ItemStack BetterHorsesAPI.toItem(...)
```

Always check their return value before continuing.

### Conversion is non-destructive

The API deliberately separates data conversion from inventory/entity removal.

```java
BetterHorsesAPI.toHorse(item, player);
```

does not consume `item`.

Likewise:

```java
BetterHorsesAPI.toItem(horse, player);
```

does not remove `horse`.

This allows external plugins to control exactly how their own inventory and entity handling works.

### Conversion and events are separate

The conversion methods do not automatically call:

```java
BetterHorseSpawnEvent
BetterHorseDespawnEvent
```

For custom mechanics that should participate in the BetterHorses event system, use:

```java
BetterHorsesAPI.callSpawnEvent(...)
BetterHorsesAPI.callDespawnEvent(...)
```

as part of your implementation.

---

# Imports

Common API imports:

```java
import me.luisgamedev.betterhorses.api.BetterHorsesAPI;
import me.luisgamedev.betterhorses.api.BetterHorse;
import me.luisgamedev.betterhorses.api.BetterHorseItem;
import me.luisgamedev.betterhorses.api.BetterHorseKeys;
import me.luisgamedev.betterhorses.api.HorseItemTextureData;
```

Events:

```java
import me.luisgamedev.betterhorses.api.events.BetterHorseSpawnEvent;
import me.luisgamedev.betterhorses.api.events.BetterHorseDespawnEvent;
import me.luisgamedev.betterhorses.api.events.BetterHorseBreedEvent;
import me.luisgamedev.betterhorses.api.events.BetterHorseNeuterEvent;
import me.luisgamedev.betterhorses.api.events.BetterHorseAbilityUseEvent;
```

For events, register listeners using Bukkit's standard event system.

---

# Compatibility

The public API and the keys exposed through `BetterHorseKeys` should be preferred over accessing BetterHorses internal implementation classes.

The centralized PDC keys are designed to remain stable for backwards compatibility with BetterHorses mounts and items created by previous plugin versions.

Using the public API wherever possible reduces the chance that internal BetterHorses changes will break your integration.