# Entity Tracking Report 📄

The Entity Tracking Report is a JSON diagnostic file APTweaks writes on every server start and every
`/reload`. It shows exactly which mods and entities APTweaks is tracking, which ones it has
automatically excluded, which ones are excluded by manual spawn presets, and which ones it has not
seen a rule for yet.

In heavy modpacks the file can easily list dozens of mods and hundreds of entity types. This page
walks through each section so you know what to look for.

## Location

```text
<game_dir>/adaptive_performance_tweaks/reports/entity_tracking_report.json
```

Examples:

- **Server:** `<server_root>/adaptive_performance_tweaks/reports/entity_tracking_report.json`
- **Single-player / CurseForge:**
  `G:\CurseForge\Minecraft\Instances\<Pack Name>\adaptive_performance_tweaks\reports\entity_tracking_report.json`

The file is written in the background a few seconds after the server finishes loading, so it may not
appear instantly.

## Enable / disable

Controlled by `writeEntityTrackingReport` in `config/adaptive_performance_tweaks/core.cfg`. Default:
`true`. Set it to `false` if you do not want the file to be written at all.

## Full structure overview

```json
{
  "manual_namespaces": {...},
  "manual_entity_ids": {...},
  "auto_excluded_namespaces": [...],
  "auto_excluded_entity_ids": [...],
  "mixed_namespaces": [...],
  "unknown_namespaces": [...],
  "namespace_profiles": {...}
}
```

---

## Section: `manual_namespaces`

Namespaces (mod IDs) that are explicitly configured by a loaded spawn preset using a tracking mode
(`exclude_namespace` or `protect_namespace`).

Each entry shows three sub-fields:

| Field      | Meaning                                                                                       |
|------------|-----------------------------------------------------------------------------------------------|
| `mode`     | `exclude_namespace` or `protect_namespace`                                                    |
| `category` | Why the rule exists: `technical`, `managed_living`, `vehicle_structure`, `manual_override`, … |
| `reason`   | Free-text explanation from the preset author                                                  |

Example:

```json
"manual_namespaces": {
  "easy_npc": {
    "mode": "protect_namespace",
    "category": "managed_living",
    "reason": "EasyNPC entities are server-managed and must not be cleaned up."
  },
  "framedblocks": {
    "mode": "exclude_namespace",
    "category": "technical",
    "reason": "Framed Blocks uses living entity types for structure blocks only."
  }
}
```

**What to check here:**
Your own spawn presets should appear here after a `/reload` or restart. If a namespace you
configured is missing, the preset file did not load. Check the file path, JSON syntax, and that
`"template": true` has been removed.

---

## Section: `manual_entity_ids`

Individual entity IDs explicitly configured by a loaded spawn preset using `exclude_entity` or
`protect_entity`.

Same three sub-fields as `manual_namespaces`.

Example:

```json
"manual_entity_ids": {
  "alexsmobs:fly": {
    "mode": "exclude_entity",
    "category": "world_effect",
    "reason": "Fly entities are ambient effects, not tracked mobs."
  }
}
```

**What to check here:**
Use this section when you only want to exclude or protect a few specific entity types from a mod
instead of the whole namespace.

---

## Section: `auto_excluded_namespaces`

Namespaces that APTweaks automatically identified as non-mob during startup by analyzing the entity
registry. A namespace is auto-excluded when all (or almost all) of its registered entity types fall
into miscellaneous categories: projectiles, particles, vehicles, technical blocks registered as
entities, etc.

Example:

```json
"auto_excluded_namespaces": [
  "botania",
  "create",
  "mekanism",
  "pneumaticcraft"
]
```

**What to check here:**
If a mod that adds real mobs ended up here, APTweaks classified all of its entity types as misc. Fix
this with a `protect_namespace` preset:

```json
{
  "mod_id": "the_affected_mod",
  "priority": 200,
  "mode": "protect_namespace",
  "category": "manual_override",
  "reason": "This mod adds living mobs that should be tracked."
}
```

---

## Section: `auto_excluded_entity_ids`

Individual entity IDs that APTweaks automatically classified as non-mob, for example a specific
projectile or particle from an otherwise mixed mod.

Example:

```json
"auto_excluded_entity_ids": [
  "minecraft:area_effect_cloud",
  "minecraft:item_frame",
  "alexsmobs:fly",
  "ars_nouveau:drygmy_entity"
]
```

