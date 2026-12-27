# Good Enough, On Purpose

Decidir «ya basta» con números, umbral declarado antes de comparar y registro escrito.

Buy on Agensi: https://agensi.io/skills/good-enough-on-purpose-defensible-ship-it-anyway-calls

Your agent keeps iterating past the point of return — one more tweak, one more
benchmark, one more rewrite — while the honest answer was already on the table:
the gap is smaller than the bar you set for yourself. This is the protocol that
turns "ship it anyway" from a vibe into a call you can defend.

## The method (5 steps)

1. **Name the delta, with a number** (or the word "estimated") — the measured
   gap between ideal and actual: tokens/s, ms, % of quality retained, €/month.
2. **Declare the threshold BEFORE comparing** — one sentence: *"I will accept
   this if ___."* A bar written before the comparison cannot be moved to fit
   the result.
3. **Compare, and classify the form** — accept the trade (Form A) or decline
   the fix because it costs more than the gap is worth (Form B). If neither
   fits, you don't have a threshold decision — fix it.
4. **Log it in one line** — date, delta, threshold, form, decision. Three
   months later, "why are we still on the smaller model?" has a written answer.
5. **Attach a revisit trigger** — scale, cost, quality, or calendar. A call
   with no trigger is a permanent default wearing a temporary costume.

## A worked example: the branch that was good enough to merge

A feature branch works. It passes the suite, the demo looks right, and the
remaining gap is polish: a nicer animation, one more edge case, a refactor
only its author cares about. The temptation is to keep polishing while the
main line moves on without it.

- **Delta (estimated):** ~2 days of polish left; value to users ≈ unverifiable.
- **Threshold, declared before comparing:** *"Merge if the suite passes and
  the demo covers the happy path; polish continues on main if users notice."*
- **Compare:** the delta (2 days) is worth less than the cost of drift (the
  branch gets harder to merge every day). Form A — settled trade.
- **Decision:** merge it. The polish list becomes follow-up issues, not a
  reason to hold the branch hostage.
- **Revisit trigger:** if users report the missing edge case, or the suite
  drops below green on main, the polish gets scheduled.

Same facts, two versions: "merge when it's perfect" (no artifact, no date,
silent rot) vs. the call above — made on purpose, in writing, with an expiry.

## A smaller one: the experiment branch nobody should keep

A throwaway experiment branch — 14 files touched, a weekend of evenings — was
meant to die after answering one question. Keeping it costs more than it looks:
every rebase against main, every "wait, is this still useful?" review.

- **Delta:** ~6 hours sunk; the question is already answered.
- **Threshold:** *"Keep it only if it answers something main can't, within a week."*
- **Decision (Form B, decline to keep):** delete the branch. The answer goes
  in the log in one line; the code goes away.
- **Revisit trigger:** if the same question comes back, the experiment is
  cheap to redo — and now there's a written trail of what was learned.

Declining to keep is also a decision. The log is what stops the same
experiment from being rebuilt every quarter.

## What the packaged skill adds

This page is the showcase: the method and two examples. The Agensi pack ships
the system ready to run — the fill-in threshold card, the decision log, the
trigger catalog, a tiny comparison script, the full diagnostic table (when
this applies and when it must not), and the traps observed in the field.
Ship the branch; let the log remember why.

## Honest limits

- Not for safety-critical, medical, legal or financial-compliance calls —
  thresholds don't negotiate with regulators.
- Not for one-way doors (migrations, public launches, data deletion) — those
  get the full process, not a shortcut.
- Not a license to skip measurement: step 1 needs a number, or an honest
  estimate on the record.

## Credits

Distilled by jijoyo from a systematic audit of a public transcript corpus:
113 candidate detections, 91 confirmed as threshold decisions (80.5%;
verdict recorded November 2026). Patterns are abstracted; no channel or
transcript is named, and no third-party material is reproduced.
