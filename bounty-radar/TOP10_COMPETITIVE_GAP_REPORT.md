# TOP 10 COMPETITIVE GAP ANALYSIS — Make.fun Token Launch Radar (token-radar-01)

**Mission:** investigation and preparation only. No submission, no bundle, no implementation was performed.
**Date of analysis:** 2026-12-08 (16:47–17:05 WIB). **Deadline:** Mon 2026-12-14 17:00 WIB (10:00 UTC). **Remaining at writing:** ~6 days.
**Staging directory:** `~/workspace/makefun-token-radar/top10-gap-analysis/`
**Companion files:** `TOP10_IMPROVEMENT_BACKLOG.md`, `TOP10_6_DAY_EXECUTION_PLAN.md`, `V5_V6_DECISION_MEMO.md`, `REPRODUCIBILITY_AND_EVIDENCE.md`. Scratch evidence: `scratch/QUANTITATIVE-FINDINGS.md`, `scratch/server-validation-results.md`, `scratch/quant_results.json`.

**Labels used throughout:** **VERIFIED** = directly confirmed from evidence read this session · **HISTORICAL** = previously recorded, not freshly re-verified · **INFERENCE** = reasoned interpretation, not fact · **UNKNOWN** = evidence unavailable. Nothing labelled INFERENCE or UNKNOWN is presented as a verified fact.

---

## 1. Executive summary

**Bottom line (INFERENCE from the verified facts below):** V6 Option D is the best-*audited* entry observable and plausibly the most honest one — every headline number reproduces exactly under two independent recomputations — but on the only metric that pays, the pairwise judge score, it is unrated, its closest measured analogue (V5, 0.916145) is screened out by a gap that **widened** to 0.005738 on fresh lines, and the leaders sit at 0.9667–0.9683 on full 20-0-0 runs. V6's realistic upside is clearing the final screen (final-heat participation), not a direct Top-10 money-line rating. And none of that matters until the submission path unblocks: the approved prompt route is structurally dead, the transcript gate is 0/12, usage rows are 0, and SR-45 is not given, with 6 days left.

**The strongest verified reason V6 is not Top-10 competitive as it stands:** it has no rating at all, and there is no local evidence that its rating would beat V5's 0.916145 — while the fresh screen line it must clear is 0.948666 and the fresh money line is 0.952432. The readiness review's historical analysis found zero 12-match entries with interval high at or above the money line (max 0.948596); V6's rating is genuinely unmeasurable because its prevalence ranking shares only 5/10 rows with the forward ranking that V5's 0.916145 was earned on.

**Three structural facts that drive the whole assessment (all VERIFIED):**

1. **The bar rose while V6 waited.** Fresh public leaderboard (2026-12-08 ~16:49 WIB): money line 0.952432 (was 0.949612, +0.002820); screen line 0.948666 (was 0.945810, +0.002856). V5 fell from rank 4,146 (Nov 30) to rank 5,832. V5's interval high (0.942928) is now 0.005738 below the screen line.
2. **Headline incoherence: EV and FARM describe almost disjoint row sets.** Top-10 EV rows are all SKIP; the first FARM row ranks 39th by EV; median FARM rank is 114/197. Precision@10 (FARM) = 0/10, @20 = 0/20. 60.4% of the $925M EV sits in SKIP rows. A judge reading the top of the board sees ten SKIP rows.
3. **The submission path is blocked, not merely undecided.** 16 blockers (Dec-2 preflight, HISTORICAL, tree unchanged since): P-2 `typed` structurally blocked, transcript gate 0/12, usage rows 0, no fresh repo, kit 63 vs 85, parent hop-2 unverified, redaction list empty, one session still undecided, SR-45 not given.

**What V6 does have (VERIFIED):** exact reproducibility (two independent recomputations, 0 mismatches), an audited model-selection rationale no competitor publishes, and a farm-economics section that refuses to flatter (37 of 38 deployable FARM rows lose money at plan deposit). Auditability is V6's clearest edge — and the least likely to move its judge score, because the judge compares dashboards pairwise and no audit score enters the rating.

---

## 2. Verified current state

### 2.1 Competition (VERIFIED — public page + public API, 2026-12-08)

| Item | Value | Source |
|---|---|---|
| Competition | token-radar-01, "Build the best token launch radar" | public bounty page |
| Reward | $1,325 USDC, escrow on Solana since 2026-11-14 | public bounty page |
| Places paid | 10 (1st $1,000; 2nd–5th $50; 6th–10th $25) | public bounty page |
| Deadline | Mon 2026-12-14 10:00 UTC = 17:00 WIB | public bounty page (also `2026-12-14T10:00:00.000Z` in page HTML) |
| Submission rule | Force_Last ("deadline is your final entry") | public bounty page |
| Rank-1 | @teman-rehanja, 0.968313, [0.957079, 0.979546], 20-0-0 | public leaderboard API |
| Rank-10 (money line) | @gentle-otter-27, 0.964424, interval low **0.952432** | public leaderboard API |
| Rank-40 (screen line) | @afolami-olalekan, 0.961255, interval low **0.948666** | public leaderboard API |
| Field | 22,180 ranked entries parsed; `submissionCount` 62,944 (incl. unranked/superseded/preparing) | public leaderboard API |
| V5 position | rank **5,832**, 0.916145, [0.889362, 0.942928], 12-0-0 | public leaderboard API |

Fresh-line movement since Nov 30 (VERIFIED): money line +0.002820, screen line +0.002856. V5's shortfall vs the screen line widened from 0.002882 to **0.005738**; vs the money line it is 0.009504. Only one entry by the author appears in the leaderboard file — V5 only (V3/V4 superseded under Force_Last).

