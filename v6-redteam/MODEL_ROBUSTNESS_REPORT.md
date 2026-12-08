# MODEL ROBUSTNESS REPORT — V6 Option D (token-radar-01)

**Date:** 2026-12-08. **Deadline:** Mon 2026-12-14 17:00 WIB.
**Scope:** read-only on the frozen V6 repo (HEAD `dd29e4d`, tree clean before and after); all experiments in `v6-redteam/scratch/`. No bundle, upload, submission, authenticated API, quota, credentials, `muse.db`, `MEMORY.md` edit, or modification of V6/V5/MVP-0.
**Method:** independent Python re-implementation of `v6/lib/model.ts` (numpy/pandas/scipy locally; a second, pure-stdlib implementation on the server). Two optimisers were run locally for every fit: the repo's own gradient descent (600 steps, step 0.1/n, as in `fitLogisticFeatures`) and fully-converged L-BFGS-B, to separate "what the code does" from "what the optimum is". They agree to ~1e-4 on every metric — optimiser convergence is NOT a source of discrepancy anywhere in this report.
**Inputs (sha256):** snapshot.json `42a71213…` (758 protocols, as-of 2026-11-14), v6 board.json `e72f4cda…`, v6 data.js `cb46c588…`, v5 board.json `b6bea9ef…`, prior mission `quant_oof_preds.csv` `ecc7b0e1…` (used only to test whether it reproduces from repo data — it does not; see §1.3).
**Artifacts:** `scratch/model_robustness.py`, `scratch/model_robustness_results.json`, `scratch/server-model-validation.md` (+ `server-model-validation.json`, `validate_server.py`).

---

## 0. Headline verdicts

1. **Every stored model number reproduces exactly** — full-fit β, board odds (max |Δ| 5e-7), all five OOF per-fold values, nested Platt (all five maps), Weibull scale/shape, tdAUC 1y/2y/3y, and all four stored walk-forward splits (log-loss and slope). Two independent local implementations and a third pure-stdlib server implementation agree to 4 decimals. **The computation is not the problem.**
2. **Three figures in the mission brief are corrected** (§1): the OOF AUC 0.7135 is a fold-mean (pooled 0.7077); the walk-forward slope is **not** 0.13–0.16 under the repo protocol (stored primary 0.2146; repo-protocol range 0.13–0.33); the ranking correlation −0.5236 is not reproduced (Spearman −0.5252, Pearson −0.5557); and the "top-10 overlap 5/10" is the **EV** ranking vs V5 — the launch-odds top-10 overlaps V5 in **0/10**.
3. **The prior mission's divergent numbers are fully diagnosed** (§1.3): its OOF (0.6194/0.7118) and walk-forward slopes (0.1277/0.1603) come from two deviations from the repo protocol — a global category-rate fallback instead of the documented 0 fallback, and recalibration on unclipped predictions. Its `quant_oof_preds.csv` was its own refit output, not a repo input, and differs from the repo's OOF by up to 0.65 on a single row.
4. **The two models estimate different things and cannot be compared as probabilities** (§2). The forward p12m is a deterministic monotone function of age alone (Spearman −1.0 with age): it carries no protocol-specific information at all.
5. **Calibration out-of-time is poor under every variant tested** (§4): a row the model calls 80% likely is ~54% likely out-of-time; a row it calls 20% is ~39%. The odds are a usable ranker (OOF AUC 0.71, walk-forward AUC 0.61–0.63) but not usable as probabilities, so EV inherits the miscalibration.
6. **Model-change verdict (§7): NO model change is justified before Dec 14.** The computation is exact, the one arguable improvement (category fallback) is unvalidated against launches and would force a full rebuild 6 days from the deadline, and switching the primary ranking to the forward model would just resubmit V5's ranking (verbatim top-10) — V5 already scored 0.916145, below the line.

---

## 1. Reproduced metrics table

### 1.1 Prevalence logistic (label: has-token proxy = `symbol` non-null, 416/758)

