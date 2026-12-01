# Agent Architecture — Revised (Phase 1.5 Audit, Stream 3)

> **Project:** Make.fun Autonomous Competition Hunter — Phase 1.5 Independent Research Audit
> **Research date:** 2026-12-01 (WIB) | **Status:** Phase 1.5 revised edition — audit revision of Phase 1 `MAKEFUN_AGENT_ARCHITECTURE.md`
> **Purpose:** Replace Phase 1's internally inconsistent role model with a smaller, countable, contract-bound architecture.
> **What this document is:** design judgements grounded in audited platform/judging facts where stated; architectural claims are labelled as design judgements, not platform facts.
> **Related docs:** `AGENT-RESPONSIBILITY-MATRIX.md` (full per-role contracts), `../06-autonomous-workflow/WORKFLOW.md`, `../06-autonomous-workflow/SAFETY-AND-APPROVAL-GATES.md`, `../07-learning-system/LEARNING-SYSTEM.md`, `../../09-audit/PHASE-1-AUDIT-MATRIX.md`, `../../09-audit/EVIDENCE-REGISTER.md`.

## Summary

Phase 1 proposed "6 roles, not 10" but its own table lists 7 rows, its agent count is 8 (QA is staffed as a separate fresh agent), and it adds a Coordinator that has no contract at all — so the real shape was 9 agents with one uncontracted. This revision resolves the count honestly:

- **6 permanent roles** (standing across competitions): Coordinator, Researcher, Strategist, Builder, Submission Manager, Learning Agent.
- **2 temporary specialists** (staffed per build, dissolved after): QA, Independent Auditor.
- **Maximum 8 agents involved in any single build; 6 standing roles to maintain.**

The consolidation that makes this possible is merging Phase 1's Scout into the Researcher. Both are read-only analysis of the same public sources (catalogue, kits, leaderboards); splitting them triples handoff loss for no independence gain — the same argument Phase 1 itself used to merge Competition Research, Judging Intelligence, and Winner Analysis. The Scout function is preserved as a named sub-function of the Researcher, and the split-out condition is stated (§5) so the merge is reversible on evidence, not on preference.

## 1. Design principles

