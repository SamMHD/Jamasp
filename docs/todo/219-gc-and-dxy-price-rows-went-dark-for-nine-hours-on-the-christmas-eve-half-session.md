---
id: 219
title: "GC and DX-Y.NYB price rows went dark 04:36Z–14:20Z on Thu 24 Dec 2026 while USDJPY and BTC kept printing — the session high fell inside the hole and nothing flagged it"
status: open
opened: 2026-12-25
owner: unassigned
closed:
---

## What happened

The Fri 25 Dec 2026 brief counted `prices` rows per symbol per day
(`select ts from prices where symbol=? and ts like '2026-12-24%'`):

| symbol | Tue 22 Dec | Wed 23 Dec | Thu 24 Dec | Thu hours present (UTC) |
|---|---|---|---|---|
| `GC` | 90 | 87 | **33** | 00–04, 14–18 |
| `DX-Y.NYB` | 23 | 22 | **10** | 01–04, 14–18 |
| `USDJPY` | 24 | 23 | 22 | all but 08, 12, 22 |
| `BTC-USD` | 24 | 23 | 23 | all but 13 |

`GC` has no row between 04:36Z and 14:20Z; `DX-Y.NYB` none between 04:xxZ and
14:xxZ. The ingest timer itself ran (the other symbols printed, and the eight
scans all finished `ok`), so the two symbols failed or returned nothing for
~9.7 hours without a warning in `jamasp inbox`, `jamasp price` or the desk
chat. `GC_CLOSE` rows at 08:45Z (3670.0) and 14:45Z (3659.5) show the market
was trading.

## Why it matters

Thursday's high — 3,677.60 on the CNBC `@GC.1` Day High field, a rejection
4–8 points under the stance's 3680–3686 resistance — printed inside the hole;
the table's own Thursday high is 3661.1. `predictions due --open` computes
`window_high` / `window_low` from this table, and the brief skill tells every
run to take the status of a live level claim from those fields rather than
from memory (13 Aug). A level claim whose trigger sat at 3670–3680 would have
been reported untagged by the table on a day it was tagged. The scan alert
bounds (3545 / 3740) are read from the same rows.

The cause is unread: a Yahoo outage for the two futures/index symbols on a
holiday-thinned day, a throttle ("7 within interval" in the ingest summary),
or a silent exception per symbol are all possible.

## Options

- Have the price ingest log a per-symbol failure and surface it the way
  source errors already are (the inbox header's "possible coverage gap"
  line), with a threshold such as "no `GC` row for > 60 min while the market
  is open".
- Make `predictions due --open` print the largest gap between rows inside
  each claim's window, so a run can see that `window_high` is blind.
- Backfill intraday `GC` rows from the bars the `bars backfill` command
  already fetches, when a hole is detected.


**Addendum — retro 27 Dec 2026: a GC row landed after the run that scored on "the last row".** `select ts, value from prices where symbol='GC' and ts>='2026-12-24T17:30'` at 16:02Z Sun returns 17:36:11Z 3646.6, 18:00:00Z 3647.5 **and 18:44:57Z 3646.7**. The Fri 25 Dec brief scored `87ceadf4` on "last GC row <=18:45Z = 18:00:00Z 3647.5" and the stance carried 3647.5 as Monday's row comparator through the closure; the 18:44:57Z row was not in the table at that read. The score is unaffected (band 3499–3784) and the gap is 0.8 pt, but a run cannot tell a late-landed row from one it overlooked. `DX-Y.NYB` likewise has a 23:04:34Z row (106.124) after the 18:00Z 106.064. Ask: record an ingest timestamp on `prices` rows (or log backfilled rows) so a scorer can say "last row as of <read time>" and a later run can see what arrived afterwards.
