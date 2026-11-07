# Compatibility

BetterHorses works alongside most plugins without special configuration. Conflicts are mainly possible when another plugin heavily changes the same horse mechanics or data.

---

## Server Software and Versions

BetterHorses 7.1 supports **Minecraft Java Edition 1.20.4+**.

| Server Software | Required Build |
|---|---|
| **Spigot** | Standard version |
| **Paper** | Standard version |
| **Folia** | Folia version |

Use **Java 21**, or a newer Java version if required by your server.

Some optional features depend on the server API:

- Visible growth and random size require the `SCALE` attribute, which is unavailable on Minecraft 1.20.4.
- Postprocessing shaders require Minecraft 26.3 and the supported Paper/Folia API.

Adventure and MiniMessage are bundled. **RGB colors also work on Spigot** without an additional Adventure plugin.

---

## Other Plugins

Most plugins are compatible with BetterHorses.

Potential conflicts mainly involve plugins that:

- Override horse breeding, growth, attributes, or ownership.
- Replace horse inventories or introduce another horse-storage system.
- Rewrite horse items or remove their saved custom data.
- Automatically remove horses or stored horse items.

Overlapping features may need to be disabled in one of the plugins.

---

## Protection Plugins

BetterHorses respects protection through standard cancellable server events.

**Any protection plugin that cancels the relevant horse action through these events is supported.** No dedicated integration with a specific protection plugin is required.

If a protection rule blocks an interaction, mounting, breeding, or spawning action, BetterHorses respects that cancellation. The protection plugin determines which actions its rules cover.

A horse action being blocked inside a protected area is expected protection behavior.