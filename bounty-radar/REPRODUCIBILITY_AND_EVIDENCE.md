# REPRODUCIBILITY AND EVIDENCE — Top 10 Competitive Gap Analysis (token-radar-01)

**Mission date:** 2026-12-08. **Deadline:** Mon 2026-12-14 17:00 WIB.
**Staging directory:** `~/workspace/makefun-token-radar/top10-gap-analysis/`
**Deliverables:** `TOP10_COMPETITIVE_GAP_REPORT.md`, `TOP10_IMPROVEMENT_BACKLOG.md`, `TOP10_6_DAY_EXECUTION_PLAN.md`, `V5_V6_DECISION_MEMO.md`, this file.

This file records exactly what was done, with what inputs, so any finding in the mission can be re-derived or challenged. Nothing in this mission modified the frozen V6 repo, submitted anything, called an authenticated API, read credentials, or accessed `muse.db`.

---

## 1. Input artifact hashes

### 1.1 V6 frozen repo (read-only)

| Item | Value | How verified |
|---|---|---|
| Repo HEAD | `dd29e4df844569aeec244b1de8d3f617d139cbcc` | `git rev-parse HEAD`, checked 2026-12-08 before and after all analysis |
| Working tree | clean (`git status --porcelain` empty) | checked before and after all analysis |
| Commit message | "Option D L-1 precision fix: '15 rest on third-party notes' -> '15 mention third-party sources in their audit notes' (+23 B dossier text); REPRODUCIBILITY.md pins updated" | `git log --oneline -1` |

### 1.2 Quantitative-analysis inputs (copies in `scratch/inputs/`, sha256)

| File | sha256 (from `scratch/quant_results.json` → `input_sha256`) | Size |
|---|---|---|
| `v6_board.json` (copy of `v6/out/board.json`) | `e72f4cda29401cea866fc96b5518ce89d30e80254ab1b4f5f808289895ee5024` | 870,441 B |
| `v5_board.json` | `b6bea9ef07a5fca7b99cb7b6681e1b47f2a267393632f25bc4712b372bd868b6` | 685,054 B |
| `data.js` (copy of `v6/out/data.js`) | `cb46c588532b20f2d627bafa20e12ed2e8a490db3b1bd87f25c47b93ef690a5e` | 1,834,493 B |
| `farm_evidence.json` (copy of `v6/data/farm_evidence.json`) | `481c9dbaa9b66fcad012ab354c8e8fa61ef72bc13fcc9f85fa47fb4468331549` | 296,053 B |
| `economics-197.csv` (copy of `v6/work/economics-197.csv`) | `2c2c3ed34cd44df79b8bbad93132e607711c40f36c9d7eb7fe493c52f6695719` | 46,480 B |
| `snapshot.json` (758-row snapshot) | `42a71213519479f3a180cc5010cbbf6bd18a2447fa0ad29e4c5122b6c9184393` | 247,940 B |
| `dossier.json` (copy of `v6/out/dossier.json`) | `558e8ffefa08d0c677957c3d794b643fbe6e6b0784a0a3f8a4f040e9f0d379ff` | 649,681 B |

Server-transfer check: all 7 files transferred to the server were hash-identical local = server; `board.json` and `dossier.json` also match the expected hashes in `REPRODUCIBILITY.md`. One extra file beyond the six listed in the server brief, `out/data.js`, was needed for the odds recompute (model constants live only there).

### 1.3 Audit reports read (read-only)

`~/workspace/makefun-token-radar/v6-audit-optd/`: `FINAL-SUBMISSION-READINESS-REVIEW.md` (114,204 B), `OPTION-D-INDEPENDENT-AUDIT-REPORT.md` (93,528 B), `POST-DECISION-PREFLIGHT-REPORT.md` (43,580 B), `DECISION-D1-D6-IMPLEMENTATION-REPORT.md` (43,056 B), `FOCUSED-AUDIT-TRANSCRIPT-PROVENANCE-REPORT.md` (97,251 B), `V6_EVIDENCE_REVIEW.md` (36,301 B), `V6_REMAINING_WORK.md` (38,704 B), `V6_SUBMISSION_READINESS.md` (44,567 B), plus remediation/re-audit reports. File sizes as listed 2026-12-08.

