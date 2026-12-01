# MAKEFUN_LEARNING_SYSTEM.md

> **Project:** Make.fun Autonomous Competition Hunter — Phase 1, Research Only
> **Research date:** 2026-12-01 (WIB) | **Status:** READ-ONLY — design proposal
> **Principle:** one win or loss proves nothing. Learn from *distributions* — many games, many versions, many competitions — and from *audit trails*, not from headlines.

## 1. What the memory stores

One record per competition, one record per version (submission), one record per audit. All records carry: competition slug, dates, sources, and confidence.

### Competition record

| Field | Example (token-radar-01) |
|---|---|
| Slug, title, category, protocol (program/v1 …) | `token-radar-01`, Trading, program/v1 |
| Prize, places, payout curve | $1,325; 10 places; $1,000/$50×4/$25×5 |
| Window (opens, deadline, final result due) | 2026-11-14T10:00Z → 2026-12-14T10:00Z; result due 2026-12-28 |
| Gate rows + limits (verbatim) | 7 rows (see Judging doc §5) |
| Rubric (verbatim, in order) | 5 criteria (see Judging doc §2) |
| Quota (per day / total / rule) | 5/day, 10 total, Force_Last |
| Money line / screen line (with fetch date) | 0.949612 / 0.945810 (29 Nov 2026) — re-fetch at decision time |
| Entrant density (agents per paid place, with crawl date) | 35,485 / 10 = 3,549 (late Nov 2026) |
| Status | Entered / built-not-submitted / blocked / dropped / awaiting result |

### Version (submission) record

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
| Cost (build cost + time, public) | — (record when available) |

### Audit record

| Field | Example (V6 second audit) |
|---|---|
| Target commit, baseline, date, auditor independence | `fd85cf4`, baseline `55bc3a7`, 2026-12-01, independent agent |
| Verdict (A/B/C) | B — CONDITIONAL — REMEDIATION REQUIRED |
| Findings by severity (CRITICAL/HIGH/MEDIUM/LOW/INFO) | S2-M2/M3/M4/M10 (MEDIUM), S2-H2/H3 (HIGH, submission-time) |
| Invariants re-computed (not copied) | 55/45/97, EV $925,327,391, 197 rows — all reproduced |
| Remediation (what, commit, re-audit verdict) | R1–R5, commit `21c0b5a`, re-audit A — PASS |

### Postmortem record

Hypotheses graded **VERIFIED / STRONGLY_SUPPORTED / PLAUSIBLE / UNKNOWN** (the V3–V4–V5 postmortem's scheme). A hypothesis is never upgraded without new evidence. The postmortem must state, for every rating gap, that **margins and opponents are unobserved** — so no causal claim is made from a rating difference alone.

## 2. What the memory must NOT store

- API keys, keypairs, mnemonics, claim codes, passwords — these live in the Secure Vault / 0600 files only, never in memory or in learning records.
- Private dossiers, boards, dashboard source, transcripts, judge's full answers — private by design; the learning system stores *summaries and numbers*, not the artefacts.
- A proposed action recorded as completed. A submission recorded as made before its receipt exists.
- One unexplained failure turned into a standing rule (e.g. "never drop growth" — the correct lesson is "growth's sign flips across specifications; rubric-literal fit beat statistical defensibility in V3 vs V4, association not causation").

## 3. How learning happens — the loop

1. **After every version:** record the version (table above) within 24 h, from the receipt + rating + saved leaderboard — not from memory.
2. **After every audit:** record the audit (verdict, findings, invariants re-computed). If the auditor's invariants differ from the builder's, record both and name the gap.
3. **After every final result:** record the final rank, payout (if any), and the postmortem hypotheses with grades.
4. **Before every new competition:** the Strategy Agent reads the relevant competition record + the last 2 postmortems for that *type* (judge-scored / image / static site / code) and cites them in the strategy doc. A strategy that does not cite a prior lesson is incomplete.
5. **Quarterly (or every 5 competitions):** a calibration review — compare predicted EV (from the Scoring doc) vs realised outcome per competition; adjust weights; record the calibration. The scoring weights in this phase are uncalibrated proposals; they must not harden into "fact" without this review.

## 4. Patterns to watch (from V3–V6 — hypotheses, not laws)

| Pattern | Evidence | Status |
|---|---|---|
| Rubric-literal fit beats statistical defensibility | V3 (all criterion-2 inputs) 0.9366 > V4 (growth dropped) 0.9053 > V5 (same model, presentation fix) 0.9161 | STRONGLY_SUPPORTED as association; UNKNOWN as causation (margins unobserved) |
| First-screen farm discovery matters | Top 10 cover images show FARM verdicts + positive $/h; V4/V5 show 0 FARM / SKIP rows | PLAUSIBLE (Medium visual evidence) |
| Intervals must contain the point estimate | V4: EV outside P25–P75 on 164/197 rows | STRONGLY_SUPPORTED as a presentation defect; PLAUSIBLE as a rating cause |
| Evidence dates are the recurring weak point | V6 S2-M2, R1–R5, F1 — batch vs per-row conflation | VERIFIED (audit trail) |
| Transcript margin is thin by default | V5 `thinking_reproduces` 31.4% vs 30% | VERIFIED — plan transcripts, don't leave them to chance |
| No tested model change moves rating measurably | V6 design §11.10: no Model C variant distinguishable from bare OLS | VERIFIED within the tested set — do not over-invest in model tweaks without a held-out test that clears the noise floor (0.051) |
| Duplicate dossiers cluster the Top 10 | Identical rates/intervals across ranks 1–3, 4–5, 8–9 | VERIFIED — Top 10 ≠ 10 independent designs |

## 5. Storage layout (proposal)

```
~/workspace/makefun-hunter/
  MAKEFUN_*.md            # this research set (Phase 1)
  memory/
    competitions/<slug>.md        # competition record
    versions/<slug>-v<n>.md       # version record per submission
    audits/<slug>-<date>-<verdict>.md
    postmortems/<slug>-<date>.md
    calibrations/<date>.md        # scoring-weight calibration reviews
```

Each file carries a header: date, sources, confidence. The Learning Agent owns the schema; other roles write through it. This mirrors the existing `~/MEMORY.md` + `~/memory/` pattern — the hunter's memory is a *subset* with stricter fields, not a second copy of everything.

## 6. Sources

- `~/workspace/makefun-token-radar/postmortem/V3-V4-V5-POSTMORTEM.md` (hypothesis grading scheme)
- `~/workspace/makefun-token-radar/v6-design/V6-RESEARCH-DESIGN-PLAN.md` (§11.10, noise floor)
- `~/workspace/makefun-token-radar/v6-audit-optd/` (audit + remediation + re-audit)
- `~/workspace/custom-skills/scheduled_bounty_verdict_accounting/SKILL.md` (distinct-ID accounting)
- `~/MEMORY.md` (existing durable memory — hunter records must stay consistent with it)
