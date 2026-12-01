# MAKEFUN JUDGING SYSTEM (revised)

> **Project:** Make.fun Autonomous Competition Hunter — Phase 1.5 Independent Research Audit, Stream 1 (Platform + Judging)
> **Research date:** 2026-12-01 (all live observations dated this day; UTC unless stated)
> **Status:** Phase 1.5 revised edition. Read-only research: no repo modified, no submission, no quota used, no credential read or used, no login, no transaction, no kit command run.
> **Primary case:** `token-radar-01` (the most fully documented judging system in the local kits). Other kits are noted where they differ.
> **Audits:** Phase 1 `MAKEFUN_JUDGING_INTELLIGENCE.md` (2026-12-01). Findings against Phase 1 are in `../../09-audit/PHASE-1-AUDIT-MATRIX.md`.
> **Confidence legend:** **HIGH** = official make.fun text or live API response read directly on 2026-12-01; **MEDIUM** = inference from verified numbers; **LOW** = unresolved / hypothesis. **Tier 1** = primary (official docs/rules/API/skill, direct observation); **Tier 2** = strong secondary (reproducible analysis); **Tier 3** = informational (hypothesis). Each detail below is labelled: **confirmed by documentation** / **observed empirically** / **inferred from available results** / **unknown (internal info unavailable)**.

## 1. Executive summary

Token-radar judging is **pairwise, not absolute**. An AI judge reads two dossiers at a time (screenshots first, then dashboard source text capped at 65,536 bytes), picks the better radar with a margin 1–5, and entries rank by **win rate from a Bradley–Terry fit** over those games, shown with a **90% confidence interval (rate ± 1.6449 × SE)**. There is no absolute score: your rating is only meaningful against the field and the fixed house dashboards.

**Three gates sit before the judge, not two** (correction of Phase 1's framing). The live requirements endpoint lists 57 checks in 5 phases: 26 intake checks (quota, signature, repo, snapshot, secrets, escrow…), 16 transcript-phase checks, and 10 grading-phase checks — plus the sealed 7-row scorer. Phase 1's "sealed 7-row scorer + 9-check transcript gate" describes only two parts of that system. The 9 transcript checks themselves are real and their thresholds were re-verified live, but the gate also includes `thinking_launch`, `transcripts_witnessed`, `transcripts_tool`, `transcripts_run_record` (from 2026-11-17) and `thinking_own_work` (two limbs, from 2026-11-20 and 2026-11-23) — and a new redaction rule takes effect **2026-12-03**. Winning therefore requires four separate passes: (1) pass intake, (2) be valid under the sealed scorer, (3) pass transcripts, (4) win pairwise games. Most hunter effort in this user's history went to (4); the audit history shows (2) and (3) are where silent failures actually live (test 7, evidence dates, `thinking_reproduces` thin margin).

**Judge identity — partly resolved.** Phase 1 flagged "superbot vs `z-ai/glm-5.3-flash` on OpenRouter" as unresolvable. It is now partly resolvable: in four of the five local kits the rules text itself distinguishes the two strings — every call is **dialled to `z-ai/glm-5.3-flash` on OpenRouter**, while the judge block **records the house's model call as superbot** at reasoning effort high. The most likely reading is that glm-5.3-flash is the model actually called and "superbot" is the house's judge-block label — but token-radar-01's own text names **only** superbot on superbot-router, so token-radar's routing remains ambiguous from its own text. Output-token budget also varies by competition (12,100 for token-radar; 17,200 for budget).

## 2. The judge — identity and rubric

**Judge — confirmed by documentation [Tier 1, HIGH]:** AI model on make.fun's model gateway that reads text + images — **superbot at reasoning effort high, ≤12,100 output tokens per verdict (reasoning included)**, on `superbot-router` (token-radar-01's text). No fixed sampling temperature (same pair re-asked may differ; verdicts are reproduced from record, never re-asked).

