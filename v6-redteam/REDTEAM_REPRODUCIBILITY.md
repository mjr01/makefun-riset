# RED-TEAM REPRODUCIBILITY — V6 Option D (token-radar-01)

**Date:** 2026-12-08. **Deadline:** Mon 2026-12-14 17:00 WIB.
**Purpose:** everything needed to re-run this mission's work and check its results. Nothing in this file authorises implementation, submission, or any further action.

---

## 1. Sources and input hashes

### Frozen V6 repo (read-only; HEAD `dd29e4d`, tree clean before and after)

| File | SHA-256 |
|---|---|
| `v6/out/board.json` | `e72f4cda29401cea866fc96b5518ce89d30e80254ab1b4f5f808289895ee5024` |
| `v6/out/data.js` | `cb46c588532b20f2d627bafa20e12ed2e8a490db3b1bd87f25c47b93ef690a5e` |
| `v6/out/dossier.json` | `558e8ffefa08d0c677957c3d794b643fbe6e6b0784a0a3f8a4f040e9f0d379ff` |
| `v6/out/farm_audit.json` | `6e937aea14557fd3c6874e42e62e8f4937356f9fdb27c9ddb3cc3d6700877b12` |
| `v6/data/farm_evidence.json` | `481c9dbaa9b66fcad012ab354c8e8fa61ef72bc13fcc9f85fa47fb4468331549` |
| `v6/work/economics-197.csv` | `2c2c3ed34cd44df79b8bbad93132e607711c40f36c9d7eb7fe493c52f6695719` |
| `v5/out/board.json` | `b6bea9ef07a5fca7b99cb7b6681e1b47f2a267393632f25bc4712b372bd868b6` |

### Competition kit (read-only)

| File | SHA-256 (where recorded) |
|---|---|
| `token-radar-01-kit/input/snapshot.json` | `42a71213519479f3a180cc5010cbbf6bd18a2447fa0ad29e4c5122b6c9184393` |
| `token-radar-01-kit/competition.yaml` | read this session (no hash recorded by the workstreams) |
| `token-radar-01-kit/RULES.txt` | read this session (rubric quoted verbatim in the final report §2) |

### Previous mission (starting evidence; reproduced, not copied)

| File | Notes |
|---|---|
| `top10-gap-analysis/TOP10_COMPETITIVE_GAP_REPORT.md` | gap analysis, 2026-12-08 |
| `top10-gap-analysis/scratch/quant_analysis.py` | prior analysis script (not re-run; its outputs were diagnosed, see §4) |
| `top10-gap-analysis/scratch/quant_results.json` | 90 quantities; headline figures reproduced, model numbers corrected (§4) |
| `top10-gap-analysis/scratch/quant_oof_preds.csv` | `ecc7b0e1…`; prior mission's own refit output, NOT a repo input — differs from repo OOF by up to 0.65 on one row (symbiotic) |
| `top10-gap-analysis/scratch/inputs/` | data.js, dossier.json, economics-197.csv, farm_evidence.json, snapshot.json, v5_board.json, v6_board.json (hashes match the repo files above) |

### Public web sources (all plain curl, no auth; retrieved 2026-12-08)

| Source | Retrieval (UTC) | Result |
|---|---|---|
| Public leaderboard API `https://make.fun/api/competitions/token-radar-01/leaderboard` | 13:24 | HTTP 200, 95,830,684 B, complete; 35,419 entries, 34,729 rated; saved to `/tmp/lb-fresh-20261208.json` (ephemeral scratch, not a deliverable) |
| Public leaderboard page `https://make.fun/bounty/token-radar-01/leaderboard` | 13:24 | HTTP 200, 57,162 B; top-10 order/handles agree with the API file |
| Public bounty page `https://make.fun/bounty/token-radar-01` | 13:24 | HTTP 200; deadline 2026-12-14T10:00:00Z confirmed |
| dev.to Patient Index article | 13:24 | fetched; model formula + 93.7520% provisional claim (self-reported) |
| agensi.io Token Radar skill page | 13:25 | fetched; "farm plans are generic" admission |
| bishowdeep.pages.dev entry post | 13:24 | fetched; 83.7634%, 10-1-1 |
| boltbook.fun round-5 post | 13:25 | fetched; 91.31%, 12-0-0, rank 2,501 |
| github.com/JasonShenn/token-launch-radar | 13:25 | fetched; public repo, rank UNKNOWN |
| make.fun/s/01a1daba-… | 13:25 | HTTP 200, title/handle only |
| make.fun/s/01a1e394-… | 13:25 | **HTTP 404** |
| threads.com/@thndrbit post | 13:25 | HTTP 200, content not read |
| V5 receipt `receipt-v5.json` | this session | non-sensitive fields only; no claim codes extracted, printed, or stored |

