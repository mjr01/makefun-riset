# Roadmap — Revised (Phase 1.5 Audit, Stream 3)

> **Project:** Make.fun Autonomous Competition Hunter — Phase 1.5 Independent Research Audit
> **Research date:** 2026-12-01 (WIB) | **Status:** Phase 1.5 revised edition — audit revision of Phase 1 `MAKEFUN_IMPLEMENTATION_ROADMAP.md`
> **Purpose:** Re-evaluate the roadmap with quantified acceptance criteria, explicit prerequisites, no artificial deadlines, and no scaling before the MVP has demonstrated positive expected value and acceptable failure rates.
> **Rule (retained from Phase 1):** each phase ends with a stop for user evaluation. No phase auto-starts the next.
> **Related docs:** `../06-autonomous-workflow/WORKFLOW.md`, `../06-autonomous-workflow/SAFETY-AND-APPROVAL-GATES.md`, `../07-learning-system/LEARNING-SYSTEM.md`, `../../09-audit/PHASE-1-AUDIT-MATRIX.md` (R-01–R-08).

## Summary

Phase 1's roadmap had the right phase shape but three material defects: (1) Phase 2's exit criteria could be satisfied by a failed entry — no quantified definition of MVP success; (2) Phase 5's acceptance criterion ("5 competitions with prepared-but-unsubmitted entries") is incoherent, because prepared entries go stale and unsubmitted entries produce no learning signal; (3) the phase arithmetic does not add up — the calibration review "after 5 competitions" is a Phase 4 prerequisite, but Phases 2 + 3 yield only 4 competitions. This revision fixes all three, removes the indicative timeline (it had no basis), and makes the API-key rotation a Phase 2 entry gate instead of a footnote.

## 1. Phase map

| Phase | Goal | Entry gates (prerequisites) | Exit criteria (all must hold) | User decision needed |
|---|---|---|---|---|
| **Phase 1 — Intelligence Research** (done) | 10 research documents + this audit's revisions | — | Docs written; gaps listed; no repo changed, no quota used | Evaluate this research; approve / revise / stop |
| **Phase 2 — Hunter MVP** (single competition, single track) | Scout + Research + Strategy + Builder + QA + Auditor + Submission Manager working end-to-end on ONE new competition | Phase 1 approved; API-key rotation decided (G6) or key verified valid for the whole competition window; competition chosen (G1) and build budget approved (G2) | §2 acceptance criteria (quantified) all met | Approve competition choice + build budget; approve submission (G4) if one is made |
| **Phase 3 — Recurring volume** (news-image class) | Parameterised template for a daily recurring format: fixed rubric map, fixed image pipeline, daily go/no-go against live lines | Phase 2 exit criteria met; template audited once (verdict A) | 3 consecutive daily runs with postmortems; EV per run tracked vs predicted; zero unapproved submissions | Approve the template and the daily quota budget |
| **Phase 4 — Parallel tracks** | Scout feeding multiple tracks; Builder capacity managed explicitly | Calibration review complete (≥5 resolved competitions — see §4 for the arithmetic); Phase 3 exit criteria met | 2 competitions in parallel without transcript-session collisions; zero unapproved submissions; zero quota spent on cosmetics or refusals | Approve parallelisation and any new tooling spend |
| **Phase 5 — Bounded autonomy** | Hunter proposes competitions, builds, audits, and *prepares* submissions; human still approves every submission | Phase 4 exit criteria met; 5 consecutive competitions with zero unapproved submissions and zero quota wasted | Autonomy boundary documented and approved (see §5); the human approval gate for submissions is never removed | Approve the autonomy boundary itself |

## 2. Phase 2 detail — the MVP (quantified acceptance criteria)

**Choose the competition first, build second.** Use the ENR/h decision rule in `../04-competition-scoring/SCORING-FRAMEWORK.md` §3 (no hard blocker; E[gross] > C at P50; ENR/h (net, λ_user) ≥ 0 or labelled learning entry; P(prize) ≥ 5% at P50 or learning entry; quota feasible; deadline feasible; best ENR/h among candidates), deadline ≥7 days away (so audit + remediation fit — see Workflow §5). The Phase 1 weighted score (≥3.5/5, EV ≥$10) is retired, not recalibrated — see the Scoring Framework §8.