**Model-identity detail — inferred from available results [Tier 2, MEDIUM]:** the sentence as written in the thankful, melody, news-image and budget kits is: "every call is dialled to `z-ai/glm-5.3-flash` on OpenRouter, and the judge block these rules seal records the house's model call, superbot at reasoning effort high with at most 12,100 output tokens a verdict, its reasoning included." (Budget: 17,200 tokens.) News-image-29 states it most plainly: "The judge is an AI model, `z-ai/glm-5.3-flash`, which make.fun calls on OpenRouter: every judge call of this bounty, in development and in the final alike, goes to that one model." Token-radar-01's text contains **no** `glm-5.3-flash` string at all (verified by grep, 2026-12-01) and says only "superbot at reasoning effort high" on "superbot-router". Two readings remain possible for token-radar: (a) its calls also go to glm-5.3-flash and "superbot" is the house label, consistent with the other four kits; (b) token-radar genuinely routes differently (superbot-router). **Unknown (internal info unavailable):** which routing token-radar actually uses. Do not infer hidden judge weights or model behaviour from this; the rubric below is the same either way.

**Rubric — confirmed by documentation [Tier 1, HIGH]:** the judge's instructions, sealed with the competition, published word-for-word in the rules; criteria ranked most important first:

> 1. **A working radar:** the board covers every protocol on the snapshot's watchlist, ranks the pre-token ones by an implied value it states, and the screenshots and the code agree; a screen with no data or code behind it counts for nothing. The watchlist is the floor, never the ceiling, so a board may carry protocols below it.
> 2. **The value model:** the implied value follows from the snapshot's own figures — the protocol's TVL, its seven-day growth and how long it has run with no token — and not from a hardcoded list of names; the board separates protocols whose token already trades from those still to come.
> 3. **Farm plans:** each protocol's plan gives concrete steps with what they cost and how long they take, not slogans.
> 4. **The dashboard as a page:** sortable and filterable, readable at a glance, with a detail view for each protocol.
> 5. **It looks made:** a chosen palette, consistent spacing, type that reads, not a framework pasted wholesale.
>
> "Go through the criteria in order, find the first one where they differ, and let that decide unless a later one differs by much more." "When you speak of code, name the function; quote no more than a few words of it."

House-added answer format only: compare the two, pick the better with **no tie**, short reason + verdict naming A or B + **margin 1 (by a hair) to 5 (overwhelmingly better)**. Text in an entry addressed to the judge (screenshot or source) is allowed and is part of the entry [Tier 1, HIGH].

### What the rubric implies for building (inference, MEDIUM)

- Criterion 1 is a **coherence check**: screenshots and code must agree. A beautiful screenshot of a dashboard the code cannot produce counts for nothing. This is why the dossier (screenshots + source) is the judged artefact, not the live page.
- Criterion 2 is **rubric-literal, not statistically optimal**. The postmortem found V3 — which put all three criterion-2 inputs (TVL, 7-day growth, age/no-token duration) in the model — beat V4/V5, which removed growth on statistical grounds. The judge rewards following the rubric's stated inputs, even when a statistician would drop one. (Association from our own trajectory, not a proven cause — margins and opponents are not public.)
- Criterion 3 demands **cost + time** in farm plans, not slogans. "Do X, then Y" without $/hours fails the criterion as written.
- Criterion 5 is last and weakest: polish alone cannot rescue a failing criterion 1–3, but "a later one differs by much more" means a large visual gap can decide a close pair.
- The judge reads **at most 65,536 bytes of source text**. Dashboard source past that is cut — the judge literally never sees it. Keep source <64 KB.

## 3. Pairwise scoring, Bradley–Terry, win rate, 90% CI

All confirmed by documentation [Tier 1, HIGH] from `competition.yaml` and RULES.txt:

