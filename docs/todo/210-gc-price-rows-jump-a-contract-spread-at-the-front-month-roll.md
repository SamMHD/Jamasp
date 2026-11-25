---
id: 210
title: "`prices` GC rows jump by the Dec→Feb contract spread when Yahoo's GC=F rolls — row-basis tests compare two different contracts with no marker"
status: open
opened: 2026-11-25
owner: unassigned
closed:
---

## What happened

Scan 2026-11-25 09:00Z. The `prices` GC series (Yahoo `GC=F`) stepped
**3528.3 → 3563.0** between the 08:21Z and 08:36Z rows and printed 3563.0
again at 08:51Z, while CNBC's COMEX Dec'26 (`@GC.1`) read **3535.3** at
08:51Z and never traded near 3563 in that window:

| read (delayed) | contract | last | prev close |
|---|---|---|---|
| CNBC `@GC.1` 08:51Z | Dec'26 | 3535.30 | 3561.90 |
| CNBC `@GC.2` 08:49Z | Jan'27 | 3552.50 | 3577.90 |
| CNBC `@GC.3` 08:53Z | Feb'27 | 3559.70 | 3591.10 |
| `prices` GC 08:36Z / 08:51Z | `GC=F` | 3563.0 | — |

The +35 step is not a rally; it matches the Dec→Feb spread (+24 on the last
reads, +29 at Tuesday's settle). **Most likely `GC=F` rolled its front month
from Dec'26 to Feb'27 at ~08:30Z** (first notice for Dec is next week). Not
proven: two identical 3563.0 prints could also be one stale tick — the next
rows settle it (a series that stays ~25 above `@GC.1` is the roll).

## Why it matters

- `jamasp price` reported "GC 3563 (24h −1.65%)" and `predictions due`
  reported `window_high 3563.0 @08:36Z` — both mix contracts.
- The stance's **two-base tests** use the 21:59Z GC row against the prior
  day's row (today: Wed row ≤3504.1 vs Tue 3555.1, prediction `5902e369`).
  Across a roll that comparison is off by the spread (~29 points, more than
  half of the 51-point / 0.5-ATR threshold), so a line can fire or fail on a
  basis change alone.
- ATR, RSI, Bollinger and the `GC_CLOSE` day rows inherit the same step.

## What a fix needs

- Detect the roll (the contract Yahoo is serving, or a step equal to the
  calendar spread with CNBC `@GC.1` flat) and either record the contract on
  each `prices` row or back-adjust the series.
- Until then, analysis runs rebase by hand: prior-day comparator = that day's
  settle on the **same contract** (CNBC `@GC.3` prev-close field for Feb'27).

## Evidence

- `prices` rows 2026-11-25T08:05:59Z–08:51:11Z (GC): 3515.0, 3528.3, 3563.0,
  3563.0.
- CNBC quote extracts above, `--fresh`, 09:00Z–09:03Z.