| Quantity | Stored | Reproduced (GD, repo protocol) | Reproduced (L-BFGS-B) | Server (stdlib) | Status |
|---|---|---|---|---|---|
| β penalised [int, logTVL, logAge, growth, catRate] | [0.1935, 0.2952, 0.4357, −0.3054, 1.0388] | identical to 4 dp (max \|Δ\| 5e-05) | [0.1935, 0.2958, 0.4359, −0.3057, 1.0398] | max \|Δ\| 5e-05 | **EXACT** |
| β unpenalised | [0.1919, 0.2954, 0.4291, −0.3428, 1.0424] | max \|Δ\| 2.5e-05 | [0.1918, 0.2959, 0.4290, −0.3437, 1.0435] | max \|Δ\| 2.5e-05 | **EXACT** |
| Feature means / SDs | [17.7347, 6.2151, −0.0636, 0.5463] / [1.8078, 0.9619, 0.1202, 0.166] | exact to 4 dp | exact to 4 dp | — | **EXACT** |
| Board odds vs stored (197 rows) | — | mean \|Δ\| 2.6e-07, max 5.0e-07 | — | max 5.0e-07 | **EXACT** |
| august-digital clip-order exception | Platt(0.004844 unclipped) = 0.037491 vs stored 0.037489 | 0.0374893 | — | — | **EXACT** |
| OOF pooled log-loss / Brier / AUC | 0.6366 / 0.2185 / 0.7077 | 0.6366 / 0.2185 / 0.7077 | 0.6367 / 0.2185 / 0.7077 | 0.6366 / 0.2185 / 0.7077 | **EXACT** |
| OOF mean log-loss / mean AUC | 0.6367 / **0.7135** | 0.6367 / 0.7135 | 0.6368 / 0.7134 | 0.6367 / 0.7135 | **EXACT** |
| OOF per-fold log-losses | 0.6605 / 0.5607 / 0.6152 / 0.6774 / 0.6698 | identical to 4 dp | — | identical to 4 dp | **EXACT** |
| OOF per-fold AUCs | 0.6895 / 0.7835 / 0.7132 / 0.6765 / 0.7049 | identical to 4 dp | — | identical to 4 dp | **EXACT** |
| Production Platt (a, b) | (0.119, 0.6318) | (0.1190, 0.6318) | (0.1192, 0.6311) | (0.119, 0.6318) | **EXACT** |
| Nested Platt slope / intercept / log-loss / Brier / AUC | 0.9403 / 0.007 / 0.6262 / 0.2173 / 0.7033 | identical, all five maps identical | 0.9402 / 0.007 / 0.6262 / 0.2173 / 0.7032 | — | **EXACT** |
| In-sample full-fit log-loss / AUC | — (see §1.4) | 0.5666 / 0.7750 | 0.5666 / 0.7750 | — | — |
| OOF AUC bootstrap 95% CI (L-BFGS pen, 1000 resamples, seed 7) | — | [0.671, 0.741] | — | — | — |
| OOF log-loss bootstrap 95% CI | — | [0.601, 0.675] | — | — | — |

**Correction 1 — "prevalence OOF AUC 0.7135".** The figure is the **mean of the five per-fold AUCs**, not the pooled OOF AUC. The pooled OOF AUC is **0.7077** (log-loss 0.6366). Both reproduce exactly; the 0.7135 label is a fold-mean. Same for log-loss: 0.6367 is the fold-mean, 0.6366 the pooled value. Either is defensible to quote, but they are different statistics and the distinction should be stated.

### 1.2 Forward Weibull (label: same has-token proxy, current-status likelihood, 645 known-age rows)

| Quantity | Stored | Reproduced | Status |
|---|---|---|---|
| Weibull scale / shape (years) | 2.9841 / 0.5407 | 2.9841 / 0.5407 (GD and server) | **EXACT** |
| tdAUC 1y / 2y / 3y | 0.5005 / 0.5683 / 0.6582 | 0.5005 / 0.5683 / 0.6582 | **EXACT** |
| Board forward_p12m vs stored | — | mean \|Δ\| 3.2e-06, max 5.1e-06 | **EXACT** |
| AUC of forward_p12m itself vs has-token (known-age 645) | — | **0.2915** | new |
| Spearman(forward_p12m, age_days) on board | — | **−1.0000** | new |

**What tdAUC actually is:** `tdAuc(h)` = AUC of the Weibull *cumulative* probability 1−S(age) against the has-token label, on protocols with age ≤ h+0.5y, using the **full-fit** Weibull (not held out). It is not an AUC of the forward p12m, and not a held-out AUC. The 1y value 0.5005 says: among protocols listed ≤1.5y ago, **age carries no discrimination at all** for has-token. The forward p12m scored against the same label gives AUC 0.2915 — *below* 0.5, because p12m *decreases* with age (shape 0.5407 < 1 → decreasing hazard) while has-token *increases* with age. The forward column ranks young protocols first by construction; the label ranks old protocols first. They point in opposite directions, which is exactly the −0.525 ranking correlation in §5.

### 1.3 Prior mission's `quant_oof_preds.csv` — does it reproduce from repo data?

