# EV vs FARM Ranking Investigation — V6 Option D (token-radar-01)

**Date:** 2026-12-08. **Deadline:** Mon 2026-12-14 17:00 WIB.
**Inputs (read-only, hashes verified):** `v6/out/board.json` (`e72f4cda…`), `v6/out/data.js` (`cb46c588…`), `v6/out/dossier.json` (`558e8ffe…`), `v6/out/farm_audit.json` (`6e937aea…`), `v6/data/farm_evidence.json` (`481c9dba…`), `v6/work/economics-197.csv` (`2c2c3ed3…`), `token-radar-01-kit/input/snapshot.json` (`42a71213…`), `v5/out/board.json` (`b6bea9ef…`). All eight hashes match the previous mission's recorded hashes exactly. Frozen repo HEAD `dd29e4d`, tree clean.
**Method:** `scratch/ev_farm_analysis.py` (pure Python 3 stdlib), reading board/data.js directly from the repo and recomputing from stored row fields; farm-economics formulas re-implemented from reading `v6/lib/model.ts` (`farmEcon`, `gasFor`, `holdDaysFor`, `capitalFor`) — no repo code executed. **Validated** = exact arithmetic recomputation from stored fields. **Exploratory** = any scenario changing an assumption. No ground-truth launch outcome exists anywhere in the tree, so nothing here is a validated prediction.

---

## 1. The fact, reproduced exactly

| Quantity | Prior mission | This investigation | Status |
|---|---|---|---|
| Rows; verdicts | 197; 55 FARM / 45 THIN / 97 SKIP | 197; 55 / 45 / 97 | ✓ exact |
| EV total | $925,327,391 | $925,327,391 | ✓ exact |
| Top-10 EV | $178,560,274 (19.30%) | $178,560,274; 19.30% | ✓ exact |
| Top-10 EV rows all SKIP | 10/10 SKIP | 10/10 SKIP | ✓ exact |
| Top-20 EV all SKIP | all SKIP | 19 SKIP + 1 THIN (Tydro, rank 20) — **0 FARM in top 20** | ✓ exact, wording refined |
| First FARM at EV rank | 39 (marginfi-lending) | rank 39, marginfi-lending, $42.77/h | ✓ exact |
| Precision@10 / @20 (FARM) | 0/10; 0/20 | 0.0; 0.0 | ✓ exact |
| Precision@40 (new) | — | **1/40 = 0.025** (only marginfi-lending) | new |
| Precision@55 | 4/55 (7.3%) | 4/55 = 0.0727 | ✓ exact |
| Precision@100 (new) | — | 21/100 = 0.21 | new |
| Median FARM rank | 114 | 114 (mean 111.36; range 39–162) | ✓ exact |
| Median THIN / SKIP rank | 93 / 76 | 93; 76 | ✓ exact |
| EV share: SKIP / FARM / THIN | SKIP 60.4% | SKIP 60.41% ($558,966,549); FARM 18.94% ($175,237,238); THIN 20.65% ($191,123,604) | ✓ exact |
| AUC, EV vs FARM label | 0.413 | 0.4129 | ✓ exact |
| P(0 FARM in top 10 / top 20) under hypergeometric null | 0.035 / 0.00096 | 0.0345 / 0.000955 | ✓ exact |
| Deployable FARM | 38/55; EV $127,536,928 (13.8%) | 38; $127,536,928; 13.78% | ✓ exact |
| FARM rows net-positive at plan deposit | 2 (byreal +$0.26, goonfi +$0.13); only byreal deployable | same | ✓ exact |
| Rows negative at plan deposit | 194 of 196 priced rows | 194/196 | ✓ exact |
| Gas > plan deposit | 43 rows | 43 | ✓ exact |
| Σ ev_p10 / ev_p25 | $611.2M / $741.2M | $611,157,209 (66.0%); $741,228,429 (80.1%) | ✓ exact |
| EV concentration | 41 rows carry 50%; 101 carry 80%; Herfindahl 0.0093 | 41; 101; 0.00931 | ✓ exact |
| Evidence × verdict | VERIFIED rows contain 0 FARM; 13 FARM on CONTRADICTED/UNVERIFIED | VERIFIED 0 FARM (17 SKIP, 5 THIN); CONTRADICTED 8 FARM, UNVERIFIED 5 FARM | ✓ exact |
| Farm bar sensitivity | $10→70, $15→68, $25→55, $50→14, $100→0 | same, extended: $20→58, $30→41, $40→25, $75→6 | ✓ exact |
| Forward-EV top-10 = V5's top-10 verbatim | 10/10, same order | 10/10, same order | ✓ exact |
| Spearman(prevalence odds, forward p12m) | −0.525 | −0.5252 | ✓ exact |
| Farm economics re-derivation error | <$0.005 | **$0.00** max error on 196/196 rows | ✓ exact, tighter |

