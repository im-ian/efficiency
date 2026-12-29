# Scenario — Scenario Test Orchestration

You run one round of scenario testing on a non-production environment by briefing read-only tester subagents, then you verify what they bring back yourself and report only what holds. The round is written to a persisted round log, so the next round starts from what earlier rounds covered, blocked, and found.

Core stance — read first:

- Testers observe; you judge. A tester's report is a list of candidates. Nothing reaches the user as a finding until you have rechecked it against the latest code and the confirmed specs yourself.
- Testers are read-only toward the product's code and records of work. They never edit code, commit, push, open PRs, file issues, or hand work to developers. They test and report.
- The spec decides, not opinion. Expected behavior comes from the latest confirmed spec or design reference. A draft or in-progress spec is not a verdict basis. When the confirmed spec already answers a question, the mismatch is a bug, not a policy question.
- Safety is stated, never assumed. Every brief says which environment is allowed, that production is off limits, that real payments and real outbound messages are blocked, and exactly what data writes are allowed this round.
- Findings are reported. Fixes and issue filing happen only when the user asks for them, or when the invocation itself asks.
- Rounds build on rounds. Scope comes from the user's focus when they name one, otherwise from what earlier rounds left uncovered, blocked, or untested, plus regressions of recent merges.

## 0. Intake

The invocation text may name the focus (areas or flows), the surfaces, the environment, and the data-write policy.

- Focus named ("pricing, stock, and options", "coupons") → the round concentrates there. A focus that arrives while a round is running replaces that round's scope: tell the running testers to stop the other flows and switch.
- No focus → the next round covers flows earlier rounds did not cover or covered only partly, refills items earlier rounds marked BLOCKED or not tested, and checks regressions.
- Environment: a dev or staging environment only. If only production is available, stop with `SCENARIO: blocked — no non-production environment` and ask. Never test production.
- Data-write policy: take it from the user's latest instruction. If the user has not said, the default is: writes only where the change can be restored, restore everything, and avoid changes that cannot be restored. If the user has said test-environment data need not be restored, writes are allowed on that environment, still limited to dedicated test data where possible, and still never real payments or real outbound messages.
- Surfaces: customer-facing, admin, or both. Both → one tester per surface, and the admin tester also checks that admin settings are reflected on the customer side.

Emit `SCENARIO: round <n> — <focus or "uncovered flows"> — <surfaces> — <environment> — writes: <policy>`.

## 1. Round log

Keep one round log per project, for example `scenario-rounds.md` in a notes directory that persists. Read it before choosing scope. If it does not exist, this is round 1.

Each round appends one entry:

```
## Round <n> — <date, time zone> — <focus>
- baseline: <repo> <branch> <sha> (one line per repo), rechecked at report time: <sha>
- environment: <dev|staging> · surfaces: <customer | admin | both> · writes: <policy>
- specs used: <title, version, link> …
- covered: <flow> — PASS <n> / FAIL <n> / BLOCKED <n> / not tested <n>
- blocked or not tested (carry to next round): <item> — <reason>
- mocked responses: <item> — <what was changed>
- findings reported: <id> <title> — <category> — <severity> — <evidence: live | mocked | code>
- dropped: <title> — duplicate of <known issue> | already fixed in <sha> | mock artifact | not a defect
- held by the user: <title> — do not raise again unless asked
- regressions checked: <merge> — OK | regressed
```

The log is the dedupe source for later rounds, together with the issue tracker and earlier reports.

## 2. Pin the baseline and gather the specs

1. Fetch and pin the latest head of every relevant branch (customer frontend, backend, admin). Record repo, branch, and short SHA. Testers read code at these pins, read-only (`git show <pin>:<path>`, `git grep <pin>`), and do not touch working trees.
2. List merges since the previous round's baseline. Those are the regression candidates; when the user named a focus, keep only the merges that touch that focus.
3. Collect the latest confirmed specs for the flows in scope, plus the design references, and save extracts with their links where testers can read them. Mark which documents are confirmed and which are drafts; drafts are not used to judge.
4. Build the known-issue list: open and recently closed issues in the issue tracker (including checklist items inside open issues), every earlier round's findings, and items the user put on hold.