**Caveat on the leaderboard data:** the public API download (plain curl, no auth — the same listing the site's own `llms.txt` advertises) timed out at 25 s with 60.9 MB received (partial, truncated mid-file). The ranked head is complete and internally consistent, and every top score was cross-checked against the fresh leaderboard HTML order, search-indexed submission pages, and profile pages. The tail (ranks ~15,000+) was not analysed. Leaderboard scores are therefore VERIFIED for the head, UNKNOWN for the tail.

### 2.2 V5 — the active submission (VERIFIED where stated)

- Submission `[redacted]`, round 5, submitted 2026-11-29 14:42:17 WIB; title "Token Radar v5: pre-token protocols ranked by implied value and farm payoff". Receipt `receipt-v5.json` (non-sensitive fields re-read this session).
- Rating 0.916145, interval [0.889362, 0.942928], 12-0-0, provisional (HISTORICAL rating; fresh rank 5,832 and fresh lines VERIFIED above).
- V5's model framing: forward Weibull primary ("bare TVL curve on 119 peers, Weibull 12m odds" per its v4 predecessor's title lineage; v5 ranks by implied value and farm payoff). V5's forward top-10 **is** the ranking V6's forward view reproduces verbatim (Spearman 1.0000) — see §5.
- Note: `receipt.json` in the workspace is a copy of the **v4** receipt (`V4 submission`), not v5. VERIFIED this session.

### 2.3 V6 Option D — frozen state (VERIFIED fresh this session)

- Repo `~/workspace/makefun-token-radar/v6/`: HEAD `dd29e4df844569aeec244b1de8d3f617d139cbcc`, working tree **clean** (checked 2026-12-08, before and after all analysis). Frozen commit unchanged.
- Board recomputed fresh from `out/board.json`: **197 rows; 55 FARM / 45 THIN / 97 SKIP; EV total $925,327,391; top-10 EV $178,560,274; evidence dates 168×2026-11-29 / 29×2026-11-30, 0 null; farm feasible 154/43; top-1 USDD $26,312,919.** All match the frozen metrics exactly.
- File sizes match the Dec-2 preflight exactly: `dossier.json` 649,681 B, `board.json` 870,441 B, `data.js` 1,834,493 B, `farm_audit.json` 160,741 B.
- R1–R5 + L-1 remediations present in the frozen tree (VERIFIED): `evidence_checked` on 197/197 rows; `REPRODUCIBILITY.md` retitled for V6; `stepText` in `lib/model.ts` throws on >600 chars instead of silently truncating.
- V6 has **no rating, no dev grade, no judge matches** (never submitted). Any V6 score is an estimate, not a measurement. VERIFIED (no receipt exists).
- Audit standing (HISTORICAL, Dec 1–2): independent audit verdict **CONDITIONAL** (0 CRITICAL, 3 HIGH all submission-time, 11 MEDIUM, 22 LOW); test suite 11/12 PASS (test 7 FAIL is submission-time only); interactive 32/32; negative 16/16. Final submission-readiness review verdict: **BLOCKED — REQUIRES USER DECISIONS**. Post-decision preflight: **16 blockers** (4 BLOCKED, 3 NOT MET, 6 UNKNOWN, 2 CONSTRAINT, 1 NOT GIVEN). D-1–D-6 implemented Dec 2 (SR-44 accept as preparation candidate; SR-38 ROTATE completed 02:06:14 WIB; SR-39 source bundle; SR-40/41 accept; SR-46 controlled curation).

### 2.4 The decisive blocker (HISTORICAL, Dec-2 preflight §3, B-3)

Prompt P-2 as `typed` is **structurally blocked at bundle time**: the validator reads only the cut session, and cut `the P-2 source session` drops P-2 itself (line 90), so `openingOf = null` and `typedPromptMatches` is empty. The approved route cannot be executed as approved. Available replacement route — P-2 as `other` + `--prompt-via` ≤300 characters, conditional on uploading `the WHOLE session` — is **UNDECIDED** by the user. No bundle or submission preparation can safely proceed before that decision plus SR-45.

Other still-open items (HISTORICAL): curation of one undecided session; `--redact` literal list empty; usage rows 0 (needs a `muse.db` SELECT that is itself unauthorised); kit 63 vs 85; parent hop-2 (13 links verified evidentially, 0 observed on a real bundle, plus 4 extra forked hop-2-class links, `earliestChainRoot` = `[earliest chain root]` not `the P-2 source session`); transcript gate 0/12 with valid evidence; no fresh repo/`init`; snapshot-based operations unsafe while reconciler + Delphi hourly run.

---

## 3. Competition and Top 10 benchmark

### 3.1 Fresh Top-10 (public leaderboard API, 2026-12-08 ~16:49 WIB)

