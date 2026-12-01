# Autonomous Workflow — Revised (Phase 1.5 Audit, Stream 3)

> **Project:** Make.fun Autonomous Competition Hunter — Phase 1.5 Independent Research Audit
> **Research date:** 2026-12-01 (WIB) | **Status:** Phase 1.5 revised edition — audit revision of Phase 1 `MAKEFUN_AUTONOMOUS_WORKFLOW.md`
> **Purpose:** Correct the pipeline's missing stages, unbound loops, token-radar-only assumptions, and absent deadline/quota/duplicate handling.
> **Related docs:** `SAFETY-AND-APPROVAL-GATES.md` (gates, stop conditions, failure recovery), `../05-agent-architecture/AGENT-ARCHITECTURE.md`, `../05-agent-architecture/AGENT-RESPONSIBILITY-MATRIX.md`, `../../09-audit/PHASE-1-AUDIT-MATRIX.md`.

## Summary

Phase 1's 12-stage pipeline was sound in shape but incomplete in the ways that matter operationally: it had no MONITORING stage, no deadline-proximity rule, no bounded remediation loop, no failure-recovery procedures, and a go/no-go checklist that only works for one competition family (token-radar class). This revision adds MONITORING, adds a bounded REMEDIATION loop, makes QUALIFICATION a named stage, and states per-stage automation levels, deadline rules, quota rules, and duplicate prevention explicitly.

## 1. Pipeline

```mermaid
flowchart TD
    A[DISCOVERY] --> B[QUALIFICATION]
    B -->|passes the ENR/h decision rule, no hard blocker| C[COMPETITION ANALYSIS]
    B -->|fails bar| STOP1([STOP — do not build to fill time])
    C --> D[RUBRIC EXTRACTION]
    D -->|rubric unmappable| STOP2([STOP — record gap, do not guess rubric])
    D --> E[WINNER ANALYSIS]
    E --> F[STRATEGY]
    F --> G[PROJECT PLANNING]
    G --> H[BUILD]
    H --> I[TESTING]
    I -->|determinism or gate fail| STOP3([STOP — fix, do not send to audit])
    I --> J[INDEPENDENT AUDIT]
    J -->|verdict A| K[FINAL REVIEW]
    J -->|verdict B/C| R[REMEDIATION — max 2 cycles]
    R --> I2[RE-TESTING]
    I2 --> J2[RE-AUDIT — fresh Auditor]
    J2 -->|verdict A| K
    J2 -->|verdict B/C after 2 cycles| STOP4([STOP — drop or escalate to user])
    K -->|user approves this submission| L[SUBMISSION]
    K -->|user does not approve| STOP5([STOP — entry stays unsubmitted])
    L --> M[MONITORING]
    M --> N[POSTMORTEM]
    N --> END([STOP — record, wait for user evaluation])
```

## 2. Stage definitions

"Automation level" uses four values: **AUTO** (safe to run without a human in the loop), **AGENT** (an agent runs it; a human reviews the handoff), **HUMAN** (a human decides), **AUDIT** (a separate independent agent checks it). **NEVER AUTO** marks steps that must never be automated.

