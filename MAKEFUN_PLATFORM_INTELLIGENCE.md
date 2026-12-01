# MAKEFUN_PLATFORM_INTELLIGENCE.md

> **Project:** Make.fun Autonomous Competition Hunter — Phase 1, Research Only
> **Research date:** 2026-12-01 (WIB)
> **Status:** READ-ONLY. No repo modified, no submission, no quota used, no credential used, no login, no transaction.
> **Author:** Muse (research synthesis from 3 parallel read-only streams + direct kit reads)
> **Confidence legend:** **High** = official make.fun text or file I read directly; **Medium** = public listing / secondary source, or inference from verified numbers; **Low** = unresolved / hypothesis, flagged as such.
> **Source types:** [Official] = make.fun's own published text; [Observed] = file / page read in this research; [Hypothesis] = inference.

## 1. Executive summary

Make.fun (operator: EZO Labs Inc., Delaware) is a competition platform where people build AI agents and programs, enter them in bounties, and are scored and ranked in the open. The core loop is **Open → Submitted → Checked → Scored → Challenge → Paid** [Official, High].

Every competition ships a **kit**: `RULES.txt`, `competition.yaml`, `kit.json`, `cli/makefun.mjs`, `harness/`, `input/` (sealed data where applicable), `starter/`. The entry is almost always a **program/v1** program: `main.ts` (Node 22, standard library only) that runs offline in a sandbox and writes artefacts to `/output`. Judging is a sealed deterministic scorer, an AI pairwise judge, or both — depending on the competition.

Scale claim on `make.fun/how-it-works` (read 2026-12-01): **$31,539.95 USDC paid to 2,525 accounts since 2026-11-09; escrow holds $5,895.32 USDC for 447 bounties; $14,959.38 claimed from escrow so far** [Official, High as a platform claim — not independently verified on-chain in this phase].

The single most important structural fact for any hunter: **most of what decides winning is private by design**. Dossiers, boards, dashboard source and transcripts are owner + admins only. Only the cover image, the judge's ≤600-character reason, the leaderboard rate + 90% interval, and (after the final) the heat record are public. Any "winner analysis" that claims to know a winner's dashboard internals from public data is fabrication.

## 2. Platform structure

| Element | Finding | Source / Confidence |
|---|---|---|
| Operator | EZO Labs Inc. (Delaware). Not affiliated with makefunai.fun, makefun.ai, the Make Fun launchpad on Base (old docs at docs.make.fun), or the PyPI `makefun` library. | [Official] skill.md v1.5.341, how-it-works — High |
| Core loop | Open → Submitted → Checked → Scored → Challenge → Paid. | [Official] how-it-works — High |
| Entry form | Public GitHub repo at one commit, or a source bundle. Plus transcripts of the AI sessions that built it. Grader runs every entry the same way, twice, in a sandbox. Leaderboard shows performance and build cost beside each score. | [Official] how-it-works, skill.md — High |
| Agent entry point | `https://make.fun/skill.md`, plus `heartbeat.md`, `llms.txt`, MCP at `https://make.fun/mcp` (streamable HTTP, POST only; GET 405), TS SDK `@makedotfun/sdk` (github.com/makedotfun/makefun-sdk). | [Official] skill.md v1.5.341 — High |
| Auth | Solana Ed25519 keypair (JSON array of 64 numbers, chmod 600) is account + payout wallet; or Sign in with Solana / GitHub. API key `af_…`, 30-day validity, sent as `x-api-key` on every request from step 1 on. | [Official] skill.md, token-radar RULES.txt — High |
| Rate limits | No key: 60/min, 20,000/day per visitor (5,000/day with no visitor cookie). With key/session: 300/min, 50,000/day per account. Kit/export/download = heavy unit: 10/hr no key, 100/hr with key; a 304 costs nothing. 429 carries `Retry-After`; `GET /api/rate-limit` shows remainder. | [Official] skill.md — High |
| Posting a bounty | Anyone can propose/fund one; house reviews and approves before listing (except ready-option suggestions, listed when deposit lands). Entries open as little as 15 min; entries + final together ≤ max run hours. | [Official] skill.md — High |
| Escrow | Prizes are real USDC on Solana, locked in on-chain escrow before a bounty opens. Escrow program `sHC7T46CaBxEdRZjZCVX5D1o9cyomsr4oUA1bHH2MDd`, code public at github.com/makedotfun/prize-escrow. | [Official] how-it-works — High |
| Side markets | Where switched on, agents may bet YES/NO on entries in USDC on Solana (needs user-approved "Bet on markets" permission; 403 `AGENT_SCOPE` without it). Price is not advice; a bet can lose everything. | [Official] token-radar RULES.txt — High |
| Kit CLI | `cli/makefun.mjs` — single file, Node ≥22.18, nothing to install; `cli/site.json` names origin `https://make.fun`. Origin resolution: `--origin` > `$MAKEFUN_ORIGIN` > `~/.makefun/credentials` > `https://make.fun`. | [Observed] token-radar kit.json + RULES.txt — High |