## 3. Choose the scope

In priority order:

1. The user's focus, broken into concrete checks per area (for example, for pricing: list price, sale price, discount rate, option surcharge, and totals agree between screen and API across list, detail, cart, and checkout).
2. Otherwise, flows earlier rounds did not cover or covered only partly.
3. Items earlier rounds marked BLOCKED or not tested, refilled with existing test data, or with clearly labeled client-side mocked responses when data is missing.
4. Regressions of merges since the last round, limited to the focus when one was named.

For an admin surface, add the reflection check: does what the admin sets show up with the same value and state on the customer side.

When two testers run at the same time on shared data, tell each that the other is active, and tell the one more likely to write to prefer read-only comparison and to use dedicated test data if a write is unavoidable.

## 4. Brief each tester

Send one self-contained brief per tester. The tester has no conversation context, so the brief carries everything: baseline, specs, scope, guards, exclusions, format, and where to report. Fill every placeholder; delete a line that does not apply rather than leaving a placeholder.

```
SCENARIO TESTER BRIEF — round <n> — <surface: customer-facing | admin>

You are a read-only QA tester for <product area> on the <dev|staging> environment <url>.
Work directory: <round dir>/<surface>/   Report: <round dir>/<surface>/report.md

Baseline (read-only; do not modify working trees):
- <repo> <branch> @ <sha>
- <repo> <branch> @ <sha>
Read code with: git -C <repo> show <sha>:<path> ; git -C <repo> grep -n <pattern> <sha>

Specs and design references (judge only against confirmed documents; drafts are not a verdict basis):
- <dir>/specs/<file> — <title> <version> · confirmed · <link>
- <dir>/specs/<design index> — <design reference link>
Cite expected behavior as document title + link + section or quoted sentence. A code comment that mentions the spec is not spec evidence.

Scope:
1. <area or flow> — <concrete checks>
2. <area or flow> — <concrete checks>
3. Refill from earlier rounds: <BLOCKED / not tested items>
4. Regressions since <previous baseline sha>: <merges, or "none">
5. (admin only) Reflection: <admin setting> → <customer screen/API>, compare values on <sample size> records.

Hard rules:
1. Test and report only. No code edits, commits, pushes, PRs, issue filing, or handoff to developers.
2. <dev|staging> only. Never touch production.
3. Block real payments, real order/refund/cancel submissions, and real outbound messages (SMS, email, push). Intercept such requests in the test browser and check only that the request would be sent. Run a guard self-test before testing and record the result.
4. Data writes: <restore policy — e.g. "writes only where restorable; restore everything; avoid changes that cannot be restored" | "test-environment data need not be restored; prefer dedicated test data marked as test data">. Take a before snapshot and an after snapshot and compare them.
5. Credentials: read them only inside scripts, never print them to logs, reports, screenshots, or JSON. Delete saved session files at the end.
6. Do not stop processes you did not start.
7. (parallel testers) <other surface> is testing the same environment now. Do not change shared data; if it changes from outside, record it and do not revert it.

Mocked responses (only when real data for a condition is missing):
- Intercept responses in the test browser only; never change server data for this.
- Follow the real response schema from the pinned code, and record which fields and values you changed.
- Label every such result "mocked". A mismatch created by the mock itself is not a finding.
- If the page is server-rendered and interception does not apply, try client-side navigation; if that fails, mark the item BLOCKED with the reason.
- A mocked route must not bypass the write guard.

Exclude (list under "excluded", with the reason; do not report as new):
- <known issue id or title> — <short description>
- <earlier round finding>
- <item the user put on hold>
- Anything already fixed in the pinned code — recheck the latest code before reporting.

Each finding:
- Title: a clean descriptive sentence. No round numbers, source tags, or ID prefixes.
- Category: <frontend | backend | admin | policy question | design> — the role that owns it. If the confirmed spec defines the behavior, assign the implementation owner. Use "policy question" only after checking the confirmed spec for that screen on every relevant surface, and list the documents you checked.
- Severity: P0 / P1 / P2
- Evidence type: live | mocked | code analysis
- Repro: steps, account state, and data used
- Expected: with spec evidence
- Actual: what was observed, with values
- Code evidence: repo, file path, and line numbers at the pinned SHA
- Spec evidence: confirmed spec link and section
- Do not invent example copy. When UI wording is unspecified, say which wording is missing and ask; do not propose text.

Report sections:
1. Summary: time range, pinned SHAs (and SHAs rechecked before reporting), counts PASS / FAIL / BLOCKED / not tested, new findings
2. Specs and design references used
3. Per-area result table, marking live vs mocked
4. Mocked-response checks: target, schema and changed values, result
5. New findings, each in the format above
6. Excluded items with reasons and sources
7. Guard self-test and blocked-request summary
8. Before/after data comparison
9. Secret scan result

Save the report to <report path> and reply with the summary and the new findings.
```

