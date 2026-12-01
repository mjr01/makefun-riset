# Executive Summary — Make.fun Phase 1.5 Independent Research Audit

> **Project:** Make.fun Autonomous Competition Hunter
> **Research date:** 2026-12-01
> **Phase:** 1.5 — Independent Research Audit & GitHub Publication (revised edition)
> **Status:** Read-only research. **Phase 1.5 does not authorise any submission, any quota use, or any Hunter build.** See `PHASE-1.5-VERDICT.md` for the verdict and its conditions.
> **Baseline audited:** Phase 1 research (2026-12-01), published at https://github.com/mjr01/makefun-riset, branch `main`, commit `b96f8c50ffece953394bb26f1f82b725599c21bb` ("Add Make.fun Phase 1 research (11 docs)").

## Summary

Phase 1 (2026-12-01) produced ten research documents about the Make.fun competition platform. Phase 1.5 independently re-checked them against primary sources — the sealed kit files, the live public API, and the saved leaderboards — and challenged every material claim instead of defending it.

**The short version:** Phase 1's *numbers* were mostly right and its *principles* were right, but it contained one false central claim, one invalid inference, one missed payout curve, an uncalibrated scoring system, and a role model that did not add up. All of that is corrected in this revised edition. The project is **conditionally ready for Phase 2** — see the verdict document for the exact conditions.

## What Phase 1 got right

- **Platform facts:** operator (EZO Labs Inc.), core loop (Open → Submitted → Checked → Scored → Challenge → Paid), kit contents and hashes (all re-verified), sandbox parameters, entry signature, snapshot first-account rule, disqualification list, secrets rules, public-vs-private table, API endpoint inventory, skill.md v1.5.341.
- **Judging facts:** rubric verbatim and in order; margin 1–5, call score 0.5 + margin/10; 2-call games; Bradley–Terry win rate with 90% CI ±1.6449×SE; tie-break order; calibration numbers and phi floor (0.100000000); all 7 gate rows and limits; the 9 core transcript checks and their thresholds; dev heat structure (12 games, 20 with scrutiny); screen formula (place 40 = max(4×last paid, 32)).
- **Field numbers as of 29 Nov 2026:** money line 0.949612, screen line 0.945810, Top-10 span 0.962052–0.966767, V3 0.936619 / V4 0.905308 / V5 0.916145 — all re-verified by independent re-parse, and the lines were still unchanged on 1 Dec 2026.
- **Principles:** EV, not headline prize; quota as a real cost; report EV as a range, not a point; no causal claims from rating differences; research ≠ submission; implementation ≠ submission; minimal agents; auditor independence; document handoffs. All retained.

## What Phase 1 got wrong

| # | Error | Severity | Where it is corrected |
|---|---|---|---|
| 1 | "Ranks 1–3 are byte-identical dossiers" — **false.** Different dossier bytes (780,687 / 1,350,131 / 1,394,337) and different artifact hashes. | CRITICAL | `03-winner-analysis/WINNER-ANALYSIS.md` §2.1 |
| 2 | "Identical rate ⇒ duplicate dossier / fewer independent winners" — invalid inference. Only 762–772 distinct (rate, low, high) triples exist among ~22,000 rated entries; identical rates are the expected null of a Bradley–Terry fit over discrete game scores. | HIGH | `03-winner-analysis/WINNER-ANALYSIS.md` §3 |
| 3 | Quotas stated as uniform "5/day, 10 total (all kits)" — wrong. Per-competition quotas are 5/10 (token-radar), 20/40 (thankful), 10/20 (news-image), 5/day with **no total cap** (melody), 10/20 (budget) — plus an unmentioned platform overlay (country-tier caps, 50/day, 40 entries/account). | HIGH | `01-platform-intelligence/PLATFORM-INTELLIGENCE.md` §5 |
| 4 | "Two gates before the judge: sealed 7-row scorer + 9-check transcript gate" — understates the system. Live: **57 checks in 5 phases** (26 intake, 16 transcript-phase, 10 grading, 2 claim-request, 3 claim). | HIGH | `01-platform-intelligence/PLATFORM-INTELLIGENCE.md` §7; `02-judging-system/JUDGING-SYSTEM.md` §6 |
| 5 | Token-radar payout curve "unverified" — it was in the kit (`competition.yaml:360`): $1,000 / $50×4 / $25×5. First place is 75.5% of the pool, so all token-radar EV reasoning changes. | HIGH | `04-competition-scoring/SCORING-FRAMEWORK.md` §8.1 |
| 6 | Scoring system (weighted 0–5, pursue if ≥3.5/5 AND EV ≥$10) — arbitrary thresholds, triple-counts money, no calibration data. Retired, not recalibrated. | HIGH | `04-competition-scoring/SCORING-FRAMEWORK.md` (ENR/h replaces it) |
| 7 | Role model "6 roles, not 10" — the table lists 7 rows, QA is an 8th agent, the Coordinator was uncontracted: 9 agents. Resolved to 6 permanent roles + 2 temporary specialists. | HIGH | `05-agent-architecture/AGENT-ARCHITECTURE.md` |
| 8 | QA and Auditor on "one shared test harness" while the Auditor must re-compute independently — a contradiction. | HIGH | `05-agent-architecture/AGENT-ARCHITECTURE.md` §3 |
| 9 | Workflow had no MONITORING stage, no deadline rule, no bounded remediation loop, no failure recovery, and a token-radar-only checklist presented as general. | HIGH/MEDIUM | `06-autonomous-workflow/WORKFLOW.md`, `SAFETY-AND-APPROVAL-GATES.md` |
| 10 | Learning system stored records but measured nothing: no predictions, no false-positive/negative tracking, no calibration method, no expiry — and graded "rubric-literal fit" STRONGLY_SUPPORTED on one competition. | HIGH | `07-learning-system/LEARNING-SYSTEM.md` |
| 11 | Roadmap: Phase 2 could be "complete" with a failed entry; Phase 5's criterion ("5 prepared-but-unsubmitted entries") was incoherent; the phase arithmetic did not reach its own calibration threshold. | HIGH/MEDIUM | `08-roadmap/ROADMAP.md` |