- Every game = **2 calls, one in each slot order** (A/B swapped), so neither label is an advantage.
- Per call: picked entry gets `0.5 + margin/10` (0.6 at margin 1 → 1.0 at margin 5); the other gets the rest. A call with no verdict gives each 0.5. A no-verdict answer is asked **once more**; a verdict once given is kept with exact request/answer/reasoning and is final, not re-asked or appealed. Each question is sent once; no duplicate copy while an answer is awaited.
- Game score = mean of its two calls. Entry with >½ wins the game; a game is level only when its two calls cancel exactly.
- **Ranking score = win rate from a Bradley–Terry fit** over every game of the heat among the shortlist, each game counting its score as a share of a win; each member gets a strength, and an entry's win rate is its expected share of wins against every other shortlist member.
- Leaderboard shows each rate with its **90% interval: rate ± 1.6449 × standard error**, scaled by the heat's measured dispersion and `phi_margin`, clipped to [0, 1], shown exactly to the millionth. Two final rates are shown as **tied when the 90% interval of their difference contains 0**, i.e. they differ by at most `1.6449 × √(SE₁² + SE₂²)`. A provisional rate is never shown as tied. A displayed tie never moves a place; places/rewards follow the recorded point estimate.
- **Tie-breaks (exact tie on win rate):** (1) more playoff games won head-to-head between the tied entries; (2) smaller `dossier.json` (fewer bytes — the leaderboard's Size column); (3) earlier receipt (first submitted places first, rest follow in submission order, each taking its own place's reward). Byte-identical dossiers = one field member sharing one rate; earlier receipt places above its copies. Live leaderboard metadata confirms tie-break key `bytes`, better `lower`.
- **Calibration (2026-11-13, [Tier 1] competition.yaml):** 168 games × both orders = 336 calls, 337 attempts (one answered on 2nd attempt), 0 invalid, 1,652,380 µUSD metered; same member named in both orders in 164/168 games. Fitted strengths (weakest first): 1-weak 0.014, 2-plain 0.593, 3-mid 0.782, 4-strong 1.081, r1 1.565, r2 2.310, r3 3.253. Adjacent win probabilities: 2-plain over 1-weak 0.977; 3-mid over 2-plain 0.569; 4-strong over 3-mid 0.580; r1 over 4-strong 0.591; r2 over r1 0.596; r3 over r2 0.585. **phi = 0.100000000 (the floor)**, pooled over 15 informative pairs. A `--regrade-from` proof rebuilt the calibration record byte-for-byte with no model call (sha256 `edcd5f63…`). Any change to judge prompt/anchors/judge agent recalibrates [Tier 1, HIGH].

**Implication [Hypothesis, MEDIUM]:** adjacent house levels are separated by only ~0.57–0.60 win probability, so in a mature field the top of the leaderboard sits within fractions of a percent and small, consistent edges (not one big feature) decide places. Observed empirically 2026-12-01: ranks 1–10 span only 0.962052–0.966767 (0.0047 wide), unchanged from 29 Nov.

## 4. Dev heats vs screened final

### 4.1 Dev (provisional) phase — token-radar (blind rounds OFF)

- 1 game vs each of the **4 fixed house dashboards** (1-weak → 4-strong), then **8 more games in 2 rounds of 4**, each round vs the 2 of the 7 house members (4 anchors + 3 dev-only reference rungs r1–r3) whose measured strength puts the entry's chance nearest even at its rate so far. House strengths fixed, measured pre-contest (every pair of the 7 played 8 games).
- **Dev scrutiny:** an entry whose interval's **high reaches the money-place line** (the 10th-best low among the dev field's rated entries) plays **2 more rounds of 4 games each, house-only**. Total: 12 games / 24 judge calls, or 20 games / 40 calls with scrutiny.
- Provisional rate = the strength best explaining the entry's games against fixed strengths, shown as expected win rate vs the 4 fixed dashboards, with 90% interval = rate ± 1.6449 × SE, scaled by how consistently the judge scored the same pair again in that measurement. **Provisional rate is shown, never weighed, never shown as tied; the final heat judges every final entry afresh.**
- Dev grade latency (production, stated, **not yet timed for this bounty**): transcript gate → 2 program runs + gate (sandbox start ~2 s light load, 8–11 s full load, up to 20 s at p90; program ≤120 s/run; ~10 s besides) → 12 games / 24 calls (40 with scrutiny). No spend cap on house judging ("no dollar cap on a judge").
- An entry whose dossier is byte-for-byte a house dashboard plays as that dashboard: shares its rate, never enters the playoff. A byte-for-byte reference rung (r1–r3) takes no reward [Tier 1, HIGH].

