# Make.fun Research — Autonomous Competition Hunter (Phase 1)

Read-only research into the Make.fun competition platform, produced 2026-12-01 (WIB) for the account `@cryptoperlol`.

> **Status:** Phase 1 complete. Read-only — no repo modified, no submission, no quota used, no credential used.
> **Stop point:** awaiting user evaluation before any further phase. Phase 2 needs separate approval.

## What is in here

| Document | What it holds |
|---|---|
| `MAKEFUN_PLATFORM_INTELLIGENCE.md` | Platform structure, competition types, submission mechanics, quota/deadlines/payout, public vs private, API endpoints, tools inventory |
| `MAKEFUN_JUDGING_INTELLIGENCE.md` | Judge identity + rubric verbatim, pairwise / Bradley–Terry / 90% CI mechanics, dev vs final heats, 7-row gate, 9-check transcript gate |
| `MAKEFUN_WINNER_ANALYSIS.md` | Top 10/20 tables (29 Nov 2026), title analysis, evidenced patterns (FAKTA vs INFERENSI), V3–V6 case study, audit chain |
| `MAKEFUN_COMPETITION_SCORING.md` | Inventory of 7 competitions touched, platform categories, scoring rubric proposal + worked illustrations, honest EV method |
| `MAKEFUN_SUBMISSION_STRATEGY.md` | Rubric mapping, evidence requirements, development priorities, first-screenshot strategy, go/no-go checklist |
| `MAKEFUN_AUTONOMOUS_WORKFLOW.md` | 12-stage pipeline with inputs/outputs/pass criteria/authority, stop conditions, quota controls |
| `MAKEFUN_AGENT_ARCHITECTURE.md` | 6 roles (not 10), role contracts, handoffs, tools per role, safety rails |
| `MAKEFUN_LEARNING_SYSTEM.md` | Competition/version/audit/postmortem record schemas, learning loop, patterns to watch |
| `MAKEFUN_IMPLEMENTATION_ROADMAP.md` | Phases 1–5, Phase 2 MVP detail, risks, decisions still owed |
| `RESEARCH_SUMMARY.md` | Headline findings, document index, gaps, decisions still owed |

## Headline findings

- Judging is **pairwise**: an AI judge compares two dossiers, margin 1–5; ranking is a Bradley–Terry win rate ± 1.6449×SE (90% CI). Money line 0.949612, screen line 0.945810 (29 Nov 2026 snapshot — re-fetch at decision time).
- Two gates sit before the judge: a sealed 7-row scorer and a 9-check transcript gate. Quota: 5/day, 10 total, Force_Last.
- Top 10 (29 Nov) spans only 0.962052–0.966767, and ranks 1–3 share identical intervals (byte-identical dossiers).
- Strongest evidenced winner pattern is **presentational**: positive farm discovery, verdict tabs, positive $/h on top rows, intervals containing the point estimate — visible in the first screenshot.
- Our trajectory: V3 0.936619 > V4 0.905308 > V5 0.916145. No causal attribution is possible (margins and opponents are not public).
- V6 Option D is audit-clean (A — PASS, ready for final user review, commit `21c0b5a`) but still unjudged; its finalization is a separate workstream and is not repeated here.

## What is NOT in here

- No private dossiers, boards, dashboard source, transcripts, or judge answers — those are private by design and were never accessed.
- No API keys, keypairs, mnemonics, or claim codes.
- No submission, no quota spend, no implementation. Phase 2 needs separate approval.

## Sources

Kit files for `token-radar-01` (`competition.yaml`, `RULES.txt`, `kit.json`), `make.fun/skill.md` v1.5.341, `make.fun/how-it-works`, saved leaderboards (28–29 Nov 2026), V3–V6 postmortem / design / audit reports, and the user's competition GOAL files. Each document lists its own sources, observation dates, and confidence levels.
