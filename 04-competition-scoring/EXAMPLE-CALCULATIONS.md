# Worked Examples — ENR/h Calculations

> **Project:** Make.fun Autonomous Competition Hunter — Phase 1.5 Independent Research Audit, Stream 2
> **Research date:** 2026-12-01 (WIB) | **Status:** Phase 1.5 revised edition (read-only research)
> **Purpose:** show the ENR/h framework from `SCORING-FRAMEWORK.md` working on concrete numbers, including its sensitivity behaviour and its honest answer (usually "decline").

## How to read this document

- **H-A … H-D are HYPOTHETICAL.** Their competition profiles are invented for illustration. They are modelled on the *shapes* of real competition families (flagship data bounty, daily image round, mid-size coding bounty, low-density bounty) but no number in them is a real make.fun result, and none of them is a real competition. Do not quote them as evidence about any real bounty.
- **The retrospective in §5 is REAL DATA** (token-radar-01 V3/V5, re-parsed leaderboard values), labelled RETROSPECTIVE, with its own stated assumptions. It is a bound, not a measurement.
- All arithmetic is shown so it can be rechecked. Payout means are band-size-weighted. `ENR/h (net, λ) = ENR/h (cash) − λ`.

---

## H-A — HYPOTHETICAL: flagship data bounty (pairwise judge, dev + final)

**Profile (invented):** pool $1,325; payout curve $1,000 / $50×4 / $25×5 (bands: 1st; 2–5; 6–10); 22,000 rated entries; screen passes ~14.4% of rated entries (~3,168 screened); our planned build has dev rate 0.930 against a money line of 0.950 and a screen line of 0.946; direct costs $40 (API/compute); total time 60 h; shadow rate λ = $15/h.

**Step 1 — placement probabilities.**
Field base rate conditional on reaching the screen: `W_paid | screen = 10 / 3,168 = 0.316%`.
Split across bands in proportion to band size (neutral prior): `W_1st = 0.0316%`, `W_2–5 = 0.126%`, `W_6–10 = 0.158%`.
Our dev rate (0.930) is *below* the screen line at P50, so `S = P(our interval high ≥ screen line) = 0.10` (generous — it assumes a 1-in-10 chance the build lands above the line). Acceptance `A = 0.85` (gates not yet run locally). Skill multiplier on `W` of ×2 (weak evidence: our family history is 1/3 reaching the money line).

Adjusted: `W_paid | screen = 0.632%`; `W_1st = 0.0632%`, `W_2–5 = 0.253%`, `W_6–10 = 0.316%`.

**Step 2 — expected gross.**
`Σ_b W_b · payout_b = 0.000632×1000 + 0.00253×50 + 0.00316×25 = 0.632 + 0.126 + 0.079 = $0.84`
`E[gross] = A · S · Σ = 0.85 × 0.10 × 0.84 = $0.071`
`P(prize) = 0.85 × 0.10 × 0.00632 = 0.054%`

**Step 3 — ENR/h.**
`ENR/h (cash) = (0.071 − 40) / 60 = −$0.67/h`
`ENR/h (net, λ=$15) = −$0.67 − $15 = −$15.67/h`

**Step 4 — breakeven.**
Mean payout if paid = $0.84 / 0.00632 = $132.50.
Breakeven `P(prize)` for cash: `P* = 40 / (0.85 × 0.10 × 132.50) = 355%` — impossible.
Even at `S = 1` (certain to pass the screen): `P* = 40 / (0.85 × 132.50) = 35.5%`, vs a base rate of 0.32% — a 111× skill multiple. Even a ×30 skill multiplier at `S = 1` gives `W_paid | screen = 9.5%`, `Σ_b W_b · payout_b = 0.095 × 132.50 = $12.56`, `E[gross] = 0.85 × 12.56 = $10.68 < $40`.

**Verdict: DECLINE.** The flagship shape fails on arithmetic, not on judgement: a $40 cost and 60 h cannot be carried by a prize pool whose expected value to any entrant is measured in cents. Note that 75% of `E[gross]` ($0.63 of $0.84 before `A·S`) comes from the 1st-place term — the least estimable number in the whole calculation.