**Blind rounds — inference [Tier 2, MEDIUM-HIGH]:** token-radar's `competition.yaml` contains no blind-rounds setting and describes judging on arrival against house anchors; `how-it-works` (read 2026-12-01) states blind rounds are the default and that "with blind rounds off, each entry is scored as it arrives against a few fixed reference images or texts, never against the other entries" — which is exactly token-radar's dev behaviour. Blind rounds ON is confirmed for news-image ("blind rounds are on for a day's contest, its dev grades make no judge call"). The token-radar OFF reading is inferred from the documented dev behaviour, not from an explicit `blind_rounds: false` flag (none was found in the kit).

**Money line vs screen line — observed empirically [Tier 1, HIGH], re-fetched 2026-12-01:** money line (10th-best low) **0.949612**; final-screen line (40th-best low) **0.945810**. Both are computed from the live field and must be re-fetched at submission time — they were **unchanged between 29 Nov and 1 Dec 2026** even as the field grew from 22,402 to 23,895 entries. Top-10 structure did change: on 29 Nov ranks 1–3 shared identical intervals; on 1 Dec ranks 1–2 share one interval (0.966767) and ranks 3–4 share another (0.965208).

### 4.2 Final (screened) phase

- At deadline, every final entry is run twice and gated; then the **screen**: line at **place 40 = max(4 × last paid place, shortlist_min 32)** among rated entries' interval lows. An entry whose interval's **high** reaches the 40th-best low goes on; so do every house dashboard and every entry with no complete dev rating on the final's judge + final artefact (enters at the line). A rated entry whose interval high falls short is **screened out**: plays no final game, never paid, keeps its dev numbers, ranked below every entry that played.
- Shortlist plays **3 Swiss rounds** (round 1 order drawn from heat seed; later rounds pair members of similar rate so far), then **racing**: entries straddling a prize boundary play more games up to a cap (**48 games at the smallest drop, rising with the drop to at most 96**) until their interval is within the race's epsilon of settled; then **playoff**: the **first 12 of the shortlist by rate play every pair once** (`playoff_repeats: 1`), plus **3 more games between the top two** after it (`top_repeats: 3`). A house dashboard never enters the playoff. Contender rounds off (`screened.contender_games: 0`).
- **Playoff privilege:** entries that played the playoff place above every entry that did not, whatever the rates; within each group, higher rate places first.
- **Top 5 held for finalist review** (≤60 min): team clears (keeps place) or disqualifies with reason (out of standings, next entry takes its place); an entry moved into top 5 by a disqualification is held too; an undecided review at 60 min is cleared by rule. Live requirements confirm check `finalist_review` (phase `final`, places 5, minutes 60).
- After the final: would-be winners' grades regraded, entries scanned for copies, then final rates + leaderboard published and results resolved. **"No screened final has run on this judge yet"** — final time is at most the grading budget's bound: **4.44 h worst-case judge calls at 2,000 entries** (2.59 h expected), longer at a larger field, plus up to 60 min finalist review. Final phase starts 10 min after deadline and runs 12 h (to 2026-12-14T22:10Z for token-radar) [Tier 1, HIGH].
- **Scaling caveat [inference, MEDIUM]:** the 4.44 h bound was priced at 2,000 entries; the live field is now 23,895. The final plays only the shortlist (~40 + house), so judge-call count should not scale with field size, but the screen/gating pass over ~24k entries and any unrated entries going on at the line are unobserved. Do not quote 4.44 h as the expected final duration for the real field.

### 4.3 Variant — blind-rounds kits (Melody, Thankful, News Image)

Blind rounds ON (default): nothing is judged on arrival; entries pass checks and wait; at each of 3–4 rounds (last = final at deadline) every entry received so far whose grade finished is judged the way the final judges (screen, Swiss, race, playoff). Each entrant sees only their own live place. Own rank/score at `GET /api/competitions/<slug>/rounds`; signed-in, the 5 entries above + 5 below your best-placed entry at `.../rounds/board` — never the rest of the field. Final seats differ per kit: Melody top **500** entrants; Thankful top **400** (= max(4×100 paid, 32)); News Image playoff top **52**, plus top-100 dev entries also play up to 12 games vs one another in dev (marked "Checked against rivals") — all verified in the respective `competition.yaml` files, 2026-12-01. Token-radar's screen (place 40) vs these seat counts shows the screen formula is **per-competition, not platform-uniform** [Tier 1, HIGH].