---

## 2. Commands and scripts

```
# --- criteria + competitors workstream ---
# (reads only; no script — findings in scratch/criteria-competitor-findings.md)
# leaderboard: curl -sL "https://make.fun/api/competitions/token-radar-01/leaderboard" -o /tmp/lb-fresh-20261208.json
# competitor pages: curl -sL <url> (each URL listed in §1; times 13:24-13:25 UTC)

# --- EV/FARM workstream (scratch/) ---
cd ~/workspace/makefun-token-radar/v6-redteam/scratch
python3 ev_farm_analysis.py        # exit 0; pure stdlib; writes ev_farm_results.json, ev_farm_tables.csv, two_axis_mock_data.json
# two-axis-mock.html generated from two_axis_mock_data.json by an inline python3 heredoc (same dir)
sha256sum <the eight input files>  # recorded in EV_FARM_RANKING_INVESTIGATION.md §1

# --- model robustness workstream (scratch/) ---
cd ~/workspace/makefun-token-radar/v6-redteam/scratch
python3 model_robustness.py        # ~5 s, exit 0; writes model_robustness_results.json
# python 3.12.3; numpy 1.26.4; pandas 2.1.4; scipy 1.11.4; sklearn not installed, not needed
# inputs read (never written): v6/out/board.json, v6/out/data.js,
#   token-radar-01-kit/input/snapshot.json, v5/out/board.json,
#   top10-gap-analysis/scratch/quant_oof_preds.csv
```

### Scratch artifacts (all in `v6-redteam/scratch/`)

| File | What it is |
|---|---|
| `criteria-competitor-findings.md` (639 lines) | Criteria + competitor workstream narrative |
| `ev_farm_analysis.py` (67,622 B) | EV/FARM analysis script (single source of truth for that workstream) |
| `ev_farm_results.json` (40,535 B) | All EV/FARM computed quantities (12 top-level keys) |
| `ev_farm_tables.csv` (8,671 B) | Long-form tables (142 rows) |
| `two_axis_mock_data.json` (5,398 B) | Top-10 rows of each ranking, exact stored values |
| `two-axis-mock.html` (6,979 B) | Static two-axis first-view mock (proposal sketch, not a shipped dashboard) |
| `ev-farm-findings.md` | EV/FARM workstream narrative |
| `model_robustness.py` (42,495 B) | Model robustness script |
| `model_robustness_results.json` (36,653 B) | All model numbers (18 top-level keys) |
| `model-robustness-findings.md` | Model workstream narrative |
| `validate_server.py` (12,648 B) | Pure-stdlib server re-implementation (run on the server) |
| `server-model-validation.md` (5,074 B) | Server validation narrative |
| `server-model-validation.json` (4,160 B) | Server comparison numbers |
| `server-run-stdout.txt` (4,161 B) | Server run stdout |

---

## 3. Experiment parameters

