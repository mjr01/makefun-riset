# V6 RED-TEAM FINAL REPORT — Make.fun Token Launch Radar (token-radar-01)

**Date:** 2026-12-08. **Deadline:** Mon 2026-12-14 17:00 WIB (10:00 UTC). **Remaining at writing:** ~5 days 20 h.
**V6 frozen commit:** `dd29e4df844569aeec244b1de8d3f617d139cbcc` (tree clean before and after this mission).
**Scope:** red-team analysis and isolated experiments only. No V6/V5 modification, no bundle, no upload, no submission, no authenticated API, no quota, no credentials, no `muse.db`, no `MEMORY.md` edit.
**Evidence base:** three workstreams in `v6-redteam/scratch/` — `criteria-competitor-findings.md`, `ev-farm-findings.md` (+ `ev_farm_analysis.py`, `ev_farm_results.json`), `model-robustness-findings.md` (+ `model_robustness.py`, `model_robustness_results.json`, `server-model-validation.md`).

**Labels:** VERIFIED = directly confirmed from evidence read this session · HISTORICAL = previously recorded, not freshly re-verified · INFERENCE = reasoned interpretation · UNKNOWN = evidence unavailable.

---

## 0. Verdict

**Does V6 have a defensible path to Top 10 before the deadline? NO EVIDENCE OF A REALISTIC PATH.**

Top 10 means a money-line rating: interval low above 0.952432, i.e. a rating in roughly the 0.961–0.968 band on a full 20-0-0 run. V6 would need roughly **+0.045–0.052 over V5's 0.916145** (INFERENCE from the observed score levels). The best iteration gain ever observed (V4→V5, presentation + evidence, identical model) was +0.010837 — about a quarter of what is needed. No available change has demonstrated anything close to the required gain, and V6's two most severe weaknesses are structural and judge-visible at the first differing criterion. What V6 *does* have a (narrow, unproven) path to is **clearing the final screen** (interval low above 0.948666, rank ≤ 40, final-heat participation) — and only if the submission path unblocks, which itself needs user decisions by Dec 9.

This report does not say V6 is bad. It says the evidence does not support a Top-10 claim, and the work worth doing in the remaining days is narrow, presentation-level preparation aimed at screen-clearing — not a model redesign, not a farm-rule rewrite, and not a submission of the current artifact as-is.

---

## 1. Verified baseline

| Item | Value | Status / source |
|---|---|---|
| V6 repo HEAD / tree | `dd29e4d` / CLEAN | VERIFIED, this session |
| Deadline | 2026-12-14T10:00:00Z | VERIFIED (leaderboard API `phase.ends_at`; public bounty page) |
| Active submission V5 | `V5 submission`, round 5, 2026-11-29 | VERIFIED (receipt, non-sensitive fields; leaderboard API) |
| V5 rating | **0.916145** [0.889362, 0.942928], 12-0-0 | VERIFIED (fresh leaderboard API, Dec 8 13:24 UTC, complete 95.8 MB) |
| V5 rank, fresh | **6,050** (was 5,832 at ~16:49 WIB — slipped ~218 places in ~3.5 h while the rating did not move) | VERIFIED |
| Money line (10th interval low) | **0.952432** | VERIFIED, unchanged since 16:49 WIB |
| Screen line (40th interval low) | **0.948666** | VERIFIED, unchanged since 16:49 WIB |
| V5 shortfall | 0.005738 below screen; 0.009504 below money | VERIFIED |
| Top 1 | teman-rehanja **0.968313** [0.957079, 0.979546], 20-0-0 | VERIFIED |
| Top 10 band | 0.964424–0.968313, all 20-0-0 | VERIFIED |
| Field size | 35,419 entries, 34,729 rated | VERIFIED |
| V6 rating | None — never submitted | VERIFIED (absence; no receipt exists) |
| V6 board | 197 rows; 55 FARM / 45 THIN / 97 SKIP; 40/40 watchlist | VERIFIED (recomputed from frozen board) |
| V6 EV | $925,327,391 total; top-10 EV $178,560,274 | VERIFIED (recomputed exactly) |
| Dossier text | 64,786 / 65,536 B (**750 B headroom**) | VERIFIED |

