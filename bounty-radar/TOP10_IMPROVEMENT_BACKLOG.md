# TOP 10 IMPROVEMENT BACKLOG — Make.fun Token Launch Radar (token-radar-01)

**Date:** 2026-12-08. **Deadline:** Mon 2026-12-14 17:00 WIB. **Remaining:** ~6 days.
**Source report:** `TOP10_COMPETITIVE_GAP_REPORT.md` (§6–§8). **Execution plan:** `TOP10_6_DAY_EXECUTION_PLAN.md`.
**Rule:** nothing in this backlog is implemented under the current mission. Every item below is a *proposal* with its evidence, risk, validation, and required authorisation. Implementation needs a separate explicit user authorisation per item (or per group, as noted).

**Classification:** **P0** = potentially decisive competitive advantage · **P1** = material improvement with manageable risk · **P2** = minor improvement · **REJECT** = unnecessary, unsupported, or too risky.

**Scope discipline:** the recommended implementation scope is P0 + P1 only, and only the subset that can be *validated* before Dec 12 17:00 WIB (the final decision deadline). No item is recommended merely because it is technically interesting. Model changes are all REJECT — the evidence does not support them and they cannot be validated in time.

---

## P0 — Potentially decisive

### IMP-01 — Decide the replacement prompt route and prove the bundle pipeline

| Field | Content |
|---|---|
| **Problem** | The approved P-2 `typed` route is structurally blocked at bundle time (cut `the P-2 source session` drops P-2 itself, `openingOf = null`). No bundle, no submission preparation, and no V6 rating can exist until a replacement route is decided and the pipeline is proven with a real `check --transcripts`. This is the single gate on everything else. |
| **Evidence** | Post-decision preflight B-3 (Dec 2, HISTORICAL): reconstruction of the cut closes exactly with the dry run (146/75); fails at bundle-time (`runRecordGaps` :885390-885393) and check-time (`promptProblem` :308282-308291). Gap report §2.4. |
| **Expected impact** | Unblocks the entire submission path. Without it, V6's Top-10 probability is exactly zero (it cannot be submitted). With it, V6 gets its only chance at a rating. |
| **Confidence** | High (that the decision + proof unblocks the path); Low (that the resulting rating clears the screen line — see gap report §8). |
| **Effort** | ~2–3 h (decision + bundle creation + `check --transcripts` + verification). |
| **Dependencies** | User decision: P-2 as `other` + `--prompt-via` ≤300 chars, conditional on uploading `the WHOLE session` — or an explicit alternative. Fresh-repo `init` (B-5). Kit re-download authorisation (B-4). |
| **Risk** | A failed `check --transcripts` consumes time, not quota (no submission is made at this step). The risk is schedule: every day spent here is a day not spent on P1 fixes. If the replacement route also fails validation, the mission ends (V5 stands). |
| **Validation** | Exact test: create the bundle on the decided route in a fresh repo; run `check --transcripts` end-to-end; record all 12 gate verdicts; confirm `typedPromptMatches` non-empty (or the `other`-route equivalent) and `openingOf` non-null. PASS = all mandatory gates MET with no BLOCKED item. |
| **Deadline feasibility** | Feasible — **if the user decides on Dec 9**. Not feasible if the decision slips past Dec 10 (no buffer left for the proof + P1 fixes + final verification). |
| **Authorisation required** | **Yes — explicit user decision** (prompt-route replacement) + authorisation for bundle creation and `check --transcripts`. |

### IMP-02 — Bundle-hygiene decisions (curation, redaction, usage rows, snapshot pause)