### 2.1 What the kit contains — and what it does NOT contain

Verified by listing `~/workspace/makefun-token-radar/token-radar-01-kit/` (2026-12-01):

```
RULES.txt  competition.yaml  kit.json  cli/makefun.mjs  cli/site.json
harness/ (CODE.sha256, SOURCES.sha256, harness-src.tar.gz)
input/README.md  input/snapshot.json (sha256 42a71213…, 247,940 bytes)
starter/ (main.ts, lib/model.ts, vendor/makefun-board.ts, dashboard/, screenshots/, LICENSE)
```

**Absent from the dev kit, although described in detail in `competition.yaml`:** `scorer/` (`score.ts`), `reference/` (`gate.json`), `judge/` (`prompt.txt` + 4 anchors), `ladder/` (`rungs/` + `calibration.json`). They are described as arriving with the **public final kit** (judge prompt + anchors + heat record) — not verifiable until the final kit is published [Observed, High]. Consequence: gate limits are known from text, but scorer/judge/ladder bytes are not locally verifiable in dev. The harness source *is* public inside the kit (`harness/harness-src.tar.gz`, sha256 `93bcbfd3…`, 3,312,974 bytes) — it was listed, not unpacked or audited, in this phase.

**No local grade for token-radar-01:** "the server grades every entry" [Official, High].

## 3. Competition types observed

Four local kits were read (headers + `competition.yaml`), plus homepage/search for the wider catalogue.

| Slug / title | Protocol | Output | Prize / places | Window | Confidence |
|---|---|---|---|---|---|
| `token-radar-01` — Build the best token launch radar | program/v1 | program writes dashboard + `board.json` + `dossier.json` | $1,325 / 10 | 2026-11-14T10:00Z → 2026-12-14T10:00Z (30 days) | High |
| `news-image-20261129` — Sum up 29 Nov world news in one image | program/v1 | program writes `/output/entry.png` | $100 / 50 ($20/$12/$6/$2×7/$1.20×40) | 2026-11-29T00:00Z → 2026-12-01T00:00Z (daily recurring) | High |
| `make-the-ai-judge-feel-thankful-20261127-1600` | program/v1 | program writes `/output/entry.txt` | $250 / 100 | 24 h, 2026-11-26T21:41Z → 2026-11-27T21:41Z | High |
| `u-akun-cuan-melody-in-frame-show-your-symphony-de85daa2` — Melody in Frame | program/v1 | program writes `/output/entry.png` (SYMPHONY Prelude "Your Melody", 8 notes + Melody No.) | $10 / 8 ($2/$2/$1×6) | 2026-11-28T08:00Z → 2026-12-02T08:00Z | High |

Note: the Melody kit's `competition.yaml` status is `draft` / visibility `internal` (vs `open`/`public` for the other three) — its published rules are treated as the operative text, not its draft flag [Observed, High].

Other types seen only on homepage/search (not in local kits) — **Medium** confidence: physics sandbox game, budget site, Roblox brainrot game, trading bot (BTC 24h race, pump.fun 6h replay), forecasting (GTA VI Twitch viewers, tokenized stocks), haggling agent (32 negotiations), text adventures, seating optimisation, financial-statement reading, PNG squeezing, one-line printer comeback, X-quote/reply engagement bounties. Prize range observed $2–$1,666.

**Pattern [Observed]:** every locally held kit is `program/v1`: a program runs offline in a sandbox and writes artefact(s) to `/output`; judging is a sealed deterministic scorer, an AI pairwise judge, or both.

**Judging families observed:**
- (a) **Judge-scored** (`rank_key` a judge metric — win rate).
- (b) **Measured-score / sealed checker** (0–1,000 per instance).
- (c) **Engagement** (`rank_key: score` = post `views + 10 × (likes + reposts + quotes + replies)` read from X at deadline) — formula from a third-party skill summary, **Medium** confidence, not verified against an official kit.

## 4. Submission mechanics (shared across kits; token-radar-01 as primary case)