**What to check here:**
If a specific living mob is incorrectly listed here, protect it with a `protect_entity` preset.

---

## Section: `mixed_namespaces`

Namespaces where some entity types are tracked as mobs and others have been excluded (either
automatically or manually). This is the normal state for large mods that include both living
creatures and technical/effect entities.

Example:

```json
"mixed_namespaces": [
  "alexsmobs",
  "ars_nouveau",
  "irons_spellbooks"
]
```

**What to check here:**
Mixed namespaces are usually fine. If the split looks wrong (e.g. a hostile mob is in
`auto_excluded_entity_ids` while ambient particles of the same mod are tracked), use the
`namespace_profiles` section to see the full per-entity breakdown.

---

## Section: `unknown_namespaces`

Namespaces APTweaks has seen entity registrations for but that have no manual preset and were not
fully auto-excluded. Entities from these mods still work and are limited by the global fallback
values in `spawn.cfg`, but no targeted rule applies.

In large modpacks this list can be long. That is normal. APTweaks ships with presets for many common
mods, and anything not in the shipped set will appear here until you (or a future update) adds a
preset.

Example:

```json
"unknown_namespaces": [
  "dungeons_arise",
  "farmersdelight",
  "naturalist",
  "quark"
]
```

**What to check here:**
This is the most actionable section for modpack developers and server owners. Mods in this list that
add many mobs (dungeon mods, creature mods) are good candidates for a custom spawn preset.
See [Spawn Presets](SpawnPresets) for templates and examples.

Priority order for new presets: start with the mods in `unknown_namespaces` that show the highest
entity counts in `namespace_profiles`.

---

## Section: `namespace_profiles`

The most detailed section. One entry per registered namespace, showing how APTweaks classified all
of its entity types.

| Field                   | Meaning                                                               |
|-------------------------|-----------------------------------------------------------------------|
| `total_entity_types`    | Total number of entity types registered by this mod                   |
| `non_misc_entity_types` | How many of those are classified as real mobs (not misc)              |
| `misc_entity_ids`       | List of individual entity IDs that were classified as misc            |
| `all_types_misc`        | `true` if every entity type is misc → namespace will be auto-excluded |
| `mixed_types`           | `true` if the mod has both mob and misc entity types                  |

Example:

```json
"namespace_profiles": {
  "alexsmobs": {
    "total_entity_types": 15,
    "non_misc_entity_types": 14,
    "misc_entity_ids": [
      "alexsmobs:fly"
    ],
    "all_types_misc": false,
    "mixed_types": true
  },
  "create": {
    "total_entity_types": 9,
    "non_misc_entity_types": 0,
    "misc_entity_ids": [
      "create:contraption",
      "create:stationary_contraption",
      "create:super_glue",
      "create:gantry_contraption",
      "create:elevator_contraption"
    ],
    "all_types_misc": true,
    "mixed_types": false
  }
}
```

**What to check here:**
Use this section when the other sections do not explain why a specific entity is or is not being
limited.
`misc_entity_ids` shows exactly which individual types were flagged as non-mob by the auto
detection.

---

## Common scenarios

### An entity from a mod is not being limited

1. Find the mod's namespace in `unknown_namespaces`: no preset covers it yet. Add a spawn preset
   with per-world and per-player limits.
2. Find the entity in `auto_excluded_entity_ids`: APTweaks classified it as non-mob. Add a
   `protect_entity` preset to force tracking.
3. Find the whole namespace in `auto_excluded_namespaces`: all types were flagged as misc. Add a
   `protect_namespace` preset.

### A preset I added is not showing up

1. Check `manual_namespaces` or `manual_entity_ids`: is the entry missing?
2. Confirm the file is in the correct folder:
   `config/adaptive_performance_tweaks/spawn_presets/`
3. Check for JSON syntax errors in the preset file.
4. Make sure `"template": true` has been removed from the file.
5. Run `/reload` or restart the server and check the report again.

### A technical entity (vehicle, display block, etc.) is being tracked as a mob

1. Find the entity in `namespace_profiles` → `non_misc_entity_types`.
2. Add an `exclude_entity` preset for the specific entity ID to mark it as non-mob.

### The unknown_namespaces list is very long

That is expected in large modpacks. The global fallback limits in `spawn.cfg` still apply to all of
them. Work through the list starting with mods that show the highest `total_entity_types` counts in
`namespace_profiles`. Those mods have the most potential spawn pressure.
