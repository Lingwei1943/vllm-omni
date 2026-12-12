# PR #11057 review evidence: raw delivery records for the burst-sizing guidance

Raw records behind the three-arm A/B and the concurrency stress claims.

## Three-arm A/B (burst 1/2/3, 28 requests x 5 runs per arm, concurrency 7)

`burst{1,2,3}_run{1..5}.json` (+ `.log` with the streaming-continuity lines).
Delivery-side TTFP (mean of the five runs per arm): **695 / 833 / 1059 ms**.
Continuity OK rate per arm: **98.57% / 100% / 100%** (burst=1 saw underruns in
runs 4 and 5 at 96.43%; the burst=2/3 arms never dropped below 100%).

| arm | run1..5 TTFP (ms) | continuity |
|---|---|---|
| burst=1 | 640 / 678 / 693 / 710 / 755 | 100 / 100 / 100 / 96.43 / 96.43 |
| burst=2 | 850 / 768 / 861 / 843 / 843 | 100 x 5 |
| burst=3 | 1086 / 1014 / 1048 / 1119 / 1026 | 100 x 5 |

## Concurrency-14 stress re-measurement (2026-12-08)

`stress14_records.json` — per-request records from a fresh re-run (production
config, burst=1, rate=inf, max_concurrency=14, 100 requests + warmups, VoxCPM2
on 910B3): TTFP degraded to
**2871 ms mean / 4151 ms p99** (~4x the concurrency-7 burst=1 arm), and
**max audio_underrun_s = 0.0** with continuity 106/106 — mixed-step chunk
delivery absorbed the overload into latency without a single inter-chunk gap
crossing the continuity threshold in this run.

Honesty note: an earlier revision of the PR body claimed "deficits reach
1.1 s and accumulate" for this scenario; that figure had no preserved raw
record and did **not** reproduce in this re-measurement, so the claim has
been removed from the body — the guidance row itself (sustained overload
needs concurrency control, not a bigger buffer) stands on the TTFP/continuity
data. (An RTF figure is not derivable from the preserved records, which carry
per-request latency, audio duration is not recorded, and no sustained
chunk-production trace exists — no RTF claim is made.)
