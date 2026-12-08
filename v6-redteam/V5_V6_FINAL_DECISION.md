# V5 vs V6 FINAL DECISION — Make.fun Token Launch Radar (token-radar-01)

**Date:** 2026-12-08. **Deadline:** Mon 2026-12-14 17:00 WIB.
**Evidence base:** `V6_REDTEAM_FINAL_REPORT.md`, `EV_FARM_RANKING_INVESTIGATION.md`, `MODEL_ROBUSTNESS_REPORT.md`, `TOP10_COMPETITIVE_PATCH_PROPOSALS.md`, `REDTEAM_REPRODUCIBILITY.md`, and the previous mission's `top10-gap-analysis/` (gap report, backlog, memo concluding PREPARE V6 IMPROVEMENTS).
**This memo authorises nothing.** It recommends a course of action. Implementation of any patch requires a separate explicit user authorisation; submission requires a separate explicit user authorisation (SR-45), which is **not** given here.

---

## CONCLUSION: PREPARE NARROWLY IMPROVED V6 FOR USER REVIEW

**Exactly one conclusion, as required: PREPARE NARROWLY IMPROVED V6 FOR USER REVIEW.**

Not KEEP V5. Not SUBMIT CURRENT V6 CANDIDATE FOR USER REVIEW.

**What this means:** prepare the narrow, evidence-backed presentation patches in `TOP10_COMPETITIVE_PATCH_PROPOSALS.md` (PATCH-01 two-axis first view, PATCH-02 screenshot order, PATCH-03 H1/KPI qualification, PATCH-04 disclosure fixes, PATCH-05 cover assets — PATCH-06/07 only if time allows) under the gated plan below, with a hard final decision deadline of **Sat Dec 12 17:00 WIB**. Submission is **not** approved by this memo. If any gate fails, V5 stands by default.

**What this does NOT mean:** it is not a Top-10 claim. The red-team verdict is NO EVIDENCE OF A REALISTIC PATH to Top 10 (see final report §0/§10). The realistic upside of a prepared V6 is clearing the final screen (final-heat participation), not a money-line rating. Preparing V6 is a bounded-cost attempt at a rated entry, not a prediction of success.

**Confidence in this recommendation: Medium.** The reasoning is evidence-backed, but the effect of the narrow patches on the judge score is unmeasurable locally, and the submission path (P-2 route, bundle proof) may still fail at the Dec 10 gate.

---

## 1. The three scenarios

### Scenario 1 — KEEP V5

- **Competitive strengths:** V5 is a known, rated entry (0.916145, 12-0-0). No Force_Last replacement risk. No further work, no quota spent, no decisions needed.
- **Main weaknesses:** V5 is screened out and falling — rank 5,832 → 6,050 in ~3.5 h on Dec 8; interval high 0.942928 is 0.005738 below the screen line and 0.009504 below the money line. Expected prize is effectively zero. Keeping V5 means accepting the deadline with an entry that cannot win anything.
- **Feasibility:** trivial — do nothing.
- **Risks:** none in execution; the risk is opportunity cost (a certain ~zero outcome).
- **Evidence quality:** HIGH for V5's position (fresh leaderboard API, Dec 8 13:24 UTC).
- **Recommendation:** NOT selected.

### Scenario 2 — SUBMIT CURRENT V6 CANDIDATE FOR USER REVIEW

