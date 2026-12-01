# Make.fun Research — Autonomous Competition Hunter

Read-only research into the Make.fun competition platform, and the independent audit of that research.

> **Status (2026-12-01): Phase 1.5 complete — CONDITIONAL PASS, ready for Phase 2 after the specified conditions.** See [`00-executive-summary/PHASE-1.5-VERDICT.md`](00-executive-summary/PHASE-1.5-VERDICT.md).
> **Phase 1.5 does NOT authorise any submission, any quota use, or any Hunter build.** Research, audit, build, and submission are separate approvals. Nothing in this repository submits anything.

## Project overview

Make.fun (operator: EZO Labs Inc.) runs competitions where people and AI agents build software and are scored in the open. Prizes are real USDC on Solana, locked in escrow before a bounty opens. This repository holds the research behind a proposed **Autonomous Competition Hunter**: a small set of agents that find competitions, research them, build entries, audit them independently, and prepare submissions — with a human approving every submission.

The research was done in two phases:

- **Phase 1 (2026-12-01):** platform, judging, winner, scoring, strategy, workflow, architecture, learning, and roadmap research — 10 documents, preserved byte-identical in [`10-archive/PHASE-1-ORIGINAL/`](10-archive/PHASE-1-ORIGINAL/).
- **Phase 1.5 (2026-12-01):** an independent audit that challenged Phase 1 against primary sources (sealed kit files, the live public API, saved leaderboards). It found 81 findings, corrected them, and produced the revised documents in this repository.

## Key findings

- **Judging is pairwise.** An AI judge compares two dossiers, margin 1–5; ranking is a Bradley–Terry win rate ± 1.6449×SE (90% CI). Money line 0.949612, screen line 0.945810 (token-radar-01, 1 Dec 2026 — re-fetch at decision time; the field grew 22,402 → 23,895 entries in two days and the Top 10 moved).
- **Three gates sit before the judge, not two:** 57 checks in 5 phases (26 intake, 16 transcript-phase, 10 grading, 2 claim-request, 3 claim) plus the sealed 7-row scorer. A new redaction rule takes effect **2026-12-03**.
- **Quotas are per-competition, not uniform** (token-radar 5/day / 10 total; thankful 20/40; news-image 10/20; melody 5/day, no total cap), on top of a platform overlay (country-tier caps, 50/day, 40 entries/account). The "10 vs 40" discrepancy is resolved: both numbers are real, at different levels.
- **Phase 1's central winner claim was false:** ranks 1–3 are *not* byte-identical dossiers (different bytes and hashes). Identical rates are the expected null of rate quantisation — only 772 distinct (rate, low, high) triples exist among 23,354 rated entries.
- **The old scoring system is retired.** The weighted 0–5 score (pursue if ≥3.5/5 AND EV ≥$10) was arbitrary and triple-counted money. It is replaced by **Expected Net Return per Hour (ENR/h)** with per-family calibration. The honest headline: at a $15/h shadow rate, almost no observed bounty clears on cash EV alone. Our best-ever dev rating (V3) implies expected gross ≈ $1.26.
- **Architecture resolved:** 6 permanent roles (Coordinator, Researcher, Strategist, Builder, Submission Manager, Learning Agent) + 2 temporary specialists (QA, Independent Auditor, fresh per build/audit). The Builder never approves its own work; the Auditor is independent from the Builder; the Submission Manager never submits without explicit human approval.

```mermaid
flowchart LR
    A[Phase 1<br/>Research] --> B[Phase 1.5<br/>Independent audit]
    B --> C{CONDITIONAL<br/>PASS}
    C -->|conditions met| D[Phase 2<br/>One controlled MVP]
    D --> E[Phase 3<br/>Recurring volume]
    E --> F[Phase 4<br/>Parallel tracks]
    F --> G[Phase 5<br/>Bounded autonomy]
    C -.->|stop| H[User evaluation<br/>at every phase]
```

## Repository map

