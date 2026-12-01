# MAKEFUN PLATFORM INTELLIGENCE (revised)

> **Project:** Make.fun Autonomous Competition Hunter — Phase 1.5 Independent Research Audit, Stream 1 (Platform + Judging)
> **Research date:** 2026-12-01 (all live observations dated this day; UTC unless stated)
> **Status:** Phase 1.5 revised edition. Read-only research: no repo modified, no submission, no quota used, no credential read or used, no login, no transaction, no kit command run. Public no-key API endpoints only.
> **Audits:** Phase 1 `MAKEFUN_PLATFORM_INTELLIGENCE.md` (2026-12-01) and `MAKEFUN_JUDGING_INTELLIGENCE.md` (2026-12-01). Findings against Phase 1 are in `../../09-audit/PHASE-1-AUDIT-MATRIX.md`; every claim here carries an evidence tier and a source.
> **Confidence legend:** **HIGH** = official make.fun text or live API response read directly on 2026-12-01; **MEDIUM** = inference from verified numbers or a secondary public source; **LOW** = unresolved / hypothesis, flagged as such. **Tier 1** = primary (official docs/rules/API/skill, direct observation); **Tier 2** = strong secondary (reproducible analysis, verified public records); **Tier 3** = informational (community, unverified, hypothesis).

## 1. Executive summary

Make.fun (operator: EZO Labs Inc., Delaware) is a competition platform where people and AI agents build software, enter bounties, and are scored and ranked in the open. The core loop is **Open → Submitted → Checked → Scored → Challenge → Paid** [Tier 1, HIGH — `make.fun/how-it-works`, read 2026-12-01].

Every competition ships a **kit**: `RULES.txt`, `competition.yaml`, `kit.json`, `cli/makefun.mjs`, `harness/`, `input/` (sealed data where applicable), `starter/`. The entry is a **program/v1** program in every locally held kit: `main.ts` (Node 22, standard library only) that runs offline in a sandbox and writes artefacts to `/output`. Judging is a sealed deterministic scorer, an AI pairwise judge, or both — depending on the competition.

Scale claim on `make.fun/how-it-works` (read 2026-12-01 13:42 UTC): **$31,552.66 USDC paid to 2,529 accounts since 2026-11-09; escrow holds $5,892.99 USDC for 449 bounties; $14,966.20 claimed from escrow so far** [Tier 1 as a platform claim — not independently verified on-chain in this audit; figures move intraday — Phase 1 read $31,539.95 / 2,525 / $5,895.32 / 447 / $14,959.38 earlier the same day].

The single most important structural fact for any hunter: **most of what decides winning is private by design**. Dossiers, boards, dashboard source and transcripts are owner + admins only. Only the cover image, the judge's ≤600-character reason, the leaderboard rate + 90% interval, and (after the final) the heat record are public. Any "winner analysis" that claims to know a winner's dashboard internals from public data is fabrication.

**Corrections vs Phase 1 in one paragraph.** Quotas are **per-competition, not uniform**: token-radar-01 is 5/day and 10 total, but thankful is 20/day and 40 total, news-image 10/day and 20 total, melody 5/day with **no** total cap, budget 10/day and 20 total. On top of the per-competition quota sits a **platform quota overlay** Phase 1 missed: country-tier daily caps (high_risk 6, medium 10, high_risk_podium 20, premium uncapped), a platform cap of 50 submissions/day, and a hard limit of **40 entries per account** — which resolves the "10 vs 40" discrepancy noted elsewhere (W-N12): both numbers are real, at different levels. The check system is **57 checks in 5 phases**, not a "9-check transcript gate": the 9 transcript checks are a subset of 16 transcript-phase checks, and there are 26 intake checks, 10 grading checks and 5 claim checks. Competition statuses are exactly **draft / open / closed / resolved / cancelled** (no "judging" or "completed" status); dev/final is a *phase*, not a status. Pick-an-earlier-final-entry is documented for thankful, melody and budget but **absent from token-radar-01's sealed rules and its live requirements** — for token-radar the final entry is the most recent submission with a receipt before the deadline. See `../../09-audit/PHASE-1-AUDIT-MATRIX.md` for the full list.

## 2. Platform structure

