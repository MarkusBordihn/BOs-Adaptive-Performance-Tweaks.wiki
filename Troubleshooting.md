# Troubleshooting 🔍

> ⚠️ **Make sure you are troubleshooting the current 12.x setup.**
> Old 11.x jars, copied legacy configs, or outside guides from **2025 or earlier** are common
> reasons for confusion.

This page focuses on practical checks first. Most APTweaks issues are easier to understand once you
confirm the current version, config path, and active feature set.

## First checks ✅

Before going deeper, confirm these basics:

1. You installed APTweaks 12.x
   from [CurseForge](https://www.curseforge.com/minecraft/mc-mods/adaptive-performance-tweaks)
   or [Modrinth](https://modrinth.com/mod/adaptive-performance-tweaks) and are on the correct
   version for your loader.
2. You removed any old 11.x APTweaks jars from `mods/`.
3. Your current config files are in `config/adaptive_performance_tweaks/`.
4. You are not relying on an old guide that still assumes separate modules.
5. You checked `/aptweaks status` to see which features are actually active.

## Useful commands 🛠️

APTweaks 12.x exposes one main command root: `/aptweaks`

Helpful commands during troubleshooting:

- `/aptweaks status`
- `/aptweaks load`
- `/aptweaks stats`
- `/aptweaks stats items`
- `/aptweaks stats xp_orbs`
- `/aptweaks stats arrows`
- `/aptweaks stats reset`
- `/aptweaks entities overview`
- `/aptweaks entities overview_per_chunk`
- `/aptweaks entities overview_per_level`
- `/aptweaks playerPositions`
- `/aptweaks kill all_items`
- `/aptweaks kill all_dropped_items`
- `/aptweaks feature <id> <true|false>`
- `/aptweaks reload`
- `/aptweaks debug`
- `/aptweaks benchmark`
- `/aptweaks benchmark start scenario <general|exploration|items|xp|entities|recovery>`

If something feels wrong, do these 4 commands first:

- `/aptweaks status`
- `/aptweaks load`
- `/aptweaks stats`
- `/aptweaks debug <module> true`

## Entity Tracking Report 📄

APTweaks writes a diagnostic file after each server start or `/reload`:

```text
adaptive_performance_tweaks/reports/entity_tracking_report.json
```

This file is the fastest way to check whether an entity from a mod is being handled correctly. The
report shows which mods are tracked, auto-excluded, manually excluded, or still unknown. In large
modpacks it can be quite detailed.

For a full field guide, common scenarios, and examples see
**[Entity Tracking Report](EntityTrackingReport)**.

Quick reference:

- `unknown_namespaces`: mods with no preset yet, using global fallback limits
- `auto_excluded_namespaces` / `auto_excluded_entity_ids`: detected as non-mob automatically; use
  `protect_namespace` / `protect_entity` if incorrect
- `manual_namespaces` / `manual_entity_ids`: verify your presets loaded here after `/reload`

The report is written in the background and may appear a few seconds after startup. Controlled by
`writeEntityTrackingReport` in `core.cfg`.

## How to collect useful debug information 🧾

1. Reproduce the issue on the world or server where it actually happens.
2. Run `/aptweaks debug` to see available debug modules.
3. Enable the relevant module, for example:
   `/aptweaks debug spawn true`
4. Reproduce the problem again.
5. Disable debug logging afterwards:
   `/aptweaks debug spawn false`
6. Share the relevant `latest.log` or `debug.log` section together with:

- loader
- mod version
- Minecraft version
- other overlapping optimization mods
- the feature or preset you were changing

## Common issue: performance did not improve

Possible reasons:

- the real bottleneck is not block, entity or item pressure
- another optimization mod already handles the same area
- spawn pressure is not the main problem on this server
- view distance, worldgen, or one specific mod is the bigger issue

What to do:

1. Check `/aptweaks stats` and `/aptweaks load`.
2. Compare behavior with and without overlapping optimization mods if possible.
3. Run the built-in benchmark.
4. Focus on the feature group that matches the actual bottleneck instead of changing everything at
   once.

## Common issue: mob behavior feels too strict

Possible reasons:

- spawn limits are tuned too tightly for your player count
- load pass rates are becoming stricter because the server is already stressed
- preset JSON files are more restrictive than the fallback config
- view-area behavior is intentionally filtering less relevant spawn pressure

What to do:

1. Review `spawn.cfg`.
2. Check server-local and datapack spawn presets. Use [Spawn Presets](SpawnPresets) if you need the
   JSON field guide.
3. Increase fallback limits gradually instead of making huge jumps.
4. Re-test with `/aptweaks stats` after the change.

## Common issue: no old config values seem to apply

That is usually a migration misunderstanding. 12.x uses the current config folder:

- `config/adaptive_performance_tweaks/`

If you are editing older files or copied notes from an 11.x setup, APTweaks 12.x may not use them.

## Common issue: other optimization mods are installed too

Overlaps are common in these areas:

- spawn limiting
- AI throttling
- item merging
- XP orb merging
- dynamic distance control

If two mods try to solve the same problem, results can become harder to read. For clean testing,
temporarily disable overlapping features and benchmark again.

## Common issue: chunk exploration still causes lag

APTweaks can help, but the right feature depends on the cause.

- If the issue is mob pressure during exploration, focus on `spawn.cfg`
- If the issue is ticking too many active chunks, focus on `sim_distance.cfg`
- If the issue is expensive chunk generation itself, consider `chunk_gen_throttle.cfg`
- If visible area cost is the bigger problem, consider `view_distance.cfg`

## Common issue: chunks reload or flicker while walking or after login

Every change of the view distance used to make the client rebuild all visible chunks, and a login or
teleport lowered the distance all the way down to `viewDistanceMin`. Two settings in
`view_distance.cfg` now keep that quiet:

- `loginWarmupReductionMax` limits how many chunks a login or teleport warmup may remove at once, by
  default 3. `sim_distance.cfg` has the same setting with a default of 2. A very large value
  restores the old behavior of using the full range.
- `preventClientChunkReload=true` keeps the chunk radius announced to clients at its original value,
  so a reduction no longer forces a client-side rebuild. Set it to `false` for the old behavior.

Clients keep more chunks in memory while the server distance is reduced, which is the same tradeoff
as with Farsight or Bobby.

## Common issue: I changed a file but nothing changed in-game

Possible reasons:

- the wrong file was edited
- the server was not restarted or reloaded
- a datapack preset overrides a server-local preset or vice versa
- the active feature is disabled

Try:

1. Confirm the file path carefully.
2. Use `/aptweaks reload` for `.cfg` changes.
3. Use vanilla `/reload` or restart the server after spawn preset JSON changes.
4. Restart the server if you changed whether a feature is enabled or disabled.
5. Check `/aptweaks status`.
6. Re-test with stats or debug output.

## Reporting a bug

When opening an issue, include:

- APTweaks version
- loader and Minecraft version
- full mod list or modpack name
- relevant config files or preset snippets
- command output from `/aptweaks status`, `/aptweaks load`, and `/aptweaks stats`
- log excerpts with debug enabled for the affected module if possible