**New cross-checks:** `data.js` vs `board.json`: 0 mismatches (6 row fields + 3 farm fields × 197 rows). `economics-197.csv` vs board: 0 mismatches on 785 checked fields. EV = conditional × odds holds on 197/197 rows (max rel. err 9.3e-06, from stored 6-decimal odds rounding). Dossier text 64,786 bytes UTF-8 (750 spare).

**Reproduction verdict: every prior number reproduced exactly. No corrections to the prior mission's headline figures.** Two wordings refined (top-20 is "zero FARM", not "all SKIP"; re-derivation error is $0.00).

---

## 2. Why top EV entries are SKIP — explanation verdicts

### (A) EV valid but misaligned with user decisions — SURVIVES

**Test.** If EV and farm profit were the same question, EV rank and net/h rank would agree. Drop = EV×0.07×$5,000/(TVL+$5,000): for large TVL the drop saturates while gas and cap charge stay flat, so high-TVL rows are EV-rich and farm-poor.

**Result.** Spearman(EV, net/h) = **−0.105** over all 197 rows — weak, *not* a monotone anti-correlation. The inversion is a **top-of-board** phenomenon: top-10 EV rows have median TVL **$348.1M** vs FARM rows' **$10.7M** (SKIP median $52.0M); the top-10 median net/h is **−$16.36/h**; AUC(EV vs FARM) = **0.413** (above-median EV predicts NOT-FARM); median EV of FARM rows ($2.91M) is *lower* than median EV of SKIP rows ($4.36M). 43.8% of EV sits in rows with TVL ≥ $100M ($405.3M); 11.1% in rows with TVL ≥ $1B ($102.7M). Hypergeometric null: P(0 FARM in a random top 10) = 0.035; in top 20 = 0.00096 — the depletion is real, and it is mechanical (drop ∝ EV/(TVL+5000)), not predictive.

**Verdict: SURVIVES.** EV answers "what is a launch worth"; the verdict answers "does a $5,000 ticket at a 7% drop share clear $25/h". Different questions — and the board's headline ranking answers only the first.

### (B) Labels correct but dashboard makes EV dominant — SURVIVES IN WEAKENED FORM

**Test.** Default ranking is EV; KPI names a SKIP row as "Top expected value"; the farm lane is one click away. Inspected `dashboard/app.js`, `dashboard/index.html`, and screenshots `1-board.png`, `3-farm.png`.

**Result.** Default ranking is Token Opportunity (EV). H1: **"40 watchlist protocols, ranked by expected value"** — while the table shows **197 rows**; the subline corrects it ("197 pre-token rows"), but the H1 a judge reads first understates the board 5×. KPI strip: "Top expected value **$26.3M (USDD)**" — USDD is **SKIP at −$18.71/h**; the KPI does not carry its verdict. The farm qualifier *is* present: "55 FARM (**38 deployable**) · 45 THIN · 97 SKIP". The two-line read-strip directly under the KPI strip is the most honest element of the first view: it states the EV definition, the $5,000 modelled ticket, and **"at $50, 37 of the 38 deployable FARM rows lose money"**. First screen (screenshot 1): 20 visible rows = **19 SKIP + 1 THIN, 0 FARM**, all but one with red negative net/h. The methodology (§10, §12, §15, §17) discloses the inversion, the 37/38 plan-deposit losses, the non-deployable farm-lane #1, and the evidence weaknesses — but it sits *below* the board; a judge who stops at the table is not warned by it.

