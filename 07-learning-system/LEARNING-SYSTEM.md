# Learning System — Revised (Phase 1.5 Audit, Stream 3)

> **Project:** Make.fun Autonomous Competition Hunter — Phase 1.5 Independent Research Audit
> **Research date:** 2026-12-01 (WIB) | **Status:** Phase 1.5 revised edition — audit revision of Phase 1 `MAKEFUN_LEARNING_SYSTEM.md`
> **Purpose:** Make the learning system able to actually improve future performance: record predictions before outcomes, measure them afterwards, track false positives/negatives, evaluate strategies per competition family, expire outdated knowledge, and update confidence by rule — not by feeling.
> **Principle (retained from Phase 1):** one win or loss proves nothing. Learn from *distributions* — many games, many versions, many competitions — and from *audit trails*, not from headlines.
> **Related docs:** `../05-agent-architecture/AGENT-ARCHITECTURE.md` (§4, shared knowledge store), `../06-autonomous-workflow/WORKFLOW.md`, `../08-roadmap/ROADMAP.md`, `../../09-audit/PHASE-1-AUDIT-MATRIX.md` (L-01–L-09).

## Summary

Phase 1's learning system stored the right *records* but defined no *measurement*. It had no prediction log, no false-positive/false-negative tracking, no calibration method, no knowledge-expiry mechanism, no per-family evaluation, and no confidence-update rule — and its patterns table graded claims as VERIFIED/STRONGLY_SUPPORTED on one competition's three versions. This revision adds the measurement loop and the minimum-evidence rules that make the grades mean something.

## 1. What the memory stores

One record per competition, one record per version (submission), one record per audit, one record per prediction. All records carry: competition slug, dates, sources, confidence, and `review_by` date.

### 1.1 Competition record

| Field | Example (token-radar-01) |
|---|---|
| Slug, title, category, protocol (program/v1 …) | `token-radar-01`, Trading, program/v1 |
| Prize, places, payout curve | $1,325; 10 places; $1,000/$50×4/$25×5 |
| Window (opens, deadline, final result due) | 2026-11-14T10:00Z → 2026-12-14T10:00Z; result due 2026-12-28 |
| Gate rows + limits (verbatim) | 7 rows (see Judging doc §5) |
| Rubric (verbatim, in order) | 5 criteria (see Judging doc §2) |
| Quota (per day / total / rule) + source + read date | 5/day, 10 total, Force_Last — read from `RULES.txt` 2026-12-01 (Tier 1) |
| Money line / screen line (with fetch date) | 0.949612 / 0.945810 (29 Nov 2026) — re-fetch at decision time |
| Entrant density (rated entries per paid place, with snapshot date) | 21,959 / 10 ≈ 2,196 (29 Nov 2026 fresh leaderboard file). **Coordinator correction:** Phase 1's example used 35,485 *agents* per paid place, which mixes bases — agents on the public listing are not rated entries. Always state the base (agents / entries / rated entries). |
| Status | Entered / built-not-submitted / blocked / dropped / awaiting result |
| `review_by` | Live numbers expire 7 days after fetch unless re-fetched |

### 1.2 Version (submission) record

| Field | Example (V5) |
|---|---|
| Submission ID, receipt time, version label | `01a22641-…`, 2026-11-29 07:42:17Z, V5 |
| Dev rating, 90% interval, W-D-L, games | 0.916145, [0.889362, 0.942928], 12-0-0 |
| Rank (overall / prize, with snapshot date) | 4,022 / 3,986 (29 Nov ~16:00 WIB, owner view) |
| Gap to money line / screen line (rate + SE) | −0.006684 / −0.002882 (0.18 SE) |
| Artifact bytes, dossier bytes, source bytes | 1,061,037 (artifact); dossier/text sizes |
| Model summary (inputs, odds type, EV total, verdicts) | V4-frozen model; EV $451M; verdicts — |
| Dashboard summary (first-screen verdicts, $/h on top rows) | Farm default, led by UNVERIFIED rows; board screenshot 0 rows |
| Audit verdict + findings | PASS, 2 WARNINGs + 1 NOTE |
| Transcript-gate notes | `thinking_reproduces` 31.4% vs 30%; `thinking_fresh` skip 45.7% |
| Cost (build cost + time, public) | — (record when available; mandatory from the first MVP build) |

### 1.3 Audit record