### 1.4 Receipts read (non-sensitive fields only)

`~/workspace/makefun-token-radar/receipt-v3.json` (`V3 submission`, round 3), `receipt-v4.json` (`V4 submission`, round 4), `receipt-v5.json` (`V5 submission`, round 5, server time 2026-11-29T07:42:17Z). `receipt.json` verified to be a copy of v4 (same submission_id `V4 submission`). No claim code was extracted, printed, or stored anywhere in this mission.

---

## 2. Commands and scripts used

### 2.1 Coordinator verification (this VM, 2026-12-08)

```bash
cd ~/workspace/makefun-token-radar/v6 && git rev-parse HEAD && git status --porcelain
# -> dd29e4df844569aeec244b1de8d3f617d139cbcc, clean (before and after analysis)

# Receipts, non-sensitive fields only:
python3 -c "import json;d=json.load(open('receipt-v5.json'));print({k:v for k,v in d.items() if k not in ('claim_code','claimCode','signature','api_key','apiKey')})"

# Deadline countdown:
TZ=Asia/Jakarta python3 -c "from datetime import datetime; import zoneinfo; ..."
# -> 2026-12-08 16:54 WIB, remaining 6d 0h 5m

# Public competition page (read-only, no auth):
curl -sL --max-time 25 "https://make.fun/bounty/token-radar-01" -o /tmp/token-radar-01.html
# -> HTTP 200, 52,408 bytes; contains deadline 2026-12-14T10:00:00.000Z; no ratings/leaderboard data in static HTML
```

### 2.2 Competitive intelligence (subagent A)

