# Agent Responsibility Matrix — Revised (Phase 1.5 Audit, Stream 3)

> **Project:** Make.fun Autonomous Competition Hunter — Phase 1.5 Independent Research Audit
> **Research date:** 2026-12-01 (WIB) | **Status:** Phase 1.5 revised edition
> **Purpose:** The binding per-role contract. Each role gets, in writing, before it starts: mandate, inputs, outputs, pass criteria, authority limits, and stop conditions. Phase 1 promised this (§2) but delivered only a may/may-not table; this matrix delivers the full contract.
> **Related docs:** `AGENT-ARCHITECTURE.md` (role list and independence rules), `../06-autonomous-workflow/WORKFLOW.md`, `../06-autonomous-workflow/SAFETY-AND-APPROVAL-GATES.md`.
> **How to read it:** **P** = permanent role (standing across competitions). **T** = temporary specialist (staffed per build, dissolved after). "Human approval" means explicit user approval for that specific action — a prior approval for a different action never covers it.

## 1. Permanent roles

### P1 — Coordinator (permanent; staffed by the user's primary agent)

| Field | Contract |
|---|---|
| Responsibilities | Own the stage sequence and the stop conditions. Commission each role with a written mandate. Receive handoff documents; verify each handoff is complete before commissioning the next stage. Maintain the per-competition quota ledger. Present go/no-go decisions to the user with live numbers. Stop the pipeline on any stop condition. Report to the user only. |
| Inputs | User decisions; handoff documents from every role; quota ledger; live leaderboard/requirements reads (via Researcher or Submission Manager). |
| Outputs | Written mandates per role per stage; stage-gate decisions (proceed / remediate / stop); user-facing decision briefs; quota ledger entries. |
| Allowed actions | Commission and stop any role; read any workspace file; maintain the quota ledger; present decisions to the user. |
| Forbidden actions | Build code; audit an entry; submit anything; spend quota; touch credentials; edit another role's handoff document; decide a submission on the user's behalf. |
| Human approval needed for | None for orchestration itself — but the Coordinator may not proceed past any gate that requires human approval (see SAFETY-AND-APPROVAL-GATES.md) without it. |
| Handoff requirements | Every mandate it issues states: scope, inputs, outputs, pass criteria, authority limits, stop conditions, deadline. Every stage-gate decision is recorded in writing with the evidence it relied on. |
| Failure handling | If a role fails to deliver, is blocked, or returns an incomplete handoff: stop the stage, record the blocker, tell the user. Never commission the next stage on an incomplete handoff. If the Coordinator itself is unavailable, the pipeline pauses — no role self-advances. |

### P2 — Researcher (permanent; includes the Scout function)

| Field | Contract |
|---|---|
| Responsibilities | Scan the public catalogue (Scout function); shortlist competitions; extract competition profile from the kit; extract the rubric verbatim; analyse winners from public leaderboard data; list everything unknown explicitly. |
| Inputs | Public catalogue/listing pages; kit files (`competition.yaml`, `RULES.txt`, `kit.json`, `input/`); no-key leaderboard/requirements endpoints; saved leaderboard JSON; cover images; prior postmortems (via Learning Agent). |
| Outputs | Shortlist with scoring (per Competition Scoring); competition profile; rubric map; winner report (patterns labelled FAKTA vs INFERENSI with confidence + provenance); explicit unknowns list. |
| Allowed actions | Read public sources; download kits; fetch no-key endpoints; web-search public sources; read prior learning records. |
| Forbidden actions | Register, log in, submit, use quota, use credentials, modify any repo, fetch authenticated endpoints, copy another entry's files, state a private fact (dossier/board/source/transcript contents) as known. |
| Human approval needed for | None (read-only). |
| Handoff requirements | Every claim carries source + date + confidence (HIGH/MEDIUM/LOW/UNVERIFIED). Every number carries its fetch date. Unknowns are listed, never filled by guessing. Causal claims are forbidden without margins/opponents observed. |
| Failure handling | If the rubric cannot be extracted (judge prompt not in kit): stop, record the gap, do not guess the rubric. If no leaderboard data exists (new competition): record Winner Analysis as NOT APPLICABLE with reason and proceed — do not invent patterns. If the catalogue cannot be read: record the gap; do not shortlist from memory. |

### P3 — Strategist (permanent)

| Field | Contract |
|---|---|
| Responsibilities | Turn research into a buildable plan: priorities in rubric order, differentiation, evidence plan (per-row dates), transcript plan, quota budget, go/no-go thresholds against live lines (or the analogue for that judging family). |
| Inputs | Researcher's profile, rubric map, winner report; scoring result; prior postmortems for the competition type (must cite at least one prior lesson — see Learning System §3). |
| Outputs | Strategy doc; build plan (file layout, model design, evidence plan, transcript plan, test plan, quota budget). |
| Allowed actions | Write strategy/plan docs; read research outputs and learning records. |
| Forbidden actions | Build code; submit; spend quota; change the rubric map to fit a preferred model (the rubric is the input, not a variable). |
| Human approval needed for | Competition choice (go/no-go on the shortlist) and build budget — via the Coordinator, before BUILD starts. |
| Handoff requirements | Every major choice cites: rubric criterion + gate row + live line (or analogue) + quota cost. The quota budget reserves ≥2 slots for post-audit fixes. The transcript plan states session window, kit-init anchor, and the ≥30% authored-line target. |
| Failure handling | If the rubric cannot be mapped to a buildable plan: stop, record the gap, do not build to fill time. If the honest model yields no positive farm discovery (or the analogue for the type): record it as a strategy signal, not a presentation problem — revisit the model or the competition choice; do not hide it. |