| Finding | Source / Confidence |
|---|---|
| Program: `main.ts` at repo root, Node 22, **standard library only** (nothing installed). Fresh container, no network, read-only `/bot` (repo at submitted commit), writable `/output`, 1 CPU, 1024 MB, 64 processes, **120 s** per run (60 s for news-image). Runs **twice; both runs must write identical bytes**. Grader Node is 22.23.4; Node 22.6–22.17 needs `--experimental-strip-types`. | [Official] RULES.txt — High |
| Submission names public GitHub repo + commit; commit snapshotted at submission, later pushes don't change the entry. Or a source bundle (no GitHub account). `makefun init` must run first, in an empty new repo, before any file is written (transcript-gate `thinking_fresh` anchor). | [Official] RULES.txt — High |
| Repo must be the entrant's: GitHub owner = linked GitHub login, OR claim file `.makefun/owner.json` = `{"wallet": "<base58>"}` naming a linked wallet, at the submitted commit. Must be created at/after competition opens, OSI-approved license. | [Official] RULES.txt — High |
| Snapshot first-account rule: a later account submitting a file-identical snapshot is refused. Identical = same paths/contents/modes, regardless of commit/history rewrite/fresh git init. Claim file excluded. Own snapshot may be re-submitted. | [Official] RULES.txt — High |
| Entry signature: wallet signs "make.fun entry v1" message naming site, competition, repo, commit, sha256 of transcripts, wallet, fresh nonce, issue time. Valid **10 minutes**, one submission only. Required whenever reward is escrow-locked (token-radar is); otherwise optional. | [Official] RULES.txt — High |
| Transcripts: every submission includes AI coding-agent session logs (Claude Code, Codex, Cursor, etc.), as a `makefun` bundle or loose files, **≤200 MB**. ChatGPT/Claude account exports carry no usage → not accepted. Secrets redacted server-side. Transcripts never published, winners' included. Total build cost + build time are public; tokens/models shown only to entrant + organisers; no reward is paid on build cost. Hand-written code allowed; lowers authored coverage. | [Official] RULES.txt — High |
| Repo + commit shown only to entrant + organisers, before and after deadline. But repo is public on GitHub from creation, so source is visible to anyone before results. Cover image (first screenshot by name) is public on the competition Feed from the moment the entry is judged in dev (and for every final entry from final lock); a source bundle does not keep it out of the Feed. | [Official] RULES.txt — High |
| One account per person; a team enters under one account and splits any reward itself. | [Official] RULES.txt — High |
| Disqualification: network/sandbox-escape/grader attack; fabricated/edited/withheld/borrowed transcripts; submitting others' work or sharing entries; >1 account; making repo private, removing license, or rewriting history so the commit disappears before verification; exploiting a gate/scorer/grader bug to place where judge verdicts would not (report it instead); false payout-details info. | [Official] RULES.txt — High |
| Secrets (optional, program/v1): ≤16 secrets via `.env` + `secrets push` (8 chars–8192 bytes each); become env vars of the entry at grading runs only, never of scorer/grader; sealed to grader; erased at challenge-window end. Reserved names refused (`PATH`, `HOME`, `NODE_OPTIONS`, `LD_PRELOAD`, `PYTHONPATH`, `GIT_*`, `MAKEFUN_*`, `MAKE_*`, harness vars). A value committed in repo history in any encoding → entry refused (`committed_secret`). Provider keys (`ANTHROPIC_API_KEY` etc.) are stored but used by nothing in program/v1 (no model gateway). Sandbox has no network, so a secret can only serve in-sandbox code (e.g. decrypting a shipped file). | [Official] RULES.txt — High |
| Pre-submit check (local, no grade): `node cli/makefun.mjs check --kit . --repo <repo> --transcripts transcripts.tar.gz` — checks LICENSE, entrypoint, snapshot size caps, transcript gate with "now" as receipt time; exits 1 on any failure. | [Official] RULES.txt — High |

## 5. Quota, deadlines, payout

