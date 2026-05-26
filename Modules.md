# Modules and Features 🧩

> ⚠️ **12.x uses one unified mod.**
> This page keeps the word "modules" because many players still search for it, but in 12.x these
> are feature groups inside one shared mod, not separate downloads.

This page explains what each feature group does in plain language.
If you want installation help first, go to [How To Use](HowToUse).

## Server Load Control ⚙️

These features react directly to server pressure and try to keep tick time under control.

### Spawn

**What it does**
Limits mob pressure with load-aware rules, configurable presets, and player-aware spawn handling.

**When you notice it**
On mob-heavy servers, exploration-heavy packs, farms, or dimensions where spawns grow faster than
the server can handle.

**Who should care**
Almost everyone running a bigger server or modpack.

**Safe by default?**
Yes. This is one of the core 12.x features and one of the best first tools to tune.

**Main config**
`config/adaptive_performance_tweaks/spawn.cfg`
Detailed behavior: `config/adaptive_performance_tweaks/spawn_presets/`

**How it works**

- Uses load-based pass rates for natural spawns
- Applies per-player, per-world, per-server, and optional per-chunk limits
- Can favor the player-relevant area instead of wasting effort on far-away spawn pressure
- Can give controlled bonuses to special spawn types such as structure or event spawns
- Supports datapack or server-local preset JSON files for detailed behavior

**Plain-language note**
This is not only "block more mobs."
It is more like a traffic controller that decides which spawn pressure still helps gameplay and
which pressure mostly creates lag.

### Game Rules

**What it does**
Adjusts selected gamerules automatically when load rises.

**When you notice it**
When random ticking, cramming, raids, patrols, insomnia, or similar world activity starts adding
unnecessary pressure.

**Who should care**
Server owners who want softer automatic reactions instead of manually changing gamerules during lag.

**Safe by default?**
Yes, for most servers.

**Main config**
`config/adaptive_performance_tweaks/gamerules.cfg`

**Extra note**
`randomTickSpeed` can be forced down immediately during player login and same-dimension teleports
to reduce short chunk-load spikes. It only ramps back up when server load is below `NORMAL`, and
it never rises above the lower of the server's starting gamerule value and the APTweaks config
limit.

### Adaptive Simulation Distance

**What it does**
Reduces simulation distance when the server is under pressure, then allows higher values again when
things calm down. It can also temporarily clamp down harder during heavy exploration.

**When you notice it**
On servers where ticking too many chunks at once causes lag.

**Who should care**
Server owners with exploration-heavy worlds or large active areas.

**Safe by default?**
Yes. It is adaptive and usually less disruptive than a permanently low setting.

**Main config**
`config/adaptive_performance_tweaks/sim_distance.cfg`

**Extra note**
Movement-aware throttling is tied to heavier exploration and higher load. It is meant to soften
temporary spikes, not to act like a hard border or movement blocker.

Player login and same-dimension teleports also trigger an immediate temporary warmup reduction to
the configured minimum simulation distance. Recovery only happens below `NORMAL` load, and the
feature will never raise simulation distance above the server's starting simulation-distance value.

### Adaptive View Distance

**What it does**
Lowers chunk view distance under load.

**When you notice it**
Mostly on servers that are already struggling because large visible areas are expensive.

**Who should care**
Admins who have measured a clear view-distance problem and want an extra safety valve.

**Safe by default?**
Advanced and opt-in. It is disabled by default.

**Main config**
`config/adaptive_performance_tweaks/view_distance.cfg`

### AI Throttling

**What it does**
Reduces how often far-away mobs run AI checks during medium or higher load.

**When you notice it**
When lots of distant mobs exist and mob AI itself becomes a meaningful part of server cost.

**Who should care**
Admins of large mob-heavy servers who still need more protection after spawn tuning.

**Safe by default?**
Advanced and opt-in. It is disabled by default.

**Main config**
`config/adaptive_performance_tweaks/ai_throttle.cfg`

