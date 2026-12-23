# Performance

[Back to the overview](../README.md)

Three different things were measured, and they should not be mixed: how much JavaScript a screen needs at first, how long the server takes to answer, and how much CPU one calculation uses. None of them is a measurement of what a user feels on a phone.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/diagrams/performance-dark.svg">
    <img src="../assets/diagrams/performance-light.svg" width="640" alt="Initial JavaScript and server response, before and after, for the main screens.">
  </picture>
</p>

## 1. Initial JavaScript

| | |
|---|---|
| **Metric** | JavaScript requested to start each screen, shared code included, gzip |
| **Baseline** | Version from the first week of the project |
| **Result** | Finance 319.2 → 183.2 KiB (−43%), Week 206.5 → 183.4 (−11%), Students 197.4 → 169.6 (−14%) |
| **Environment** | Production builds on a development computer |
| **Method** | Sum of the files listed by the build for each route, compressed with gzip |
| **Evidence** | Recalculated from clean builds of both versions |
| **Limitation** | Charts and panels were deferred, not removed. Legacy browser polyfills are excluded on both sides |

## 2. Server response

| | |
|---|---|
| **Metric** | Time from request to complete response, median of 15 alternating runs |
| **Baseline** | Version just before the December optimisation |
| **Environment** | Laboratory: Windows 11 laptop, production server, simulated database with fixed latency, 400 synthetic lessons |
| **Method** | Both versions running side by side, warm-up first, same requests |
| **Evidence** | Measurement script and raw results kept with the private project |
| **Limitation** | Fixed latency does not reproduce the real cost of queries. The real latency between server and database was not measured |

| Screen | Latency per query | Baseline | Result | Change |
|---|---:|---:|---:|---:|
| Week | 100 ms | 506 ms | 257 ms | −49% |
| Week | 30 ms | 217 ms | 122 ms | −44% |
| Finance | 100 ms | 543 ms | 299 ms | −45% |
| Finance | 30 ms | 244 ms | 158 ms | −35% |

The number of requests did not change. They used to wait for each other in four stages and now run in two, which explains most of the gain.

## 3. CPU cost of the dashboard

| | |
|---|---|
| **Metric** | CPU time to calculate every series on the finance dashboard |
| **Baseline** | More than 1 second (1.25 to 1.9 s across runs) |
| **Result** | Less than 0.1 second (57 to 76 ms on the first call) |
| **Environment** | Isolated benchmark, 400 synthetic lessons |
| **Method** | Current dashboard with the old date functions, against the current ones. Output compared and identical |
| **Evidence** | Benchmark executed again in December 2026 |
| **Limitation** | The baseline is a reconstruction. According to the project reports, the slowdown appeared during development and was fixed before release |

The cause was creating a time-zone-aware date for every comparison. Each instant is now converted to a local date once.

This is a story about measuring before shipping, not a gain users experienced.

## What is not claimed

- No production or iPhone figures.
- No improvement in perceived loading time.
- No comparison with other products.
- The 1-second calculation is not a page load or a time to first byte.