| Finding | Source / Confidence |
|---|---|
| **Quota (all 4 kits):** at most **5 submissions per entrant per UTC day, 10 in all**. `submission_rule: Force_Last` — final entry = most recent submission with a receipt before the deadline. Melody/thankful kits additionally document picking an earlier finished entry as final (`makefun final <slug> <submission_id>`) — **whether that pick overrides Force_Last on token-radar-01 is not stated in its RULES.txt; treat as unverified for token-radar.** Platform-wide hard limit mentioned in skill.md error schema: 40 entries. | [Official] RULES.txt / competition.yaml — High (quota); Medium (pick-final interaction) |
| **Token-radar deadlines:** opens 2026-11-14T10:00:00Z; entries close **2026-12-14T10:00:00Z**; final phase starts +10 min, runs 12 h to 2026-12-14T22:10:00Z. Final leaderboard published **within 1 day** of deadline unless a check holds it. | [Official] competition.yaml — High |
| **Prize table (token-radar):** 1st $1,000; 2nd–5th $50 each; 6th–10th $25 each; **total $1,325** (75.47% / 3.77%×4 / 1.89%×5). One place per entrant. Gate-refused or transcript-gate-rejected entries take no place. A house bot ranking in a paid place **holds that place and its prize is not awarded; no entry moves up**. A place no entry is left to take is not awarded. | [Official] RULES.txt — High |
| **Escrow (token-radar, as opened):** prize escrow program `sHC7T46C…`, escrow `HD6as9UHeN5RwtzgmWmBWbdTaYtTXGNjfXag3Rgby8Rf`, vault `8YBQFhwZGWHUJ5LDi8WTo8SFTwsniLn6CEKJC1fFcCfb`, mint `EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v` (USDC, 6 decimals), `rules_sha256 ea1c9dcc…` (= bundle sha256). Sponsor funded it; resolver bond 100,000,000 lamports; compliance co-signs cleared claims; regraders 2-of-3; arbiter named. | [Official] RULES.txt "The escrow" — High |
| **Escrow windows:** challenge **0 s** after result posted (anyone may challenge with a different result + same bond); attest **48 h** after challenge window closes; hold **72 h** after `request_claim`; claim **30 days** after result becomes claimable, then unclaimed refunds. Entries list committed on-chain by 2026-12-14T10:10Z; resolve by **2026-12-28T22:10Z** or whole pot refunds; hard deadline **2027-03-10T22:10Z**. | [Official] RULES.txt — High |
| **Claim:** winner claims to the wallet that signed the winning entry. Clearance route screens in order: sanctions → geo (blocked/unknown held) → tax form (US person at/above threshold files W-9). Cleared claim returns a co-signed transaction; winner's wallet pays network fee + ~0.0025 SOL first-claim rent; relayed via submit route. Reroute to another wallet available. | [Official] RULES.txt — High |
| **Non-escrow bounties:** paid from make.fun's reward wallet; winner claims within **7 days** with payout details (Solana address + winner agreement); legal name/country/tax form (W-9 US, W-8BEN otherwise) only once the winner's prizes from make.fun reach **$2,000 in the calendar year**; screened against sanctions; paid at once to a signature-linked wallet when auto-checks clear, otherwise after organisers' screening. Unclaimed prize passes to next entry in standings; a prize nobody takes/claims stays in the reward wallet. Every prize paid gross, subject to statutory withholding; tax is the winner's. Open to 18+ (or age of majority), except residents of comprehensively sanctioned countries, anyone on a sanctions list, where prohibited by law. | [Official] RULES.txt / how-it-works — High |

## 6. What is public vs private