**Verdict: SURVIVES IN WEAKENED FORM.** The dashboard is unusually honest — the warning is present and prominent. But the *hierarchy* still leads with EV: the H1, the unqualified top-EV KPI naming a SKIP row, and a default table that reads as "nothing here is farmable". A careful judge is warned; a fast judge is not. The defect is hierarchy, not concealment.

### (C) Classification rules too conservative / miscalibrated — SURVIVES AS "ARBITRARY, NOT MISCALIBRATED"

**Test.** Vary the $25/h bar, the 7% drop share, and the $5,000 ticket; re-apply the identical rule at the plan deposit; count rows blocked by each leg of the rule.

**Result.** Bar sensitivity (FARM count): $10→70, $15→68, $20→58, **$25→55**, $30→41, $40→25, $50→14, $75→6, $100→0. Doubling the bar quarters the count. 4 FARM rows sit within $1/h of the bar; 3 THIN rows sit within $5/h below it (project-x 24.74, hylo-protocol 23.83, set-protocol 22.91). Drop-share sensitivity: 3.5%→**8**, 5%→21, **7%→55**, 10%→77, 14%→102. Halving the share cuts FARM by 85%. Ticket sensitivity: $1,000→**0**, $2,500→11, **$5,000→55**, $10,000→79. **Same rule at the plan deposit ($50/$100/$150/$500/$1,000): 0 FARM rows.** Only 2 of 55 FARM rows are even net-positive at their plan deposit (byreal +$0.26, goonfi +$0.13). **The net > capCharge (T-bill) leg binds on ZERO rows.** FARM is exactly net/h ≥ $25 on this board — the rule is a single-threshold rule wearing a three-condition costume. (The leg is correctly implemented; it simply never decides anything here.) Gas alone exceeds the drop on **52 rows**. No derivation of $25/h exists anywhere in the repo: `model.ts` says only "The V5 verdict rule is unchanged"; DATA-SCHEMA.md and the dashboard methodology state the rule but never justify $25/h against any wage, opportunity cost, or calibration.

**Verdict: SURVIVES AS "ARBITRARY, NOT MISCALIBRATED".** The rule is applied exactly as written (0 mismatches on 196 rows), so this is not a coding error. But the $25/h bar is unjustified in the repo, the count is more sensitive to the drop share and the ticket than to the bar itself, and the verdict is decided at a ticket 100× the capital the plan instructs. The classification is reproducible; its economic meaning is ticket-size artefactual.

### (D) Farm utility and token value are separate dimensions — SURVIVES

**Test.** If EV and farm payoff were one dimension, the two rankings would agree and the farm lane would be redundant.

**Result.** Top-10 overlap (EV ranking vs farm ranking): **0/10**. Top-20 overlap: **0/20**. Spearman of the two rank orders over the 176 shared rows: **−0.281**. Farm-lane precision@k (FARM): @10 = **1.00**, @20 = **1.00**, @40 = **1.00**, @55 = **1.00**. EV in the farm lane's top 10: **$30,375,498** (17.0% of the EV ranking's top-10 $178,560,274). EV in the EV ranking's top 10 that is deployable-FARM: **$0**.

**Verdict: SURVIVES.** No single ordering can serve both questions. A combined score (e.g. EV × deployability, or EV rank + farm rank) would hide the trade-off instead of resolving it and would need a weighting no local data justifies. The farm lane's coherence is definitional, not predictive — but that is precisely why it must be presented as a *separate* axis rather than folded into the EV order.

### (E) Data / assumptions insufficient — SURVIVES (and bounds everything else)

**Test.** No realised launch outcome exists for any board row; the only scored label is the has-token prevalence proxy on a survivorship-biased snapshot; the two estimands rank the board oppositely.