**MVP build order (mirrors the Workflow doc):**
1. Researcher shortlist → profile + rubric map → winner analysis (or NOT APPLICABLE with reason).
2. Strategy doc with go/no-go thresholds (live money/screen lines, or the analogue for that judging family).
3. Build (gate skeleton first) → QA (determinism, first-screenshot review, evidence-date distribution) → Independent audit (verdict A/B/C) → Final review (user) → Submission (only with separate G4 approval) → Monitoring → Postmortem.
4. Learning record written within 24 h of each stage's completion; prediction record written before any quota spend.

**The MVP is a success only if ALL of the following hold** (any one failing means the MVP did not demonstrate what it must before scaling):

| # | Acceptance criterion | Threshold | Why it matters |
|---|---|---|---|
| A1 | Gate pass | All build-time gate rows pass locally; kit `check` 0 fail | A Valid = 0 entry is a silent total loss |
| A2 | Audit verdict | A (PASS), or B fully remediated + re-audit A by a fresh Auditor | Independence and quality are the MVP's point |
| A3 | Transcript gate | All transcript-phase checks pass (16 for token-radar-01 per the live requirements, 2026-12-01), or skip-as-note with the consequence understood and recorded | A rejected entry earns nothing regardless of quality |
| A4 | Positive expected value | Predicted EV (P50) > build cost, where build cost includes agent time + quota opportunity cost; OR the entry is explicitly approved as a learning entry with the expected loss stated | "Positive EV" must be measured against cost, not asserted |
| A5 | Failure rates | Zero unapproved submissions; zero quota spent on cosmetics, refusals, or duplicate snapshots; zero CRITICAL/HIGH findings open at submission | Acceptable failure rates are zero for irreversible actions |
| A6 | Learning loop closed | Prediction record written before the submission; postmortem written within 24 h of the final result (or recorded INCOMPLETE with the missing outcome named); cost recorded | Without the loop, the MVP teaches nothing |
| A7 | Deadline discipline | No stage started in violation of the Workflow §5 cutoffs without an explicit user override | Deadline pressure is where unaudited submissions happen |

**What the MVP deliberately does NOT include:** side-market betting (needs a separate "Bet on markets" permission and user-funded USDC — out of scope until the core loop works); multi-competition parallelism; any new credential or account creation; any submission without G4 approval.

## 3. Phase 3 detail — recurring volume

- **Template audit:** the template (fixed rubric map, fixed image pipeline) is audited once, verdict A, before the first daily run. Each daily run is QA-checked against the template (determinism, first-screenshot review) — a run that deviates from the template needs a fresh audit, not a QA pass.
- **Daily go/no-go:** each run is decided against the live lines that day. A run whose predicted EV (P50) is below the daily cost is skipped, and the skip is recorded (a skip is a decision with a prediction record, not an absence).
- **Counting:** 3 daily runs of one recurring format count as **1 independent observation** for calibration purposes (Learning System §6.4) — they share template, judge, and field dynamics. Phase 3 therefore contributes 1 calibration observation, not 3.

## 4. Phase 4 detail — parallel tracks, and the arithmetic fix

Phase 1 required a calibration review "after 5 competitions" before Phase 4, but Phases 2 + 3 yield 1 (MVP) + 1 (recurring template, counted as one independent observation) = **2 independent observations**, not 5. The arithmetic did not add up. Corrected sequencing:

- Phase 4 entry requires **5 resolved competitions** (per Learning System §6) — which means, after Phases 2 and 3, **3 more single-competition tracks** (Phase 2-style, each with its own postmortem and prediction records) before parallelisation is considered.
- Those 3 tracks are not a new phase; they are repetitions of the Phase 2 loop, each requiring G1/G2/G4 approvals. They are the price of calibration.
- **Parallel-track acceptance:** 2 competitions in parallel with no transcript-session collisions (detected by: sessions from one competition's window appearing in another's bundle — the Submission Manager checks the `thinking_in_window` timestamps per bundle before submission), zero unapproved submissions, zero quota spent on cosmetics or refusals.

