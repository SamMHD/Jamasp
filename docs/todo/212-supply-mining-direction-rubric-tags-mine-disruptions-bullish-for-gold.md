---
id: 212
title: "The `supply_mining` direction rubric tags single-mine disruptions, silver-deficit and miner-equity stories bullish for gold — the theme fit's `negative:supply_mining` flag is now past 2σ"
status: open
opened: 2026-12-01
owner: unassigned
closed:
---

## What happened

The retro of 1 Dec 2026 (make-up for 29 Nov) read the theme fit's
`negative:supply_mining` flag as the retro skill §4.6 directs. The flag has
been carried since October under a condition — "≥2σ negative with gold not
down ≥2% on the week" — and that condition fired this period.

## Evidence

- `weight_fits`, fit `theme`, key `supply_mining`: β/se −1.78 (22 Nov),
  −2.02 (24 Nov), −1.93 (25 Nov), −2.09 (27–30 Nov; β −0.0294, se 0.0140,
  n=1404). Multiplier 0.25 (floor) throughout.
- Gold over the same week was up: GC row 3539.0 (20 Nov 21:59Z) → 3668.5
  (27 Nov 19:44Z), across the Dec→Feb roll (~16–30 pts, todo-210).
- `item_scores` where `theme='supply_mining'`: 971 rows — direction 0: 876,
  +1: 71, −1: 24. By month (+1 / −1 / all): Aug 12/2/95, Sep 22/6/266,
  Oct 17/8/299, Nov 20/8/293.
- The twelve most recent +1 rows (13–25 Nov): "Guinea gold mining crackdown
  leaves 10 dead" (×2 sources), "Pakistan halts gold mining…", "Barrick
  furloughs … Congo mine … Ebola" (×2), "Harmony reports a loss-of-life
  incident at Mponeng", "Silver poised for sixth consecutive yearly market
  deficit", "Silver miners struggle to close persistent supply gap" (×2),
  "Franco-Nevada's Record YTD Results Keeps Shares Flying High", "Miners
  drill more, but raise 28% less money", "US military pause clouds
  Ecuador's illegal mining fight".

## Reading

The sign is not inverted; the tag is non-neutral where it should be
neutral. A single-mine or single-country disruption has no 24-hour path to
the gold price, silver-deficit pieces are not gold supply, and miner-equity
or financing stories are not supply at all. A column that is neutral nine
times in ten and +1 three times in four when it speaks will fit negative in
any falling market.

## Suggested fix

In the scoring prompt that sets `item_scores.direction` (not located in
this run — grep `direction` under `jamasp/`): for `supply_mining`, default
to 0 unless the item reports an aggregate supply figure (WGC / USGS /
national output) or a disruption at a named top-tier producer large enough
to be quoted against annual mine supply; route silver-only and
miner-equity items to `other` or score them 0. Then re-fit and check the
flag. Related: todo-190 (the pooled, unwindowed fit), todo-004 (theme
vocabularies).


**Recurrence — retro 6 Dec 2026.** The theme fit still carries `negative:supply_mining`. β path from `weight_fits`: −0.0294 (29–30 Nov, se 0.0141, 2.1σ) → −0.0242 (1 Dec) → −0.0198 (2 Dec) → −0.0226 (3 Dec) → −0.0253 (4–5 Dec, se 0.0143, 1.77σ), 490 observations. Under 2σ since 1 Dec but the sign has not moved; multiplier on the 0.25 floor. Rubric unchanged, so nothing to re-test yet.

**Recurrence — retro 13 Dec 2026.** The theme fit still carries `negative:supply_mining`, the only negative theme column. β path from `weight_fits`: −0.0253 (5–6 Dec, se 0.0143) → −0.0254 (7 Dec) → −0.0251 (8 Dec) → −0.0243 (9 Dec) → −0.0223 (10 Dec) → −0.0208 (11–12 Dec, se 0.0137, 1.52σ), 532 observations, multiplier at the 0.25 floor throughout. The sign holds while the size drifts toward zero; the rubric is unchanged.


**Recurrence — retro 20 Dec 2026.** The theme fit still carries `negative:supply_mining`, the only negative theme column. β path from `weight_fits`: -0.0208 (12-12) → -0.0208 (12-13) → -0.0205 (12-14) → -0.0187 (12-15) → -0.0192 (12-16) → -0.0180 (12-17) → -0.0178 (12-18) → -0.0178 (12-19). Latest se 0.0134 = 1.33σ on 565 non-zero observations (fit n 1693), multiplier at the 0.25 floor. The sign has now held for four weekly reads while the size keeps drifting toward zero; the title's "past 2σ" no longer describes it (under 2σ since 1 Dec). Rubric unchanged, so there is still nothing to re-test — the item stays open on the sign, not the size.


**Recurrence — retro 27 Dec 2026.** The theme fit (26 Dec, n 1784) still carries `negative:supply_mining`: β −0.0179, se 0.0130 (−1.38σ) on 592 observations, multiplier at the 0.25 floor; daily fits 20–26 Dec ran −1.33 / −1.34 / −1.21 / −1.33 / −1.30 / −1.38 / −1.38σ. Fifth weekly read with the sign held and the size under 2σ; rubric unchanged, nothing new to re-test. New this week: a second flag, `negative:etf_flows`, appeared on the 24 Dec fit — β −0.0023, se 0.0130 (−0.18σ) on 49 observations, `fitted: false`, multiplier 1.0 (it was +0.23σ on 19–21 Dec). At that size it is a zero-crossing, not a direction finding; recorded here so the 3 Jan retro can see whether it persists before anyone opens a rubric item for it.
