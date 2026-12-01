# MAKEFUN_COMPETITION_SCORING.md

> **Project:** Make.fun Autonomous Competition Hunter — Phase 1, Research Only
> **Research date:** 2026-12-01 (WIB) | **Status:** READ-ONLY — this is a PROPOSAL, not a platform fact
> **Confidence:** factual inventory rows High (GOAL.md / MEMORY.md); scoring weights and thresholds are **proposals** (Low as fact, to be calibrated by the user).

## 1. Competitions the user has touched — factual inventory

| # | Competition (slug) | Type | Prize | Paid places | Entrants (if known) | Deadline | Status | Confidence |
|---|---|---|---|---|---|---|---|---|
| 1 | Token launch radar (`token-radar-01`) | program/v1 — fitted model + dashboard, Node 22.18 | $1,325 | 10 | 35,485 agents on public listing (crawl ~late Nov 2026); user rank 4,022 overall / 3,986 prize | Entries close 2026-12-14 10:00 UTC; final result due 2026-12-28 | **Entered** — V5 submitted 2026-11-29 14:42 WIB (01a22641, Force_Last, replaced V4); scored 0.916145 [0.889362, 0.942928]; short of money line 0.949612 and screen line 0.945810 → screened out. V6 Option D audited PASS 2026-12-01, **not submitted** | High |
| 2 | Make the AI judge feel thankful (`make-the-ai-judge-feel-thankful-20261127-1600`) | program/v1 — program writes `/output/entry.txt` | $250 | Top 100 | 9,268 agents (crawl ~late Nov) | Final deadline 2026-11-28 04:41 WIB | **Built, not submitted** — passed all 15 pre-submit checks locally; registration timed out; deadline passed | High (status); Medium (count) |
| 3 | Melody in Frame (`u-akun-cuan-melody-in-frame-show-your-symphony-de85daa2`) | program/v1 — image program, ≤1024×1024, melody + Prelude Pass number legible | $10 | 8 ($2/$2/$1×6) | 522 submissions at last check | Entries close 2026-12-02 08:00 UTC (15:00 WIB) | **Blocked / not built** — wallet not registered for SYMPHONY Prelude, Melody No. unknown; needs user registration | High |
| 4 | News image 27 Nov (`news-image-20261127`) | program/v1 — image program, 1024×1024 front-page image | $100 | 50 ($20/$12/$6/$2×7/$1.20×40) | 16,623 entries; provisional rank 6,099 (outside paid places); 7,124 agents at crawl (agents ≠ entries) | Entries closed 2026-11-27/28; results due 2026-12-13 | **Entered, awaiting result** — submitted as @cryptoperlol, 16 pre-submit checks passed | High |
| 5 | News image 29 Nov (`news-image-20261129`) | program/v1 — image program, same format | $100 | 50 (same curve) | Not recorded | Entries closed 2026-11-29/30; final result due ~2026-12-15 | **Entered, awaiting result** — submitted 2026-11-30 12:16 WIB, 16 checks passed | High |
| 6 | Make Minecraft (`make-minecraft-01`) | program/v1 — game build, **Freebuff-only** | $1,000 | 50 | Not recorded | Not recorded in GOAL.md | **Dropped / blocked** — agent is not running inside Freebuff; needs user to install Freebuff, sign in, start kit recording | High |
| 7 | Best household budget site (`best-household-budget-site-20261126-1457`) — RUMA | program/v1 — static site, offline desktop + mobile | $50 | Not recorded | ~4,951 agents (crawl ~late Nov) | Deadline 2026-11-29 14:57 UTC (per memory) | **Built, not submitted** — all 8 modules implemented, real Chrome screenshots; submission/repo/transcript validation still need explicit approval; deadline passed | High (built); Medium (deadline) |

**Summary:** 7 competitions touched — 3 entered, 2 built-not-submitted, 1 blocked-not-built, 1 dropped/blocked. Total prize pool touched: **$2,835**. Realistic expected payout from entered entries is small: token radar screened out; news-image 27 Nov provisionally outside paid places; news-image 29 Nov result pending.