**Sensitivity (ENR/h cash):**

| Case | `P(prize)` | `T` | `C` | ENR/h (cash) |
|---|---|---|---|---|
| P10 (P × 0.5) | 0.027% | 60 h | $40 | −$0.67/h |
| Base | 0.054% | 60 h | $40 | −$0.67/h |
| P90 (P × 2) | 0.11% | 60 h | $40 | −$0.66/h |
| Optimistic (S = 1, ×10 skill) | 2.7% | 60 h | $40 | −$0.61/h |
| Optimistic + T = 30 h | 2.7% | 30 h | $40 | −$1.21/h |

The decision does not flip anywhere in the sensitivity range: the cost term dominates. That is the finding.

---

## H-B — HYPOTHETICAL: daily image volume play (blind rounds)

**Profile (invented):** pool $100; payout curve $20 / $12 / $6 / $2×7 / $1.20×40 (mean payout $100/50 = $2.00); 16,000 entries; 50 paid places; no screen — blind rounds, top-52 seats ≈ paid places. Marginal time per round 2 h (pipeline already built); direct cost $0.50/round; λ = $15/h.

**Step 1 — probabilities.**
Field base rate: `P(paid) = 50 / 16,000 = 0.3125%`. No evidence of above-base skill in this family ⇒ multiplier 1.
`A = 0.95` (image program gates are simple but not free). `P(prize) = 0.95 × 0.003125 = 0.297%`.

**Step 2 — expected gross.**
`E[gross] = 0.00297 × $2.00 = $0.0059` per round.

**Step 3 — ENR/h.**
`ENR/h (cash) = (0.0059 − 0.50) / 2 = −$0.25/h`. `ENR/h (net, λ=$15) = −$15.25/h`.

**Fully-automated variant:** T = 0.25 h, C = $0.05.
`ENR/h (cash) = (0.0059 − 0.05) / 0.25 = −$0.18/h`. Still negative.

**Breakeven:** cash breakeven needs `P(prize) ≥ C / mean payout = 0.05 / 2.00 = 2.5%` — **8× the field base rate**, sustained, with no evidence. At λ = $15/h and T = 0.25 h, breakeven needs `P(prize) ≥ (0.05 + 3.75) / 2.00 = 190%` — impossible.

**Verdict: DECLINE as a cash play.** This is the direct refutation of Phase 1's "≈3.4, marginal volume play": the 0–5 bins scored places/complexity/time/cost/fit at 5 and swamped an EV that is $0.006. The only honest way to play this shape is as a **learning entry** under the framework's §6 (capped learning budget, reusable pipeline), or at λ ≈ $0 with fully amortised time — and even then the cash ENR/h is negative until `C` falls below $0.006/round, which no metered API cost achieves. Volume does not fix a negative per-round EV; it multiplies it.

**Sensitivity (cash ENR/h, base T = 2 h, C = $0.50):**

| Skill multiplier | P(prize) | E[gross] | ENR/h (cash) |
|---|---|---|---|
| ×1 (base) | 0.30% | $0.006 | −$0.25/h |
| ×5 | 1.5% | $0.030 | −$0.24/h |
| ×10 | 3.0% | $0.059 | −$0.22/h |
| ×30 | 8.9% | $0.18 | −$0.16/h |

---

## H-C — HYPOTHETICAL: mid-size coding bounty (sealed checker)

**Profile (invented):** pool $500; payout curve $250 / $100 / $75 / $50 / $25 (5 places, mean payout $100); 2,000 entrants; sealed checker, no screen (`S = 1` given acceptance); `A = 0.90`; build time 12 h; direct cost $5; λ = $15/h.

**Step 1 — probabilities.**
Field base rate: `P(paid) = 5 / 2,000 = 0.25%`. Assume a *speculative* skill multiplier of ×8 (strong family fit, **no judged evidence** — flagged as speculation): `P(paid) = 0.90 × 0.0025 × 8 = 1.8%`.

**Step 2 — expected gross.**
`E[gross] = 0.018 × $100 = $1.80`.

