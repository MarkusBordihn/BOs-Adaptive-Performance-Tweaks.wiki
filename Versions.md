# Version History & Architecture Decisions

## Version Overview

| Version  | Minecraft | Mod Loader     | Distribution          | Status |
|----------|-----------|----------------|-----------------------|--------|
| **12.x** | 1.20.1    | Forge + Fabric | Single JAR per loader | Alpha  |
| 11.x     | 1.20.1    | Forge only     | 6 separate modules    | Legacy |
| 10.x     | 1.19.2    | Forge only     | Separate modules      | EOL    |
| 9.x      | 1.18.2    | Forge only     | Separate modules      | EOL    |

---

## 12.x — Unified Mod (current)

### What changed

- **Single mod** — all features (spawn, game rules, items, XP orbs, view/sim distance, player
  protection, monitoring) are packaged in one file
- **Forge and Fabric support** — one codebase, two loader targets via the Common/Forge/Fabric
  multi-project Gradle setup
- **Pre-creation spawn check** — the core spawn optimization now intercepts before a Minecraft
  entity ID is allocated (see below)
- **Automated game tests** — 38 tests run on every build via `gradlew :Fabric:runGametest`

### Why consolidate into one mod?

**Community request.** The most common support question was "which modules do I need?". With six
separate modules (core, spawn, gamerules, items, player, bundle) users frequently installed partial
sets or left outdated versions of individual modules installed alongside a newer bundle.

**Simpler maintenance.** A single version number, single changelog, and single issue tracker.
Cross-module feature interactions (e.g. spawn limits consulting server load from the core module)
are now plain method calls instead of event buses across module boundaries.

**Better automated testing.** Game tests require a running Minecraft server. With separate modules,
each test environment had to load all modules anyway. Consolidation made the test harness
straightforward and reliable.

---

## Pre-creation spawn check — technical explanation

### 11.x behavior

The 11.x spawn module listened to `EntityJoinLevelEvent` / `FinalizeSpawnEvent`. By the time these
events fire, Minecraft has already:

1. Allocated an entity ID
2. Created the entity object in memory
3. Added the entity to the level's entity tracker
4. (For `EntityJoinLevelEvent`) registered the entity with chunk sections

Cancelling the event at this point removes the entity, but the work of creating it has already been
done.

### 12.x behavior

The 12.x mixin intercepts `NaturalSpawner` at the point where it selects a mob type for a spawn
attempt — **before** `EntityType.create()` is called. If the spawn is denied, no entity object is
constructed and no ID is allocated. The cost of a denied spawn is one `int` counter increment and a
few map lookups.

For servers under load where the majority of natural spawn attempts are denied (e.g. 60–70%
denial rate at `MEDIUM` load), this eliminates the dominant per-spawn cost.

---

## Migrating from 11.x to 12.x

1. **Remove all 11.x modules** from your `mods/` folder:
    - `adaptive-performance-tweaks-core-*.jar`
    - `adaptive-performance-tweaks-spawn-*.jar`
    - `adaptive-performance-tweaks-gamerules-*.jar`
    - `adaptive-performance-tweaks-items-*.jar`
    - `adaptive-performance-tweaks-player-*.jar`
    - `adaptive-performance-tweaks-bundle-*.jar`
2. **Delete old config files** (optional but recommended to avoid stale values):
   `config/adaptiveperformancetweaks/` (11.x path)
3. **Add the 12.x JAR** for your loader (`-forge.jar` or `-fabric.jar`)
4. Start the server — new config files are generated in
   `config/adaptive_performance_tweaks/`

Configuration format has changed from TOML (11.x via Forge config) to `.cfg` (simple key=value)
and JSON spawn presets. There is no automatic migration of 11.x config values.