**Result.** `ground_truth_outcomes_present`: **false** — no outcome field in the board, evidence file, or snapshot. Spearman(prevalence odds, forward p12m) = **−0.525**; Spearman(EV, forward EV) = 0.565. Forward-EV total (conditional × forward p12m) = **$451,150,264** — essentially V5's total ($451,150,252, Δ$12 from stored-field rounding), and its top 10 *is* V5's top 10 verbatim. The prevalence top 10 shares only 5/10 with V5. Stored validation (quoted, not recomputed): value-curve log R² **0.1434**; walk-forward calibration slope (primary 645, clip [0.01, 0.99]) **0.2146**; OOF AUC (758) **0.7077**.

**Verdict: SURVIVES.** E does not compete with A–D; it caps the strength of any claim built on them. The EV-vs-FARM inversion is fully explained mechanically (A), but whether the EV total or the FARM verdicts predict anything real cannot be tested locally: no outcome field exists, out-of-time calibration is poor (slope 0.21), the value curve explains 14% of log-variance, and the two estimands disagree about *which* protocols are likely to launch.

### (F) Other evidence-backed explanations — SURVIVES AS SECOND-ORDER CONTRIBUTORS

- **Shared-action double-count (real, small).** marginfi-lending (FARM, rank 39, $42.77/h) and project-0 (THIN, rank 28, $15.53/h) are one P0 Bank supply action under two board rows; combined EV **$14,048,998** (1.5% of the $925M total) must be counted once. The farm lane also ranks the same action's $/h twice.
- **100× ticket/plan gap (largest second-order defect).** Modelled ticket $5,000 vs typical plan deposit $50. The verdict is decided at 100× the capital the plan instructs; at the plan deposit the same rule yields 0 FARM (§2C).
- **Uniform 7% drop share (unmodelled assumption).** Applied uniformly including staking, purchase and perp rows, where a token drop may not be the return at all — the dashboard methodology §14 admits this. No local data estimates a category-dependent share; flagged, not re-estimated.

---

## 3. Is the current ranking useful?

**As a valuation list: yes, with qualifications.** The EV ranking is a coherent, reproducible ordering by prevalence-weighted implied value, with rank intervals and EV intervals on every row. Its top 10 is not a stable set (7 of 10 rows have rank_p90 > 10; median rank-interval width 11 ranks top-10, 30 overall; joint-bootstrap median EV width 1.50× P25–P75, 2.16× P10–P90) — but it is stable *enough* that the top-10-all-SKIP fact is not a resampling artefact: the rows that could enter the top 10 are also predominantly SKIP (median SKIP rank 76 vs median FARM rank 114).

**As a farming guide: no.** The default ranking's top 10 contains $0 of deployable-FARM EV; its first 20 visible rows are 19 SKIP + 1 THIN. A user who follows the default ranking to decide where to farm is pointed at rows the entry itself says not to farm.

**As a judge-facing product: the ranking is the entry's central contradiction.** Criterion 2 asks for a value ranking; criterion 3 asks for farm plans. The entry answers both — with two different row sets — and presents only the first by default. The contradiction is disclosed honestly in the read-strip and methodology, which is why it is judge-visible rather than hidden, and why it is a severity-CRITICAL weakness rather than a minor one.

---

## 4. Two-axis ranking: the verdict

**YES — two-axis is more defensible than one combined ranking.**

| Ranking | P@10 | P@20 | P@40 | EV in top 10 | Deployable-FARM EV in top 10 | Deployable FARM in top 10 / 20 |
|---|---|---|---|---|---|---|
| EV ranking (current default) | 0.00 | 0.00 | 0.025 | $178,560,274 | **$0** | 0 / 0 |
| Farm ranking (current lane) | 1.00 | 1.00 | 1.00 | $30,375,498 | $28,111,189 | 9 / 16 |
| FARM-first, then EV | 1.00 | 1.00 | 1.00 | $52,996,581 | $42,603,485 | 8 / 17 |
| Deployable-FARM-first, then EV | 1.00 | 1.00 | 0.95 | $50,476,594 | $50,476,594 | 10 / 20 |
| FARM-or-THIN-first, then EV | 0.10 | 0.25 | 0.45 | $80,494,340 | $6,384,393 | 1 / 4 |

