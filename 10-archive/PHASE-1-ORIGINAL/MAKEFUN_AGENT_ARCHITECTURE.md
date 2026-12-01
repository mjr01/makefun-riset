# MAKEFUN_AGENT_ARCHITECTURE.md

> **Project:** Make.fun Autonomous Competition Hunter — Phase 1, Research Only
> **Research date:** 2026-12-01 (WIB) | **Status:** READ-ONLY — architecture design proposal
> **Design rule:** do not create more agents than the work needs. One agent can run a stage well if its mandate, inputs, and pass criteria are explicit. Separation is required only where independence matters (audit) or where authority differs (submission spends quota; research does not).

## 1. Recommended shape: 6 roles, not 10

The brief listed 10 candidate roles. Consolidation, with reasons:

| Role | Owns (workflow stages) | Why separate / why merged |
|---|---|---|
| **Scout Agent** | DISCOVERY | Read-only catalogue scanning; needs different tools (live leaderboard/requirements endpoints, kit downloads) from builders. Keep separate. |
| **Research Agent** (merges Competition Research + Judging Intelligence + Winner Analyst) | COMPETITION ANALYSIS, RUBRIC EXTRACTION, WINNER ANALYSIS | All three are read-only analysis of the same kit + leaderboard + cover images. Splitting them triples handoff loss for no independence gain. One agent, three checklists. |
| **Strategy Agent** | STRATEGY, PROJECT PLANNING | Turns research into a buildable plan with rubric mapping, evidence plan, transcript plan, quota budget. |
| **Builder Agent** | BUILD | Writes the code. Must be the agent whose sessions become the transcripts — so the Builder is also the transcript owner. |
| **QA + Independent Auditor** (two agents, one shared test harness) | TESTING (QA), INDEPENDENT AUDIT (Auditor) | QA may be the Builder's peer; the **Auditor must be a different agent with no build involvement**, read-only mandate, verdict A/B/C. This separation is non-negotiable — it is what made the V6 second audit catch S2-M2/M3/M4/M10 that the first audit missed. |
| **Submission Manager** | FINAL REVIEW support, SUBMISSION, POSTMORTEM intake | The only role that spends quota or touches credentials. Smallest authority, tightest logging. Postmortem is written with the Learning Agent (below). |
| **Learning Agent** (shared memory owner) | POSTMORTEM, LEARNING SYSTEM | Owns the long-term memory schema (see Learning System doc). Every other role writes to it through the Learning Agent's format, so lessons stay comparable across competitions. |

**Not created as separate agents:** Judging Intelligence, Winner Analyst, Competition Research (merged into Research Agent); QA is a role, not a standing agent — it is staffed per build from a fresh agent with the test harness.

## 2. Role contracts

Each role gets, in writing, before it starts: **mandate, inputs, outputs, pass criteria, authority limits, and stop conditions**. The V6 audit history shows why: the second audit's verdict B was useful precisely because its mandate (read-only, verdict A/B/C, separate report) was explicit and its auditor had no build involvement.

| Role | May do | May NOT do (without separate explicit user approval) |
|---|---|---|
| Scout | Read public catalogue, download kits, fetch no-key leaderboard/requirements | Register, log in, submit, use quota, use credentials |
| Research | Read kits, leaderboards, cover images, postmortems, audit reports; web search public sources | Modify any repo, fetch authed endpoints, submit |
| Strategy | Write strategy/plan docs | Build code, submit, spend quota |
| Builder | Write code, run local builds, run local tests, write transcripts (by working) | Submit, use quota, copy another entry's files, use credentials |
| QA | Run test suite, determinism checks, screenshot review | Modify the entry (reports failures; Builder fixes) |
| Auditor | Read everything, re-compute invariants independently, write audit report with verdict | Modify the entry, submit, use API/leaderboard/quota/credentials |
| Submission Manager | Run kit `check`, bundle transcripts, submit *after* final-review approval, record receipt | Submit without approval, restore an old version via Force_Last without fresh approval, spend quota on cosmetics |
| Learning | Read all stage outputs, write postmortem + memory entries | Modify entries, submit |

## 3. Communication and handoffs