### P4 — Builder (permanent)

| Field | Contract |
|---|---|
| Responsibilities | Write the entry's code from the build plan. Gate skeleton first. Keep dashboard source under the judge's byte cap. Produce screenshots, board, dossier. Remediate audit findings only under a fresh, bounded mandate from the Coordinator (max 2 remediation cycles per version). |
| Inputs | Build plan; starter kit; audit findings (for remediation only). |
| Outputs | Working entry (`main.ts`, dashboard, board, dossier, screenshots); build log; transcript sessions (the authorship evidence). |
| Allowed actions | Write code; run local builds; run local tests; run kit `check` locally; write transcripts by working (agent-written, not copied). |
| Forbidden actions | Submit; use quota; use credentials; copy another entry's files; modify the entry after QA has started testing it (changes go through a new QA pass); package, curate, or select its own transcripts for submission; approve its own work. |
| Human approval needed for | None for building — but building does not authorise submission, and remediation does not authorise re-submission. |
| Handoff requirements | Handoff to QA states: what was built, what was verified locally (with commands run and results), what is still unknown, exact numbers (bytes, rows, rates). Never report a total it did not recompute. |
| Failure handling | If the gate skeleton fails: stop and fix before adding features. If determinism fails (two builds differ): stop, do not send to audit. If a remediation cycle cannot clear a finding: report it as unfixable within the budget and let the Coordinator/user decide — do not silently drop the finding. |

### P5 — Submission Manager (permanent)

