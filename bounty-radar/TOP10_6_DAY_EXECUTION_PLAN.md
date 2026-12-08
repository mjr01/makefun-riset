# 6-DAY EXECUTION PLAN — Make.fun Token Launch Radar (token-radar-01)

**Window:** Tue 2026-12-08 → Mon 2026-12-14 17:00 WIB (deadline, 10:00 UTC).
**Source:** `TOP10_COMPETITIVE_GAP_REPORT.md` (findings), `TOP10_IMPROVEMENT_BACKLOG.md` (proposals).
**Rule:** this plan authorises **nothing**. Every implementation step, bundle step, and submission step below requires its own separate explicit user authorisation at the time. If an authorisation is not given, the step does not happen and the plan falls through to V5 by default.

**Final decision deadline: Sat 2026-12-12 17:00 WIB.** If the submission path is not proven by then, V6 preparation stops and V5 stands. The last 48 hours are buffer, not working time.

**Quota note:** plan on 5 remaining submissions (10 total proven, 5 made). A V6 submission consumes 1. A failed or superseded submission cannot be undone under Force_Last.

---

## Day 0 — Tue Dec 8 (today, remaining hours)

| Time (WIB) | Action | Owner | Authorisation needed |
|---|---|---|---|
| 17:00–18:00 | Read the four mission reports (`TOP10_COMPETITIVE_GAP_REPORT.md`, `TOP10_IMPROVEMENT_BACKLOG.md`, `V5_V6_DECISION_MEMO.md`, this plan). | User + coordinator | None (reading) |
| 18:00 | **Decision point 0:** does the user accept the memo's conclusion (PREPARE V6 IMPROVEMENTS, gated) or direct otherwise (KEEP V5 / DO NOT SUBMIT V6)? If no direction, preparation does not start. | User | Explicit direction |

**Checkpoint:** user direction recorded. No direction = no work starts.

---

## Day 1 — Wed Dec 9: decisions day (the critical day)

All P0 decisions must land today. Nothing downstream can start without them.

| Time (WIB) | Action | Owner | Authorisation needed |
|---|---|---|---|
| 09:00–12:00 | **IMP-01:** decide the replacement prompt route. Options: (a) P-2 as `other` + `--prompt-via` ≤300 chars, conditional on uploading `the WHOLE session` (recommended by the preflight evidence); (b) an explicit alternative route; (c) decline — V6 preparation stops. | User | **Yes — explicit decision** |
| 12:00–15:00 | **IMP-02:** decide bundle hygiene: (a) `[undecided session]` curation (include with proven redaction / exclude with recorded reason); (b) `--redact` literal values (or confirmed none); (c) authorise the `muse.db` SELECT for usage rows (top-level agent only, after ALL runs end); (d) pause Delphi hourly + reconciler promotion before snapshot steps. | User | **Yes — explicit decisions** (incl. separate SELECT authorisation) |
| 15:00–17:00 | **IMP-03 byte budget:** decide — split the +356 B disclosure fix batch, or review the 500 B reserve (preflight B-11). | User | **Yes — explicit decision** |
| 17:00 | **Checkpoint 1 (hard):** if IMP-01 is undecided, **stop V6 preparation**. V5 stands. The remaining days are not spent on V6. | — | — |

**Deliverable by end of day:** a written decision record (decisions + chosen route + redaction list + SELECT authorisation + pause plan), filed in `top10-gap-analysis/` (not in the frozen repo).

---

## Day 2 — Thu Dec 10: prove the path + fix the words

| Time (WIB) | Action | Owner | Authorisation needed |
|---|---|---|---|
| 09:00–12:00 | **IMP-01 proof:** create the bundle on the decided route in a fresh repo; run `check --transcripts` end-to-end; record all 12 gate verdicts. | Coordinator (with authorisation) | **Yes — bundle creation + check authorisation** |
| 12:00–13:00 | **Checkpoint 2 (hard):** PASS = all mandatory gates MET, no BLOCKED item, `openingOf` non-null. FAIL = stop V6 preparation; V5 stands. Record the verdict. | Coordinator | — |
| 13:00–17:00 | **IMP-03 + IMP-04 + IMP-05** (only if Checkpoint 2 passed): fix the two disclosure sentences; verify/fix the 14 step-3 dates; correct the acceptance-report decomposition (23/32/8) and the schema OOF label. Text-only, in a new branch/scratch — never edit the frozen commit in place. | Coordinator (with authorisation) | **Yes — frozen-branch change authorisation** |
| 17:00 | Rebuild + byte check: dossier text ≤65,536 B; full test suite re-run. Record results. | Coordinator | — |

**Deliverable by end of day:** bundle proof record (gate verdicts) + fixed-text artifacts + rebuild/test results, filed in `top10-gap-analysis/`.

---

## Day 3 — Fri Dec 11: verify + dashboard

