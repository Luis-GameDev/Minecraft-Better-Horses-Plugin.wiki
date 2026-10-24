# Mount Types

BetterHorses supports normal horses and several additional mount types. Enabled types can use features such as horse item storage, traits, and training where applicable.

Normal horses are **always supported**.

---

## Supported Mount Types

| Mount | Config Key | Enabled by Default |
|---|---|---|
| Skeleton Horse | `skeleton-horses` | Yes |
| Zombie Horse | `zombie-horses` | Yes |
| Camel | `camels` | No |
| Llama | `llamas` | No |
| Mule | `mules` | Yes |
| Donkey | `donkeys` | Yes |

Camel husks, where available, use the camel settings.

---

# Enabling Mount Types

Edit the relevant entry under `settings.mount-types` in `config.yml`.

For example, to enable camels and llamas:

```yaml
settings:
  mount-types:
    camels: true
    llamas: true
```

Set an entry to `false` to disable BetterHorses support for that type. Save the file and use `/horse reload`.

Enabling support does not make normally unbreedable mount types breedable.

See [Mount Configuration](https://github.com/Luis-GameDev/Minecraft-Better-Horses-Plugin/wiki/config.yml#mount-types).

---

# Feature Settings

Some features have additional settings for individual mount types:

- **Growth:** `horse-growth-settings.mount-types`
- **Trampling:** `trample.mount-types`
- **Block speed effects:** Each entry's `mount-type`
- **Genetics:** Mount-specific entries under `mutation-factor` and `max-stats`

The mount's general support must be enabled alongside the relevant feature.

Skeleton horse mounting also has its own [configuration option](https://github.com/Luis-GameDev/Minecraft-Better-Horses-Plugin/wiki/config.yml#skeleton-horse-mounting).

---

# Mounts Carrying Chests

By default, chest-carrying mounts cannot be converted into horse items.

To allow this:

```yaml
settings:
  allow-chested-mount-despawn: true
```

The chest and its contents are stored in the horse item and restored when the mount is spawned again.

See [Chested Mount Despawn](https://github.com/Luis-GameDev/Minecraft-Better-Horses-Plugin/wiki/config.yml#chested-mount-despawn).