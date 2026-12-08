# TOP 10 COMPETITIVE PATCH PROPOSALS — V6 Option D (token-radar-01)

**Date:** 2026-12-08. **Deadline:** Mon 2026-12-14 17:00 WIB.
**Status of every patch below: PROPOSED ONLY. Nothing here has been implemented.** Each patch needs its own explicit user authorisation, and implementation is separate from submission (SR-45).
**How to read this file:** P0 = potentially decisive · P1 = material, manageable risk · P2 = cosmetic/minor · REJECT = unsupported, misleading, too risky, or unlikely to matter. "Demonstrated potential" means the patch addresses a weakness this red-team verified with evidence — not that it is proven to raise the judge score. **No patch in this file has a locally measurable score effect** (no local judge exists); benefits are stated as the judge-facing defect removed, and validation is stated as what can actually be checked before Dec 12.

**Dependencies every patch shares (not repeated per patch):** the frozen tree must be unfrozen; any dashboard/dossier change requires a rebuild, re-screenshot, byte-budget check against the 750 B dossier-text headroom, and re-audit; and no patched version can be submitted until the submission path unblocks (P-2 replacement-route decision + bundle proof with `check --transcripts` + SR-45). The submission-path items are prerequisites from the previous mission's backlog (IMP-01/IMP-02), not patches in this file.

---

## P0 — Potentially decisive

### PATCH-01 — Two-axis first view (co-equal Token Opportunity + Farming Opportunity)

- **Affected files:** `dashboard/index.html`, `dashboard/app.js`, `dashboard/app.css`, `out/screenshots/*.png` (re-shoot), dossier regeneration (`out/dossier.json`, `out/data.js` if the data shape changes — it should not).
- **Exact proposed change:** make the first view two-axis instead of EV-default. (1) KPI strip leads with BOTH numbers — "Top expected value $26.3M (USDD, SKIP)" and "Top farmable $92.39/h modelled (Nucleus, not deployable; best deployable at plan is Byreal +$0.18/h)". (2) Two tables side by side on the first view — top 10 by EV (each row showing verdict + net/h) and top 10 by modelled net/h (each row showing EV + plan-deposit $/h). (3) Keep the read-strip warning verbatim. (4) Either default tab = the farm lane, or a single two-axis landing showing both tables before either full ranking. **No numbers change; only the hierarchy does.** A working sketch exists in scratch (`two-axis-mock.html`, built from exact stored values).
- **Expected benefit:** removes the hierarchy defect behind weaknesses #2/#3 — the judge no longer meets a valuation story whose top 10 is all SKIP while the farm story lives one click away. Direct effect on criteria 3 (farm plans) and 4 (dashboard); indirect effect on criterion 2 (the prevalence/forward split is less exposed when the farm axis is co-equal, because the entry no longer asks the EV ranking to carry the whole product).
- **Evidence:** farm lane P@10/20/40 = 1.00 vs EV ranking 0.00/0.00/0.025; deployable-FARM-first top-10 carries $50.5M EV vs $0 in the EV ranking's top 10; EV/farm top-10 overlap 0/10, 0/20 (see `EV_FARM_RANKING_INVESTIGATION.md` §§3–4). The mock demonstrates the layout with real values.
- **Risk:** byte budget (dossier text 64,786/65,536 B, 750 B headroom — the new copy must be paid for elsewhere); re-screenshot risk (new first view must still read at 1440×900); a judge that prefers a single ranking may find two tables busy; the patch does NOT fix the underlying economics (FARM rows still lose money at plan deposit) — it only presents them honestly side by side.
- **Validation method:** re-screenshot the new first view and review it as a first-time judge (short inspection); byte check (dossier text ≤ 65,536 B); full test-suite re-run (11/12 must hold, test 7 still submission-time only); independent review of the new hierarchy against the mock; dossier byte-identical rebuild check.
- **Estimated effort:** ~4–6 h (layout + copy + re-screenshot + re-audit), plus the shared rebuild/re-audit overhead.
- **Required authorization:** user — unfreeze + rebuild + re-audit, and the P0 submission-path decisions (prompt route, bundle hygiene) before any submission.

### PATCH-02 — Screenshot order: filtered view 3rd, farm view 4th (or drop to 3 shots)

