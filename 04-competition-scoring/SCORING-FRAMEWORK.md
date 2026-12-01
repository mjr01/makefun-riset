# Competition-Selection Framework — Expected Net Return per Hour (ENR/h)

> **Project:** Make.fun Autonomous Competition Hunter — Phase 1.5 Independent Research Audit, Stream 2
> **Research date:** 2026-12-01 (WIB) | **Status:** Phase 1.5 revised edition — replaces Phase 1's scoring proposal (`MAKEFUN_COMPETITION_SCORING.md` §3–§4)
> **Purpose:** decide *which* make.fun competition to enter, and whether to enter at all, on expected net return per hour of work — not on headline prize, and not on an uncalibrated 0–5 weighted score.

## Summary

Phase 1's scoring system (weighted 0–5 factors, pursue if ≥ 3.5/5 AND EV ≥ $10, hard blockers) is **retired by this document**, for four reasons detailed in §8: its weights are uncalibrated guesses; it triple-counts money (prize + places + EV); its $10 EV floor and 3.5 threshold have no derivation; and its worked illustrations assert EV scores without computing any probability. The replacement is a single transparent formula — **Expected Net Return per Hour (ENR/h)** — with every variable defined, every assumption stated, separate calibration per competition family, and an explicit honesty check: with the base rates actually observed on this platform, **almost no bounty clears a $15/hour shadow rate on cash EV alone**. The framework therefore reports cash ENR/h, labour-adjusted ENR/h, and learning/reuse value as three separate numbers that must never be folded together silently.

## 1. The formula

### 1.1 Definitions

For one competition, one planned entry (one version; multi-version plans are handled in §5):

| Symbol | Meaning | How to estimate it |
|---|---|---|
| `R` | Total prize pool (US dollars) | From `competition.yaml` (`reward_usd`) or the competition page. Tier 1. |
| `payout_b` | Prize for a place in band `b` (bands: 1st; 2–5; 6–10; 11–50; … as the curve dictates) | From the kit's payout section. **Must be read, not assumed.** Token-radar-01: $1,000 / $50×4 / $25×5 (see §8.1 — Phase 1 missed this). If the curve is not in the kit, the competition is **unscorable** until the page is read. |
| `A` | P(acceptance) — the entry passes every pre-judge gate and has no unresolved blocker | 1.0 only if all gates have been passed locally (validity scorer, transcript checks, registration, no Freebuff-only / missing-credential blocker). Otherwise estimate from the specific failing gate; a known hard blocker ⇒ `A = 0`. |
| `S` | P(reaches the paid-deciding stage \| accepted) | Family-specific (§4). For pairwise-judged bounties with a screen: P(interval high ≥ screen line). For blind-round bounties: P(final seats). For sealed-checker bounties: P(checker pass) — usually ≈ `A`, do not double-count. |
| `W_b` | P(finishes in band `b` \| reaches deciding stage) | Family-specific (§4). Σ`W_b` over paid bands = P(paid \| deciding stage). |
| `E[gross]` | Expected gross prize | `A · S · Σ_b W_b · payout_b` |
| `P(prize)` | Probability of receiving any prize | `A · S · Σ_b W_b` |
| `C` | Direct cash costs (USD) | Entry fee + API/compute/model cost + tooling + chain fees. Metered, not guessed: read from prior usage rows where available. |
| `T` | Expected total labour hours | `T_research + T_build + T_test/audit + T_submit`, **including expected rework**. Report P50 and a range; never a single optimistic number. |
| `λ` | Shadow value of one operator hour (USD/h) | Set by the user. Default reporting: λ = $0 (cash-only view) **plus** sensitivity at λ ∈ {$5, $15, $25}/h. Never hide λ inside the EV. |
| `L` | Learning / reuse value (USD, optional) | User-assessed value of artefacts reusable in future competitions (pipeline, harness, model code). Reported **separately**, capped, and never added to `E[gross]`. |