| Field | Content |
|---|---|
| **Problem** | Four independent blockers each prevent a provable bundle: (a) session `[undecided session]` (key-like match, line 23, 348 rows, 47 mentions of `token-radar`) is outside the curation universe and undecided; (b) the `--redact` literal list is empty, so phone/address/DOB/ID/name categories are unredacted; (c) usage rows are 0 (`thinking_priced` needs ≥1 Muse-app usage row); (d) snapshot-based operations are unsafe while the reconciler and Delphi hourly run (preflight B-15). |
| **Evidence** | Preflight B-14, B-8, B-1, B-15 (Dec 2, HISTORICAL). Gap report §2.4. |
| **Expected impact** | Each item is individually necessary for a provable bundle. Together with IMP-01 they are the complete unblock set. |
| **Confidence** | High (that these decisions are necessary); Medium (that all four can be executed cleanly in the time available). |
| **Effort** | ~2–4 h total (curation decision + redact enumeration + SELECT execution after all runs end + pause coordination). |
| **Dependencies** | User decisions on (a) and (b); user authorisation for the `muse.db` SELECT (top-level agent only, after ALL runs/sessions end — subagents may not do it); user decision on pausing background work before snapshot steps. |
| **Risk** | The SELECT is a one-shot operation with its own authorisation boundary; running it early (before sessions end) wastes the authorisation. Redaction literals must be supplied by the user — they cannot be guessed or fabricated. Pausing Delphi hourly has a cost to the parallel Delphi competition work. |
| **Validation** | Exact tests: (a) `[undecided session]` recorded as included-with-proven-redaction or excluded-with-recorded-reason; (b) `--redact` list non-empty and covering all required categories, verified against a real bundle; (c) ≥1 usage row present in the bundle; (d) one full interval with no MEMORY.md write and no reconciler promotion observed before snapshot steps. |
| **Deadline feasibility** | Feasible — if decided Dec 9 and executed Dec 10. The SELECT must wait until all sessions end, which compresses the schedule. |
| **Authorisation required** | **Yes — explicit user decisions** on all four sub-items, including the separate `muse.db` SELECT authorisation. |

---

## P1 — Material improvement, manageable risk

### IMP-03 — Fix the two inaccurate disclosure sentences (S2-M1)