**The gap, quantified.** To clear the screen, a new entry needs interval low above 0.948666; for Top 10, above 0.952432. On the observed discrete score levels that means a rating in the ~0.961–0.968 band on a full 20-0-0 run. Whether a new submission gets 12 or 20 dev matches is UNKNOWN (V3 got 20, V4/V5 got 12; no determinant established). HISTORICAL finding, uncontradicted: zero 12-match entries had an interval high at/above the money line (max 0.948596).

---

## 2. Official judging criteria (RULES.txt, quoted)

> "Rank by these criteria, the most important first.
> 1. A working radar: the board covers every protocol on the snapshot's watchlist, ranks the pre-token ones by an implied value it states, and the screenshots and the code agree; a screen with no data or code behind it counts for nothing. The watchlist is the floor, never the ceiling, so a board may carry protocols below it.
> 2. The value model: the implied value follows from the snapshot's own figures, the protocol's TVL, its seven-day growth and how long it has run with no token, and not from a hardcoded list of names; the board separates protocols whose token already trades from those still to come.
> 3. Farm plans: each protocol's plan gives concrete steps with what they cost and how long they take, not slogans.
> 4. The dashboard as a page: sortable and filterable, readable at a glance, with a detail view for each protocol.
> 5. It looks made: a chosen palette, consistent spacing, type that reads, not a framework pasted wholesale.
>
> Go through the criteria in order, find the first one where they differ, and let that decide unless a later one differs by much more."

**Weights: UNKNOWN, not equal.** No numeric weights exist anywhere in the kit. The rubric gives only ordinal priority plus the close-pair rule. A loss at criterion 1 or 2 decides a game unless a later criterion differs "by much more" — an unquantified threshold (UNKNOWN).

**Gate (pass/fail, not scored):** seven rows, all must pass — dashboard files, board file, sorted-by-value, coverage (min watchlist coverage = 1), farm steps (3–12 strings, 20–600 chars), screenshots (3–4 images, ≤512 KiB, long side ≤1440, short side ≥800), dossier matches (byte-for-byte `buildDossier`, ≤1.5 MiB). Board: 100–4,000 rows; ranks 1–N; implied values non-increasing; not all equal.

**Heats/final:** dev = 1 game vs each of 4 fixed house dashboards, then 8 more games in 2 rounds of 4 vs the 7 house members nearest even; +2 rounds of 4 if the interval high reaches the money line. Final: screen at place 40; shortlist plays 3 Swiss rounds, then a playoff of the top 12 + 3 games between the top two. Rewards: 1st $1,000; 2nd–5th $50; 6th–10th $25; total $1,325 USDC on Solana.

---

## 3. V6 strengths (what it does better)

