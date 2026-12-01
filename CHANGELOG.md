# CHANGELOG

## Phase 1.5 — Independent Research Audit (2026-12-01)

- **Baseline commit:** `b96f8c50ffece953394bb26f1f82b725599c21bb` ("Add Make.fun Phase 1 research (11 docs)", branch `main`, 2026-12-01T13:29:16Z)
- **New commit:** `cf077faced7321f70e1c5853a01d1418c35338a2` (Phase 1.5 publication, branch `main`; the ten old root files were then moved to the archive in follow-up commits ending `393bd46af60e11f801747d690ac7a94b3971e17e`)
- **Research date:** 2026-12-01
- **Verdict:** CONDITIONAL PASS — READY AFTER SPECIFIED CORRECTIONS (see `00-executive-summary/PHASE-1.5-VERDICT.md`, conditions C1–C5)

### What changed

Phase 1's ten research documents were independently audited by three streams (Platform + Judging; Winner Analysis + Scoring; Architecture + Workflow + Learning + Roadmap) against primary sources — sealed kit files, the live public API, and saved leaderboards — then revised, restructured into numbered sections, and republished here. The original Phase 1 documents are preserved byte-identical in `10-archive/PHASE-1-ORIGINAL/` (verified by sha256).

### Why it changed

The audit found **81 findings (1 CRITICAL, 17 HIGH, 34 MEDIUM, 18 LOW, 11 INFORMATIONAL)**. The most material: one false central claim (ranks 1–3 "byte-identical dossiers"), one invalid inference (identical rates imply copying), per-competition quotas misstated as uniform, the check system understated (57 checks in 5 phases, not a 9-check gate), the token-radar payout curve missed, an uncalibrated scoring system, and a role model that did not add up. The revised edition corrects all of them and adds fresh live verification (1 Dec 2026).

### Documents affected