| Field | Content |
|---|---|
| **Problem** | Two judge-visible sentences are wrong in the same direction: (a) the detail-view note misattributes 48 rows to the closure and the 19 C2 rows to Phase 1.1 carry-forward (correct: closure re-checked 29 rows on 2026-11-30; 48 was Audit D's scope on 2026-11-29); (b) §12's "110 rows deep-checked against official documentation" overstates C3 (only 9/62 had official docs opened as fetched text; 15 rest on third-party notes). "A judge who verifies either sentence finds it wrong — which then impeaches the honest 87 disclosure sitting next to it." |
| **Evidence** | Independent audit §7 + S2-M1; `V6_REMAINING_WORK.md` §§3.4, 5.3; `ACCEPTANCE-REPORT.md:100` (correction note on 48 vs 29). Gap report §7.1(5). |
| **Expected impact** | Removes a known, citable inaccuracy a verifying judge would find. Does not raise the score by a measurable amount — it removes a penalty. Also restores credibility to the adjacent honest disclosure (87 description-only rows). |
| **Confidence** | High (that the current sentences are wrong); Medium (that the fix lands within the byte budget). |
| **Effort** | ~1–2 h (wording + byte-budgeting + rebuild + re-verification). The fix was priced at **+356 B** against a **+250 B** planning ceiling — it needs splitting or a reserve review (preflight B-11). |
| **Dependencies** | Byte-budget decision (split the batch or review the 500 B reserve). Frozen-tree change — needs implementation authorisation (this is a change to the frozen V6 branch). |
| **Risk** | Any dossier-text change risks the byte cap (750 B headroom at `dd29e4d`) and invalidates the frozen commit's byte-identical reproducibility; the changed artifacts must be re-audited. A sloppy fix could introduce a new inaccuracy. |
| **Validation** | Exact test: independent re-read of the two corrected sentences against the evidence (29/19/62/87 cohort counts from `farm_evidence.json`); dossier text ≤65,536 B; full test suite re-run (11/12 or better); byte-identical rebuild check. |
| **Deadline feasibility** | Feasible — Dec 10–11, if the byte-budget decision comes with IMP-01/02 on Dec 9. |
| **Authorisation required** | **Yes — explicit user authorisation** to modify the frozen V6 branch (text-only change, no model/data change) + the byte-budget decision. |

### IMP-04 — Verify then fix the 14 inconsistent farm-step dates (S2-M2)

| Field | Content |
|---|---|
| **Problem** | The independent audit flagged 14 farm steps carrying a date inconsistent with their evidence (S2-M2, MEDIUM). This mission did **not** re-check them row-by-row, so the item is framed as verify-then-fix, not as an asserted persisting defect. |
| **Evidence** | Independent audit §15 (S2-M2); gap report §9(13). Status in the frozen tree: UNKNOWN (not re-checked this mission). |
| **Expected impact** | Same class as IMP-03: removes a judge-verifiable inconsistency. Small, bounded, judge-facing. |
| **Confidence** | Medium (defect existed at audit time; remediation reports R1–R5/L-1 do not clearly record an S2-M2 fix). |
| **Effort** | ~1 h (row-by-row verification against `evidence_checked` dates; fix only the rows still inconsistent). |
| **Dependencies** | Read access to `farm_evidence.json` + `FARM-AUDIT-TABLE.md`. Implementation authorisation if any fix is needed. |
| **Risk** | Low. Verification alone changes nothing; any fix is text-only and byte-cheap. |
| **Validation** | Exact test: for all 197 rows, every step-3 date in farm text equals the row's `evidence_checked` date; 0 mismatches. Re-run the evidence-date test (test 9). |
| **Deadline feasibility** | Feasible — Dec 10. |
| **Authorisation required** | Verification needs none (read-only). **Fix needs explicit user authorisation** (frozen-branch change). |

### IMP-05 — Correct the acceptance-report decomposition and the schema mislabel

| Field | Content |
|---|---|
| **Problem** | Two documentation errors found by this mission's quantitative work: (a) `ACCEPTANCE-REPORT.md` §1.2's verdict-transition decomposition ("45 ex-SKIP + 10 ex-THIN; 7 THIN→SKIP") does **not** match the shipped V5 board — verified twice: **23 ex-SKIP + 32 ex-THIN; 8 THIN→SKIP** (96 changed rows agrees); (b) `DATA-SCHEMA.md` labels `model.odds.log_loss`/`auc` (0.6367/0.7135) "in-sample" when they are exactly the OOF fold-means (in-sample: 0.5666/0.7750). Numbers right, labels wrong. |
| **Evidence** | `scratch/QUANTITATIVE-FINDINGS.md` §10/§13; gap report §6.1. VERIFIED this session (two independent computations agree on the decomposition; the OOF/in-sample numbers come from the independent refit). |
| **Expected impact** | Small but real: these are the documents a judge or auditor reads to trust the entry. Wrong decomposition figures and wrong "in-sample" labels are exactly the kind of discrepancy that impeaches an otherwise honest entry. Zero byte cost (docs, not dossier). |
| **Confidence** | High. |
| **Effort** | ~0.5 h (two text corrections + re-verification). |
| **Dependencies** | None beyond implementation authorisation. |
| **Risk** | Negligible. Text-only, outside the dossier byte budget. |
| **Validation** | Exact test: recompute the V5→V6 verdict transition from the two boards and confirm 23/32/8; recompute in-sample vs OOF log-loss/AUC from the refit and confirm the labels. |
| **Deadline feasibility** | Feasible — Dec 10. |
| **Authorisation required** | **Yes — explicit user authorisation** (frozen-branch change, docs only). |

### IMP-06 — Dashboard first-view fixes (shot-4 framing, truncated cells, empty state)

| Field | Content |
|---|---|
| **Problem** | Shot 4 (filtered view) starts at the tabs — KPI, read-strip and filter bar are out of frame, so its caption is the sole evidence of filter state (S2-L17). Two name cells are ellipsis-truncated (S2-I2). No empty-state text. Compare view has no screenshot. All four shots are scrolled framings. |
| **Evidence** | Independent audit §§10, 14–15 (S2-L17, S2-I2, S2-L12). Gap report §7.1(10). |
| **Expected impact** | The dashboard is what the judge actually compares. These are the cheapest judge-visible improvements available: a first screen that proves its own filter state, full names, and an empty state. Expected gain is unquantifiable (no leader dashboard is public to compare against) — this is removal of known presentation defects, not a scored feature. |
| **Confidence** | Medium (defects are real; their effect on the judge score is UNKNOWN). |
| **Effort** | ~1–2 h (re-frame shot 4, fix truncation, add empty-state text, capture compare screenshot; re-run the interactive suite). |
| **Dependencies** | Implementation authorisation. Screenshot tooling (Playwright, already used by the audit). |
| **Risk** | Low. Presentation-only; no model/data change. Risk is time, not correctness. |
| **Validation** | Exact test: fresh screenshots read by an independent reviewer; filter state visible in-frame on shot 4; 0 truncated name cells at 1440×900; empty-state text present; interactive suite 32/32. |
| **Deadline feasibility** | Feasible — Dec 11. |
| **Authorisation required** | **Yes — explicit user authorisation** (frozen-branch change, presentation only). |

---

## P2 — Minor improvement

### IMP-07 — Surface the evidence-cohort breakdown on the cover / first screen

| Field | Content |
|---|---|
| **Problem** | The cohort distinction (29/19/62/87) and the carry-forward disclosure live in methodology §12 and a detail-view note — not on the cover or the board's first screen. The board alone does not distinguish per-row-checked from batch-attributed rows (S2-M1). A judge who does not open §12 never sees V6's most honest feature; a judge who does may find the inaccurate sentences (IMP-03). |
| **Evidence** | Independent audit §7 (S2-M1); gap report §7.1(11). |
| **Expected impact** | Small: turns a buried honesty asset into a first-screen differentiator against leaders whose evidence depth is unverifiable. Depends on IMP-03 landing first (surfacing an inaccurate disclosure would be worse than burying it). |
| **Confidence** | Low (effect on judge score UNKNOWN; leaders' covers are unobservable). |
| **Effort** | ~1 h (cover strip + byte-budgeting). |
| **Dependencies** | IMP-03 (accurate wording first). Byte budget (750 B headroom). |
| **Risk** | Low–Medium: consumes scarce byte headroom; a poorly worded strip could confuse more than it clarifies. |
| **Validation** | Exact test: first-screen screenshot shows the 29/19/62/87 breakdown accurately; dossier text ≤65,536 B; 10-second comprehension test still passes. |
| **Deadline feasibility** | Uncertain — only if IMP-03 lands cleanly and byte headroom remains. |
| **Authorisation required** | **Yes — explicit user authorisation** (frozen-branch change). |

### IMP-08 — Add the top-10 EV figure to the dossier text

| Field | Content |
|---|---|
| **Problem** | The server validation found the top-10 EV figure ($178,560,274) is **not present** in the dossier text (only in `REPRODUCIBILITY.md`). The dossier is the judge-facing document; its headline EV figure lacks its top-10 decomposition. |
| **Evidence** | `scratch/server-validation-results.md` (VERIFIED this session). |
| **Expected impact** | Minor: completeness of the dossier's headline numbers. |
| **Confidence** | Medium. |
| **Effort** | ~0.5 h. |
| **Dependencies** | Byte budget (750 B headroom; the figure + wording is ~60–100 B). |
| **Risk** | Low. Text-only. |
| **Validation** | Exact test: dossier text contains "$178,560,274" with correct context; byte count ≤65,536 B. |
| **Deadline feasibility** | Feasible — Dec 11, if byte headroom remains after IMP-03. |
| **Authorisation required** | **Yes — explicit user authorisation** (frozen-branch change). |

### IMP-09 — Harden the test suite (test 1, 2, 8, 11, 12 gaps)

| Field | Content |
|---|---|
| **Problem** | Test 1 checks verdict *consistency* against stored intermediates, not economics correctness (S2-L8); test 2 tolerates ±$5,000 on top-10 (S2-L10); test 8's header check is near-vacuous; test 11 is working-tree-only (struck figures persist in git history, commit `0e05ad2`); test 12's caption matcher uses a ±300-char window, not the caption sentence (S2-L16). |
| **Evidence** | Independent audit §§4, 15. Gap report §7.1(9). |
| **Expected impact** | Zero direct effect on the judge score (the judge never sees the suite). Improves auditability and prevents a future build from silently regressing. Worth doing only if time remains after P0/P1. |
| **Confidence** | High (that the gaps are real); High (that fixing them does not move the score). |
| **Effort** | ~1–2 h. |
| **Dependencies** | Implementation authorisation. |
| **Risk** | Low. Test-only changes; must not change model behaviour. |
| **Validation** | Exact test: suite re-run at 12/12 with the strengthened assertions; a deliberately broken fixture must now FAIL tests 1, 2, 8, 12 (negative test). |
| **Deadline feasibility** | Feasible — Dec 11–12, lowest priority. |
| **Authorisation required** | **Yes — explicit user authorisation** (frozen-branch change, tests only). |

---

## REJECT — Unnecessary, unsupported, or too risky

### IMP-10 — REJECT: Retrain or replace the prevalence model (incl. forward-primary)

| Problem | The prevalence/forward disagreement (Spearman −0.5236) tempts a switch to forward-primary or a new model family. |
| Evidence | Forward tdAUC 0.5005 (chance); walk-forward log-loss 0.8917, slope 0.2146; prevalence OOF AUC 0.7135. Audit §13. |
| Why REJECT | No evidence any alternative beats prevalence on any held-out criterion — forward is *measured* at chance. A new model cannot be validated before Dec 14 (no second snapshot, no realised launches, no held-out ground truth). Changing the estimand 6 days before the deadline invalidates every audit that vouches for V6 and restarts the submission-preparation clock from zero. |
| Risk if done | Destroys the audited reproducibility story; likely produces a ranking no better than V5's forward ranking (0.916145, screened out). |

### IMP-11 — REJECT: Change farm-bar or economics assumptions to flatter farm counts

| Problem | 37/38 deployable FARM rows lose money at plan deposit; the $25/h bar looks weak. Temptation: lower the bar, raise the drop share, or raise the ticket size. |
| Evidence | FARM-bar sensitivity: $25/h → 55; $50/h → 14; $100/h → 0. Gap report §6.4. |
| Why REJECT | The assumptions (7% drop share, $5,000 ticket, 4% T-bill, 12 weeks) are unvalidated against any realised drop — changing them to produce more FARM rows is gaming the entry's own rule, not improving it. A judge who recomputes farm economics (the audit did, first-principles, 0 mismatches) would find the change. The honest farm story is a differentiator; a flattered one is a liability. |
| Risk if done | Credibility loss on the one dimension where V6 is demonstrably honest; possible audit failure on re-verification. |

### IMP-12 — REJECT: Add features (category offsets, more signals) to the prevalence model

| Problem | Leaders claim richer feature sets; V6's prevalence model has no category offsets. |
| Evidence | Ablation (server validation): the shrunk category rate already dominates (SD of β·z = 1.189, ~2.5× the next feature); score-ablating it moves top-10 EV +46.1%. Gap report §6.5. |
| Why REJECT | The model is already dominated by one category-level prior; adding more features without held-out evidence risks overfitting a 758-row snapshot with a proxy label. No out-of-sample test exists that could validate the additions before the deadline. |
| Risk if done | Ranking instability (top-10 overlap would move unpredictably); invalidates the audited model; consumes the remaining days. |

### IMP-13 — REJECT: Resubmit V5 as-is to chase a 20-match run

| Problem | V3 got 20 matches, V4/V5 got 12; a 20-match run might lift V5's interval. |
| Evidence | V5: 0.916145 [0.889362, 0.942928], rank 5,832; screen line now 0.948666. The 12-vs-20 determinant is UNKNOWN. |
| Why REJECT | No evidence a re-submission changes the match count, and no evidence V5's ranking can reach the screen line even on 20 matches (its interval high would need +0.005738 just to touch the screen line, and the readiness review found zero 12-match entries with interval high ≥ money line). Re-submitting consumes 1 of ~5 remaining quota slots for an entry already screened out, and under Force_Last it would supersede nothing of value. |
| Risk if done | Wastes a quota slot that V6 needs; no plausible upside. |

### IMP-14 — REJECT: Copy leaders' claimed methods / title vocabulary without evidence

| Problem | Leaders' titles claim AUC .84/.80, Brier .179–.211, "two held-out tests", "placebos rejected". Temptation: adopt the same claims or the same headline numbers. |
| Evidence | All leader claims are self-reported in titles; no public evidence supports them (gap report §3.2, §9). |
| Why REJECT | V6's numbers are audited; copying unverified claims would be fabrication. The judge compares dashboards, not titles — and V6's audit file, not its title, is its evidence. |
| Risk if done | Direct credibility loss if the judge verifies a copied claim; violates the mission's evidence rules. |

---

## Recommended scope (what to actually do)

**Do, in order, only after explicit user authorisation per item:** IMP-01 → IMP-02 → IMP-03 → IMP-04 → IMP-05 → IMP-06. Then IMP-07/08/09 only if time and byte headroom remain.

**Do not do:** IMP-10, IMP-11, IMP-12, IMP-13, IMP-14 under any circumstances in this window.

**Hard stop:** if IMP-01 + IMP-02 are not decided by Dec 9 17:00 WIB, or the bundle proof fails on Dec 10, stop V6 preparation — V5 stands by default (see `V5_V6_DECISION_MEMO.md` and `TOP10_6_DAY_EXECUTION_PLAN.md`).