### Chunk Generation Throttle

**What it does**
Slows chunk generation processing under load by skipping more work ticks.

**When you notice it**
During heavy exploration, teleporting, pregenerated-world gaps, or packs with expensive worldgen.

**Who should care**
Admins whose lag is tied to chunk generation rather than entity pressure.

**Safe by default?**
Advanced and opt-in. It is disabled by default.

**Main config**
`config/adaptive_performance_tweaks/chunk_gen_throttle.cfg`

### Monitoring

**What it does**
Writes regular performance summaries to the server log.

**When you notice it**
Mostly while diagnosing issues, balancing configs, or comparing changes between builds.

**Who should care**
Server owners, testers, and modpack developers who want better visibility.

**Safe by default?**
Useful but optional. It is disabled by default to keep logs quieter.

**Main config**
`config/adaptive_performance_tweaks/monitoring.cfg`

## Entity Cleanup ✨

These features mainly reduce entity clutter after it already exists in the world.

### Items

**What it does**
Merges and limits dropped item entities.

**When you notice it**
On farms, mob grinders, loot-heavy fights, or servers where dropped items pile up everywhere.

**Who should care**
Almost every server owner running mods or farms.

**Safe by default?**
Yes, with sensible deny-list protection for valuable items.

**Main config**
`config/adaptive_performance_tweaks/items.cfg`

### Experience Orbs

**What it does**
Clusters nearby XP orbs into fewer entities.

**When you notice it**
Near farms, grinders, and boss rewards that create many separate orbs.

**Who should care**
Servers with farm-heavy gameplay or any pack that produces lots of XP.

**Safe by default?**
Yes.

**Main config**
`config/adaptive_performance_tweaks/experience_orbs.cfg`

### Arrows

**What it does**
Removes excess stuck arrows while leaving active projectiles alone.

**When you notice it**
After long fights, mob farms, defensive setups, or worlds where arrows stay embedded for too long.

**Who should care**
Anyone seeing lots of old arrows remain in loaded areas.

**Safe by default?**
Yes. It focuses on stuck arrows, not flying arrows.

**Main config**
`config/adaptive_performance_tweaks/arrows.cfg`

## Player Safety and Help 🛡️

These features are less about raw TPS and more about smoothing rough edges for real players.

### Player Login Protection

**What it does**
Gives players temporary invisibility and invulnerability when they join, until they move or the
timeout ends.

**When you notice it**
When players used to log into danger, lag, or mob attacks before the world fully settled.

**Who should care**
Any multiplayer server, especially modded servers with slower login transitions.

**Safe by default?**
Yes.

**Main config**
`config/adaptive_performance_tweaks/player_login_protection.cfg`

### Starter Protection

**What it does**
Automatically helps newer players below a chosen XP level with damage reduction and attack bonuses.

**When you notice it**
When new players join an established world and need a smoother early game.

**Who should care**
Community servers, family servers, and modpacks with a harsh opening phase.

**Safe by default?**
Yes, if you want the feature. It is straightforward to tune.

**Main config**
`config/adaptive_performance_tweaks/player_starter_protection.cfg`

### Easy Child Mode

**What it does**
Lets you name specific players who should receive a gentler experience.

**When you notice it**
When younger or less experienced players share the same world as more advanced players.

**Who should care**
Family servers and mixed-skill groups.

**Safe by default?**
Yes, but it only matters if you actually add player names.

**Main config**
`config/adaptive_performance_tweaks/player_easy_child_mode.cfg`

## Quick guidance by audience 👥

### If you are a casual player

Leave defaults alone first.
APTweaks already does useful work before you change anything.

### If you run a server

Start with:

- Spawn
- Items
- Experience Orbs
- Arrows
- Game Rules
- Simulation Distance

Only turn on advanced throttles if your logs, stats, or benchmark tell you they are needed.

### If you build modpacks

Focus especially on:

- spawn presets
- overlapping optimization mods
- benchmark results
- log-based monitoring during test cycles