| Stage | Owner | Automation | Input | Output | Pass criteria |
|---|---|---|---|---|---|
| DISCOVERY | Researcher | AGENT | Live catalogue (no-key leaderboard/requirements endpoints, kit downloads) | Shortlist with prize, places, deadline, entrant density, type | Shortlist scored; every entry carries fetch dates |
| QUALIFICATION | Researcher → Coordinator | AGENT proposes, HUMAN decides | Shortlist + ENR/h evaluation | Go/no-go per competition | Passes the ENR/h decision rule (`../04-competition-scoring/SCORING-FRAMEWORK.md` §3: no hard blocker, E[gross] > C at P50, ENR/h (net, λ_user) ≥ 0 or labelled learning entry, P(prize) ≥ 5% at P50 or learning entry, quota feasible, deadline feasible, best ENR/h among candidates); ENR/h reported as a range (P10/P50/P90), never a point |
| COMPETITION ANALYSIS | Researcher | AGENT | Kit (`competition.yaml`, `RULES.txt`, `kit.json`, `input/`) | Competition profile: protocol, output format, gate rows + limits, quota, payout curve, escrow route, deadlines | All gate limits, quota, and deadlines extracted verbatim with sources; quota re-read from the live requirements endpoint, never assumed; unknowns listed explicitly |
| RUBRIC EXTRACTION | Researcher | AGENT | Judge prompt + rubric (from RULES.txt), gate, snapshot/README | Rubric map: each criterion → proving artefact → judge reading location → verification method | Every criterion mapped; no criterion left as "general quality" |
| WINNER ANALYSIS | Researcher | AGENT | Saved leaderboard JSON, cover images, titles, final heat record (when published) | Winner report: Top 10/20 table, evidenced patterns (FAKTA vs INFERENSI), what cannot be known | No claim about private dossiers; every pattern labelled with confidence + provenance; causal claims forbidden without margins/opponents. **If no leaderboard data exists, record NOT APPLICABLE with reason and proceed.** |
| STRATEGY | Strategist | AGENT | Rubric map + winner report + scoring | Strategy doc: priorities in rubric order, differentiation, time/cost allocation, go/no-go thresholds | Strategy cites rubric criterion + gate row + live line (or the analogue for that judging family) + quota cost for every major choice; cites ≥1 prior lesson |
| PROJECT PLANNING | Strategist | AGENT | Strategy | Build plan: file layout, model design, evidence plan (per-row dates), transcript plan, test plan, quota budget | Evidence-date plan present; transcript plan present (session window, anchor, ≥30% authored); quota budget reserves ≥2 slots |
| BUILD | Builder | AGENT | Plan + starter kit | Working entry: `main.ts`, dashboard, board, dossier, screenshots, transcripts | Gate skeleton passes first; first screenshot shows ranking rows; source under the judge's byte cap |
| TESTING | QA (fresh agent) | AGENT | Built entry | Test report: gate rows, determinism two-build, interval checks, evidence-date distribution, negative tests | Determinism: two builds byte-identical; intervals contain point estimates; evidence distribution asserted; negative tests pass. **Build-time gates and submission-time gates are reported separately** (see §4) |
| INDEPENDENT AUDIT | Auditor (fresh agent) | AUDIT | Built entry + test report | Audit report with verdict **A (PASS) / B (CONDITIONAL) / C (FAIL)**, findings graded CRITICAL/HIGH/MEDIUM/LOW/INFO | Auditor is a different agent with no build involvement; read-only mandate; invariants re-computed independently with its own tooling, not copied, not from a shared harness with QA |
| REMEDIATION | Builder (fresh mandate) | AGENT | Audit findings (B/C) + separate user authorisation | Fixed entry + remediation report | Bounded: **max 2 cycles per version**; each cycle re-enters TESTING then RE-AUDIT with a fresh Auditor |
| FINAL REVIEW | User (human) | HUMAN | Audit report + built entry + fresh live lines | User decision: approve / remediate / drop — recorded with gap numbers | No submission without this explicit, separate approval for *this* submission |
| SUBMISSION | Submission Manager | AGENT executes, HUMAN approves | Final-review approval + fresh live lines + API-key validity check | Submission receipt, dev rating, interval, rank | Kit `check` 0 fail; transcript gate understood; submission uses a budgeted quota slot; receipt + rating recorded by submission ID |
| MONITORING | Submission Manager | AGENT (polling) | Submission ID, receipt | Monitoring log: dev rating, final result, prize-claim status | Dev rating checked within 24 h of submission; final result recorded when published; prize claimed only with user approval |
| POSTMORTEM | Learning Agent + Coordinator | AGENT | Receipt, rating, final result, audit trail | Postmortem: what changed vs previous version, hypotheses graded VERIFIED / STRONGLY_SUPPORTED / PLAUSIBLE / UNKNOWN, lessons for Learning System | Every rating gap analysed with margins/opponents acknowledged as unobserved; no causal claim without evidence; incomplete outcomes recorded as INCOMPLETE, not closed |

## 3. What may be automated, what may not

| Class | Stages / steps | Rule |
|---|---|---|
| **Safe to automate (AUTO)** | Catalogue polling; leaderboard fetching; kit downloading; local builds; test-suite execution; determinism checks; quota-ledger arithmetic | No quota spent, no credentials touched, no irreversible action. Results are logged, not trusted blindly. |
| **Agent-run, human-reviewed (AGENT)** | Research, strategy, planning, building, QA, audit, postmortem | Every handoff is a document the Coordinator verifies before the next stage starts. |
| **Requires human approval (HUMAN)** | Competition choice; build budget; remediation authorisation; **every submission**; every prize claim; API-key rotation | Each approval is specific to that action. Research approval ≠ implementation approval ≠ submission approval. |
| **Requires a separate audit (AUDIT)** | Any entry before submission; any remediation before re-submission | The auditor is always a fresh agent with no build involvement. |
| **NEVER automate** | Submission itself; restoring an old version via Force_Last; spending quota on a cosmetic change; hiding a bad metric; publishing dossiers/boards/transcripts/judge answers; creating a new keypair or credential | These are irreversible, quota-spending, or privacy-breaking. Any agent attempting them stops the pipeline and reports to the user. |

## 4. Build-time vs submission-time gates

Phase 1's TESTING stage conflated these; the V6 audit established the distinction and this workflow enforces it. Every test report labels each check:

| Class | Examples | Failure consequence |
|---|---|---|
| Build-time gates | Gate-row checks that run locally; determinism (two builds byte-identical); interval containment; evidence-date distribution; negative tests | STOP the pipeline. Fix before audit. Do not send to audit to "see what happens". |
| Submission-time gates | Kit-level mismatch against the live site level (test 7 pattern); live money/screen lines; transcript-gate checks that depend on receipt time; quota availability | Record as SUBMISSION-TIME with the live value and fetch time. They do not fail the build; they gate the submission decision. A submission-time failure at submission time stops the submission, not the build. |