| Time (WIB) | Action | Owner | Authorisation needed |
|---|---|---|---|
| 09:00–12:00 | **Independent re-verification** of Dec-10 changes: a fresh agent re-reads the corrected sentences against the evidence, recomputes the decomposition, re-runs the suite, confirms byte-identical rebuild. (Same pattern as the V6 audits: no shared state with the fixer.) | Independent agent | None beyond the Dec-10 authorisation |
| 12:00–15:00 | **IMP-06** (only if verification passed): dashboard first-view fixes — re-frame shot 4, fix truncated name cells, add empty-state text, capture compare screenshot. Re-run interactive suite (32/32 target). | Coordinator (with authorisation) | **Yes — frozen-branch change authorisation** |
| 15:00–17:00 | **IMP-07/08** only if time + byte headroom remain: cohort strip on cover; top-10 EV figure in dossier. Otherwise drop them — they are P2. | Coordinator (with authorisation) | **Yes — if attempted** |
| 17:00 | **Checkpoint 3:** all P1 fixes verified + dashboard re-shot. Record a clean verification note. Any failed verification = fix once, or drop the item. | Coordinator | — |

**Deliverable by end of day:** independent verification note + final screenshots + suite results.

---

## Day 4 — Sat Dec 12: FINAL DECISION DAY

| Time (WIB) | Action | Owner | Authorisation needed |
|---|---|---|---|
| 09:00–12:00 | Final readiness check against the 8 conditions (see memo §3): advantage, robustness, defects, reproducibility, compliance, time, public context, user approval. Fresh leaderboard/quota re-check through lawful public access only. | Coordinator | None (read-only) |
| 12:00–15:00 | User reviews the final readiness check. | User | — |
| 15:00–17:00 | **SR-45 decision:** user gives or withholds final submission authorisation, with fresh numbers in front of them. | User | **Yes — SR-45, explicit** |
| **17:00** | **FINAL DECISION DEADLINE (hard).** No SR-45 by now = **DO NOT SUBMIT**. V5 stands. No further V6 work. | — | — |

**Deliverable by end of day:** SR-45 decision record (given / withheld) + final readiness check.

---

## Day 5 — Sun Dec 13: submission buffer (only if SR-45 given)

| Time (WIB) | Action | Owner | Authorisation needed |
|---|---|---|---|
| 09:00–12:00 | If SR-45 given: final pre-submission verification (frozen artifacts, hashes, receipt handling, Force_Last acknowledgement). | Coordinator | SR-45 (already given) |
| 12:00–15:00 | If SR-45 given: submit V6 (one submission, ~1 of 5 remaining quota). Verify the receipt (submission_id, status, round) and record it. **Do not** print any claim code anywhere. | Coordinator | SR-45 (already given) |
| 15:00–17:00 | Post-submission record: receipt fields, new rating (if available), updated lines. If SR-45 was withheld: no action; confirm V5 stands. | Coordinator | — |

**Buffer rule:** nothing submission-related is *started* on Dec 13 that was not already verified on Dec 12. Dec 13 absorbs delays; it does not create new work.

---

## Day 6 — Mon Dec 14: deadline day

| Time (WIB) | Action | Owner | Authorisation needed |
|---|---|---|---|
| 09:00–12:00 | Monitor only. No new submissions, no edits, no bundle work. If V6 was submitted Dec 13, check its status through lawful public access only. | Coordinator | None |
| 12:00–16:00 | Final confirmation: active submission identity (V5 or V6) recorded; receipt filed; no open tasks. | Coordinator | None |
| **17:00** | **Entries close (10:00 UTC).** Final run after the deadline sets the official ranking (exact mechanics UNKNOWN — see gap report §9.7). | — | — |

**No submission is attempted on Dec 14.** Same-day submission leaves no recovery time for any failure and is therefore excluded by this plan.

---

## Verification checkpoints (summary)

| Checkpoint | When | Pass criterion | Fail = |
|---|---|---|---|
| 0 — User direction | Dec 8, 18:00 | Explicit direction to prepare V6 (or otherwise) | No work starts |
| 1 — P0 decisions | Dec 9, 17:00 | IMP-01 route decided (+ IMP-02, byte budget) | Stop V6; V5 stands |
| 2 — Bundle proof | Dec 10, 13:00 | All mandatory gates MET, no BLOCKED | Stop V6; V5 stands |
| 3 — P1 fixes verified | Dec 11, 17:00 | Independent verification clean | Drop the failed item |
| 4 — Final decision | Dec 12, 17:00 | SR-45 given with fresh numbers | DO NOT SUBMIT; V5 stands |
| 5 — Submission (if any) | Dec 13, 15:00 | Receipt verified and filed | Record the failure; do not retry on Dec 14 |

## What is NOT in this plan

- No model retraining, no new features, no farm-bar or economics-assumption changes (all REJECT — see backlog IMP-10/11/12).
- No V5 resubmission (REJECT — backlog IMP-13).
- No MVP-0/MVP-1 work (separate workstream, not touched).
- No `muse.db` access except the single authorised SELECT for usage rows, top-level agent only, after all runs end.
- No credential reads, rotations, or uses at any point.
- No work on Dec 14 beyond monitoring.
