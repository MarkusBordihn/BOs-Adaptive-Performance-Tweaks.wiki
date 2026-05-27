# Benchmark

APTweaks includes a built-in benchmark so you can measure its effect on **your** server instead of
guessing from someone else's screenshots.

That matters because performance gains depend heavily on the modpack, world, player activity, and
which other optimization mods are already installed.

## What the benchmark does

The benchmark no longer measures just one long baseline phase and one long active phase.
It now runs a **scenario suite** in two clean blocks:

1. `Baseline General`
2. `Baseline Items`
3. `Baseline XP`
4. `Baseline Entities`
5. `Baseline Recovery`
6. warm-up / feature restore
7. `Active General`
8. `Active Items`
9. `Active XP`
10. `Active Entities`
11. `Active Recovery`

Baseline keeps APTweaks features disabled for the whole block.
Active restores the configured feature state for the whole block.

This avoids direct carry-over between scenarios where item merges, XP clustering, spawn limits,
tracking state, or movement throttling would otherwise distort the next comparison.

## Scenario overview

| Scenario | What it focuses on                                          |
|----------|-------------------------------------------------------------|
| General  | Broad server load, optional auto-move, chunk activity       |
| Items    | Dropped item clustering and cleanup pressure                |
| XP       | XP orb clustering pressure                                  |
| Entities | Generic living entity pressure with a safe default test mob |
| Recovery | How quickly the server settles after cleanup                |

Setup, cleanup, and settle time are **not** counted as measurement time.
Only the actual scenario measurement windows feed the report.

## Main commands

```text
/aptweaks benchmark
/aptweaks benchmark start
/aptweaks benchmark start <seconds>
/aptweaks benchmark start <seconds> move
/aptweaks benchmark start scenario general
/aptweaks benchmark start scenario general <seconds>
/aptweaks benchmark start scenario general <seconds> move
/aptweaks benchmark start scenario items
/aptweaks benchmark start scenario xp
/aptweaks benchmark start scenario entities
/aptweaks benchmark start scenario recovery
/aptweaks benchmark confirm
/aptweaks benchmark cancel
```

### What the commands mean

- `/aptweaks benchmark`
  Shows the current benchmark status and the last saved result path.
- `/aptweaks benchmark start`
  Starts the full suite with the default block duration.
- `/aptweaks benchmark start <seconds>`
  Starts the full suite with a custom **per-block** duration.
- `/aptweaks benchmark start <seconds> move`
  Starts the full suite with auto-move enabled for the `General` scenario only.
- `/aptweaks benchmark start scenario <id>`
  Starts a single scenario benchmark for `general`, `items`, `xp`, `entities`, or `recovery`.
- `/aptweaks benchmark confirm`
  Confirms the warning and begins the benchmark.
- `/aptweaks benchmark cancel`
  Stops the current benchmark and restores the saved state.

## Duration model

For the full suite, the `seconds` value applies to **one whole block**, not to each scenario.

The block time is split by fixed weights:

- `General = 4`
- `Items = 1`
- `XP = 1`
- `Entities = 1`
- `Recovery = 1`

That means the default `240s` block becomes:

- `General = 120s`
- `Items = 30s`
- `XP = 30s`
- `Entities = 30s`
- `Recovery = 30s`

If you choose a custom suite duration, APTweaks scales the same ratio automatically.
It also rejects suite times that would make the scenarios too short to be useful.

For `start scenario <id> <seconds>`, the time applies directly to that one scenario per block.

## Recommended workflow

1. Use a test world or a safe backup.
2. Run `/aptweaks stats reset` if you want cleaner counters before the run.
3. Start the suite with `/aptweaks benchmark start`.
4. Read the warning carefully.
5. Confirm with `/aptweaks benchmark confirm`.
6. Let the benchmark finish without interfering.
7. Run `/aptweaks benchmark` afterwards if you want the last saved result path again.

If you want to inspect one area in isolation, use the scenario mode instead of the full suite.

## When to use full suite vs single scenario

Use the full suite when you want an overall answer:

- whether APTweaks helps your server
- which pressure type improves most
- whether cleanup and recovery look healthy

Use a single scenario when you already know the suspected bottleneck:

- `general` for broad load or exploration-heavy testing
- `items` for farms, mob grinders, or item clutter
- `xp` for XP-heavy farms
- `entities` for mob density checks
- `recovery` for cleanup settle behavior

## How to interpret the report

The report is a single summary file in the benchmark output directory.
It contains:

- suite metadata and timing
- scenario duration split
- compact summary rows for each scenario
- detailed baseline vs active sections per scenario

The most important number is still **MSPT**.
Lower MSPT means the server is spending less time per tick.

The rest gives context:

- **P95 MSPT** helps show whether spikes improved
- **Headroom** shows how far you are from the 50ms tick budget
- **Perf score** gives a compact scenario-level comparison
- **Overall score** is intentionally outlier-resistant so one noisy scenario or one background task
  does not dominate the suite summary
- **Scenario action stats** show whether items, XP, tracking, spawn logic, or sim-distance changes
  actually did work during that scenario

## Best practices for cleaner comparisons

- Use the same world and roughly the same activity pattern
- Avoid changing configs halfway through the test
- Prefer a quiet test world over a busy live server
- Disable automatic backup mods, leak scanners, profilers, and other scheduled maintenance tasks
  before the run if possible
- Repeat suspicious runs
- Use single-scenario mode if one subsystem is the obvious problem

## When results can still be misleading

Be careful with conclusions if:

- another optimization mod already overlaps with the same feature area
- a backup mod, diagnostics mod, or scheduled maintenance job fires during one scenario
- the world saves or loads unusual chunks during only one block
- players interfere with the run
- the benchmark scenario does not resemble your real bottleneck

## Example results

These are still useful as rough references, but the new suite exists so you can collect your own
scenario-by-scenario evidence on the exact server that matters.

### All the Mods 9 - ATM9 (Forge)

![Benchmark result for All the Mods 9 ATM9 on Forge](images/benchmark/benchmark_all_the_mods_9_atm9_forge.png)

### Better MC [FORGE] - BMC4

![Benchmark result for Better MC Forge BMC4](images/benchmark/benchmark_better_mc_forge_bmc4.png)

### Prominence II Hasturian Era (Fabric)

![Benchmark result for Prominence II Hasturian Era on Fabric](images/benchmark/benchmark_prominence_ii_hasturian_era_fabric.png)

One server can gain a lot from APTweaks while another gains only a little.
The benchmark is there so you can replace assumptions with evidence.