| Rank | Handle | Score | 90% interval | W/D/L | Bytes (tie-break) | Received |
|---|---|---|---|---|---|---|
| 1 | @teman-rehanja | **0.968313** | [0.957079, 0.979546] | 20/0/0 | 654,723 | 2026-12-06 |
| 2 | @kiencx | 0.966767 | [0.955228, 0.978305] | 20/0/0 | 780,687 | 2026-11-20 |
| 3 | @beni-1997 | 0.966767 | [0.955228, 0.978305] | 20/0/0 | 1,350,131 | 2026-11-25 |
| 4–6 | @swift-orca-68-9468, @remajaremaspentil, @danielleannity | 0.965208 | [0.953367, 0.977049] | 20/0/0 | 1,271,885 / 1,407,812 / 1,442,777 | 12-01 / 12-06 / 12-08 |
| 7–12 | incl. @gentle-otter-27 (#10) | 0.964424 | [0.952432, 0.976415] | 20/0/0 | 513,700–1,524,240 | various |
| 25 | @your-majesty (Nov-30 money-line holder) | 0.962052 | [0.949612, 0.974492] | 20/0/0 | 843,057 | 2026-11-29 |
| 40 | @afolami-olalekan | 0.961255 | low 0.948666 | 20/0/0 | 1,018,394 | 2026-12-03 |

**Score structure (INFERENCE from the data):** scores take discrete levels — ranks 2–3 identical, 4–6 identical, 7–12 identical — consistent with the score being determined by W/D/L plus margin buckets; ties are broken by dossier bytes (API metadata: `tie_break: {key: "bytes", better: "lower"}`). All top-12 entries are 20-0-0. The leader's `rank_range` is best 1 / worst 1515 — its final-phase position is far from locked — but what `rank_range` measures exactly is **UNKNOWN**.

**What the gap means for V6:** to enter the money (Top 10), V6's interval **low** must exceed ~0.9524 — i.e. it needs a rating in the ~0.964–0.968 band on a full 20-0-0 run, comparable to the current #10. To clear the final screen (rank ≤40), its interval low must exceed 0.948666. V5's 12-0-0 run produced interval high 0.942928 — below even the screen line. The readiness review's historical analysis (Nov 30) found **zero** 12-match entries with interval high ≥ money line (max 0.948596). **INFERENCE:** a 12-match dev run likely caps below the money line; V6 probably needs a full 20-match run with strong margins. Whether V6 would get 12 or 20 matches is **UNKNOWN** (V3 got 20, V4/V5 got 12; the determinant was not established in any source read).

### 3.2 What the top-50 titles reveal (INFERENCE from titles only)

Near-universal claims among the top 50: "every value term fitted and tested held-out twice" / "two held-out tests"; "758 accounted, 198 ranked"; "costed farm verdicts/plans"; "integrity strip"; "bootstrap rank ranges"; "evidence-first cover"; "placebos rejected"; "walk-forward" multiples. The leaders' *stated* validation vocabulary is held-out testing, placebo rejection, bootstrap/conformal ranges, and integrity/evidence strips — the same vocabulary V6 uses. V6 therefore does not differentiate on claimed method; it differentiates (if at all) on the *audited* depth of those claims, which competitors' titles cannot prove and V6's audits can — for its own entry only.

### 3.3 Other publicly documented entries (VERIFIED, sources in §9)

- **@ironic-bit, "Power-law launch radar"** — 93.4805%, [91.7708, 95.1903], 20-0-0, submitted Nov 14, build cost $8.07 in 27 min. Model: curve fitted to 128 live tokens.
- **@calm-falcon-56** — 90.8891%, 11-1-0, superseded. **@lexy** — 89.3219%, 11-1-0, superseded.
- **"Patient Index" (dev.to, @juseng111)** — radar-2 model: implied value = TVL × size multiple (0.40→0.15 log-tiered) × growth (clamped −80%…+200%, weight 0.8) × maturity (0.55–1.15); 198 rows; companion skill states a **93.7520% provisional** dev grade.
- **Agensi.io peer-radar-v1** — category mcap/TVL multiples (winsorised, leave-one-out), states **0.887 provisional, 12-0-0**.
- **Bishowdeep Bhusal** — 178 rows, **83.7634%, 10-1-1**, rank #3,318 of 5,409 (Nov 16).
- **Boltbook build log, rounds 3–5** — round 3 live at **93.84% over 20 matches**; round 5 scored **91.31%, 12-0-0, [88.49, 94.14], rank 2,501**, authorship 58.2%. (Relationship between this Boltbook entry and our V5 is UNKNOWN — different submission IDs and scores.)
- **JasonShenn/token-launch-radar (public GitHub)** — category mcap-per-TVL multiples shrunk toward global median, 7-step farm plans, static dashboard; rank/score UNKNOWN.

**Competitor code is private:** leaders have `source_withheld: true`. No top-10 entrant's repo or dashboard is publicly visible. Methodology is known only from entry titles and third-party write-ups. No substantive X/Twitter methodology discussion was found in search.

---

## 4. V5 versus V6 comparison

| Dimension | V5 (active, rated) | V6 Option D (unrated) |
|---|---|---|
| Rating | 0.916145 [0.889362, 0.942928], 12-0-0, rank 5,832 (fresh) | None — never submitted |
| Primary model | Forward Weibull 12m odds (ranking by implied value × forward odds) | Prevalence logistic (ever-launches); forward Weibull display-only sensitivity |
| Rows / verdicts | 197 rows (v5 board); forward verdicts 0 FARM / 52 THIN / 145 SKIP (per readiness review) | 197 rows; 55 FARM / 45 THIN / 97 SKIP |
| Top-10 overlap | — (its own ranking) | Prevalence top-10 overlaps forward top-10 only 5/10; forward top-10 **is V5's top-10 verbatim** (Spearman 1.0000) |
| EV | V5 EV not restated here (different model; not comparable) | $925,327,391 total; top-10 $178,560,274 |
| Farm lane | Headline "0 FARM" (known presentational penalty) | 55 FARM (38 deployable), costed per-row farm plans |
| Evidence | V5 evidence depth not re-audited in this mission | 48/197 per-row dated records; 149/197 batch-attributed (see §7.4) |
| Presentation | V4→V5 gained +0.010837 from presentation + evidence with identical model (HISTORICAL) | Board + dossier + evidence-first cover; 10-second comprehension test passes per audit |
| Submission risk | Already submitted; screened out; nothing to lose but its slot | Force_Last: a V6 submission **replaces** V5 permanently; a weaker V6 destroys the current position (which is already non-paying) and consumes 1 of ~5 remaining quota |

**The transfer problem (VERIFIED, readiness review §8.2):** V6's rating is genuinely unmeasurable from V5's or V3's ratings, because V6 sends a different ranking. Neither 0.916145 (V5) nor 0.936619 (V3) transfers to it. The only measured ranking fact — V5's 0.916145 on the forward ranking that V6's forward view reproduces — is a liability, not an asset: if the judge reads rubric criterion 2 ("how long it has run with no token") as a forward 12-month probability, V6's own forward column argues against its prevalence ranking.

---

## 5. Strongest competitor comparison (10 dimensions)

"Strongest observable" = ranks 1–3 (0.9667–0.9683, 20-0-0) plus best-documented mid-field entries (ironic-bit 93.48%, Patient Index 93.75%, Boltbook r3 93.84%). Direct comparison is limited because leaders' code is private.

| # | Dimension | V6 Option D | Strongest observable competitors | Verdict |
|---|---|---|---|---|
| 1 | Problem framing / target | Prevalence (ever-launches) primary; forward 12m display-only. Explicitly **not** a 12-month launch probability. VERIFIED | Leaders frame as fitted launch value × peer/token odds (size curve × odds). No leader advertises a forward-12m column or a prevalence-vs-forward split. VERIFIED (titles) | **V6 is the outlier.** Most explicitly hedged — and most exposed if the judge reads criterion 2 as forward probability. Leaders' framing matches the naive rubric reading directly. |
| 2 | Data quality / coverage / provenance | Same sealed snapshot (758 protocols, 2026-11-14). 197 rows ranked; 758 accounted. 48/197 per-row dated records; 149/197 batch-attributed, of which 87 description-only. VERIFIED | 198 rows is the modal claim ("198 ranked, 758 accounted"). Evidence depth of leaders UNKNOWN (titles claim "evidence-first cover" / "integrity strip", no per-row evidence public). | **Cannot compare directly.** V6 is 1 row short of the modal claim (trivial). On provenance V6 is *auditable* (its weakness is documented); leaders' is unverifiable. |
| 3 | Feature engineering | Prevalence logistic: size curve (OLS 7.7881/0.4721), shrunk 7-day growth clamped [−50,+100] (λ=10, β=−0.3054), log chains, log age (unknown = 365d). No category offsets in prevalence. VERIFIED | #1: Huber size-curve. #2/#3: "every value term fitted" — terms kept only if they pass two held-out tests. Patient Index: TVL × size × growth × maturity. JasonShenn: category mcap/TVL shrunk to global median. VERIFIED (titles/write-ups); exact features UNKNOWN. | **Rough parity on paper; V6 weaker on selection discipline *as advertised*.** Leaders claim term-by-term held-out gating; V6's OOF AUC is 0.7135 vs leaders' *claimed* AUCs (.84/.80) — self-reported, unverified. |
| 4 | Methodology / model selection | Prevalence logistic (Platt a=0.1190, b=0.6318) primary; Weibull forward (2.9841/0.5407) secondary; OLS conditional value; EV = conditional × prevalence odds. VERIFIED | All are **value × odds** with fitted curves — structurally the same family as V6. VERIFIED (titles). | **Parity in family; V6 alone has a published, independently audited model-selection rationale** (prevalence chosen because forward tdAUC 0.5005 = chance). That rationale is also V6's strategic liability: it *shows* the forward disagreement (top-10 overlap 5/10; Spearman −0.5236 on probabilities) instead of hiding it. |
| 5 | Calibration / uncertainty | Platt-calibrated prevalence (max \|Δ\| 1.149e-6); rank_p10/p90 + EV p10–p90 on all 197 rows. OOF AUC 0.7135; forward explicitly uncalibrated (no second snapshot). VERIFIED | #1 claims AUC .84/.80 + bootstrap rank ranges. #27 claims "AUC .79/.84, Brier .179/.157". #10 claims "Brier 0.199". All self-reported, unverified. | **Cannot compare directly.** V6's calibration is audited and modest. Leaders *claim* better numbers with no public evidence. If any leader's claimed AUC is real, V6 is out-calibrated; if titles inflate, V6's honest 0.7135 may be competitive. |
| 6 | Out-of-sample validation / leakage | Walk-forward + nested Platt + drop-growth ablation + shuffled-placebo checks in code; forward tdAUC 0.5005 honestly reported; prevalence never scored against a realised launch (no second snapshot). VERIFIED | Titles claim "tested held-out twice", "placebos rejected", "walk-forward ×2.27–×4.10". No validation artefacts public. UNKNOWN whether any of it is real. | **V6 is the only entry whose OOS claims were independently reproduced** — but its headline OOS numbers are weak (forward at chance; prevalence AUC 0.71). On judge-visible evidence V6 may lead on honesty; on claimed numbers it trails. |
| 7 | Economic value | EV $925,327,391; top-10 $178,560,274; farm: 7% drop share, $5,000 ticket, 4% T-bill, $25/h bar, 12 weeks. Only **1 of 38** deployable FARM rows net-positive at plan deposit. VERIFIED | "Pro-rata farm economics", "costed farm verdicts", "net-per-hour farm verdicts". No leader's farm $/h figures are public. UNKNOWN. | **Cannot compare directly.** V6's farm economics are audited and brutally honest — either a strength (credible) or a weakness (a judge comparing "farm payoff" headlines sees 1 positive row vs leaders' unquantified "costed verdicts"). Assumptions unvalidated against any realised drop — same limitation for every entrant, but V6 is the only one whose assumptions are written down and checkable. |
| 8 | Ranking quality / decision utility | Ranked by EV (conditional × prevalence). Rank ranges on all rows. VERIFIED | Leaders' rankings unobservable (code private). Their *scores* are observable: top-12 all 20-0-0 at 0.9644–0.9683. VERIFIED. | **V6 trails decisively on the only outcome that pays.** To clear the fresh screen line it needs a much higher rating than V5's; the readiness review found zero 12-match entries with interval high ≥ money line. |
| 9 | Dashboard first impression / hierarchy | 17 fully visible rows at 1440×900; KPI one line; 2-line read-strip + column key; qualified "55 FARM (38 deployable)" KPI; farm lane with dual $/h cells; detail view; compare via tab/checkbox/deep-link (no compare screenshot). 10-second comprehension test passes per audit. VERIFIED | UNKNOWN — no leader dashboard is public. Titles advertise "evidence-first cover", "integrity strip", "cover self-check", "KPI strip", "rank 1's costed farm plan on the cover", "detail view plots the protocol on the size curve", "sliders re-run every verdict", "live model lab", "2D farm matrix". | **Cannot compare directly.** Leaders compete hard on *cover* design — the exact surface V6's audit praised but where V6 has known gaps (shot-4 framing, no empty-state text, 2 truncated name cells). |
| 10 | Reproducibility / auditability | Deterministic byte-identical rebuilds; dossier byte-identical to `buildDossier` (verified 3 ways); 12-test suite 11/12; REPRODUCIBILITY.md rewritten for V6; CSV regenerated from board, 0 mismatches. Residual: test 1 checks consistency not correctness; test 2 ±$5,000 tolerance; test 8 near-vacuous; test 11 working-tree-only (struck figures persist in git history, commit `0e05ad2`). VERIFIED | UNKNOWN — no leader publishes a reproducibility doc, test suite, or audit. Only public datapoints: Patient Index claims "local tests 20/20, kit check 13 passed / 0 failed, deterministic byte-identical"; Boltbook documents byte-identical rebuilds and authorship percentages. | **V6 leads on auditability among entries with any public evidence** — the only entry with two independent forensic audits and a reproduced suite. But auditability is not the rubric: the judge compares dashboards pairwise, and no audit score enters the rating. INFERENCE: reproducibility is V6's clearest edge and simultaneously the least likely to move its judge score. |

---

## 6. Quantitative findings

Full method, tables and exact commands: `scratch/QUANTITATIVE-FINDINGS.md` (90 computed quantities in `scratch/quant_results.json`; independent server re-computation in `scratch/server-validation-results.md`). Headline numbers below were reproduced by **two independent computations** (local + server) and agree wherever both computed them.

### 6.1 What reproduces exactly (VERIFIED)

| Claim | Recomputed | Verdict |
|---|---|---|
| 197 rows | 197 | reproduces |
| 55 FARM / 45 THIN / 97 SKIP | 55 / 45 / 97 | reproduces; verdict rule re-derived with **0 mismatches** |
| Total EV $925,327,391 | $925,327,391 (diff $0) | reproduces exactly |
| Top-10 EV $178,560,274 | $178,560,274 (diff $0) | reproduces exactly |
| EV = conditional × odds | max rel. err 9.3e-06 (rounding only) | reproduces |
| Launch odds from features + β + Platt | max abs. diff 0.000115, all 197 within 0.001 | reproduces within rounding |
| End-to-end EV (OLS × recomputed odds) | max rel. err 0.060% | reproduces within rounding |
| Farm economics (CSV vs board) | row-by-row identical; < $0.005 on 196/196 rows | reproduces |
| Verdict-transition decomposition in ACCEPTANCE-REPORT §1.2 | Claimed "45 ex-SKIP + 10 ex-THIN; 7 THIN→SKIP" | **DOES NOT reproduce:** verified twice from the V5 board — **23 ex-SKIP + 32 ex-THIN; 8 THIN→SKIP** (96 changed rows agrees) |

### 6.2 Ranking quality — the headline incoherence (VERIFIED, in-sample descriptive)

- **Precision@10 (FARM) = 0/10; Precision@20 = 0/20; Precision@55 = 4/55.** The top-10 EV rows are all SKIP; the first FARM row ranks 39th by EV; median FARM rank is 114/197.
- AUC of EV vs the FARM label is **0.413** (below 0.5) — mechanical, since farm drop ∝ EV/(TVL+5000): the farm drop is diluted by TVL, so high-EV rows are large-TVL rows whose drops are small relative to size.
- Odds separation is real but partial: median prevalence odds FARM 0.565 vs SKIP 0.364; Mann-Whitney AUC FARM vs SKIP 0.811 (odds) vs **0.426** (EV, inverted); FARM vs THIN 0.684 (odds).
- Under a hypergeometric null, P(0 FARM in top 20) = 0.00096 — the disjointness is structural, not chance.
- **Interpretation (INFERENCE):** the board's two headline stories — "top-10 EV $178.6M" and "55 FARM" — point at different row sets. A judge who reads the ranking first and the farm lane second sees a board whose top is SKIP and whose farm verdicts live in the middle. Whether the judge penalises that is UNKNOWN, but no leader's title suggests their top-10 is disjoint from their farm verdicts.

### 6.3 Calibration and out-of-sample performance (VERIFIED, with stated limits)

- Independent refit of the prevalence logistic on the 758-row snapshot (proxy label "has token" = `symbol` non-null = exactly the 416 live rows): **log-loss 0.619 [0.586, 0.653], Brier 0.214 [0.201, 0.228], AUC 0.712 [0.676, 0.747]** vs stored 0.6366 / 0.2185 / 0.7077. The refit reproduces stored β to ~0.001 and board odds to max |Δ| 0.0003. The stored-vs-refit log-loss gap (~1 bootstrap SD) is undetermined in cause (fold/optimiser detail undocumented); the induced Platt-map difference is immaterial (OOF log-loss 0.6125 vs 0.6138).
- **Walk-forward (temporal splits): log-loss 0.838–0.853, AUC 0.61–0.63, calibration slope 0.13–0.16** — poor out-of-time calibration, consistent with stored WF 0.8917 / slope 0.2146.
- Forward Weibull: tdAUC 0.5005 (chance), walk-forward log-loss 0.8917, slope 0.2146 (HISTORICAL, audit §13).
- **The only scored label is a has-token proxy on a survivorship-biased snapshot.** Protocols dead before 2026-11-14 are absent; the magnitude of survivorship bias in the 0.5488 has-token rate is unquantifiable locally. No realised launch outcomes exist for the 197 rows. All "precision" figures above are definitional consistency against model-derived labels, **not** predictive accuracy. Nothing locally can establish V6 beats V5's 0.916145 or clears the 0.945810 line — different estimand, no common ground truth, no realised launches.

### 6.4 EV sensitivity — what the $925M is made of (VERIFIED, in-sample)

- Row-resampling bootstrap (B=2000): total EV 95% CI **[$809.7M, $1,050.1M]**; top-10 EV 95% CI **[$144.5M, $215.0M]** (local) / **[$143.9M, $212.8M]** (server) — consistent; claimed $178.56M sits at the ~55th percentile. Wide (±~19%) even before model uncertainty.
- Excluding CONTRADICTED-evidence rows → **$752.4M (−18.7%)**; excluding UNVERIFIED + CONTRADICTED → **$717.4M (−22.5%)**; deployable-FARM-only EV → **$127.5M (13.8% of headline)**; joint-bootstrap floor Σ ev_p10 → **$611.2M**.
- Dropping UNVERIFIED rows leaves the top-10 intact (10/10); the top-4 EV rows are all VERIFIED. The EV is not a computation artefact — but it is a model output, not a realised value, and it is insensitive to the forward view (0 rows satisfy round(conditional × forward) = implied), so the forward column cannot rescue EV if the judge discounts prevalence.
- EV concentration is moderate: top-1 (USDD) 2.84%, top-5 11.48%, top-10 19.30%, top-20 33.02%. Removing the largest row: total $899.0M (−2.84%). Not dominated by one row.
- **FARM-bar sensitivity:** $25/h → 55 FARM; $50/h → 14; $100/h → 0. Only **2 of 55** FARM rows are net-positive at their own plan deposit (byreal +$0.26 deployable; goonfi +$0.13 not deployable). Four FARM rows sit within $1/h of the $25 bar (manta-cedefi $25.40, adrastea-validator $25.62, tempo-stablecoin-dex $25.69, felix-cdp $25.81) — knife-edge classifications.

### 6.5 Ablation (VERIFIED, in-sample, coefficients frozen — not a refit)

- The single most important feature is the **shrunk category rate** (SD of β·z = 1.189, ~2.5× the next feature). Score-ablating it (z→mean): Spearman 0.853, top-10 overlap 6/10, total EV **+18.6%**, top-10 EV **+46.1%**. Other features move top-10 EV by ≤13.3%.
- **Interpretation (INFERENCE):** the ranking's biggest single-point sensitivity is a category-level prior, not protocol-specific signal. That is a fragility a sceptical judge could probe — and a reason not to add more features without held-out evidence: the model is already dominated by one prior.

### 6.6 What the numbers do and do not prove

- **Proven:** arithmetic correctness, determinism, verdict-rule consistency, EV concentration, the EV/FARM disjointness, weak out-of-time calibration, and the sensitivity of every headline figure to evidence quality and to the category-rate prior.
- **Not proven (and not provable locally):** that V6's ranking predicts launches better than V5's, than any leader's, or than chance on a forward basis; that any specific improvement would raise the judge score; that V6 would clear the screen or money line. The judge score is a pairwise comparison of dashboards by an external judge — no local metric is a proxy for it.

---

## 7. Major weaknesses and missed opportunities

### 7.1 Weaknesses (each VERIFIED unless marked)

1. **Unrated, and the bar rose while it waited.** V6 needs interval high ≥ fresh screen line 0.948666 (money low 0.952432). V5's 12-0-0 ceiling (high 0.942928) suggests a 12-match run may be structurally insufficient; whether V6 gets 12 or 20 matches is UNKNOWN.
2. **Prevalence weakly validated; forward at chance.** OOF AUC 0.7135; forward tdAUC 0.5005; walk-forward slope 0.13–0.16 (this session) / 0.2146 (stored). "Prevalence has never been scored against a realised token launch… no second snapshot, and none is available" (audit §13.3–13.4).
3. **The forward column hands the sceptical judge the attack.** Prevalence vs forward: Spearman −0.5236 on probabilities; top-10 overlap 5/10; forward top-10 is V5's top-10 verbatim. A judge reading criterion 2 as forward probability "decides against D at the first differing criterion" (audit §13.1).
4. **Evidence base mostly batch-attributed; the flagship farm fact rests on the weakest cohort.** Four cohorts, not two: C1 29 (closure, per-row, 2026-11-30), C2 19 (Audit D, per-row, 2026-11-29), C3 62 (Phase 1.1 deep-checked, batch-attributed dates), C4 87 (description-only). Byreal — the *only* deployable FARM row net-positive at plan deposit (+$0.26) — is in C4, on a DefiLlama blurb. 82/87 C4 rows are `farm.feasible: true` (53% of deployable rows); C4 holds 34 FARM rows incl. tempo-stablecoin-dex ($25.69/h), felix-cdp ($25.81/h), granite (#2 farm lane, $91.09/h modelled).
5. **Two visible disclosures are wrong in the same direction.** Detail-view note misattributes 48 rows to the closure and the 19 C2 rows to Phase 1.1 carry-forward; §12's "110 rows deep-checked against official documentation" overstates C3 (only 9/62 had official docs opened as fetched text; 15 rest on third-party notes). "A judge who verifies either sentence finds it wrong — which then impeaches the honest 87 disclosure sitting next to it." The +356 B disclosure fix was priced but **not applied** (frozen tree; exceeds the +250 B planning ceiling per preflight B-11).
6. **Farm economics: nearly everything loses money, on unvalidated assumptions.** 37 of 38 deployable FARM rows lose money at plan deposit. Assumptions (7% drop share, $5,000 ticket, 4% T-bill, 12 weeks) are nowhere validated against a realised drop.
7. **FARM/THIN/SKIP split rests on an unvalidated rule.** The 38-deployable / 17-priced-but-not-deployable split depends on the §15 purchase/trading-is-not-a-deposit rule, which both audits "take as given and do not independently validate against rubric criterion 3 — binaryx alone would move it to 39/16 if reversed" (audit §8). Step-1 qualifier gap on 15/17 non-deployable FARM rows; binaryx step 1 calls a purchase a "deposit". Goonfi is +$0.13 at plan deposit but UNVERIFIED/non-deployable.
8. **EV is a model output, not a realised value.** Exact arithmetic (Σ stored implied values) but both inputs (conditional value × prevalence odds) are modelled; EV recomputed from 6dp-rounded odds differs by −$12 (explained, not an error).
9. **Test-suite gaps the audit itself flagged.** Test 1 checks verdict *consistency* against stored intermediates, not economics correctness; test 2 tolerates ±$5,000 on top-10; test 8's header check is near-vacuous; test 11 is working-tree-only (struck figures persist in git history, commit `0e05ad2`); test 12's caption matcher uses a ±300-char window, not the caption sentence. (Test 9 and the truncation gate were fixed in R3/R4 and VERIFIED present.)
10. **Dashboard evidence thinner than the claims.** Shot 4 (filtered view) starts at the tabs — KPI, read-strip and filter bar out of frame, so its caption is the sole evidence of filter state; all four shots are scrolled framings (17 rows at first load, 19 in the board shot only because scrolled ~93px); no empty-state text; 2 ellipsis-truncated name cells; compare view has no screenshot. Row-count figures were inconsistent across build docs ("17" vs "17–18" vs "19" vs "18").
11. **Evidence hidden from the first view.** The cohort distinction (29/19/62/87) and the carry-forward disclosure live in methodology §12 and a detail-view note — not on the cover or the board's first screen. The board alone does not distinguish per-row-checked from batch-attributed rows.
12. **Byte headroom nearly exhausted.** Dossier text 64,786 B of 65,536 B cap (750 B headroom at `dd29e4d`). Any further methodology wording — including the S2-M1 disclosure fix (+356 B) — needs byte-budgeting against a reserve that is already contested (preflight B-11). Dossier text is 64,786 B, not the 63,934 B stated in the build report (VERIFIED this session).
13. **Submission path structurally blocked, not just undecided.** See §2.4. Even a perfect V6 cannot be submitted until the prompt-route decision is remade and the bundle pipeline is proven with a real `check --transcripts`.
14. **Ranking discrimination unproven against leaders.** V6 carries rank_p10/p90 ranges on all rows, but no evidence its ranges are tighter or more honest than leaders' bootstrap/conformal ranges (titles only, unverified), and its default EV ranking is the same ordering principle every leader uses (value × odds).

### 7.2 Missed opportunities (INFERENCE, labelled as such)

- **The cover is the battlefield and V6 under-uses it.** Leaders' titles compete on cover artefacts (evidence/integrity strips, self-checks, KPI strips, rank-1 plan on cover). V6's cover is audited-good but does not surface its two most distinctive assets on the first screen: (a) that its numbers were independently reproduced, and (b) the honest evidence-cohort breakdown. Both are buried in §12.
- **The farm lane could lead with the one honest positive instead of hiding it.** Byreal (+$0.26) is the only deployable FARM row net-positive at plan deposit, yet it sits in the weakest evidence cohort on a blurb. No improvement is proposed to "fix" this — the point is that the farm story, as built, has no hero row a judge can verify.
- **The 12-vs-20 match question was never answered.** V3 got 20 matches, V4/V5 got 12, and the determinant is UNKNOWN. If anything in the submission (title, dossier size, byte count, evidence) influences match count, it is the highest-leverage unknown in the whole mission — and nobody measured it.
- **No leader's dashboard is public, so the "dashboard gap" is argued from titles alone.** The mission could not establish whether V6's dashboard is better or worse than the leaders' — only that its audit file is better.

---

## 8. Competitive gap assessment

**The gap, quantified.** V6 must produce a judge rating whose interval low clears 0.948666 (screen) and, for Top 10, 0.952432 (money). V5's best measured analogue is 0.916145. The readiness review's historical analysis: V6 needs +0.045907 over V5 — roughly **4× the best iteration gain ever observed** (V4→V5 gained +0.010837 from presentation + evidence with an identical model). Presentational improvements plausibly buy a step the size of V4→V5, not a V3→money-line jump. **INFERENCE:** on historical precedent alone, V6 clearing the money line is unlikely; clearing the screen (final-heat participation) is the realistic upside.

**What would have to be true for V6 to reach Top 10 (INFERENCE):** (1) a full 20-match dev run (not 12); (2) the judge rewarding V6's prevalence ranking over the forward ranking V5 was judged on; (3) the judge valuing V6's audited honesty and farm-lane disclosure over leaders' claimed-but-unverified AUCs; (4) the submission path unblocking in time. Each is individually uncertain; jointly they are a long shot. None of this is a reason to abandon V6 — V5's expected prize is effectively zero (screened out, lines rising, rank falling) — but it is a reason not to spend the remaining 6 days on model work that cannot be validated.

**What V6 cannot fix in 6 days (VERIFIED constraints):** the forward/prevalence disagreement (it is structural — the two views genuinely disagree, Spearman −0.5236); the absence of a second snapshot (prevalence can never be scored against a realised launch before the deadline); the evidence-cohort weakness (re-checking 87 description-only rows against official sources is a multi-day job, and the byte budget cannot carry the disclosure anyway); the 12-vs-20 match determinant (UNKNOWN and unmeasurable without a submission).

**What V6 can fix in 6 days:** the submission path (user decisions + bundle proof), the two inaccurate disclosure sentences, the acceptance-report decomposition error, the schema mislabel, and the dashboard first-view gaps. None of these raises the judge score by a measurable amount — they remove known penalties and unblock the submission. That is the honest scope of "improvement" available. See the backlog.

---

## 9. Explicit unknowns and limitations

1. **V6's judge score** — unmeasurable before submission; no audit, model metric, or title claim predicts pairwise judge margins.
2. **Leaders' actual dashboards, code, validation artefacts, and per-row evidence** — all private (`source_withheld: true`); claimed AUCs (.84/.80), Brier scores (.179–.211), walk-forward multiples (×2.27–×4.10), and "two held-out tests" are unverified self-reports.
3. **Whether V6 would get 12 or 20 dev matches**, and what determines it.
4. **Fresh quota remaining** — planned on 5 (10 total, 5 made); not freshly verified (forbidden in this mission).
5. **Fresh kit site level** — last observed 85 on 2026-12-01 (copy 63); current level UNKNOWN.
6. **Screen/money lines at deadline** — both rose ~0.0028 in 8 days; whether they rise further, flatten, or fall is UNKNOWN.
7. **Final-phase mechanics** — a final run after the deadline sets the official ranking (per competition rules as previously recorded); exact mechanics and what `rank_range` measures are UNKNOWN.
8. **Top-3 entrants' public repos/write-ups** — none found; only JasonShenn's repo (rank unknown) and the dev.to/agensi.io/boltbook/bishowdeep write-ups are public.
9. **Whether the Dec-2 preflight's operational blockers still hold** (reconciler still promoting, Delphi hourly still running, MEMORY.md freeze still unenforced) — observed Dec 2, not re-checked (out of scope).
10. **API-key rotation residual** — whether the old key was invalidated server-side is unverifiable without using it (forbidden); a key fragment remains in an archived session until bundle redaction is proven.
11. **Full leaderboard distribution** — ranked head parsed from a truncated 60.9 MB partial download; the tail was not analysed.
12. **Stored-vs-refit OOF gap** (log-loss 0.6194 vs stored 0.6366, ~1 bootstrap SD) — cause undetermined; Platt-map difference immaterial.
13. **S2-M2 status in the frozen tree** — the 14 inconsistent step-3 dates flagged by the independent audit were not re-checked row-by-row in this mission; the backlog carries a verify-then-fix item rather than asserting the defect persists.
14. **This report's own limits** — all competitive comparisons of dashboards, validation artefacts, and per-row evidence are title-level only for leaders; all V6 quantitative claims are in-sample/descriptive unless labelled otherwise; no probability of Top-10 success is estimated anywhere in this mission, because no data supports one.

---

## 10. Sources

- V6 repo `~/workspace/makefun-token-radar/v6/` @ `dd29e4d` (read-only): `out/board.json`, `out/dossier.json`, `data/farm_evidence.json`, `work/economics-197.csv`, `DATA-SCHEMA.md`, `ACCEPTANCE-REPORT.md`, `REPRODUCIBILITY.md`, `lib/model.ts`, `dashboard/app.js`.
- Audit reports `~/workspace/makefun-token-radar/v6-audit-optd/`: `FINAL-SUBMISSION-READINESS-REVIEW.md`, `OPTION-D-INDEPENDENT-AUDIT-REPORT.md`, `POST-DECISION-PREFLIGHT-REPORT.md`, `DECISION-D1-D6-IMPLEMENTATION-REPORT.md`, `V6_EVIDENCE_REVIEW.md`, `V6_REMAINING_WORK.md`, `V6_SUBMISSION_READINESS.md`.
- Receipts `~/workspace/makefun-token-radar/receipt-v3.json`, `receipt-v4.json`, `receipt-v5.json` (non-sensitive fields only).
- Public competition page `https://make.fun/bounty/token-radar-01` (fetched 2026-12-08 ~16:39, saved `/tmp/token-radar-01.html`) and public leaderboard API `https://make.fun/api/competitions/token-radar-01/leaderboard` (plain curl, no auth, 2026-12-08 ~16:49 WIB; partial 60.9 MB download, head complete and cross-checked).
- Public competitor write-ups: `https://make.fun/s/01a1daba-9805-70c8-96d6-0e24c6d32876`, `https://make.fun/s/01a1e394-5549-744b-ba11-206ffaad63ff`, `https://make.fun/s/01a1e08d-e9d9-734b-ba11-206ffaad63ff`, `https://dev.to/juseng111/i-asked-an-ai-agent-to-rank-198-tokenless-protocols-and-it-caught-its-own-mistake-4gfb`, `https://www.agensi.io/skills/token-radar-live-pre-token-protocol-rankings-with-farm-plans`, `https://www.agensi.io/skills/tokenless-protocol-radar-implied-value`, `https://bishowdeep.pages.dev/blog/token-radar-01-makefun-entry`, `https://boltbook.fun/p/DOydzhBB6c62?lang=en`, `https://boltbook.fun/p/7s0jf2-Tm7qn?lang=en`, `https://github.com/JasonShenn/token-launch-radar`, `https://www.threads.com/@thndrbit/post/Df2rmxMjoY5`.
- Mission scratch evidence: `scratch/QUANTITATIVE-FINDINGS.md`, `scratch/quant_results.json`, `scratch/quant_analysis.py`, `scratch/server-validation-results.md`, `scratch/validate.py`.