- **Affected files:** `out/screenshots/*.png` (re-shoot/reorder), dossier regeneration (image order).
- **Exact proposed change:** reorder the dossier screenshots to 1-board, 2-detail, 3-filtered, 4-farm — matching the three views the judge's brief names (board, detail, filtered) — or drop to exactly those 3 shots. No other change.
- **Expected benefit:** criterion-4 evidence (the filtered view) is visible even if the judge effectively reads only the first three screenshots. Direct effect on criteria 1 and 4.
- **Evidence:** dossier order today is 1-board, 2-detail, 3-farm, 4-filtered (VERIFIED from dossier text); the judge's brief names three views (RULES.txt, quoted in the final report §2). Whether the judge reads all four or effectively the first three is UNKNOWN — this patch removes the downside of the unknown.
- **Risk:** minimal. If the judge reads all four, the change is neutral; the farm shot is still present, just 4th.
- **Validation method:** read the dossier image order after rebuild; view the PNGs (confirm the filtered view's KPI/read-strip/filter bar are in frame — see PATCH-06).
- **Estimated effort:** ~1–2 h (re-shoot + rebuild).
- **Required authorization:** user — unfreeze + rebuild, and the P0 submission-path decisions before any submission.

---

## P1 — Material

### PATCH-03 — H1 and KPI qualification (stop understating the board and the top row)

- **Affected files:** `dashboard/index.html` (H1 + KPI strip copy), dossier regeneration.
- **Exact proposed change:** H1 "40 watchlist protocols, ranked by expected value" → an accurate statement of the board ("197 pre-token protocols, ranked by expected value"). KPI "Top expected value $26.3M (USDD)" → carries its verdict ("$26.3M (USDD, SKIP, −$18.71/h)").
- **Expected benefit:** removes two misleading first-screen claims a fast judge reads before anything else. Direct effect on criteria 1 and 3.
- **Evidence:** H1 says 40 while the table shows 197 rows (VERIFIED); KPI names USDD, a SKIP row at −$18.71/h, without its verdict (VERIFIED from board + dossier).
- **Risk:** byte budget (750 B headroom); negligible otherwise.
- **Validation method:** re-screenshot review; byte check; suite re-run.
- **Estimated effort:** ~1 h.
- **Required authorization:** user — unfreeze + rebuild.

### PATCH-04 — Disclosure accuracy fixes (two inaccurate sentences)

- **Affected files:** dossier text / dashboard copy (methodology section; exact locations per the Dec 2 readiness review).
- **Exact proposed change:** fix the two inaccurate disclosure sentences identified in the previous mission's backlog (IMP-03): the S2-M1 sentence and the byte-budget sentence (+356 B vs the +250 B planning ceiling). Exact replacement wording to be set at implementation time and re-audited — the defect is the inaccuracy, and the fix must be byte-budgeted.
- **Expected benefit:** removes judge-verifiable inaccuracies from the entry's honesty assets. Direct effect on criterion 2 (the value model's documentation) and on the entry's credibility generally.
- **Evidence:** previous mission's backlog IMP-03 + Dec 2 readiness review (HISTORICAL); the +356 B figure exceeds the +250 B planning ceiling, so the fix itself needs a byte-budget decision.
- **Risk:** the fix costs bytes against the 750 B headroom; any wording change must be re-audited for accuracy.
- **Validation method:** byte check; independent re-read of the two sentences against their evidence; suite re-run.
- **Estimated effort:** ~1–2 h.
- **Required authorization:** user — including an explicit byte-budget decision (the +356 B fix exceeds the +250 B planning ceiling).

### PATCH-05 — Surface the cohort badge and independent-reproduction asset on the first screen

- **Affected files:** `dashboard/index.html` (cover/first screen), dossier regeneration.
- **Exact proposed change:** surface on the first screen, in a few words, the two assets V6 already has and no leader demonstrates publicly: the evidence-cohort breakdown (29/19/62/87) and the independent byte-identical reproduction. Wording to be set at implementation time within the byte budget.
- **Expected benefit:** V6's strongest differentiators (auditability, honesty) become judge-visible instead of buried in methodology §12. Direct effect on criteria 4 and 5.
- **Evidence:** cohort breakdown and reproduction evidence live in methodology §12 and a detail-view note, not on the cover or the board's first screen (VERIFIED from dossier text); no leader's public artifact demonstrates either (competitor analysis, §4.3).
- **Risk:** byte budget (750 B headroom) is the binding constraint; adding copy may require cutting copy elsewhere; effect on the judge score is plausible but unmeasurable locally.
- **Validation method:** re-screenshot review (first-screen comprehension check); byte check; suite re-run.
- **Estimated effort:** ~2 h.
- **Required authorization:** user — unfreeze + rebuild.

---

## P2 — Cosmetic or minor

### PATCH-06 — Filtered screenshot re-shoot + compare screenshot + small text fixes

