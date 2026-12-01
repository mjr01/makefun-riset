# Safety and Approval Gates (Phase 1.5 Audit, Stream 3)

> **Project:** Make.fun Autonomous Competition Hunter — Phase 1.5 Independent Research Audit
> **Research date:** 2026-12-01 (WIB) | **Status:** Phase 1.5 revised edition
> **Purpose:** The single authoritative list of what needs human approval, what stops the pipeline, how failures recover, and how submission and audit independence are protected. If this document and any other hunter document disagree, this document wins on safety matters.
> **Related docs:** `WORKFLOW.md` (pipeline), `../05-agent-architecture/AGENT-RESPONSIBILITY-MATRIX.md` (per-role contracts), `../07-learning-system/LEARNING-SYSTEM.md`.

## 1. Human approval gates

Every gate below requires **explicit user approval for that specific action**, stated in the user's own words for that action, after the user has seen the numbers. Silence is not approval. A prior approval never covers a later action.

| # | Gate | When | What the user must see before deciding | Who presents it |
|---|---|---|---|---|
| G1 | Competition choice | After QUALIFICATION | Shortlist scores, EV range (P10/P50/P90), hard blockers, deadline, quota cost | Coordinator |
| G2 | Build budget | After PROJECT PLANNING, before BUILD | Time/cost estimate, quota budget (with ≥2 slots reserved), deadline fit | Coordinator |
| G3 | Remediation authorisation | After audit verdict B/C | Audit report, findings by severity, remediation scope, cycle count (max 2), deadline fit | Coordinator |
| G4 | **Submission — per submission** | After FINAL REVIEW | Audit verdict (A, or B fully remediated + re-audit A), open findings (must be zero CRITICAL/HIGH/MEDIUM), live money/screen lines with fetch time, our rate + interval, gap in rate and in SE, quota remaining, submission ID of the version being replaced (Force_Last) | Coordinator via Submission Manager |
| G5 | Prize claim | After final result, if a prize is due | Prize amount, claim route, wallet, claim ID | Submission Manager |
| G6 | API-key rotation | Before any submission-path work if the key expires before the competition window ends | Key expiry date, rotation method, what breaks if rotation fails | Submission Manager |
| G7 | Publishing anything | Before any hunter artefact leaves the private workspace | Exact files, destination, who can read them | Coordinator |

**Approval separation rule (hard):** G1 ≠ G2 ≠ G3 ≠ G4. A research approval never authorises a submission; an implementation approval never authorises a submission; a submission approval covers exactly one submission of exactly one version. A re-submission after remediation needs a new G4.

## 2. Strict stop conditions

The pipeline stops — immediately, without completing the current stage's remaining work — when any of these is true. The Coordinator records the stop, the evidence, and tells the user. No role may override a stop condition.

| # | Stop condition | Trigger |
|---|---|---|
| S1 | No competition clears the qualification bar | QUALIFICATION: no shortlist entry passes the ENR/h decision rule (`../04-competition-scoring/SCORING-FRAMEWORK.md` §3), or all have hard blockers |
| S2 | Rubric unmappable | RUBRIC EXTRACTION: judge prompt or rubric not in the kit and not recoverable from public sources |
| S3 | Determinism or gate failure | TESTING: two builds differ, or a build-time gate fails |
| S4 | Audit verdict B/C without remediation authorisation | INDEPENDENT AUDIT: verdict B/C and the user has not authorised remediation (G3) |
| S5 | Remediation exhausted | REMEDIATION: 2 cycles used and the re-audit is still B/C |
| S6 | No user approval | FINAL REVIEW: user does not approve, or does not answer before the deadline cutoff (Workflow §5) |
| S7 | Submission-time gate failure | SUBMISSION: kit `check` fails, transcript gate rejects, live lines unavailable, API key expired, quota exhausted |
| S8 | Deadline passed | Any stage: entries close before the stage completes |
| S9 | Credential or key failure | Any submission-path work: API key expired/missing, keypair unavailable, signing fails |
| S10 | Independence violation | Any stage: Auditor found to have build involvement; QA found to have modified the entry; Builder found to have packaged its own transcripts; shared harness discovered between QA and Auditor |
| S11 | Privacy violation | Any stage: an agent attempts to publish a dossier, board, transcript, or judge answer, or to upload hunter artefacts to a third-party host |
| S12 | User stop | At any time, in any words: the user says stop, pause, or audit |

## 3. Failure recovery matrix

