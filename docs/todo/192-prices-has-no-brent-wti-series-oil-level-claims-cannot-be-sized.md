---
id: 192
title: "`prices` carries no Brent or WTI series — oil-level claims cannot run the rule-20 distance test (instrument ATR × √days) from the tool, and every oil settle is a hand read of CNBC quote pages"
status: open
opened: 2026-09-27
owner: unassigned
closed:
---

## Problem

`select distinct symbol from prices` (27 Sep 2026) returns 30 symbols:
GC and its technicals, BTC, DFII10, DTWEXBGS, DX-Y.NYB, SGE_AU_CNY_G,
USDJPY, XAU_AM/PM, ^GSPC, ^GVZ, ^TNX. **No oil.** Brent and WTI levels
reach every run by hand — `jamasp extract --fresh` on CNBC `/quotes/@LCO.1`
and `/quotes/@CL.1` — and no ATR, no settle history, no forward-return
column exists for either.

Meanwhile the September 2026 regime chain is oil → 2y → DXY → gold
(playbook rule 22), the stance's flip conditions are written on Brent
settles (±2%, ±3%, ≥110), and the prediction ledger carries oil-level
claims (`b3adcf1e`, `65cd057e`, `f7a0c23d`, `a270f3f1`, `9e1829f8`).

## Why it matters

- **`f7a0c23d` (24 Sep MISS)** — "no Brent settle ≥103 Wed–Fri" was written
  at 0.55 with 4.3% of room over three sessions. Brent had printed ≥4%
  single-session moves repeatedly since 30 Aug, so the line sat inside one
  expected range. Playbook rule 20 (rewritten 27 Sep) now demands the
  distance test on the instrument's own ATR — and the tool cannot compute
  Brent's ATR, so the rule is applied from memory or not at all.
- The weights pipeline (`bars`, `signals`, the technical fit) is GC-only by
  design; that is fine. But the *fundamental* chain's first link has no
  row anywhere, so a non-transmission claim ("on the first oil-UP settle…")
  is scored by reading a CNBC page next morning and typing the number into
  the note. The 22 Sep and 26 Sep briefs both lost a line to "Brent settle
  per relay, CNBC prev close disagrees by 0.3".
- `jamasp price` deltas (24h/7d) are the brief's first paragraph for every
  other driver; oil, the driver, is absent from it.

## Fix

1. Add `BRENT` and `WTI` (front-month) to the price ingest with the same
   cadence as `DX-Y.NYB`/`^TNX` — Yahoo `BZ=F` / `CL=F` if the existing
   Yahoo path serves them (check the `730d` hourly-pull failure in
   todo-012 first), else a CNBC-quote scrape at the settle hour. A daily
   close row (`BRENT_CLOSE`, like `GC_CLOSE`) is enough; intraday is a
   bonus.
2. Compute `BRENT_ATR14` alongside `GC_ATR14` so rule 20's distance test
   is one line in the brief.
3. Label the basis (Yahoo close vs ICE settle) in the row or the symbol
   name — rule 17 needs one named basis, and the ICE settle is not the
   Yahoo 20:00Z print.

## Done when

- `uv run jamasp price` prints `BRENT` and `BRENT_ATR14` (and WTI) with
  24h/7d deltas.
- A brief can write "Brent line X is N× the three-session expected range"
  from the tool.
- `reports/` no longer carries "CNBC @LCO.1 prev close read the next
  morning" as the basis for oil claims.

## Related

- `state/playbook.md` rules 5, 17, 20, 22 (27 Sep 2026).
- `docs/todo/012` — the Yahoo hourly pull failure mode to avoid.
- `docs/todo/187` — GC_CLOSE is the Globex running value, not the settle;
  the same labelling question applies here.
- Memory note: CNBC `@LCO.1` / `@CL.1` with `--fresh` give live oil levels.

## Update 2026-10-25 (retro) — scope widened to the 2y

`prices` has no US 2y (or 30y) series either: `^TNX` is the 10y, and the 2y
close every brief and chain test runs on is a hand read of CNBC
`/quotes/US2Y`. The cost landed this week: `ddf6e395` (2y close Tue 27 Oct
inside 4.68–4.92, 0.6, written Thu 22 Oct 03:40Z) was sized on a "~5bp
daily ATR" quoted from memory and went offside fourteen hours later on a
19bp session (4.823 → 4.635) — the measured record already held an 8.7bp
four-session move (13–16 Oct). Playbook rule 7 (25 Oct) now requires a
chain-input band to be sized on the input's 10-session realized range, and
that measurement is impossible from the tool for the 2y, Brent, WTI or the
30y. Ask: a `US2Y` daily close row (and ideally `US30Y`) beside the
`BRENT`/`WTI` ask above, with a 10-session realized range the brief can
print — same cadence and basis-labelling as `^TNX`. Source: the CNBC quote
page already extracts; Yahoo `^IRX`/`2YY=F` are alternatives if the Yahoo
path is alive (todo-012).

## Update 2026-11-01 (retro)

`ddf6e395` closed HIT inside 4.68–4.92 after the 25 Oct rule-7 resize to the measured 2y range; `7d5c839b` (USDJPY 156.20–158.70) was sized on a hand-read 10-session range and HIT. Both measurements were manual. New wrinkle: Brent Dec expired 30 Oct at 117.64 with Jan at 113.43 — the Sat brief now names "Brent Jan = the oil basis" by hand; a `BRENT` series needs roll handling (front-month label in the row) or the week's oil comparator jumps 4 dollars on expiry day.

## Update 2026-11-08 (retro)

`d5d5d159` (Brent Jan reopen ABOVE 113.43, MISS) and `6d0e9898` (Brent Jan settle BELOW 109.4, HIT) were both written and scored on hand-read CNBC `@LCO.1 --fresh` quotes; a Brent series with an ATR would have sized the reopen claim's room (3.3 to the drain line, under half a daily range) and rule 20 would have refused it.

## Update 2026-12-01 (retro)

The stance's kinetic +5 line carried a Brent tape leg ("settle UP ≥0.5% at
the first close after the first print"). For the Jazan refinery fire
(26 Nov) it could not be applied on the day: Thu 26 / Fri 27 Nov Brent
settles are in no table and no relay wrap ran over the US holiday. Catch-up
#85 judged the leg from endpoints across the Jan→Feb roll and got the sign
wrong; the backlog read corrected it from intraday levels in press copy
(91.41 → 94.61 → 95.3–97). Playbook rules 18 and 23 now say "not applied"
and "name both contracts"; a series would remove the need.

**Recurrence — retro 13 Dec 2026.** A second cost of having no oil series: the CNBC `@LCO.1` field's roll time is not stable. At the 03:30Z Saturday read on 12 Dec it HAD rolled (Last = Prev Close = 84.77, Open/High/Low 0.00) while `@GC.1` had not, contrary to the note in claim `7684fada`. Playbook rule 17 now carries a clause for it ("Last, else Prev Close when the session fields are zero"); a stored Brent settle row would remove the clause. See also todo-216 (the same gap for the US 2y close).