**Step 3 — ENR/h.**
`ENR/h (cash) = (1.80 − 5) / 12 = −$0.27/h`. `ENR/h (net, λ=$15) = −$15.27/h`.

**Breakeven:** cash breakeven needs `P(prize) ≥ 5 / 100 = 5%` = 20× base rate. At ×20 skill (5.0%): `E[gross] = 0.90 × 0.05 × 100 = $4.50`, still below $5. At ×25 skill: `E[gross] = $5.63`, `ENR/h (cash) = +$0.05/h`, `ENR/h (net, λ=$15) = −$14.95/h`.

**Verdict: DECLINE.** Even heroic, unevidenced skill assumptions (25× base rate) produce a cash ENR/h of five cents an hour and a labour-adjusted ENR/h of −$15/h. The lesson generalises: **for pools ≤ $500 with thousands of entrants, no plausible skill multiple clears the bar** — the framework should reject these on sight unless `T` is under ~1 h or `L` (learning value) is explicitly budgeted.

---

## H-D — HYPOTHETICAL: favourable low-density bounty + reuse (the "what would have to be true" case)

**Profile (invented):** pool $2,000; 20 paid places, mean payout $100; 800 entrants (field base rate 2.5%); `A = 0.90`; skill multiplier ×4 (stated, weak evidence) ⇒ `P(prize) = 0.90 × 0.025 × 4 = 9.0%`; `E[gross] = 0.09 × $100 = $9.00`; direct cost $5; first-build time 10 h.

**First build:**
`ENR/h (cash) = (9.00 − 5) / 10 = +$0.40/h`. `ENR/h (net, λ=$15) = −$14.60/h`.
Cash-positive, labour-negative. At λ = $0 it passes rule 2; at the user's λ = $15 it fails rule 3 unless classified as a learning entry.

**Amortised (pipeline reused across 10 rounds):**
Effective time per round = 10 h / 10 + 0.5 h marginal = 1.5 h.
`ENR/h (cash) = (9.00 − 5) / 1.5 = +$2.67/h`. `ENR/h (net, λ=$5) = −$2.33/h`. `ENR/h (net, λ=$15) = −$12.33/h`.

**Breakeven frontier for λ = $15/h:** need `E[gross] ≥ C + λ·T = 5 + 150 = $155` for a 10 h build — i.e. with mean payout $100 and `A = 0.9`, need `P(prize) ≥ 172%`: impossible. For λ = $15/h to clear with `P(prize) = 9%`, the mean payout would have to be `155 / 0.09 = $1,722` — a first prize of that size with a 9% chance of winning it. No observed make.fun bounty has that shape.

**Verdict: CONDITIONAL PURSUE only at λ ≈ $0–$3/h, or as a labelled learning entry.** H-D is the most favourable invented profile in this document and it still fails at λ = $15/h. That is the framework's central empirical message: **on the base rates actually observed, make.fun participation is rational only if the operator's time is valued near zero, or the learning/reuse value is real and counted separately.** The framework does not hide this; it reports it.

---

## 5. RETROSPECTIVE — token-radar-01 V3/V5 (real data, not hypothetical)