Notes: "FARM-first, then EV" lists the 55 FARM rows by EV, then the rest by EV (top 10: marginfi-lending, mystic-finance-lending, xrpl-dex, templar-lending, vfat.io, native-credit-pool, manta-cedefi, zoo-finance, lulo, agni-finance). "Deployable-FARM-first" is the same restricted to the 38 deployable FARM rows; its top 10 are all deployable FARM and carry $50.5M of EV — the most EV any FARM-respecting top 10 achieves — but it is *also* a single ranking that demotes the $925M valuation story, and its P@40 (0.95) shows the 38 deployable rows run out before 40. "FARM-or-THIN-first" is the worst of both: it dilutes the farm signal (P@10 0.10) without recovering the EV story.

**Why two-axis, not a combined score:** the farm lane already exists and is internally coherent (P@10 FARM = 1.00 vs 0.00 for the EV ranking); the EV ranking is also coherent as a valuation list. No single ordering can serve both questions because the two rankings are disjoint at the top (0/10, 0/20 overlap). A combined score would hide the trade-off and need a weighting no local data justifies. The defensible presentation is the two-axis one the dashboard already half-builds: Token Opportunity AND Farming Opportunity as co-equal first views, with the farm view's dual $/h (modelled + plan-deposit) promoted and the EV view's headline qualified by the farm-verdict mix in its top 10. What is NOT defensible is keeping EV as the sole default while the entry's actionable claim ("55 FARM") lives one click away in a lane whose #1 row is not deployable.

**Mock:** `scratch/two-axis-mock.html` (static scratch sketch, exact stored values, both top-10 tables on the first view) + `scratch/two_axis_mock_data.json`. The mock changes no numbers — only the hierarchy. It is a proposal sketch, not a shipped dashboard.

---

## 5. Classification-rule audit (Experiment C)

**Rules as documented.** DATA-SCHEMA.md §6.1 and `model.ts` `farmEcon` agree: FARM iff net > 0 AND net/h ≥ $25 AND net > capCharge; THIN iff net > 0; else SKIP — on the MODELLED $5,000 ticket, from the DISPLAYED (2dp-rounded) net and net/h.

**Re-derivation (first principles, 196 non-suppressed rows).** Max |re-derived − stored|: drop **$0.00**, net **$0.00**, net/h **$0.00**, gas **$0.00**, net-at-plan-deposit **$0.00**, plan deposit **$0**. **Verdict mismatches: 0.** Field mismatches > $0.01: 0. Weeks/plan-minutes: 0 mismatches. `verdict` equals `farm.verdict` on 197/197 rows; `farm_steps` is exactly 7 strings on 197/197 rows. The $250 plan-deposit tier never triggers (max TVL $2.758B < $5B). Figure Markets Prime is the single documented exception (borrow-side; all money fields null; verdict SKIP with basis "suppressed modelled net $−1.89 at the $5,000 ticket").