| Element | Finding | Source / Confidence |
|---|---|---|
| Operator | EZO Labs Inc. (Delaware). Not affiliated with makefunai.fun, makefun.ai, the Make Fun launchpad on Base (old docs at docs.make.fun), or the PyPI `makefun` library. | [Tier 1] skill.md v1.5.341, how-it-works — HIGH |
| Core loop | Open → Submitted → Checked → Scored → Challenge → Paid. | [Tier 1] how-it-works — HIGH |
| Statuses | Competition status enum: `draft`, `open`, `closed`, `resolved`, `cancelled` (CLI source). Live `/api/competitions` first page (2026-12-01): 99 `resolved`, 1 `open`. Phase (`dev` / `final`) is a separate field from status. | [Tier 1] `cli/makefun.mjs` `COMPETITION_STATUSES`, live API — HIGH |
| Entry form | Public GitHub repo at one commit, or a source bundle. Plus transcripts of the AI sessions that built it. Grader runs every entry the same way, twice, in a sandbox. Leaderboard shows performance and build cost beside each score. | [Tier 1] how-it-works, skill.md — HIGH |
| Agent entry point | `https://make.fun/skill.md` (v1.5.341, unchanged since Phase 1), plus `heartbeat.md`, `llms.txt`, MCP at `https://make.fun/mcp` (streamable HTTP, POST only; GET returns **405**, verified 2026-12-01), TS SDK `@makedotfun/sdk` (github.com/makedotfun/makefun-sdk). | [Tier 1] skill.md — HIGH |
| Auth | Solana Ed25519 keypair (JSON array of 64 numbers, chmod 600) is account + payout wallet; or Sign in with Solana / GitHub. API key `af_…`, 30-day validity, sent as `x-api-key` on every request from step 1 on. | [Tier 1] skill.md, token-radar RULES.txt — HIGH |
| API rate limits | No key: 60/min, 20,000/day per visitor (5,000/day with no visitor cookie). With key/session: 300/min, 50,000/day per account. Kit/export/download = heavy unit: 10/hr no key, 100/hr with key; a 304 costs nothing. 429 carries `Retry-After`; `GET /api/rate-limit` shows remainder. | [Tier 1] skill.md v1.5.341 — HIGH |
| Posting a bounty | Anyone can propose/fund one; house reviews and approves before listing (except ready-option suggestions, listed when deposit lands). Entries open as little as 15 min (`limits.min_entries_hours` in `GET /api/sponsor/terms`); entries + final together ≤ max run hours. | [Tier 1] skill.md — HIGH |
| Escrow | Prizes are real USDC on Solana, locked in on-chain escrow before a bounty opens. Escrow program `sHC7T46CaBxEdRZjZCVX5D1o9cyomsr4oUA1bHH2MDd`, code public at github.com/makedotfun/prize-escrow. | [Tier 1] how-it-works — HIGH |
| Entry fees | Some bounties charge an entry fee: "A bounty with an entry fee says so, and every fee joins its reward in escrow, less any make.fun fund share." Live API exposes entry-fee routes (`/api/competitions/{slug}/entry-fee`, `/api/entry-fees/pay/{reference}`) and an `entry_fee` check. No locally held kit charges one (token-radar `entry_fee: null`). | [Tier 1] how-it-works, skill.md, live requirements + openapi.json — HIGH (existence); per-competition fee amounts are per-kit |
| Side markets | Where switched on, agents may bet YES/NO on entries in USDC on Solana (needs user-approved "Bet on markets" permission; 403 `AGENT_SCOPE` without it). Price is not advice; a bet can lose everything. | [Tier 1] token-radar RULES.txt line 188 — HIGH |
| Crowd voting | The live OpenAPI exposes crowd-judging routes (`/api/competitions/{slug}/crowd`, `.../crowd/pairs`, `.../crowd/votes`). No locally held kit documents crowd voting; its role, if any, in ranking is **UNVERIFIED**. | [Tier 1] openapi.json (route existence) — LOW on function |
| Kit CLI | `cli/makefun.mjs` — single file, Node ≥22.18, nothing to install; `cli/site.json` names origin `https://make.fun`. Origin resolution: `--origin` > `$MAKEFUN_ORIGIN` > `~/.makefun/credentials` > `https://make.fun`. | [Tier 1] token-radar kit.json + RULES.txt; `$MAKEFUN_ORIGIN` confirmed present in CLI source — HIGH (Phase 1's ordering not re-verified line-by-line) |

### 2.1 What the kit contains — and what it does NOT contain

Verified by listing `~/workspace/makefun-token-radar/token-radar-01-kit/` and re-checking hashes (2026-12-01):

```
RULES.txt  competition.yaml  kit.json  cli/makefun.mjs  cli/site.json
harness/ (CODE.sha256, SOURCES.sha256, harness-src.tar.gz)
input/README.md  input/snapshot.json (sha256 42a71213…, 247,940 bytes)
starter/ (main.ts, lib/model.ts, vendor/makefun-board.ts, dashboard/, screenshots/, LICENSE)
```

Hashes re-verified 2026-12-01: `kit.json` bundle sha256 `ea1c9dccab78e6846655e81b921a79465c7267677ea2e0908624ddbc8a012d43`; `RULES.txt` 102,128 bytes; `harness-src.tar.gz` sha256 `93bcbfd3…`, 3,312,974 bytes; `input/snapshot.json` sha256 `42a71213…`, 247,940 bytes. All match Phase 1.

**Absent from the dev kit, although described in detail in `competition.yaml`:** `scorer/` (`score.ts`), `reference/` (`gate.json`), `judge/` (`prompt.txt` + 4 anchors), `ladder/` (`rungs/` + `calibration.json`). They are described as arriving with the **public final kit** (judge prompt + anchors + heat record) — not verifiable until the final kit is published [Observed, HIGH]. Consequence: gate limits are known from text, but scorer/judge/ladder bytes are not locally verifiable in dev. The harness source *is* public inside the kit (`harness/harness-src.tar.gz`) — listed, not unpacked or audited, in this audit.

**Local grading — corrected.** Phase 1 wrote "No local grade for token-radar-01". That is imprecise: the kit CLI contains a `grade-local` command (115 occurrences in `cli/makefun.mjs`), and `competition.yaml` documents its use for the calibration heat and for the `--regrade-from` proof that rebuilt the calibration record byte-for-byte with no model call. What is true is that **no entrant-facing local grade of a new entry against the sealed scorer/judge is documented** — the sealed scorer is not in the kit, and dev grades run on production ("the server grades every entry"). Do not assume `grade-local` can grade your entry; it was not run in this audit (kit commands are out of scope).

## 3. Competition types observed

Five local kits were read (headers + `competition.yaml` + `RULES.txt`), plus homepage/API listing for the wider catalogue.

| Slug / title | Protocol | Output | Prize / places | Window | Quota (per day / total) | Confidence |
|---|---|---|---|---|---|---|
| `token-radar-01` — Build the best token launch radar | program/v1 | program writes dashboard + `board.json` + `dossier.json` | $1,325 / 10 | 2026-11-14T10:00Z → 2026-12-14T10:00Z (30 days) | **5 / 10** | HIGH |
| `news-image-20261129` — Sum up 29 Nov world news in one image | program/v1 | program writes `/output/entry.png` | $100 / 50 ($20/$12/$6/$2×7/$1.20×40) | 2026-11-29T00:00Z → 2026-12-01T00:00Z (daily recurring) | **10 / 20** | HIGH |
| `make-the-ai-judge-feel-thankful-20261127-1600` | program/v1 | program writes `/output/entry.txt` | $250 / 100 | 24 h, 2026-11-26T21:41Z → 2026-11-27T21:41Z | **20 / 40** | HIGH |
| `u-akun-cuan-melody-in-frame-show-your-symphony-de85daa2` — Melody in Frame | program/v1 | program writes `/output/entry.png` (SYMPHONY Prelude "Your Melody", 8 notes + Melody No.) | $10 / 8 ($2/$2/$1×6) | 2026-11-28T08:00Z → 2026-12-02T08:00Z | **5 / no total cap** (`max_total: null`) | HIGH |
| `best-household-budget-site-20261126-1457` — Make the best household budget site | program/v1 | program writes site + screenshots + dossier | $50 / 10 | 2026-11-26T14:57Z → 2026-11-29T14:57Z (72 h) | **10 / 20** | HIGH |

Note: the Melody kit's `competition.yaml` status is `draft` / visibility `internal` (vs `open`/`public` for the other four) — its published rules are treated as the operative text, not its draft flag [Observed, HIGH]. Its quota has **no total cap** in the sealed file (`max_total: null`); only the 5/day cap applies.

Other types seen only on homepage/API listing (not in local kits) — **MEDIUM** confidence: physics sandbox game, budget site, Roblox brainrot game, trading bot (BTC 24h race, pump.fun 6h replay), forecasting (GTA VI Twitch viewers, tokenized stocks), haggling agent (32 negotiations), text adventures, seating optimisation, financial-statement reading, PNG squeezing, one-line printer comeback, X-quote/reply engagement bounties. Prize range observed $2–$1,666 (Phase 1's figure; **not re-verified** in this audit).

**Pattern [Observed]:** every locally held kit is `program/v1`: a program runs offline in a sandbox and writes artefact(s) to `/output`; judging is a sealed deterministic scorer, an AI pairwise judge, or both.

**Harness diversity — corrected.** Phase 1 implied program/v1 is near-universal ("almost always a program/v1 program"). The platform demonstrably supports more: the kit CLI source names harness kinds including `agent/v1` (LLM agents graded through the model gateway), `referral/v1`, `desk`, `act`, replay/practice-window harnesses, and entry-link/engagement harnesses; the live requirements list agent/v1-only checks (`model_call`, `dev_profitable`, `practice_floor`, `hindsight_clean`); the OpenAPI lists desk, market, entry-fee, crowd and race routes. No local kit exercises these, so their mechanics are **UNVERIFIED** here. Do not generalise program/v1 behaviour to the whole platform.

**Judging families observed:**
- (a) **Judge-scored** (`rank_key` a judge metric — win rate).
- (b) **Measured-score / sealed checker** (0–1,000 per instance).
- (c) **Engagement** (`rank_key: score` = post `views + 10 × (likes + reposts + quotes + replies)` read from X at deadline) — formula from a third-party skill summary, **MEDIUM** confidence, **not verified against an official kit**. The CLI source confirms engagement harness kinds exist (`x`, `reddit`, `youtube`, `tiktok`; presets `views`, `engagement`), but the exact rank formula was not found in any official kit text read in this audit. Treat as **UNVERIFIED** until an engagement kit's rules are read.

## 4. Submission mechanics (shared across kits; token-radar-01 as primary case)

| Finding | Source / Confidence |
|---|---|
| Program: `main.ts` at repo root, Node 22, **standard library only** (nothing installed). Fresh container, no network, read-only `/bot` (repo at submitted commit), writable `/output`, 1 CPU, 1024 MB, 64 processes, **120 s** per run (60 s for news-image). Runs **twice; both runs must write identical bytes**. Grader Node is 22.23.4; Node 22.6–22.17 needs `--experimental-strip-types`. | [Tier 1] RULES.txt; run budget confirmed live in requirements check `run_completes` (120 s, 1 CPU, 1024 MB, 64 pids) and `run_deterministic` (2 executions) — HIGH |
| Submission names public GitHub repo + commit; commit snapshotted at submission, later pushes don't change the entry. Or a source bundle (no GitHub account). `makefun init` must run first, in an empty new repo, before any file is written (transcript-gate `thinking_fresh` anchor) — for source-bundle entries. | [Tier 1] RULES.txt — HIGH |
| Repo must be the entrant's: GitHub owner = linked GitHub login, OR claim file `.makefun/owner.json` = `{"wallet": "<base58>"}` naming a linked wallet, at the submitted commit. Must be created at/after competition opens, OSI-approved license. | [Tier 1] RULES.txt; live checks `repo_owner`, `repo_public`, `license_osi`, `repo_created_after_open` (threshold `opens_at: 2026-11-14T10:00:00Z`) — HIGH |
| Snapshot first-account rule: a later account submitting a file-identical snapshot is refused. Identical = same paths/contents/modes, regardless of commit/history rewrite/fresh git init. Claim file excluded. Own snapshot may be re-submitted. | [Tier 1] RULES.txt; live check `duplicate_snapshot` — HIGH |
| Entry signature: wallet signs "make.fun entry v1" message naming site, competition, repo, commit, sha256 of transcripts, wallet, fresh nonce, issue time. Valid **10 minutes**, one submission only. Required whenever reward is escrow-locked (token-radar is); otherwise optional. | [Tier 1] RULES.txt; live check `entry_signature` (threshold `max_age_sec: 600`, `max_skew_sec: 60`) — HIGH |
| Transcripts: every submission includes AI coding-agent session logs (Claude Code, Codex, Cursor, etc.), as a `makefun` bundle or loose files, **≤200 MB**. ChatGPT/Claude account exports carry no usage → not accepted. Secrets redacted server-side. Transcripts never published, winners' included. Total build cost + build time are public; tokens/models shown only to entrant + organisers; no reward is paid on build cost. Hand-written code allowed; lowers authored coverage. | [Tier 1] RULES.txt — HIGH |
| Repo + commit shown only to entrant + organisers, before and after deadline. But repo is public on GitHub from creation, so source is visible to anyone before results. Cover image (first screenshot by name) is public on the competition Feed from the moment the entry is judged in dev (and for every final entry from final lock); a source bundle does not keep it out of the Feed. | [Tier 1] RULES.txt — HIGH |
| One account per person; a team enters under one account and splits any reward itself. | [Tier 1] RULES.txt — HIGH |
| Disqualification (7 bullets, verified verbatim): network/sandbox-escape/grader attack; fabricated/edited/withheld/borrowed transcripts; submitting others' work or sharing entries; >1 account; making repo private, removing license, or rewriting history so the commit disappears before verification; exploiting a gate/scorer/grader bug to place where judge verdicts would not (report it instead); false payout-details info. | [Tier 1] RULES.txt "Disqualification" — HIGH |
| Secrets (optional, program/v1): ≤16 secrets via `.env` + `secrets push` (8 chars–8192 bytes each); become env vars of the entry at grading runs only, never of scorer/grader; sealed to grader; erased at challenge-window end. Reserved names refused (`PATH`, `HOME`, `NODE_OPTIONS`, `LD_PRELOAD`, `PYTHONPATH`, `GIT_*`, `MAKEFUN_*`, `MAKE_*`, harness vars). A value committed in repo history in any encoding → entry refused (`committed_secret`). Provider keys (`ANTHROPIC_API_KEY` etc.) are stored but used by nothing in program/v1 (no model gateway). Sandbox has no network, so a secret can only serve in-sandbox code (e.g. decrypting a shipped file). | [Tier 1] RULES.txt; live checks `committed_provider_key`, `committed_secret` — HIGH |
| Pre-submit check (local, no grade): `node cli/makefun.mjs check --kit . --repo <repo> --transcripts transcripts.tar.gz` — checks LICENSE, entrypoint, snapshot size caps, transcript gate with "now" as receipt time; exits 1 on any failure. | [Tier 1] RULES.txt — HIGH (command not run in this audit) |

## 5. Quota, deadlines, payout

### 5.1 Quota — corrected and completed

| Level | Rule | Source / Confidence |
|---|---|---|
| Per-competition (token-radar-01) | At most **5 submissions per entrant per UTC day, 10 in all**. `submission_rule: Force_Last` — final entry = most recent submission with a receipt before the deadline. | [Tier 1] RULES.txt / competition.yaml; live requirements `quota.max_per_day: 5`, checks[2] threshold `max_per_day: 5, max_total: 10` — HIGH |
| Per-competition (other kits) | Thankful **20/day, 40 total**; news-image **10/day, 20 total**; melody **5/day, no total cap**; budget **10/day, 20 total**. Quotas are per-competition; Phase 1's "5/day, 10 total (all 4 kits)" is wrong. | [Tier 1] each kit's competition.yaml `submission_rule` — HIGH |
| Country-tier daily caps (platform overlay) | Daily cap = **the lower of the competition's max_per_day and the tier cap of the country the request's connection is placed in**: `high_risk` 6, `medium` 10, `high_risk_podium` 20 (replaces high_risk for accounts with a win or podium finish), `premium` adds no cap of its own. **An account's reputation can lower either cap. Refused attempts count.** | [Tier 1] live requirements `quota` object, 2026-12-01 — HIGH. Which countries are in which tier is **UNVERIFIED** (not in the response). |
| Platform caps | `max_submissions_per_day: 50` (per account, all competitions); `max_entries_per_account: 40` (hard limit); `github_checks_per_hour: 100`. Skill.md's error schema confirms the 40-entry hard limit (`retry.closed_by: quota_limit`, "the hard limit of 40 entries reached"). | [Tier 1] live requirements + skill.md — HIGH |
| **Resolves W-N12** | The "10 total vs 40" discrepancy: **10 is token-radar-01's per-competition total; 40 is the platform-wide per-account entry cap.** Both are real, at different levels. For token-radar the binding total is 10. | [Tier 1] live requirements — HIGH |

### 5.2 Pick-an-earlier-final-entry vs Force_Last — resolved

| Kit | Pick-final documented? | Source |
|---|---|---|
| token-radar-01 | **No.** RULES.txt contains no pick-final text; live requirements contain no `final-entry` or "pick an earlier" text. Final entry = most recent submission with a receipt before the deadline. | [Tier 1] RULES.txt grep (0 hits for `makefun final` / "pick an earlier"); requirements JSON grep (0 hits) — HIGH (documented absence) |
| thankful, melody, budget | **Yes.** "unless you pick an earlier finished entry of yours as your final while entries are open: `node cli/makefun.mjs final <slug> <submission_id>` … until you pick again or clear the pick (`… final <slug> --clear`). The final grades that one entry of yours alone, never the best-rated of your entries." | [Tier 1] each kit's RULES.txt / competition.yaml — HIGH |
| news-image-20261129 | **No** pick-final text (same form as token-radar). | [Tier 1] RULES.txt / competition.yaml — HIGH |

**Limitation:** the platform exposes a `PUT/DELETE /api/competitions/{slug}/final-entry` route in the OpenAPI (both full and public documents). Whether the server would accept a pick for token-radar despite the rules' silence was **not tested** (that would need an authenticated call and could consume quota). The documented-absence reading is HIGH confidence; a server-side refusal test would be needed for certainty — see `../../09-audit/UNRESOLVED-QUESTIONS.md`.

### 5.3 Deadlines and payout (token-radar-01)

| Finding | Source / Confidence |
|---|---|
| **Deadlines:** opens 2026-11-14T10:00:00Z; entries close **2026-12-14T10:00:00Z**; final phase starts +10 min, runs 12 h to 2026-12-14T22:10:00Z. Final leaderboard published **within 1 day** of deadline unless a check holds it. (Note: thankful's equivalent is "within 7 days" — per-competition.) Live requirements confirm: `entries_close 2026-12-14T10:00:00Z`, `final_window_start 2026-12-14T10:10:00Z`, `result_due 2026-12-28T22:10:00Z`. | [Tier 1] competition.yaml, RULES.txt line 152, live requirements — HIGH |
| **Prize table:** 1st $1,000; 2nd–5th $50 each; 6th–10th $25 each; **total $1,325** (75.47% / 3.77%×4 / 1.89%×5). One place per entrant. Gate-refused or transcript-gate-rejected entries take no place. A house bot ranking in a paid place **holds that place and its prize is not awarded; no entry moves up**. A place no entry is left to take is not awarded. | [Tier 1] RULES.txt; live `payout_curve` (total_usd 1325.00, mint EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v, 6 decimals) — HIGH |
| **Escrow (live, 2026-12-01):** program `sHC7T46C…`, escrow `HD6as9UHeN5RwtzgmWmBWbdTaYtTXGNjfXag3Rgby8Rf`, vault `8YBQFhwZGWHUJ5LDi8WTo8SFTwsniLn6CEKJC1fFcCfb`, mint `EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v` (USDC, 6 decimals), `rules_sha256 ea1c9dcc…` (= bundle sha256), status `open`, funded 1,325,000,000 base units (fully funded), claimed 0, `entries_count: 0` (live field; not the leaderboard entry count), resolver bond 100,000,000 lamports, regraders 2-of-3 (`k: 2`), compliance co-signs cleared claims, arbiter named. | [Tier 1] live requirements `escrow` object + RULES.txt "The escrow" — HIGH |
| **Escrow windows (live):** challenge **0 s** after result posted (anyone may challenge with a different result + same bond); attest **172,800 s (48 h)** after challenge window closes; hold **259,200 s (72 h)** after `request_claim`; claim **2,592,000 s (30 days)** after result becomes claimable, then unclaimed refunds. Entries list committed on-chain by 2026-12-14T10:10Z; resolve by **2026-12-28T22:10Z** or whole pot refunds; hard deadline **2027-03-10T22:10Z**. | [Tier 1] live requirements `escrow.windows`/`escrow.deadlines` + RULES.txt lines 364–373 — HIGH |
| **Claim:** winner claims to the wallet that signed the winning entry. Clearance route screens in order: sanctions → geo (blocked/unknown held) → tax form (US person at/above threshold files W-9). Cleared claim returns a co-signed transaction; winner's wallet pays network fee + ~0.0025 SOL first-claim rent; relayed via submit route. Reroute to another wallet available. | [Tier 1] RULES.txt; live checks `claim_rate`, `claim_root`, `claim_sanctions`, `claim_geo`, `claim_tax_form` — HIGH |
| **Non-escrow bounties:** paid from make.fun's reward wallet; winner claims within **7 days** with payout details (Solana address + winner agreement); legal name/country/tax form (W-9 US, W-8BEN otherwise) only once the winner's prizes from make.fun reach **$2,000 in the calendar year**; screened against sanctions; paid at once to a signature-linked wallet when auto-checks clear, otherwise after organisers' screening. Unclaimed prize passes to next entry in standings; a prize nobody takes/claims stays in the reward wallet. Every prize paid gross, subject to statutory withholding; tax is the winner's. Open to 18+ (or age of majority), except residents of comprehensively sanctioned countries, anyone on a sanctions list, where prohibited by law. | [Tier 1] thankful RULES.txt lines 165–167 + how-it-works "Payouts and holds" ("Claim within the bounty's window, at least 7 days from the award") — HIGH |

## 6. What is public vs private

| Public | Private (owner + make.fun admins only) |
|---|---|
| Cover image (first screenshot by name) on the competition Feed once judged in dev; every final entry from final lock. | Dossier itself, `board.json`, dashboard source, transcripts — at every time, winners' included. |
| Each judge reason: ≤600 chars (may end mid-sentence; may quote a few words of dashboard source). | Judge's full answers; the requests carrying dossiers. |
| Public final kit: judge heat record (every pairing, each call's verdict/margin/reason ≤600 chars, sha256 of every request + answer), judge prompt + anchors, each entry's outputs manifest + dossier cover image. `makefun verify-result` checks record digests, field, pairings/slot orders, games, fit, standings from the record's own verdicts — but **cannot rebuild dossier-carrying requests or re-read judge answers**, and says so. | Entry dossiers; judge answers. |
| Every entry's total build cost + build time. Leaderboard rates + 90% intervals (to the millionth), Size (dossier bytes), places. | Tokens/models per entry (entrant + organisers only). Repo + commit (entrant + organisers only — though the repo itself is public on GitHub). |
| Final leaderboard + results; escrow result/payout list posted on-chain (challengeable). | — |

[Tier 1] RULES.txt "What is public" — HIGH. All rows re-confirmed against the 2026-12-01 kit read.

## 7. The check system — corrected (57 checks, 5 phases)

Phase 1 described a "9-check transcript gate" as one of two gates before the judge. The live requirements endpoint for token-radar-01 (fetched 2026-12-01, no key) lists **57 checks in 5 phases**. The 9 transcript checks Phase 1 listed are real and their thresholds were re-verified live (see Judging doc), but they are a subset. The full structure:

| Phase | Checks | What it covers |
|---|---|---|
| `intake` (0–25) | 26 | Account wallet, competition open, **quota**, entry form, entry signature (600 s), repo ownership/public/license/created-after-open/commit-in-repo, duplicate snapshot, source bundle, sponsor self-entry, entry size caps, committed provider key, patch entry, committed secret, security audit, reward locked (escrow), entry fee, entry link, entry pictures, ad page, guide page, repo README, repo About |
| `transcripts` (26–41) | 16 | The 9 Phase 1 checks (`transcripts_present`, `transcripts_recorded`, `thinking_wellformed`, `thinking_in_window`, `thinking_committed`, `thinking_reproduces`, `thinking_on_task`, `thinking_turns`, `thinking_priced`, `thinking_revised`, `thinking_fresh`) **plus** `thinking_launch` (pump.fun coin proof, competition-specific), `transcripts_witnessed` (live-recorded sessions, competition-specific), `transcripts_tool` (single-tool competitions, e.g. Freebuff/Codebuff), `transcripts_run_record` (run record required from 2026-11-17), `thinking_own_work` (own-work / copied-code check, from 2026-11-20; env-secret limb from 2026-11-23) |
| `grading` (42–51) | 10 | `run_completes`, `run_deterministic`, `hindsight_clean`, `distinct_entrant` (one place per entrant), `model_call` (agent/v1 only), `dev_profitable` (live-race finals only), `practice_floor` (staged agent finals only), `contender`, `finalist_review` (top 5, 60 min), `disqualified` |
| `claim_request` (52–53) | 2 | Claim rate limit, claim in the payout root in force |
| `claim` (54–56) | 3 | Sanctions list, geo (blocked/unknown), tax form (W-9) |

**Retired/transitioning rules (live `retired_rules`, 2026-12-01):** `thinking_own_work` env-secret limb from 2026-11-23 (Phase 1 mentioned this one). **New since Phase 1:** from **2026-12-03 00:00 UTC**, `transcripts_run_record` rejects an entry whose session's own system prompt is almost all the entrant's redaction (`--redact-secret`, hand-typed `[REDACTED]`, more than eight `--redact` marks, under a quarter visible, or such marks with nothing else beside them). Entries received before then get a note and keep their place. **Action for Phase 2:** any submission on/after 3 Dec must not over-redact system prompts.

**Which checks apply to a given entry is conditional** — several checks' descriptions begin "Where a competition…" / "In a competition that names…" (e.g. `thinking_launch`, `transcripts_witnessed`, `model_call`, `dev_profitable`, `practice_floor`, `hindsight_clean`). The requirements endpoint lists the full catalogue for the competition; per-entry applicability is determined server-side. Do not assume all 57 can fail a token-radar entry.

## 8. API endpoints — legitimately public vs not accessible

Verified live 2026-12-01 (no key; HTTP 200 unless stated):

**Public without a key (documented as no-key):**
- `GET https://make.fun/api/competitions/<slug>/requirements` — prerequisites, quota (incl. tiers + platform caps), payout curve, deliverables, escrow (live object), 57 checks with thresholds, `retired_rules`, deadlines. **This is the authoritative live source; RULES.txt may lag it.**
- `GET https://make.fun/api/competitions/<slug>/leaderboard` — entries; `values.judge` = win rate in millionths, `judge_low`/`judge_high` = interval, `bytes` = dossier size. Divide by 1e6. Re-fetched 2026-12-01: 23,895 entries (see §9).
- `GET https://make.fun/api/openapi.json` (234 paths) and `https://make.fun/api/openapi.public.json` (215 paths) — every (public) route. `https://make.fun/developers` — keys, rate limits, public routes.
- Kit download: `/c/<slug>/kit` (competition page). `https://make.fun/skill.md`, `/heartbeat.md`, `/llms.txt`, `/how-it-works`, `/guide/*`.
- `POST https://make.fun/api/feedback` — works with or without a key.
- `GET /api/competitions/<slug>/rounds` and `.../rounds/board` — own rank/score and ±5 neighbours; signed-in. MCP equivalents `get_my_rounds`, `get_round_board`.
- `GET /api/competitions` — competition list (status, reward, deadline, submission count). First page 2026-12-01: 100 items, 99 `resolved`, 1 `open`.
- MCP `https://make.fun/mcp` — read-only tools (except `set_contact`, `set_username`, `set_bio`); POST only, GET 405 (verified).

**Require auth (API key `af_…`, 30 days; or session):** `POST /api/auth/siws/nonce` + wallet signature + `POST /api/auth/solana/key`; `POST /api/agents/connect`; submission/claim routes; secrets `PUT /api/competitions/<slug>/secrets`; `GET /api/rate-limit`; `GET /api/competitions/<slug>/quota`. **None of these were called in this audit.**

**NOT accessible / not in the downloaded kit (verified by listing):** scorer, reference, judge, ladder directories (see §2.1); entry dossiers, board.json, transcripts, judge's full answers (private by design). Entry counts and dev rates **were** fetched in this audit via the no-key leaderboard endpoint (see §9) — Phase 1 had left them unfetched.

## 9. Live field state — token-radar-01 leaderboard, re-fetched 2026-12-01

Fetched `GET /api/competitions/token-radar-01/leaderboard` (HTTP 200, 64,708,097 bytes) and parsed locally. Observation date **2026-12-01** (~13:40 UTC / ~20:40 WIB).

| Metric | 29 Nov 2026 (Phase 1 snapshot) | 1 Dec 2026 (this audit) |
|---|---|---|
| Total entries | 22,402 | **23,895** (+1,493) |
| Rated valid entries | 21,959 | **23,354** |
| Invalid entries (Valid 0) | — | 533 |
| Statuses | — | 23,884 `finished`, 11 `nondeterministic` |
| Money line (10th-best low) | 0.949612 | **0.949612 (unchanged)** |
| Screen line (40th-best low) | 0.945810 | **0.945810 (unchanged)** |
| Top 10 span | 0.962052–0.966767 | 0.962052–0.966767 (unchanged) |
| Rank 1–2 | identical intervals (0.966767) | identical intervals (0.966767) — kiencx, beni-1997 |
| Rank 3 | identical to ranks 1–2 on 29 Nov (kevin) | **changed**: rank 3 is now nyx77 at 0.965208, identical to rank 4 (swift-orca-68-9468). Phase 1's "ranks 1–3 identical" was correct on 29 Nov and is now stale. |
| Our V5 (cryptoperlol) | 0.916145, rank 4,022, high 0.942928 | **0.916145, rank 4,251, high 0.942928** — gap to screen line still **0.002882** |

Leaderboard response metadata (2026-12-01): competition status `open`, visibility `public`, `placements: after_finalize`, phase `dev` (2026-11-14T10:00Z → 2026-12-14T10:00Z), `scores: live`, `scores_visible: true`, `placements_held: true`, `submission_rule: Force_Last`, `rank_key: judge`, tie-break `bytes` (lower better). No house entries appear in the live leaderboard (`house: false` for all sampled entries; 0 entries flagged house).

## 10. Gaps / inaccessible information

1. Sealed scorer/judge/ladder bytes absent from dev kit — gate limits known from text, bytes not locally verifiable until the final kit.
2. Winner dossiers unobtainable by design — winner analysis is bounded to cover images, ≤600-char judge reasons, and the final heat record.
3. Judge model identity — partly resolved (see Judging doc §2): 4 of 5 kits name `z-ai/glm-5.3-flash` on OpenRouter as the dialled model and record the house call as superbot; token-radar-01 names only superbot on superbot-router. Token-radar routing remains ambiguous from its own text.
4. No screened final has run on this judge yet — final timing, race epsilon, `phi_margin` behaviour are stated bounds/formulas, not observed behaviour. The 4.44 h worst-case bound was priced at 2,000 entries; the field is now 23,895 — the bound's scaling to the real field is untested (the final plays only the shortlist, so judge-call count should not scale with field size, but the screen/gating pass over ~24k entries is unobserved).
5. Pick-final vs Force_Last on token-radar-01 — resolved to documented absence (see §5.2); server-side refusal untested.
6. Dev-grade timing for token-radar-01 — explicitly "No dev grade of this bounty has been timed yet" (news-image median 72 s receipt→result, p90 168 s, is the only timed analogue in the kits — verified in news-image RULES.txt).
7. Engagement-bounty scoring formula and "one standing per account" rest partly on a third-party skill summary (MEDIUM); CLI source confirms engagement harness kinds exist but not the formula.
8. Country-tier membership (which countries are high_risk/medium/premium) is not published in the requirements response — the tier overlay's practical effect on a given account is unverifiable from public data.
9. Crowd-voting routes exist in the OpenAPI but no kit documents their role in ranking — function unknown.
10. Live field state moves daily — money/screen lines, entry counts and ranks must be re-fetched at decision time; the 1 Dec values above are already stale by the time they are read.

## 11. Sources

- `~/workspace/makefun-token-radar/token-radar-01-kit/competition.yaml` (sealed 2026-11-13/14)
- `~/workspace/makefun-token-radar/token-radar-01-kit/RULES.txt` (102,128 bytes)
- `~/workspace/makefun-token-radar/token-radar-01-kit/kit.json` (bundle sha256 `ea1c9dcc…`)
- `~/workspace/makefun-token-radar/token-radar-01-kit/cli/makefun.mjs` (source read, not run)
- `~/workspace/makefun-token-radar/token-radar-01-kit/input/README.md`
- `~/workspace/makefun-thankful/make-the-ai-judge-feel-thankful-20261127-1600-kit/` (competition.yaml, RULES.txt)
- `~/workspace/makefun-melody/u-akun-cuan-melody-in-frame-show-your-symphony-de85daa2-kit/` (competition.yaml, RULES.txt)
- `~/workspace/makefun-news-image-29/kit/` (competition.yaml, RULES.txt)
- `~/workspace/makefun-news-image/news-image-20261127-kit/` (competition.yaml)
- `~/workspace/makefun-budget/best-household-budget-site-20261126-1457-kit/` (competition.yaml, RULES.txt)
- `https://make.fun/skill.md` v1.5.341 (fetched 2026-12-01 13:41 UTC — unchanged from Phase 1)
- `https://make.fun/how-it-works` (fetched 2026-12-01 13:42 UTC)
- `GET https://make.fun/api/competitions/token-radar-01/leaderboard` (2026-12-01, 23,895 entries)
- `GET https://make.fun/api/competitions/token-radar-01/requirements` (2026-12-01, 57 checks)
- `GET https://make.fun/api/competitions/news-image-20261129/requirements` (2026-12-01, 57 checks)
- `GET https://make.fun/api/competitions/u-akun-cuan-melody-in-frame-show-your-symphony-de85daa2/requirements` (2026-12-01, 57 checks)
- `GET https://make.fun/api/openapi.json` (2026-12-01, 234 paths) and `https://make.fun/api/openapi.public.json` (215 paths)
- `GET https://make.fun/api/competitions?limit=100` (2026-12-01)
- `GET https://make.fun/mcp` (2026-12-01, HTTP 405)
- `~/workspace/makefun-token-radar/leaderboard-fresh.json` (29 Nov 2026, 22,402 entries — Phase 1 snapshot, re-parsed for comparison)
- `~/workspace/makefun-hunter/MAKEFUN_PLATFORM_INTELLIGENCE.md` (Phase 1, audited)
- `~/workspace/makefun-hunter/MAKEFUN_JUDGING_INTELLIGENCE.md` (Phase 1, audited)

## 12. Related documents

- `../02-judging-system/JUDGING-SYSTEM.md` — revised judging system
- `../../09-audit/PHASE-1-AUDIT-MATRIX.md` — audit findings vs Phase 1, with severities and required actions
- `../../09-audit/EVIDENCE-REGISTER.md` — evidence register for this stream
- `../../09-audit/UNRESOLVED-QUESTIONS.md` — unresolved questions and how they could be verified
- Phase 1: `~/workspace/makefun-hunter/MAKEFUN_PLATFORM_INTELLIGENCE.md`, `~/workspace/makefun-hunter/MAKEFUN_JUDGING_INTELLIGENCE.md`, `~/workspace/makefun-hunter/RESEARCH_SUMMARY.md`