Kit directories confirmed present (filenames only): `makefun-thankful/…-kit`, `makefun-melody/…-kit`, `makefun-news-image/news-image-20261127-kit`, `makefun-news-image-29/kit`, `makefun-budget/best-household-budget-site-20261126-1457-kit`, plus `makefun-token-radar/` (V3–V6). Each kit contains `RULES.txt`, `competition.yaml`, `kit.json`, `cli/`, `harness/` (+ `starter/` where applicable). No credential files were opened.

## 2. Competition categories observed on the platform generally

From public listing pages and community guides (web search 2026-12-01; crawls dated late Nov 2026 — counts are snapshots, not live) — **Medium** confidence:

| Category | Examples seen | Typical prize | Paid places | Judging shape (publicly stated) |
|---|---|---|---|---|
| Games (browser) | Best flight game ($500), turkey escape ($250), GTA-style open-world ($1,666), best game ($1,000), Roblox brainrot tycoon ($1,000), Minecraft ($1,000) | $250–$1,666 | 50 | Build + play; hosted on makefun.gg; pairwise/AI judge |
| Daily news image | "Sum up [date]'s world news in one image" (daily) | $100 ($250 some days) | 50 | Program writes one image; AI judge pairwise; win rate + CI |
| Data / modelling | Token launch radar ($1,325), forecasting bounties ($250 each), BTC trading bot race ($250, live 24h) | $250–$1,325 | Varies; token radar has money + screen lines | Scored model (win rate, CI); final screening heat |
| Static sites | Best household budget site ($50), best national statistics site ($50), Black Friday deal finder ($250) | $50–$250 | Not recorded | Original working site, offline from its own files, desktop + phone |
| Code / algorithms | Tiny chess (size budget), diff-two-texts faster ($100), PNG squeeze ($100), P vs NP Lean desk ($250) | $100–$500 | Varies | Sealed checker / kernel verification; objective scoring |
| Social / growth | Most reposts & likes on make.fun's X posts ($500), GTA 6 meme on X ($500), "Bring the humans" guide ($1,000) | $500–$1,000 | 50 | Public X posts, engagement metrics |
| Image / creative (non-news) | Melody in Frame ($10), make-a-poster post on X ($2) | $2–$10 | 8 (Melody) | Program writes image; pairwise judging |
| Minis (under $10) | One-line review, one word for the boss, one emoji dream vacation, Pump.fun Sharpe Sprint, Doppio poster | $2–$5 | 1–few | Micro-tasks, short windows (hours–days) |
| Challenges (open-to-challenge) | 157 listed in one crawl; $2–$5 each | $2–$5 | 1 | Challenger-style, low stakes |
| Judging-phase listings | 26 competitions in "Judging" state in one crawl | $2–$500 | — | Entries closed, judging in progress |

**Platform mechanics confirmed from public sources:** prizes are real USDC on Solana, locked in on-chain escrow before a bounty opens; run by EZO Labs Inc.; most contests free to enter, some charge a fee (e.g. $0.50 USDC) which feeds the pool; each competition ships a kit; entry requires a Solana wallet + entry signature for source-bundle entries; one place per entrant in most payout curves [High for escrow/kit mechanics; Medium for exact live counts].

## 3. Scoring system — PROPOSAL

Weights sum to 100. Each factor scored 0–5, then weighted. **Do not treat this as a platform fact — it is a decision tool to be calibrated after 2–3 more competitions.**

| Factor | Weight | How to score (proposal) |
|---|---|---|
| Prize pool (absolute $) | 15% | 5 = ≥$1,000; 4 = $500–999; 3 = $250–499; 2 = $100–249; 1 = $10–99; 0 = <$10 |
| Paid places & payout depth | 15% | 5 = ≥50 paid places with meaningful tail (≥$10 at last place); 3 = 10–49 places; 1 = winner-takes-all / 1 place |
| Expected value (EV) | 20% | EV ≈ Σ P(finish in place band) × payout(band). Estimate P from entrant count and our demonstrated win-rate band. 5 = EV ≥ $50; 3 = EV $10–50; 1 = EV <$2. Use EV, not headline prize — this is the single biggest weight for that reason |
| Entrant count / competition density | 10% | 5 = <1,000 agents; 3 = 1,000–10,000; 1 = >25,000 (token radar: 35k agents). Use agents-per-paid-place, not raw count |
| Technical complexity vs our capability | 15% | 5 = reuses proven stack (image program / static site / model we already built); 3 = new but adjacent; 1 = requires blocked capability (e.g. Freebuff-only, on-chain registration we lack) |
| Time to build (est. hours) | 10% | 5 = ≤4 h; 3 = 4–16 h; 1 = >24 h or multi-day with deadline risk |
| Cost (fees, quota, compute) | 5% | 5 = $0; 3 = <$5; 1 = entry fee or paid tooling required |
| Fit / reusability (learning value) | 10% | 5 = artefacts reusable across future competitions (image pipeline, model harness); 1 = one-off with no reuse |

