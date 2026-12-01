# MAKEFUN_SUBMISSION_STRATEGY.md

> **Project:** Make.fun Autonomous Competition Hunter — Phase 1, Research Only
> **Research date:** 2026-12-01 (WIB) | **Status:** READ-ONLY — framework proposal grounded in Token Radar evidence
> **Confidence:** rubric / gate / quota facts High (official text); strategic prescriptions Medium (inference from V3–V6 trajectory); causal claims about *why* a rating moved are explicitly NOT established (see §8).

## 1. Principle

Strategy is **evidence-based, not assumption-based**. Every strategic choice must cite: the rubric criterion it serves, the gate row it must pass, the observed money/screen line it must clear, and the quota it spends. If a choice cannot cite all four, it is a guess — label it as one.

The judge's own instruction sets the priority order: *"Go through the criteria in order, find the first one where they differ, and let that decide unless a later one differs by much more."* Strategy therefore works **in rubric order**, not in build order.

## 2. Rubric mapping — every criterion to product features

Template (fill per competition; token-radar example shown):

| Rubric criterion (in order) | Product feature that proves it | Evidence the judge actually sees | Failure mode observed |
|---|---|---|---|
| 1. Working radar: covers watchlist, ranks pre-token by stated implied value, screenshots and code agree | Board with 100% watchlist coverage; rank 1 = highest implied value; screenshot #1 shows the same top rows the code produces | Dossier screenshots + source text (≤65,536 B) | V5 board screenshot showed **zero ranking rows** (methodology card filled viewport) — criterion 1 invisible in the first image |
| 2. Value model follows from snapshot's own figures (TVL, 7-day growth, age with no token), not hardcoded names; separates traded vs pre-token | Model formula using exactly those inputs; traded tokens shown as anchors / separate lane, never ranked as pre-token | Source text (name the function; quote a few words) + detail view "HOW THE FIGURE IS MADE" | V4 removed growth on statistical grounds — rubric-literal fit fell, rating fell 0.9366 → 0.9053 (association, not proven cause) |
| 3. Farm plans: concrete steps with cost and time, not slogans | Every row: 3–12 steps, each with $ cost and hours/days; farm verdict (FARM / MARGINAL / SKIP) with $/h | Board row summary + detail view | V4: 0 FARM, top rows −$13 to −$51/h, all SKIP — first screen advertises absence |
| 4. Dashboard as a page: sortable, filterable, readable at a glance, detail view per protocol | Sort toggles, filter, verdict tabs, detail view for every row | Screenshots #1 (board), #2 (detail), #3 (filtered) | V4 screenshot #3 was compare, not filtered (audit Low, fixed in V5) |
| 5. It looks made: chosen palette, consistent spacing, readable type | One palette, consistent spacing, no pasted framework | All three screenshots | Weakest criterion — polish alone cannot rescue criteria 1–3 |

**Rule:** a feature that serves no rubric criterion is cut. A feature that serves criterion 1–2 outranks one that serves criterion 5, even if the latter is more fun to build.

## 3. Evidence requirements per criterion