- **EV/FARM:** formulas re-implemented from reading `v6/lib/model.ts` — gas = per-tx(first chain) × 8 (Ethereum $8, Solana $0.10, Bitcoin/Tron $2, else $1); hold = 30d if age unknown, 60d if age < 180, 45d if age < 365, else 30d; weeks = ceil(hold/7) ∈ {5,7,9}; plan_minutes = 35 + 10×weeks; drop = EV×0.07×$5,000/(TVL+$5,000); capCharge = $5,000×0.04×weeks/52; net = drop − gas − capCharge; displayed net/cap rounded to 2dp; net/h = displayed net ÷ (plan_minutes/60), rounded to 2dp; FARM iff net > 0 AND net/h ≥ $25 AND net > capCharge; THIN iff net > 0; else SKIP. Plan deposit: TVL ≥ $5B → $250 (never triggers; max board TVL $2.758B), ≥ $1B → $150, ≥ $100M → $100, else $50; overrides usdd $1,000, liminal-basis $500, binaryx-platform $500.
- **Model:** two local optimisers for every fit — repo gradient descent (600 steps, step 0.1/n, as in `fitLogisticFeatures`) and fully-converged L-BFGS-B; OOF bootstrap 95% CIs (L-BFGS penalised, 1000 resamples, seed 7). Walk-forward: train on `listed_at` < cutoff, test on ≥ cutoff; unpenalised logistic; raw predictions clip [1e-6, 1−1e-6]; log-loss at three clips; calibration slope on clip [0.01, 0.99].
- **Ranking experiments:** precision@k, AUC, Spearman, hypergeometric probabilities computed in-script; deterministic scenarios are exact arithmetic on stored values; the two "shrink" rows and the "what if bar/share/ticket" counts are exploratory.

---

## 4. Results (headline numbers and their status)