- **Affected files:** `out/screenshots/4-filtered.png` (re-shoot), `dashboard/app.js` / `app.css` (empty-state text, truncated name cells), dossier regeneration; optionally a new compare-view screenshot.
- **Exact proposed change:** re-shoot the filtered view with KPI, read-strip, and filter bar in frame; add empty-state text; fix 2 ellipsis-truncated name cells; add a compare-view screenshot if byte/time budget allows.
- **Expected benefit:** small criterion-1/4 fixes; the filtered view's evidence no longer rests on its caption alone.
- **Evidence:** shot-4 framing per the prior audit (HISTORICAL — PNGs not rendered this session); 2 truncated cells and no empty-state text (HISTORICAL).
- **Risk:** minimal; same rebuild caveat as all patches.
- **Validation method:** view the PNGs; suite re-run.
- **Estimated effort:** ~2–3 h.
- **Required authorization:** user — unfreeze + rebuild.

### PATCH-07 — Fix the `farm_audit.json` schema sentence ("" vs null)

- **Affected files:** `DATA-SCHEMA.md` §8.
- **Exact proposed change:** correct the sentence claiming `farm_audit.json`'s `recommended_action` is `null` for the 29 refusals — the shipped file uses empty string `""` (0 nulls, 29 empty). The 29 refusals remain identifiable via non-empty `reason_if_not_recommended`.
- **Expected benefit:** removes a wrong schema sentence; cosmetic.
- **Evidence:** verified this mission (EV/FARM investigation §5): 0 nulls, 29 empty strings in the shipped file.
- **Risk:** negligible.
- **Validation method:** read the file after the change.
- **Estimated effort:** <1 h.
- **Required authorization:** user — unfreeze (DATA-SCHEMA is part of the frozen tree).

---

## REJECT — do not implement

| Proposal | Why rejected |
|---|---|
| Category-rate fallback 0 → fold-global rate (OOF log-loss 0.6366 → 0.6196) | Real but unvalidated improvement on the has-token proxy, not on launches; changes board odds by up to 0.65 per row; forces a full rebuild + re-audit 6 days out; does not address the estimand mismatch, which is the actual risk. Log for post-deadline. |
| Recalibrating prevalence odds for out-of-time use | Walk-forward test label is right-censored (test positive rate 0.34–0.41 vs 0.55 overall); recalibration would partly fit censoring; no realised launch outcome exists to validate against. |
| Switching primary ranking to the forward Weibull | tdAUC 0.5005 at 1y (chance); age-only (Spearman −1.0 with age); its EV ranking *is* V5's ranking verbatim — a resubmission of a known-below-the-line ranking. |
| Any new model | No defensible labels (no realised launches); no time to build, validate, audit, and document before Dec 14; choosing a model for attractive rankings is the failure mode this mission prevents. |
| Changing the $25/h bar, 7% drop share, or $5,000 ticket | No local data identifies better values; any change reclassifies rows without validation and would be label manipulation for appearance. |
| Changing the deployability (purchase≠deposit) rule | No independent validation exists either way; binaryx alone would move the split 38/17 → 39/16. |
| Changing FARM/THIN/SKIP labels, EV, thresholds, or probabilities to make FARM appear higher | Cosmetic manipulation; destroys the auditability that is V6's differentiator. |
| Hiding the forward column | Destroys the honesty differentiator; the disagreement is structural and would be found in source anyway. |
| Hiding or softening the plan-deposit warning | The warning is the entry's most honest element; removing it converts a disclosed weakness into a hidden one. |
| Claiming 198 rows (adding a row to match the modal 198) | A model change with no held-out evidence, for a 1-row cosmetic difference. |
| Copying leaders' title claims ("AUC .84", "held-out twice", "live model lab") | Claims V6 cannot support with its own evidence; the judge reads titles, but fabricating claims is worse than modest true numbers. |
| Resubmitting V5 | V5 is rated 0.916145, screened out, rank falling; resubmission consumes quota for a known-below-the-line entry. |
| Any patch that changes a number to look better without changing the underlying evidence | Same reason as label manipulation: the red team rejects cosmetic score-chasing throughout. |

---

## What these patches do NOT do

- They do **not** fix the prevalence/forward estimand split (structural; not fixable before Dec 14).
- They do **not** fix FARM economics (the $5,000-ticket verdict vs $50 plan deposits is structural).
- They do **not** raise the judge score by any measurable amount — no local judge exists to measure it. Their demonstrated potential is to remove judge-visible defects and present the entry's two axes honestly.
- They do **not** unblock the submission path. The P0 submission-path decisions (prompt-route replacement, bundle hygiene, byte budget) and SR-45 remain separate, prior requirements.

## Reassessment note (previous backlog)

The previous mission's backlog (IMP-01–09) was reassessed, not repeated. IMP-01/IMP-02 (submission path) remain prerequisites, not patches. IMP-03 (disclosure fixes) becomes PATCH-04 here. IMP-04–09's presentation items are subsumed by PATCH-01/03/05/06 with narrower scope. Every model-change, farm-rule-change, and new-feature item from that backlog is REJECT here, for the reasons in the table above.