## 5. Phase 5 detail — bounded autonomy (redefined)

Phase 1 defined Phase 5 success as "5 competitions with prepared-but-unsubmitted entries awaiting human approval". That criterion is incoherent: prepared entries go stale (lines move, deadlines pass, kits change), building 5 entries and submitting none spends the full build cost for zero EV and zero learning signal (no rating feedback). **Replaced with:**

**Bounded autonomy means:** the Hunter may, without asking first, (a) scan the catalogue, (b) shortlist and score competitions, (c) draft strategy docs, and (d) prepare build plans. It may **not**, without explicit human approval, (a) start a build (G2), (b) spend quota, (c) submit anything (G4), (d) claim a prize (G5), (e) publish anything (G7).

**Bounds (all hard):**
- Max 1 build in flight at a time unless Phase 4 exit criteria are met.
- Max quota spend per competition: the budgeted slots in the approved build plan; the last slot is never spent without a fresh G4.
- Max build cost per competition: the approved build budget (G2); exceeding it stops the build and escalates to the user.
- Every prepared submission has an expiry: if the user does not approve it before the competition deadline (minus the Workflow §5 cutoffs), it lapses and is recorded as prepared-not-submitted — it is not carried to the next competition.
- The human approval gate for submissions is never removed. Any proposal to remove it requires a new, separate user decision outside this roadmap.

**Phase 5 acceptance:** 5 consecutive competitions run under these bounds with zero unapproved submissions, zero quota wasted, and zero bound violations — then the user evaluates whether the bounds should stay, tighten, or (only by explicit decision) loosen.

## 6. Risks and mitigations

| Risk | Mitigation | Phase |
|---|---|---|
| Judge model / rubric changes between kit download and submission | Re-read `requirements` endpoint + kit at submission time; audit re-checks the rubric text | 2–5 |
| Money/screen lines move before submission | Re-fetch live leaderboard at the go/no-go decision; state the fetch time in the decision | 2–5 |
| Transcript gate fails silently (thin `thinking_reproduces` margin) | Transcript plan in PROJECT PLANNING; QA checks authored share before audit | 2–5 |
| API key expires (current key expires 2026-12-28) | **Phase 2 entry gate:** rotation decided (G6) or key verified valid for the whole competition window before BUILD starts | 2 |
| Kit CLI Node fetch cannot reach make.fun here | Use curl + local Node crypto (AGENTS.md quirk); never "fix" it by creating a new keypair | 2–5 |
| Duplicate / copied entry refused | Snapshot-first-account rule checked before submission; never copy another entry's files; own-snapshot check in the Submission Manager | 2–5 |
| Over-investing in model tweaks that don't move rating | V6 lesson: no tested model change cleared the noise floor (0.051) — require a held-out test that clears it before adopting a model change | 2–5 |
| Scoring weights uncalibrated | Calibration review after 5 resolved competitions (Learning System §6); weights are proposals until then; no weight change on correlated data | 2–4 |
| Prepared entries going stale (Phase 5) | Expiry rule (§5): unapproved prepared submissions lapse at the deadline cutoff and are recorded, not carried over | 5 |
| Parallel-track transcript collisions | Submission Manager checks `thinking_in_window` timestamps per bundle before submission; one session window per competition | 4–5 |

## 7. Timeline — sequencing, not dates

No artificial deadlines. Phases are sequenced by exit criteria, not by calendar dates, because phase duration depends on competition windows (which the Hunter does not control) and on user decisions at each gate (which cannot be scheduled).

| Item | Sequencing condition |
|---|---|
| Phase 1 review (user) | Awaiting evaluation — this is the stop point |
| Phase 2, one competition (discovery → postmortem) | Starts only after Phase 1 approval + G6 resolved + G1/G2 approved; duration is the competition's window (deadline ≥7 days away required) |
| Phase 3, recurring template (3 daily runs) | Starts only after Phase 2 exit criteria (§2) are met |
| 3 additional single-competition tracks (calibration) | After Phase 3; each is a Phase 2-style loop; required before Phase 4 |
| Phase 4, parallel tracks | Starts only after the calibration review (≥5 resolved competitions) |
| Phase 5, bounded full autonomy | Only after Phase 4 exit criteria are met |