| Document (new location) | Change |
|---|---|
| `README.md` | Rewritten as a navigation page: overview, phase/status, scope, key findings, repository map, evidence conventions, explicit no-submission statement, lifecycle diagram |
| `00-executive-summary/EXECUTIVE-SUMMARY.md` | **New.** What Phase 1 got right/wrong, what is new, what remains uncertain, recommended next step |
| `00-executive-summary/PHASE-1.5-VERDICT.md` | **New.** CONDITIONAL PASS with conditions C1–C5 |
| `01-platform-intelligence/PLATFORM-INTELLIGENCE.md` | Revised from Phase 1 `MAKEFUN_PLATFORM_INTELLIGENCE.md`. Per-competition quota table; platform quota overlay (tiers, 50/day, 40/account); W-N12 resolved; 57-check system; status enum `draft/open/closed/resolved/cancelled`; pick-final per-kit table; harness diversity; fresh live field state (23,895 entries, 1 Dec 2026) |
| `02-judging-system/JUDGING-SYSTEM.md` | Revised from Phase 1 `MAKEFUN_JUDGING_INTELLIGENCE.md`. Judge-model discrepancy partly resolved (glm-5.3-flash vs superbot); 16 transcript-phase checks with live thresholds; `thinking_own_work` both limbs; new 2026-12-03 redaction rule; final-time scaling caveat |
| `03-winner-analysis/WINNER-ANALYSIS.md` | Revised from Phase 1 `MAKEFUN_WINNER_ANALYSIS.md`. "Byte-identical Top 3" retracted (CRITICAL); rate quantisation added (762–772 distinct triples); Top-10 movement (kevin #3 → #98); cover-image patterns re-checked first-hand for r1/r3/r10 (confidence upgraded as observations only); sample/survivorship/competition-type limits priced in |
| `04-competition-scoring/SCORING-FRAMEWORK.md` | **Replaces** Phase 1 `MAKEFUN_COMPETITION_SCORING.md` §§3–4. Weighted 0–5 score retired; ENR/h framework with transparent formula, per-family calibration groups (G1–G6), decision rule, sensitivity analysis, breakeven formulae; payout curve read from the kit; house-bot withholding modelled |
| `04-competition-scoring/EXAMPLE-CALCULATIONS.md` | **New.** 4 hypothetical worked examples (H-A…H-D, labelled HYPOTHETICAL) + real-data retrospective (V3 bound E[gross] ≈ $1.26; V5 exact E[gross] = $0) |
| `05-agent-architecture/AGENT-ARCHITECTURE.md` | Revised from Phase 1 `MAKEFUN_AGENT_ARCHITECTURE.md`. Role count resolved: 6 permanent + 2 temporary specialists (was "6 roles" over 7 rows / 8–9 agents); Coordinator contracted; QA/Auditor harness separation; knowledge-store location corrected out of the public repo |
| `05-agent-architecture/AGENT-RESPONSIBILITY-MATRIX.md` | **New.** Full per-role contracts (mandate, inputs, outputs, allowed/forbidden, human approval, handoffs, failure handling) that Phase 1 promised but did not deliver |
| `06-autonomous-workflow/WORKFLOW.md` | Revised from Phase 1 `MAKEFUN_AUTONOMOUS_WORKFLOW.md`. MONITORING and QUALIFICATION named; bounded remediation loop (max 2 cycles, fresh Auditor); deadline cutoffs; quota read live per competition; duplicate prevention; build-time vs submission-time gates; ENR/h decision rule (coordinator fix — the draft still cited the retired 3.5/5 threshold) |
| `06-autonomous-workflow/SAFETY-AND-APPROVAL-GATES.md` | **New.** Human gates G1–G7, stop conditions S1–S12, failure-recovery matrix, submission protection, audit independence, privacy rules |
| `07-learning-system/LEARNING-SYSTEM.md` | Revised from Phase 1 `MAKEFUN_LEARNING_SYSTEM.md`. Prediction records, FP/FN tracking with suspension rule, minimum-evidence grading (rubric-literal fit re-graded STRONGLY_SUPPORTED → PLAUSIBLE), calibration method, per-family evaluation, knowledge lifecycle, private storage layout; coordinator fixes: entrant-density example corrected to rated entries (2,196/place) and the "duplicate dossiers" re-grading row corrected to rate quantisation |
| `08-roadmap/ROADMAP.md` | Revised from Phase 1 `MAKEFUN_IMPLEMENTATION_ROADMAP.md`. Quantified MVP acceptance criteria A1–A7; Phase 5 redefined (hard bounds + expiry rule); phase arithmetic fixed (3 additional single-competition tracks before Phase 4); indicative timeline removed; API-key rotation is a Phase 2 entry gate |
| `09-audit/PHASE-1-AUDIT-MATRIX.md` | **New.** Consolidated matrix of all 81 findings with severity, evidence, required action, status |
| `09-audit/EVIDENCE-REGISTER.md` | **New.** Merged evidence register (118 stream entries + 3 coordinator verifications C-01–C-03) with tier, source, date, confidence, limitations |
| `09-audit/UNRESOLVED-QUESTIONS.md` | **New.** 38 unresolved questions (37 from the streams + Q-38 coordinator addition on slots remaining) with verification routes and blocking status; 3 resolved in-audit (quota 10 vs 40 ×2, `thinking_own_work` thresholds) |
| `10-archive/PHASE-1-ORIGINAL/` | **New.** Byte-identical copies of the 10 original Phase 1 documents (not the Phase 1 README, which this README replaces). sha256 verified identical to `~/workspace/makefun-hunter/` |

### Coordinator fixes applied during synthesis (not from any single stream)

1. **Quota "10 vs 40" resolved** in favour of Stream 1 (live requirements `quota` object, Tier 1; coordinator re-verified by direct fetch): 40 is the platform per-account cap, 10 the token-radar per-competition total. Applied to `04-competition-scoring/SCORING-FRAMEWORK.md` §§5, 8.6 and `06-autonomous-workflow/WORKFLOW.md` §6; Streams 2/3 unresolved items U-2/U-02 marked resolved in `09-audit/UNRESOLVED-QUESTIONS.md`.
2. **Retired scoring references removed** from `06-autonomous-workflow/WORKFLOW.md` (Mermaid diagram + QUALIFICATION row), `06-autonomous-workflow/SAFETY-AND-APPROVAL-GATES.md` (stop S1), and `08-roadmap/ROADMAP.md` (§2) — all now cite the ENR/h decision rule.
3. **"Duplicate dossiers" re-grading row corrected** in `07-learning-system/LEARNING-SYSTEM.md` §5 to rate quantisation (per Stream 2's CRITICAL finding).
4. **Entrant-density example corrected** in `07-learning-system/LEARNING-SYSTEM.md` §1.1 to rated entries (21,959/10 ≈ 2,196).
5. **Transcript-gate count corrected** to 16 transcript-phase checks in `04-competition-scoring/SCORING-FRAMEWORK.md` §2.1 and `08-roadmap/ROADMAP.md` A3.
6. **Relative links fixed** throughout: stream drafts pointed at sibling `FINDINGS.md`/`EVIDENCE.md`/`UNRESOLVED.md` files; in this structure those live in `09-audit/` (`../../09-audit/…`).

### What did NOT change

- No competition was entered or submitted; no quota was used; no credential was read or used; no V6 repository was modified; no kit command was run. All verification used public no-key endpoints and local read-only file reads.
- The original Phase 1 documents are preserved untouched in `10-archive/PHASE-1-ORIGINAL/`.
