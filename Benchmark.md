# Benchmark 📊

APTweaks ships with a built-in benchmark so you can see for yourself what it actually does on your
server — or doesn't do. Results differ a lot between setups, so this is the only way to get numbers
that mean something for your specific modpack.

## How It Works ⚙️

The benchmark runs two consecutive measurement phases:

| Phase                  | Duration                     | Mod Features                       |
|------------------------|------------------------------|------------------------------------|
| **Phase 1 — Baseline** | Configurable (default 4 min) | All APTweaks features **disabled** |
| *(transition)*         | 7 seconds                    | Features re-enabled, stats reset   |
| **Phase 2 — Active**   | Same as Phase 1              | All APTweaks features **enabled**  |

Every 5 seconds it records average MSPT, CPU load, heap usage, and the current load level.
After Phase 2 finishes you get a full side-by-side report.

Both phases start from the same position and use the same movement pattern (when auto-move is on),
so the conditions are as comparable as they can be.

## Commands 💬

```
/aptweaks benchmark start [seconds] [automove]
/aptweaks benchmark confirm
/aptweaks benchmark cancel
/aptweaks benchmark report
/aptweaks benchmark status
```

| Argument   | Description                                                                       |
|------------|-----------------------------------------------------------------------------------|
| `seconds`  | Phase duration in seconds. Default: `240` (4 minutes).                            |
| `automove` | `true` to let the tool teleport you to random positions to trigger chunk loading. |

**Workflow:**

1. Run `/aptweaks benchmark start` (optionally with custom duration).
2. Read the warning, then confirm with `/aptweaks benchmark confirm`.
3. Stay in-game and do not move manually during the measurement.
4. After both phases complete, view the results with `/aptweaks benchmark report`.

> **Note:** The benchmark switches you to Creative mode automatically so teleportation works.
> It restores your previous game mode when it finishes or is cancelled.

## Why 4 Minutes? ⏱️

4 minutes gives you around 48 samples per phase, which is usually enough to average out the
normal spikes and quiet periods a server goes through. Shorter runs work fine but the numbers
get shakier — one lag spike can throw off a 1-minute run pretty badly:

| Phase duration    | Samples per phase | Accuracy                                             |
|-------------------|-------------------|------------------------------------------------------|
| 1 min (60 s)      | ~12               | Low — high variance, easily skewed by a single event |
| 2 min (120 s)     | ~24               | Moderate                                             |
| **4 min (240 s)** | **~48**           | **Recommended — good statistical confidence**        |
| 8 min (480 s)     | ~96               | High — useful for heavily loaded servers             |

If your server does a lot in the background — chunk gen, world saves, large modpack tick overhead
— going longer makes the results more reliable.

## Results Vary by Modpack 🗂️

APTweaks touches a lot of different things — spawning, item clustering, AI ticks, chunk generation.
How much of a difference that makes really depends on your specific setup:

- Modpacks that spam mobs tend to benefit the most from spawn limiting. If your pack is light on
  entities, don't expect much from that feature.
- Farming packs with lots of dropped items and XP orbs can see a noticeable difference from
  clustering. A vanilla-ish pack probably won't.
- Your hardware matters too. The same pack can produce very different numbers on different machines.
- If you already run another spawn limiter or AI throttler, APTweaks is partly fighting over the
  same problem — the improvement margin will be smaller.

> **Just to be clear:** the examples below are from my own test runs on one specific machine with
> one specific set of mod versions. Your numbers will almost certainly look different.
> There's no guarantee APTweaks will improve things on your server — run the benchmark and
> see for yourself.

A few results I've collected across different packs and loaders:

### All the Mods 9 — ATM9 (Forge) 🔧

![Benchmark result for All the Mods 9 ATM9 on Forge](images/benchmark/benchmark_all_the_mods_9_atm9_forge.png)

| Metric     | Baseline | Active   | Delta               |
|------------|----------|----------|---------------------|
| Avg MSPT   | 10.2 ms  | 7.9 ms   | **+21.9%**          |
| Headroom   | 79.6%    | 84.1%    | +4.5 pp             |
| Avg CPU    | 22.0%    | 24.7%    | +2.8 pp             |
| Heap used  | 7.17 GB  | 12.28 GB | +5.11 GB            |
| Assessment | —        | —        | ✅ Clear improvement |

### Better MC \[FORGE\] — BMC4 🔧