1. **Coverage and gate mechanics are airtight.** 40/40 watchlist, 197 rows, ranks 1–197 exact, implied values non-increasing and all distinct, dossier text complete, 4 screenshots present, board slugs all in the snapshot. 157 rows below the watchlist floor satisfy "the floor, never the ceiling". (VERIFIED)
2. **Per-row evidence and contradiction handling are the best in the observable field.** 22 VERIFIED / 135 SUPPORTED / 30 CONTRADICTED / 10 UNVERIFIED per-row grades, cohorts 29/19/62/87 dated 2026-11-29/30, contradiction handling inside plans (e.g. Anthias Labs vault maxDeposit 0). No leader's public artifact shows per-row evidence; Patient Index admits its farm plans are generic. (VERIFIED for V6; competitor side UNKNOWN beyond that admission)
3. **Farm plans are literally concrete.** 1,379 steps; 100% mention cost, 98% mention time; every row carries cost and time; sampled steps name minimums, assets, risks, per-transaction fees, setup minutes. (VERIFIED)
4. **Uncertainty treatment no leader demonstrates publicly.** Rank ranges (rank_p10/p90) and EV p10–p90 intervals on all 197 rows; joint-bootstrap widths; model-selection rationale written down and audited. (VERIFIED)
5. **Computation is exact.** Every stored model number reproduces under three independent implementations (local gradient descent following `model.ts`, local fully-converged L-BFGS-B, pure-stdlib server script) — full-fit β to 5e-05, board odds to max |Δ| 5e-07, all five OOF per-fold values, nested Platt maps, Weibull scale 2.9841 / shape 0.5407, tdAUC 0.5005/0.5683/0.6582, all four walk-forward splits. Farm economics re-derive to $0.00 max error on 196/196 rows, 0 verdict mismatches. (VERIFIED)
6. **Honesty is load-bearing and unusual.** The dashboard's read-strip warns in plain text that at $50, 37 of the 38 deployable FARM rows lose money; the methodology discloses the EV/FARM inversion, the non-deployable farm-lane #1, and evidence weaknesses. (VERIFIED)

---

## 4. Critical weaknesses (ranked by expected damage in pairwise games)