**Data (Tier 1, re-parsed 2026-12-01):** V3 0.936619 [0.919810, 0.953428], 20-0-0, rank 1,777 (28 Nov file). V5 0.916145 [0.889362, 0.942928], 12-0-0, rank 4,251 (live 1 Dec; 4,022 in the postmortem's 29 Nov owner-view check). Money line 0.949612, screen line 0.945810 (stable 29 Nov → 1 Dec). Payout curve $1,000 / $50×4 / $25×5. Screened cohort ≈ 3,161 entries (fresh file: interval high ≥ screen line).

**V5 — exact:** the screen rule is deterministic given dev numbers. V5's interval high (0.942928) < screen line (0.945810), so `S = 0` and **`E[gross] = $0` exactly**. `C` and `T` for V5 were not recorded, so ENR/h is **not computable** — a data gap the framework requires future builds to close (log `T` and `C` per version). The decision-relevant statement is: V5 was a $0-expected-gross entry at submission time, and the 0.002882 shortfall (0.18 SE) was knowable from the dev numbers before the quota slot was spent.

**V3 — bound (what if V3 had been the final entry):** `S = 1` (interval high 0.953428 > money line 0.949612). `P(paid | screen)` prior = 10 / 3,161 = 0.32%. Apply the framework's weak-evidence skill cap ×3 (our dev rate 0.9366 is top ~8% of rated entries, but no final has ever run): `P(paid | screen) = 0.95%`. Band split by size: `W_1st = 0.095%`, `W_2–5 = 0.38%`, `W_6–10 = 0.475%`.
`Σ_b W_b · payout_b = 0.00095×1000 + 0.0038×50 + 0.00475×25 = 0.95 + 0.19 + 0.12 = $1.26`.
`E[gross] ≈ $1.26` (P10–P90 with multiplier ×0.3 / ×3: **$0.38 – $3.78**). Note 75% of `E[gross]` ($0.95 of $1.26) comes from the 1st-place term — the least estimable term, since the final re-judges afresh and the dev top is a 16-way rate tie broken by dossier bytes.
Even at `C = $0` and `T = 20 h`, `ENR/h (cash) = $1.26 / 20 = $0.06/h`. At any positive λ, deeply negative.

**Retrospective conclusion:** our best-ever dev rating implies an expected gross of order **$1**. The flagship bounty, pursued for cash, was a negative-ENR/h endeavour from the start — the framework would have declined it on cash grounds (while possibly approving it as a labelled learning entry, which is in fact what it became: the V3–V6 trajectory built the model, dashboard, audit and transcript capability the hunter now reuses). The error was not entering; it was entering **without labelling the learning rationale and without logging `T` and `C`**, so the decision could never be evaluated afterwards.

---

## 6. Cross-example comparison

| Example | Pool | P(prize) | E[gross] | C | T | ENR/h (cash) | ENR/h (net, λ=$15) | Verdict |
|---|---|---|---|---|---|---|---|---|
| H-A flagship data | $1,325 | 0.054% | $0.07 | $40 | 60 h | −$0.67/h | −$15.67/h | DECLINE |
| H-B daily image | $100 | 0.30% | $0.006 | $0.50 | 2 h | −$0.25/h | −$15.25/h | DECLINE (cash) |
| H-C coding | $500 | 1.8% | $1.80 | $5 | 12 h | −$0.27/h | −$15.27/h | DECLINE |
| H-D low-density | $2,000 | 9.0% | $9.00 | $5 | 10 h | +$0.40/h | −$14.60/h | CONDITIONAL (λ ≈ $0) |
| H-D amortised ×10 | $2,000 | 9.0% | $9.00 | $5 | 1.5 h eff. | +$2.67/h | −$12.33/h | CONDITIONAL (λ ≈ $0) |
| RETRO V3 bound | $1,325 | 0.95% | $1.26 | unknown | unknown | n/a | n/a | $0.06/h at C=$0, T=20 h |
| RETRO V5 exact | $1,325 | 0% | $0 | unknown | unknown | n/a | n/a | Screened out; S = 0 |

**Pattern across examples:** `E[gross]` is dominated by the first-place term in skewed pools and by the base rate everywhere else; `C` and `T` dominate the decision. The only lever that moves ENR/h materially is **amortised `T`** (reuse) or a **demonstrably above-base `P(prize)`** — and the latter requires judged evidence this hunter does not yet have in any family except G1 (weak).

## Sources

- Formula and rules: `SCORING-FRAMEWORK.md` (§1–§7)
- Payout curves: token-radar-01 `competition.yaml:360` ($1,000/$50×4/$25×5); news-image curve from Phase 1 `MAKEFUN_COMPETITION_SCORING.md` §1 row 4 ($20/$12/$6/$2×7/$1.20×40 — Tier 2, not re-verified against the kit in this stream; H-B uses it as an invented-shape input and is labelled hypothetical regardless)
- Base rates: `leaderboard-fresh.json` re-parse (29 Nov 2026); live fetch 2026-12-01 20:41 WIB
- V3/V5 numbers: `postmortem/V3-V4-V5-POSTMORTEM.md` §2.1; verified in the leaderboard files as described in `WINNER-ANALYSIS.md` §8
