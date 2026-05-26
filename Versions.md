# Versions and Legacy Notes 🔄

## Important note

> ⚠️ **Current documentation targets APTweaks 12.x.**
> If you open a wiki revision, guide, or copied setup note from **2025 or earlier**, there is a
> good chance it still describes the older multi-module architecture.

## Version overview

| Version  | Minecraft | Loader support          | Distribution style         | Status  |
|----------|-----------|-------------------------|----------------------------|---------|
| **12.x** | 1.20.1    | Forge, Fabric, NeoForge | One unified mod per loader | Current |
| 11.x     | 1.20.1    | Forge only              | Separate APTweaks modules  | Legacy  |
| 10.x     | 1.19.2    | Forge only              | Separate modules           | EOL     |
| 9.x      | 1.18.2    | Forge only              | Separate modules           | EOL     |

## What 12.x changed

12.x is the big architecture reset.

Instead of separate downloads for core, spawn, gamerules, items, player, and bundle-style setups,
12.x brings everything together into one modern codebase.

That gives users:

- one main mod instead of a small stack of jars
- one shared config folder
- one command tree under `/aptweaks`
- easier testing and maintenance
- clearer compatibility handling

## What counts as legacy?

Treat the following as legacy guidance unless it is clearly marked otherwise:

- instructions that tell you to install multiple APTweaks modules
- references to the old bundle or mods optimization feature family
- old config locations such as `config/adaptiveperformancetweaks/`
- TOML-era assumptions copied from older Forge-only releases

## Migrating from 11.x to 12.x

1. Remove all old 11.x APTweaks jars from `mods/`.
2. Install 12.x via
   the [CurseForge](https://www.curseforge.com/minecraft/mc-mods/adaptive-performance-tweaks)
   or [Modrinth](https://modrinth.com/mod/adaptive-performance-tweaks) launcher.
   Manual install: download the 12.x jar for your loader and place it in `mods/`.
3. Start once so the new config files are generated.
4. Review the new config files manually instead of expecting a direct 1:1 migration.

New main location:

- `config/adaptive_performance_tweaks/`

Spawn preset locations:

- `config/adaptive_performance_tweaks/spawn_presets/`
- `data/<namespace>/aptweaks/spawn_presets/`

## Why update the wiki now?

Because the structure users see in the code, config files, commands, and changelog is already a
12.x structure.
Keeping old module-era wording in the current docs makes installation, support, and modpack setup
more confusing than the alpha label itself.