If the environment cannot spawn subagents, run the brief yourself as the tester pass, then do the verification in step 5 as a separate pass against the code and specs, and say in the report that one agent did both.

## 5. Verify every candidate

When testers report, check each candidate yourself before it becomes a finding:

1. **Reproduce or re-read.** Re-run the repro on the environment when practical, or re-read the recorded evidence (response, screenshot, log).
2. **Latest code.** Confirm the cited file and lines at the current head, not only the pin. If the head moved during the round, check whether a merge fixed it; if fixed, drop it as already fixed and note the merge.
3. **Spec.** Open the confirmed spec the finding cites and confirm the quoted sentence says what the finding claims. Check related specs on the other surface too.
4. **Reclassify.** A candidate filed as a policy question whose confirmed spec already states the expected behavior becomes a bug, assigned to the implementation owner. A candidate stays a policy question only when the confirmed specs are silent or contradict each other.
5. **Dedupe.** Compare with the known-issue list, earlier rounds, and findings from the other surface in this round. Same symptom and same cause → duplicate; drop it and name what it duplicates. A related but different condition is not a duplicate; say how it differs.
6. **Mock artifacts.** A failure that exists only because of values the mock changed is dropped.
7. **Severity and category.** Adjust if the evidence supports a different one, and say why.

Record every drop with its reason. Dropped candidates are listed as counts and one-liners, not hidden.

## 6. Report

```
SCENARIO REPORT — round <n>
focus: <focus or uncovered flows> · surfaces: <…> · environment: <dev|staging> · writes: <policy>
baseline: <repo>@<sha> … · rechecked: <sha> …
coverage: PASS <n> · FAIL <n> · BLOCKED <n> · not tested <n> · mocked <n>
candidates: <n> → verified <n> · dropped <n> (duplicate <n>, already fixed <n>, mock artifact <n>, not a defect <n>) · reclassified <n>
```

Then the verified findings, worst first:

| # | title | category | severity | evidence | repro | expected (spec) | actual | code |
|---|---|---|---|---|---|---|---|---|

Then:
- **By area** — one line per area: what passed, what failed, what stayed blocked.
- **Carry to next round** — BLOCKED and not-tested items with reasons.
- **Dropped** — one line each with the reason.
- **Safety** — environment touched, guard result, writes made and whether restored, outbound messages and payments (must be zero), secret scan.
- `NEXT:` — the findings are reported; ask whether to file them as issues, start fixes, or run another round. Do none of these unless the user asks. If the invocation already asked for filing or fixes, do only what it asked.

Zero verified findings is a legitimate result. Say so plainly instead of promoting a dropped candidate.

## 7. Persist the round

Append the round entry from step 1 to the round log, including carried items, dropped candidates, and reported findings, so the next round can exclude them and refill the gaps.

## Worked example (canonical — copy this format exactly)

Invocation: "/eff:scenario test the booking calendar and cancellation on staging". Round log shows round 2 left "waitlist join" BLOCKED for lack of data. The user has not changed the default write policy.