Full detail: `../09-audit/PHASE-1-AUDIT-MATRIX.md` — **81 findings: 1 CRITICAL, 17 HIGH, 34 MEDIUM, 18 LOW, 11 INFORMATIONAL.**

## What is new in Phase 1.5 (not just corrections)

- **Fresh live state (1 Dec 2026, coordinator re-verified):** field grew 22,402 → 23,895 entries; money/screen lines unchanged (0.949612 / 0.945810); V5 rank drifted 4,022 → 4,251 at the same rate 0.916145; the Top 10 moved (kevin fell from #3 to #98 after re-submitting; your-majesty entered at #10). Leaderboard snapshots expire within a day — always re-fetch at decision time.
- **Quota discrepancy W-N12 resolved:** the "10 vs 40" figures are both real at different levels — 10 is token-radar-01's per-competition total, 40 is the platform-wide per-account entry cap (`max_entries_per_account: 40`, live requirements, Tier 1).
- **Judge-model discrepancy partly resolved:** four of five kits distinguish the dialled model (`z-ai/glm-5.3-flash` on OpenRouter) from the house's recorded model call (superbot). Token-radar-01 alone names only superbot — its routing stays ambiguous.
- **New rule effective 2026-12-03:** `transcripts_run_record` will reject entries whose system prompts are heavily redacted. Any submission on/after 3 Dec must not over-redact.
- **ENR/h selection framework:** Expected Net Return per Hour replaces the weighted score — `E[gross] = A·S·Σ W_b·payout_b`, `ENR/h (cash) = (E[gross] − C)/T`, `ENR/h (net, λ) = ENR/h (cash) − λ`, with per-family calibration groups, sensitivity analysis, and a decision rule. The honest headline: at a $15/h shadow rate, almost no observed bounty clears on cash EV alone (see `04-competition-scoring/SCORING-FRAMEWORK.md` and `EXAMPLE-CALCULATIONS.md` — 4 hypothetical examples plus a real-data retrospective: our best-ever dev rating, V3, implies E[gross] ≈ $1.26).
- **Human gates G1–G7 and stop conditions S1–S12** are now explicit, with a failure-recovery matrix and a bounded remediation loop (max 2 cycles, fresh Auditor each re-audit).
- **MVP success is now quantified** (criteria A1–A7, Roadmap §2), including "predicted EV (P50) > build cost" and zero tolerance for irreversible-action failures.

## What remains uncertain

38 unresolved questions are listed in `../09-audit/UNRESOLVED-QUESTIONS.md`. The ones that matter most:

- **Q-30 — subagent transcript/anchor mechanics** (partial Phase 2 blocker, at the submission step only): how do Builder subagent sessions satisfy the `thinking_fresh` anchor and `thinking_in_window` checks? Must be resolved before the first MVP submission.
- **Q-25 — the user's shadow hourly rate λ** is undecided; it blocks any *net* ENR/h decision (cash ENR/h can be reported without it).
- **Q-38 — slots remaining for token-radar-01** (account state, not a rule): must be read from the live submission record before any V6 decision.
- **Q-24 — whether the final heat preserves dev-rate ordering:** no screened final has run on this judge yet; `W_b` is a prior with a ×3 cap, not a measurement, until the token-radar final publishes (~28 Dec 2026).
- **Q-01 — token-radar judge routing** (glm-5.3-flash vs superbot-router): internal, unresolvable from public sources until the final kit publishes.
- Per-match margins and opponents behind every dev rating are withheld permanently for dev heats — no causal attribution of any rating difference is possible, in either direction.

## Recommended next step

1. User reviews this audit (the verdict document states the exact conditions).
2. Resolve the Phase 2 entry conditions: set λ, decide API-key rotation (current key expires 2026-12-28), resolve Q-30 before any submission is planned.
3. Phase 2: one controlled Hunter MVP on **one new competition** chosen via the ENR/h decision rule — not Token Radar (V6 finalization is a separate workstream).

## How this audit was done

Three independent streams (Platform + Judging; Winner Analysis + Scoring; Architecture + Workflow + Learning + Roadmap) re-read the Phase 1 documents, re-read all five local kits, re-fetched the public make.fun pages and the public no-key API endpoints (leaderboard, requirements, OpenAPI), and re-parsed the saved leaderboard JSONs. The coordinator independently re-verified the two load-bearing live claims (57 checks + quota object; leaderboard field state) and reconciled two cross-stream conflicts (quota 40; duplicate dossiers). No submission was made, no quota was used, no credential was read or used, no kit command was run. Every material claim carries a tier, a source, a date, and a confidence level in `../09-audit/EVIDENCE-REGISTER.md`.

## Related documents

- `PHASE-1.5-VERDICT.md` — the verdict (CONDITIONAL PASS) and its exact conditions
- `../09-audit/PHASE-1-AUDIT-MATRIX.md` — all 81 findings
- `../09-audit/EVIDENCE-REGISTER.md` — every material claim with tier, source, date, confidence
- `../09-audit/UNRESOLVED-QUESTIONS.md` — 38 unresolved questions
- `../10-archive/PHASE-1-ORIGINAL/` — the original Phase 1 documents, byte-identical
