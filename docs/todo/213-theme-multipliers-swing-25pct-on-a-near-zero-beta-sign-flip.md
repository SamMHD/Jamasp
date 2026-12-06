---
id: 213
title: "Published theme multipliers swing ~25% day to day on unchanged betas — the swing tracks the sign of `other`'s near-zero β"
status: open
opened: 2026-12-06
owner: unassigned
closed:
---

## What happened

The retro of 6 Dec 2026 read the `weight_fits` history for the theme fit
(retro skill §4.6). Geopolitics' β was 0.0430 / 0.0435 / 0.0442 / 0.0430 on
1 / 2 / 3 / 4 Dec — a 3% range — while its published multiplier went
1.675 → 2.080 → 1.641 → 2.000. `rates_dollar` moved in step (1.061 → 1.372
→ 1.190 → 1.466 on β 0.0272 → 0.0287 → 0.0320 → 0.0315). On the same four
days `other`'s β was −0.0010, +0.0001, −0.0017, +0.0031 (se ~0.014, i.e.
zero): the two days it was positive are the two days every other
multiplier is ~25% higher.

## Reading (inference, not confirmed in code)

The renormalisation appears to treat a column differently by the SIGN of
its β — a column at +0.0001 enters the normalising base, one at −0.0010
does not — so a noise-level sign flip on a β that is statistically zero
re-scales every published multiplier. Nobody has read
`jamasp weights fit`'s normalisation to confirm this; the evidence is the
table above.

## What to do

Read the normalisation step and confirm or refute the mechanism. If
confirmed: gate inclusion on significance (|β| ≥ k·se) rather than sign,
or smooth the published multiplier across fits, so the maps do not jump
25% on nothing. Related: todo-190 (pooled, unwindowed fit), todo-212.