**No. It was the prior mission's own refit output, not a repo input, and it does not reproduce the repo's OOF.** Against the repo-protocol OOF: correlation 0.954, mean |Δ| 0.010, **max |Δ| 0.649** (worst row: `symbiotic`, Collateral Markets — repo 0.066, prior 0.718). Diagnosis, confirmed exactly on three implementations (local GD, local L-BFGS, server stdlib):

- **Cause 1 — category-rate fallback.** `model.ts` `oddsFeatures` uses fallback 0 for a category absent from the training fold's rate table (the documented V3/Audit C protocol). The prior mission used the fold's **global** rate (~0.55) instead. Rows in rare categories that appear in a test fold but not its training fold (Collateral Markets, NFT Marketplace, DOR, Reserve Currency, Stablecoin Issuer) get ~0.05 from the repo protocol and ~0.6–0.7 from the global fallback. Swapping the fallback reproduces the prior file to mean |Δ| 0.0002, max 0.008, and its headline numbers exactly: global-fallback OOF log-loss **0.6193** (prior 0.6194), AUC **0.7118** (prior 0.7118), Platt (0.0599, 0.7329) (prior (0.0604, 0.7314)).
- **Cause 2 — walk-forward recalibration clip.** The prior mission's WF slopes (0.1277 median-date, 0.1603 at 2025-06-01) are the logistic-recalibration slopes fitted on **unclipped** raw predictions (reproduced: 0.1288 / 0.1621) with the global fallback. The repo protocol clips to [0.01, 0.99] first (reproduced: 0.2146 / 0.2788). Its WF log-losses (0.8526 / 0.8381) match the global-fallback clipped log-losses (0.8542 / 0.8379) — same predictions, different slope definition.

**Consequence:** the prior mission's §4 numbers (OOF 0.619/0.712, Platt 0.060/0.731, WF slopes 0.13–0.16) describe a *different estimator* from the shipped model, not the shipped model. The stored repo numbers (OOF 0.6366/0.7077, Platt 0.119/0.6318, WF primary slope 0.2146) are the correct figures for the shipped model under its documented protocol. The substantive conclusion is unchanged under either variant (slopes ≪ 1 everywhere), but every exact figure in the mission brief that came from the prior mission needs the corrections in §1.1/§1.4/§5.

### 1.4 Documentation discrepancy (confirmed)

`DATA-SCHEMA.md` §2 labels `model.odds.log_loss` (0.6367) and `auc` (0.7135) as "in-sample full-fit diagnostics". They are not: the in-sample full-fit log-loss is **0.5666** and AUC **0.7750**, while 0.6367/0.7135 are exactly the means of the five OOF per-fold values. Numbers right, label wrong — as the prior mission also found. A reader who takes "in-sample" at face value understates the in-sample fit and misstates what was validated.

### 1.5 Walk-forward (temporal) — stored protocol reproduced exactly

Train on `listed_at` < cutoff, test on ≥ cutoff; unpenalised logistic; raw predictions clip [1e-6, 1−1e-6]; log-loss at three clips; calibration slope on clip [0.01, 0.99].

| Split (stored) | n train/test | Test pos. rate | clip_1e6 | clip_01 | clip_05 | Slope (clip_01) | AUC |
|---|---|---|---|---|---|---|---|
| primary_645, 2025-01-01 | 322 / 323 | 0.356 | 1.0203 | **0.8917** | 0.7861 | **0.2146** | 0.606 |
| secondary_645, 2024-01-01 | 172 / 473 | 0.406 | 1.0649 | 0.9613 | 0.8718 | 0.1439 | 0.613 |
| primary_758, 2025-01-01 | 322 / 436 | 0.468 | 1.1599 | 1.0350 | 0.9270 | 0.2675 | 0.625 |
| secondary_758, 2024-01-01 | 172 / 586 | 0.480 | 1.1661 | 1.0009 | 0.8718 | 0.1323 | 0.609 |

All four reproduce to 4 decimals locally (GD and L-BFGS) and the primary_645 split reproduces on the server too. Extra repo-protocol splits (known-age only): 2024-07-01 slope 0.1816, log-loss 0.8954, AUC 0.597; 2025-06-01 slope 0.2788, log-loss 0.8566, AUC 0.632; 2025-09-01 slope 0.3347, log-loss 0.9155, AUC 0.630.

**Correction 2 — "walk-forward calibration slope 0.13–0.16".** That range is the prior mission's non-protocol variant (§1.3, cause 2). Under the repo protocol the stored splits span **0.1323–0.2675** (primary 0.2146) and the extra splits span 0.1816–0.3347. Honest range across all repo-protocol splits: **0.13–0.33**. Every value is far below 1; the range correction does not change the conclusion, it changes the numbers.

