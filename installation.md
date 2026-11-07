# Installation

Follow these steps to install BetterHorses on your server.

---

## Requirements

Before installing, make sure your server meets these requirements:

- **Minecraft 1.20.4+** (use compatible versions for 1.17 - 1.20.3)
- **Java 21+** (or the newer Java version required by your server)
- **Paper, Spigot, or Folia**

Recommended:

- **Paper** for the Standard build. Visible horse growth and random size require the `SCALE` attribute, which is unavailable on Minecraft 1.20.4.

---
## Step 1 — Download the Plugin

Download the latest BetterHorses `.jar` file from:

- [Discord](https://discord.gg/4cDhXzhVjt)
- [SpigotMC](https://www.spigotmc.org/resources/better-horses.124223/)
- [Hangar](https://hangar.papermc.io/LuisTTV/BetterHorses)
- [CurseForge](https://www.curseforge.com/minecraft/bukkit-plugins/betterhorses)

Choose the **Standard build** for Paper/Spigot, or the separate **Folia build** for Folia. Install only the build matching your server software.

---

## Step 2 — Install the Plugin

Move the `.jar` file into your server’s `plugins` folder:

```text
/plugins/BetterHorses.jar
```

---
## Step 3 — Start the Server

Start or restart your server.

BetterHorses will generate:

```text
/plugins/BetterHorses/
```

including:

```text
config.yml
language.yml
```

---

## Step 4 — Configure the Plugin

Edit the generated config files to your liking.

Main files:

- **config.yml** → Gameplay settings
- **language.yml** → Messages, lore, formatting

See the Configuration pages for details.

---
## Step 5 — Reload or Restart

After editing:

Safest:

```text
restart server
```

Or use:

```text
/horse reload
```

---

## Optional Dependencies

Optional but supported:

- **PlaceholderAPI** → Use placeholders in messages/lore/postprocessing-shaders
- **LuckPerms** → Manage permissions easily

---

## Verify Installation

Use:

```text
/horse
```

If the plugin responds, BetterHorses is installed successfully.
