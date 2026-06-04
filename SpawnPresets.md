# Spawn Presets

> Warning: This page covers the unified 12.x release.
> Spawn presets are still part of the current alpha workflow, so prefer small, testable changes over
> large rewrites.

Spawn presets are JSON files that let you tune mob behavior more precisely than `spawn.cfg` alone.
They are the main tool for modpack developers and server owners who want per-mod or per-entity
spawn control.

## Where presets are loaded from

APTweaks reads spawn presets from:

- `config/adaptive_performance_tweaks/spawn_presets/`
- `data/<namespace>/aptweaks/spawn_presets/`

Use the config folder for server-local presets.
Use datapack locations when you want the rules to ship with a world or pack.

## Precedence and override rules

Spawn presets do not override each other just because they come from a different location.
What matters first is the match and then the `priority` value.

- Higher `priority` wins over lower `priority`
- If two presets target the same entities and dimensions, set an explicit higher priority on the one
  you want to win
- Datapack presets are loaded before the config directory is scanned, so do not rely on source path
  alone to break ties

Practical rule:
If you want to override a shipped preset locally, copy the idea and give your local file a clearly
higher priority.

## Start from the shipped templates

The repository ships ready-made templates under:

- `data/adaptive_performance_tweaks/aptweaks/spawn_presets/templates/_template_mod.json`
-

`data/adaptive_performance_tweaks/aptweaks/spawn_presets/templates/_template_specific_entities.json`

- `data/adaptive_performance_tweaks/aptweaks/spawn_presets/templates/_template_deny.json`
-

`data/adaptive_performance_tweaks/aptweaks/spawn_presets/templates/_template_tracking_protect.json`
-
`data/adaptive_performance_tweaks/aptweaks/spawn_presets/templates/_template_tracking_entities.json`

Workflow:

1. Copy the template you need into `config/adaptive_performance_tweaks/spawn_presets/`
2. Rename it without the leading `_`
3. Remove `"template": true`
4. Adjust the values
5. Use vanilla `/reload` or restart the server

`/reload` reloads datapack presets and also reruns the config-directory scan, so files under
`config/adaptive_performance_tweaks/spawn_presets/` are picked up again as well.

## What the main fields mean

### `mod_id`

Sets the main namespace the preset is about.
It also lets shorter entity names expand automatically.

Example:
With `"mod_id": "alexsmobs"`, an entry like `"bone_serpent"` becomes
`"alexsmobs:bone_serpent"`.

### `priority`

Controls which matching preset wins when more than one applies.
Use a higher number for more specific or more important rules.

### `replace`

This field is currently parsed and kept in the data model, but the current 12.x matching behavior is
still driven by priority and match scope.
For now, treat `priority` as the real override mechanism.

### `dimensions`

Optional dimension filter object.

- `allow`: only apply in these dimensions
- `deny`: never apply in these dimensions
- `ignore`: skip the dimension entirely for this preset

### `entities.allow_list`

Explicitly lists the entities this preset should handle.
Useful when you only want to target a few specific mobs.

### `entities.deny_list`

Explicitly denies listed entities.
Useful when you want a preset to block one or more known problem entities.

### `load_factors`

Scales the configured limits by server load level.
Lower values mean stricter limits as the server gets busier.

Default-style example:

```json
"load_factors": {
  "very_low": 1.0,
  "low": 1.0,
  "normal": 0.9,
  "medium": 0.7,
  "high": 0.4,
  "very_high": 0.1
}
```

## Tracking and compatibility hints

Presets can also carry tracking rules for mods or entities that should be excluded from or protected
from APTweaks entity tracking.

To see which mods and entities were auto-detected, manually excluded, or still unknown, check the
Entity Tracking Report that APTweaks writes on every server start or `/reload`:

```text
adaptive_performance_tweaks/reports/entity_tracking_report.json
```