### 1.2 The formula

```
E[gross]  = A · S · Σ_b ( W_b · payout_b )
P(prize)  = A · S · Σ_b W_b

ENR/h (cash)        = ( E[gross] − C ) / T
ENR/h (net, λ)      = ( E[gross] − C − λ·T ) / T  =  ENR/h (cash) − λ
ENR/h (with learning) = ( E[gross] − C + L ) / T        ← report only beside the cash figure, never instead of it
```

### 1.3 What the formula deliberately does NOT do

- **No single number hides a judgement.** Cash EV, labour cost, and learning value stay separate. An entry can be cash-negative and still be worth doing as a learning entry — but only if it is *labelled* a learning entry with a capped learning budget (§6).
- **No universal win-probability model.** `S` and `W_b` are calibrated **per family** (§4). A data-dashboard bouty's P(paid) tells you nothing about an image bouty's P(paid).
- **No point estimate without an interval.** Every ENR/h is reported at P10 / P50 / P90 of `P(prize)` (sensitivity in §7). A point ENR/h with no interval is a rejected output of this framework.
- **No headline-prize reasoning.** `R` enters only through the payout curve. A $1,325 pool whose first prize is $1,000 and whose 2nd–10th pay $25–$50 is a *winner-takes-all* bounty for EV purposes (§8.1).

## 2. Variable-by-variable guidance

### 2.1 `A` — acceptance probability

`A` is a product of independent gate probabilities only when the gates are independent; in practice estimate it as the *minimum* across gates (the binding constraint dominates):

