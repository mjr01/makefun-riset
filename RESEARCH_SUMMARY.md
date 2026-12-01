# RESEARCH_SUMMARY.md — Make.fun Autonomous Competition Hunter, Phase 1

> **Research date:** 2026-12-01 (WIB)
> **Status:** READ-ONLY — Phase 1 complete. **STOP — awaiting user evaluation before any further phase.**
> **What was NOT done:** no repo modified (V3/V4/V5/V6 untouched), no submission, no quota used, no credential used, no login, no transaction, no account created, no kit command run (`init`/`check`/`submit`/`bundle`).

## 1. What was researched

Three parallel read-only streams (2026-12-01) plus direct kit reads by the lead:

1. **Platform + Judging** — kit files (`competition.yaml`, `RULES.txt`, `kit.json`, `input/README.md`), `make.fun/skill.md` v1.5.341, `make.fun/how-it-works`.
2. **Winner + Token Radar case study** — `leaderboard.json` (28 Nov, 22,134 entries) and `leaderboard-fresh.json` (29 Nov, 22,402 entries; top 3 re-verified by re-parse this phase), `comp/top10.txt` + 32 cover images, V3–V4–V5 postmortem + change matrix, V6 design, V6-B evaluation, V6 audit + R1–R5 remediation + focused re-audit, V4/V5 audit reports, receipts v3/v4/v5 (IDs/dates/titles only).
3. **Competition inventory** — all make.fun-related `GOAL.md` files, kit directory listings (filenames only), public listing crawls (~late Nov 2026).

## 2. Headline findings

### Platform
- Make.fun (EZO Labs Inc.) runs **Open → Submitted → Checked → Scored → Challenge → Paid**. Every competition ships a kit; every local kit is **program/v1** (Node 22, stdlib only, offline sandbox, 120 s/run, twice, byte-identical outputs).
- Prizes are real USDC on Solana, escrow-locked before opening. Scale claim (how-it-works, 2026-12-01): $31,539.95 paid to 2,525 accounts since 2026-11-09.
- **Most of what decides winning is private by design** — dossiers, boards, source, transcripts, judge's full answers. Public: cover image, ≤600-char judge reason, rate + 90% interval, final heat record.

### Judging (token-radar-01, the fully documented case)
- **Pairwise judge** (superbot, reasoning high, ≤12,100 output tokens/verdict), rubric in strict order: (1) working radar, (2) value model from snapshot figures, (3) farm plans with cost + time, (4) dashboard usability, (5) looks made. Margin 1–5; game = 2 calls (both slot orders); score = Bradley–Terry win rate ± 1.6449×SE (90% CI).
- **Two gates before the judge:** sealed 7-row scorer (Valid 1/0) and 9-check transcript gate (any fail = rejected). Quota: **5/day, 10 total, Force_Last**.
- Dev: 12 games vs house anchors/rungs (20 with scrutiny). Final: screen at place 40 → 3 Swiss rounds → race (48–96 games at prize boundaries) → playoff (top 12, every pair once + 3 top-two games). Top 5 held ≤60 min for finalist review.
- **Money line 0.949612, screen line 0.945810** (29 Nov snapshot — re-fetch at decision time). No screened final has run on this judge yet.

### Winners (Top 10, 29 Nov 2026)
- Ranks 1–10 span only **0.962052–0.966767**. Ranks 1–3 share identical intervals — **byte-identical dossiers**, so the Top 10 is not 10 independent designs.
- Strongest evidenced pattern is **presentational, not methodological**: positive farm discovery, verdict tabs, positive $/h on top rows, intervals containing the point estimate, step-by-step value build-up — all visible in the first screenshot. (Medium confidence — cover images via retrospective §6.2, not re-viewed image-by-image this phase.)
- Titles converge on held-out testing / fitted terms / odds / $/h farm economics — but 4 of the Top 20 win with near-empty titles, so titles are not a causal signal.

### Our trajectory (V3 → V4 → V5 → V6 Option D)
- V3 **0.936619** (rank 1,756–1,777) → V4 **0.905308** (rank 5,371) → V5 **0.916145** (rank 4,022; missed screen line by **0.002882**). All won 100% of games — differences live in margins and opponents, **neither public**, so no causal attribution is possible (all gaps < 1.6 naive SE).
- Lesson: **rubric-literal fit (V3) beat statistical defensibility (V4/V5)** as an association, not a proven cause.
- V6 Option D: audit-clean, **A — PASS — READY FOR FINAL USER REVIEW** (commit `21c0b5a`, 1 Dec), invariants held (55/45/97, EV $925,327,391, 197 rows). Still **unjudged**; F1/F2 outstanding before any submission; final-review verdict still pending (separate Workstream A — not repeated here).

