# How BetterHorses Works

BetterHorses expands Minecraft’s mount system with breeding genetics, training, growth, traits, and horse item storage. Its largely event-driven design 

helps keep processing low when few players are actively using its features, while storing mount data directly on entities and items removes the need for

an external database. Customizability is central to the plugin: server owners can choose which features to enable and adjust their behavior through

configuration files, creating anything from a complete horse progression system to a minimal setup focused on a single feature.

---

## Event-Driven Gameplay

Most gameplay features respond to **Minecraft events**: actions that happen during normal play.

For example:

| Action | What BetterHorses Does |
|---|---|
| Horses breed | Calculates offspring stats, gender, and trait selection. |
| A player rides, brushes, or feeds a mount | Updates the relevant training progress. |
| A player mounts or dismounts | Applies mounting rules and the step height fix. |
| A mounted player attacks or takes damage | Applies enabled rider buffs. |

This allows the plugin to handle gameplay when the relevant action happens.

---

# Performance Approach

Optional feature handlers are activated according to the configuration. When a feature is disabled, its optional handlers are removed where applicable, including when using `/horse reload`.

Some systems also need scheduled updates:

- **Growth** checks loaded mounts once per second.
- **Trait particle indicators** update once per second when enabled.
- **Trampling**, when enabled, checks ridden mounts every tick for movement and nearby targets.
- **Temporary abilities** use scheduled tasks for their duration or cleanup.

The amount of work depends on loaded mounts, active riders, and enabled features. Disabling features you do not use, especially visual particle indicators and trampling, can reduce processing.

---

# Horse Data and Item Storage

BetterHorses stores information directly on mounts and horse items, including stats, ownership, gender, traits, and training progress.

When a player despawns a horse:

1. Its data is saved in a horse item.
2. The live mount is removed.
3. Spawning the item restores the mount and its saved data.

A stored horse is an inventory item rather than an active world entity. No external database setup is required.

The item's name and lore display information; the actual saved data is stored separately.

---

# Customizing Your Server

| Configuration | Controls |
|---|---|
| [config.yml](https://github.com/Luis-GameDev/Minecraft-Better-Horses-Plugin/wiki/config.yml) | Features, breeding values, training rates, growth, traits, mount types, combat settings, and item layout. |
| [language.yml](https://github.com/Luis-GameDev/Minecraft-Better-Horses-Plugin/wiki/language.yml) | Messages, names, lore, and text formatting. |
| [Permissions](https://github.com/Luis-GameDev/Minecraft-Better-Horses-Plugin/wiki/Permissions) | Which players can use commands and features. |

Features can be configured independently. For example, you can keep breeding and horse storage while disabling traits and combat bonuses.

The `world-filter` section also lets you restrict BetterHorses to selected worlds using a whitelist or blacklist.

For custom plugin integrations, see the [Developer API](https://github.com/Luis-GameDev/Minecraft-Better-Horses-Plugin/wiki/API).

---

# Applying Changes

Edit the relevant configuration file, save it, and use:

```text
/horse reload
```

This reloads configuration, language settings, and optional feature registrations.

Some changes take effect on the next relevant action. For example, step height changes apply when mounting, while breeding settings affect future offspring.

For setup instructions, see [Installation](https://github.com/Luis-GameDev/Minecraft-Better-Horses-Plugin/wiki/installation) and [Configuration](https://github.com/Luis-GameDev/Minecraft-Better-Horses-Plugin/wiki/configuration).