- Validity gate (sealed scorer): 0 or 1 after a local `check` run. Before the check exists, use the base rate of valid entries in the family if known (token-radar-01: 21,964/22,402 = 98.0% valid in the fresh file — but that is the *field's* rate, not ours; use 0.9 until our own check passes).
- Transcript gate (16 transcript-phase checks for token-radar-01 per the live requirements, 2026-12-01 — Phase 1's "9 checks" were a subset): 0 or 1 after a local bundle check. V5's history (31.4% vs 30% `thinking_reproduces` bar) shows this gate is *thin* — never assume 1.0 without a check.
- Registration / blocker gates: 0 if the blocker cannot be cleared before the deadline (e.g. Melody: wallet not registered for SYMPHONY Prelude, Melody No. unknown ⇒ `A = 0` until the user registers; Minecraft: Freebuff-only and no Freebuff ⇒ `A = 0`).
- **Rule:** any hard blocker sets `A = 0` and the competition is rejected without further arithmetic.

### 2.2 `S` — reaching the deciding stage

- **Pairwise-judged, dev+final (token-radar class):** the screen rule is deterministic given the dev numbers: the entry passes iff its interval high ≥ the 40th-best low. So `S` is *not* a coin flip — it is a function of our dev rate and its interval against the *live* lines. Estimate it as P(our dev interval high ≥ live screen line), using our dev rate ± SE and the live line re-fetched at decision time. V5's numbers give `S = 0` exactly (high 0.942928 < line 0.945810). V3's numbers give `S = 1` (high 0.953428 > line 0.949612). For an *unbuilt* entry, `S` is the probability our build lands above the line — use the family base rate (§4.1) shrunk toward our demonstrated percentile.
- **Blind-round (Melody / Thankful / News Image class):** `S` = P(final seats). Seats are per-kit (Melody top 500 entrants; Thankful top 400; News Image playoff top 52). With no own judged history in the family, use the field base rate (seats / entries) as the prior.
- **Sealed-checker / objective (coding class):** there is usually no screen; the checker *is* the deciding stage, so `S = 1` given acceptance and `W_b` carries all the probability. Do not invent a screen.
- **Final-heat re-judging:** for pairwise bounties the final judges every final entry afresh. A dev rate is therefore a *noisy predictor* of final placement, not a placement. `W_b` must be discounted for this: never set `W_1st` from the dev rank alone.

### 2.3 `W_b` — placement within the deciding stage

- Use the **field base rate as the prior**: `W_paid` prior = paid places / deciding-stage entrants. For token-radar-01: 10 / ~3,161 screened ≈ 0.32%.
- Apply a **skill multiplier only with evidence**: our demonstrated percentile in *that family*. Evidence = judged entries in the family. Multiplier caps: ×3 with weak evidence (1–2 judged entries), ×10 with strong evidence (≥5 judged entries, consistent top-decile). **No evidence ⇒ multiplier 1.**
- Within paid bands, do not assume uniform placement: for a skewed curve (token radar: 1st = 75.5% of pool), `W_1st` dominates `E[gross]` and must be estimated separately from `W_2–10`. A neutral prior spreads `W_paid` across bands in proportion to band sizes; a skill-adjusted prior tilts toward the top band only if our dev rate is in the top decile of the *screened* cohort, with the tilt stated.
- **House-bot withholding:** a house bot finishing in a paid place holds that place and its prize is not awarded (`competition.yaml:282`). If house bots are present in the family, reduce `Σ_b W_b · payout_b` by the expected withheld share (or state it as an unmodelled deduction). Phase 1 never mentioned this.

### 2.4 `C` — direct costs

- Entry fees (some competitions charge, e.g. $0.50 USDC — feeds the pool).
- Model/API/compute: metered from usage rows. Token-radar V3–V5 build costs were **not recorded per version** in a usable form — this is a data gap the framework requires future builds to close (log `C` per version, always).
- Chain fees (claim transactions, wallet operations).
- **Quota is not a cash cost but a slot cost** — handled in §5, not in `C`.

### 2.5 `T` — labour hours

- Estimate each phase separately and sum; include expected rework (audit → remediation cycles: V6 R1–R5 took ~25 minutes of coordinator time plus agent time, but the *build* phases took days — use actuals where they exist).
- **Token-radar actuals are missing:** no per-version hour log exists for V3/V4/V5. The framework cannot be back-tested on our own flagship until time is logged. This is a HIGH-priority process fix (§9), not a framework parameter.
- For recurring formats (daily news image), `T` is the *marginal* time per round after the pipeline exists, and the pipeline build time is amortised across rounds (§7.4).

### 2.6 `λ` — shadow hourly rate

- The user sets λ. The framework's job is to show the answer *as a function of λ*, not to pick λ.
- Default sensitivity grid: λ ∈ {$0, $5, $15, $25}/h. At λ = $15/h, a 20-hour build must clear $300 of expected gross before it breaks even — which, per §4, almost no observed bounty does. That is the framework working as intended: it should say "no" most of the time.

## 3. Decision rule

**PURSUE** a competition (for one planned version) only if **all** of the following hold:

1. **No hard blocker:** `A > 0` (no uncleared registration, capability, or deadline blocker).
2. **Positive cash EV:** `E[gross] > C` at P50 of `P(prize)`.
3. **Labour clears the user's bar:** `ENR/h (net, λ_user) ≥ 0`, OR the entry is explicitly classified as a **learning entry** (§6) with a capped learning budget.
4. **Non-trivial chance:** `P(prize) ≥ 5%` at P50, OR learning-entry classification. (A 0.3% shot at $1,000 is a lottery ticket, not a plan.)
5. **Quota feasible:** versions needed `k ≤ slots remaining − reserve`, where reserve ≥ 1 (2 for flagship builds). See §5.
6. **Deadline feasible:** expected completion (P50 `T`, plus audit/remediation buffer) leaves ≥ 20% of the remaining window unused, or a stated smaller buffer the user accepts explicitly.
7. **Best alternative:** its `ENR/h (net, λ_user)` is the highest among the candidates considered in the same decision round. A positive ENR/h that loses to a better use of the same hours is still a decline.

**DECLINE** if any of 1–6 fails. **DEFER** (do not decline permanently) if the failure is a clearable blocker with a known unblock action and owner (e.g. Melody: user registers for Prelude).

**LEARNING ENTRY** (exception to rules 3–4): an entry pursued primarily for reusable artefacts or family calibration. Requirements: (a) labelled as such *before* building; (b) a capped learning budget in hours and cash, stated in advance; (c) `L` estimated in advance and recorded after; (d) at most one learning entry per family per month unless the user approves more. A learning entry that quietly becomes a flagship is a process failure.

## 4. Calibration groups (separate — no universal model)

Historical data is **insufficient to calibrate `P(win)` in every group**. The table below states what exists, what the prior is, and what is honestly unknown. Base rates are computed from the 29 Nov 2026 fresh leaderboard file for token-radar-01 and from Phase 1's inventory (which itself cites crawls — Tier 2/3) elsewhere.

| # | Family | Judging shape | Own judged entries | Field base rate P(paid) | Prior for a new entry | Calibration status |
|---|---|---|---|---|---|---|
| G1 | Data / intelligence (pairwise judge, dev + final screen) | Pairwise BT win rate, 90% CI, screen at 4× last paid place | 3 (V3/V4/V5, token-radar-01); 1/3 reached money line, 0/3 reached a paid place — **final never run, so P(win) is entirely unobserved** | 10 / 21,959 rated = 0.046% (dev); 10 / 3,161 screened = 0.32% (conditional on passing screen) | `S` from our dev interval vs live lines; `W_paid` prior 0.32% conditional on screen, skill multiplier ≤ ×3 (weak evidence) | **Weak.** n=3 dev ratings, n=0 finals. `S` is estimable; `W_b` is a prior, not a measurement. |
| G2 | Image / visual, program-written (news image, Melody) | Blind rounds, top-N seats, pairwise judge | 1 resolved (news-image 27 Nov: provisional rank 6,099 / 16,623, outside 50 paid), 1 pending (29 Nov) | News image: 50 / 16,623 = 0.30%; Melody: 8 / 522 = 1.5% | Field base rate, multiplier 1 (no evidence of above-base skill) | **None.** n=1 resolved entry. Any skill multiplier is speculation. |
| G3 | Coding / technical tools (sealed checker, objective scoring) | Sealed checker / kernel verification | 0 | Unknown — no own entries, no saved leaderboard | **Unscorable** until a payout curve and an entrant count are read from the kit/page | **None.** Do not assign a probability. |
| G4 | Static sites (offline site, desktop + mobile) | Rubric judge (presumed pairwise; verify per kit) | 0 (RUMA built, never submitted, deadline passed) | Unknown | **Unscorable** until kit is read | **None.** RUMA's build cost is sunk; it calibrates `T`, not `P(win)`. |
| G5 | Games (browser build, Freebuff-gated or hosted) | Build + play / judge | 0 (Minecraft dropped — Freebuff-only) | Unknown | **Unscorable**; `A = 0` while the Freebuff blocker stands | **None.** |
| G6 | Social / growth, minis, challenges | Engagement metrics / micro-tasks | 0 | Unknown | **Unscorable** | **None.** |

**Rules for uncalibrated groups:** use the field base rate as the prior, multiplier exactly 1, and report the P10–P90 interval spanning at least an order of magnitude in `P(prize)`. If even the field base rate is unknown (no entrant count, no payout curve), the competition is **unscorable** — the decision is "do not pursue until the kit/page is read", not "assume average".

### 4.1 G1 worked priors (token-radar-01, 29 Nov 2026 fresh file)

These are the only calibrated numbers in the framework; all are Tier 1 (re-parsed leaderboard):

- P(a random rated entry's interval **low** ≥ money line 0.949612) = 16/21,959 = **0.073%**
- P(a random rated entry's interval **high** ≥ money line) = 2,461/21,959 = **11.2%**
- P(a random rated entry's interval **high** ≥ screen line 0.945810) = 3,161/21,959 = **14.4%**
- P(a random rated entry's point rate ≥ 0.962052, i.e. rank-10 rate) = 16/21,959 = **0.073%**
- Only 3,016/21,959 (13.7%) of rated entries reached scrutiny (20 games).

Own-history adjustment for G1: our three dev ratings (0.9366 / 0.9053 / 0.9161) sit at percentiles ~92nd / ~75th / ~81st of rated entries (ranks 1,777 / 5,371 / 4,022 of 21,959). That justifies a skill multiplier on `S` (reaching the screen) but **not** on `W_b` (winning the final), because no final has ever run on this judge and our final-stage performance is unobserved. The framework caps the `W_b` multiplier at ×3 for G1 until a final is observed.

## 5. Quota risk

Token-radar-01's kit states **5 submissions/day, 10 total, Force_Last** (Phase 1; also `submission_rule: Force_Last` in the leaderboard JSON). **Cross-stream reconciliation (coordinator, 2026-12-01):** the "10 total vs 40" conflict is resolved. The 40 is the platform-wide per-account entry cap (`max_entries_per_account: 40` in the live requirements `quota` object, read directly 2026-12-01 — see `../../09-audit/EVIDENCE-REGISTER.md`, S1-P15, and coordinator verification C-01); the 10 is token-radar-01's per-competition total. Both are real, at different levels. Plan on 10 total for token-radar-01. "Slots remaining" must still be read from the account's live submission record at decision time, not assumed (V3/V4 were superseded under Force_Last, so a count derived from the 10-total rule alone is not a remaining-slots figure).

Quota rules in the framework:

1. **Slots are a scarce input.** Each version consumes one slot permanently (Force_Last also *replaces* the previous version — a re-submission destroys the old entry's standing).
2. **Reserve:** never plan to use the last slot on a version; reserve ≥ 1 slot (2 for flagships) for post-audit fixes.
3. **Versions needed (`k`):** estimate how many versions the build plan needs to reach its target quality (token-radar history: 3 versions to reach 0.9161, still short of the screen). Require `k ≤ slots remaining − reserve` or the plan is infeasible.
4. **Slot shadow price:** if slots bind across competitions (they are per-competition, so they bind only within a competition's version plan), the cost of a version is the foregone value of the *next-best version* of the same entry. Report "slots required / slots remaining" alongside ENR/h; do not fold a made-up dollar price into `C`.
5. **Never spend a slot on a cosmetic change or to hide a bad metric** (retained from Phase 1's submission strategy — it was right).

## 6. Opportunity cost and the learning-entry exception

- The framework compares candidates **against each other** (decision rule 7), not against zero. The best alternative is usually "do the highest-ENR/h competition" or "do nothing (λ = value of leisure/rest)".
- `L` (learning/reuse value) is assessed by the user in dollars, capped at the *replacement cost* of the artefact (what it would cost to build the reusable piece standalone), and recorded after the fact against the advance estimate. If realised `L` repeatedly falls short of estimated `L`, the cap is cut.
- **The honest headline:** at λ = $15/h, with the base rates in §4, no observed make.fun bounty clears the bar on cash EV alone (see worked examples). Participation is therefore rational only if (a) λ is genuinely low (the operator's time has low alternative value), (b) `L` is real and reusable, or (c) `P(prize)` is demonstrably far above the field base rate. The framework's job is to make that choice explicit, not to manufacture a positive number.

## 7. Sensitivity analysis (required for every evaluation)

Every ENR/h evaluation must include this table (values illustrative — see EXAMPLE-CALCULATIONS.md for worked cases):

| Varied input | Low case | Base case | High case |
|---|---|---|---|
| `P(prize)` | × 0.5 | × 1.0 | × 2.0 (cap at 1.0) |
| `T` (hours) | × 0.5 | × 1.0 | × 1.5 (and × 2.0 for flagship builds) |
| `C` | −50% | as estimated | +100% |
| `λ` | $0 | $5 | $15, $25 |

Report `ENR/h (cash)` and `ENR/h (net, λ)` at P10 / P50 / P90 of `P(prize)`. **Decision guidance:** pursue only if the P50 case passes the decision rule *and* the P10 case is not catastrophic (cash loss > 3× the P50 expected gross, or a blown deadline). If the decision flips between P10 and P90, the competition is **marginal** — say so, do not round it to a yes.

### 7.1 Breakeven formulae (useful at the decision table)

- Breakeven `P(prize)` for cash: `P* = C / (A · S · payout_mean_paid)`, where `payout_mean_paid = Σ_b (W_b/ΣW_b) · payout_b`.
- Breakeven `P(prize)` for labour at shadow rate λ: `P* = (C + λ·T) / (A · S · payout_mean_paid)`.
- Breakeven `T` (max hours worth spending): `T* = (E[gross] − C) / λ` (for λ > 0).

If `P*` exceeds any plausible skill-adjusted probability (e.g. > 10× the field base rate), the competition is rejected on arithmetic, not on judgement.

## 8. What Phase 1 got wrong (summary — detail in ../../09-audit/PHASE-1-AUDIT-MATRIX.md)

### 8.1 The token-radar payout curve was in the kit and was missed (HIGH)

Phase 1's scoring doc §5 states the token-radar payout curve is unverified ("Token radar, RUMA and most others lack a verified payout curve in the sources read"). It is in `competition.yaml:360`:

> "Rewards: $1,000 for 1st place, $50 for 2nd place, $50 for 3rd place, $50 for 4th place, $50 for 5th place and $25 each for 6th to 10th place, one place per entrant"

$1,000 + 4×$50 + 5×$25 = $1,325 ✓. **Consequence:** 1st place is 75.5% of the pool. `E[gross]` is dominated by `W_1st`, and `W_1st` is the least estimable term (no final has run; the final re-judges afresh; the top of the dev board is a 16-way tie on rate broken by dossier bytes). Any EV that treats "top 10" as a uniform band overstates `E[gross]` by an order of magnitude. Phase 1's worked illustration (token radar EV ~1) never computed `W_b` at all.

### 8.2 The 3.5/5 threshold and $10 EV floor are arbitrary (HIGH)

Neither number is derived from any data, model, or user-stated preference. The weighted score also **triple-counts money** (prize pool 15% + paid places 15% + EV 20% all load on the same dollars) and mixes ordinal 0–5 bins with a cardinal EV gate, so the score has no interpretable unit. A competition can score 3.4 and be cash-negative (news image — see EXAMPLE-CALCULATIONS.md H-B) or score 2.9 and be the best available use of the hours. The threshold is retired, not recalibrated: there is no data to calibrate it *from* (zero realised payouts in our history).

### 8.3 The EV method was a step function, not a probability (HIGH)

Phase 1 §4 step 2: "If interval high < screen line, P(paid) ≈ 0 for the final". The screen rule is deterministic given dev numbers, so for a *judged* entry that statement is correct — but for an *unbuilt* entry `P(paid)` is a smooth function of where our build is likely to land, and the final re-judges afresh, so even a screened-in entry's `P(paid)` is not 1. Phase 1's method gives no way to price an unbuilt entry, which is the actual decision the framework exists for.

### 8.4 Entrant-density arithmetic mixed bases (MEDIUM)

Phase 1 §4 step 3: "Token radar: 35,485 agents / 10 places = 3,549 per place". The 35,485 figure is a crawl count of *agents on the public listing*; the leaderboard counts *entries* (22,402) and *rated entries* (21,959). The correct density for P(paid) purposes is rated entries per paid place: 21,959/10 ≈ **2,196**, and the correct base rate is 10/21,959 = 0.046%, not 1/3,549 = 0.028%. Phase 1 §5 itself flags the agents-vs-entries inconsistency — then uses the agents figure in the worked step anyway.

### 8.5 The news-image "marginal volume play" verdict is not supported by any EV arithmetic (MEDIUM)

Phase 1 scores news image ≈ 3.4 ("marginal volume play"). Computed honestly: 50 paid places / 16,623 entries = 0.30% base rate; mean payout $100/50 = $2.00; `E[gross]` for a base-rate entry = **$0.006**. Even at 10× base-rate skill, $0.06 — against any positive build time and any positive cost. The 3.4 score is an artefact of the 0–5 bins (places=5, complexity=5, time=5, cost=5, fit=5 swamp EV=2). The framework's verdict on news image as a *cash* play is DECLINE; as a *learning/reuse* play it can only pass under §6 with a stated learning budget and near-zero marginal time (see EXAMPLE-CALCULATIONS.md H-B).

### 8.6 House-bot withholding and quota conflicts were omitted (MEDIUM / INFORMATIONAL)

- A house bot in a paid place takes that prize out of the pool (`competition.yaml:282`) — an unmodelled deduction from `E[gross]`.
- The 5/day / 10-total quota was once contradicted by a reported 2026-11-30 API figure of 40 total. **Resolved in Phase 1.5 by the coordinator:** the 40 is the platform-wide per-account entry cap (`max_entries_per_account: 40`, live requirements, 2026-12-01); the 10 is token-radar-01's per-competition total. The framework parameterises quota (§5) instead of assuming it.

## 9. Process requirements (so the framework can be calibrated later)

1. **Log `T` and `C` per version, always.** Hours per phase, API/model cost from usage rows. Without this the framework can never be back-tested — this is currently the case for V3/V4/V5.
2. **Record the decision inputs at decision time:** live money/screen lines, entrant count, payout curve, slots remaining, and the ENR/h table. Store with the entry's receipt.
3. **After each judged entry, update the family's calibration:** realised `A`, `S`, placement band, and realised gross vs predicted `E[gross]`. Track calibration error, not just outcomes.
4. **Re-fetch live lines at decision time.** The 29 Nov → 1 Dec lines happened to be stable; do not assume stability.
5. **Review λ with the user** whenever a decision is close at λ = $15/h but clear at λ = $0 — that gap is a question about the value of the user's time, not about the competition.

## 10. Sources

- `~/workspace/makefun-token-radar/token-radar-01-kit/competition.yaml:145` (reward_usd 1325), `:268` (byte-identical rule), `:282` (house-bot withholding), `:360` (payout curve)
- `~/workspace/makefun-token-radar/token-radar-01-kit/RULES.txt:78`
- `~/workspace/makefun-token-radar/leaderboard-fresh.json` (29 Nov 2026; re-parsed 2026-12-01) — base rates in §4.1
- Live leaderboard fetch 2026-12-01 20:41 WIB — lines stable, V5 rank 4,251
- `~/workspace/makefun-hunter/MAKEFUN_COMPETITION_SCORING.md` (Phase 1 proposal under audit), `MAKEFUN_JUDGING_INTELLIGENCE.md` (screen/dev mechanics), `MAKEFUN_SUBMISSION_STRATEGY.md` (quota reserve rule retained)
- `~/workspace/makefun-token-radar/postmortem/V3-V4-V5-POSTMORTEM.md` (§2, §8 — z-scores, gate mechanics)

## Related documents

- `03-winner-analysis/WINNER-ANALYSIS.md` — corrected winner analysis; §4 base rates are this framework's G1 calibration priors
- `04-competition-scoring/EXAMPLE-CALCULATIONS.md` — hypothetical worked examples H-A…H-D + retrospective token-radar bound
- `../../09-audit/PHASE-1-AUDIT-MATRIX.md`, `../../09-audit/EVIDENCE-REGISTER.md`, `../../09-audit/UNRESOLVED-QUESTIONS.md`
