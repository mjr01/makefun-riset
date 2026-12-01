# MAKEFUN_WINNER_ANALYSIS.md

> **Project:** Make.fun Autonomous Competition Hunter — Phase 1, Research Only
> **Research date:** 2026-12-01 (WIB) | **Status:** READ-ONLY
> **Scope:** `token-radar-01` Top 10/20 only — the one competition with a saved leaderboard and a full audit trail. Other competitions have no winner data analysable in this phase (see §6).
> **Hard limit (read first):** winner dossiers, boards, dashboard source and transcripts are **private by design**. No Top-10 dashboard quality, model internal, or farm-plan quality claim can be established from public data. What follows is what the public fields + cover images + our own trajectory *do* support, with FAKTA vs INFERENSI labelled throughout.

## 1. Top 10 — Token Radar, leaderboard-fresh, 29 Nov 2026

Parsed this phase from `~/workspace/makefun-token-radar/leaderboard-fresh.json` (22,402 entries, verified by re-parse: top 3 = kiencx / beni-1997 / kevin at 0.966767). All Top 10: `status=finished`, `valid=1`, `provisional=true`, `scrutinised=true`, `finalist=false`, 20-0-0. Rates are `win_rate_micro / 1e6`; intervals are 90%.

| Rank | Handle | Win rate | 90% interval | Artifact bytes | W-D-L | Received |
|---|---|---|---|---|---|---|
| 1 | kiencx | 0.966767 | 0.955228–0.978305 | 780,687 | 20-0-0 | 2026-11-20 |
| 2 | beni-1997 | 0.966767 | 0.955228–0.978305 | 1,350,131 | 20-0-0 | 2026-11-25 |
| 3 | kevin | 0.966767 | 0.955228–0.978305 | 1,394,337 | 20-0-0 | 2026-11-24 |
| 4 | nyx77 | 0.965208 | 0.953367–0.977049 | 692,719 | 20-0-0 | 2026-11-27 |
| 5 | swift-orca-68-9468 | 0.965208 | 0.953367–0.977049 | 1,181,077 | 20-0-0 | 2026-11-28 |
| 6 | meena1321 | 0.964424 | 0.952432–0.976415 | 1,524,240 | 20-0-0 | 2026-11-22 |
| 7 | brisk-kestrel-93 | 0.963636 | 0.951495–0.975778 | 1,348,607 | 20-0-0 | 2026-11-28 |
| 8 | darren-mitch-vicente | 0.962846 | 0.950555–0.975137 | 585,869 | 20-0-0 | 2026-11-24 |
| 9 | reginaldwight | 0.962846 | 0.950555–0.975137 | 949,677 | 20-0-0 | 2026-11-25 |
| 10 | sudhan | 0.962052 | **0.949612**–0.974492 | 450,689 | 20-0-0 | 2026-11-18 |

**Confidence: High** (re-parsed from file + `comp/top10.txt` identical).