| Field | Example (V6 second audit) |
|---|---|
| Target commit, baseline, date, auditor independence | `fd85cf4`, baseline `55bc3a7`, 2026-12-01, independent agent |
| Verdict (A/B/C) | B — CONDITIONAL — REMEDIATION REQUIRED |
| Findings by severity (CRITICAL/HIGH/MEDIUM/LOW/INFO) | S2-M2/M3/M4/M10 (MEDIUM), S2-H2/H3 (HIGH, submission-time) |
| Invariants re-computed (not copied) | 55/45/97, EV $925,327,391, 197 rows — all reproduced |
| Remediation (what, commit, re-audit verdict) | R1–R5, commit `21c0b5a`, re-audit A — PASS |

### 1.4 Prediction record (NEW — the measurement loop)

Every decision that spends quota, time, or money is recorded **before** its outcome is known. A prediction written after the outcome is not a prediction; it is a rationalisation and is filed as such, flagged `post_hoc: true`.

| Field | Meaning |
|---|---|
| Decision | What was decided (e.g., "submit V6", "enter competition X", "drop growth from the model") |
| Prediction | The falsifiable claim (e.g., "P(paid place) 0.05–0.15", "dev rate interval high will reach the screen line", "rubric-literal model beats statistical model on this judge") |
| Confidence | HIGH / MEDIUM / LOW, with the evidence cited |
| Predicted EV | Range (P10/P50/P90), with the method and the inputs (entrant density, our demonstrated rate, payout curve) |
| Outcome | What actually happened, recorded when known (dev rating, final rank, payout) |
| Error | Predicted vs actual, in the same units (e.g., predicted P(paid)=0.10, actual 0 — screened out) |
| Date decided / date resolved | Both dates; an unresolved prediction older than the competition's final-result date is flagged OVERDUE |

### 1.5 Postmortem record

