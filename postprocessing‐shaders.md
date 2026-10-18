# Postprocessing Shaders

The Postprocessing Shaders feature applies visual effects to a player's screen based on configurable player and mount conditions. You can create effects for riding a horse, specific traits, different worlds, weather, permissions, and more.

Multiple effects can be active at the same time, and conditions can be nested in any order.

> Note: This page describes BetterHorses 7.0. The feature requires Minecraft **26.3** and server software exposing the supported **Paper/Folia post-effects API**. It is disabled by default and remains inactive on unsupported versions or server software. Support does not automatically extend to later Minecraft versions.

---

## How It Works

BetterHorses evaluates the conditions in your configuration and enables every matching shader for the affected player.

For example, a rider can receive one effect for being mounted, another for riding a male horse, and another for the horse's Frosthooves trait. All three effects remain active together while their conditions match.

When conditions stop matching, the corresponding effects are removed. BetterHorses preserves unrelated effects already active through other plugins.

The plugin's world filter and enabled mount types still apply.

---

# Configuration

The feature is configured under `postprocessing-shaders` in `config.yml`.

## Quick Start

This example applies Minecraft's built-in blur effect while riding any supported, enabled mount:

```yaml
postprocessing-shaders: {
  enabled: true
  default-namespace: minecraft
  rules: {
    Mounted: {
      default: "blur"
    }
  }
}
```

Apply your changes with:

```text
/horse reload
```

| Setting | Description |
| --- | --- |
| `enabled` | Master toggle for the feature. Defaults to `false`. |
| `default-namespace` | Namespace used when a shader key does not include one. Defaults to `minecraft`. |
| `rules` | The nested conditions and shader keys to evaluate. Use `{}` for no rules. |

## Configuration Syntax

The examples on this page use YAML flow mappings: nested sections are enclosed in braces.

- Give each nested section its own `{ ... }`.
- Separate entries with commas.
- Put a space after each key's colon.
- Quote shader keys, placeholder expressions, and selector keys containing dots.
- Use `["first", "second"]` to apply several shaders from one rule.

When a condition needs both an effect and additional conditions, place its effect under `default`:

```yaml
rules: {
  Mounted: {
    default: ["betterhorses:mounted", "betterhorses:colour_tint"],
    Gender: {
      Male: "betterhorses:male_view"
    }
  }
}
```

The examples beginning with `rules:` replace only the `rules` section inside `postprocessing-shaders`.

---

# Shader Keys and Resource Packs

A shader key identifies a client postprocessing resource. It is written as `namespace:name`.

| Key | Meaning |
| --- | --- |
| `minecraft:blur` | Minecraft's built-in blur effect. |
| `blur` | Uses `default-namespace`; with `minecraft`, this becomes `minecraft:blur`. |
| `betterhorses:mounted` | A custom effect supplied by your resource pack. |

For example, `betterhorses:mounted` refers to:

```text
assets/betterhorses/post_effect/mounted.json
```

Include that file and all resources it references in the pack your players receive. Use lowercase resource keys and omit the `.json` extension in your configuration.

BetterHorses selects the effects to enable. It does not create, distribute, or verify custom shader resources. Names such as `mounted`, `fireshader`, and `testshader` in the examples are custom resources you must provide.

---

# Rules and Conditions

## Combining Rules

Every condition along a path must match. Separate branches are evaluated independently, and **all matching shaders are enabled together**.

`default` adds an effect whenever its surrounding conditions match. It is **additive**, so a more specific matching rule does not replace it. Under `Traited`, `default` additionally requires the mount to have a trait.

Repeated references to the same shader key enable it only once. BetterHorses adds its effects in alphabetical order by full resource key, making their order consistent when you rearrange your configuration. Effects can influence each other visually, so test the combinations used by your resource pack.

## Nesting Order

You can arrange conditions in whichever order is easiest to read. These two examples apply the same effect when riding a skeleton horse with Frosthooves:

```yaml
rules: {
  Mounted: {
    Mounttype: {
      Skeleton_Horse: {
        Traited: { Frosthooves: "betterhorses:coldmount" }
      }
    }
  }
}
```