Use it to verify that your tracking presets loaded (`manual_namespaces`, `manual_entity_ids`) and
to find mods that still need a preset (`unknown_namespaces`).
See [Troubleshooting](Troubleshooting#entity-tracking-report-) for a full field guide.

For simple tracking-only presets, the shipped files under `mods/excluded/...` use a flat top-level
structure with `mode`, `category`, `reason`, and optional `entity_ids`.
Nested `tracking: { ... }` blocks are still supported by the loader, but the flat form is the
preferred style for new tracking-only presets.

Common `tracking.mode` values:

- `exclude_namespace`
- `exclude_entity`
- `protect_namespace`
- `protect_entity`

Categories are used for reporting and compatibility grouping, for example:

- `technical`
- `vehicle_structure`
- `world_effect`
- `managed_living`
- `storage_network`
- `manual_override`

## Example 1: limit one whole mod

Use this when one mod adds lots of mobs and you want one fallback policy for the whole namespace.

```json
{
  "mod_id": "your_mod_id",
  "priority": 100,
  "entities": {
    "per_player_max": 8,
    "per_world_max": 32,
    "per_server_max": 128,
    "per_chunk_max": 4
  },
  "load_factors": {
    "very_low": 1.0,
    "low": 1.0,
    "normal": 0.9,
    "medium": 0.7,
    "high": 0.4,
    "very_high": 0.1
  }
}
```

## Example 2: target two entities in one dimension

Use this when only a few entities need special handling.

```json
{
  "mod_id": "your_mod_id",
  "priority": 110,
  "dimensions": {
    "allow": ["minecraft:overworld"]
  },
  "entities": {
    "allow_list": ["your_mod_id:entity_one", "your_mod_id:entity_two"],
    "per_player_max": 4,
    "per_world_max": 16,
    "per_server_max": 64,
    "per_chunk_max": 2
  },
  "load_factors": {
    "very_low": 1.0,
    "low": 1.0,
    "normal": 0.9,
    "medium": 0.7,
    "high": 0.4,
    "very_high": 0.1
  }
}
```

## Example 3: exclude or protect a compatibility-sensitive mod

Use this when a mod adds managed NPCs, workers, or other entities that should not be treated like
ordinary mob pressure.

```json
{
  "mod_id": "your_sensitive_mod",
  "priority": 200,
  "mode": "protect_namespace",
  "category": "managed_living",
  "reason": "Server-managed living entities should stay protected from generic tracking cleanup."
}
```

## Example 4: local config preset file

If you want a server-local rule, place a file such as
`config/adaptive_performance_tweaks/spawn_presets/my_pack/protect_companions.json` with content
like this:

```json
{
  "mod_id": "your_sensitive_mod",
  "priority": 200,
  "mode": "protect_namespace",
  "category": "managed_living",
  "reason": "Server-managed NPCs should stay protected from generic tracking cleanup."
}
```

Bundled protection example:
APTweaks already ships `mods/excluded/managed_living/easy_npc.json`, which protects the
`easy_npc` namespace with `protect_namespace`.

## Example 5: protect or exclude only a few entities

Use this when only some entities of a mod are sensitive and the rest should still behave normally.

```json
{
  "mod_id": "your_sensitive_mod",
  "priority": 210,
  "mode": "protect_entity",
  "category": "managed_living",
  "entity_ids": ["your_sensitive_mod:entity_one", "your_sensitive_mod:entity_two"],
  "reason": "Specific managed entities should stay protected from generic tracking cleanup."
}
```

## Safe editing tips

- Change one preset at a time
- Keep priorities obvious, for example `100`, `150`, `200`
- Test with `/aptweaks stats` and `/aptweaks debug spawn true`
- Prefer a local config preset first before baking the rule into a datapack
- Use a restart when you changed a lot and want the cleanest result

## Sizing note

The fallback spawn defaults are tuned for about 4 players.
If your server is larger, raise per-player and per-world limits before assuming the preset system is
too strict.