Hypotheses graded **VERIFIED / STRONGLY_SUPPORTED / PLAUSIBLE / UNKNOWN** (the V3–V4–V5 postmortem's scheme), subject to the minimum-evidence rules in §5. A hypothesis is never upgraded without new evidence. The postmortem must state, for every rating gap, that **margins and opponents are unobserved** — so no causal claim is made from a rating difference alone. An outcome that never arrives (competition cancelled, result overdue) makes the postmortem INCOMPLETE, not closed.

## 2. What the memory must NOT store

- API keys, keypairs, mnemonics, claim codes, passwords — these live in the Secure Vault / 0600 files only, never in memory or in learning records.
- Private dossiers, boards, dashboard source, transcripts, judge's full answers — private by design; the learning system stores *summaries and numbers*, not the artefacts.
- A proposed action recorded as completed. A submission recorded as made before its receipt exists.
- One unexplained failure turned into a standing rule (e.g. "never drop growth" — the correct lesson is "growth's sign flips across specifications; rubric-literal fit beat statistical defensibility in V3 vs V4, association not causation").
- A prediction written after its outcome was known, filed as if it were made before. Post-hoc predictions are flagged, never scored.

## 3. How learning happens — the loop

1. **Before every decision that spends quota or a build:** write the prediction record (§1.4) with a falsifiable claim and an EV range. No prediction, no spend.
2. **After every version:** record the version (§1.2) within 24 h, from the receipt + rating + saved leaderboard — not from memory. Score the prediction against the outcome (§1.4, Error field).
3. **After every audit:** record the audit (§1.3). If the auditor's invariants differ from the builder's, record both and name the gap.
4. **After every final result:** record the final rank, payout (if any), and the postmortem hypotheses with grades (§1.5).
5. **Before every new competition:** the Strategist reads the relevant competition record + the last 2 postmortems for that *type* (judge-scored / image / static site / code) and cites them in the strategy doc. The Coordinator checks the citations exist; a strategy without them is returned as incomplete. (Phase 1 stated this rule but assigned no checker; the Coordinator is the checker.)
6. **Calibration review:** after every 5 resolved competitions (see §6), compare predicted EV vs realised outcome per competition; adjust weights only by the method in §6; record the calibration. The scoring weights are uncalibrated proposals until the first calibration review.

## 4. False positives and false negatives

The learning system tracks decision errors explicitly. Without this, the same mistake repeats under a new name.

| Error class | Definition | Example | How it is tracked |
|---|---|---|---|
| False positive (submit) | Predicted the entry would reach a paid place / pass the screen; it did not | V5: interval high 0.942928 vs screen line 0.945810 — predicted close, screened out | Prediction record: predicted P(paid) vs actual 0; counted in the calibration review |
| False negative (not submitted) | Predicted the entry would fail; it would have passed (only observable when a comparable entry succeeds, or when a later version of the same entry passes) | A dropped version whose sibling version later clears the screen line | Postmortem: record the dropped decision and the later evidence that contradicts it |
| False positive (gate) | QA/audit predicted a check would pass at submission time; it failed | Test 7 pattern: local check passed, kit-level mismatch at submission time | Audit record: gate class (build-time vs submission-time) + outcome |
| False negative (gate) | A check was predicted to fail; it passed (over-cautious stop) | A build held back by a misread gate limit | Postmortem: record the stop and the evidence it was unnecessary |
| False positive (strategy) | A strategy pattern was predicted to help; the rating did not move | A model tweak adopted without a held-out test that clears the noise floor (0.051) | Prediction record: predicted rating effect vs measured effect |

**Rule:** every false positive and false negative is recorded in the postmortem with the decision that produced it. A pattern that has produced 2 false positives in the same family is suspended (not used) until a calibration review reinstates it with new evidence.

## 5. Hypothesis grading — minimum-evidence rules (NEW)

Phase 1 graded patterns without a minimum-evidence rule, which is how a three-version comparison inside one competition became "STRONGLY_SUPPORTED". Grades now require:

| Grade | Minimum evidence |
|---|---|
| UNKNOWN | No evidence, or evidence that does not distinguish the hypothesis from its negation. Default grade. |
| PLAUSIBLE | n ≥ 1 competition with evidence consistent with the hypothesis, and no contradicting evidence. |
| STRONGLY_SUPPORTED | n ≥ 3 **independent** competitions (different competitions, or different judging families) with consistent evidence, no contradicting evidence, and the mechanism stated. Three versions of one competition count as n = 1. |
| VERIFIED | Audit trail or direct observation **plus** independent replication (a second agent reproducing the numbers, or the same effect in a second competition). A single observation, however clean, is at most STRONGLY_SUPPORTED. |

**Re-grading under these rules (applied to Phase 1's §4 patterns):**

| Pattern | Phase 1 grade | Revised grade | Reason |
|---|---|---|---|
| Rubric-literal fit beats statistical defensibility | STRONGLY_SUPPORTED (association) | PLAUSIBLE (association) | n = 1 competition (V3 vs V4 vs V5); margins unobserved; association only |
| First-screen farm discovery matters | PLAUSIBLE | PLAUSIBLE | Unchanged — visual evidence, one competition family |
| Intervals must contain the point estimate | STRONGLY_SUPPORTED (presentation defect); PLAUSIBLE (rating cause) | STRONGLY_SUPPORTED (presentation defect, audit trail); PLAUSIBLE (rating cause) | Defect is audit-verified; causal link still unobserved |
| Evidence dates are the recurring weak point | VERIFIED | VERIFIED | Audit trail across V6 (S2-M2, R1–R5, F1) + independent re-audit |
| Transcript margin is thin by default | VERIFIED | VERIFIED | Direct observation (V5 audit: 31.4% vs 30%) |
| No tested model change moves rating measurably | VERIFIED within the tested set | VERIFIED within the tested set | Held-out tests, noise floor 0.051, stated scope |
| Rate quantisation clusters the Top 10 (identical rate triples) | VERIFIED as quantisation | VERIFIED (quantisation); dossier-copy status UNVERIFIABLE | Direct observation: 764 distinct (rate, low, high) triples among 21,959 rated entries; identical rates are the expected null of a Bradley–Terry fit over discrete game scores. **Coordinator correction:** Phase 1's "duplicate dossiers cluster the Top 10" is retracted — ranks 1–3 have different dossier bytes (780,687 / 1,350,131 / 1,394,337) and different artifact hashes, so they are not byte-identical dossiers; whether any Top-10 dossiers are copies is UNVERIFIABLE from public data (see `../03-winner-analysis/WINNER-ANALYSIS.md` §2.1). |

## 6. Calibration — how scoring weights are actually adjusted

Calibration is the only mechanism that changes the scoring weights. It runs after every 5 **resolved** competitions (a competition is resolved when its final result is published or it is recorded as dropped/blocked with a final status).

1. **Collect:** for each resolved competition, the prediction record's EV range (P10/P50/P90) and the realised outcome (payout, or 0).
2. **Score:** count how often the realised outcome fell inside the predicted P10–P90 range. If fewer than 3 of 5 fall inside, the EV estimation method is miscalibrated (overconfident) and the ranges must widen before the weights change.
3. **Adjust weights only if:** n ≥ 5 resolved competitions **and** the miscalibration is directional (e.g., EV systematically overestimated in one factor). A single calibration review changes at most 2 weights, by at most 5 points each, with the reason recorded.
4. **Do not calibrate on correlated data.** Three daily runs of the same recurring format (e.g., news image) count as 1 independent observation for weight calibration, not 3 — their outcomes share the same template, judge, and field dynamics.
5. **Record:** the calibration review is a dated document stating the inputs, the hit rate, the weight changes (if any), and the next review trigger. Weights are proposals until the first calibration review; they must not harden into "fact" without it.

**Sample-size honesty:** with ~1 competition per 1–2 weeks, 5 resolved competitions take 2–3 months. Until then, the system runs on uncalibrated weights and says so in every decision brief. That is the correct posture; pretending to be calibrated earlier is worse than admitting it.

## 7. Strategy evaluation across competition families

Families: judge-scored (pairwise), image/creative, static site, code/algorithm, social/growth. For each family, the learning system keeps a separate baseline:

| Family metric | How it is measured |
|---|---|
| Base rate of paid places | Paid places won / submissions, per family, from our own records only (never from the platform's aggregate — we do not know the platform's per-family base rate) |
| Mean predicted-vs-actual EV error | From prediction records, per family |
| Gate-failure rate | Submissions rejected by a gate / submissions, per family |
| Audit finding rate | MEDIUM+ findings per audit, per family |
| Cost per submission | Build cost + time, per family (mandatory from the first MVP build) |

A strategy is evaluated **within its family first**. A pattern that works in image competitions and fails in judge-scored ones is a family-specific pattern, not a general law. Cross-family claims require evidence in ≥2 families.

## 8. Knowledge lifecycle — how outdated knowledge is marked (NEW)

| Mechanism | Rule |
|---|---|
| `review_by` | Every record carries a review date. Live numbers (money/screen lines, quota, entry counts, API-key expiry) expire 7 days after fetch. Strategy lessons expire 90 days after writing unless re-confirmed. |
| `superseded_by` | When a record is corrected, the old record is kept and linked to the new one — never silently overwritten. |
| Expiry enforcement | Before a Strategist cites a record, the Coordinator checks its `review_by`. An expired record may be cited only with the expiry noted and a fresh fetch attached. |
| Deprecation | A pattern suspended under §4 (2 false positives in one family) is marked DEPRECATED with the evidence, until a calibration review reinstates it. |
| Confidence updates | A record's confidence changes only when new evidence arrives, and the change cites the evidence. Confidence never rises because time passed. |

## 9. Storage layout (proposal — corrected)

```
~/workspace/makefun-hunter-private/     # PRIVATE workspace — NOT the public repo
  memory/
    competitions/<slug>.md        # competition record
    versions/<slug>-v<n>.md       # version record per submission
    audits/<slug>-<date>-<verdict>.md
    postmortems/<slug>-<date>.md
    predictions/<slug>-<date>-<decision>.md
    calibrations/<date>.md        # scoring-weight calibration reviews
```

Each file carries a header: date, sources, confidence, `review_by`. The Learning Agent owns the schema; other roles write through it. **Do not use `~/workspace/makefun-hunter/memory/`** — that directory is the published public repo (`mjr01/makefun-riset`); learning records must never be committed there. The exact private path is a Phase 2 setup decision; until it is made, records live in the hunter's private workspace, outside any public repository.

## 10. Sources

- Phase 1 `MAKEFUN_LEARNING_SYSTEM.md` (audited; see `../../09-audit/PHASE-1-AUDIT-MATRIX.md` L-01–L-09)
- `~/workspace/makefun-token-radar/postmortem/V3-V4-V5-POSTMORTEM.md` (hypothesis grading scheme)
- `~/workspace/makefun-token-radar/v6-design/V6-RESEARCH-DESIGN-PLAN.md` (§11.10, noise floor 0.051)
- `~/workspace/makefun-token-radar/v6-audit-optd/` (audit + remediation + re-audit)
- `~/workspace/custom-skills/scheduled_bounty_verdict_accounting/SKILL.md` (distinct-ID accounting)
- `~/MEMORY.md` (existing durable memory — hunter records must stay consistent with it)
- Baseline repo `https://github.com/mjr01/makefun-riset`, branch `main`, HEAD `b96f8c50ffece953394bb26f1f82b725599c21bb`
