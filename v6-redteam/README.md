# V6 Red-Team Review

Red-team competitive review of V6 Option D for the Make.fun Token Launch
Radar bounty (`token-radar-01`, $1,325 reward, ends Mon Dec 14, 2026 17:00 WIB).
Follow-up to the Top 10 competitive gap analysis in `../bounty-radar/`.

## Conclusion

**NO EVIDENCE OF A REALISTIC PATH to Top 10.** V6 has no defensible path to
a Top-10 money-line rating before the deadline. The realistic upside of a
narrowly improved V6 is clearing the final screen (final-heat participation),
not the money line. See `V5_V6_FINAL_DECISION.md` — the selected scenario is
PREPARE NARROWLY IMPROVED V6 FOR USER REVIEW (confidence: Medium).

## Contents

- `V6_REDTEAM_FINAL_REPORT.md` — verified baseline, official judging criteria,
  V6 strengths, critical weaknesses, EV vs FARM analysis, model analysis,
  competitor comparison, experiment results, unknowns.
- `EV_FARM_RANKING_INVESTIGATION.md` — why top EV entries are SKIP, whether the
  current ranking is useful, whether two-axis ranking is more defensible.
- `MODEL_ROBUSTNESS_REPORT.md` — reproduced metrics, target definitions,
  temporal validation, calibration, sensitivity, limitations.
- `TOP10_COMPETITIVE_PATCH_PROPOSALS.md` — only changes with demonstrated
  potential to improve competition performance (patches proposed, not
  implemented).
- `V5_V6_FINAL_DECISION.md` — the single supported conclusion and the three
  scenarios evaluated.
- `REDTEAM_REPRODUCIBILITY.md` — source hashes, commands, scripts, experiment
  parameters, server utilization, results, limitations.

## Method

Public leaderboard data (Dec 8, 2026, no authentication), reproducible local
analysis of the frozen V6 dataset (197 rows), and independent validation on a
second machine. Every stored computation was reproduced exactly across three
independent implementations. No submission was made, no quota was used, and no
credentials were read for this review.

## Status

Research only. Nothing in this repository is a competition submission.

## Note on this public copy

Personal identifiers (author handle, submission IDs, server details,
unrelated-workload details) have been redacted from these reports. The
analysis, numbers, and conclusions are unchanged.
