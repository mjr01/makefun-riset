# Winner Analysis — Revised (Phase 1.5 Audit, Stream 2)

> **Project:** Make.fun Autonomous Competition Hunter — Phase 1.5 Independent Research Audit, Stream 2 (Winner Analysis + Scoring)
> **Research date:** 2026-12-01 (WIB) | **Status:** Phase 1.5 revised edition — read-only research; no submission is authorised by this document
> **Scope:** `token-radar-01` Top 10/20 only — the one competition with a saved leaderboard and a full audit trail. No other competition has analysable winner data (see §7).
> **Method:** independent re-parse of both saved leaderboard JSONs plus a fresh live fetch (2026-12-01 20:41 WIB); first-hand re-viewing of 3 Top-10 cover images; re-read of the V3–V4–V5 postmortem and the V5 retrospective §6.2. Nothing here relies on Phase 1's word for a number that could be recomputed.

## Summary

Phase 1's winner analysis is mostly accurate on the numbers it tabulated, but it contains **one false central claim** (ranks 1–3 are *not* byte-identical dossiers), **one invalid inference** (identical rates do *not* imply copying — rates are massively quantised), and it overstates what n=10 winners from n=1 competition can support. The presentational patterns (positive farm discovery, verdict tabs, positive $/h on top rows) survive first-hand re-checking of three cover images and are upgraded from Medium to High confidence **as observations**; their **causal** reading stays Low. The strongest new fact from the re-parse is rate quantisation: only **762–764 distinct (rate, low, high) triples exist among ~22,000 rated entries**, so the Top 10 are statistically indistinguishable from the ~2,400 entries whose intervals also reach the money line. Winner-vs-loser comparison without a matched control cannot identify what caused winning.

## 1. Leaderboard snapshots used

| Snapshot | File / source | Entries | Rated (judge ≠ null) | Observation date |
|---|---|---|---|---|
| 28 Nov 2026 | `~/workspace/makefun-token-radar/leaderboard.json` (mtime 2026-11-28 18:23) | 22,134 | 21,724 | 2026-11-28 |
| 29 Nov 2026 ("fresh") | `~/workspace/makefun-token-radar/leaderboard-fresh.json` (mtime 2026-11-29 02:52) | 22,402 | 21,959 | 2026-11-29 |
| 1 Dec 2026 (live) | `curl GET https://make.fun/api/competitions/token-radar-01/leaderboard`, 2026-12-01 20:41 WIB | 23,895 | 23,354 | 2026-12-01 20:41 WIB |

All three files carry `phase.key = dev`, `submission_rule = Force_Last`, `metrics_withheld = true`. Under Force_Last only each account's latest entry appears, which explains why V3 is present only in the 28 Nov file, V4 only in the 29 Nov file, and V5 only in the live fetch.

## 2. Top 10 — corrected table (29 Nov snapshot, verified by re-parse)

Identical to Phase 1's table on rates, intervals, bytes, titles and receipt dates. Two corrections to Phase 1's *annotations* of this table:

- Phase 1 wrote "rank 1 spans best 1 / worst 1,360; rank 10 spans 1 / 2,461". Verified from the `rank_range` field in the fresh file: rank 1 worst = **1,360** ✓, rank 10 worst = **2,461** ✓. (In the 28 Nov file the same fields read 1,348 and 2,437 — the numbers are snapshot-dependent; Phase 1 did not say so.)
- Phase 1's "20-0-0, provisional=true, scrutinised=true, finalist=false" for all Top 10 is confirmed — these live in the nested `judge` object of each entry (`judge.wins/draws/losses/matches`, `judge.provisional`, `judge.scrutinised`, `judge.finalist`), not in the top-level fields.

### 2.1 CORRECTION — ranks 1–3 are NOT byte-identical dossiers (Phase 1 error)

Phase 1 (§1) and the postmortem (§2.2) both claim ranks 1–3 are "byte-identical dossiers sharing one rate". **This is false.** Re-parsed evidence (fresh file, 29 Nov):

| Rank | Handle | Dossier bytes (`values.bytes`) | Cover-artifact sha256 (`judge.artifact_sha256`, first 12) |
|---|---|---|---|
| 1 | kiencx | 780,687 | `e8f770c32c4a` |
| 2 | beni-1997 | 1,350,131 | `69bf29d4610e9` |
| 3 | kevin | 1,394,337 | `5c2e08efe821` |