| # | Weakness | Severity | Criterion |
|---|---|---|---|
| 1 | **Prevalence/forward split hands the judge the attack at criterion 2.** Primary ranking is ever-launch prevalence; the display-only forward column disagrees (Spearman −0.5252, top-10 overlap 5/10; forward top-10 = V5's verbatim). Criterion 2's "how long it has run with no token" reads naturally as forward 12-month probability. A judge reading it that way decides against V6 at the first differing criterion. | CRITICAL | 2 |
| 2 | **Top-10 EV all SKIP; first FARM ranks 39th.** Precision@10 (FARM) = 0/10, @20 = 0/20, @40 = 0.025. Median FARM rank 114/197. 60.41% of EV sits in SKIP rows. The board's two headline stories point at different row sets. Structural: farm drop is diluted by TVL (drop ∝ EV/(TVL+5000)). | CRITICAL | 3 |
| 3 | **FARM verdicts lose money at the plan deposit.** Verdicts are computed at a $5,000 modelled ticket; plans deposit $50–$1,000. Re-running the identical rule at the plan deposit yields **0 FARM rows**. Only byreal (+$0.26) is net-positive among deployable FARM; 194/196 priced rows are negative at plan deposit. The farm-lane screenshot's own caption advertises Nucleus −$4.67/h at the $50 plan deposit. | CRITICAL | 3 |
| 4 | **Unrated against a rising bar.** No rating; V5 analogue 0.916145 is 0.005738 below the screen line and falling (rank 5,832 → 6,050 in ~3.5 h). ~+0.046 needed for Top 10. | CRITICAL | — |
| 5 | **Modest validation vs leaders' claimed numbers.** OOF AUC 0.7077 pooled (0.7135 fold-mean); walk-forward slope 0.13–0.33 (primary 0.2146); forward tdAUC 0.5005. Leaders' titles claim AUC .84/.80, Brier .172–.180, "every term held-out tested twice" — unverified self-reports, but the judge reads titles, not audit reports. | HIGH | 2 |
| 6 | **Headline value scale ~12× smaller than the best-documented competitor.** Patient Index top-1 $313,890,156 vs V6 top-1 (USDD) $26,312,919; same protocol (Steakhouse) V6 #3 at $20,112,426. Definitional (V6 multiplies by ~0.6 prevalence odds; Patient Index uses TVL × multiples with no odds shrinkage) — but a judge comparing boards side by side sees one radar claiming ~$314M and another ~$26M. | HIGH | 2 |
| 7 | **FARM count is knife-edge and arbitrary.** $25/h bar has no derivation in the repo. FARM 55 → 14 at $50/h, → 8 at 3.5% drop share, → 0 at a $1,000 ticket, → 0 at the plan deposit. 4 FARM rows sit within $1/h of the bar. The net > capCharge leg binds on zero rows — the "three-condition" rule is one threshold. | HIGH | 3 |
| 8 | **Category-rate prior dominates the ranking.** Dropping it moves top-10 EV +46.1% and total EV +18.6% (Spearman 0.853); OOF AUC 0.71 → 0.63, EV +17%. The ranking's biggest single-point sensitivity is a category-level prior, not protocol-specific signal. | MEDIUM | 2 |
| 9 | **4 screenshots; farm shot displaces the filtered view.** Dossier order is 1-board, 2-detail, 3-farm, 4-filtered; the judge's brief names three views (board, detail, filtered). UNKNOWN whether the judge reads all four or effectively the first three. | MEDIUM | 1, 4 |
| 10 | **Cover under-uses V6's distinctive assets.** Independent reproduction and the evidence-cohort breakdown live in methodology §12, not on the first screen. Leaders' titles compete hardest on the cover. | MEDIUM | 5 |
| 11 | **Dossier headroom 750 B constrains every copy fix**, including the priced +356 B disclosure fix (vs +250 B planning ceiling). | MEDIUM (constraint) | — |
| 12 | **0 VERIFIED rows are FARM while 8 CONTRADICTED rows are.** 13/55 FARM rows rest on CONTRADICTED/UNVERIFIED evidence. | MEDIUM | 3 |

**What is deliberately NOT on this list:** the submission-path blockers (P-2 `typed` structurally blocked, transcript gate 0/12, usage rows 0, SR-45 not given, kit 63 vs 85). Those are a readiness-review matter, not judge-facing weaknesses — but they gate whether any fix above can ever be submitted.

---

## 5. EV vs FARM — the critical question, in brief

Full investigation: `EV_FARM_RANKING_INVESTIGATION.md`. Headlines:

- **Every prior number reproduced exactly** from `v6/out/board.json` + `data.js`: 197 rows, 55/45/97, EV $925,327,391, top-10 EV $178,560,274, P@10/P@20 = 0/10 / 0/20, first FARM rank 39 (marginfi-lending), median FARM rank 114, SKIP EV share 60.41%, deployable FARM 38/55 with EV $127,536,928 (13.8%). Two wording refinements: top-20 is "zero FARM" (19 SKIP + 1 THIN), not "all SKIP"; farm economics re-derive to $0.00 (not <$0.005).
- **Explanations tested:** (A) EV valid but misaligned — SURVIVES (top-of-board phenomenon; Spearman(EV, net/h) −0.105 overall; top-10 median TVL $348M vs FARM $10.7M; AUC(EV vs FARM) 0.413). (B) Dashboard makes EV dominant — SURVIVES IN WEAKENED FORM (hierarchy leads with EV; H1 says "40 watchlist protocols" for a 197-row board; KPI names USDD, a SKIP row, as top EV — but the read-strip warning is prominent and honest). (C) Rules arbitrary, not miscalibrated — SURVIVES (no derivation for $25/h anywhere in the repo; counts collapse under any parameter change). (D) Separate dimensions — SURVIVES (top-10/20 overlap between EV and farm rankings is 0/10, 0/20; no combined score is justifiable). (E) Data insufficient — SURVIVES and bounds everything (no ground-truth outcome exists; walk-forward slope 0.2146; value-curve log R² 0.1434). (F) Second-order contributors — shared P0 action double-counted ($14.0M, 1.5%); 100× ticket/plan gap; uniform 7% share.
- **Two-axis verdict: YES.** Two-axis is more defensible than one combined ranking. Farm lane P@10/20/40 = 1.00 vs EV ranking 0.00/0.00/0.025; deployable-FARM-first top-10 carries $50.5M EV vs $0 in the EV ranking's top 10. A mock exists in scratch (`two-axis-mock.html`, exact stored values, both top-10 tables on the first view).
- **Conservative scenarios:** $925M survives haircuts only in part — joint-bootstrap P10 floor $611M (66%), weak-evidence exclusion $717M, flat 50% haircut $463M. It does NOT survive an estimand change (forward EV $451M) or restriction to farmable rows (deployable-FARM-only $128M, 13.8%). Honest range: **$611M–$925M prevalence estimand, $128M deployable farms, $451M forward.**

---

## 6. Model analysis, in brief

Full report: `MODEL_ROBUSTNESS_REPORT.md`. Headlines:

- **Computation is exact; the model is the problem, not the arithmetic.** Every stored number reproduces under three independent implementations.
- **Corrections to figures in the mission brief:** OOF AUC 0.7135 is the mean of per-fold AUCs; pooled OOF AUC is **0.7077** (log-loss 0.6366). Walk-forward slope is **not** 0.13–0.16 under the repo protocol — stored primary is **0.2146**, repo-protocol range **0.13–0.33**. Ranking correlation is Spearman **−0.5252** (Pearson −0.5557), not −0.5236. Top-10 overlap 5/10 is the *EV* ranking vs V5; the launch-odds top-10 overlaps V5 in **0/10**; forward-EV top-10 reproduces V5's top-10 verbatim.
- **Prior mission's divergent numbers diagnosed:** its OOF (0.6194/0.7118) and WF slopes (0.1277/0.1603) came from a global category-rate fallback instead of the documented 0 fallback, and recalibration on unclipped predictions. Its `quant_oof_preds.csv` was its own refit output (max |Δ| 0.65 vs repo OOF on one row), not a repo input.
- **Target mismatch:** prevalence logistic estimates P(has a token *today*, 2026-11-14) — a cross-sectional state. Forward Weibull estimates P(launch in the *next 12 months* | no token yet at current age). On the board, forward p12m is a deterministic monotone function of age alone (Spearman −1.0 with age) — it carries no protocol-specific information. Their outputs cannot be compared as probabilities; their rankings disagree because they answer different questions.
- **Calibration:** a row the model calls 80% likely is ~54% likely out-of-time; a row it calls 20% is ~39%. The odds work as a ranker (OOF AUC 0.71, walk-forward AUC 0.61–0.63) but not as probabilities — EV inherits the distortion.
- **Sensitivity:** EV total $883M–$1,081M across reasonable odds variants; the category rate is the single fragile input (drop it: OOF AUC 0.71 → 0.63, EV +17%). Growth coefficient is negative (−0.3054); log TVL is nearly irrelevant to the odds.
- **Leakage:** clean, with two qualifications — shipped board odds use in-sample category rates (honest-OOF odds differ by up to 0.39 on single rows); evidence grades use post-snapshot checks (2026-11-29/30). **Survivorship bias is present and unquantifiable locally** — the largest unquantified threat to the EV total. Walk-forward log-loss is confounded by right-censoring of the test label.
- **Model-change verdict: NO model change justified before Dec 14.** Switching to forward resubmits V5's ranking; recalibration can't be validated (test label is right-censored, no realised launches exist); the one arguable improvement (category fallback 0 → global, OOF log-loss 0.6366 → 0.6196) changes board odds by up to 0.65 per row and would force a full rebuild 6 days out — log it for post-deadline.

**The 7 questions, answered in one line each:** (1) OOF AUC 0.7135 (pooled 0.7077) shows the four features carry real signal about *which protocols have a token today*, out-of-fold — it says nothing about future launches. (2) tdAUC 0.5005 says age carries zero discrimination for has-token among young protocols; the forward column cannot rank young protocols by anything except youth. (3) Slope 0.13–0.33 means stated probabilities collapse toward the base rate out-of-time (80% → ~54%, 20% → ~39%). (4) Correlation −0.5252 means the two estimands rank the board almost oppositely — prevalence odds rise with age, forward chances fall with it. (5) Top-10 overlap is 5/10 only for EV-vs-V5 (shared value curve); odds-alone rankings overlap V5 0/10. (6) The metrics do not measure the same target — different transformations of the same proxy label; neither is a launch-prediction score. (7) **Prevalence should drive the ranking** — the only model with honest out-of-fold discrimination, protocol-specific features, and internal coherence with the dossier — with the explicit caveat that it answers "has a token now", not "will launch in 12 months", so the choice is a framing bet, not a validated match to the judge's target.

---

## 7. Competitor comparison

Leaders' code is private: every top-12 entry carries `source_withheld: true`. Methodology is known only from entry titles and third-party write-ups. No methodology was inferred from a score alone.

| Dimension | V6 | Strong competitor | Evidence | Gap severity |
|---|---|---|---|---|
| Watchlist coverage | 40/40, 197 rows | 198 rows modal; #1–#5, #7, #10 claim 198 ranked / 758 accounted | V6 board vs snapshot; leader titles (fresh API) | NEGLIGIBLE (1 row) |
| Provenance / evidence | 22 VERIFIED / 135 SUPPORTED / 30 CONTRADICTED / 10 UNVERIFIED per-row; cohorts dated | Leaders UNKNOWN (titles claim "evidence-first cover" / "integrity strip", no per-row evidence public). Patient Index: farm plans admitted generic | V6 board + dossier; agensi.io (fresh) | V6 AHEAD on auditability; UNKNOWN on judge-visible evidence quality |
| Value model | Prevalence logistic × OLS conditional; OOF AUC 0.7077 pooled; forward tdAUC 0.5005; WF slope 0.13–0.33 | #1 Huber size-curve + peer odds, claimed AUC .84/.80; #2/#3 "every term held-out tested twice"; Patient Index TVL × size × growth × maturity (formula public) | V6 audit/quant; titles (API); dev.to (fresh) | HIGH against leaders *as claimed*; UNKNOWN as true (unverified self-reports) |
| Ranking / decision utility | Ranked by EV; top-10 all SKIP; first FARM rank 39 | Leaders' rankings unobservable (code private). Scores observable: top-12 all 20-0-0 at 0.9644–0.9683 | V6 board; leaderboard API (fresh) | CRITICAL on the only outcome that pays |
| Farm utility | 1,379 steps, 100% cost / 98% time; FARM verdict at $5k ticket, mostly losing at plan deposit | "Costed farm verdicts", "net-per-hour farm verdicts" (titles only); no leader's farm $/h public. Patient Index farm plans admitted generic | V6 board + dossier; titles; agensi.io | HIGH — V6's farm story is internally contradictory in judge-visible text; leaders' magnitude UNKNOWN |
| Ranking scale | Top-1 EV $26,312,919 | Patient Index top-1 $313,890,156 (same protocol, Steakhouse, V6 #3 at $20,112,426) | V6 board; dev.to (fresh) | MEDIUM — scale gap VERIFIED; judge penalty INFERENCE |
| Dashboard | Sortable/filterable/detail present; dossier complete; 4 screenshots; shot-4 framing gap | UNKNOWN — no leader dashboard public. Titles advertise cover artefacts, sliders, live labs, 2D farm matrix | V6 dashboard/dossier; titles | UNKNOWN |
| Visual hierarchy / cover | Chosen palette (cream/teal/gold), system font stack, quiet cover; strongest assets buried in §12 | Titles compete on cover: evidence/integrity strips, KPI strips, rank-1 plan on cover | V6 CSS; titles | MEDIUM (INFERENCE) |
| Evidence quality of claims | Every headline number reproduces (three independent recomputations, 0 mismatches); two independent forensic audits | Patient Index: "local tests 20/20, kit check 13/0, byte-identical" (self-reported). Boltbook: byte-identical rebuilds (self-reported). Leaders: none public | Gap report + scratch; dev.to, boltbook (fresh) | V6 AHEAD on auditability; auditability NOT in the rubric |
| Reproducibility | Deterministic byte-identical rebuilds; 12-test suite 11/12 (test 7 FAIL is submission-time only) | UNKNOWN for leaders | V6 audit reports (HISTORICAL) | V6 AHEAD, same caveat |

**Strongest competitor evidence, ranked:** (1) The Top-10 titles themselves (fresh API) — ten entries at 0.9644–0.9683 on full 20-0-0 runs, framing "value × fitted odds" with term-by-term held-out gating; establishes the bar, not any method. (2) Patient Index (dev.to + agensi.io, verified fresh) — only competitor with a fully public model formula and stated score (93.7520% provisional, self-reported); beats V6 on headline scale and dashboard interactivity claims, weaker on farm-plan provenance — the single dimension where V6 demonstrably leads a named competitor. (3) Boltbook round 5 (verified fresh) — 91.31%, 12-0-0, rank 2,501, calibrating how crowded the 0.91–0.94 band is. (4) JasonShenn repo (verified fresh) — simplest public model, rank UNKNOWN; useful as a floor. (5) @ironic-bit (page verified fresh; score HISTORICAL) — 93.4805% on a single-curve model, evidence a simpler model can outscore V6's analogue.

**Not accessible / not re-checked:** `make.fun/s/01a1e394-…` now returns HTTP 404; `make.fun/s/01a1e08d-…` not re-fetched (UNKNOWN); second agensi.io skill page, second boltbook post, threads post (HTTP 200, content not read) UNKNOWN.

---

## 8. Experiment results (summary)

| Experiment | What was done | Result |
|---|---|---|
| A — Ranking utility | EV ranking vs farm ranking vs two-axis vs FARM-first variants; P@10/20/40, EV distribution, stability | Two-axis wins: farm lane P@10/20/40 = 1.00 vs EV 0.00/0.00/0.025; deployable-FARM-first top-10 carries $50.5M EV vs $0. EV top 10 unstable (7/10 rows rank_p90 > 10) but top-10-all-SKIP is not a resampling artefact |
| B — Model robustness | Reproduce metrics (3 implementations); sensitivity to cohort, temporal split, missing data, assumptions | All stored numbers reproduce exactly; EV $883M–$1,081M across variants; category rate is the fragile input; WF AUC 0.60–0.63 stable, calibration never transports (slope 0.13–0.33) |
| C — Farm classification | Re-derive rules from first principles; edge cases; consistency | Rules reproducible/consistent (0 mismatches, 196/196); NOT decision-useful without deployability + plan-deposit qualifiers; FARM ⟺ net/h ≥ $25 exactly (net > capCharge binds 0 rows) |
| D — Presentation | First-view inspection (code + screenshots); two-axis mock | First view leads with EV; H1 understates board (40 vs 197); KPI names a SKIP row; farm lane one click away; mock shows co-equal two-axis first view with exact stored values |
| E — Conservative scenarios | Haircuts, evidence exclusions, estimand swaps | $925M survives in part (P10 floor $611M, weak-evidence exclusion $717M, flat 50% $463M); does NOT survive estimand change ($451M forward) or farmable restriction ($128M deployable-FARM-only) |

**What the experiments actually proved:** the arithmetic is exact (three implementations, 0 mismatches); the EV/FARM inversion is mechanical (drop ∝ EV/(TVL+5000)) and concentrated at the head of each list; the two estimands disagree by construction; the FARM label is a property of the $5,000 simulation ticket, not of the instructed action; the EV total is robust to haircuts but not to estimand or farmability restrictions. **What they did not prove:** any predictive power for future launches (no ground truth exists); any score effect of a presentation change (no local judge exists); that V6 would beat V5 in pairwise judging (unmeasurable pre-submission).

---

## 9. Unknowns and limitations

1. **V6's judge score** — unmeasurable before submission; no local metric proxies pairwise judge margins.
2. **How the judge reads criterion 2** (forward 12-month probability vs prevalence) — the single highest-leverage unknown; it decides weakness #1.
3. **Whether the judge reads all 4 screenshots or effectively the first 3** — decides the screenshot-order weakness.
4. **Whether V6 would get 12 or 20 dev matches**, and what determines it — decides whether the screen line is reachable at all on a 12-match run.
5. **What "differs by much more" means** in the close-pair rule; no numeric criterion weights exist.
6. **Leaders' actual dashboards, code, validation artefacts, per-row evidence, farm $/h** — all private; claimed AUCs/Briers/walk-forward multiples are unverified self-reports.
7. **Lines at deadline** — flat between today's two snapshots, but rose ~0.0028 over the prior 8 days; further movement UNKNOWN.
8. **Detail-view disclosure note** (audit §7.1.5) — not re-verified this session; the L-1 fix IS present in `dashboard/index.html`.
9. **Screenshot visual quality** — sizes/formats verified; PNGs not rendered this session, so framing findings rest on the prior audit (HISTORICAL).
10. **Survivorship bias magnitude** — present, unquantifiable locally; the largest unquantified threat to the EV total.
11. **Two listed competitor links not re-checked** (see §7).

---

## 10. What would have to be true for Top 10

For V6 to reach Top 10, ALL of the following would need to hold: (a) the submission path unblocks (P-2 route decision + bundle proof + SR-45) by Dec 12; (b) V6 gets a 20-match dev run (a 12-match run has never produced an interval high at the money line); (c) the judge reads criterion 2 as prevalence (or rewards V6's audited honesty over leaders' claimed AUCs); (d) the judge does not penalise the all-SKIP top-10 or the FARM-verdict/plan-deposit contradiction at criterion 3; (e) V6 scores ~0.961–0.968 — roughly +0.045–0.052 over V5, ~4× the best observed iteration gain. No evidence supports (c), (d), or (e); (b) is UNKNOWN; (a) is undecided. That is why the verdict is NO EVIDENCE OF A REALISTIC PATH — not "impossible", but nothing in the available evidence supports it, and the work worth doing is aimed at the screen line, not the money line.

---

## 11. Sources

- V6 repo @ `dd29e4d` (read-only): board, dossier, data.js, farm_audit.json, economics-197.csv, DATA-SCHEMA.md, `lib/model.ts`, dashboard files, screenshots.
- Kit: `token-radar-01-kit/competition.yaml`, `RULES.txt` (rubric quoted verbatim in §2).
- Audit reports: `v6-audit-optd/` (preflight, readiness review, independent audit, remediation, re-audits).
- Previous mission: `top10-gap-analysis/` (gap report, backlog, memo, repro doc, `scratch/quant_*`, `scratch/inputs/`).
- Public leaderboard API (plain curl, no auth): Dec 8 13:24 UTC, complete 95,830,684 B, 35,419 entries; leaderboard HTML page (57,162 B, same session, cross-check).
- Public bounty page: https://make.fun/bounty/token-radar-01.
- Competitor artifacts (all fetched Dec 8 13:24–13:25 UTC): dev.to Patient Index article; agensi.io skill pages; bishowdeep.pages.dev entry post; boltbook.fun round-5 post; github.com/JasonShenn/token-launch-radar; make.fun/s/01a1daba-… (200), /01a1e394-… (404); threads.com/@thndrbit post (200, content not read).
- Receipt `receipt-v5.json` (non-sensitive fields only).
- No authenticated APIs, no quota, no credentials, no `muse.db`, no `MEMORY.md` edits, no modifications to V6/V5 or any other project files were made in this mission.