**Edge cases.**
- **USDD (rank 1, top EV).** EV $26,312,919 at 60.0% odds; TVL $1.06B dilutes the drop to $8.72 against gas $16 (Tron first chain, $2×8) + cap charge $19.23 → net **−$26.51**, −$18.71/h, SKIP. At its $1,000 plan deposit: net −$18.10. The single largest "opportunity" loses money on the modelled ticket and at its plan deposit.
- **Nucleus (farm lane #1).** EV rank 145, farm rank 1: TVL $5.01M (board minimum), drop $158.12, gas $8, net $130.89, **$92.39/h** modelled — but `feasible: false`, UNVERIFIED, no retail depositable vault named; at its $50 plan deposit it loses $6.61 (−$4.67/h). The farm lane's headline row is not an action.
- **Byreal (the only deployable FARM row net-positive at plan deposit).** +$0.26 on $50 (+$0.18/h), Solana gas $0.80, FARM $74.05/h modelled. It rests on the description-only evidence check per dashboard methodology §12 (SUPPORTED grade, no official source opened).
- **Goonfi** is the second plan-positive FARM row (+$0.13 on $50) and is NOT deployable.
- **Marginfi-lending (first FARM, rank 39)** is net −$0.19 at its $50 plan deposit — even the first FARM row loses money at the size the plan instructs.
- **17 non-deployable FARM rows:** templar-lending, zoo-finance, stellar-dex, vena-finance, sygnum-fiusd-liquidity-fund, estate-protocol, tessera-v, bouncebit-prime, goose, binaryx-platform, kava-mint, nucleus, temple, predict-fun, goonfi, manifest-trade, boros.
- **13 FARM rows on CONTRADICTED/UNVERIFIED evidence:** templar-lending, zoo-finance, stellar-dex, vena-finance, sygnum-fiusd-liquidity-fund, tessera-v, bouncebit-prime, goose, kava-mint, nucleus, temple, goonfi, manifest-trade. **0 VERIFIED rows are FARM.**
- **Makina gas:** modelled $64 (frozen first-chain rule, Ethereum $8/tx) against ~$8 actual on Base (DATA-SCHEMA §7); Makina is SKIP at −$40.38/h. The gas overstatement does not change its verdict, but it is a known frozen inaccuracy.
- **Evidence totals, file vs board:** file totals count per-protocol statuses (UNVERIFIED 40, including the 30 contradicted); board counts are post-contradiction-override (UNVERIFIED 10, CONTRADICTED 30). Both sum to 197; consistent once the override is understood.
- **Schema-vs-file discrepancy (minor, new):** DATA-SCHEMA.md §8 says `farm_audit.json`'s `recommended_action` is `null` for the 29 refusals; the shipped file uses empty string `""` (0 nulls, 29 empty). The 29 refusals are still identifiable via non-empty `reason_if_not_recommended` (29 rows). Cosmetic, not a data loss — but the schema sentence is wrong as written.

**Classification verdict.** The rules are **REPRODUCIBLE and CONSISTENT**: re-derived from first principles with 0 mismatches on 196/196 priced rows; the one exception is documented and its basis string is carried. They are **NOT decision-useful as a farm screen without the deployability and plan-deposit qualifiers**: 17/55 FARM rows are not deployable, 13/55 rest on CONTRADICTED/UNVERIFIED evidence, 0 VERIFIED rows are FARM, and 53/55 lose money at the deposit the plan instructs.

**Most damning classification finding.** The FARM label is decided at a **$5,000 modelled ticket** while the plan deposits **$50–$150** — re-running the *identical* rule at the plan deposit yields **0 FARM rows**, and only 2 of 55 FARM rows are even net-positive at their plan deposit. The verdict is a property of the simulation ticket, not of the action the entry instructs. (Second place: the net > capCharge leg binds on zero rows, so the "three-condition" rule is one threshold; third place: 0 VERIFIED rows are FARM while 8 CONTRADICTED rows are.)

---

## 6. Judge-facing presentation (Experiment D)

**What the first view shows (default EV ranking; `app.js` + screenshots 1-board.png, 3-farm.png).**
- Header (brand, snapshot date, "197 protocols ranked", model radar-7) — then H1 "40 watchlist protocols, ranked by expected value" (says 40; board is 197).
- KPI strip: Watchlist 40/40 · Top expected value $26.3M (USDD) · Farm verdicts 55 FARM (38 deployable) · 45 THIN · 97 SKIP · Rows recomputed 197/197 · All 758 accounted for.
- Read-strip (2 lines, verbatim honesty): EV definition; "$5,000 modelled ticket; the plan deposits $50 — at $50, 37 of the 38 deployable FARM rows lose money"; FEAS. ✕ meaning; forward chance does not enter EV.
- Colkey: prevalence odds ≠ 12-month chance; FEAS. ✓/✕; † forward sensitivity.
- Controls: search, category/chain/status/verdict/evidence/feasibility filters; two ranking tabs (Token Opportunity default, Farming Opportunity one click away); Compare top 3.
- Board table (14 columns): #, Protocol, TVL, 7d, Age, Prev. odds*, FWD 12M†, Conditional, Expected value (with P25–P75 interval), Net/hour, Verdict pill, Feas., Evidence dot. First 20 rows: 19 SKIP (red pills) + 1 THIN; net/hour almost all red and negative.

**What is visible / hidden / misleading — first-time judge, short inspection.**
- *Visible:* the $925M-scale valuation story, the 55 FARM count with its 38-deployable qualifier, the plan-deposit warning strip, and — in the table itself — that the top rows are SKIP with negative $/h. The contradiction is on screen; it is not buried.
- *Hidden:* the farm lane (one click away); net at plan deposit (absent from the default table — only the farm lane's dual cell shows it); any derivation of the $25/h bar or the 7% share (none exists in the entry); the shared P0 action (detail view only).
- *Misleading:* the H1's "40 watchlist protocols" for a 197-row board; the KPI naming a SKIP row (USDD, −$18.71/h) as the top opportunity without its verdict; the Expected Value column as the widest, most prominent money column while the verdict pill is the only farm signal in the row. In the farm lane, the ranking is still by *modelled* $/h, so its headline order is the order of a ticket nobody is instructed to deploy — 9 of its top 10 rows lose money at their plan deposit.

**Detail view (strengths).** EV build-up (conditional × odds), both interval boxes with distinct labels, prevalence vs forward odds, modelled AND plan-deposit economics, feasibility with reason, evidence grade + source + check date, shared-action note, byreal-specific warning. Weakness: reachable only by clicking a row.

**Proposed alternative hierarchy (mock: `scratch/two-axis-mock.html`).** Co-equal two-axis first view: (1) KPI strip leads with BOTH numbers — "Top expected value $26.3M (USDD, SKIP)" and "Top farmable $92.39/h modelled (Nucleus, not deployable; best deployable at plan is Byreal +$0.18/h)"; (2) two tables side by side — top 10 by EV (each row showing verdict + net/h) and top 10 by modelled net/h (each row showing EV + plan-deposit $/h); (3) the read-strip warning kept verbatim; (4) default tab = the farm lane when the entry's claim is farming, or a single two-axis landing showing both tables before either full ranking. No numbers change; only the hierarchy does.

---

## 7. Conservative scenarios (Experiment E)

| Scenario | EV | % of base |
|---|---|---|
| Base | $925,327,391 | 100.0% |
| Joint-bootstrap P10 floor (Σ ev_p10) | $611,157,209 | 66.0% |
| Joint-bootstrap P25 floor (Σ ev_p25) | $741,228,429 | 80.1% |
| Top-10 EV haircut 25% | $880,687,323 | 95.2% |
| Top-10 EV haircut 50% | $836,047,254 | 90.3% |
| Exclude UNVERIFIED evidence (10 rows) | $890,399,633 | 96.2% |
| Exclude CONTRADICTED evidence (30 rows) | $752,368,738 | 81.3% |
| Exclude UNVERIFIED + CONTRADICTED (40 rows) | $717,440,980 | 77.5% |
| Exclude SKIP rows (FARM + THIN only) | $366,360,842 | 39.6% |
| FARM rows only | $175,237,238 | 18.9% |
| Deployable FARM rows only | $127,536,928 | 13.8% |
| Exclude non-deployable rows (154 kept) | $734,374,667 | 79.4% |
| Flat haircut 25% | $693,995,543 | 75.0% |
| Flat haircut 50% | $462,663,696 | 50.0% |
| Forward EV total (conditional × forward p12m) | $451,150,264 | 48.8% |
| Forward EV, FARM rows only | $57,241,284 | 6.2% |
| Shared action counted once (marginfi/project-0) | $918,942,998 | 99.3% |
| Odds shrunk to global by WF slope 0.2146 — EXPLORATORY, NOT conservative | $1,080,068,975 | 116.7% |
| Odds shrunk to global by nested slope 0.9403 — EXPLORATORY, NOT conservative | $937,089,638 | 101.3% |

**Headline.** The $925M survives every haircut that touches only weak-evidence or low-verdict rows *in part*: the joint-bootstrap P10 floor is $611M (66%), excluding all weak-evidence rows leaves $717M (78%), a flat 50% haircut leaves $463M. It does **not** survive a change of estimand — the forward (12-month) EV total is $451M — or a restriction to what is farmable: FARM-only EV is $175M (18.9%), deployable-FARM-only **$128M (13.8%)**. The honest headline range is therefore **$611M–$925M for the prevalence estimand, $128M for deployable farms, and $451M under the forward estimand the judge scored V5 on.**

**Warning on the two "shrink" rows.** Shrinking odds toward the global has-token rate (0.5488) by the walk-forward slope (0.2146) *raises* the total to $1,080M — because the board's median odds (0.478) sit below the global rate, shrinkage lifts the many below-global rows more than it cuts the few above-global ones. Those rows are NOT conservative scenarios and must not be quoted as haircuts; they show that a WF-slope shrink is not a valid conservatism adjustment here. (The nested-slope shrink gives $937M, also above base, for the same reason.)

**Sensitivity that matters more than the EV haircuts.** The FARM *count* — the entry's actionable claim — is far more fragile than the EV total: 55 → 8 at a 3.5% drop share, 55 → 0 at a $1,000 ticket, 55 → 14 at a $50/h bar, 55 → 0 at the plan deposit. Any defence of "55 FARM" must defend the 7% share and the $5,000 ticket jointly; the EV total needs no such defence, which is exactly why the two numbers should not share one headline.

---

## 8. Conclusions

1. The top-EV-all-SKIP fact is real, exact, and mechanical — not a coding error, not a resampling artefact, not chance (P(0 FARM in top 20) = 0.00096 under the null). It follows from drop ∝ EV/(TVL+5000): high-EV rows are large-TVL rows whose drops are small relative to size.
2. The FARM label is a property of the $5,000 simulation ticket, not of the instructed action: the identical rule at the plan deposit yields 0 FARM rows.
3. Two-axis presentation is more defensible than any single ranking: the farm lane is coherent (P@10 = 1.00) and the EV ranking is coherent as a valuation list; no combined score is justifiable.
4. The dashboard's defect is hierarchy, not concealment: the warning is on the first view, but the H1, the unqualified top-EV KPI, and the EV-default table still lead with the valuation story while the farm story lives one click away.
5. The EV total is robust to haircuts ($611M P10 floor) but not to estimand ($451M forward) or farmability ($128M deployable-FARM-only) restrictions. Quote the range, not the point.

## 9. Limitations

1. **No ground truth.** Every precision/AUC figure computed against FARM/THIN/SKIP is a *consistency check on a deterministic rule derived from the model's own EV*, not a predictive validation. The hypergeometric p-values measure the mechanical EV↔TVL interaction, nothing else; do not quote them as evidence the model is good or bad.
2. **Stored validation diagnostics are quoted, not recomputed.** Walk-forward slope 0.2146, log R² 0.1434, OOF AUC 0.7077, joint-bootstrap widths, and the reliability deciles are taken from `data.js`/`DATA-SCHEMA.md`. (The model workstream recomputed them independently — see `MODEL_ROBUSTNESS_REPORT.md`.)
3. **Exploratory vs validated.** The reproduction (§1), re-derivation (§5), ranking comparisons (§4), and deterministic scenarios (§7, except the two shrink rows) are exact arithmetic on stored values. The shrink rows, the "what if the bar/share/ticket were different" counts, and the two-axis mock are exploratory — they show sensitivity and presentation alternatives, not corrected estimates.
4. **Presentation judgement is code + screenshot inspection**, not a live-browser session: the dashboard is static (`data.js` is its only data source), so reading `app.js`/`index.html` and the shipped screenshots determines the first view exactly. No browser run was needed or performed.
5. **The $25/h bar, 7% share, and $5,000 ticket are taken as given parameters.** This investigation tests their consequences; it does not estimate better values, because no local data identifies them.
6. **One measurement note.** The dossier text is 64,786 *bytes* UTF-8 (64,401 characters); the prior mission's 64,786 figure is bytes and reproduces exactly on that basis.

## 10. Artifacts

- `scratch/ev_farm_analysis.py` — the analysis script (single source of truth for this report).
- `scratch/ev_farm_results.json` — all computed quantities.
- `scratch/ev_farm_tables.csv` — long-form tables (142 rows).
- `scratch/two_axis_mock_data.json` + `scratch/two-axis-mock.html` — the two-axis first-view mock.
- `scratch/ev-farm-findings.md` — the workstream narrative this report is built from.