- **Competitive strengths:** V6 is the most audited entry observable; computation exact (three independent reproductions, 0 mismatches); per-row evidence and contradiction handling are the best in the observable field; farm plans are literally concrete on every row.
- **Main weaknesses:** judge-visible structural contradictions, unfixed — the prevalence/forward split at criterion 2 (the judge's first differing criterion); top-10 EV all SKIP with first FARM at rank 39; FARM verdicts that lose money at the plan deposit (0 FARM rows under the identical rule at plan deposit); headline values ~12× smaller than the best-documented competitor's; modest validation (OOF AUC 0.7077 pooled, walk-forward slope 0.13–0.33) vs leaders' claimed .84/.80. Rating unmeasurable pre-submission; no evidence it beats V5's 0.916145.
- **Feasibility:** NOT feasible as stated — the submission path is blocked (16 blockers: P-2 `typed` structurally dead at bundle time, transcript gate 0/12, usage rows 0, SR-45 not given, kit 63 vs 85). "Submit current V6" cannot happen without the P0 decisions anyway, and putting an artifact with unfixed judge-visible contradictions forward as a submission candidate wastes the one review cycle on known defects.
- **Risks:** consumes a quota slot and the Force_Last replacement on an entry with no demonstrated advantage over V5; the contradictions are in the dossier text itself, so the judge will read them.
- **Evidence quality:** HIGH for the weaknesses (recomputed from the frozen board/dossier); the rating itself is NOT ASSESSABLE.
- **Recommendation:** NOT selected.

### Scenario 3 — PREPARE NARROWLY IMPROVED V6 FOR USER REVIEW

- **Competitive strengths:** keeps everything V6 does well (exact computation, per-row evidence, concrete farm plans, uncertainty treatment) and removes the judge-visible presentation defects that are cheap to fix: the EV-only hierarchy (two-axis first view), the screenshot order (filtered view 3rd), the misleading H1/KPI, the inaccurate disclosure sentences, the buried cover assets. Each patch is validatable before Dec 12 (re-screenshot, byte check, suite re-run, independent review).
- **Main weaknesses:** the patches are presentation-only — they do NOT fix the prevalence/forward split, FARM economics, modest validation, or the ~12× value-scale gap, all of which are structural. Their effect on the judge score is plausible but unmeasurable locally. The submission path still needs the P0 decisions and may fail at the Dec 10 bundle-proof gate.
- **Feasibility:** feasible IF the P0 decisions land Dec 9 and the bundle proof passes Dec 10. Tight but possible; the patch list is deliberately narrow (no model changes, no farm-rule changes, no new features) so the rebuild/re-audit fits the window.
- **Risks:** effort + one quota slot if submitted; the Force_Last replacement (mitigated: V5's prize value is ~zero once screened out, so the replacement risk is nearly zero in prize terms — the only thing lost is a known rating number, which has no monetary value once screened out); the patches could introduce new defects (mitigated by the Dec 11 independent verification gate).
- **Evidence quality:** HIGH for the defects addressed; NOT ASSESSABLE for the score effect.
- **Recommendation:** **SELECTED.**

---

## 2. Why not KEEP V5

KEEP V5 would be right if V6 were shown to be worse than V5, or if its path were un-unblockable. Neither is established: V6's rating is unmeasurable (not measured-bad), and its path is blocked by *decisions*, several of which have a known available answer (the prompt-route replacement). V5's expected prize is effectively zero and falling — keeping it accepts a certain ~zero outcome. The cost of preparing V6 is user decisions plus (if it reaches submission) one quota slot; the only action available that can change the outcome from "screened out" to "rated" is preparing V6. KEEP V5 is the right conclusion only if the user judges that cost too high for a screen-clearing lottery ticket — that is a legitimate judgement, but it is not what the evidence recommends, and it is not this memo's conclusion.

## 3. Why not SUBMIT CURRENT V6 CANDIDATE FOR USER REVIEW

"Submit current V6" as a candidate would put forward an artifact whose three critical weaknesses are visible in the dossier text the judge reads: the prevalence/forward split, the all-SKIP top-10, and FARM verdicts that lose money at the plan deposit. There is no evidence V6 beats V5, and the submission path is blocked regardless — the P0 decisions are needed before anything can be submitted at all. Recommending the current artifact as a candidate would spend the review cycle on known, fixable defects instead of fixing them first. The narrow patches exist precisely because they are cheap, validatable, and remove judge-visible defects; skipping them to submit as-is is not defensible.

## 4. Why PREPARE NARROWLY IMPROVED V6 is the supported conclusion

1. **V5's value is ~zero; V6's is unknown but non-zero.** Preparing V6 costs decisions and (if it reaches submission) one quota slot. It is the only action that can change the outcome from "screened out" to "rated".
2. **The improvements are real, bounded, and validatable.** The P0/P1 patches unblock the presentation (two-axis hierarchy, screenshot order, H1/KPI, disclosure accuracy, cover assets). None claims to raise the judge score by a measurable amount — they remove penalties and present the entry's two axes honestly. No model change is proposed (all REJECT). No quota is consumed until SR-45 is given on Dec 12.
3. **The risks are contained by gates.** Every step has a pass/fail checkpoint; any failure stops V6 preparation and V5 stands by default.
4. **The realistic upside is honestly bounded.** Even fully prepared, V6's most plausible good outcome is clearing the final screen (final-heat participation), not a Top-10 money-line rating — the gap analysis shows V6 needs ~4× the best observed iteration gain to reach the money line, and this red-team found no evidence of a realistic Top-10 path. The memo does not pretend otherwise.
5. **This conclusion is a reassessment, not a repeat.** The previous mission's memo also concluded PREPARE V6 IMPROVEMENTS, but this red-team reached it after challenging the premise: it corrected the prior mission's model numbers (OOF/WF slope provenance), found the FARM-at-plan-deposit defect is worse than previously stated (0 FARM, not just 37/38 losing money), ruled out every model change, and narrowed the patch list to presentation-only. The conclusion survives the challenge; the scope is smaller and the Top-10 claim is withdrawn.

## 5. What must happen before any submission (gates)

All of the following, in order. Failure at any gate = V5 stands.

1. **Dec 9, 17:00** — user decides the prompt-route replacement (IMP-01) + bundle hygiene (IMP-02) + byte budget (IMP-03), AND authorises the narrow patches (PATCH-01–05). Any undecided item stops preparation.
2. **Dec 10, 13:00** — bundle proof: `check --transcripts` passes all mandatory gates with no BLOCKED item, on the patched tree. Failure stops preparation.
3. **Dec 11, 17:00** — P0/P1 patches independently verified (fresh reviewer, suite re-run, byte check, screenshots viewed, two-axis mock compared against the shipped first view).
4. **Dec 12, 17:00** — final readiness check against the 8 submission conditions (material advantage over V5 — NOT established, and must be stated as such; robustness; no critical defects; reproducible artifacts; compliance; time; competitive context; user approval). **SR-45 given explicitly by the user, or DO NOT SUBMIT.**
5. **Dec 13** — submission only if SR-45 was given. Receipt verified and filed. No submission on Dec 14.

## 6. What this memo does NOT claim

- No probability of Top-10 success is estimated. No data supports one.
- No claim that V6 will beat V5, clear the screen line, or reach the money line. The evidence cannot support any of those claims.
- No claim that the narrow patches will raise the judge score. They remove known defects; their effect on the score is UNKNOWN.
- No authorisation to implement patches, upload a bundle, consume quota, read credentials, access `muse.db`, modify the frozen V6 branch, or create a V7. Each needs its own explicit user authorisation at the time.

## 7. Recommended next action

**User reads this memo and the patch proposals, then decides on Dec 9** — above all the prompt-route replacement (IMP-01) and the narrow patches (PATCH-01–05). The prompt-route decision determines whether V6 has any chance at all; the patch decision determines whether the chance is taken with the presentation defects fixed or not. Everything else in the plan is downstream of those two decisions.