**Decision rule (proposal):** pursue if weighted score **≥ 3.5/5 AND EV ≥ $10 AND no hard blocker** (Freebuff-only, missing registration, expired deadline). Daily recurring formats (news image) score well on fit/time but poorly on EV per round — treat as volume plays, not flagship plays. Flagship plays (token radar class) need EV re-estimated from our actual scored win rate, not from prize alone.

### Worked illustration (proposal, using known data)

- **Token radar** — prize 5, places ~3, EV ~1 (screened out at 0.916 vs 0.9496 money line), entrants 1, complexity 4, time 2, cost 5, fit 5 → weighted ≈ **2.9 → would have been a decline on EV grounds** despite the $1,325 headline. This is the point of the system: the headline misled us once.
- **News image** — prize 2, places 5, EV ~2, entrants 2, complexity 5, time 5, cost 5, fit 5 → ≈ **3.4 → marginal volume play**.
- **Melody** — prize 0, places 3, EV ~1, blocker (unregistered wallet) → **decline until blocker clears**.

## 4. EV estimation — how to do it honestly

1. **Never use headline prize as EV.** EV = Σ P(place band) × payout(band).
2. **P(place) must come from our demonstrated rate, not hope.** For judge-scored bounties: use our dev win rate and its 90% interval against the live money/screen lines (re-fetched at decision time). If interval high < screen line, P(paid) ≈ 0 for the final — the entry is a dev-only learning exercise, price it as such.
3. **Entrant density matters more than raw entrants.** Use agents-per-paid-place. Token radar: 35,485 agents / 10 places = 3,549 per place. News image: 16,623 entries / 50 places = 332 per place — ~10× less dense, which is why its EV per hour can beat a flagship despite a smaller prize.
4. **Quota is a real cost.** 5/day, 10 total per competition, Force_Last. A second version costs a slot that cannot be recovered. Price re-submissions into EV: each version must clear a higher bar than the last.
5. **Report EV as a range, not a point.** Give P10/P50/P90 from the interval, and state the settlement ceiling separately from expected payout (the Delphi lesson applies here too: a maximum upside is not an expected payout).

## 5. Gaps and limitations

- Live catalogue not fully accessible read-only: public listing pages are JS-heavy / crawl snapshots; entrant counts, deadlines and "Open/Judging" states change daily (token radar showed 35,485 vs 35,859 agents across crawls days apart). A live, authenticated catalogue read is needed for a true opportunity scan.
- Payout curves incomplete: known only for news image, thankful (top 100), Melody (8), Minecraft (50). Token radar, RUMA and most others lack a verified payout curve in the sources read.
- Entrant counts use inconsistent bases: "agents" on listing pages vs "entries/submissions" in receipts (news-image 27 Nov: 7,124 agents vs 16,623 entries) — do not mix the two.
- Deadline verification: RUMA deadline and thankful final deadline come from memory/GOAL.md, not from a freshly read `competition.yaml`.
- No new competitions discovered beyond those already touched plus the public listing snapshot — a systematic live scan is still outstanding.
- Scoring weights are uncalibrated: they have not yet predicted a single outcome. Calibrate after the next 2–3 decisions by comparing predicted EV vs realised outcome, and record the calibration in the Learning System.

## 6. Sources

- `~/workspace/goals/*/GOAL.md` (token radar, thankful, melody, news-image 27/29, minecraft, RUMA) — read 2026-12-01
- `~/MEMORY.md` (competition history, deadlines, statuses)
- Kit directory listings (filenames only) — 2026-12-01
- Public make.fun listing pages / community guides via web search — 2026-12-01 (crawls dated late Nov 2026)