### Opportunities
- 7 competitions touched ($2,835 pool): 3 entered, 2 built-not-submitted, 1 blocked (Melody — SYMPHONY registration), 1 dropped (Minecraft — Freebuff-only). Realistic expected payout from entered entries is small.
- Scoring proposal (weights uncalibrated): EV 20% is the largest weight — headline prize must never drive the decision. Worked illustration: Token Radar scores ≈2.9/5 (decline on EV grounds despite $1,325); News Image ≈3.4 (marginal volume play); Melody declines until its blocker clears.

## 3. The 10 documents

All in `~/workspace/makefun-hunter/`:

| # | Document | What it holds |
|---|---|---|
| 1 | `MAKEFUN_PLATFORM_INTELLIGENCE.md` | Platform structure, competition types, submission mechanics, quota/deadlines/payout, public vs private, API endpoints, tools inventory |
| 2 | `MAKEFUN_JUDGING_INTELLIGENCE.md` | Judge identity + rubric verbatim, pairwise/BT/CI mechanics, dev vs final heats, 7-row gate, 9-check transcript gate, scrutiny/screen triggers |
| 3 | `MAKEFUN_WINNER_ANALYSIS.md` | Top 10/20 tables, title analysis, evidenced patterns (FAKTA vs INFERENSI), V3–V6 case study, audit chain, explicit limits |
| 4 | `MAKEFUN_COMPETITION_SCORING.md` | Factual inventory of 7 touched competitions, platform categories, scoring rubric proposal + worked illustrations, honest EV method |
| 5 | `MAKEFUN_SUBMISSION_STRATEGY.md` | Rubric mapping, evidence requirements, development priorities, first-screenshot strategy, differentiation, go/no-go checklist |
| 6 | `MAKEFUN_AUTONOMOUS_WORKFLOW.md` | 12-stage pipeline with inputs/outputs/pass criteria/authority, handoffs, stop conditions, quota controls, failure modes |
| 7 | `MAKEFUN_AGENT_ARCHITECTURE.md` | 6 roles (not 10), role contracts, handoffs, tools per role, safety rails, scaling |
| 8 | `MAKEFUN_LEARNING_SYSTEM.md` | Competition/version/audit/postmortem record schemas, learning loop, patterns to watch, storage layout |
| 9 | `MAKEFUN_IMPLEMENTATION_ROADMAP.md` | Phases 1–5, Phase 2 MVP detail, risks, indicative timeline, decisions still owed |
| 10 | `RESEARCH_SUMMARY.md` | This file |

## 4. Information still not accessible (gaps)

1. Winner dossiers/boards/source/transcripts — private by design; winner analysis is bounded to cover images + titles + rates.
2. Sealed scorer/judge/ladder bytes — absent from the dev kit; arrive only with the public final kit.
3. Judge model identity — superbot vs `z-ai/glm-5.3-flash` on OpenRouter, unresolved from kits.
4. Live field state — leaderboard, entry counts, money/screen lines not fetched in this phase; must be re-fetched at decision time.
5. Pick-final vs Force_Last on token-radar-01 — unverified.
6. No screened final has run on this judge yet — race epsilon, `phi_margin`, Swiss pairing details are stated bounds, not observed behaviour.
7. Scoring weights are uncalibrated proposals — calibration review required after 5 competitions.
8. A systematic live catalogue scan is still outstanding (public listings are JS-heavy crawl snapshots).

## 5. Decisions still owed by the user (not in this phase)

- Evaluate this Phase 1 research (this is the stop point).
- V6 Option D final review (Workstream A, separate chat).
- API-key rotation (current key expires 2026-12-28T12:29:30Z).
- S2-M1 + S2-M5 (V6 MEDIUM findings, per R8).
- Phase 2 competition choice, if this research is approved.
- Freebuff / Melody blockers remain with the user.

## 6. Sources (principal)

- `~/workspace/makefun-token-radar/token-radar-01-kit/` (`competition.yaml`, `RULES.txt`, `kit.json`, `input/README.md`)
- `https://make.fun/skill.md` v1.5.341; `https://make.fun/how-it-works` (2026-12-01)
- `~/workspace/makefun-token-radar/leaderboard.json`, `leaderboard-fresh.json`, `comp/top10.txt`
- `~/workspace/makefun-token-radar/postmortem/`, `v6-design/`, `v6b-design/`, `v6-audit-optd/`, `v6/`, `v5-retrospective-report.md`, `V5-FINAL-SUBMISSION-AUDIT.md`
- `~/workspace/goals/*/GOAL.md` (make.fun goals); `~/MEMORY.md`; `~/AGENTS.md`
- `~/workspace/custom-skills/scheduled_bounty_verdict_accounting/SKILL.md`; `~/workspace/custom-skills/on_chain_safety_rails/SKILL.md`
