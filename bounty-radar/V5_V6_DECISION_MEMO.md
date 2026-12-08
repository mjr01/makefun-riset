# DECISION MEMO — V5 vs V6, Make.fun Token Launch Radar (token-radar-01)

**Date:** 2026-12-08. **Deadline:** Mon 2026-12-14 17:00 WIB.
**Evidence base:** `TOP10_COMPETITIVE_GAP_REPORT.md`, `TOP10_IMPROVEMENT_BACKLOG.md`, `TOP10_6_DAY_EXECUTION_PLAN.md`, `scratch/QUANTITATIVE-FINDINGS.md`, `scratch/server-validation-results.md`.
**This memo authorises nothing.** It recommends a course of action. Submission requires a separate explicit user authorisation (SR-45), which is **not** given here.

---

## CONCLUSION: PREPARE V6 IMPROVEMENTS

**Exactly one conclusion, as required: PREPARE V6 IMPROVEMENTS.**

Not KEEP V5. Not V6 CANDIDATE FOR FINAL APPROVAL. Not DO NOT SUBMIT V6.

**What this means:** preparation work on V6 may proceed — the P0 decisions (prompt route, bundle hygiene) and the P1 fixes (disclosure accuracy, dashboard first-view) in the backlog — under the gated plan in `TOP10_6_DAY_EXECUTION_PLAN.md`, with a hard final decision deadline of **Sat Dec 12 17:00 WIB**. Submission is **not** approved by this memo. If any gate fails, V5 stands by default.

---

## 1. Why not KEEP V5

V5's expected prize is effectively zero, and it is falling:

- V5 is rated 0.916145, interval high 0.942928 — now **0.005738 below the fresh screen line** (0.948666) and 0.009504 below the money line (0.952432). Both lines rose ~0.0028 in 8 days.
- V5 fell from rank 4,146 (Nov 30) to rank **5,832** (Dec 8). The field moved, not V5's score.
- The readiness review's historical analysis found zero 12-match entries with interval high at or above the money line. V5's 12-0-0 run is structurally short of the line.
- Keeping V5 means accepting the deadline with an entry that is screened out. There is no competitive reason to prefer that outcome — only an execution reason (V6's path is blocked), and that reason is addressable by decisions, not by waiting.

KEEP V5 would be the right conclusion if V6 were shown to be worse than V5, or if its path were un-unblockable. Neither is established: V6's rating is unmeasurable (not measured-bad), and its path is blocked by *decisions*, several of which have a known available answer (the prompt-route replacement).

## 2. Why not V6 CANDIDATE FOR FINAL APPROVAL

A "candidate for final approval" conclusion requires establishing all 8 conditions below. They cannot be established today:

| # | Condition | Status |
|---|---|---|
| 1 | Material competitive advantage over V5 | **NOT established.** V6's rating is unmeasurable; nothing locally establishes it beats V5's 0.916145. The forward ranking V6's forward view reproduces *is* V5's ranking. |
| 2 | Evidence that the advantage is robust | **NOT established.** Reproducibility is proven (exact, twice); advantage is not. Walk-forward calibration is poor (slope 0.13–0.16). |
| 3 | No critical or high-severity unresolved defects | **PARTIAL.** No CRITICAL/HIGH on the model, data, dashboard, or dossier. But the submission path carries 4 BLOCKED + 3 NOT MET + 6 UNKNOWN items, including a structurally dead prompt route. |
| 4 | Reproducible final artifacts | **Established for the frozen V6** (byte-identical rebuilds, 0 mismatches). **Not established for any fixed version** — no fix has been made or re-audited yet. |
| 5 | Compliance with competition requirements | **NOT established.** Transcript gate 0/12 with valid evidence; usage rows 0; no bundle has ever passed `check --transcripts`. |
| 6 | Sufficient time for final verification | **Tight but possible** — only if P0 decisions land Dec 9 and the bundle proof passes Dec 10. |
| 7 | Current public competitive context | **Established.** Fresh leaderboard, lines, and field size verified Dec 8 (gap report §2–§3). |
| 8 | Explicit user approval | **NOT given.** SR-45 is outstanding, and the prompt-route replacement is undecided. |

2–3 of 8 conditions met. A "candidate for final approval" conclusion would be dishonest.

## 3. Why not DO NOT SUBMIT V6

"DO NOT SUBMIT V6" as a final verdict would close the only vehicle with any upside. V5 is screened out; V6 is unrated. The honest statement is narrower: **do not submit V6 as it stands today** (blocked path, unproven rating, known disclosure defects). That is already the memo's position — preparation is the path to *possibly* submitting, and the Dec-12 gate is where a final DO NOT SUBMIT would land if the gates fail. Issuing that verdict now, before the user has had the chance to make the decisions that unblock the path, would pre-empt the user's own decision rights and the mission's objective (maximise Top-10 probability).

## 4. Why PREPARE V6 IMPROVEMENTS is the supported conclusion

1. **V5's value is ~zero; V6's is unknown but non-zero.** Preparing V6 costs user decisions and (if it reaches submission) one quota slot. It is the only action available that can change the outcome from "screened out" to "rated".
2. **The improvements are real and bounded.** The P0 items unblock the submission path (without them V6 cannot be rated at all). The P1 items remove known, judge-verifiable defects (inaccurate disclosures, dashboard gaps, documentation errors). None of them claims to raise the judge score by a measurable amount — they remove penalties and unblock the rating.
3. **The risks are contained by gates.** Every step has a pass/fail checkpoint; any failure stops V6 preparation and V5 stands by default. No model change is proposed (all REJECT). No quota is consumed until SR-45 is given on Dec 12.
4. **The realistic upside is honestly bounded.** Even fully prepared, V6's most plausible good outcome is clearing the final screen (final-heat participation), not a Top-10 money-line rating — the gap analysis shows V6 needs ~4× the best observed iteration gain to reach the money line. The memo does not pretend otherwise.

## 5. What must happen before any submission (gates)

All of the following, in order. Failure at any gate = V5 stands.

1. **Dec 9, 17:00** — user decides the prompt-route replacement (IMP-01) + bundle hygiene (IMP-02) + byte budget (IMP-03). Any undecided item stops preparation.
2. **Dec 10, 13:00** — bundle proof: `check --transcripts` passes all mandatory gates with no BLOCKED item. Failure stops preparation.
3. **Dec 11, 17:00** — P1 fixes independently verified (fresh reviewer, suite re-run, byte check, screenshots).
4. **Dec 12, 17:00** — final readiness check against the 8 conditions in §2, with fresh leaderboard/quota figures. **SR-45 given explicitly by the user, or DO NOT SUBMIT.**
5. **Dec 13** — submission only if SR-45 was given. Receipt verified and filed. No submission on Dec 14.

## 6. What this memo does NOT claim

- No probability of Top-10 success is estimated. No data supports one.
- No claim that V6 will beat V5, clear the screen line, or reach the money line. The evidence cannot support any of those claims.
- No claim that the P1 fixes will raise the judge score. They remove known defects; their effect on the score is UNKNOWN.
- No authorisation to submit, upload a bundle, consume quota, read credentials, access `muse.db`, modify the frozen V6 branch, or create a V7. Each needs its own explicit user authorisation at the time.

## 7. Recommended next action

**User reads this memo and the backlog, then decides the P0 items on Dec 9** — above all the prompt-route replacement (IMP-01). That single decision determines whether V6 has any chance at all. Everything else in the plan is downstream of it.