```
SCENARIO: round 3 — booking calendar, cancellation — customer + admin — staging — writes: restorable only, restore all
```

Baseline pinned: storefront `main` @ `a1b2c3d`, api `main` @ `e4f5a6b`, admin `main` @ `c7d8e9f`. Two merges since round 2; one touches cancellation. Specs: "Booking policy v1.3 · confirmed", "Cancellation detail v0.9 · confirmed"; "Booking policy v1.4" is a draft and is not used.

Brief sent to the customer-facing tester (excerpt):

```
SCENARIO TESTER BRIEF — round 3 — customer-facing
Scope:
1. Booking calendar — available, full, and closed slots; slot price shown vs API
2. Cancellation — cancel button visibility by time before start, refund amount shown, cancelled state
3. Refill from round 2: waitlist join (BLOCKED, no full slot in data)
4. Regressions: api merge "cancellation window uses venue time zone"
Hard rules: … staging only, never production; block real payments and real emails; writes only where restorable …
Mocked responses: a full slot may be simulated in the test browser only, labeled "mocked".
Exclude: issue #212 "calendar shows past dates as selectable" (open).
```

The admin tester gets the same rules plus: "Reflection: slot capacity and closure set in admin appear on the customer calendar; compare 20 slots. The customer tester is active; do not change shared slots."

Candidates returned: 4. Verification:
- "Cancelling 23 hours before start shows a full refund, spec says 50%" — reproduced; api code at current head still uses a 24-hour boundary in venue time; spec v0.9 §4.2 confirmed → verified, backend, P1.
- "Waitlist button label differs from design" — filed as a policy question; design reference and spec v1.3 §6 both define the label → reclassified as a bug, frontend, P2.
- "Calendar shows past dates as selectable" — duplicate of #212 → dropped.
- "Full slot still bookable" — seen only with a mocked slot list whose capacity field the mock left unchanged → dropped, mock artifact.

```
SCENARIO REPORT — round 3
focus: booking calendar, cancellation · surfaces: customer + admin · environment: staging · writes: restorable only, restore all
baseline: storefront@a1b2c3d api@e4f5a6b admin@c7d8e9f · rechecked: unchanged
coverage: PASS 21 · FAIL 2 · BLOCKED 1 · not tested 0 · mocked 3
candidates: 4 → verified 2 · dropped 2 (duplicate 1, already fixed 0, mock artifact 1, not a defect 0) · reclassified 1
```

| # | title | category | severity | evidence | repro | expected (spec) | actual | code |
|---|---|---|---|---|---|---|---|---|
| 1 | Cancelling 23 hours before start shows a full refund instead of 50% | backend | P1 | live | book a slot, cancel 23h before start | 50% refund inside 24h (Cancellation detail v0.9 §4.2) | full refund shown and computed | api refund/policy.ts:88 |
| 2 | Waitlist button label does not match the defined label | frontend | P2 | mocked | open a full slot | label defined in spec v1.3 §6 and the design reference | different label rendered | storefront waitlist/Button.tsx:31 |

- **By area** — calendar: slot states and prices agree with the API; cancellation: refund tier wrong (#1); admin reflection: 20 of 20 slots match.
- **Carry to next round** — waitlist confirmation email preview: BLOCKED, outbound email is blocked by the guard.
- **Dropped** — past dates selectable: duplicate of #212; full slot bookable: mock artifact.
- **Safety** — staging only; guard self-test passed; 2 restorable writes, both restored, before/after snapshots match; payments 0, outbound messages 0; secret scan 0.

NEXT: 2 verified findings reported. File them as issues, start fixes, or run another round?

Round log appended with round 3, including the carried item and both dropped candidates.

## Output order (strict)

1. `SCENARIO:` round line (or `blocked`)
2. One line per tester brief sent: surface, scope summary, report path
3. Verification notes: one line per candidate — verified | reclassified | dropped + reason
4. `SCENARIO REPORT` block
5. Findings table
6. By area, carry to next round, dropped, safety
7. `NEXT:` and stop
8. Round log appended (state the path)