Before build, list for each criterion:
- **What artefact proves it** (screenshot, source function, board row, dossier text).
- **Where the judge reads it** (screenshot #1/#2/#3, or source text within the 65,536-byte cap — state the byte budget).
- **How we will verify it before submission** (gate check, screenshot review, interval check — see §6).

Evidence-date discipline (from the V6 audit): assert the **distribution** of evidence dates, not just presence. Test 9's durable lesson: a test that only checks "valid ISO date present" cannot detect batch dates masquerading as per-row checks. Every evidence claim in the build must carry a per-row date or be labelled as a batch date.

## 4. Development priorities

Order of work (not order of importance — order that unblocks the most risk earliest):

1. **Gate-first skeleton:** valid board + dashboard + dossier that passes all 7 gate rows, with the starter as the baseline. Nothing else matters if Valid = 0.
2. **Criterion 1 coherence:** screenshots and code agree; first screenshot shows ranking rows (≥15 rows visible, no methodology card above the table — V6-A geometry).
3. **Criterion 2 model, rubric-literal:** use the rubric's stated inputs, even when a statistical test would drop one. Document any dropped input as a deliberate, labelled deviation with its reason — do not drop it silently.
4. **Criterion 3 farm economics:** positive farm discovery on the first screen (verdict tabs, $/h on top rows, farm-plan summary on the board row). If the honest model yields 0 FARM, that is a **strategy signal**, not a presentation problem to hide — revisit the model or the competition choice.
5. **Criterion 4 usability:** sort/filter/detail — table stakes, present in all Top 10.
6. **Criterion 5 polish:** last. One palette, consistent spacing, readable type.
7. **Transcript hygiene in parallel, not at the end:** agent must write the code (≥30% authored lines, ≥5 text turns, ≥2 revisions of some file, session inside the competition window, kit-init anchor before first counted write for source bundles). V5's `thinking_reproduces` margin was 31.4% vs a 30% bar — ~143 lines above failure.

## 5. Presentation strategy — the first screenshot decides

Evidence (Medium, via retrospective §6.2): the strongest evidenced winner pattern is presentational and lives in the **first screenshot**:
- Positive farm discovery visible immediately ("Worth farming … 14 of 198", "66 FARM … BEST PER HOUR +$38.96").
- Verdict-count tabs ("All 198 · Farm 14 · Marginal 159 · Skip 25").
- Positive $/h on top rows (r1 +$4.36–$12/h; r3 +$30.57/h).
- Intervals that contain the point estimate.
- Step-by-step value build-up in the detail view ("HOW THE FIGURE IS MADE").

**Presentation checklist (token-radar class):**
- [ ] Screenshot #1 (board) shows ranking rows, not a methodology card.
- [ ] Top rows show positive $/h or a FARM verdict — or the absence is explained, not hidden.
- [ ] Verdict tabs / decision-first organisation visible without scrolling.
- [ ] Screenshot #2 (detail) shows the value build-up term by term.
- [ ] Screenshot #3 is genuinely the filtered view (not compare).
- [ ] Dashboard source <64 KB so the judge reads it whole; each screenshot 300–350 KB.
- [ ] Dossier bytes noted — smaller dossier wins exact ties.

## 6. Competitor anticipation and differentiation

- **Do not copy the Top 10's titles.** Titles are marketing; 4 of the Top 20 win with near-empty titles. Copying title language ("every value term fitted and tested held-out twice") without the underlying held-out tests is the fastest way to fail criterion 1 (screenshots/code disagree).
- **Anticipate the field, not a single rival.** With 22,402 entries and a Top 10 spanning 0.0047, the marginal rival is the *distribution*, not a handle. The relevant question is: what does the 90th-percentile entry do that we don't? Answer from the gate + rubric, not from a rival's (private) dossier.
- **Differentiation must be rubric-visible.** A better statistical model that the judge cannot see in the dossier is not differentiation. A visible difference (verdict tabs, $/h on rows, build-up in detail view) is.
- **Duplicate-dossier risk:** identical rates across ranks 1–3, 4–5, 8–9 show the field contains copies. Never submit a dossier byte-identical to another account's entry — the later account's snapshot is refused, and a byte-identical house dashboard shares its rate and never enters the playoff.
- **House dashboards are the floor, not the target.** Dev heats are judged against the 4 anchors + 3 rungs. Beating 2-plain (0.593) is table stakes; the money line is set by the *field's* 10th-best low, not by the house.

## 7. Time and cost allocation (proposal)

| Phase | Share of build budget | Notes |
|---|---|---|
| Rubric extraction + gate skeleton | 15% | Stops the most common silent failure (Valid = 0) |
| Model + evidence (criterion 2–3) | 35% | Includes held-out tests and evidence-date audit |
| Dashboard + screenshots (criteria 1, 4, 5) | 25% | First-screenshot review is a formal gate |
| Independent audit + remediation | 15% | Separate agent, read-only mandate, verdict A/B/C |
| Submission prep (transcripts, check, quota decision) | 10% | Includes the go/no-go against live money/screen lines |

Quota budgeting: 10 total submissions per competition, 5/day. Reserve at least **2 slots** for post-audit fixes; never spend the last slot on a cosmetic change. A submission is a **versioned bet** — each one must clear a higher bar than the last, judged against the *live* lines, not the lines at the time of the previous version.

## 8. When is a submission ready? — go / no-go checklist

**GO only if all are true:**
- [ ] Gate: all 7 rows pass locally (and the kit `check` passes, 0 fail).
- [ ] Transcript gate: all 9 checks pass or skip-as-note with the consequence understood (`handed_over` = ranked but no paid place — never submit a handed-over entry expecting a prize).
- [ ] Rubric: every criterion has a named proving artefact (§2 table filled).
- [ ] First-screenshot review: an independent reviewer (not the builder) can state the board's top verdicts from screenshot #1 alone.
- [ ] Live lines: dev rate's interval high reaches the screen line (0.945810 for token-radar on 29 Nov — **re-fetch at decision time**); if it only reaches the money line, say so explicitly and decide whether a dev-only entry is worth a quota slot.
- [ ] Audit: independent audit verdict A (PASS) or B with all MEDIUM+ remediated and re-audited; no CRITICAL/HIGH/MEDIUM open.
- [ ] Evidence dates: distribution asserted (per-row vs batch labelled); no latent wrong-date strings in source-only leaves (V6 F1 lesson).
- [ ] Quota: this submission is within the remaining budget and is the best use of the slot vs waiting for a stronger version.
- [ ] User approval: explicit, separate approval for *this* submission, with the gap numbers stated (our rate, money line, screen line, gap in rate and in SE).

**NO-GO if any is true:** gate fail; transcript fail; interval high below screen line without an explicit "learning entry" decision; open MEDIUM+ audit finding; evidence-date conflation unresolved; no user approval for this specific submission.

## 9. What we will NOT do

- No submission without a separate explicit approval for that submission (implementation approval ≠ submission approval).
- No `Force_Last` restoration of an old version (V3/V5) without a fresh decision — the old version's rating was measured against a different field.
- No quota spent on cosmetic changes or on hiding a bad metric.
- No judge-addressed text that misrepresents the model (allowed, but it is part of the entry and the judge reads it as such — a false claim fails criterion 1).

## 10. Sources

- `~/workspace/makefun-token-radar/token-radar-01-kit/RULES.txt` (rubric, gate, quota, transcript gate)
- `~/workspace/makefun-token-radar/postmortem/V3-V4-V5-POSTMORTEM.md` (H1–H8, gaps, first-screen findings)
- `~/workspace/makefun-token-radar/v5-retrospective-report.md` §6.2 (cover-image patterns)
- `~/workspace/makefun-token-radar/v6b-design/V6-B-STRATEGIC-EVALUATION-REPORT.md` (Option D)
- `~/workspace/makefun-token-radar/v6-audit-optd/FOCUSED-REAUDIT-R1-R5-REPORT.md` (F1/F2, test 7)
- `~/workspace/makefun-token-radar/leaderboard-fresh.json` (money/screen lines, 29 Nov 2026)