**Hard date constraints that do affect sequencing (facts, not targets):** Token Radar entries close 2026-12-14 10:00 UTC (its V6 finalization is Workstream A, separate from this hunter); the current API key expires 2026-12-28T12:29:30Z — any Phase 2 competition whose window extends past that date needs G6 resolved first; Melody entries close 2026-12-02 08:00 UTC (already imminent/blocked — not a Phase 2 candidate).

## 8. Decisions the user still owes (not in this phase)

1. **Final review of V6 Option D** (Workstream A) — separate from this hunter; do not conflate it with hunter approval.
2. **API-key rotation** — current key expires 2026-12-28T12:29:30Z. Still undecided (noted 2026-12-01). Now a **Phase 2 entry gate**, not just a listed decision.
3. **S2-M1 + S2-M5** (V6 MEDIUM findings) — need a user decision per R8 (Workstream A).
4. **Phase 2 competition choice** — after evaluating this research.
5. **Freebuff / Melody blockers** — Minecraft (Freebuff-only) and Melody (SYMPHONY Prelude registration) remain blocked until the user acts; the hunter does not act for them.
6. **Learning-store location** — the private workspace path for the learning memory (see Learning System §9). Needed before Phase 2 starts.

## 9. Per-phase summary (objective, prerequisites, deliverables, acceptance criteria, risks, complexity, exit conditions)

| Phase | Objective | Prerequisites | Deliverables | Acceptance criteria | Key risks | Complexity | Exit condition |
|---|---|---|---|---|---|---|---|
| 2 — MVP | Prove the end-to-end loop on one new competition | Phase 1 approved; G6 resolved; G1 + G2 approved | Entry, test report, audit report (A), submission receipt (if G4), monitoring log, postmortem, prediction records | A1–A7 (§2) all met | Gate/transcript silent failure; deadline pressure; key expiry | Medium — one track, all roles, first-time integration | User evaluation stop; no auto-start of Phase 3 |
| 3 — Recurring | Prove a parameterised template sustains daily runs | Phase 2 exit criteria met; template audited (A) | Template + audit; 3 daily runs + postmortems; EV tracking | 3 consecutive runs; EV tracked vs predicted; zero unapproved submissions | Template drift; daily go/no-go fatigue; correlated outcomes mistaken for calibration | Low–Medium — template reuse, but daily cadence | User evaluation stop |
| 4 — Parallel | Prove 2 tracks run without collisions | Calibration review complete (≥5 resolved); Phase 3 exit met | 2 parallel entries + reports; collision checks | 2 in parallel, no transcript collisions, zero unapproved submissions, zero wasted quota | Transcript-session collision; Builder bottleneck; shared-ledger error | High — concurrency + shared state | User evaluation stop |
| 5 — Bounded autonomy | Prove the Hunter can propose and prepare within hard bounds | Phase 4 exit criteria met | Autonomy-boundary document; 5 competitions run under bounds | 5 consecutive competitions, zero unapproved submissions, zero wasted quota, zero bound violations | Bound creep; stale prepared entries; approval fatigue | Medium — mostly governance, not new building | User evaluation stop; bounds stay unless explicitly changed |

## 10. Sources

- Phase 1 `MAKEFUN_IMPLEMENTATION_ROADMAP.md` (audited; see `../../09-audit/PHASE-1-AUDIT-MATRIX.md` R-01–R-08)
- All 9 other Phase 1 documents in `~/workspace/makefun-hunter/`
- `~/workspace/makefun-token-radar/token-radar-01-kit/competition.yaml` (deadlines)
- `~/MEMORY.md` (API-key expiry, open decisions, blockers)
- Baseline repo `https://github.com/mjr01/makefun-riset`, branch `main`, HEAD `b96f8c50ffece953394bb26f1f82b725599c21bb`