| Failure | First response | Recovery | If recovery fails |
|---|---|---|---|
| Determinism fails (two builds differ) | STOP (S3). Builder investigates; no audit. | Builder fixes the nondeterminism source, rebuilds, re-tests. | After 2 failed fix attempts: Coordinator escalates to user with the diff. |
| Gate row fails locally | STOP (S3). | Builder fixes; full re-test (not just the failed row — a fix can break another row). | Escalate to user; do not weaken the gate to pass. |
| Kit `check` fails at submission time | STOP (S7). Submission Manager reports the failure and its fix. | Fix the named issue; re-run `check`; re-audit only if the fix changed the entry (Coordinator decides, and records why). | Escalate to user; do not submit with a failing check. |
| Transcript gate rejects the submission | STOP (S7). Record the exact failed checks. | Return to Coordinator. Remediation is a new G3 decision: fix the transcript hygiene (e.g., re-run sessions inside the window, re-anchor) and re-submit only with a new G4. | If the rejection is structural (e.g., sessions predate the competition opening), the version is unsubmittable — drop it and record why. |
| Audit verdict B | STOP (S4) until G3. | Remediation (max 2 cycles) → re-test → re-audit with a fresh Auditor. | S5: drop or escalate to user. |
| Audit verdict C | STOP (S4) until G3. | Same loop as B. A C verdict on re-audit after remediation ends the version (S5). | Drop the version; record the postmortem. |
| Live lines unavailable at G4 | Cannot approve. Retry the fetch once after 15 min. | If the fetch succeeds, present G4 with the fetch time. | STOP (S7). No submission on stale lines. |
| API key expires before the window ends | STOP (S9). | G6: user decides rotation. No submission-path work until rotation is resolved. | Pipeline waits. Research stages may continue; submission-path stages may not. |
| Submission refused (e.g., snapshot already claimed) | STOP (S7). Record the refusal reason verbatim. | Do not retry the same snapshot. Coordinator presents the refusal to the user. | Treat as a spent slot in the ledger (U-01 unresolved — assume the conservative case). |
| Quota exhausted | STOP (S7). | No further submissions for that competition. The best submitted version stands (Force_Last). | Nothing to recover. Record the lesson. |
| Deadline near (cutoffs in Workflow §5) | Coordinator enforces the cutoff; the stage does not start. | User may override explicitly with the risk stated. | Without override, the pipeline stops at the cutoff. |
| Role fails to deliver / returns incomplete handoff | Coordinator stops the stage, records the blocker, tells the user. | Re-commission the role once with a narrowed mandate. | Escalate to user; never commission the next stage on an incomplete handoff. |

## 4. Submission protection

1. **One submission, one approval.** G4 covers exactly one submission of exactly one version. A second submission needs a second G4.
2. **Live numbers at decision time.** The G4 brief states the money/screen lines (or the analogue for that judging family), our rate + interval, and the gap — each with a fetch timestamp. Lines fetched more than 1 h before the decision are stale; re-fetch.
3. **Check before spend.** Kit `check` must pass (0 fail) immediately before submission, in the same session window as the submission. A `check` from yesterday does not cover today's submission.
4. **Transcript gate understood.** The Submission Manager states the transcript-gate outcome for this version, including any skip-as-note and its consequence (`handed_over` = ranked but no paid place — never submit a handed-over entry expecting a prize).
5. **Quota ledger updated in the same step.** The submission ID is written to the ledger when the receipt arrives, not later. If the receipt is lost, the Submission Manager verifies the submission via the API before recording anything.
6. **No cosmetic submissions.** A submission that only hides a bad metric is refused by the Submission Manager and reported to the user.
7. **Force_Last is a new submission.** Restoring an old version spends a slot and needs a fresh G4 with live lines. It is never a free undo.
8. **No submission in the last 6 h without fresh lines.** See Workflow §5.

## 5. Audit independence

1. The Auditor is a different agent from the Builder, with no build involvement, commissioned fresh per audit.
2. Re-audit after remediation uses a **fresh Auditor**, not the auditor of the original build (avoids anchoring).
3. The Auditor's mandate is read-only. It never modifies the entry, never remediates, never submits, never uses API/leaderboard/quota/credentials.
4. QA and the Auditor each run **their own checks with their own tooling**. They may share the specification of what to check, never the implementation. Agreement between two independent computations is the evidence; agreement between two runs of one harness is not.
5. Invariants are **re-computed, not copied**. If the Auditor's invariants differ from the Builder's, both values are recorded and the gap is named.
6. If an independence violation is discovered (S10), the pipeline stops, the affected audit is void, and a fresh audit is commissioned only after the violation is resolved and the user is told.
7. The Auditor's verdict is A/B/C. There is no "pass with unrecorded conditions". Conditions are findings with severities, or they do not exist.

## 6. Privacy rules

- Dossiers, boards, dashboard source, transcripts, and judge answers are **private by design**. The hunter never publishes them, never uploads them to a third-party host, and never uses them to train a shared model.
- Learning records store **summaries and numbers, not artefacts** (see Learning System §2).
- The learning store lives **outside any public repository** (see Architecture §4).
- Claim codes, API keys, keypairs, mnemonics, and passwords live in the Secure Vault / 0600 files only, never in chat, never in memory records, never in learning records.