- Re-fetched the public competition page and the public leaderboard page `https://make.fun/bounty/token-radar-01/leaderboard` (fresh, crawled 2026-12-08 09:48 UTC).
- Public leaderboard API `https://make.fun/api/competitions/token-radar-01/leaderboard` via plain curl, no auth (the same listing the site's own `llms.txt` advertises). Download timed out at 25 s with 60.9 MB received (partial, truncated mid-file); ranked head complete and internally consistent; every top score cross-checked against the fresh leaderboard HTML order, search-indexed submission pages, and profile pages.
- Web search (`browser.search`) for make.fun token-radar submissions, entrants, X/Twitter discussion, and public repos/write-ups. No authenticated endpoints were called; no credentials were read.
- Recomputed frozen invariants fresh from `v6/out/board.json` (197 rows, 55/45/97, EV, top-10 EV, evidence dates, farm feasibility) — all matched.

### 2.3 Quantitative analysis (subagent B, local)

- Script: `scratch/quant_analysis.py` (numpy/pandas/scipy only; sklearn absent, no pip installs, no network installs).
- Inputs: the 7 files in `scratch/inputs/` (hashes in §1.2).
- Outputs: `scratch/quant_results.json` (90 computed quantities), `scratch/quant_tables.csv` (EV-by-category + per-row full-fit vs OOF odds), `scratch/quant_oof_preds.csv` (758-row OOF predictions), `scratch/QUANTITATIVE-FINDINGS.md` (full findings report with methods, tables, evidence classification, exact commands).
- Key configurations: row-resampling bootstrap B=2000 for EV CIs; independent refit of the prevalence logistic on the 758-row snapshot (proxy label "has token" = `symbol` non-null = exactly the 416 live rows); walk-forward temporal splits (log-loss/AUC/slope); hypergeometric null for top-k FARM counts; ablation with coefficients frozen (score-ablation, not refit).
- Process note (recorded by the analyst): an earlier draft computed bootstrap CIs for top-k precision by row-resampling, which silently estimates the overall FARM rate instead of the top-k quantity; the analyst caught this, removed those CIs, and replaced them with exact counts plus hypergeometric nulls (P(0 FARM in top 20) = 0.00096).

### 2.4 Independent server validation (subagent C)

- Server: [author server], Tailscale [IP redacted], SSH via the Tailscale tunnel proxy. Direct SSH was blocked as expected.
- Server verification: 8x i5-1135G7; 7.5 GiB RAM (6.3 GiB free); 150 GiB free on /home; load 0.00-0.06; Python 3.12.3 stdlib only (no numpy, no node). An unrelated workload was running before, during, and after the work - look-only, untouched.
- Workspace: `/home/muse/top10-gap/` (created for this mission). Transfer via scp (7 files, hash-identical).
- Script: `/home/muse/top10-gap/validate.py` (from-scratch, stdlib only; ran in 0.23 s). Results: `/home/muse/top10-gap/validation-results.json`; report `/home/muse/top10-gap/server-validation-results.md`. Local copies: `scratch/server-validation-results.md`, `scratch/validate.py`, `scratch/server-validation-results.json` (plus `scratch/validate_server.py`, the transferred copy).
- Bootstrap configuration: in-sample row resampling, B=2000, seed 20261208. Stored 200-refit bootstrap intervals were checked as stored (197/197 both bands) — the 200-refit bootstrap itself was **not** re-run (needs the 758-row snapshot, which was not transferred to the server).

---

## 3. Data sources and retrieval dates

| Source | Retrieved | Method | Notes |
|---|---|---|---|
| V6 repo @ `dd29e4d` | 2026-12-08 | local read-only | frozen, clean before/after |
| Audit reports (`v6-audit-optd/`) | 2026-12-08 | local read-only | Dec 1–2 reports; HISTORICAL where noted |
| Receipts v3/v4/v5 | 2026-12-08 | local read-only, non-sensitive fields | `receipt.json` = copy of v4 |
| Public bounty page | 2026-12-08 ~16:39 WIB | curl, no auth | 52,408 B; no ratings in static HTML |
| Public leaderboard API | 2026-12-08 ~16:49 WIB | plain curl, no auth | partial 60.9 MB; head complete + cross-checked |
| Public leaderboard page | 2026-12-08 09:48 UTC | curl, no auth | top 50 by handle + title, no scores |
| Competitor write-ups (dev.to, agensi.io, boltbook, bishowdeep, GitHub, Threads) | 2026-12-08 | web search + fetch | URLs listed in gap report §10 |
| Sealed snapshot (758 protocols, 2026-11-14) | via V6 repo (`snapshot.json` copy) | local read-only | snapshot date 2026-11-14 |

---

## 4. Results summary (where to find them)

| Result | Location |
|---|---|
| Fresh leaderboard + lines (money 0.952432, screen 0.948666; V5 rank 5,832) | Gap report §2–§3; intel findings in §5 below |
| V5 vs V6 comparison | Gap report §4 |
| 10-dimension competitor comparison | Gap report §5 |
| Quantitative findings (ranking, calibration, EV sensitivity, ablation, CIs) | Gap report §6; `scratch/QUANTITATIVE-FINDINGS.md`; `scratch/quant_results.json` |
| 14 weaknesses + missed opportunities | Gap report §7 |
| Gap assessment (needs +0.045907; ~4× best observed gain) | Gap report §8 |
| Improvement backlog (P0/P1/P2/REJECT, 14 items) | `TOP10_IMPROVEMENT_BACKLOG.md` |
| 6-day plan with checkpoints | `TOP10_6_DAY_EXECUTION_PLAN.md` |
| Decision memo (PREPARE V6 IMPROVEMENTS) | `V5_V6_DECISION_MEMO.md` |
| Server independent validation (all headline numbers reproduce) | `scratch/server-validation-results.md` |

**Reconciliation between the two independent computations:** local top-10 EV 95% CI [$144.5M, $215.0M] vs server [$143.9M, $212.8M] — consistent (different bootstrap seeds/methods, overlapping closely). Both reproduce EV total and top-10 EV exactly ($0 diff), verdicts 55/45/97 with 0 mismatches, and the EV/FARM disjointness (0 FARM in top-10/top-20). One noted difference: the local refit gives OOF log-loss 0.6194 vs stored 0.6366 (~1 bootstrap SD; cause undetermined; Platt-map difference immaterial).

---

## 5. Known limitations

1. **Leaderboard data is head-only.** The public API download was truncated at 60.9 MB; the tail (ranks ~15,000+) was not analysed. Leaderboard scores are VERIFIED for the head only.
2. **Leaders' code, dashboards, validation artefacts, and per-row evidence are private** (`source_withheld: true`). All competitor comparisons beyond scores and titles are title-level only; claimed AUCs/Brier scores are unverified self-reports.
3. **No ground truth exists locally.** The only scored label is a has-token proxy on a survivorship-biased snapshot. No realised launch outcomes exist for the 197 rows. All "precision" figures are definitional consistency against model-derived labels, not predictive accuracy.
4. **V6's judge score is unmeasurable before submission.** No local metric is a proxy for the pairwise judge score.
5. **12-vs-20 match determinant UNKNOWN.** Whether V6 would get 12 or 20 dev matches (V3: 20; V4/V5: 12) was not established.
6. **Fresh quota and kit site level not verified** (forbidden in this mission). Planned on 5 remaining quota; kit site level last observed 85 on 2026-12-01.
7. **Final-phase mechanics UNKNOWN** (exact re-scoring after the deadline; what `rank_range` measures).
8. **S2-M2 status in the frozen tree not re-checked row-by-row** in this mission; carried as verify-then-fix (backlog IMP-04).
9. **Stored-vs-refit OOF gap** (0.6194 vs 0.6366) — cause undetermined.
10. **Dec-2 preflight operational blockers** (reconciler, Delphi hourly, MEMORY.md freeze) not re-checked — out of scope for this mission.
11. **No probability of Top-10 success is estimated anywhere** — no data supports one.

---

## 6. Server resources — were they used, and did they help?

**Yes, used for independent validation (subagent C).** The server's genuine value was as an **independent machine** (hash-verified transfer, separate recomputation from scratch, undisturbed FLOP loop) — not speed: the job runs in 0.23 s anywhere (8× i5-1135G7, 7.5 GiB RAM, 150 GiB free on /home, load 0.00–0.06). The independent re-computation confirmed every headline number (EV, top-10 EV, verdicts, odds within rounding) and produced the two structural findings the local analysis independently confirmed (EV/FARM disjointness; category-rate ablation sensitivity). Material help: **yes, as an independent check** — it removes single-machine/single-script error as an explanation for the headline numbers. No persistent agents or services were installed; no system settings were changed; the FLOP claim loop was untouched; the server workspace `/home/muse/top10-gap/` holds only this mission's validation artifacts.

---

## 7. What was NOT done (boundaries observed)

- No submission, no bundle upload, no V5 replacement, no new submission created.
- No authenticated Make.fun API calls; no quota read or consumption; no credential reads, uses, or rotations.
- No modification to the frozen V6 repo (verified clean before and after), V5, MVP-0, or `~/MEMORY.md`.
- No `muse.db` access. No V7 implementation. No model/data/scoring changes in the frozen V6 branch.
- No secrets printed anywhere (no claim codes, API keys, passwords, mnemonics, private keys, signatures) in reports, logs, scripts, or filenames.
- No ground-truth labels manufactured; no proxy labels treated as outcomes.
- No competitor methodology, private scores, or hidden evaluation criteria invented.
- Experiments only in `top10-gap-analysis/scratch/` (local) and `/home/muse/top10-gap/` (server). No existing reports overwritten.
