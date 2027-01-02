# Matle Difficulty Scorer

Heuristic difficulty scoring for [Matle.io](https://matle.io) chess puzzles.

> [!NOTE]
> Since the source code of the core project is not public, this logic is written
> in JS to allow for client-side incorporation into the project if desired.

## How it works

`difficulty.js` scores each puzzle 0–100 with a linear combination of
continuous board features (no boolean motif zoo). Community ground truth is
fail-first: stats buckets are `[fail, 1, 2, 3, 4, 5]`, and the frozen map

`(avgGuesses - 2.5) * 30 + failPct * 1.5 + 50`

recenters a typical puzzle (~2.5 average guesses) near 50.

| Feature                            | Effect                               |
| ---------------------------------- | ------------------------------------ |
| Fewer total pieces                 | Harder (sparser board)               |
| Hidden squares close to mated king | Harder (part of mating net)          |
| Mate-net attackers                 | Harder (complex mating pattern)      |
| Hidden queen / promoted pieces     | Harder (unexpected identities)       |
| King-zone cage pressure            | Harder (hidden king × local pieces)  |
| Hidden empty / starting-home sq.   | Easier (strong deduction anchors)    |
| Multiple easy-to-guess squares     | Easier (compound elimination effect) |

**Tiers:** Basic (0–33) · Medium (34–64) · Hard (65–100)

Calibrate tunes weights only. It must not retune the community map or the
34 / 65 gates.

## Usage

```bash
npm install

# Fetch today's puzzle plus the previous 2 days (stats only for prior days)
npm run fetch

# Search for better weight and tier values from local data
npm run calibrate

# Search and immediately apply the tuned values to live defaults
npm run calibrate -- --apply

# Print a puzzle FEN, move history, and matching Lichess analysis URL for a given date
npm run notations -- 2026-04-24

# Or search first and confirm interactively before applying
npm run calibrate -- --prompt

# Run benchmark against all local puzzles & update this README
npm run benchmark
```

## Scripts

| Script                        | Purpose                                             |
| ----------------------------- | --------------------------------------------------- |
| `npm run fetch -- [days]`     | Fetch today's puzzle plus the previous N days; defer today's stats (default: 2) |
| `npm run calibrate`           | Tune score weights (34/65 gates frozen), save JSON  |
| `npm run notations -- <date>` | Print a puzzle FEN, PGN, and Lichess analysis URL   |
| `npm run benchmark`           | Score all local puzzles, print table, update README |

`npm run calibrate` writes `calibration-results.json` with the baseline metrics,
the best locally tuned calibration it found, and the miss list before/after.
Add `--apply` to write those tuned values into `difficulty.js`, or `--prompt`
to ask before applying them.

For code use, `difficulty.js` also exports `puzzleToFen()`, `puzzleToPgn()`,
and `puzzleToLichessAnalysis()` for turning a Matle puzzle payload into a valid
FEN, a reconstructed mainline PGN, and a ready-to-open Lichess analysis link.

Most of the operational scripts now live under `utils/`, so the main project
entry point for the scoring logic itself remains `difficulty.js`.

## Automation

A GitHub Action runs daily at 07:00 UTC to fetch new puzzles, run the benchmark,
append the latest puzzle's move-aware Lichess analysis link to the run summary,
and commit updates. Local benchmark JSON output is now ignored.

<!-- BENCHMARK:START -->
## Benchmark Results

### Last updated: 2027-01-02

| Date       | Server | Actual Results                 | Actual Tier | Our Rating  | Accuracy | Δ     |
| ---------- | ------ | ------------------------------ | ----------- | ----------- | -------- | ----- |
| 2026-12-04 | Basic  | %≤3: 86 · Fail: 2 · Avg: 2.29  | Medium (47) | Basic (32)  | ❌ Miss  | ↓S ↓O |
| 2026-12-05 | Hard   | %≤3: 82 · Fail: 3 · Avg: 2.74  | Medium (62) | Hard (70)   | ❌ Miss  | ↑S ↑O |
| 2026-12-06 | Hard   | %≤3: 73 · Fail: 1 · Avg: 3.06  | Hard (68)   | Hard (68)   | ✅ Match | -S -O |
| 2026-12-07 | Medium | %≤3: 97 · Fail: 1 · Avg: 1.48  | Basic (21)  | Basic (27)  | ✅ Match | ↑S -O |
| 2026-12-08 | Medium | %≤3: 85 · Fail: 4 · Avg: 2.50  | Medium (56) | Medium (43) | ✅ Match | -S -O |
| 2026-12-09 | Basic  | %≤3: 86 · Fail: 2 · Avg: 2.40  | Medium (50) | Medium (37) | ✅ Match | ↓S -O |
| 2026-12-10 | Medium | %≤3: 91 · Fail: 1 · Avg: 2.40  | Medium (49) | Medium (52) | ✅ Match | -S -O |
| 2026-12-11 | Hard   | %≤3: 57 · Fail: 7 · Avg: 3.48  | Hard (90)   | Medium (53) | ❌ Miss  | -S ↓O |
| 2026-12-12 | Medium | %≤3: 88 · Fail: 2 · Avg: 2.46  | Medium (52) | Medium (51) | ✅ Match | -S -O |
| 2026-12-13 | Hard   | %≤3: 89 · Fail: 5 · Avg: 2.13  | Medium (46) | Medium (55) | ✅ Match | ↑S -O |
| 2026-12-14 | Basic  | %≤3: 98 · Fail: 0 · Avg: 1.54  | Basic (21)  | Basic (15)  | ✅ Match | -S -O |
| 2026-12-15 | Hard   | %≤3: 80 · Fail: 4 · Avg: 2.50  | Medium (56) | Medium (49) | ✅ Match | ↑S -O |
| 2026-12-16 | Hard   | %≤3: 84 · Fail: 4 · Avg: 2.61  | Medium (59) | Medium (64) | ✅ Match | ↑S -O |
| 2026-12-17 | Hard   | %≤3: 82 · Fail: 1 · Avg: 2.90  | Medium (64) | Medium (37) | ✅ Match | ↑S -O |
| 2026-12-18 | Medium | %≤3: 49 · Fail: 9 · Avg: 3.63  | Hard (97)   | Hard (69)   | ✅ Match | ↓S -O |
| 2026-12-19 | Medium | %≤3: 69 · Fail: 5 · Avg: 3.13  | Hard (76)   | Medium (54) | ❌ Miss  | ↓S ↓O |
| 2026-12-20 | Medium | %≤3: 85 · Fail: 2 · Avg: 2.48  | Medium (52) | Medium (59) | ✅ Match | -S -O |
| 2026-12-21 | Basic  | %≤3: 100 · Fail: 0 · Avg: 1.03 | Basic (6)   | Medium (50) | ❌ Miss  | -S ↑O |
| 2026-12-22 | Hard   | %≤3: 69 · Fail: 7 · Avg: 3.13  | Hard (79)   | Hard (75)   | ✅ Match | -S -O |
| 2026-12-23 | Medium | %≤3: 76 · Fail: 6 · Avg: 2.86  | Hard (70)   | Basic (26)  | ❌ Miss  | ↓S ↓O |
| 2026-12-24 | Basic  | %≤3: 96 · Fail: 2 · Avg: 2.09  | Medium (41) | Medium (37) | ✅ Match | ↓S -O |
| 2026-12-25 | Medium | %≤3: 87 · Fail: 2 · Avg: 2.33  | Medium (48) | Medium (49) | ✅ Match | -S -O |
| 2026-12-26 | Medium | %≤3: 78 · Fail: 1 · Avg: 2.77  | Medium (60) | Medium (45) | ✅ Match | -S -O |
| 2026-12-27 | Hard   | %≤3: 47 · Fail: 9 · Avg: 3.68  | Hard (99)   | Hard (70)   | ✅ Match | -S -O |
| 2026-12-28 | Hard   | %≤3: 75 · Fail: 4 · Avg: 3.04  | Hard (72)   | Hard (67)   | ✅ Match | -S -O |
| 2026-12-29 | Basic  | %≤3: 95 · Fail: 1 · Avg: 1.84  | Basic (32)  | Medium (38) | ❌ Miss  | -S ↑O |
| 2026-12-30 | Hard   | %≤3: 94 · Fail: 1 · Avg: 2.53  | Medium (52) | Medium (62) | ✅ Match | ↑S -O |
| 2026-12-31 | Hard   | %≤3: 80 · Fail: 2 · Avg: 2.81  | Medium (62) | Medium (40) | ✅ Match | ↑S -O |
| 2027-01-01 | Medium | %≤3: 90 · Fail: 2 · Avg: 2.18  | Medium (43) | Medium (36) | ✅ Match | -S -O |
| 2027-01-02 | Hard   | pending community stats        | Pending     | Medium (45) | -        | -S -O |

**Past 30 days accuracy: 22/29 (76%)**
**Overall accuracy: 207/295 (70%)** across all puzzles with community stats.

_Showing the last 30 of 296 puzzles. See git history for older results._
<!-- BENCHMARK:END -->
