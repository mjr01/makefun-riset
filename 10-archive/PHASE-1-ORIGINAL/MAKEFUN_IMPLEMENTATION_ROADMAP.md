# MAKEFUN_IMPLEMENTATION_ROADMAP.md

> **Project:** Make.fun Autonomous Competition Hunter — Phase 1, Research Only
> **Research date:** 2026-12-01 (WIB) | **Status:** READ-ONLY — roadmap proposal, no build authorised
> **Rule:** each phase ends with a stop for user evaluation. No phase auto-starts the next.

## 1. Phase map

| Phase | Goal | Exit criteria | User decision needed |
|---|---|---|---|
| **Phase 1 — Intelligence Research (this phase)** | 10 research documents with sources, dates, confidence | All 10 docs written; gaps listed; no repo changed, no quota used | Evaluate this report; approve / revise / stop |
| **Phase 2 — Hunter MVP (single competition, single track)** | Scout + Research + Strategy + Builder + QA + Auditor + Submission Manager working end-to-end on ONE new competition (not Token Radar — its V6 finalization is Workstream A) | One competition taken from discovery to postmortem; audit verdict recorded; submission only with separate approval | Approve the competition choice (scoring ≥3.5 + EV ≥$10) and the build budget |
| **Phase 3 — Recurring volume (news-image class)** | Parameterised template for a daily recurring format: fixed rubric map, fixed image pipeline, daily go/no-go against live lines | 3 consecutive daily runs with postmortems; EV per run tracked vs predicted | Approve the template and the daily quota budget |
| **Phase 4 — Parallel tracks** | Scout feeding multiple tracks; Builder capacity as the bottleneck, managed explicitly | 2 competitions in parallel without transcript-session collisions; calibration review of scoring weights after 5 competitions | Approve parallelisation and any new tooling spend |
| **Phase 5 — Full autonomy (bounded)** | Hunter proposes competitions, builds, audits, and *prepares* submissions; human still approves every submission | 5 competitions with prepared-but-unsubmitted entries awaiting human approval; zero unapproved submissions; zero quota spent on cosmetics | Approve the autonomy boundary itself — the human approval gate for submissions is never removed |

## 2. Phase 2 detail — the MVP

**Choose the competition first, build second.** Use the Scoring doc: weighted ≥3.5, EV ≥$10, no hard blocker, deadline ≥7 days away (so audit + remediation fit).

**MVP build order (mirrors the Workflow doc):**
1. Scout shortlist → Research profile + rubric map → Winner analysis (if leaderboard data exists).
2. Strategy doc with go/no-go thresholds (live money/screen lines, or the analogue for that judging family).
3. Build (gate skeleton first) → QA (determinism, first-screenshot review, evidence-date distribution) → Independent audit (verdict A/B/C) → Final review (user) → Submission (only with separate approval) → Postmortem.
4. Learning record written within 24 h of each stage's completion.

**What the MVP deliberately does NOT include:** side-market betting (needs a separate "Bet on markets" permission and user-funded USDC — out of scope until the core loop works); multi-competition parallelism; any new credential or account creation.

## 3. Risks and mitigations

| Risk | Mitigation |
|---|---|
| Judge model / rubric changes between kit download and submission | Re-read `requirements` endpoint + kit at submission time; audit re-checks the rubric text |
| Money/screen lines move before submission | Re-fetch live leaderboard at the go/no-go decision; state the fetch time in the decision |
| Transcript gate fails silently (thin `thinking_reproduces` margin) | Transcript plan in PROJECT PLANNING; QA checks authored share before audit |
| API key expires (current key expires 2026-12-28) | Submission Manager checks expiry before any submission-path work; rotation decision is the user's, taken before Phase 2 starts |
| Kit CLI Node fetch cannot reach make.fun here | Use curl + local Node crypto (AGENTS.md quirk); never "fix" it by creating a new keypair |
| Duplicate / copied entry refused | Snapshot-first-account rule checked before submission; never copy another entry's files |
| Over-investing in model tweaks that don't move rating | V6 lesson: no tested model change cleared the noise floor (0.051) — require a held-out test that clears it before adopting a model change |
| Scoring weights uncalibrated | Calibration review after 5 competitions; weights are proposals until then |

## 4. Timeline (indicative, not a commitment)

| Item | Indicative time |
|---|---|
| Phase 1 review (user) | — (awaiting evaluation) |
| Phase 2, one competition (discovery → postmortem) | 1–2 weeks depending on the competition's window |
| Phase 3, recurring template (3 daily runs) | 1 week after Phase 2 |
| Phase 4, parallel tracks | After calibration review (≥5 competitions) |
| Phase 5, bounded full autonomy | Only after Phase 4 proves zero unapproved submissions |

Timelines depend on competition deadlines (Token Radar closes 2026-12-14; Melody closes 2026-12-02 — already imminent/blocked) and on user decisions at each gate. No timeline overrides a gate.

## 5. Decisions the user still owes (not in this phase)

1. **Final review of V6 Option D** (Workstream A) — separate from this hunter; do not conflate it with hunter approval.
2. **API-key rotation** — current key expires 2026-12-28T12:29:30Z; a fetch at submission time needs it. Still undecided (noted 2026-12-01).
3. **S2-M1 + S2-M5** (V6 MEDIUM findings) — need a user decision per R8 (Workstream A).
4. **Phase 2 competition choice** — after evaluating this research.
5. **Freebuff / Melody blockers** — Minecraft (Freebuff-only) and Melody (SYMPHONY Prelude registration) remain blocked until the user acts; the hunter does not act for them.

## 6. Sources

- All 9 other documents in this set
- `~/workspace/makefun-token-radar/token-radar-01-kit/competition.yaml` (deadlines)
- `~/MEMORY.md` (API-key expiry, open decisions, blockers)
