# MAKEFUN_AUTONOMOUS_WORKFLOW.md

> **Project:** Make.fun Autonomous Competition Hunter — Phase 1, Research Only
> **Research date:** 2026-12-01 (WIB) | **Status:** READ-ONLY — workflow design proposal
> **Note on scope:** Token Radar V6 finalization (F1/F2, S2-M1/S2-M5, submission readiness) is a separate workstream (Workstream A, commissioned 2026-12-01 ~19:56 WIB in another chat). This workflow does not repeat that work; it consumes its findings as inputs where shareable.

## 1. Pipeline

```
DISCOVERY → COMPETITION ANALYSIS → RUBRIC EXTRACTION → WINNER ANALYSIS
→ STRATEGY → PROJECT PLANNING → BUILD → TESTING → INDEPENDENT AUDIT
→ FINAL REVIEW → SUBMISSION → POSTMORTEM
```

Each stage has defined inputs, outputs, pass criteria, and authority limits. **No stage may skip the gate of the stage before it.** A build that starts before rubric extraction is finished is not "fast" — it is un-auditable.

## 2. Stage definitions

| Stage | Input | Output | Pass criteria | Authority |
|---|---|---|---|---|
| DISCOVERY | Live catalogue (no-key leaderboard/requirements endpoints, kit downloads) | Shortlist of competitions with prize, places, deadline, entrant density, type | Shortlist scored with the Competition Scoring rubric (≥3.5 + EV ≥$10 + no hard blocker to proceed) | Scout Agent — read-only; may download kits, may NOT register, submit, or use quota |
| COMPETITION ANALYSIS | Kit (`competition.yaml`, `RULES.txt`, `kit.json`, `input/`) | Competition profile: protocol, output format, gate rows + limits, quota, payout curve, escrow route, deadlines | All gate limits, quota, and deadlines extracted verbatim with sources; unknowns listed explicitly | Competition Research Agent — read-only |
| RUBRIC EXTRACTION | Judge prompt + rubric (from RULES.txt), gate, snapshot/README | Rubric map (§2 of Submission Strategy doc): each criterion → proving artefact → judge reading location → verification method | Every criterion mapped; no criterion left as "general quality" | Judging Intelligence Agent — read-only |
| WINNER ANALYSIS | Saved leaderboard JSON, cover images, titles, final heat record (when published) | Winner report: Top 10/20 table, evidenced patterns (FAKTA vs INFERENSI), what cannot be known | No claim about private dossiers; every pattern labelled with confidence + provenance; causal claims forbidden without margins/opponents | Winner Analyst Agent — read-only |
| STRATEGY | Rubric map + winner report + scoring | Strategy doc: priorities in rubric order, differentiation, time/cost allocation, go/no-go thresholds (live money/screen lines) | Strategy cites rubric criterion + gate row + live line + quota cost for every major choice | Strategy Agent |
| PROJECT PLANNING | Strategy | Build plan: file layout, model design, evidence plan (per-row dates), transcript plan, test plan, quota budget | Evidence-date plan present; transcript plan present (session window, anchor, ≥30% authored); quota budget reserves ≥2 slots | Strategy Agent / Builder lead |
| BUILD | Plan + starter kit | Working entry: `main.ts`, dashboard, board, dossier, screenshots, transcripts | Gate skeleton passes first; first screenshot shows ranking rows; source <64 KB | Builder Agent — writes code; agent-written, not copied |
| TESTING | Built entry | Test report: 12-test-style suite (gate rows, determinism two-build, interval checks, evidence-date distribution, negative tests) | Determinism: two builds byte-identical; intervals contain point estimates; evidence distribution asserted; negative tests pass | QA Agent — separate from Builder |
| INDEPENDENT AUDIT | Built entry + test report | Audit report with verdict **A (PASS) / B (CONDITIONAL) / C (FAIL)**, findings graded CRITICAL/HIGH/MEDIUM/LOW/INFO | Auditor is a different agent with no build involvement; read-only mandate unless remediation is separately authorised; invariants re-computed independently, not copied | Independent Auditor — read-only unless remediation authorised |
| FINAL REVIEW | Audit report + built entry | User decision: approve / remediate / drop — recorded with gap numbers (our rate, money line, screen line, gap) | No submission without this explicit, separate approval for *this* submission | User (human) — agent presents, does not decide |
| SUBMISSION | Final-review approval + fresh live lines | Submission receipt, dev rating, interval, rank | Kit `check` 0 fail; transcript gate understood; submission uses a budgeted quota slot; receipt + rating recorded by submission ID | Submission Manager — the only stage that spends quota |
| POSTMORTEM | Receipt, rating, final result, audit trail | Postmortem: what changed vs previous version, hypotheses H1–H8 graded VERIFIED / STRONGLY_SUPPORTED / PLAUSIBLE / UNKNOWN, lessons for Learning System | Every rating gap analysed with margins/opponents acknowledged as unobserved; no causal claim without evidence | Learning Agent + Strategy Agent |