```yaml
rules: {
  Traited: {
    Frosthooves: {
      Mounted: {
        Mounttype: { Skeleton_Horse: "betterhorses:coldmount" }
      }
    }
  }
}
```

Moving a condition preserves the result when the same conditions still surround the same shader. Moving a shader outside a condition changes when it applies.

## Available Conditions

Player states can lead directly to a shader or further conditions. Condition groups such as `Gender` and `World` require a value beneath them.

| Condition | Values / Description |
| --- | --- |
| `Mounted` | Riding a supported mount type enabled in BetterHorses. |
| `Unmounted` | Not riding a supported, enabled BetterHorses mount. |
| `Sneaking` | The player is sneaking. |
| `Sprinting` | The player is sprinting. |
| `Swimming` | The player is swimming. |
| `Gliding` | The player is gliding. |
| `Flying` | The player is flying. |
| `OnFire` | The player is burning. |
| `Frozen` | The player is fully frozen. |
| `Gender` | `Male` or `Female`, using the ridden mount's BetterHorses data. |
| `Mounttype` | `Horse`, `Skeleton_Horse`, `Zombie_Horse`, `Camel`, `Llama`, `Mule`, or `Donkey`. |
| `Traited` | A trait name, such as `Hellmare` or `Frosthooves`. Use `default` for any trait. |
| `Owner` | `Self`, `Other`, or `None`, using the mount's stored BetterHorses owner. |
| `Growth` | `Baby` or `Adult`. With custom growth, stages 1–9 count as `Baby` and stage 10 as `Adult`. Otherwise, vanilla age applies. |
| `Neutered` | `Yes` or `No`, using the mount's BetterHorses data. |
| `World` | The player's world name or UUID. |
| `Biome` | The player's biome, for example `SNOWY_PLAINS`. |
| `Weather` | `Dry`, `Rain`, or `Thunder`. These are separate world weather states; `Rain` excludes thunderstorms. |
| `Environment` | `NORMAL`, `NETHER`, `THE_END`, or `CUSTOM`. |
| `GameMode` | `SURVIVAL`, `CREATIVE`, `ADVENTURE`, or `SPECTATOR`. |
| `Permission` | A permission node the player must have. |
| `Placeholder` | A PlaceholderAPI expression, optionally checked against a specific result. |

Mount conditions require the player to be riding a supported, enabled mount, even without an explicit `Mounted` section. Movement, fire, and freezing conditions describe the **player**, rather than the horse. `Unmounted` also matches players riding unsupported vehicles.

For `Growth`, a horse may already be rideable at the configured growth threshold while still matching `Baby`, until it reaches stage 10. Vanilla age also applies when custom growth is disabled for that mount type or no custom growth stage exists.

Built-in condition names and trait/enum values ignore case, spaces, hyphens, and underscores. World names ignore case; permission nodes and placeholder expressions should be written exactly as provided by their integration.

Invalid shader keys and unsupported conditions are skipped with a configuration warning; other valid branches continue to work. Rules support up to 32 nesting levels and 4,096 shader entries.

---

# Complete Example

This example combines mounting, gender, mount type, traits, and placeholders. All shader names use the `betterhorses` namespace and require matching resources in your pack.

```yaml
postprocessing-shaders: {
  enabled: true,
  default-namespace: betterhorses,
  rules: {
    Mounted: {
      default: "mounted",
      Gender: {
        Male: "maleshader",
        Female: "femaleshader"
      },
      Mounttype: {
        Skeleton_Horse: {
          Traited: {
            default: "shadertraited",
            Hellmare: "fireshader",
            Frosthooves: {
              default: "testshader",
              Placeholder: {
                "%isCold%": "coldonfrosthoovesshader"
              }
            }
          }
        }
      },
      Placeholder: {
        "%inCombat%": "mountedandincombatshader"
      }
    }
  }
}
```

A player riding a male skeleton horse with Frosthooves receives:

- `betterhorses:mounted`
- `betterhorses:maleshader`
- `betterhorses:shadertraited`
- `betterhorses:testshader`

If `%isCold%` is true, `betterhorses:coldonfrosthoovesshader` is added. If `%inCombat%` is also true, `betterhorses:mountedandincombatshader` is added as well.

The `Traited.default` effect in this example applies only to traited skeleton horses because it is nested inside `Mounttype.Skeleton_Horse`.

---

# PlaceholderAPI

Placeholder conditions require PlaceholderAPI and the expansion or plugin that provides each expression. **`%isCold%` and `%inCombat%` are illustrative examples, not placeholders supplied by BetterHorses.**

A shader placed directly beneath a placeholder matches when its result is `true`, `yes`, `on`, or `1`, ignoring case and surrounding whitespace. A nested `default` uses the same check.

To match another result, add that result as a quoted key:

```yaml
rules: {
  Placeholder: {
    "%isCold%": "betterhorses:cold_view",
    "%player_health%": {
      "5": "betterhorses:health_five_view"
    },
    "%some_state%": {
      default: "betterhorses:state_active",
      "warning": {
        Mounted: "betterhorses:mounted_warning"
      }
    }
  }
}
```

Explicit results compare the complete returned text, ignoring case and surrounding whitespace. `"5"` matches exactly `5`; it does not mean “5 or less.” Numeric comparisons and expressions are not evaluated. Use an expansion returning a boolean for thresholds or more complex checks.

If PlaceholderAPI is missing or an expression cannot be resolved, that branch does not match. Other matching rules continue to work.

---

# Event-Based Updates

Rules refresh in response to supported events, including mounting, dismounting, player state and location changes, weather changes, respawning, configuration reloads, and BetterHorses mount data changes.

There is no repeating condition polling interval. An old `update-interval-ticks` setting is ignored. Timed states such as fire expiry may use a one-time scheduled check.

## Integration Refreshes

PlaceholderAPI and permission plugins do not provide a universal event for every value change. If another plugin silently changes a value used by a rule, it should request a refresh after that change:

```java
BetterHorsesAPI.refreshShaders(player);
```

For example, a combat integration should call this when a player enters or leaves combat. The method can be called from any thread; BetterHorses schedules the update on the player's owning thread and combines repeated requests.

Integrations changing a mount's BetterHorses persistent data directly can refresh its riders with:

```java
BetterHorsesAPI.refreshMountShaders(mount);
```

Call this method on the mount's owning thread: the main server thread on standard Paper, or its entity/region thread on Folia. BetterHorses already requests refreshes for its own mount data changes.

---

# Frequently Asked Questions

## Why is no shader visible?

Check that the feature is enabled, the server runs Minecraft 26.3 with the supported API, the player's world is allowed, and the required mount type is enabled. Test the Quick Start example with `minecraft:blur` first. For custom effects, verify that the player has the correct resource pack and that its resource keys match your rules.

## Why does the console report `expected ',' or '}'`?

A flow mapping is missing a comma or braces around a nested section. Replace the complete malformed section with a valid example above, then use `/horse reload`. Do not place unbraced block-style children inside an open `{ ... }` mapping. The config updater leaves malformed YAML unchanged so it can be repaired.

Valid existing block-style YAML remains supported. Commented rule sections may retain block formatting during config updates to preserve their comments.

## Why does a placeholder effect update only after I move?

The provider changed its value without requesting a shader refresh. Add the integration call described above so the effect updates when that value changes.

## How do I disable the effects?

Set `postprocessing-shaders.enabled` to `false` and run `/horse reload`. BetterHorses removes the effects it added. On Folia, do this before a live plugin unload so cleanup can run on each player's owning region.

---

Related pages: [Configuration](https://github.com/Luis-GameDev/Minecraft-Better-Horses-Plugin/wiki/configuration) · [config.yml](https://github.com/Luis-GameDev/Minecraft-Better-Horses-Plugin/wiki/config.yml) · [Developer API](https://github.com/Luis-GameDev/Minecraft-Better-Horses-Plugin/wiki/API)