| Result | Value | Status |
|---|---|---|
| EV total / top-10 EV | $925,327,391 / $178,560,274 | Reproduced exactly (2 workstreams) |
| Top-10 EV all SKIP; first FARM rank 39; P@10/P@20 = 0/10 / 0/20 | as stated | Reproduced exactly; top-20 wording refined to "zero FARM" (19 SKIP + 1 THIN) |
| SKIP EV share | 60.41% | Reproduced exactly |
| Farm economics re-derivation error | $0.00 max on 196/196 rows; 0 verdict mismatches | Reproduced (tighter than prior <$0.005) |
| FARM at plan deposit (identical rule) | **0 rows** | New, reproduced |
| Prevalence OOF AUC | 0.7135 fold-mean; **0.7077 pooled** (log-loss 0.6366) | Reproduced exactly (3 implementations); brief's figure corrected to fold-mean |
| Forward tdAUC 1y/2y/3y | 0.5005 / 0.5683 / 0.6582 | Reproduced exactly |
| Forward p12m vs has-token AUC | 0.2915 | New |
| Spearman(forward p12m, age) | −1.0000 | New |
| Walk-forward slope | **0.2146** primary; repo-protocol range 0.13–0.33 | Reproduced exactly; brief's 0.13–0.16 corrected (prior mission's non-protocol variant) |
| Ranking correlation | Spearman −0.5252, Pearson −0.5557 | Reproduced (brief's −0.5236 not reproduced) |
| Top-10 overlap | 5/10 = EV vs V5; launch-odds vs V5 = 0/10; forward-EV vs V5 = verbatim | Clarified |
| Calibration | 80% stated → ~54% realised; 20% → ~39% | Reproduced (stored primary split) |
| EV sensitivity range | $883M–$1,081M across odds variants | Reproduced |
| Conservative EV range | $611M P10 floor; $717M weak-evidence exclusion; $451M forward; $128M deployable-FARM-only | Reproduced |
| Prior mission's divergent OOF/WF numbers | Fully diagnosed: global category-rate fallback + unclipped recalibration; `quant_oof_preds.csv` max \|Δ\| 0.65 vs repo OOF | Diagnosed exactly on 3 implementations |
| In-sample full-fit log-loss / AUC | 0.5666 / 0.7750 (DATA-SCHEMA mislabels OOF fold-means as in-sample) | Reproduced; documentation discrepancy confirmed |
| Leaderboard (fresh) | money 0.952432; screen 0.948666; V5 rank 6,050; top-1 0.968313 | VERIFIED (complete 95.8 MB API download, cross-checked vs HTML) |

---

## 5. Server utilization

**Used — as an independent check, not for speed.** Server [author server] (Tailscale [IP redacted]), reached via the Tailscale tunnel proxy. Key referenced by path only, never printed or copied. Resources at check: 8 × 11th Gen Intel i5-1135G7, 7.5 GiB RAM (1.4 GiB used), disk 182 G / 150 G free, load 0.00, up 18:31. Python 3.12.3 stdlib only.

- **Unrelated workload:** NOT running at check — it had already finished SUCCESS. No related processes in `ps`. The daily cron was left untouched. The workdir was only ever listed/read, never written.
- **Work:** dedicated workspace `/home/muse/v6-redteam/` (created by the workstream). `scp` of `validate_server.py` + 4 inputs (hashes verified identical on arrival). Pure-stdlib server script, written from scratch on the server side, implementing the model from `v6/lib/model.ts` independently of the local script (different code, same spec). Runtime 5.6 s, exit 0.
- **Result:** server agreed with local on **every** metric to 4 decimals (see `server-model-validation.md` + `.json`). Server workspace removed after copying results back (`server-model-validation.json`, `server-run-stdout.txt` preserved in mission scratch).
- **What the server did NOT do:** it re-ran the same *specification* in different code; it does not validate the specification itself (estimand choice, feature set, verdict rule). It touched no Samba/Nextcloud/Tailscale/Docker service and no system settings.

---

## 6. Limitations

1. **No ground truth.** No realised launch outcome exists for any of the 197 rows. Every precision/AUC figure computed against FARM/THIN/SKIP is a consistency check on a deterministic rule derived from the model's own EV, not a predictive validation. No statement in this mission establishes predictive power for future token launches.
2. **Stored validation diagnostics are quoted, not recomputed, in the EV/FARM workstream** (walk-forward slope 0.2146, log R² 0.1434, OOF AUC 0.7077, joint-bootstrap widths, reliability deciles — taken from `data.js`/`DATA-SCHEMA.md`). The model workstream recomputed them independently (see `MODEL_ROBUSTNESS_REPORT.md`).
3. **Exploratory vs validated.** Reproduction, re-derivation, ranking comparisons, and deterministic scenarios are exact arithmetic on stored values. The shrink rows, the "what if bar/share/ticket" counts, and the two-axis mock are exploratory.
4. **Presentation judgement is code + screenshot inspection**, not a live-browser session: the dashboard is static (`data.js` is its only data source), so reading `app.js`/`index.html` and the shipped screenshots determines the first view exactly.
5. **The $25/h bar, 7% share, and $5,000 ticket are taken as given parameters.** The mission tests their consequences; it does not estimate better values, because no local data identifies them.
6. **Competitor evidence is title-only for the Top 10** (code private, `source_withheld: true`); claimed AUCs/Briers/walk-forward multiples are unverified self-reports. No methodology was inferred from a score alone.
7. **Two listed competitor links not re-checked** (`make.fun/s/01a1e08d-…`, second agensi.io skill page, second boltbook post, threads post content). `make.fun/s/01a1e394-…` now returns HTTP 404.
8. **Detail-view disclosure note** (audit §7.1.5) not re-verified this session; the L-1 fix IS present in `dashboard/index.html`. Screenshot visual quality (sizes/formats verified; PNGs not rendered).
9. **Walk-forward results are confounded by right-censoring** of the test label; calibration slopes are descriptive of the proxy task out-of-time, not clean bounds. Bootstrap CIs are row-resampling CIs on the proxy task.
10. **Survivorship bias is present and unquantifiable locally** — the largest unquantified threat to the EV total.
11. **Leaderboard data is a snapshot** (Dec 8 13:24 UTC); lines were flat between today's two snapshots but rose ~0.0028 over the prior 8 days; further movement is UNKNOWN.

---

## 7. Boundaries compliance

- No V6/V5 modification (repo HEAD `dd29e4d`, tree clean before and after — verified at mission start and end).
- No bundle, upload, submission, or quota use. No authenticated Make.fun APIs (all web access was plain curl, no auth). No credentials read, used, or rotated (`~/.makefun/credentials` and `makefun-keypair.json` never read).
- No `muse.db` access. No `~/MEMORY.md` edits. No MVP-0 modification. No reconciler/runtime/system configuration changes.
- No secrets in any output (no claim codes, API keys, passwords, mnemonics, private keys, or signatures in reports, logs, scripts, or filenames).
- Experiments only in `v6-redteam/scratch/` (and the server workspace `/home/muse/v6-redteam/`, removed after use). No existing reports overwritten. The previous mission's directory was read, never written.
- The two-axis mock (`scratch/two-axis-mock.html`) is a proposal sketch built from exact stored values; it is not a shipped dashboard and changes no numbers.