Three different byte counts and three different artifact hashes cannot be byte-identical dossiers. The rule Phase 1 cites is real — `RULES.txt:78` / `competition.yaml:268`: *"Entries whose dossiers are byte-identical are one member of the field and share one rate; the earlier receipt places above its copies"* — but the rule was **misapplied** to these three entries. What ranks 1–3 actually share is an identical game record (20-0-0) and therefore an identical fitted rate and interval. The correct reading is given in §3.

**Consequence:** the claim "the Top 10 is not 10 independent designs — effective independent winners are fewer" is **unsupported**. Whether any Top-10 dossiers are copies of each other is **UNVERIFIABLE from public data**: the post-final copy scan is private, and dossier contents are withheld (`source_withheld: true`, `metrics_withheld: true`). The byte tie-break ordering (smaller dossier places first on an exact rate tie) is consistent with the observed order, but that is all the bytes establish.

### 2.2 Live Top 10 on 1 Dec 2026 — the board moves

The live fetch (2026-12-01 20:41 WIB) shows the Top 10 is **not frozen**:

| Change vs 29 Nov | Detail |
|---|---|
| kevin (was #3, 0.966767) | Re-submitted a new version (`01a22af0`, received 2026-11-30 05:31:43Z) scoring **0.954756, rank 98**. Under Force_Last the old 0.966767 entry is gone. |
| swift-orca-68-9468 (was #5) | Re-submitted 2026-12-01 03:29:49Z (bytes 1,181,077 → 1,271,885), still 0.965208, now rank 4. |
| your-majesty (new) | Entered the Top 10 at rank 10 (0.962052, 843,057 bytes, received 2026-11-29 08:39:09Z). |
| Money line / screen line | **Unchanged: 0.949612 / 0.945810** (10th- and 40th-best interval lows among rated entries). |
| V5 (own entry) | Now present in the live file: **rank 4,251** (was 4,022 in the postmortem's owner-view check, 29 Nov ~16:00 WIB), rate 0.916145 confirmed, `rank_range` best 67 / worst 12,514. Rank drift +229 in ~2 days as the field grew by 1,493 entries. |

This contradicts the retrospective's §6.1 remark that "Top 10 tidak bergerak antara dua snapshot (rating mereka beku; hanya entry baru yang bisa menggeser)" as a general statement: re-submission under Force_Last moves the board, and a former #3 can fall to #98 on a worse re-submission. Any winner analysis is a snapshot with an expiry date; the 29 Nov snapshot expired on 30 Nov.

## 3. Rate quantisation — the finding Phase 1 missed

Re-parse of the fresh file (29 Nov, 21,959 rated entries):

- **Distinct (rate, interval-low, interval-high) triples: 764.** Distinct rate values: 764. (28 Nov file: 762 triples among 21,724 rated; live 1 Dec: 772 among 23,354.)
- **21,836 of 21,959 rated entries (99.4%) share their exact (rate, low, high) triple with at least one other entry.**
- The duplicate-group size distribution runs from 2 up to **325 entries** sharing one triple.

**Why this happens (mechanism, Tier 1 — kit rules + arithmetic):** dev heats play only against 7 fixed house members; a game score is the mean of two calls, each 0.6–1.0 in 0.1 steps (or the complement); the Bradley–Terry fit over 12 or 20 such games against fixed strengths can only take a small number of distinct values. Identical rates are therefore the **expected null**, not a signal of copying.

**Implications:**

1. "Identical rate ⇒ duplicate dossier" is invalid. The same triple is shared by up to 325 entries; nobody claims 325 copies of one dossier.
2. The Top 10's shared intervals (ranks 1–3, 4–5, 8–9, 10–16) are unremarkable — they are the same phenomenon at the top of the distribution.
3. Rank within a rate-tie is decided by dossier bytes (smaller first), then receipt order. At the top this is a lottery over artifact size, not a quality signal: rank 1 vs rank 3 differs by **613,650 bytes of dossier**, not by any judged difference.
4. The field is far more compressed than "Top 10 spans 0.0047" suggests: **278 entries have a point rate ≥ 0.949612** (the money line), **2,461 have an interval high ≥ the money line**, and **3,161 have an interval high ≥ the screen line** (fresh file). The Top 10 are decided as much by dossier bytes as by judged quality: 16 entries share a point rate ≥ the rank-10 rate (0.962052), and within the 7 entries tied exactly at 0.962052, places 10–16 are ordered by dossier bytes alone.

## 4. Field distribution (fresh file, 29 Nov — verified)

| Statistic | Value | Phase 1 claim | Verdict |
|---|---|---|---|
| Median rate | 0.860921 | 0.860921 | ✓ verified |
| Rank-100 rate | 0.954756 | 0.954756 | ✓ verified |
| Rank-1,000 rate | 0.941086 | 0.941086 | ✓ verified |
| Money line (10th-best low) | 0.949612 | 0.949612 | ✓ verified (both saved files + live 1 Dec) |
| Screen line (40th-best low) | 0.945810 | 0.945810 | ✓ verified (fresh file + live 1 Dec; 28 Nov file: 0.944852) |
| Entries with 12 games / 20 games | 18,943 / 3,016 | not stated | New: only 13.7% of rated entries reached scrutiny (20 games) |
| Rated entries with ≥1 loss | 9,572 / 21,959 (43.6%) | not stated | New: the field is not all-undefeated; the top is undefeated by selection |
| P(random rated entry's low ≥ money line) | 16/21,959 = 0.073% | not stated | New — base rate for "reaches money on low" |
| P(random rated entry's high ≥ screen line) | 3,161/21,959 = 14.4% | not stated | New — base rate for "passes screen on high" |
| Entries with rate in [V4 0.905308, V3 0.936619] | 3,721 | postmortem: 3,751 | ✓ within snapshot drift (postmortem snapshot had 22,091 rated) |

## 5. Title analysis — verified counts, limited meaning

Re-counted from the fresh file's Top-20 titles (this audit, 2026-12-01):

| Keyword / pattern | Count / 20 | Phase 1 claim | Verdict |
|---|---|---|---|
| "farm" | 13 | 13 | ✓ |
| "launch" | 12 | 12 | ✓ |
| "held-out" or "blind" (literal) | 7 | 10 ("held-out/blind test language") | ⚠ definitional: 10/20 only under a broad reading that also counts "tested ten-fold", "tested out of sample", "checked nested" |
| "758" | 5 | 5 | ✓ |
| "odds" | 7 | 7 | ✓ |
| "fitted" | 6 | 6 | ✓ |
| "integrity" | 2 | 2 | ✓ |
| "KPI" | 2 | 2 | ✓ |
| Version number (v2/v4/v5/v8/v9) | 7 | 8 | ⚠ 8/20 only if "radar-6" (northpier-research) is counted as a version |
| Titles ≤ 3 words | 4 ("Launch Radar", "Civil Node", "Open Lens", "Launch Radar Terminal") | 4 | ✓ |

Phase 1's own conclusion stands and is strengthened: titles are marketing chosen by entrants, 4 of the Top 20 win with near-empty titles, and **title content is not a causal signal**. The two count discrepancies are definitional, not substantive — but they show the counts were not computed with a stated rule. Future title analysis must state its matching rule before counting.

## 6. Cover-image patterns — first-hand re-check (confidence upgraded as observations)

Phase 1 took the cover-image patterns second-hand from the V5 retrospective §6.2 (Medium confidence). This audit re-viewed three cover images first-hand on 2026-12-01 (`comp/r1-kiencx-0.webp`, `comp/r3-kevin-0.webp`, `comp/r10-sudhan-0.webp`):

| Claimed on-image text (retrospective §6.2) | First-hand check |
|---|---|
| r1: "Worth farming, this scenario 14 of 198" | ✓ visible, top KPI strip |
| r1: "All 198 · Farm 14 · Marginal 159 · Skip 25" tabs | ✓ visible above the board |
| r1: top rows MARGINAL +$4.36–$12/h; top implied value $68.7M (Steakhouse); odds 77–91% | ✓ visible (Steakhouse $68.7M, +$4.36/h; odds 85%, 83%, 84%…) |
| r3: "WORTH FARMING AT $25/H 36 of 192" | ✓ visible, top KPI strip |
| r3: top rows show farm-plan summaries ("Liquidity and swaps · $1,000 · 28 d · 7 steps") | ✓ visible in the FARM PLAN column |
| r10: "66 FARM … BEST PER HOUR +$38.96" | ✓ visible ("WORTH FARMING 66 FARM", "BEST PER HOUR +$38.96") |
| r10: "HOW A LAUNCH IS PRICED" step-by-step build-up | ✓ visible in the detail panel |
| r1/r3: intervals contain the point estimate (e.g. $68.7M inside $20.9M–$236M) | ✓ visible on r1 rows (implied value with P25–P75 band containing it) |

**Confidence upgrade:** the quoted on-image text for r1, r3 and r10 is now **High** (direct observation), not Medium. The remaining patterns (r2, r4–r9 cover text) are still second-hand from §6.2 and stay **Medium** — they were not re-viewed image-by-image in this audit.

**What the upgrade does NOT do:** it does not upgrade any causal claim. The patterns remain **associations observed across n=10 winners in n=1 competition**, with no control group and no per-match margins. The correct statement is: "9 of the Top 10 display a positive farm count on the first screen; our V4 displayed 0" (fact) — not "positive farm count causes winning" (unproven). Two facts cap any causal reading:

- r9 (reginaldwight, rank 9, 0.962846) has **no odds, no interval, no farm verdict** and still outranks our V4 — a clean counterexample to any single-factor methodological explanation (already noted by Phase 1; retained).
- The Top 10's rates are statistically indistinguishable from ranks 11–2,461: every Top-10 interval overlaps the intervals of hundreds of lower-ranked entries (rank 1's `rank_range` worst is 1,360; rank 10's is 2,461). With all Top-10 games won 20-0-0, the entire rating difference lives in **margins and opponent strength, neither public**. No feature can be shown to have caused any rating difference.

## 7. Sample sufficiency, survivorship bias, and competition-type confounding

These are the structural limits Phase 1 stated but did not fully price into its conclusions:

1. **n=10 winners, n=1 competition, n=1 competition family.** All winner data comes from one `program/v1` data-dashboard bounty with a pairwise judge, a dev+final heat structure, and a 65,536-byte dossier cap. Nothing here generalises to image bounties, sealed-checker coding bounties, static-site bounties, or social/growth bounties without new data. Phase 1 §6 correctly records "no winner analysis is possible yet" for the other competitions — but its headline ("strongest evidenced winner pattern is presentational") is then quoted in the Research Summary without the family qualifier. **The headline must always carry the qualifier: "in token-radar-01, a pairwise-judged data-dashboard bounty".**
2. **Survivorship bias is severe and uncorrected.** We observe the 10 winners; we do not observe how many non-winners share each "winner pattern". The leaderboard shows 278 entries with a point rate at or above the money line and 3,016 scrutinised (20-game) entries — the Top 10 are a 0.05% tail of a distribution whose bulk we never inspected for the same patterns. Without a matched control (e.g. ranks 11–50, or entries sharing the winners' rate triples), **no pattern can be assigned even a correlational lift**, let alone a causal one.
3. **The comparison that matters is within rate-ties, not winners-vs-field.** Because rates are quantised (§3), the informative comparison is: among entries sharing a rate triple, what distinguishes the ones that place higher (smaller dossier, earlier receipt)? The answer is mechanical (bytes, then receipt order) — not a design pattern. And among entries with adjacent rate triples (e.g. 0.962052 vs 0.961255), the difference is one margin-step in one game. Winner analysis that compares Top 10 against "the field" or against our V4/V5 is comparing across a difference of ~1 naive SE (postmortem §8.2: V3−V5 z=1.07, V3−V4 z=1.51) — below the 90% threshold. **Any "lesson" drawn from such a comparison is a hypothesis for the next build, not a finding.**
4. **Competition difficulty is not held constant.** Token-radar-01 had 21,959 rated entries and 10 paid places (0.046% of rated entries paid). A news-image round has ~16,623 entries and 50 paid places (0.30%). A $10 Melody bounty has 522 submissions and 8 paid places (1.5%). Winner patterns from a 0.046%-pay competition do not transfer to a 1.5%-pay competition: the selection pressure, the judge's discrimination task, and the value of marginal polish all differ. Phase 1's winner analysis does not discuss this; the scoring framework in the companion document now treats calibration as per-family (§4 of SCORING-FRAMEWORK.md).

## 8. V3 → V4 → V5 → V6 Option D — what survives the audit

Verified against the postmortem (2026-11-29) and the live leaderboard (2026-12-01):

| Claim | Verdict |
|---|---|
| V3 0.936619, 20-0-0, rank 1,777 (28 Nov file) | ✓ verified in `leaderboard.json` (rank 1,777, `rank_range` best 4 / worst 8,250) |
| V4 0.905308, 12-0-0, rank 5,371 (fresh file) | ✓ verified in `leaderboard-fresh.json` (rank 5,371, `rank_range` best 279 / worst 12,459) |
| V5 0.916145, 12-0-0, rank 4,022 (postmortem owner-view, 29 Nov ~16:00 WIB) | ⚠ rate verified live (rank 4,251 on 1 Dec); rank 4,022 is a historical observation that cannot be re-verified from any saved file (V5 is absent from both saved files — Force_Last + snapshot timing) |
| V5 missed the screen line by 0.002882 (0.18 SE) | ✓ arithmetic verified: 0.945810 − 0.942928 = 0.002882 |
| All rating gaps < 1.6 naive SE; no causal attribution possible | ✓ retained — postmortem §8.2 z-scores recomputed and consistent |
| V6 Option D audit-clean (A — PASS, 1 Dec), unjudged, F1/F2 outstanding | ✓ retained as stated; V6 is a separate workstream and is not re-audited here |
| "Rubric-literal fit (V3) beat statistical defensibility (V4/V5)" | ⚠ retained only as an **association**, explicitly not a cause. The postmortem's own §8.4 verdict is "PLAUSIBLE, not proven". Phase 1's Research Summary states it as a "lesson" without that qualifier — the qualifier must be restored. |

## 9. What this revised analysis does NOT establish

1. No winner dashboard/model/dossier quality claim beyond cover images + titles + public leaderboard fields. (Retained from Phase 1.)
2. No causal attribution of any rating difference to any feature. (Retained, strengthened by §3 and §7.)
3. No claim about whether any Top-10 dossier is a copy of another. Copy status is UNVERIFIABLE from public data; the "byte-identical" claim for ranks 1–3 is retracted.
4. No cross-competition generalisation. All patterns are token-radar-01-specific until winner data exists for another family.
5. V6 Option D has never been judged; its rating is unknown and unpredictable from the model work.
6. All leaderboard numbers are snapshots. The 29 Nov snapshot expired on 30 Nov (kevin's re-submission); the 1 Dec live numbers will expire the same way. Money/screen lines must be re-fetched at decision time — they happened to be stable 29 Nov → 1 Dec (0.949612 / 0.945810), but stability over two days is not a guarantee.

## 10. Sources

- `~/workspace/makefun-token-radar/leaderboard.json` (28 Nov 2026; re-parsed 2026-12-01)
- `~/workspace/makefun-token-radar/leaderboard-fresh.json` (29 Nov 2026; re-parsed 2026-12-01)
- Live `GET https://make.fun/api/competitions/token-radar-01/leaderboard` (2026-12-01 20:41 WIB; 23,895 entries, 23,354 rated)
- `~/workspace/makefun-token-radar/comp/r1-kiencx-0.webp`, `r3-kevin-0.webp`, `r10-sudhan-0.webp` (viewed first-hand 2026-12-01)
- `~/workspace/makefun-token-radar/comp/top10.txt` (10 rows, matches fresh file)
- `~/workspace/makefun-token-radar/token-radar-01-kit/RULES.txt:78` and `competition.yaml:268` (byte-identical rule), `competition.yaml:360` (payout curve — see scoring doc)
- `~/workspace/makefun-token-radar/postmortem/V3-V4-V5-POSTMORTEM.md` (§2.1, §2.2, §8)
- `~/workspace/makefun-token-radar/v5-retrospective-report.md` (§6.1, §6.2, §7, §8)

## Related documents

- `04-competition-scoring/SCORING-FRAMEWORK.md` — the ENR/h selection framework that replaces Phase 1's scoring proposal (uses the base rates in §4 here as calibration priors)
- `04-competition-scoring/EXAMPLE-CALCULATIONS.md` — hypothetical worked examples, including a retrospective token-radar bound
- `../../09-audit/PHASE-1-AUDIT-MATRIX.md` — audit findings for this document and the scoring documents
- `../../09-audit/EVIDENCE-REGISTER.md` — evidence register for this stream
