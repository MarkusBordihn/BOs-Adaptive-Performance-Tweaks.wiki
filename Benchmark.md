# Benchmark 📊

APTweaks includes a built-in benchmark so you can measure its effect on **your** server instead of
guessing from someone else's screenshots.

That matters because performance gains depend heavily on the modpack, world, player activity, and
which other optimization mods are already installed.

## What the benchmark does ⚙️

The benchmark runs two main phases:

| Phase    | What happens                                   |
|----------|------------------------------------------------|
| Baseline | APTweaks features are disabled for measurement |
| Active   | APTweaks features are enabled for measurement  |

Each phase also includes a short warm-up period before the samples count.

The goal is simple:
compare the same server in a mostly comparable situation with APTweaks off and on.

## Main commands 💬

```text
/aptweaks benchmark
/aptweaks benchmark start
/aptweaks benchmark start <seconds>
/aptweaks benchmark start <seconds> move
/aptweaks benchmark confirm
/aptweaks benchmark cancel
/aptweaks benchmark report
```

### What the commands mean

- `/aptweaks benchmark`
  Shows the current benchmark status.
- `/aptweaks benchmark start`
  Starts the confirmation flow with the default phase length.
- `/aptweaks benchmark start <seconds>`
  Starts a custom-length benchmark without automatic movement.
- `/aptweaks benchmark start <seconds> move`
  Starts a custom-length benchmark with automatic teleport movement to create chunk activity.
- `/aptweaks benchmark confirm`
  Confirms the warning and begins the benchmark.
- `/aptweaks benchmark cancel`
  Stops the current benchmark and restores the saved state.
- `/aptweaks benchmark report`
  Shows the last finished result.

## Recommended workflow ✅

1. Use a test world or a safe backup.
2. Run `/aptweaks benchmark start`.
3. Read the warning carefully.
4. Confirm with `/aptweaks benchmark confirm`.
5. Do not interfere with the measurement unless the workflow explicitly uses auto-move.
6. When it finishes, run `/aptweaks benchmark report`.

If you want cleaner before/after counters for the session, run `/aptweaks stats reset` before
starting the benchmark.

## How long should a benchmark run? ⏱️

Longer runs are usually more trustworthy because one short lag spike can distort a tiny sample.

| Phase duration | Good for                        |
|----------------|---------------------------------|
| 60 seconds     | Quick rough check               |
| 120 seconds    | Basic comparison                |
| 240 seconds    | Recommended default             |
| 480+ seconds   | Heavy servers or noisy modpacks |

## What the report helps you answer 🔍

- Did average MSPT improve?
- Did bad spikes become less common?
- Did server load levels spend more time in healthier ranges?
- Did entity pressure actually drop?
- Did APTweaks help enough to justify keeping the active features?

## How to interpret results

The most important number is usually **MSPT**.
Lower MSPT means the server is spending less time per tick.

Other values are still useful, but they are context:

- **Load level distribution** shows whether the server spent more time in safer load states
- **Entity and spawn stats** show whether the feature set is actually reducing pressure
- **CPU and memory** help explain the tradeoff, but slightly higher overhead is not automatically
  bad if MSPT improves

## When benchmark results can be misleading

Be careful with conclusions if:

- another optimization mod already overlaps with the same feature area
- players changed the server conditions a lot between phases
- the world saved, generated unusual chunks, or triggered a one-off event during only one phase
- you ran the test on a live server with unpredictable activity

## Best practice for cleaner comparisons 🧪

- Use the same world and roughly the same activity pattern
- Avoid changing configs halfway through the test
- Test with overlapping optimization mods disabled if you want to know what APTweaks itself
  contributes
- Repeat the benchmark if the first result looks noisy or suspicious

## Why the benchmark matters for 12.x

12.x includes several feature groups that react differently depending on the kind of load:

- spawn pressure
- entity clutter
- chunk activity
- AI activity

## Example results 📈

These are real runs from a specific machine with specific mod versions.
Your numbers will look different, the benchmark exists so you can collect your own.

### All the Mods 9 — ATM9 (Forge) 🔧

![Benchmark result for All the Mods 9 ATM9 on Forge](images/benchmark/benchmark_all_the_mods_9_atm9_forge.png)

| Metric   | Baseline | Active   | Delta      |
|----------|----------|----------|------------|
| Avg MSPT | 10.2 ms  | 7.9 ms   | **−21.9%** |
| Headroom | 79.6%    | 84.1%    | +4.5 pp    |
| Avg CPU  | 22.0%    | 24.7%    | +2.8 pp    |
| Heap     | 7.17 GB  | 12.28 GB | +5.11 GB   |

### Better MC \[FORGE\] — BMC4 🔧

![Benchmark result for Better MC Forge BMC4](images/benchmark/benchmark_better_mc_forge_bmc4.png)

| Metric   | Baseline | Active  | Delta      |
|----------|----------|---------|------------|
| Avg MSPT | 13.2 ms  | 8.5 ms  | **−35.3%** |
| Headroom | 73.7%    | 83.0%   | +9.3 pp    |
| Avg CPU  | 26.8%    | 27.2%   | +0.4 pp    |
| Heap     | 8.10 GB  | 7.79 GB | −316 MB    |

### Prominence™ II Hasturian Era (Fabric) 🪡

![Benchmark result for Prominence II Hasturian Era on Fabric](images/benchmark/benchmark_prominence_ii_hasturian_era_fabric.png)

| Metric   | Baseline  | Active  | Delta      |
|----------|-----------|---------|------------|
| Avg MSPT | 71.8 ms   | 12.6 ms | **−82.4%** |
| P95 MSPT | 540.2 ms  | 28.8 ms | —          |
| Max MSPT | 1277.4 ms | 56.0 ms | —          |
| Headroom | −43.6%    | 74.8%   | +118.4 pp  |
| Avg CPU  | 25.5%     | 24.0%   | −1.5 pp    |
| Heap     | 4.51 GB   | 5.85 GB | +1.34 GB   |

This server was already struggling at baseline — 71.8 ms average MSPT with −43.6% headroom means
it was consistently over tick budget. In this pack, 92.8% of spawn checks were denied, which was
the main source of load. Spawn pressure relief had the biggest effect here.

That means one server can gain a lot from APTweaks while another gains only a little.
The benchmark is the quickest way to replace assumptions with evidence.