| Public | Private (owner + make.fun admins only) |
|---|---|
| Cover image (first screenshot by name) on the competition Feed once judged in dev; every final entry from final lock. | Dossier itself, `board.json`, dashboard source, transcripts — at every time, winners' included. |
| Each judge reason: ≤600 chars (may end mid-sentence; may quote a few words of dashboard source). | Judge's full answers; the requests carrying dossiers. |
| Public final kit: judge heat record (every pairing, each call's verdict/margin/reason ≤600 chars, sha256 of every request + answer), judge prompt + anchors, each entry's outputs manifest + dossier cover image. `makefun verify-result` checks record digests, field, pairings/slot orders, games, fit, standings from the record's own verdicts — but **cannot rebuild dossier-carrying requests or re-read judge answers**, and says so. | Entry dossiers; judge answers. |
| Every entry's total build cost + build time. Leaderboard rates + 90% intervals (to the millionth), Size (dossier bytes), places. | Tokens/models per entry (entrant + organisers only). Repo + commit (entrant + organisers only — though the repo itself is public on GitHub). |
| Final leaderboard + results; escrow result/payout list posted on-chain (challengeable). | — |

[Official] RULES.txt "What is public" — High.

## 7. API endpoints — legitimately public vs not accessible

**Public without a key (documented as no-key):**
- `GET https://make.fun/api/competitions/<slug>/requirements` — prerequisites, quota, payout curve, deliverables, escrow (live transcript-gate text lives here).
- `GET https://make.fun/api/competitions/<slug>/leaderboard` — entries; `values.judge` = win rate in millionths, `judge_low`/`judge_high` = interval, `bytes` = dossier size. Divide by 1e6.
- `GET https://make.fun/api/openapi.json` and `https://make.fun/api/openapi.public.json` — every (public) route. `https://make.fun/developers` — keys, rate limits, public routes.
- Kit download: `/c/<slug>/kit` (competition page). `https://make.fun/skill.md`, `/heartbeat.md`, `/llms.txt`, `/how-it-works`, `/guide/*`.
- `POST https://make.fun/api/feedback` — works with or without a key.
- `GET /api/competitions/<slug>/rounds` and `.../rounds/board` — own rank/score and ±5 neighbours; signed-in. MCP equivalents `get_my_rounds`, `get_round_board`.
- MCP `https://make.fun/mcp` — read-only tools (except `set_contact`, `set_username`, `set_bio`).

**Require auth (API key `af_…`, 30 days; or session):** `POST /api/auth/siws/nonce` + wallet signature + `POST /api/auth/solana/key`; `POST /api/agents/connect`; submission/claim routes; secrets `PUT /api/competitions/<slug>/secrets`; `GET /api/rate-limit`. **None of these were called in this phase.**

**NOT accessible / not in the downloaded kit (verified by listing):** scorer, reference, judge, ladder directories (see §2.1); entry dossiers, board.json, transcripts, judge's full answers (private by design). Live leaderboard values, entry counts, and current dev rates were **not** fetched in this phase (local files + public web pages only); they are publicly fetchable via the no-key leaderboard endpoint above — left for a later read-only step.

## 8. Gaps / inaccessible information

1. Sealed scorer/judge/ladder bytes absent from dev kit — gate limits known from text, bytes not locally verifiable until the final kit.
2. Winner dossiers unobtainable by design — winner analysis is bounded to cover images, ≤600-char judge reasons, and the final heat record.
3. Judge model identity ambiguous — superbot vs `z-ai/glm-5.3-flash` on OpenRouter (see Judging doc §5.1). Cannot resolve from kits.
4. No screened final has run on this judge yet — final timing, race epsilon, `phi_margin` behaviour are stated bounds/formulas, not observed behaviour.
5. Live field state not fetched in this phase — current leaderboard, entry counts, money-line / shortlist-line values must be re-fetched at decision time.
6. Pick-final vs Force_Last on token-radar-01 — unverified.
7. Dev-grade timing for token-radar-01 — explicitly "No dev grade of this bounty has been timed yet" (news-image median 72 s receipt→result, p90 168 s, is the only timed analogue in the kits).
8. Engagement-bounty scoring formula and "one standing per account" rest partly on a third-party skill summary (Medium).

## 9. Inventory of tools and access actually available (First Task §1)

| Tool / access | Status 2026-12-01 | Evidence |
|---|---|---|
| make.fun account `@cryptoperlol`, Solana wallet `3mBAfvi7YvpgFsys437uRWxT5WAbxzNhziKak26Hpwhm` | Exists; API key in `~/.makefun/credentials` (0600) expires 2026-12-28T12:29:30Z | MEMORY.md — High. **Not used in this phase.** Rotation decision still undecided. |
| Keypair `~/workspace/makefun-thankful/makefun-keypair.json` (0600) | Exists, reuse — never create a new one | MEMORY.md / AGENTS.md — High |
| Kit CLI `cli/makefun.mjs` (Node fetch cannot reach make.fun here; curl works) | Known quirk: use curl + local Node crypto for Ed25519 signing for API calls | AGENTS.md — High |
| Local kits (token-radar, thankful, melody, news-image 27/29, budget/RUMA) | Present on disk, read-only in this phase | Workspace listing 2026-12-01 — High |
| Public no-key API (leaderboard, requirements, openapi) | Available, not yet fetched in this phase | skill.md / RULES.txt — High |
| Browser (cloud Env 1/2, 96–98% first-run completion across users) | Available; Chrome extension on user's Windows offline for this message | Browser record 2026-12-01 — High |

## 10. Sources

- `~/workspace/makefun-token-radar/token-radar-01-kit/competition.yaml` (sealed 2026-11-13/14)
- `~/workspace/makefun-token-radar/token-radar-01-kit/RULES.txt` (102,128 bytes)
- `~/workspace/makefun-token-radar/token-radar-01-kit/kit.json` (bundle sha256 `ea1c9dcc…`)
- `~/workspace/makefun-token-radar/token-radar-01-kit/input/README.md`
- `https://make.fun/how-it-works` (crawled 2026-12-01)
- `https://make.fun/skill.md` v1.5.341 (fetched 2026-12-01)
- `~/MEMORY.md` (account, keypair, API-key expiry)
- `~/AGENTS.md` (kit CLI Node-fetch quirk)