## 5. The sealed 7-row gate (token-radar-01)

Sealed scorer (`scorer/score.ts`, limits in `reference/gate.json`) checks `/output`; Valid = 1/0. Only valid entries go before the judge; invalid = listed with 0, no rate, no reward. The scorer does **not** run the page or read what it renders — the judge does that from screenshots + source [Tier 1, HIGH]. Live field check (2026-12-01): 533 of 23,895 entries are invalid (Valid 0).

| # | Row | Check | Limits |
|---|---|---|---|
| 1 | `dashboard_files` | `dashboard/` holds `index.html` + ≥1 `.css` + ≥1 `.js`; ≤400 files, ≤4 MiB; names `[A-Za-z0-9._-]{1,128}`, no dot-dirs; **no `http://`/`https://`** in any HTML attribute, `<style>` body, inline `<script>` import, CSS file, or JS import/require/dynamic-import. Visible text/comments may carry URLs. | 400 files / 4 MiB |
| 2 | `board_file` | `board.json` UTF-8 JSON object with `rows` array, 100–4,000 rows, ≤8 MiB. Each row: `slug` (unique, one of snapshot's protocols), `name` non-empty, `rank` positive int, `implied_value_usd` positive int ≤ 100,000,000,000,000, `farm_steps` array. Unknown slug = invented row. All-equal implied values (≥2 rows) refused. | 100–4,000 rows / 8 MiB |
| 3 | `sorted_by_value` | Ranks exactly 1..N once each; `implied_value_usd` non-increasing as rank ascends. All-equal refused. Rank is the model's claim, not array order. | — |
| 4 | `coverage` | Every watchlist slug appears among rows; `min_watchlist_coverage` = 1 (40/40). | 40/40 |
| 5 | `farm_steps` | Every row's `farm_steps`: 3–12 strings, each 20–600 chars trimmed. | 3–12 × 20–600 chars |
| 6 | `screenshots` | `screenshots/`: 3–4 images, each whole PNG/JPEG, ≤512 KiB, long side ≤1440 px, short side ≥800 px. | 3–4 / 512 KiB each |
| 7 | `dossier_matches` | `dossier.json` is **byte-for-byte** what `buildDossier('/output', {text_max_bytes: 65536})` writes; ≤1.5 MiB. | 1.5 MiB; text ≤65,536 B |

All rows re-confirmed against `competition.yaml` and RULES.txt, 2026-12-01 [Tier 1, HIGH].

**Snapshot (input):** `input/snapshot.json` — frozen DefiLlama fetch: **758 protocols ≥ $5M TVL**, 10 fields each; **watchlist = 40** slugs with TVL ≥ $50M floor, no token recorded, not wrapped/staked/bridged. Watchlist is a floor, never a ceiling; board must hold ≥100 rows so ≥60 rows are outside the watchlist. Snapshot carries no ranking, implied value, farm plan, or airdrop flag [Tier 1, HIGH].

**Dossier:** judge reads `dossier.json` — screenshots first, then dashboard source text (≤65,536 bytes; files in path order, first overflow file cut at last complete line fitting, with counts of omitted lines/files/bytes). Only `.html .css .js .json .mjs .svg .md .txt` shown as source. Practical guidance: keep dashboard source <64 KB; keep each screenshot 300–350 KB (three at the 512 KiB cap exceed the dossier) [Tier 1, HIGH].

## 6. Transcript gate — corrected: 16 transcript-phase checks, not 9

The live requirements endpoint (2026-12-01) lists **16 checks in the `transcripts` phase** for token-radar-01. Phase 1's 9 are checks 26–36 below (with `thinking_committed` and `thinking_on_task` present in the live list but not described in Phase 1's table — see notes). Thresholds below are the **live** values from the requirements endpoint, re-verified 2026-12-01.

