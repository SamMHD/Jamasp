---
id: 215
title: Concurrent `predictions score` calls lose updates — the brief reported eight scores, four never landed in predictions.jsonl
status: open
opened: 2026-12-07
owner: unassigned
closed:
---

## Problem

`jamasp/predictions.py` `score()` and `add()` are an unlocked
read-modify-write of the whole file: `load()` → mutate one entry →
`_dump()` via `Path.write_text`. Two calls that overlap each read the same
snapshot and the later writer silently erases the earlier one's change. Every
call still prints `scored <id> hit` and exits 0, so the caller cannot tell.

## Evidence (Mon 7 Dec 2026)

The 03:00Z brief scored eight predictions and wrote "eight scored today, all
HIT … Lifetime 274/50/11" into `state/stance.md` and the report. At the
05:00Z scan `predictions due --open` still listed four of them unscored
(`630b02f3`, `937f59cd`, `5fff9625`, `9924a027`); the file held 270 hits and
14 open, not 274 and 10.

- The four that survived (`675347d8`, `5b110607`, `9a6b9ff7`, `2da5819a`)
  carry `scored_at` 03:34:03Z–03:34:04Z — four `uv run` invocations inside
  about one second, which is only possible if they ran at the same time.
- The losses interleave with the survivors in report order (1, 2, 5, 6 lost;
  3, 4, 7, 8 kept) — not a cut-off run.
- `score()` has no maturity gate, so maturity is not the cause.
- The six `add` calls that followed (03:35:04Z–03:35:09Z, about a second
  apart) all landed.

The brief's invocation was not observed; concurrency is inferred from the
timestamps and the code.

## Repair already done

The 05:00Z scan recorded the brief's four published verdicts one call at a
time (notes cite this item). The file now reads 274/50/11 with 10 open and
`predictions due` prints 0, matching the stance.

## Fix options

1. Take an exclusive `fcntl.flock` around load → dump in `add()` and
   `score()`, and write through a temp file + `os.replace`.
2. Let `predictions score` take several `ID:outcome` pairs in one call, so a
   batch is one write.
3. Until then, the brief / retro / deepdive skills should say: score
   sequentially in a single shell call, then confirm `predictions due` shows
   0 matured before writing a tally into the stance.

Check whether `wakeup add` and other JSONL/YAML state writers share the
pattern.