Key structural facts [FAKTA, High]:
- Ranks 1–3 share the *identical* interval [0.955228, 0.978305]; same for 4–5 and 8–9 — the signature of **byte-identical dossiers sharing one rate**, ordered by the bytes tie-break. The Top 10 is not 10 independent designs — effective independent winners are fewer.
- Rank-range (interval-implied rank span) is huge even at the top: rank 1 spans best 1 / worst 1,360; rank 10 spans 1 / 2,461.
- The whole Top 10 spans only **0.962052–0.966767 (0.0047 wide)**. The field is extremely clustered at the top.
- Money line (29 Nov, stable all day): **0.949612** (= sudhan's interval low). Final-screen line: **0.945810** (low #40).

### Top 11–20 (same snapshot)

| Rank | Handle | Win rate | Interval | Bytes |
|---|---|---|---|---|
| 11–16 | behzad-khanlar, rstrike, silver-ibis-46-1447, haru-selemon, nightshift-labs, calm-owl-82 | 0.962052 | 0.949612–0.974492 | 853,857–1,534,202 |
| 17–20 | fikril07, eza-anom, northpier-research, ronigrv | 0.961255 | 0.948666–0.973844 | 456,661–1,251,944 |

All 20-0-0, provisional + scrutinised. Field context (fresh file): median rate 0.860921; rank-100 rate 0.954756; rank-1,000 rate 0.941086 [High].

## 2. Top 20 titles — the only public content signal

Verbatim titles (public leaderboard field):

1. kiencx — "Launch Radar v4: every value term fitted and tested held-out twice, token odds from the peers' record, integrity strip, costed farm verdicts"
2. beni-1997 — "Token Radar v4: value and odds terms kept only if they pass two held-out tests, integrity strip, net-per-hour farm verdicts on 198 rows, every one of 758 protocols accounted for"
3. kevin — "Firstlight v2: every value term kept or dropped on two blind tests (walk-forward x2.26, leave-one-out x2.99), range honesty, costed farm verdicts in $/hour"
4. nyx77 — "Launch Radar"
5. swift-orca-68-9468 — "Civil Node"
6. meena1321 — "The Pre-Token Ledger — pre-token launch radar"
7. brisk-kestrel-93 — "Token Radar: 758 protocols in four named lanes, 305 farmable, everything set aside priced at…"
8. darren-mitch-vicente — "Open Lens"
9. reginaldwight — "Token Radar — category-calibrated launch values"
10. sudhan — "Token Radar: fitted launch pricing, 66 farm plans, a KPI strip and every one of 758 protocols accounted for"
11. behzad-khanlar — "T-Minus: … launch odds that fall with age, every term tested ten-fold and older to newer, and plan-sized farm verdicts"
12. rstrike — "Launch Radar Terminal"
13. silver-ibis-46-1447 — "Pre-Token Radar v8: implied value from TVL, 7-day growth and age; odds terms set by rule and checked nested against picking by score"
14. haru-selemon — "Unminted v4: one model file run twice and checked byte for byte, terms kept on two held-out tests, what moves each value, costed dated farm plans"
15. nightshift-labs — "Launchscope — pre-token radar: the fitted model and its out-of-sample test on the board, traded tokens as anchors, costed farm timelines"
16. calm-owl-82 — "Launch Radar: comps curve tested blind, costed farm plan for every pre-token protocol"
17. fikril07 — "Launch Radar v9: every value term fitted and tested held-out twice, full price graded LOO x2.99 and walk-forward x4.10, token odds from the peers' record, costed farm verdicts"
18. eza-anom — "Pre-Token Radar v5: launch odds given no token so far, every term tested blind twice, 11-step costed farm plans inline, all 758 protocols in lanes"
19. northpier-research — "Token radar radar-6: fitted size curve, token odds, 758 audit, rank ranges, KPI strip, cover self-check, deposit-tier farm plans, walk-forward, Expected, 2D farm matrix"
20. ronigrv — "Launch Radar: comps-fitted value tested out of sample, every farm plan netted to farm, thin or skip"

Title-keyword counts across Top 20 (counted this run): "farm" 13/20, "launch" 12/20, "held-out/blind test" language 10/20, "758" 5/20, "odds" 7/20, "fitted" 6/20, "integrity" 2/20, "KPI" 2/20. Version numbers (v2/v4/v5/v8/v9) in 8/20. Four titles are ≤3 words ("Launch Radar", "Civil Node", "Open Lens", "Launch Radar Terminal") — short titles do **not** preclude Top 10 [High for counts; **Low for any causal reading** — titles are marketing chosen by entrants].

## 3. Recurring patterns — evidenced, with provenance

Cover-image patterns below come from `v5-retrospective-report.md` §6.2 (28 Nov 2026), which read the `.webp` files in `comp/` (3 per rank for most ranks, 4 for ranks 4, 6, 9; 32 files total, 28 Nov 2026) and quoted their on-image text. They were **not re-viewed image-by-image in this run** — second-hand visual evidence, labelled **Medium** confidence. Do not upgrade them to High without re-viewing.

| Pattern | Evidence | Confidence |
|---|---|---|
| Positive farm discovery on the first screen | r1 "Worth farming, this scenario 14 of 198", r3 "WORTH FARMING AT $25/H 36 of 192", r10 "66 FARM … BEST PER HOUR +$38.96", r5 "PLANS THAT PAY 143/198". FARM counts Top 10: r1 14, r2 10, r3 36, r4 12, r5 143, r6 52, r7 25, r8 5, r10 66 (r9 none). Our V4/V5: **0 FARM** in the KPI strip. | Medium |
| Verdict-count tabs / decision-first organisation | r1 "All 198 · Farm 14 · Marginal 159 · Skip 25" and similar in r2–r4, r6, r7, r10. V4 had lane tabs but no verdict tabs. | Medium |
| Positive $/h on top rows | r1 top rows +$4.36–$12/h, r3 FARM +$30.57/h, r7 "Farm first: Drakewell $46.43/h". V4 top 10 rows: −$13 to −$51/h, all SKIP. | Medium |
| Interval contains the point estimate | r1 detail Yuzu $9.3M inside $2.8M–$32.0M; r3 Axis $12.3M inside $4.5M–$39.5M. V4: EV outside P25–P75 on 164/197 rows (83%). | Medium |
| Step-by-step value build-up in detail view | r1 "HOW THE FIGURE IS MADE" — TVL × base multiple × size curve × category = launch value × odds = implied value. V4: stat boxes + one formula sentence, no per-term build-up. | Medium |
| Farm-plan summary on the board row | r2 "FARM PLAN — Curated vault · 9 steps · 2.3 h · 84 d"; r8 "8 steps · 3.7 h on Solana"; r10 "$4.95 fees · 2.7 h · 60 d". V4: plan only in detail view. | Medium |
| Multi-factor value model dominates | 7/10 Top 10 use multi-factor (size+category / size+chains+years / size+momentum+category / size+sector+growth+age); r2/r8 size-only but keep growth/age in odds. Titles: "every value term fitted and tested held-out twice" recurs (r1, r2, r17). | Medium |
| Hazard/forward odds are the norm, but not required | r1–r4, r7, r8 use hazard odds (12m/24m). But r9/r10 have **no odds** and still outrank our V4 — caps any purely methodological explanation. | Medium |
| Compare / scenario controls / export / refit+checksum are table stakes | Present in all of r1–r10. V4 had all of them — presence does not lift, absence would hurt. | Medium |
| Generous odds + large implied values + smallest artefact among ties | r1 top-row odds 77–91% (vs 34–69% r2/r3/r8), top implied value $68.7M (vs $21.9–$30.3M), despite the *worst* LOO in Top 10 (×3.33). | Low (inference, labelled INFERENSI in retrospective) |
| Minimal clean board can win without odds/intervals/farm verdicts | r9: conditional values ~7× larger (Steakhouse $1.88B, Sentora $1.61B — unweighted by odds), multiples view admits most multiples "thin", yet rank #9 at 0.962846. Lesson: board clarity + implied-value scale matter at least as much as validation depth. | Medium |

**What the titles alone prove:** the Top 20's self-presentation converges on held-out testing, fitted (not hardcoded) value terms, odds, farm economics in $/h, and full 758-protocol accounting — but titles are marketing, and 4 of the Top 20 win with near-empty titles, so title content is **not** a causal signal [High for counts; Low for causal reading].

## 4. Token Radar case study — V3 → V4 → V5 → V6 Option D

### 4.1 Trajectory table

| | V3 | V4 | V5 | V6 Option D (unsubmitted) |
|---|---|---|---|---|
| Submission ID | `01a222c4-5543-779c-bdf2-2485c0410b62` | `01a223ed-0294-7176-815c-a4e5dbf4f603` | `01a22641-361e-72d5-a4af-5927b94a69e4` | — (build only, HEAD `21c0b5a` after R1–R5) |
| Submitted (server) | 2026-11-28 15:27:01Z | 2026-11-28 20:51:04Z | 2026-11-29 07:42:17Z | — |
| Dev rating | **0.936619** | 0.905308 | 0.916145 | Not judged; no rating exists |
| 90% interval | [0.919810, 0.953428] | [0.875626, 0.934990] | [0.889362, 0.942928] | — |
| W-D-L | 20-0-0 | 12-0-0 | 12-0-0 | — |
| Rank | 1,777 (28 Nov snapshot; 1,756 in an earlier live check — rank drifts as the field grows) | 5,371 (fresh 29 Nov; 5,410 in postmortem ~16:00 WIB) | 4,022 (prize 3,986) per postmortem owner-view 29 Nov ~16:00 WIB | — |
| Money-line gap | Interval high beats money line 0.949612 by **+0.003816** | High short of money by 0.014622 | High short of money by **0.006684**, of screen by **0.002882 (0.18 SE)** | Needs +0.045907 over V5's point rate to reach rank-10 point rate 0.962052 |
| Artifact bytes | 817,914 | 999,161 | 1,061,037 | Dossier 648,829 B; text 63,934 B (cap 65,536) |

Sources: receipts (IDs/dates/titles); `leaderboard.json` for V3; `leaderboard-fresh.json` for V4; postmortem §2.1–2.2 for V5. Confidence: **High** for V3/V4 (re-parsed); **High** for V5 numbers via postmortem, with caveat: V5 appears in **neither** saved leaderboard file — only V3 and V4 are present. Under Force_Last only the account's latest entry shows, and the fresh snapshot predates/omits V5's rating; V5's 0.916145 / rank 4,022 rests on the postmortem's owner-view verification (29 Nov ~16:00 WIB), not re-verifiable from the saved files in this run. V3's rank likewise differs by snapshot (1,756 vs 1,777) purely from field density: ~3,751 entries sit in the 0.031-wide band between V4 and V3, so ~0.01 rate ≈ ~1,200 ranks.

### 4.2 What changed strategically per version

- **V3 → V4 (the regression, −0.031):** Value curve stripped to bare OLS on 119 peers (R² 0.34 → 0.14; 12 extreme-ratio peers re-included); growth dropped by a strict pre-registered keep rule (5-fold 1.2883 vs bare 1.2364 fails, though walk-forward passed); age flipped from prevalence-logistic odds (corr age–odds +0.53) to Weibull 12m forward odds (corr −0.88; AUC@1y 0.5005); EV total halved $933M → $451M; farm verdicts 52/98/47 → **0/52/145** (priced net, $25/h bar); dashboard richer but first screen shows SKIP rows at −$51/h and methodology-heavy KPIs; intervals so wide (P10–P90 ≈ ×12) the EV sat outside them on 164/197 rows; gas wrong on 176/197 rows [High].
- **V4 → V5 (partial repair, +0.011):** Model frozen identical to V4 (197/197 rows byte-identical EV); farm plans rebuilt on evidence (20 VERIFIED / 111 SUPPORTED / 42 UNVERIFIED / 24 CONTRADICTED; 66/197 rows carry no recommendable plan); joint bootstrap intervals that bracket EV on 197/197 rows; gas fixed; dual ranking (EV + farm) with farm as default — but the default farm ranking is led by UNVERIFIED rows (goonfi, loopscale-curation) and the board screenshot shows **zero ranking rows** (methodology card fills the viewport). Rating rose to 0.916145 but still missed the final screen by 0.002882 [High].
- **Why the gap is not causally attributable [High]:** all three entries won 100% of their games, so the entire rating difference lives in **margin (0.6–1.0/call) and opponent strength — neither is public**. Naive z-scores: V3−V5 = 1.07, V3−V4 = 1.51, V5−V4 = 0.45 — none clears the 90% threshold (1.6449). The 20-vs-12 game count is a gate artefact, not dominance: only entries whose 12-game interval high reached the money line got 8 extra games. Postmortem hypotheses H1–H8: strongest is H8 (statistically more defensible but less rubric-literal) + H3/H4 (presentation advertises absence); H1 (growth removed), H2 (EV too conservative), H3 (0 FARM), H4 (methodology on first screen) all SUPPORTED as rubric-fit/presentational explanations, never as proven causes.
- **V6-A design (29 Nov, CONDITIONAL GO):** bare OLS value on 119 peers; odds = Platt-calibrated prevalence logistic (growth shrunk λ=10, β≈−0.31, only in odds half) labelled honestly as prevalence; two separate rankings (EV default, farm lane with EV ≥ $1M floor); frozen farm economics (7% / $5,000 / 4% / $25/h); dashboard back to V3 geometry (≥15 rows, no methodology card above the table). Key reproduced findings: growth coefficient sign flips across specifications (+0.38 to −1.88) — unidentified; no Model C variant distinguishable from bare OLS (all paired 90% CIs include 0; noise floor 0.051 set by a shuffled-chains negative control); Weibull shape k spans 0.1–1.30 across windows and its forward probability *falls* with age while the life-table *rises* — same estimand, opposite directions; `listed_at` is contaminated as an age proxy (75% of protocols aged ≤7d already have tokens) [High].
- **V6-B evaluation (30 Nov):** forward architecture = V5's ranking verbatim — V6-B's forward Top 10 **is** V5's Top 10, already judged at 0.916145 and screened out; a hybrid has no estimand (AND = 0 FARM, OR = 55 FARM). **Recommendation: Option D** — keep V6-A primary (prevalence), expose forward p12m as a secondary, labelled "sensitivity only — does not enter the EV" column + sort toggle. V6-A Top 10: USDD, Veda, Steakhouse, Sentora, Bittensor, CIAN, Polymarket, DeFi Saver, BitFi, b14g; top-10 EV $178,560,274; prevalence vs forward Top 10s disjoint (0/10, 0/20 overlap); EV Top-10 overlap 5/10 [High].
- **V6-A build invariants (30 Nov):** verdicts **55/45/97**, EV total **$925,327,391** exact, Platt max |Δ| 1.149e-6, 0 `forward_p12m` diffs vs V6-A fixture, Spearman 1.0000, dossier sha `47a97524…`; acceptance verdict CONDITIONAL; final build CONDITIONAL, **no submission made** [High].

### 4.3 Audit chain — V6 Option D

1. **Second independent audit (HEAD `2ccab4f`): verdict B — CONDITIONAL — REMEDIATION REQUIRED.** Build mathematically/economically sound, but: 14 farm step-3 dates contradict the board (S2-M2); evidence-date claim only PARTIAL (48 rows per-row verified 2026-11-29, 149 rows carry the Phase 1.1 batch date); test 9 cannot detect null/malformed dates (S2-M3); truncation gate silently truncates instead of failing closed (S2-M4); REPRODUCIBILITY.md is the V5 document (S2-M10); test 7 kit check FAILs genuinely (site level moved 77 → 80 → 85 while the copy pins 63/77 — submission-time only). 12-test suite 11/12 PASS, test 7 FAIL; interactive 32/32 [High].
2. **Remediation R1–R5 (commit `21c0b5a`, 18 files, +829/−195, 1 Dec):** R1 fixed the 14 step-3 dates; R2 rewrote REPRODUCIBILITY.md for V6 Option D; R3 made test 9 fail-closed (asserts 168×2026-11-29 / 29×2026-11-30); R4 made the truncation gate throw instead of slicing; R5 made check-07 compare copy vs site level from the same run [High].
3. **Focused re-audit (1 Dec): verdict A — PASS — READY FOR FINAL USER REVIEW.** All R1–R5 verified independently; full suite 11/12 PASS (test 7 FAIL by design); interactive 32/32; negative tests 16/16; two byte-identical determinism builds; invariants all held. Counts: 0 CRITICAL / 0 HIGH / 0 MEDIUM / **2 LOW / 2 INFO** [High].

**Audit lessons:** F1 (LOW) — 8 latent source-only leaves in `v6/data/farm_evidence.json` still carry "(Stream D, 2026-11-30)" while board `evidence_checked` is 2026-11-29; no shipped output affected; fix before submission with user approval. F2 (LOW) — REPRODUCIBILITY.md worktree instructions don't reproduce test 7 faithfully. Test 7 is a submission-time gate, not a build defect. Evidence dates are the recurring weak point: assert the *distribution*, not just presence. V4 audit lessons: bootstrap calibration leakage (~2 pts coverage); three AUC families not comparable; 0 FARM presentation risk; valuation TVL-only vs literal criterion 2; screenshot #3 was compare, not filtered (fixed in V5). V5 audit: PASS, no blocking defect; 2 WARNINGs (top-farm UNVERIFIED lead; `thinking_reproduces` 31.4% vs 30% bar) + 1 NOTE (`thinking_fresh` skip-as-note 45.7%) [High].

## 5. What this analysis does NOT establish

1. No winner dashboard/model/dossier quality claim beyond cover images + titles + public leaderboard fields.
2. No causal attribution of any rating difference to any feature (margins and opponents unobserved; all rating gaps < 1.6 naive SE).
3. V5's rating/rank rest on the postmortem's owner-view check, not on the saved leaderboard files.
4. V6 Option D has never been judged — its invariants are verified, its rating is unknown and unpredictable from the model work (V6 design §11.10: no tested model change moves rating measurably).
5. Leaderboard is a moving target: ranks drift with field growth; money/screen lines must be re-fetched at submission time.
6. Duplicate dossiers mean "Top 10 patterns" partly describe one shared dossier copied across accounts.

**Bottom line:** the strongest evidenced winner pattern is **presentational, not methodological** — positive farm discovery, verdict tabs, positive $/h on top rows, intervals containing the point estimate, and a step-by-step value build-up, all visible in the first screenshot — while the strongest lesson from our own trajectory is that **rubric-literal fit (V3) beat statistical defensibility (V4/V5)**, and V6 Option D is audit-clean (A — PASS, ready for final user review) but still unjudged, with F1/F2 outstanding before any submission.

## 6. Other competitions — winner data status

No winner analysis is possible yet for Thankful, Melody, News Image 27/29 Nov, Minecraft, or RUMA from the sources in this phase: no saved leaderboard, no cover-image set, and no postmortem exists for them locally. News Image 27 Nov has a provisional rank (6,099, outside paid places) and News Image 29 Nov is awaiting result — both are *our* entries, not winner data. A future winner-analysis pass for image bounties must use the same discipline: cover images + titles + rates only, never invented dashboard detail.

## 7. Sources

- `~/workspace/makefun-token-radar/leaderboard.json` (28 Nov 2026, 22,134 entries)
- `~/workspace/makefun-token-radar/leaderboard-fresh.json` (29 Nov 2026, 22,402 entries; re-parsed 2026-12-01)
- `~/workspace/makefun-token-radar/comp/top10.txt`, `comp/*.webp` (32 files, 28 Nov 2026)
- `~/workspace/makefun-token-radar/postmortem/V3-V4-V5-POSTMORTEM.md`, `V3-V4-V5-CHANGE-MATRIX.csv`
- `~/workspace/makefun-token-radar/v5-retrospective-report.md` §6.2; `v4-final-audit-report.md`; `V5-FINAL-SUBMISSION-AUDIT.md`
- `~/workspace/makefun-token-radar/v6-design/V6-RESEARCH-DESIGN-PLAN.md`; `v6b-design/V6-B-STRATEGIC-EVALUATION-REPORT.md`
- `~/workspace/makefun-token-radar/v6-audit-optd/OPTION-D-INDEPENDENT-AUDIT-REPORT.md`, `REMEDIATION-R1-R5-REPORT.md`, `FOCUSED-REAUDIT-R1-R5-REPORT.md`
- `~/workspace/makefun-token-radar/v6/ACCEPTANCE-REPORT.md`, `FINAL-BUILD-REPORT.md`, `OPTION-D-BUILD-REPORT.md`
- Receipts `receipt-v3.json`, `receipt-v4.json`, `receipt-v5.json` (IDs/dates/titles only)