1. **Count honestly.** Every agent that can act is listed, contracted, and counted. A role described in prose but absent from the role table (Phase 1's Coordinator) is an uncontracted agent — the most dangerous kind.
2. **Separate only where independence or authority differs.** Separation is required where (a) an agent must check another's work without shared interest (Auditor vs Builder), or (b) an agent holds an authority others must not have (Submission Manager spends quota / touches credentials). Everything else merges.
3. **No agent approves its own work.** The Builder never passes its own build; the Auditor never remediates what it audited; the Submission Manager never approves the submission it executes.
4. **Handoffs are documents, not chat messages.** Each stage ends with a dated file in the competition workspace. The next role reads the file; it does not rely on a summary. (Retained from Phase 1 — it is correct.)
5. **No role reports a total it did not recompute.** Totals are recomputed from distinct submission IDs via the API or saved files, never copied from an earlier report. (Retained from Phase 1.)
6. **Cost is a design constraint, not an afterthought.** Every role's expected cost driver is named in its contract. If a role cannot state what it costs, it cannot be justified. (New — Phase 1 stated "minimise model costs" but priced nothing.)

## 2. Resolved role list

### 2.1 Permanent roles (standing across competitions)

| # | Role | Owns (workflow stages) | Why it exists as a separate role |
|---|---|---|---|
| P1 | **Coordinator** | All stages (orchestration only); owns stage sequence, stop conditions, quota ledger | The only role that talks to the user and the only role that can stop the pipeline. Staffed by the user's primary agent, not a subagent — it must be able to reach the user for approval at any gate. It does no build, no audit, no submission. |
| P2 | **Researcher** (merges Scout + Competition Research + Judging Intelligence + Winner Analyst) | DISCOVERY, QUALIFICATION, COMPETITION ANALYSIS, RUBRIC EXTRACTION, WINNER ANALYSIS | All read-only analysis of the same public sources. One agent, four checklists, one handoff document. |
| P3 | **Strategist** | STRATEGY, PROJECT PLANNING | Turns research into a buildable plan with rubric mapping, evidence plan, transcript plan, quota budget. |
| P4 | **Builder** | BUILD (and bounded REMEDIATION under a fresh mandate) | Writes the code. Its sessions become the transcripts, so it is also the transcript source — but not the transcript packager (see §4). |
| P5 | **Submission Manager** | FINAL REVIEW support, SUBMISSION, MONITORING intake | The only role that spends quota or touches credentials. Smallest authority, tightest logging. |
| P6 | **Learning Agent** | POSTMORTEM, LEARNING SYSTEM, shared-memory schema | Owns the long-term memory schema. Every other role's lessons pass through its format so they stay comparable across competitions. |

### 2.2 Temporary specialists (staffed per build, dissolved after)

| # | Role | Owns (workflow stages) | Why temporary |
|---|---|---|---|
| T1 | **QA** | TESTING | Must be a fresh agent per build with no build involvement, so it cannot rationalise the Builder's shortcuts. It is a role staffed per build, not a standing agent — there is nothing for QA to do between builds. |
| T2 | **Independent Auditor** | INDEPENDENT AUDIT (and RE-AUDIT after remediation) | Must be a different agent from the Builder, with no build involvement, read-only mandate, verdict A/B/C. Independence is void if the auditor is a standing colleague of the Builder's team; fresh staffing per audit is the enforcement mechanism. |

### 2.3 What was NOT created (and why)

- **Judging Intelligence, Winner Analyst, Competition Research, Scout** as separate agents — merged into Researcher (§2.1, P2). Same sources, same read-only authority, no independence requirement between them.
- **A separate Remediation Agent** — remediation is done by the Builder under a fresh, bounded mandate from the Coordinator (max 2 cycles, see Workflow §5), then re-audited by a *fresh* Auditor (not the auditor of the original build, to avoid anchoring). A standing remediation agent would duplicate the Builder with a narrower mandate.
- **A separate Monitoring Agent** — monitoring (dev-rating checks, final-result tracking, prize-claim tracking) is a read-only polling task owned by the Submission Manager, which already holds the submission IDs and the quota ledger. A separate agent would need the same credentials and the same ledger.

## 3. Independence rules (non-negotiable)

These are hard rules, not guidelines. A violation stops the pipeline.

1. **Builder ≠ approver.** The Builder must not approve its own work. Build completion is declared by QA's test report, not by the Builder.
2. **Auditor ≠ Builder.** The Auditor must be a different agent with no build involvement. It must not have written, edited, or advised on the entry. It must not share a test harness with QA (see rule 4).
3. **Auditor ≠ remediator.** The Auditor reports findings; it never fixes them. Remediation is authorised separately by the user and executed by the Builder.
4. **QA and Auditor must not share a test harness.** Phase 1 put them on "one shared test harness" while also requiring the Auditor to "re-compute invariants independently, not copied". A shared harness is a shared failure mode: a bug in the harness passes both. QA and the Auditor each run their own checks; agreement between two independent computations is the evidence. They may share the *specification* of what to check, never the *implementation* that checks it.
5. **Submission Manager ≠ approver.** The Submission Manager must not submit without explicit human approval for that specific submission, with live gap numbers stated. It must not restore an old version via Force_Last without a fresh approval.
6. **Coordinator ≠ Builder, Auditor, or Submission Manager.** The Coordinator orchestrates and stops; it does not produce the artefact, judge it, or spend quota. If the Coordinator also built, its stop decisions would be self-interested.
7. **Transcript evidence separation.** The Builder's sessions are the evidence of authorship. The Builder does not package, curate, or select which sessions are bundled — bundling is the Submission Manager's job, from the Builder's complete session record. The Builder selecting its own evidence is self-approval by another name.

## 4. Shared knowledge store

- **Owner:** Learning Agent (P6) owns the schema and the write protocol. No other role writes directly to the store.
- **Write protocol:** other roles submit lesson/prediction records in the Learning Agent's format; the Learning Agent validates the fields (competition slug, dates, sources, confidence, prediction vs outcome where applicable) and files them. Invalid records are returned, not silently filed.
- **Location:** the store lives **outside any public repository**. Phase 1 proposed `~/workspace/makefun-hunter/memory/` — that directory is the published public GitHub repo (`mjr01/makefun-riset`); learning records containing submission IDs, ratings, and strategy summaries must never be committed there. Store location is a separate decision for Phase 2 setup; until it is decided, records live in the hunter's private workspace, not in the public repo.
- **Access:** read access for Researcher and Strategist (they must cite prior lessons); write access only via the Learning Agent. No role may edit another competition's record.
- **Lifecycle:** every record carries `review_by` (date) and `superseded_by` (link). Live numbers (money/screen lines, quota, entry counts) expire after 7 days unless re-fetched. See Learning System §4.

## 5. Scaling: what changes with volume

| Scale | What changes | What does NOT change |
|---|---|---|
| 1 competition at a time (now) | 6 permanent roles + QA + Auditor per build, one Coordinator. | Independence rules; human approval per submission. |
| Daily recurring (news-image class) | Strategy becomes a template (fixed rubric map, fixed image pipeline); Builder becomes a parameterised run; the human decision shrinks to "run today's version? yes/no" against the live lines. | Audit is still per version; the template itself is audited once, then each run is QA-checked against the template. |
| Many competitions in parallel | One Researcher feeds many Strategist/Builder tracks; Builder capacity is the bottleneck (each build needs its own session window + transcripts). **Split the Scout function out of the Researcher into a dedicated Scout agent only when discovery volume measurably delays analysis** — the trigger is a recorded delay, not a feeling. | One Coordinator per competition track; quota ledgers are per competition and never shared; transcripts are per build and never shared across competitions (`thinking_in_window` and `thinking_fresh` tie transcripts to one competition's window and one kit-init anchor). |
| Bounded autonomy (Phase 5) | The Hunter may propose competitions and prepare submissions. | Human approval per submission is never removed; see Roadmap §5 for the bounded-autonomy definition. |

## 6. Cost discipline

Design judgement, not a platform fact: no per-role cost figures exist yet, because no hunter build has been costed end-to-end (build cost per entry is public on the platform, but the hunter's own agent costs have never been recorded).

- **Record cost from the first MVP build.** Each role records its own cost driver (model calls, wall time) in its handoff document. The Learning Agent aggregates cost per competition.
- **Cheapest correct shape wins.** If two shapes both satisfy the independence rules, the one with fewer standing agents wins. The burden of proof is on adding a role, not on removing one.
- **No role without a stop condition.** A role whose work cannot be bounded (e.g., "keep researching until confident") is a cost leak. Every mandate carries its stop condition in writing before it starts.

## 7. Sources

- Phase 1 `MAKEFUN_AGENT_ARCHITECTURE.md` (audited; see `../../09-audit/PHASE-1-AUDIT-MATRIX.md` A-01–A-10)
- Phase 1 `MAKEFUN_AUTONOMOUS_WORKFLOW.md`, `MAKEFUN_LEARNING_SYSTEM.md` (cross-checks: postmortem ownership, memory location)
- V6 Option D build → audit → remediation → re-audit history (coordinator + independent auditor pattern; evidence for rules 1–3)
- `~/workspace/makefun-token-radar/token-radar-01-kit/RULES.txt` (transcript gate, quota, snapshot-first-account rule — Tier 1, re-verified 2026-12-01 by this audit: quota at line 303, snapshot rule at line 299)
- `~/workspace/custom-skills/on_chain_safety_rails/SKILL.md`; `~/workspace/custom-skills/scheduled_bounty_verdict_accounting/SKILL.md`
- Baseline repo `https://github.com/mjr01/makefun-riset`, branch `main`, HEAD `b96f8c50ffece953394bb26f1f82b725599c21bb`