## 5. Deadline rules

No stage may start unless the remaining time fits the stages after it. The Coordinator enforces these cutoffs (design judgements — the numbers are policy, not platform facts):

| Rule | Value |
|---|---|
| Do not start BUILD unless audit + remediation + final review fit before the deadline | ≥72 h remaining, or an explicit user override with the risk stated |
| Do not start REMEDIATION unless re-test + re-audit + final review fit | ≥48 h remaining, or an explicit user override |
| Do not submit in the last 6 h without a fresh live-lines fetch | Lines must be fetched within 1 h of the submission decision |
| Deadline passed | Pipeline stops. An unsubmitted entry is recorded as built-not-submitted. No late submission is attempted. |

## 6. Quota rules

- **Quota is per competition, read live.** The "5/day, 10 total" figure is verified for token-radar-01 (Tier 1: `RULES.txt` line 303; `competition.yaml` line 193). It is **not** a platform constant: quotas differ per competition, and a platform overlay also applies — country-tier daily caps, 50 submissions/day per account, and a hard limit of **40 entries per account** (`max_entries_per_account: 40`, live requirements `quota` object, read 2026-12-01; this resolves the "10 vs 40" discrepancy — 10 is the per-competition total, 40 the per-account cap). For every competition, the Submission Manager reads quota from that competition's live requirements endpoint at QUALIFICATION and again at SUBMISSION. Never assume 10.
- **Budget:** reserve ≥2 slots for post-audit fixes. A version that spends a slot must beat the previous version's *live* lines, not its own hopes — unless the user explicitly approves a learning entry.
- **Ledger:** one append-only ledger of submission IDs per competition. Totals are recomputed from distinct IDs, never from run reports.
- **Last slot:** never spend the last slot on a cosmetic change. Never spend a slot to hide a bad metric.
- **Refusals:** whether a refused submission consumes a quota slot is unverified (U-01). Until verified, assume it might, and treat a refusal as a spent slot in the ledger with a note.

## 7. Duplicate-submission prevention

1. **Own-snapshot check (pre-submit):** before spending a slot, the Submission Manager compares the entry's snapshot hash against the ledger's prior submissions for that competition. A byte-identical re-submission of the user's own snapshot is refused by the Submission Manager (pointless spend) unless the user explicitly approves it with a stated reason.
2. **First-account rule (pre-submit):** the snapshot-first-account rule (a later account's identical snapshot is refused) is checked against the user's own prior submissions; a snapshot identical to another account's entry cannot be checked directly (dossiers are private), so the Builder must attest the entry is agent-written from the plan, not copied — and the audit verifies that attestation against the transcripts.
3. **Force_Last discipline:** Force_Last makes the most recent submission the final entry. Restoring an old version is therefore a *new submission* that spends a slot and needs a fresh approval with live lines. It is never a free undo.
4. **Ledger as the single source of truth:** if the ledger and a run report disagree, the ledger (distinct IDs, verified via API) wins.

## 8. Evidence-missing handling (per stage)

| Situation | Handling |
|---|---|
| Rubric not in kit | STOP after RUBRIC EXTRACTION. Record the gap. Do not guess the rubric. |
| No leaderboard data (new competition) | WINNER ANALYSIS recorded as NOT APPLICABLE with reason. Proceed. |
| Payout curve unknown | QUALIFICATION proceeds with EV as a range whose upper bound assumes the worst plausible curve; the unknown is stated in the decision brief. Do not assume the most generous curve. |
| Entrant counts unknown | Density scored as UNKNOWN; EV uses the widest plausible entrant range. |
| Live lines unavailable at decision time | FINAL REVIEW cannot approve a submission. Record the fetch failure; retry once; if still unavailable, stop. |
| Evidence dates missing per row | The row is labelled batch-date or undated in the build; TESTING asserts the distribution; the audit re-checks it. Never label a batch date as a per-row check. |

## 9. Sources

- Phase 1 `MAKEFUN_AUTONOMOUS_WORKFLOW.md` (audited; see `../../09-audit/PHASE-1-AUDIT-MATRIX.md` W-01–W-11)
- Phase 1 `MAKEFUN_JUDGING_INTELLIGENCE.md` (gate rows, transcript gate, money/screen lines, Force_Last)
- Phase 1 `MAKEFUN_SUBMISSION_STRATEGY.md` (go/no-go checklist — token-radar-specific; generalised here)
- `~/workspace/makefun-token-radar/token-radar-01-kit/RULES.txt` lines 299, 303 (snapshot rule, quota — re-verified by this audit, 2026-12-01)
- `~/workspace/makefun-token-radar/token-radar-01-kit/competition.yaml` lines 193, 431–432 (quota, Force_Last — re-verified by this audit, 2026-12-01)
- `~/workspace/custom-skills/scheduled_bounty_verdict_accounting/SKILL.md` (distinct-ID accounting)
- V6 audit + remediation + re-audit history (build-time vs submission-time gate distinction; remediation loop precedent)