---

## 2. Target definitions — what each model estimates

### 2.1 Prevalence logistic (PRIMARY, drives EV)

**Estimand:** P(protocol has a token — `symbol` non-null — **on the snapshot date 2026-11-14** | log TVL, log age, 7-day TVL growth, shrunk category token rate, all measured on that date). Cross-sectional, fitted on all 758 protocols. The label is a *state at a date*, not an event: a protocol is 1 if it has a token today, 0 if not. It says nothing about *when* a token appeared, or whether a 0 today will become a 1 tomorrow. Young pre-token protocols are labelled 0 even though some will launch — the model treats "hasn't launched yet" as "doesn't have a token", which is correct for a prevalence question and wrong for a launch question.

**In plain language for a judge:** "Of protocols that look like this one today — same size, same age, same growth, same category — what fraction already have a token?" That is a statement about the *current* tokenised share of similar protocols, not a forecast that *this* protocol will launch one.

### 2.2 Forward Weibull (SENSITIVITY ONLY, `forward_p12m`)

**Estimand:** P(protocol launches a token **in the next 12 months** | it has no token **at its current age**), under a Weibull launch-time distribution fitted by current-status likelihood to (age, has-token) on the 645 known-age protocols (scale 2.9841y, shape 0.5407). The event time itself is never observed — the likelihood only ever sees "has a token by this age / does not". Conditional on survival-to-current-age without a token; shape < 1 means the fitted hazard *decreases* with age, so the 12-month chance is highest for the youngest protocols.

**In plain language:** "Given this protocol has survived this long without a token, what is the chance it launches one in the next year, if launch times follow the fitted Weibull curve?" That is a forecast about *this* protocol's next 12 months — which is what a token-launch radar most plausibly wants. But note §2.3: on the board it is a function of age alone.

### 2.3 Are they comparable quantities? No.

| Dimension | Prevalence logistic | Forward Weibull |
|---|---|---|
| Population | all 758 protocols | 197 pre-token board rows only (and only via their age) |
| Question | has a token *now*? | launches in the *next 12 months*, given none yet? |
| Time frame | ever (up to snapshot date) | next 12 months, conditional on current age |
| Protocol-specific inputs | TVL, age, growth, category rate | **age only** — on the board, Spearman(forward_p12m, age) = −1.0000 |
| Label | has-token state (observed) | launch event (never observed; inferred from current status) |
| Honest OOF discrimination | AUC 0.7077 pooled (0.7135 fold-mean) | tdAUC 0.5005 at 1y — no discrimination among young protocols |

Their outputs (probabilities, rankings) **cannot be compared directly**: a prevalence odds of 0.6 and a forward chance of 0.2 are answers to different questions with different denominators, and neither can be substituted for the other, averaged with the other, or used to "correct" the other. Their *rankings* can be compared (both are orderings of the same 197 rows), and they disagree sharply (§5) — but that disagreement is a fact about two different questions, not evidence that one model is wrong. The board's EV uses prevalence odds, so the $925M is an "expected value if the tokenised share of similar protocols is the launch chance" — a prevalence-weighted value, not a 12-month launch-weighted value.

---

## 3. Temporal validation, leakage, cohort and survivorship bias

### 3.1 Leakage checks — clean, with two qualifications