![Benchmark result for Better MC Forge BMC4](images/benchmark/benchmark_better_mc_forge_bmc4.png)

| Metric     | Baseline | Active  | Delta               |
|------------|----------|---------|---------------------|
| Avg MSPT   | 13.2 ms  | 8.5 ms  | **+35.3%**          |
| Headroom   | 73.7%    | 83.0%   | +9.3 pp             |
| Avg CPU    | 26.8%    | 27.2%   | +0.4 pp             |
| Heap used  | 8.10 GB  | 7.79 GB | −316 MB             |
| Assessment | —        | —       | ✅ Clear improvement |

### Prominence™ II Hasturian Era (Fabric) 🪡

![Benchmark result for Prominence II Hasturian Era on Fabric](images/benchmark/benchmark_prominence_ii_hasturian_era_fabric.png)

| Metric     | Baseline  | Active  | Delta               |
|------------|-----------|---------|---------------------|
| Avg MSPT   | 71.8 ms   | 12.6 ms | **+82.4%**          |
| P95 MSPT   | 540.2 ms  | 28.8 ms | —                   |
| Max MSPT   | 1277.4 ms | 56.0 ms | —                   |
| Headroom   | −43.6%    | 74.8%   | +118.4 pp           |
| Avg CPU    | 25.5%     | 24.0%   | −1.5 pp             |
| Heap used  | 4.51 GB   | 5.85 GB | +1.34 GB            |
| Assessment | —         | —       | ✅ Clear improvement |

The baseline here is a server that was already struggling — 71.8 ms average means TPS was dropping,
and the −43.6% headroom shows it was consistently over budget. The P95 at 540 ms and max at 1277 ms
are pretty rough. With APTweaks running, average MSPT came down to 12.6 ms and the worst spikes
almost disappeared. In this case 92.8% of spawn checks got denied, which turned out to be the main
source of load in this pack.

## Higher CPU or Memory Usage Is Not Automatically a Problem 💡

If Phase 2 uses slightly more CPU or RAM, that's not automatically a bad sign. APTweaks does
actual work every tick — checking spawns, clustering items, throttling AI — so a bit of extra
CPU is expected. What matters is whether the MSPT went down.

The ATM9 run is a good example: heap usage went up 5 GB, but MSPT dropped 21.9%. The server was
doing more bookkeeping but spending less time on the expensive stuff. Worth it on that setup —
but again, that's one machine, one modpack version.

## Disable Conflicting or Similar Mods Before Testing ⚠️

If you're running other optimisation mods alongside APTweaks — anything that also limits spawns,
throttles AI, or merges items — the benchmark will only show the gap between what those mods
already do and what APTweaks adds on top. That gap can be pretty small even if APTweaks is doing
a lot, because you're not testing the full feature set, just the overlap.

If you want to know what APTweaks actually contributes on its own, temporarily disable the
conflicting mods first:

1. Disable other spawn limiters, AI throttlers, and item/orb merging mods.
2. Restart the server.
3. Run the benchmark.
4. Re-enable everything afterwards.

If you just want to see how your current setup performs overall, leave everything on — that's fine
too, just keep in mind the numbers reflect the whole stack, not APTweaks alone.

## Interpreting the Report 🔍

After Phase 2 finishes, run `/aptweaks benchmark report` to see the full comparison.

| Field                            | What it means                                                                       |
|----------------------------------|-------------------------------------------------------------------------------------|
| **Avg / Min / Max MSPT**         | Milliseconds per tick. Lower is better. 50 ms = 20 TPS (ideal).                     |
| **Headroom**                     | `(50 - MSPT) / 50 × 100`. Higher = more spare capacity before TPS drops.            |
| **Load distribution**            | Share of samples in each load level. More `VERY_LOW` in Active = smoother server.   |
| **Spawn checks / denied**        | How many entity spawns APTweaks evaluated and blocked in Phase 2.                   |
| **Natural spawns blocked**       | Spawns rejected before entity creation (zero allocation cost).                      |
| **Entities (baseline → active)** | Entity count at the end of each phase. Lower in Active = spawn limits working.      |
| **CPU / Heap**                   | Process-level resource usage. Use for context, not as a primary success metric.     |
| **Assessment**                   | Automatic verdict based on MSPT delta (≥10% = Clear improvement, ≥3% = Noticeable). |