## 3. Handoffs and stop conditions

- **Stop after DISCOVERY** if no competition clears the scoring bar — do not build to fill time.
- **Stop after STRATEGY** if the rubric cannot be mapped (e.g. judge prompt not in kit) — record the gap, do not guess the rubric.
- **Stop after TESTING** if determinism fails or the gate fails — do not send to audit to "see what happens".
- **Stop after AUDIT verdict B/C** until remediation is separately authorised — audit approval ≠ build approval ≠ submission approval. Each needs its own explicit user decision.
- **Stop after FINAL REVIEW** if the user does not approve — the entry stays unsubmitted, however good the audit.
- **Never auto-submit.** Submission is the only irreversible, quota-spending stage; it always waits for the user.

## 4. Quota and cost controls

- Quota ledger: one append-only ledger of submission IDs per competition (cf. the scheduled-bounty verdict-accounting skill: recompute totals from distinct submission IDs, never from run reports).
- Budget: 10 total / 5 per day per competition. Reserve ≥2 slots for post-audit fixes. A version that spends a slot must beat the previous version's *live* lines, not its own hopes.
- Build cost is public (total cost + time) but no reward is paid on it. Track it for learning, not for optimisation — a cheap entry that fails the gate is more expensive than a costly one that passes.

## 5. Failure modes this workflow is designed to prevent

| Failure (observed in our history) | Workflow defence |
|---|---|
| V4 regression: statistically defensible model, rubric-literal failure | Rubric extraction before model design; criterion-2 inputs mandatory unless deviation is labelled |
| V5 first screenshot shows zero ranking rows | First-screenshot review as a formal TESTING gate |
| Evidence dates conflated (batch vs per-row) | Evidence-date distribution assertion in TESTING; audit re-checks it |
| Test 7 treated as build failure | TESTING distinguishes build-time vs submission-time gates; audit labels them |
| `thinking_reproduces` 31.4% vs 30% bar | Transcript plan in PROJECT PLANNING; QA checks authored-line share before audit |
| Counting already-judged verdicts as new (Delphi lesson) | Submission ledger by distinct ID; postmortem recomputes from API, never from reports |
| Spending quota on cosmetics / hiding bad metrics | Go/no-go checklist in SUBMISSION; quota budget in PLANNING |
| Submitting V3/V5 again via Force_Last without fresh decision | FINAL REVIEW is per-submission, with live lines re-fetched |

## 6. Sources

- Token Radar V3–V6 postmortem, V6 design, V6-B evaluation, audit + remediation reports (see Winner doc §7)
- `~/workspace/custom-skills/scheduled_bounty_verdict_accounting/SKILL.md` (distinct-ID accounting, novelty by ingestion speed, report-only-what-changed)
- `~/workspace/makefun-token-radar/token-radar-01-kit/RULES.txt` (gates, quota, transcript gate)