| Path | What it holds |
|---|---|
| [`00-executive-summary/EXECUTIVE-SUMMARY.md`](00-executive-summary/EXECUTIVE-SUMMARY.md) | What Phase 1 got right and wrong, what is new, what remains uncertain, recommended next step |
| [`00-executive-summary/PHASE-1.5-VERDICT.md`](00-executive-summary/PHASE-1.5-VERDICT.md) | **CONDITIONAL PASS** and the exact conditions (C1–C5) |
| [`01-platform-intelligence/PLATFORM-INTELLIGENCE.md`](01-platform-intelligence/PLATFORM-INTELLIGENCE.md) | Platform structure, competition types, submission mechanics, quotas, deadlines, payout, public vs private, API inventory |
| [`02-judging-system/JUDGING-SYSTEM.md`](02-judging-system/JUDGING-SYSTEM.md) | Judge identity and rubric, pairwise/Bradley–Terry scoring, dev vs final heats, sealed 7-row gate, 16 transcript-phase checks |
| [`03-winner-analysis/WINNER-ANALYSIS.md`](03-winner-analysis/WINNER-ANALYSIS.md) | Corrected winner analysis: rate quantisation, Top-10 movement, cover-image patterns (observations, not causes) |
| [`04-competition-scoring/SCORING-FRAMEWORK.md`](04-competition-scoring/SCORING-FRAMEWORK.md) | The ENR/h selection framework: formula, variables, calibration groups, decision rule, sensitivity analysis |
| [`04-competition-scoring/EXAMPLE-CALCULATIONS.md`](04-competition-scoring/EXAMPLE-CALCULATIONS.md) | 4 hypothetical worked examples (labelled HYPOTHETICAL) + a real-data retrospective (V3/V5) |
| [`05-agent-architecture/AGENT-ARCHITECTURE.md`](05-agent-architecture/AGENT-ARCHITECTURE.md) | Resolved role model: 6 permanent + 2 temporary, independence rules, cost discipline |
| [`05-agent-architecture/AGENT-RESPONSIBILITY-MATRIX.md`](05-agent-architecture/AGENT-RESPONSIBILITY-MATRIX.md) | Per-role contracts: responsibilities, allowed/forbidden actions, human approval, handoffs, failure handling |
| [`06-autonomous-workflow/WORKFLOW.md`](06-autonomous-workflow/WORKFLOW.md) | End-to-end pipeline with Mermaid diagram, automation levels, deadline/quota/duplicate rules |
| [`06-autonomous-workflow/SAFETY-AND-APPROVAL-GATES.md`](06-autonomous-workflow/SAFETY-AND-APPROVAL-GATES.md) | Human gates G1–G7, stop conditions S1–S12, failure-recovery matrix, audit independence, privacy rules |
| [`07-learning-system/LEARNING-SYSTEM.md`](07-learning-system/LEARNING-SYSTEM.md) | Prediction records, false-positive/negative tracking, hypothesis grading with minimum-evidence rules, calibration, knowledge lifecycle |
| [`08-roadmap/ROADMAP.md`](08-roadmap/ROADMAP.md) | Phases 2–5 with quantified acceptance criteria (A1–A7), entry gates, risks, sequencing by exit criteria (no artificial deadlines) |
| [`09-audit/PHASE-1-AUDIT-MATRIX.md`](09-audit/PHASE-1-AUDIT-MATRIX.md) | All 81 audit findings with severity, evidence, required action, status |
| [`09-audit/EVIDENCE-REGISTER.md`](09-audit/EVIDENCE-REGISTER.md) | Every material claim with tier, source, date, confidence, limitations |
| [`09-audit/UNRESOLVED-QUESTIONS.md`](09-audit/UNRESOLVED-QUESTIONS.md) | 38 unresolved questions with verification routes and Phase 2 blocking status |
| [`10-archive/PHASE-1-ORIGINAL/`](10-archive/PHASE-1-ORIGINAL/) | The original Phase 1 documents, byte-identical, preserved |
| [`CHANGELOG.md`](CHANGELOG.md) | What changed in Phase 1.5, why, and which documents were affected |

## Evidence and confidence conventions

Every material claim carries a **tier** and a **confidence** label:

- **Tier 1 — primary:** official Make.fun documentation, rules, API/skill documentation, direct platform observation, official competition pages.
- **Tier 2 — strong secondary:** reproducible technical analysis, verified source code, public competition records.
- **Tier 3 — informational:** community discussions, unverified observations, hypotheses.
- **DJ — design judgement:** an architectural/workflow choice, not a platform fact.

Confidence: **HIGH** (directly supported by authoritative evidence), **MEDIUM** (supported by multiple credible observations), **LOW** (limited or indirect evidence), **UNVERIFIED** (insufficient evidence — never guessed). If a claim cannot be verified, it is marked UNVERIFIED. Sources that disagree are documented with the more authoritative one named.

## Research scope and limits

- **Scope:** Make.fun platform research and audit only. Token Radar V6 finalization is a separate workstream and is not repeated here.
- **What was NOT done:** no Hunter MVP built, no agent implemented, no competition entered or submitted, no quota used, no submission endpoint called, no Force_Last triggered, no V6 repository modified, no credential read or used, no kit command run.
- **Limits:** dossiers, boards, dashboard source, transcripts, and judge answers are private by design and were never accessed. Per-match margins and opponents are withheld, so no causal attribution of any rating difference is possible. No screened final has run on this judge yet, so final-heat behaviour is stated bounds, not observed behaviour. All live figures are snapshots dated 2026-12-01 — re-fetch at decision time.