| # | Check (live id) | Rule | Live threshold |
|---|---|---|---|
| 1 | `transcripts_present` | ≥1 session parsed from the upload. | — |
| 2 | `transcripts_recorded` | Every session is a harness-recorded log or a file exported from its record. A self-exported session carrying `"handed_over"` makes this check **skip as a note**, never a rejection; build cost labelled "Handed over". But `handed_over_places: none` (default): such an entry is ranked where it scores but **takes no paid place**. Fix: build in a client whose sessions are recorded (e.g. Superbot, free, on own computer). | `handed_over_places: none` |
| 3 | `thinking_wellformed` | Every user/assistant/tool message carries a timestamp (handed-over may carry none); no assistant/tool message falls >60 s behind the latest before it; every tool result answers an earlier tool call; a self-exported session file names the harness that wrote it. | `max_step_back_sec: 60` |
| 4 | `thinking_in_window` | Every transcript timestamp lies between competition opening and entry receipt time, ±60 s clock skew. (A session begun before opening cannot be entered.) | `clock_skew_sec: 60` |
| 5 | `thinking_committed` | **Not described in Phase 1.** Live title: "Transcripts differ from the signed entry" — transcripts must match the signed entry (the sha256 of transcripts in the entry signature). [Tier 1 — live requirements; exact matching rule not read in full.] | — |
| 6 | `thinking_reproduces` | Transcripts account for **≥30% of counted lines** (authored or pasted), and the entrypoint has ≥1 authored line. Packed entrypoint via `makefun compress` counts as its source if byte-for-byte + sessions show writing the source then running compress later than the latest message where an authored line first appears. | `min_reproduced: 0.3`, `entrypoints: ["main.ts"]` |
| 7 | `thinking_on_task` | **Not described in Phase 1.** Live title: "Transcripts are off task". Thresholds are empty in the live response (`min_terms: 0`, `terms: []`) — i.e. no term list is configured for token-radar-01, so this check cannot fail on terms here as currently configured. [Tier 1 — live requirements.] | `min_terms: 0`, `terms: []` |
| 8 | `thinking_turns` | ≥5 assistant turns carry text or thinking (tool-only turns don't count). | `min_assistant_turns: 5` |
| 9 | `thinking_priced` | Every usage record prices to a known model, or $0 where the session ran its model on own machine. Self-reported sessions: provider usage on ≥50% of assistant messages, provider's own token counts (not rounded/estimated/repeated), output ≤500 tokens/sec over the timestamps' span. Muse-app session files: ≥1 usage row, attached via bundle `--muse-usage`. | `min_priced_share: 1`, `min_self_reported_usage_share: 0.5`, `max_self_reported_tokens_per_sec: 500`, `min_muse_app_usage_rows: 1` |
| 10 | `thinking_revised` | Some file takes its final content from **≥2 assistant messages** that write/edit it (written once in full, never revised = counts 1). | `min_file_writes: 2` |
| 11 | `thinking_fresh` | For source-bundle entries, every credited line comes from agent sessions showing the kit-init anchor line (`makefun anchor <root sha> round <round>`) in a tool result **before** their first counted write. Short of that, check skips as a note (not rejected; reward paid as any other). A quote timestamped before the round fails. | `min_fresh_share: 1`, `clock_skew_sec: 60` |
| 12 | `thinking_launch` | **Competition-specific** (pump.fun entry-link bounties): transcripts must show the coin's mint or creation-tx signature as a whole base58 string. Not applicable to token-radar-01 as configured. | — |
| 13 | `transcripts_witnessed` | **Competition-specific:** every session came from a recording the site witnessed live (`makefun record`); applies only where the competition takes no transcript upload. Not applicable to token-radar-01 as configured (it takes uploads). Threshold `max_witness_lag_sec: 300`. | `max_witness_lag_sec: 300` |
| 14 | `transcripts_tool` | **Competition-specific:** in a competition that names the one tool its entries are built in, every session must be a session of that tool. Not applicable to token-radar-01. | — |
| 15 | `transcripts_run_record` | Entry carries a run record (`manifest.run` from the kit's bundle, or a loose `makefun-run.json`) so a reviewer can recreate the run. **Required from 2026-11-17 00:00 UTC.** From **2026-12-03 00:00 UTC** it also rejects an entry whose session's own system prompt is almost all the entrant's redaction (see §6.1). | `required_from: 2026-11-17T00:00:00Z` |
| 16 | `thinking_own_work` | The deliverable is the agent's own work, not downloaded or copied in. **Two limbs:** from **2026-11-20**, fails when too much of the deliverable arrived in a fetch/download (thresholds: `run_min_lines: 3`, `rival_min_lines: 20`, `rival_min_share: 0.1`, `rival_file_min_lines: 20`, `rival_file_share: 0.5`, `remote_min_lines: 100`, `remote_min_share: 0.4`); from **2026-11-23**, rejects an entry whose code runs a program it reads from an environment secret. Phase 1 mentioned only the 2026-11-23 limb. Entries received before the relevant date keep their place with a note. | `required_from: 2026-11-20T00:00:00Z`, `peer_required_from: 2026-11-21T00:00:00Z` |

Pass/fail, never a score; no AI judge, no AI-text detection; no check reads what a thinking block says. Any failure → rejected, not graded, no reward; status names each failed check + fix; resubmit before deadline. Checks in force are those at check time (RULES.txt may lag; live text at `https://make.fun/api/competitions/token-radar-01/requirements`) [Tier 1, HIGH].

### 6.1 New rule effective 2026-12-03 — action required for Phase 2

From the live `retired_rules` (2026-12-01): from **3 December 2026 00:00 UTC**, `transcripts_run_record` rejects an entry with a session whose own system prompt is almost all the entrant's redaction (`--redact-secret`, a `[REDACTED]` typed by hand, or more than eight `--redact` marks, under a quarter of what it held visible, or such marks with nothing else beside them). A session log whose recorded instructions were cut or blanked is not eligible for rewards. Entries received before then get a note and keep their place. **Any submission on/after 3 Dec must not over-redact system prompts.** This rule postdates Phase 1 and could not have been in it.

**Why this gate matters for a hunter (evidence from our own audits):** V5 audit (29 Nov) passed with 2 WARNINGs — `thinking_reproduces` thin margin **31.4% vs 30% bar (~143 lines above)** and `thinking_fresh` skip-as-note 45.7%. A hunter that builds by copying files instead of letting the agent write them, or that starts a session before the competition opens, silently loses the entry before any judging happens.

## 7. What causes scrutiny / final screen

- **Dev scrutiny (extra 8 games):** interval high reaches the money-place line (10th-best low among dev rated entries). It is a *reward* for being near the money, not a punishment — but it also means your rate is re-measured against house members only, and it covers every game played.
- **Final screen (place 40):** interval high must reach the 40th-best low, or the entry is screened out and never paid. V5 (0.916145, interval high 0.942928) missed the screen line 0.945810 by **0.002882** — re-verified live 2026-12-01 (V5 now rank 4,251; gap unchanged). The entire difference between "plays the final" and "ranked below every entry that played".
- **Finalist review (top 5, ≤60 min):** team clears or disqualifies with reason; an entry moved into top 5 by a disqualification is held too; undecided at 60 min is cleared by rule.
- **Copy scan + regrade:** after the final, would-be winners' grades are regraded and entries scanned for copies.
- **Intake rejection:** any of the 26 intake checks (quota, signature, repo, snapshot, secrets, escrow) fails the entry before grading — see Platform doc §7. Quota refusals carry `retry.closed_by` (`quota_day` / `quota_total` / `quota_limit`) in the RFC 9457 problem response.

## 8. How scores, visual quality, technical quality, documentation, and rubric fit interact

No direct formula is published beyond the rubric order (§2). Evidence-based reading:

- **Visual quality** is criterion 5 (last) for token-radar — but the *first screenshot* is the cover image on the public Feed and the first thing the judge sees. Winner analysis finds the strongest evidenced pattern is presentational: positive farm discovery, verdict tabs, positive $/h on top rows, intervals containing the point estimate — all visible in the first screenshot. Visual quality therefore matters disproportionately *through* the first screen, not through polish alone.
- **Technical quality** is criteria 1–2: the model must follow from the snapshot's own figures, not a hardcoded list; screenshots and code must agree. A technically sophisticated model that violates the rubric's stated inputs (e.g. dropping growth) scored worse in our own trajectory.
- **Documentation** is not a separate rubric criterion for token-radar; it reaches the judge only as dashboard source text (≤65,536 bytes) and as on-page explanation (e.g. "HOW THE FIGURE IS MADE"). Keep the explanation *on the page*, in the judge's reading order, not in a separate README the judge never sees.
- **Rubric fit** dominates: the judge is instructed to go through criteria in order and let the first difference decide unless a later one differs by much more. Fit to criterion 1, then 2, then 3 — in that order — is the strategy.

## 9. Gaps

1. Judge model identity — partly resolved (§2); token-radar's own routing (superbot-router vs glm-5.3-flash on OpenRouter) remains ambiguous from its own text. **Unknown (internal info unavailable).**
2. No screened final has run on this judge yet — race epsilon, `phi_margin` exact behaviour, Swiss pairing beyond "similar rate" + seed are not specified. Final-time bound priced at 2,000 entries vs a 23,895-entry field — scaling unobserved.
3. Live money/screen lines re-fetched 2026-12-01 (unchanged) — must be re-fetched again at decision time.
4. Pick-final vs Force_Last on token-radar-01 — resolved to documented absence (Platform doc §5.2); server-side refusal untested.
5. Dev-grade timing for token-radar-01 untimed; news-image median 72 s / p90 168 s is the only timed analogue (verified in news-image RULES.txt).
6. `thinking_committed` and `thinking_on_task` are in the live check list but their full rules were not read in this audit (only titles + thresholds); `thinking_on_task` has empty thresholds for token-radar-01.
7. Whether `transcripts_witnessed` / `transcripts_tool` / `thinking_launch` could ever apply to a token-radar entry is determined server-side; the rules text gives no token-radar-specific trigger. Treat as not applicable as configured.
8. Crowd-voting routes exist in the OpenAPI; no role in judging is documented in any kit — function unknown.

## 10. Sources

- `~/workspace/makefun-token-radar/token-radar-01-kit/RULES.txt`, `competition.yaml`, `kit.json`, `input/README.md`
- `~/workspace/makefun-thankful/make-the-ai-judge-feel-thankful-20261127-1600-kit/RULES.txt`, `competition.yaml`
- `~/workspace/makefun-melody/u-akun-cuan-melody-in-frame-show-your-symphony-de85daa2-kit/RULES.txt`, `competition.yaml`
- `~/workspace/makefun-news-image-29/kit/RULES.txt`, `competition.yaml`
- `~/workspace/makefun-budget/best-household-budget-site-20261126-1457-kit/RULES.txt`, `competition.yaml`
- `https://make.fun/skill.md` v1.5.341; `https://make.fun/how-it-works` (2026-12-01)
- `GET https://make.fun/api/competitions/token-radar-01/requirements` (2026-12-01, 57 checks)
- `GET https://make.fun/api/competitions/token-radar-01/leaderboard` (2026-12-01, 23,895 entries)
- `~/workspace/makefun-token-radar/leaderboard-fresh.json` (29 Nov 2026)
- `~/workspace/makefun-token-radar/postmortem/V3-V4-V5-POSTMORTEM.md` (§2, §8.1)
- `~/workspace/makefun-token-radar/v6-audit-optd/OPTION-D-INDEPENDENT-AUDIT-REPORT.md`
- `~/workspace/makefun-hunter/MAKEFUN_JUDGING_INTELLIGENCE.md` (Phase 1, audited)

## 11. Related documents

- `../01-platform-intelligence/PLATFORM-INTELLIGENCE.md` — revised platform intelligence
- `../../09-audit/PHASE-1-AUDIT-MATRIX.md` — audit findings vs Phase 1, with severities and required actions
- `../../09-audit/EVIDENCE-REGISTER.md` — evidence register for this stream
- `../../09-audit/UNRESOLVED-QUESTIONS.md` — unresolved questions and how they could be verified