- **Handoff = a document, not a chat message.** Each stage ends with a dated file in the competition's workspace (strategy doc, test report, audit report). The next role reads the file; it does not rely on a summary.
- **Every handoff carries:** what was done, what was verified independently (not copied), what is still unknown, and the exact numbers the next stage needs (rates, lines, gaps, byte counts, submission IDs).
- **No role reports a total it did not recompute.** Totals (judged/accepted/duplicate, ratings, ranks) are recomputed from distinct submission IDs via the API or saved files — never copied from an earlier report. (Cf. scheduled-bounty verdict-accounting skill.)
- **Coordinator pattern:** for a multi-agent build, one coordinator owns the stage sequence and the stop conditions; it does not do the build itself. Sub-agents report to it; it reports to the user. This is the pattern used for V6 Option D build → audit → remediation → re-audit, and it worked because each sub-agent's mandate was bounded.

## 4. Tools each role needs

| Tool / access | Roles that need it | Notes |
|---|---|---|
| `browser.search` / `browser.open` (public pages) | Scout, Research | Public docs, catalogue, skill.md |
| No-key API: leaderboard, requirements, openapi | Scout, Research, Submission Manager (read) | Fetch live lines at decision time; never in the research phase without a reason |
| Kit CLI `cli/makefun.mjs` (`check`, `init`, `bundle`) | Builder (local `check` only in testing), Submission Manager | `init`/`bundle`/`submit` are submission-path commands — never in research |
| Local Node + curl (kit CLI Node fetch cannot reach make.fun here) | Builder, Submission Manager | See AGENTS.md quirk; curl + local Node crypto for Ed25519 signing |
| Git (isolated worktree per version) | Builder, QA, Auditor | V6 used an isolated worktree; HEAD + snapshot SHA verified in preflight |
| Screenshot / headless browser | Builder, QA | Three screenshots per entry; first-screenshot review |
| Secure Vault / `~/.makefun/credentials` | Submission Manager only | API key expires 2026-12-28; rotation undecided — Submission Manager must check expiry before any submission-path work |
| Solana keypair (0600) | Submission Manager only | Reuse existing keypair; never create a new one |

## 5. Safety rails (always on)

Adapted from the user's `on_chain_safety_rails` custom skill — they apply to this hunter wherever value moves:
- **User-funds-only:** no transaction, payment, or bet without explicit approval for that specific action.
- **Simulate-before-send:** value-0 simulation / dry run before any on-chain or submission action.
- **Confirm-before-sign:** no signature without the user seeing the exact message and its consequences.
- **Fail-closed:** if recipient, chain, token, amount, competition, or version is ambiguous, stop — do not guess.
- **Minimal approvals:** no unlimited approvals, no broad scopes.
- **No keys/seed in chat:** credentials live in the Secure Vault / 0600 files only; claim codes live in 0600 receipt files only, never in chat.

Additional hunter-specific rails:
- **Research ≠ submission:** a research approval never authorises a submission; an implementation approval never authorises a submission; each submission needs its own approval with live gap numbers.
- **No quota for cosmetics:** a submission that only hides a bad metric is refused by the Submission Manager and reported to the user.
- **No private-data exfiltration:** dossiers, boards, transcripts, and judge answers are private by design — the hunter never publishes them, never uploads them to a third-party host, and never uses them to train a shared model.

## 6. Scaling: what changes with volume

- **1 competition at a time (now):** the 6-role shape above, one coordinator.
- **Daily recurring (news image class):** the same roles, but Strategy becomes a template (fixed rubric map, fixed image pipeline) and the Builder becomes a parameterised run — the human decision shrinks to "run today's version? yes/no" against the live lines.
- **Many competitions in parallel:** one Scout feeds many Research/Strategy tracks; Builder capacity is the bottleneck (each build needs its own session window + transcripts). Do not parallelise builds that share a transcript session — `thinking_in_window` and `thinking_fresh` tie transcripts to one competition's window and one kit-init anchor.

## 7. Sources

- V6 Option D build → audit → remediation → re-audit history (coordinator + independent auditor pattern)
- `~/workspace/custom-skills/on_chain_safety_rails/SKILL.md`
- `~/workspace/custom-skills/scheduled_bounty_verdict_accounting/SKILL.md`
- `~/workspace/makefun-token-radar/token-radar-01-kit/RULES.txt` (transcript gate, quota, submission)
- `~/AGENTS.md` (kit CLI quirk, keypair reuse)