- **No post-snapshot features in the model.** All features (TVL, listed_at, change_7d, category) are snapshot-date values. 0 board rows with non-null `mcap_usd`; 0 with `listed_at` after as-of 2026-11-14 (max 2026-11-12); 0 with TVL ≤ 0; `age_days` recomputes exactly from `listed_at` on all 190 known-age board rows; 2 board rows with null `change_7d` (growth → 0, documented); 7 unknown-age rows all carry `forward_p12m` = 0.201015 (Weibull p12m at the 513-day median age, documented).
- **Qualification 1 — in-sample application, not leakage.** The 197 board rows were in the training set (their 0 labels contributed to the fit), and the shipped board odds use **in-sample category rates** (each row's own label in its category rate). The honest OOF evaluation recomputes rates in-fold, so the *reported* OOF numbers are clean — but the *shipped* odds are not out-of-sample. Full-fit vs honest-OOF odds on the 197 board rows (L-BFGS penalised, same Platt map): mean |Δ| 0.040, mean Δ −0.009, **max |Δ| 0.386**, correlation 0.943. Small in aggregate, material on single rows: the shipped odds overstate some rows' odds by up to 0.39 relative to the honest out-of-fold value.
- **Qualification 2 — post-snapshot evidence grades.** Evidence grades use checks dated 2026-11-29/30, after the 2026-11-14 snapshot. Grades inform verdict presentation and feasibility, not the odds model, so this is not label leakage into the model — but it is post-snapshot information in the entry, and the audit's 14 step-3 date inconsistencies sit in this seam.

### 3.2 Who is in the 197 rows, who is missing, and does it flatter the metrics?

- Snapshot 758 = 416 live-token + 342 pre-token. The board is exactly the **rankable** subset of the pre-token protocols (verified by re-applying the `isRankable` rule: rankable = 197, board = 197, set difference empty both ways). Excluded pre-token rows: 129 by category (CEX 42, Liquid Staking 38, Bridge 28, Canonical Bridge 15, Cross Chain Bridge / Liquid Restaking / Restaked BTC make up the rest), 11 by versioned name (e.g. "Aave V2"), 5 by wrapped/staked wording, 0 by exchange prefix.
- The $50M `floor_usd` in the snapshot is **not** applied to the board: board min TVL is $5,007,171 and 439/758 snapshot rows are below $50M. The board is a category/name-filtered pre-token set, not a TVL-filtered one.
- **Survivorship bias is present and unquantifiable locally.** The snapshot is the set of protocols present in DefiLlama on 2026-11-14. Protocols that died, rugged, or were delisted before that date are absent, so the 0.5488 has-token rate — and every category rate built from it — is conditional on survival to 2026-11-14. The bias inflates prevalence odds for categories with high historical mortality, and no file in this tree can measure its size. This is the largest unquantified threat to the EV total, and it flatters the prevalence odds specifically (dead protocols never appear as 0s).
- **Censoring flatters walk-forward log-loss in the other direction.** Test positive rates in walk-forward splits are 0.34–0.41 vs the overall 0.55: newer protocols have had less time to launch, so the test label is right-censored. Walk-forward log-loss therefore partly measures censoring, not model quality. No local data separates the two.
- **Board temporal halves are not stable.** Splitting the 197 board rows at median `listed_at` (2025-09-19): older half median EV $4.41M, median odds 0.549, median forward p12m 0.186, FARM share 40.0%; newer half median EV $2.56M, median odds 0.394, median forward p12m 0.267, FARM share 16.8%. The verdict mix is not stable across time, and the two odds disagree in direction across halves (prevalence favours older, forward favours newer).

---

## 4. Calibration

### 4.1 In-time calibration is mediocre-but-repaired; out-of-time calibration is poor

- In-sample, the raw logistic is over-dispersed (OOF calibration slope 0.63–0.74); the production Platt map (a=0.119, b=0.6318) corrects it in-sample, and the honest nested-Platt evaluation gives slope 0.9403, log-loss 0.6262 — the in-time calibration story is sound and exactly reproduced.
- Out-of-time (walk-forward, repo protocol), the calibration slope is **0.13–0.33** across all splits (stored primary 0.2146). Platt does not fix out-of-time calibration: the failure is temporal transport, not in-sample miscalibration.

### 4.2 What slope 0.13–0.33 (primary 0.2146) implies, in concrete terms

Take the stored primary split (slope 0.2146, intercept −0.1539), recalibration map logit(realised) = −0.154 + 0.215·logit(stated):

| Stated probability | Realised (out-of-time) probability |
|---|---|
| 0.80 | **0.54** |
| 0.50 | 0.46 |
| 0.20 | **0.39** |

A row the model calls **80% likely is about 54% likely out-of-time; a row it calls 20% likely is about 39% likely**. The model's stated spread (0.20 → 0.80, a 0.60 range) collapses to a realised spread of about 0.15. The test-set bins say the same thing directly: rows predicted < 0.20 (n=196 of 323) actually have a token 29.6% of the time; rows predicted 0.20–0.40 (n=58) actually 48.3%; rows predicted 0.60–0.80 (n=22) actually 68.2%. The bottom of the model's range is systematically under-confident and the top is systematically over-confident, and the middle is nearly flat.

**One-sentence implication:** the odds are usable as a ranker but not as probabilities — EV = conditional value × odds therefore overstates high-odds rows and understates low-odds rows out-of-time, so the $925M total is built on probabilities that do not transport.

---

## 5. Sensitivity — Experiment B

### 5.1 Odds variants (refit under an alternative reasonable assumption; board odds recomputed with the fixed production Platt map)

| Variant | Board mean \|Δ odds\| vs stored | Max \|Δ\| | Spearman EV rank vs base | Top-10 overlap | EV total |
|---|---|---|---|---|---|
| Base (GD penalised, k=4, age 365) | 0.0000 | 0.0000 | 1.000 | 10/10 | $925.3M |
| L-BFGS penalised | 0.0001 | 0.0003 | 1.000 | 10/10 | $925.2M |
| Unpenalised | 0.0031 | 0.0374 | 0.9998 | 10/10 | $922.2M |
| Unknown age 513d (forward path's rule) | 0.0087 | 0.0376 | 0.999 | 10/10 | $915.1M |
| Unknown age 180d | 0.0170 | 0.0860 | 0.997 | 10/10 | $942.5M |
| Shrinkage k=0 (raw category rates) | 0.0184 | 0.3345 | 0.977 | 8/10 | $899.5M |
| Shrinkage k=10 | 0.0101 | 0.0749 | 0.999 | 9/10 | $941.4M |
| Drop growth | 0.0318 | 0.3314 | 0.979 | 7/10 | $963.2M |
| Drop log TVL | 0.0291 | 0.0790 | 0.998 | 10/10 | $919.3M |
| Drop log age | 0.0490 | 0.2942 | 0.979 | 9/10 | $963.8M |
| **Drop category rate** | **0.1304** | **0.3613** | **0.855** | **6/10** | **$1,081.3M** |
| Drop unknown-age rows from fit | 0.0334 | 0.1937 | 0.990 | 8/10 | $883.1M |

EV total across reasonable odds variants: **$883M–$1,081M** (±~9% around base, except the category-rate drop at +17%). The ranking is stable to most choices (Spearman ≥ 0.98) and fragile to exactly one: the category rate. Honest OOF ablation (L-BFGS, pooled): full model log-loss 0.6363 / AUC 0.7075; drop category rate 0.6661 / 0.6256 (Δlog-loss +0.0465, ΔAUC −0.086); drop log age 0.6505 / 0.6851; drop growth 0.6419 / 0.7022; drop log TVL 0.6371 / 0.7024. The shrunk category rate is by far the most important feature; log TVL is nearly irrelevant to the odds (TVL matters through the value curve, not the logistic). The growth coefficient is negative (−0.3054): faster 7-day TVL growth *lowers* the model's has-token odds — counter-intuitive, and dropping growth *improves* nothing (it costs 0.006 log-loss OOF), so it is at best marginal.

### 5.2 Cohort drops (deterministic arithmetic on stored board values)

| Dropped cohort | Rows kept | EV kept | Top-10 overlap |
|---|---|---|---|
| None (base) | 197 | $925.3M | 10/10 |
| CONTRADICTED evidence (30) | 167 | $752.4M | 8/10 |
| UNVERIFIED evidence (10) | 187 | $890.4M | 10/10 |
| CONTRADICTED or UNVERIFIED (40) | 157 | $717.4M | 8/10 |
| VERIFIED evidence (22) | 175 | $696.9M | 4/10 |
| Not deployable (43) | 154 | $734.4M | 9/10 |
| Unknown age (7) | 190 | $880.1M | 9/10 |
| SKIP rows (FARM+THIN only) | 100 | $366.4M | 0/10 |
| FARM only | 55 | $175.2M | 0/10 |

Dropping the weakest-evidence rows barely moves the top-10 (the top-10 rows are mostly VERIFIED/SUPPORTED); dropping the VERIFIED rows is the most destructive single cut (top-10 overlap 4/10) — the headline EV is carried by the best-evidenced rows, a point in V6's favour.

### 5.3 Temporal-split stability

Walk-forward AUC is stable (0.60–0.63) across all cutoffs 2024-01-01 → 2025-09-01; log-loss (clip_01) ranges 0.857–1.035; slopes range 0.13–0.33, always far below 1. Ranking quality transports modestly; calibration does not transport at all, under any split. The OOF AUC bootstrap CI [0.671, 0.741] excludes 0.5 comfortably but also excludes anything above ~0.75: this is a moderately discriminating ranker, not a strong one.

---

## 6. The 7 questions — explicit answers

**(1) What does prevalence OOF AUC 0.7135 demonstrate?**
It demonstrates that the prevalence logistic ranks *has-token vs not* better than chance **on the snapshot's cross-section, out-of-fold** — pooled AUC 0.7077 (95% CI [0.671, 0.741]), fold-mean 0.7135. It is honest evidence that the four features (TVL, age, growth, category rate) carry real signal about *which protocols have a token today*. It does **not** demonstrate that the model can predict *future launches*: the label is a current state, the board rows are all labelled 0 by construction, and no realised launch outcome exists to score against. It is the strongest validation in the entry — and its scope is prevalence, not launches.

**(2) What does forward tdAUC 0.5005 demonstrate?**
Almost nothing about the forward model as a predictor — and what it does say is adverse. tdAUC(1y) is the AUC of the Weibull *cumulative* probability 1−S(age) against has-token, on protocols aged ≤1.5y, using the full-fit Weibull. 0.5005 means **age carries zero discrimination for has-token among young protocols**. Since the forward p12m is a monotone function of age alone, the forward column cannot rank young protocols by anything except youth — and youth does not predict has-token in this data. The forward model's own validation metric, on its own definition, is a coin flip at the 1-year horizon (0.5683 at 2y, 0.6582 at 3y — better only because older protocols are more often tokenised, which is the prevalence signal, not a forward signal). The forward p12m scored directly against has-token gives AUC 0.2915 — worse than chance, because it ranks young-first while the label ranks old-first.

**(3) What does calibration slope 0.13–0.33 (primary 0.2146) imply?**
See §4.2: the stated probabilities are compressed toward the base rate out-of-time. A row called 80% is ~54%; a row called 20% is ~39%. The model cannot be used at its stated probabilities for decision-making — only as a ranker — and EV computed from those probabilities inherits the distortion.

**(4) What does ranking correlation −0.5252 imply?**
That the two estimands rank the board almost oppositely. The mechanism is visible in the coefficients: prevalence odds *increase* with log age (β +0.4357; older protocols are more often tokenised), while forward p12m *decreases* with age by construction (decreasing Weibull hazard). One model says "old is likely", the other says "young is likely". The correlation is not a modelling error in either model — it is the arithmetic consequence of asking two different questions. It implies the entry's ranking depends entirely on which question the judge is asking, and the data cannot tell us which one that is.

**(5) Why only 5/10 top overlap?**
Clarified: **5/10 is the EV ranking (prevalence-EV top-10) vs V5's top-10.** The prevalence-EV ranking and V5's forward-EV ranking share 5 slugs because both rank by conditional value × odds, and the conditional values are identical (same frozen value curve) — the overlap comes from the shared value curve, while the odds disagreement (§6.4) removes the other 5. The launch-odds top-10 (by odds alone) overlaps V5 in **0/10** and the forward-p12m top-10 in **0/10**: ranking by odds alone is a different list from ranking by EV under either estimand. And the forward-EV top-10 reproduces V5's top-10 **verbatim, same order and same 10 slugs** — because V5's odds *were* forward odds on the same value curve.

**(6) Do the metrics measure the same target?**
No. The prevalence metrics (OOF AUC 0.7077, log-loss 0.6366, nested-Platt slope 0.94) are scored against **has-token prevalence on 2026-11-14**. The forward metrics (tdAUC 0.5005, Weibull log-loss 0.6474, KM log-loss 0.636) are scored against the **same proxy label** but through a survival likelihood that treats it as current-status data for an unobserved launch time — and the tdAUC is in-sample, not held out. There is no metric in the entry scored against a realised launch, because no realised launch exists in the data. The two models' headline numbers are therefore not comparable scores on a shared target; they are scores on different transformations of the same proxy label, and neither is a launch-prediction score.

**(7) Which model, if either, should drive the primary user-facing ranking?**
**The prevalence logistic — with an explicit caveat, not as an endorsement of its estimand.** Reasons, in order: (i) it is the only one with honest out-of-fold discrimination on a measured label (AUC 0.71 vs the forward model's 0.50 at 1y on its own definition); (ii) it uses protocol-specific features (TVL, growth, category), while the forward p12m is age-only and therefore cannot distinguish two protocols of the same age at all; (iii) the forward ranking is V5's ranking verbatim, so choosing forward adds nothing over the already-submitted V5 (rated 0.916145, below the line) — it would be a resubmission of the same ranking under a new label; (iv) the prevalence estimand is the one the dossier, economics, and verdicts were built around, so the entry is internally coherent under it. **The caveat:** prevalence answers "has a token now", not "will launch in 12 months". If the judge scores 12-month launch chance, prevalence is the wrong estimand and neither model fixes that — the entry is then a bet that the judge rewards prevalence-like reasoning, which is unvalidated and cannot be validated locally before Dec 14. The ranking choice is a framing bet, not a modelling conclusion, and it should be presented as one.

---

## 7. Model-change verdict: NO model change justified before Dec 14

- **The computation is exact.** Every stored number reproduces; no defect in the fit, the calibration pipeline, the Weibull, or the board odds was found. There is nothing to fix in the arithmetic.
- **Switching the primary to the forward model is not justified.** The forward model has no honest discrimination at the 1-year horizon (tdAUC 0.5005), is age-only, and its EV ranking *is* V5's ranking — which already scored below the line. Switching would trade a measured AUC-0.71 ranker for an unmeasured age sort that reproduces a known-below-the-line ranking.
- **Recalibrating the prevalence odds for out-of-time use is not justifiable.** The walk-forward test label is right-censored (test positive rate 0.34–0.41 vs 0.55 overall), so any recalibration fitted to it would partly fit censoring, not calibration; and there is no realised launch outcome to validate a recalibration against. A recalibrated EV would be a different unverified number, not a better one.
- **The one arguable improvement — category-rate fallback 0 → fold-global rate — is not justified now.** It improves OOF log-loss (0.6366 → 0.6196) and is arguably more principled for rare categories (the repo's 0 fallback drives rare-category rows to ~0.05 odds on the basis of no data). But it changes board odds by up to 0.65 on individual rows, would require a full rebuild + re-audit + dossier regeneration of a frozen entry 6 days from the deadline, and its "improvement" is measured on the same has-token proxy, not on launches — it does not address the estimand mismatch, which is the actual risk. Log it as a post-deadline improvement note, do not implement it now.
- **Do not introduce a new model.** Any new model would need defensible labels and validation; no realised launch labels exist locally, and 6 days is not enough to build, validate, audit, and document one. A new model chosen for attractive rankings would be exactly the failure mode the red team is here to prevent.
- **What is justified without a model change:** presentation and framing fixes (other workstreams' territory) — in particular, not presenting the $925M EV and the 55 FARM verdicts as if they described the same rows, and not presenting prevalence odds as 12-month launch chances. The numbers are sound; the claims around them need the estimand stated plainly.

---

## 8. Smaller findings (for the record)

- Stored `model.odds.log_loss`/`auc` are OOF fold-means mislabelled as in-sample (§1.4).
- The prior mission's OOF/WF divergence is fully diagnosed (§1.3) — a fallback choice and a clip choice, not an error in the stored numbers.
- Full-fit (in-sample) category rates shift shipped board odds by mean 0.034 (max 0.386 vs honest OOF, L-BFGS) — small in aggregate, material on single rows (§3.1).
- Category rate dominates the logistic; log TVL is nearly irrelevant to the odds; growth has a negative coefficient and is at best marginal (§5.1).
- FARM count is knife-edge sensitive to the $25/h bar (prior mission: $50/h → 14 FARM) — a presentation/economics sensitivity, not a model sensitivity.
- The $50M snapshot floor is not applied to the board (§3.2).
- Survivorship bias is the largest unquantified threat to the EV total (§3.2); its magnitude cannot be measured from local data.
- Server validation (pure-stdlib, third implementation) agrees with local on every metric to 4 decimals; see `scratch/server-model-validation.md`.

---

## 9. Limitations of this analysis

- Every validation here is scored against the has-token **proxy**, not against realised launches. No statement in this report establishes predictive power for future token launches — for either model.
- Walk-forward results are confounded by right-censoring of the test label; the calibration slopes are therefore descriptive of the proxy task out-of-time, not clean bounds.
- Bootstrap CIs are row-resampling CIs on the proxy task; they do not capture model refit uncertainty (except where the joint bootstrap is quoted from stored values) or out-of-sample error.
- The server validation re-ran the same *specification* in different code; it does not validate the specification itself (estimand choice, feature set, verdict rule).

## 10. Exact inputs, commands, config

```
# local (this VM), from ~/workspace/makefun-token-radar/v6-redteam/scratch/
python3 model_robustness.py        # ~5 s, exit 0; writes model_robustness_results.json
# inputs read (never written): v6/out/board.json, v6/out/data.js,
#   token-radar-01-kit/input/snapshot.json, v5/out/board.json,
#   top10-gap-analysis/scratch/quant_oof_preds.csv
# frozen repo: git status clean before and after; HEAD dd29e4df844569aeec244b1de8d3f617d139cbcc
# python 3.12.3; numpy 1.26.4; pandas 2.1.4; scipy 1.11.4; sklearn not installed, not needed

# server ([author server], [Tailscale IP redacted], via Tailscale tunnel proxy)
#   mkdir /home/muse/v6-redteam; scp validate_server.py + 4 inputs (hashes verified identical)
#   python3 validate_server.py   # pure stdlib, 5.6 s, exit 0; writes server-model-validation.json
#   scp back server-model-validation.json + server-run-stdout.txt; rm -rf /home/muse/v6-redteam
#   [author workdir] only listed/read (unrelated loop already DONE SUCCESS); cron untouched
```
