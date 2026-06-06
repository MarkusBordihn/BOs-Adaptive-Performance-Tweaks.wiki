# Adaptive Performance Tweaks Wiki

> ⚠️ **This wiki is written for APTweaks 12.x.**
> Older wiki revisions or outside guides may still describe the legacy 11.x modular setup and
> should be treated as historical reference only.
>
> 🧪 **12.x is still in alpha.**
> Back up your world and config files before updating between releases.
> There is no in-game config GUI yet, and larger servers will usually need spawn tuning beyond the
> defaults.

Adaptive Performance Tweaks (APTweaks) is a single optimization mod for Minecraft 1.20.1 that
helps Minecraft's server side stay smooth under load.
That includes dedicated servers, the integrated single-player server, and LAN-open worlds.
It is designed to react automatically when the game gets busy, instead of forcing one permanent
configuration for every situation.

## Who is this for? 👥

- **Players** who want fewer lag spikes without learning every technical detail
- **Single-player and LAN hosts** who want the same server-side optimizations without running a
  separate dedicated server
- **Server owners** who want sensible defaults plus room to tune behavior later
- **Modpack developers** who need one modern optimization layer that works across many entity-heavy
  packs

## What changed in 12.x? 🔄

12.x replaces the old separate-module layout with one unified mod.
That means one version line, one shared config folder, one command surface, and one main
documentation set.

## Start here 🚀

- [How To Use](HowToUse) for installation, upgrade notes, config locations, and a simple tuning flow
- [Modules](Modules) for a plain-language guide to each feature and what it actually does
- [Spawn Presets](SpawnPresets) for JSON preset structure, precedence, and practical examples
- [Entity Tracking Report](EntityTrackingReport) to understand which mods and entities APTweaks is
  tracking and why
- [FAQ](FAQ) for compatibility, expectations, and common questions
- [Troubleshooting](Troubleshooting) if something behaves differently than expected
- [Benchmark](Benchmark) if you want real before/after numbers on your own server
- [Versions](Versions) for the 12.x vs 11.x history and legacy notes

## What APTweaks helps with ✨

- Mob-heavy worlds and modpacks
- Farms or events that create lots of item and XP entities
- Exploration-heavy servers where chunk work becomes expensive
- Cases where automatic adaptation is better than one hard fixed limit

## What APTweaks does not replace 🧭

APTweaks is not a magic fix for every kind of lag.
If your problems come from redstone logic, storage issues, a broken mod, or corrupted world data,
you may still need other investigation tools.

## Main locations 📁

- Config folder: `config/adaptive_performance_tweaks/`
- Spawn presets: `config/adaptive_performance_tweaks/spawn_presets/`
- Datapack presets: `data/<namespace>/aptweaks/spawn_presets/`
- Main command: `/aptweaks`