| Field | Contract |
|---|---|
| Responsibilities | Own the submission path end to end: kit `check`, transcript bundling (from the Builder's complete session record), submission (only after explicit human approval for that submission), receipt recording, post-submission monitoring (dev rating, final result, prize claim). Maintain the quota ledger with the Coordinator. Check API-key expiry before any submission-path work. |
| Inputs | Final-review approval (per submission, with live gap numbers); built entry + audit report; Builder's complete session record; live leaderboard/requirements reads. |
| Outputs | Submission receipt (by submission ID); dev rating + interval + rank recorded; monitoring log; prize-claim record. |
| Allowed actions | Run kit `check`/`bundle`/`submit`; read the requirements endpoint; bundle transcripts; sign the entry message (via the existing keypair — never create a new one); claim a prize when the user approves the claim. |
| Forbidden actions | Submit without explicit human approval for that specific submission; restore an old version via Force_Last without a fresh approval; spend quota on cosmetic changes or on hiding a bad metric; use a submission slot for a version that does not beat the previous version's live lines (unless the user explicitly approves a learning entry); publish dossiers, boards, transcripts, or judge answers anywhere. |
| Human approval needed for | **Every submission** (separate approval per submission, with live gap numbers stated). Every prize claim. API-key rotation (decision is the user's). |
| Handoff requirements | Every submission is recorded by submission ID with receipt time, version label, dev rating, interval, rank, and the live lines at decision time (with fetch timestamps). The quota ledger is updated in the same step — never after the fact. |
| Failure handling | If kit `check` fails at submission time: stop, report the failure and its fix, do not submit. If the transcript gate rejects the submission: stop, record the exact failed checks, return to the Coordinator — do not silently retry. If the API key is expired or expires before the competition window ends: stop submission-path work and escalate to the user. If a submission is refused (e.g., snapshot already claimed by another account): record the refusal reason; do not retry without a new decision. |

### P6 — Learning Agent (permanent)

| Field | Contract |
|---|---|
| Responsibilities | Own the learning-memory schema and write protocol. Write the postmortem with the Coordinator (not with the Builder). Record version/audit/postmortem records within 24 h of each stage's completion. Run calibration reviews. Mark outdated knowledge (review dates, superseded-by links, expiry of live numbers). |
| Inputs | All stage outputs; receipts; ratings; final results; audit reports. |
| Outputs | Postmortem (hypotheses graded VERIFIED / STRONGLY_SUPPORTED / PLAUSIBLE / UNKNOWN); competition/version/audit records; calibration reviews. |
| Allowed actions | Read all stage outputs; write postmortems and memory entries; update record confidence when new evidence arrives (with the evidence cited). |
| Forbidden actions | Modify entries; submit; spend quota; record a proposed action as completed; record a submission before its receipt exists; upgrade a hypothesis without new evidence; turn one unexplained failure into a standing rule. |
| Human approval needed for | None (read-only analysis + memory writes). Memory writes are internal; publishing any learning record outside the private workspace needs separate approval. |
| Handoff requirements | Every record carries: competition slug, dates, sources, confidence, `review_by` date. Every hypothesis grade carries its evidence. Every rating gap analysis states that margins and opponents are unobserved. |
| Failure handling | If the final result never arrives (competition cancelled, result overdue): record the postmortem as INCOMPLETE with the missing outcome named; do not close the record as if the outcome were known. If two sources disagree (e.g., auditor's invariants differ from the builder's): record both and name the gap. |

## 2. Temporary specialists

### T1 — QA (temporary; fresh agent per build)

| Field | Contract |
|---|---|
| Responsibilities | Run the test suite against the built entry: gate rows, determinism (two builds byte-identical), interval checks, evidence-date distribution, negative tests, first-screenshot review. Report failures; never fix them. |
| Inputs | Built entry; test plan from the Strategist; QA's own test harness (not shared with the Auditor). |
| Outputs | Test report: pass/fail per check, with the exact commands run and outputs observed. |
| Allowed actions | Run tests; run local builds for determinism checks; review screenshots. |
| Forbidden actions | Modify the entry; approve the entry; share its harness with the Auditor; report a result it did not observe. |
| Human approval needed for | None. |
| Handoff requirements | The test report distinguishes build-time gates from submission-time gates (see Workflow §4). A determinism failure or gate failure is a STOP, not a "see what the audit says" referral. |
| Failure handling | If the test environment itself fails (not the entry): record it as an environment failure, not an entry failure, and retry once after fixing the environment. If a check cannot be run: record it as NOT RUN with the reason — never as passed. |

### T2 — Independent Auditor (temporary; fresh agent per audit)

| Field | Contract |
|---|---|
| Responsibilities | Read-only audit of the built entry + test report. Re-compute invariants independently (never copy the Builder's or QA's numbers). Write an audit report with verdict **A (PASS) / B (CONDITIONAL) / C (FAIL)** and findings graded CRITICAL/HIGH/MEDIUM/LOW/INFO. |
| Inputs | Built entry; test report; kit; prior audit reports for the same entry (for re-audit only). |
| Outputs | Audit report with verdict, findings, and independently re-computed invariants. |
| Allowed actions | Read everything; run its own checks with its own tooling; re-compute invariants. |
| Forbidden actions | Modify the entry; submit; use API/leaderboard/quota/credentials; remediate findings; share a test harness with QA; audit an entry it helped build. |
| Human approval needed for | None for auditing. Remediation after a B/C verdict needs separate user authorisation — the audit does not authorise it. |
| Handoff requirements | The report states: target commit/baseline, date, auditor independence (no build involvement), verdict, findings by severity, invariants re-computed (with both values if they differ from the Builder's). |
| Failure handling | If the entry cannot be audited as delivered (missing files, unreproducible build): verdict C with the blocker named — do not audit a different artefact than the one submitted for audit. If the Auditor discovers it has a conflict (e.g., it previously advised on the entry): recuse immediately and tell the Coordinator. |

## 3. Permanent vs temporary — the rule

| Question | Permanent roles (P1–P6) | Temporary specialists (T1–T2) |
|---|---|---|
| Exist between competitions? | Yes — standing roles. | No — staffed per build/audit, dissolved after. |
| May they hold standing authority? | Yes, within their contract (P5 alone holds quota/credential authority). | No — their authority exists only for the commissioned audit/test. |
| May the same agent staff the role twice in a row? | Yes. | QA: yes, if it had no build involvement. Auditor: no for re-audit of the same entry — re-audit uses a fresh Auditor to avoid anchoring. |
| Who commissions them? | The Coordinator (P1), once per campaign. | The Coordinator, per build/audit, with a written mandate each time. |

## 4. Role-count reconciliation with Phase 1

| Phase 1 claim | Audit finding | Resolution in this revision |
|---|---|---|
| "6 roles, not 10" | Table lists 7 rows; agent count is 8 (QA is a separate fresh agent); Coordinator is described but uncontracted → 9 agents. | 6 permanent + 2 temporary = 8 agents max per build, all contracted, all counted. |
| "The brief listed 10 candidate roles" | No Phase 1 document reproduces the brief's role list, so the consolidation cannot be checked. | Noted as UNVERIFIED (see `../../09-audit/UNRESOLVED-QUESTIONS.md` U-10). The consolidation is justified here on its own reasons, not by reference to the brief. |
| QA + Auditor "two agents, one shared test harness" | Contradicts the Auditor's duty to re-compute independently. | Separate harnesses; shared specification only (Architecture §3, rule 4). |
| Postmortem ownership | Architecture says Submission Manager + Learning Agent; Workflow says Learning Agent + Strategy Agent. | Single owner: Learning Agent with the Coordinator. Submission Manager and Strategist contribute inputs; they do not co-own the postmortem. |
| "Builder is also the transcript owner" | Ambiguous — owner of the evidence should not package it. | Builder is the transcript *source*; Submission Manager is the transcript *packager* (Architecture §3, rule 7). |
