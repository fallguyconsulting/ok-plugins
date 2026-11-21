---
approved: 2026-11-21
---
# Sprint: Tenth intake drain

## Intent

An intake-drain sprint over the whole intake. It has no single theme.
It makes the setup group and the test stack units the suite models,
so a round runs setup once per group of tests that share it and runs
stacks side by side, each lock binding within its stack. It has
true-up refuse while a sprint or a documentation sprint is mid-run,
and lets the agent judge each line of project prose true-up flags by
a word match. It writes into the corpus three behaviors the code
already has: a preflight pass counts only on the machine that ran it,
a failed issue-file conversion removes its names from the
closed-record ledger, and a rerun of the docs stamp after a stop may
stamp the closing commit.

Promoted issues:

- `test-stacks-carry-their-own-locks`
- `preflight-pass-counted-per-machine`
- `true-up-refuses-during-a-sprint-run`
- `true-up-judgment-moves-to-the-agent`
- `closed-record-ledger-rollback-on-failed-conversion`
- `docs-stamp-rerun-after-dropped-claim`

Reconciled against commit `ad826be053038d235daad9eed87990187457806f`, tree `fda630f4f2d7363cf155ff98f39ff17c3c0420c3`.

## Corpus deltas

### New decision: locks-scoped-per-stack-or-machine-wide

body: in the sidecar

### New decision: result-lines-carry-phase-seconds

body: in the sidecar

### New decision: setup-groups-placed-before-the-run

body: in the sidecar

### New decision: setup-groups-share-one-setup

body: in the sidecar

### New decision: true-up-prose-flags-judged-by-the-agent

body: in the sidecar

### Amend decision: archive-read-by-nothing

body: in the sidecar

### Amend decision: docspec-stamp-opens-the-window

body: in the sidecar

### Amend decision: flaky-tests-traced-through-the-round-window

body: in the sidecar

### Amend decision: live-sprints-brought-current-on-true-up

body: in the sidecar

### Amend decision: locks-grow-from-observed-failures

body: in the sidecar

### Amend decision: locks-named-from-a-project-list

body: in the sidecar

### Amend decision: project-owns-its-suite-command

body: in the sidecar

### Amend decision: ranking-charges-each-test-its-wall-time-cost

body: in the sidecar

### Amend decision: round-failure-cleared-by-a-later-round

body: in the sidecar

### Amend decision: rounds-checked-against-the-locks

body: in the sidecar

### Amend decision: runs-lock-what-their-tests-declare

body: in the sidecar

### Amend decision: scenario-list-decided-once

body: in the sidecar

### Amend decision: second-whole-suite-round-refuses

body: in the sidecar

### Amend decision: shared-outcomes-checked-for-a-new-instance

body: in the sidecar

### Amend decision: speed-acceptance-outlives-support-changes

body: in the sidecar

### Amend decision: speed-ranked-by-median-seconds

body: in the sidecar

### Amend decision: speed-read-at-three-points

body: in the sidecar

### Amend decision: suite-contracts-checked-before-a-round

body: in the sidecar

### Amend decision: test-stack-budgeted-as-one-resource

body: in the sidecar

### Amend decision: test-support-written-before-tests

body: in the sidecar

### Amend decision: testing-set-up-by-its-own-verb

body: in the sidecar

### Amend decision: tests-isolated-unless-declared

body: in the sidecar

### Amend decision: tests-remove-what-they-create

body: in the sidecar

### Amend decision: tests-run-in-a-new-random-order

body: in the sidecar

### Amend decision: tests-set-up-their-own-starting-state

body: in the sidecar

### Amend decision: tests-spend-time-only-on-their-outcome

body: in the sidecar

### Amend decision: true-up-asks-once-before-destructive-steps

body: in the sidecar

### Amend decision: whole-file-ownership

body: in the sidecar

### Amend decision: workers-sized-per-machine

body: in the sidecar

## Work items

1. **True-up refuses while a run is mid-run.** While a base file
   stands beside a sprint under `.ok-planner/sprints/` or a
   documentation sprint under `.ok-planner/doc-sprints/`, true-up's
   diagnose and every mode that writes refuse, write nothing, and name
   each such sprint; the front door relays the refusal and tells the
   owner to true up once the run is archived. Approved sprints with no
   base file are still brought current. Realizes
   `decision:live-sprints-brought-current-on-true-up` and
   `story:true-up-project-estate`.

2. **True-up's prose flags become hints the agent answers.** True-up
   sorts its checks on project files into the two classes of
   `decision:true-up-prose-flags-judged-by-the-agent`: retired paths
   and keys keep forcing a change; each word-match flag on project
   prose, such as the review facts' drive lines, takes either a reword
   or an answer that the line stands through `resolve`. True-up
   records each standing line, keyed to its text, in a committed
   record in the estate, and flags it again only once its text
   changes. The front door's skill and the administration document
   have the agent answer each flag itself and name each answer in the
   report. Stored state: the new committed record of standing lines.
   Realizes `decision:true-up-prose-flags-judged-by-the-agent`,
   `decision:true-up-asks-once-before-destructive-steps`,
   `decision:whole-file-ownership`, and
   `story:true-up-project-estate`.

3. **Setup groups in the tests tool and the scenario list.** The test
   plan, its assembly, and the stamp record each scenario's setup
   group, and each setup group with its tests and its test support.
   A test with no recorded group reads as a group of one. A group
   holds the locks its setup and teardown declare, from its setup to
   its teardown; a test holds its own locks only while it runs. A
   test changes only what it creates itself; a test that must change
   what the group's setup built takes a setup group of its own. Stored state: the
   scenario list gains group fields; each existing test reads as a
   group of one. Realizes `decision:setup-groups-share-one-setup`,
   `decision:scenario-list-decided-once`, and
   `decision:tests-isolated-unless-declared`.

4. **A budget of several stacks.** The budget names how many stacks
   run at once, and each stack's start command, workers, sizing, and
   limits; the budget planner sets the stack count from the ranking's
   bound on a round's wall time and each stack's cost. A preflight
   pass counts only on the machine that ran it. Stored state: the
   scenario list's budget changes shape; true-up converts a one-stack
   budget to a budget of one stack and keeps its preflight mark.
   Realizes `decision:test-stack-budgeted-as-one-resource`.

5. **Placement and the suite command's contract.** `tests run` places
   each setup group on a stack before the run, spreading each lock's
   holders and the recorded seconds, and records each group's stack
   in the round. The tests list the suite command reads gains setup
   groups, their stacks, and each stack's workers, and result lines
   take stack, group, and setup, call, and teardown seconds. Every new
   field is optional, so a project's existing suite command keeps
   working: a line that names no stack or group reads as the list's
   placement, and a line with no phase seconds counts its seconds as
   call seconds. Each round shuffles the groups and the tests inside
   each group. Stored state: the suite command's input and result
   contract, and earlier results rows. Realizes
   `decision:setup-groups-placed-before-the-run`,
   `decision:project-owns-its-suite-command`,
   `decision:result-lines-carry-phase-seconds`, and
   `decision:tests-run-in-a-new-random-order`.

6. **Locks scoped per stack or machine-wide.** Each name in
   the project's lock list has a scope: per stack by default, or
   machine-wide. A run takes each per-stack lock per stack and each
   machine-wide lock once for the machine, and its wait line names the
   stack or the machine. The breach check compares holders from two
   setup groups, group locks over group spans and test locks over test
   spans, within each lock's scope. Stored state: the lock files under
   `.ok-planner/.cache/`, and the lock list's entries in the scenario
   list, where a name with no scope reads as per stack. Realizes
   `decision:locks-scoped-per-stack-or-machine-wide`,
   `decision:runs-lock-what-their-tests-declare`,
   `decision:rounds-checked-against-the-locks`, and
   `decision:round-failure-cleared-by-a-later-round`.

7. **The ranking and speed acceptance by phase.** The ranking charges
   call seconds to each test and setup and teardown seconds to each
   setup group, with the bound computed per stack, and a speed
   acceptance can attach to a group. Stored state: the scenario
   list's ranking and acceptances. Realizes
   `decision:ranking-charges-each-test-its-wall-time-cost`,
   `decision:speed-ranked-by-median-seconds`, and
   `decision:speed-acceptance-outlives-support-changes`.

8. **The round window and the flaky fixer.** `tests window` reads the
   groups on the failing test's stack and the earlier tests of its own
   group, and the flaky fixer reproduces on one stack, routes an
   earlier sibling that changed what the setup built to the
   test-at-fault route, and may lower the stack count or a stack's
   workers for an overload. Realizes
   `decision:flaky-tests-traced-through-the-round-window`.

9. **The machine record holds stacks.** `tests machine` records how
   many of the budget's stacks the machine runs and each stack's
   workers, never above the budget's. Stored state: the machine-local
   machine and preflight records. Realizes
   `decision:workers-sized-per-machine` and
   `story:suite-fits-the-machine-it-runs-on`.

10. **The preflight's contract checks.** The preflight checks the lock
    pair on two setup groups on one stack, checks where the budget
    names more than one stack that each result line names the stack
    the list gave, and runs the setup checks on every stack. Realizes
    `decision:suite-contracts-checked-before-a-round` and
    `decision:test-stack-budgeted-as-one-resource`.

11. **The testing standard, the rules, and the prompts speak in three
    units.** The testing standard, the cheatsheets' Tests sections,
    the lean test profile's body, the test planner, test support,
    test-write, verify, speed, and flaky-fixer prompts, and
    `/ok-setup`'s budget step speak in tests, setup groups, and
    stacks: how a group is formed, phase seconds, the waste of setup a
    setup group could share and of a lock a group holds that only one
    of its tests needs, and a look for speed at every pass. Realizes
    `decision:tests-spend-time-only-on-their-outcome`,
    `decision:speed-read-at-three-points`,
    `decision:tests-set-up-their-own-starting-state`,
    `decision:tests-remove-what-they-create`,
    `decision:shared-outcomes-checked-for-a-new-instance`,
    `decision:locks-named-from-a-project-list`,
    `decision:locks-grow-from-observed-failures`,
    `decision:test-support-written-before-tests`,
    `decision:second-whole-suite-round-refuses`,
    `decision:testing-set-up-by-its-own-verb`, and
    `story:suite-gets-faster-over-time`.

Work items 3 to 11 share the tests tool and depend on work item 3's
setup groups. The deltas on `decision:archive-read-by-nothing` and
`decision:docspec-stamp-opens-the-window` record behavior the code
already has, and no work item changes code for them.

## Defects

- `backlog-drive-defects-skip-confirm-driver`: `plugins/ok/families/ok-planner/scripts/review:unconfirmed_drive_defects` — `/converge` closes a defect `/drive` filed as fixed with no confirm drive of its story
- `tally-reports-backlog-as-hunting-area`: `plugins/ok/families/ok-planner/scripts/review:tally_report` — `review tally` reports the backlog as an area that still hunts
- `docspec-generator-unrun-without-checker`: `plugins/ok/families/ok-planner/skills/plan-docs/doc-sprint-document.md:step 7` — a docspec with a generator and nothing to check never runs it, so its documentation sprint cannot finish
- `sign-off-passes-listed-class-without-declaring-line`: `plugins/ok/families/ok-planner/skills/_shared/design-doc-compliance-reviewer.md:Docspec form` — sign-off passes a listed class no declaring line names, so no check covers its reference
- `legacy-sort-tasks-race-story-planners`: `plugins/ok/families/ok-planner/skills/plan-sprint/tests.md:step 2` — legacy sort tasks run before the planners they read and add scenarios of their own
- `speed-send-back-not-carried-to-next-sprint`: `plugins/ok/families/ok-planner/scripts/tests:record_runs` — an open speed send-back ends with its sprint
- `preflight-refile-keeps-earlier-form-prompt`: `plugins/ok/families/ok-planner/scripts/tests:stage_preflight` — a refiled preflight follows the instructions written before true-up converted the tests
- `true-up-archive-moves-fail-owned-paths-check`: `checks/owned-paths:check_planner` — the project check fails on true-up code that follows the bookkeeping rule

## Tests

off

## Implementation notes

Planned against commit `ad826be053038d235daad9eed87990187457806f`.

Notes for work items 1 and 2 follow, then the notes for work items 3 to 11. Each group opens with the facts that bind its stages.

These notes read the code at ad826be. The working tree differs only in planning files. Testing is `off`, and the scenario list is empty, so no story is tested.

Two facts bind every stage:

- `checks/owned-paths` pins each write site in true-up. A new writer must be registered there.
- `checks/vendored-layer` pins the repo's materialized copies (`.claude/rules/*`, `.ok-planner/CLAUDE.md`, `.ok-planner/bin`, and the rest). The build edits only the payload sources under `plugins/ok/families/ok-planner/`. The repo's own copies change on the owner's `/ok`.

### True-up refuses while a run is mid-run

**Calls**
- Users of B1 also include `checks/sprint-boilerplate`: each released line the change drops from `skills/plan-sprint/sprint-document.md` step 2 or `skills/plan-docs/doc-sprint-document.md` step 3 is added to `admin/retired-boilerplate.json` or `admin/retired-doc-sprint-boilerplate.json`. Decided by: the second notes review.
- The refusals in `scripts/tests` (`lean_profile_refusal`, the `tests profiles` refusal) and `scripts/tasks` add "or, while a run is mid-run, restore it from git at HEAD", since neither tool can tell that a run is mid-run. The B1 refusal line names that restore too, for a resumed run whose boilerplate an earlier release wrote. `skills/dashboard/SKILL.md`'s "run /ok" lines keep their text: under B4 the owner trues up once the run is done. Decided by: the second notes review.
- Users of B1 also include the two run boilerplates' resumed-run branches, `skills/plan-sprint/sprint-document.md` step 2 (a missing vendored tool, a missing agent profile, a `tests profiles` refusal) and `skills/plan-docs/doc-sprint-document.md` step 3, and the vendored refusals `scripts/tests` ("run /ok, which writes the profiles … again") and `scripts/tasks` ("the front door's administration (/ok) vendors it"). While a base file stands, `/ok` refuses, so each of those resumed-run stop lines tells the owner to restore the named vendored file from git at HEAD; a stop before any base file stands keeps naming `/ok`. Decided by: rule 1 and the notes review.
- The refusal line also says that a run the owner abandons is archived or deleted, so an abandoned run's base file never blocks true-up for good. Decided by: the cheatsheet's rule that an abandoned sprint stays live until the owner archives or deletes it.
- Runtime parts also lists the documentation sprint's base file, `.ok-planner/doc-sprints/<stem>-base.txt`: changed, a new reader in `true-up::mid_run_sprints`. Decided by: the notes review.
- Build notes: `true-up::EARLIER_CERTIFIED_MARK` sits after the moved `carried_review` definition once I2 builds it from `carried_review().CERTIFICATION_HEADING`; `scripts/review`'s path classes list `.ok-planner/true-up-standing.json` under `record` beside `.ok-planner/test-state.json`. Decided by: the notes review.

- **Which modes refuse.** `diagnose`, the bare true-up and `--go-ahead` (Python mode `apply`), `back-out`, `resolve`, `amend`, `wire-hooks`, and `wire-env` refuse. `show`, `check-range`, and `help` still run, because they write nothing. The internal `report` mode runs only after `apply`, and `apply` already refused. Decided by: work item 1 ("diagnose and every mode that writes").
- **When a sprint is mid-run.** A sprint under `.ok-planner/sprints/` is mid-run while its base file stands beside its `<stem>.md` and its certification has not passed. It has not passed where no `-certified.txt` mark stands and the completion report `<stem>-completion.md` holds no `# Sprint certification` return block. Decided by: the amended Choice of `decision:live-sprints-brought-current-on-true-up`. A base file with no sprint beside it names no sprint and refuses nothing, as the lint's `openSprintWindow` (`scripts/plumbline`) treats it. Decided by: rule 2.
- **A stop record keeps a sprint mid-run.** Where `<stem>-stopped.txt` stands, the sprint is mid-run even where the return block stands. Execution step 13 writes the return block and then, on `SPRINT NOT COMPLETE`, a stop record, so the block alone does not show a passed certification. Decided by: the amended Choice ("A stopped run keeps its base file and is still mid-run"). This adds one condition to the coordinator's paraphrase; sprint certification can veto it as a call.
- **When a documentation sprint is mid-run.** A documentation sprint under `.ok-planner/doc-sprints/` is mid-run while its base file stands beside its `<stem>.md` and `carried_review().closed_entry(root, "doc-sprint", <file name>)` returns `None`. The file name is the basename, as `scripts/docs` reads it. Decided by: the amended Choice, and rule 6 (the carried review tool's reader, never a second one).
- **One certified test.** The check that a completion report holds the return block becomes one predicate, `certification_returned(path)`. Both `earlier_certified_sprints` and the guard call it. An undecodable report reads as holding no block, as `earlier_certified_sprints` already reads it through `readable_text`. Decided by: rule 6, and the coordinator's ruling.
- **A malformed ledger.** Where the closed-record ledger is malformed, `closed_entry` raises `ReviewError`. The guard catches it and exits with `true-up: <the refusal>; nothing written`. Decided by: the sibling catches in `true-up::record_entries` and `true-up::unrecord_moved_back`, and rule 4.3 (the user acts on the message, which says to restore the file from git).
- **The refusal line.** The refusal goes to stderr in this form: `true-up: <each sprint path> is mid-run: its base file <path> stands and its run is not done; true-up writes nothing while a sprint or documentation sprint is mid-run. True up once each run is done: a sprint once its certification passes, a documentation sprint once the closed-record ledger lists its close; nothing written`. It exits 4, a new code beside 1 (drift) and 3 (questions only). Decided by: the refusal format in ADMINISTRATION.md, and SKILL step 4.6, which relays any `nothing written` line.
- **What the guard leaves alone.** It does not scan test sprints under `.ok-planner/test-sprints/` or the folders of pre-migration estates. True-up still archives an open test sprint as it stands. Decided by: the delta names only sprints and documentation sprints, each "in its live folder".
- **Done sprints are brought current.** A sprint that is done but not archived is brought current like any other, so `certified_mark_steps` and `earlier_certified_sprints` stay and still run. Decided by: the amended Choice and the coordinator's ruling. `decision:earlier-release-windows-closed-without-a-verdict` and `decision:test-tasks-own-the-tests` stand unamended.
- **What the front door does.** It relays the refusal, skips steps 4.2 to 6, and reports the outcome `refused; mid-run: <sprints>; stays on v<stamped>`. Plugin updates from step 1 stand, because they are user-scoped. Decided by: work item 1.
- **The `-build.md` repoint stays.** The repoint in `rewritten_sprint` is still reachable: a sprint from the plumbline era can hold a build prompt and no base file. Decided by: rule 5.
- **The release boundaries stay.** `.ok-planner/release-boundaries.md` stays as written. Its "Not across it: a sprint … in execution" still holds. Decided by: the same file.

**Changes**

- **`plugins/ok/families/ok-planner/admin/true-up`, Python head: changed.** The guard has to run before the first mode block (`if mode == "wire-hooks":`, line ~1200), and every function it calls must already be defined by then. So this change moves four groups of definitions earlier:
  - `REVIEW_TOOL_SRC` (line ~1391) moves beside the other `*_SRC` constants (lines ~289-336).
  - `carried_module`, `carried_intake`, and `carried_review` (lines ~2452-2465) move right after them. They resolve `ISSUES_SRC` and `TESTS_SRC` when called, and the module-level `CLOSED_ISSUES`, `CLOSED_RECORDS`, and `TEST_PLANS_DIR` stay where they are. The `owned-paths` needles still match.
  - `caller_text` (line ~1917) and `readable_text` (line ~3989) move beside `read_text` (line ~593).
  - `SPRINTS_DIR` and `SPRINT_COMPLETION` (lines ~5265-5268) move up.

  In the same place it adds:
  - `DOC_SPRINTS_DIR`;
  - `certification_returned(path)`, which is true where `<stem>-completion.md` decodes and holds the return block's heading line;
  - `mid_run_sprints()`, which lists each sprint and documentation sprint that is mid-run under the calls above, reading the base file, the stop record, and the certified mark through `carried_review().base_file`, `.stop_record`, and `.CERTIFIED_MARK` (I2);
  - `EXIT_MID_RUN = 4` and `MID_RUN_MODES`;
  - a top-level guard placed right before the `wire-hooks` block, which prints the refusal and exits 4.

  The guard carries `# @decision: live-sprints-brought-current-on-true-up` and `# @story: true-up-project-estate`.
- **`true-up::earlier_certified_sprints`: changed.** It calls `certification_returned` in place of its inline heading test. Its behavior does not change.
- **`true-up` bash wrapper: changed.** It adds `EXIT_MID_RUN=4`. Where the diagnose branch gets status 4, it exits 4 without printing the "the plan above" line. Every other mode already exits with the Python status under `set -e`, so after a refused apply, neither catalog-toc nor `report` runs.
- **`true-up::rewrite_plan` and `true-up::LIVE_SPRINT_KINDS`: changed.** They read the moved constants (I1).
- **`plugins/ok/skills/ok/SKILL.md`: changed.**
  - The top paragraph's mode list names the refusal.
  - Step 4.1 names exit 4: relay the line, write nothing, skip to the report.
  - Step 7 adds the `refused` outcome.
- **`plugins/ok/families/ok-planner/admin/ADMINISTRATION.md`: changed.**
  - "The core's modes": the code-block comment for diagnose names exit 4, and a refusal paragraph names the refused modes and when a sprint and a documentation sprint count as mid-run.
  - "The plan": the exit-code paragraph names exit 4.
  - "Live sprints": a sentence says that a mid-run run makes true-up refuse, and that a sprint whose certification passed is brought current until it is archived.
  - The certified-mark bullet (line ~499) and its table row stay.
- **`docs/integration-contract.md` and `plugins/ok/CLAUDE.md`: changed.** In the contract, the paragraph on true-up's modes (lines ~110-160) names the refusal. In `plugins/ok/CLAUDE.md`, the overview paragraph names it.
- **`.ok-planner/review/project.md`, line 31 (the true-up entry under "Scripts for developers and operators"): changed.** It names the refusal and exit 4, because a build that changes a script's inputs keeps this file current.
- **Corpus.** Apply the amended `decision:live-sprints-brought-current-on-true-up` from the sidecar, and run `catalog-toc`.

**Improvements**

- **I1 `true-up::rewrite_plan`, `true-up::LIVE_SPRINT_KINDS`.** Maintenance cost: `os.path.join(ok_dir, "sprints")` and `os.path.join(ok_dir, "doc-sprints")` restate the folders that the guard and `SPRINTS_DIR` name (rule 6). A rename of a live folder would take three edits that must agree. Afterward, both read `SPRINTS_DIR` and `DOC_SPRINTS_DIR`. No behavior changes.
- **I2 `true-up::SPRINT_BASE`, `true-up::SPRINT_CERTIFIED`, `true-up::CERTIFICATION_HEADING`.** Maintenance cost: they restate the carried review tool's `base_file`, `CERTIFIED_MARK`, and `CERTIFICATION_HEADING` (`scripts/review`, lines 87, 96, and 384). That tool's `stop_record` also names the stop record the guard reads. A change to any of these names in the review tool would leave true-up deciding certification by the old name (rule 6). Afterward, `earlier_certified_sprints`, `certified_mark_steps`, `certification_returned`, and `mid_run_sprints` read all four from `carried_review()`, and true-up's three constants are deleted. `EARLIER_CERTIFIED_MARK` builds its text from `carried_review().CERTIFICATION_HEADING`. No behavior changes.

**Behavior changes**

- **B1 `true-up` (each mode in `MID_RUN_MODES`).**
  - Before: whatever files stood beside a sprint, every mode ran. Diagnose planned, and apply rewrote, a running sprint's boilerplate and build prompt, and converted its `-plan.json`.
  - After: while a sprint or documentation sprint is mid-run, each of those modes writes nothing, names each such sprint, and exits 4. A sprint whose certification passed, and a documentation sprint the ledger lists as closed, are still brought current. The certified-mark step still runs for a done earlier-release sprint.
  - Users in the release: SKILL.md, ADMINISTRATION.md, integration-contract.md, `plugins/ok/CLAUDE.md`, and `project.md` line 31. `checks/materialized-standalone` runs true-up in a scratch project with no sprints, so it is unaffected.
  - Across trued-up projects: a project mid-run on an earlier release. Its vendored copies keep running, and the release boundaries already count "a sprint … in execution" as not across the boundary.
  - Ruling: migrate: the project keeps working on its stamped version until its run is done, and the refusal names each sprint and says when to true up (call).
- **B3 `true-up` bash wrapper, diagnose.**
  - Before: it exited 0, 1, or 3 and ended with a `Diagnosed …` line.
  - After: on a mid-run run, it exits 4 with the refusal line, and the `Diagnosed …` line is gone.
  - Users in the release: SKILL.md step 4.1.
  - Across installed plugins: an older `/ok` text driving the new payload, the case "Resolving the payload" describes. That older text relays any `nothing written` line under its step 4.6. Its bare true-up refuses the same way.
  - Ruling: migrate: older front-door text relays the core's `nothing written` line, as it does for every refusal (call).
- **B4 `/ok` (a public slash command).**
  - Before: it trued up while a run was mid-run.
  - After: it reports `refused; mid-run: <sprints>; stays on v<stamped>` and writes nothing to the project.
  - Users in the release: those under B1.
  - Across the public surface: owners who type `/ok`.
  - Ruling: migrate: the owner trues up once each run is done, and the project runs on its stamped copies meanwhile (call). Decided by: the delta.

**Tested stories**

- None.

**Runtime parts**

- `sprint-base-file`: changed. It gains a new reader, `true-up::mid_run_sprints`. Execution writes the file, and the archive step moves it.
- `sprint-certified-mark`, `sprint-stop-record`, and `sprint-completion-report`: changed. `true-up::mid_run_sprints` is a new reader of each. `review certified`, execution's stop step, and the session's render write them.
- `closed-record-ledger`: changed. `true-up::mid_run_sprints` is a new reader through `carried_review().closed_entry`. `review close` and true-up write it.

### True-up's prose flags become hints the agent answers

**Calls**
- Runtime parts also lists the answer record, `.ok-planner/.cache/true-up-answers.json`: changed, new writers in `answer_write` (a reword) and `answer_stands` (every line stands), read by `back-out`. Decided by: the notes review.
- Build note: in the front door's step 5, where diagnose exits 3 with only hints pending, the agent answers them and step 5.2's message to the owner is skipped when it holds nothing. Decided by: the notes review.

- **Which flags are hints.** The hint class is exactly what `true-up::prose_reason` flags. It covers a non-role line of `## Drive commands`, `## Running the product, for the drive`, `## Resources a driver starts`, or `## Stories that drive on an instance of their own` that does either of two things:
  - names `{tag}`;
  - names a run tag or `stack list` without `stack up` or `stack tag`.

  Every other finding keeps forcing a change:
  - the `reword` question, for retired estate paths;
  - the stack-line disagreements;
  - role lines naming `{tag}`;
  - instance lines that read the stack tool's variables;
  - the `left` cases (an unreadable section, a symbolic link);
  - the agent-run check's report lines on rules files and `CLAUDE.md` files, which the suite never edits.

  Decided by: `decision:true-up-prose-flags-judged-by-the-agent`. Forcing covers retired paths and keys, and a hint is a word match on prose. `{tag}` on a prose line is neither a path nor a key.
- **The hint block.** Its id is `hint:<file>`, for example `hint:.ok-planner/review/project.md`. It prints as an `INPUT NEEDED (ok-planner): hint:<file>` block with an added `Hint:` line saying the agent answers it itself. Keeping the header means an older `/ok` text driving the new payload still presents the block, as it presented the `stack-lines` lines. Decided by: the installed-plugins boundary and the SKILL's payload resolution.
- **How the agent answers.** The answer is `resolve hint:<file> --from <draft>`, where the draft is the whole file:
  - a listed line the draft changes is a reword;
  - a listed line the draft leaves unchanged stands;
  - a draft identical to the file means every line stands.

  `resolve` refuses an empty draft, a changed line count, and a change to an unlisted line. Decided by: the `reword` sibling (`rewrite_defects`), and the decision ("both answers pass through true-up").
- **What resolve prints.** It prints one line per listed line: `stands: <file>:<n>: <text>` or `reworded: <file>:<n>: <new text>`. The front door copies each into its report as `hint: <file>:<n>: <line> — stands | reworded: <new>`. Decided by: the decision ("the report names each answer").
- **The standing record.** It lives at `.ok-planner/true-up-standing.json`: a JSON object that maps each file path to a sorted list of line texts, written with `json_text`.
  - Each text is normalized as the listing prints it (`bare(line).strip()`).
  - A line matches by its text wherever it sits in the file.
  - Only a `hint` resolve writes the record, through `write_owner` (a temp file, then a rename).
  - That write prunes the file's entry to the texts the file still holds, plus the lines that now stand.

  Decided by: the decision (committed, keyed to the line's text), rule 3.1, and the `write_record` sibling.
- **Rewords are not recorded.** A reworded line is not recorded as standing. Where its new text still matches, the next diagnose flags it once more. Decided by: the decision ("records each line that stands").
- **The answer record and write order.** A reword goes through `answer_write`; `REVIEW_FACTS` is already in `BACK_OUT_PATHS`. An answer where every line stands goes through `answer_stands`, with the reason "writes only true-up-standing.json, which no plan step reads". The standing record is written last. A crash between writes then leaves a hint that is asked again, never a recorded stand for an answer that did not finish. Decided by: the `settings` and `rule-file` siblings, and rule 3.
- **Reading the record.** True-up reads it with no catch, as `read_record` reads its file. Decided by: the accept list leaves standing a malformed file the program itself wrote, and rule 4.
- **The agent answers first.** In step 5, the agent answers the hints before the owner's one message. The owner's drafts for the same file are then written from the file as the hint answers left it. The line numbers stay valid, because a hint answer keeps the line count. Decided by: the port-range sibling's ordering rule.
- **Exit 3.** Diagnose's exit 3 covers hints too. Decided by: `questions()` feeds the exit code.
- **Where the record is named.** The payload's estate `CLAUDE.md` template and the cheatsheet's record lists name it. Decided by: rule 1.

**Changes**

- **`true-up::facts_plan`: changed.** `prose_reason` lines go into a new `plan["hints"]` and no longer into `plan["listed"]`. It skips each line whose text the standing record holds for `REVIEW_FACTS`. It carries `# @decision: true-up-prose-flags-judged-by-the-agent`.
- **`true-up::stack_lines_questions`: replaced.** One function now builds two questions from a single `facts_plan` pass, so the facts are read once: the `stack-lines` question (for `left` and `listed`) and the `hint` question (for `hints`). Both are still suppressed for a seeded file. `true-up::questions` calls it.
- **`true-up::STANDING_RECORD`, `read_standing()`, `write_standing(entries)`: new.** They sit beside `ANSWER_RECORD`.
- **`true-up::rewrite_defects`: changed.** It splits in two. A shared line-scope check covers an empty draft, the line count, and a change to an unlisted line. A reword-only check covers "still names a retired path". `reword` behaves as before.
- **`true-up::resolve_question`: changed.** It adds the `hint` branch the calls describe.
- **`true-up::print_question`: changed.** It prints a `Hint:` line where the question carries one.
- **`checks/owned-paths::check_planner`: changed.** It adds:
  - a needle for `STANDING_RECORD = os.path.join(ok_dir, "true-up-standing.json")`;
  - a `write_owner` site entry, `"STANDING_RECORD": ("write_standing",)`;
  - a `write_standing` region;
  - the call site of `write_standing` under `resolve`.
- **`ADMINISTRATION.md`: changed.**
  - The intro and the "Input questions" table gain a `hint:` row. The `stack-lines` row drops the prose lines.
  - "Draft each answer this way" gains a `hint` bullet. The `stack-lines` bullet's "Any other listed line: reword it…" text moves there, with "stands" as the second answer.
  - Two owned-set paragraphs name the standing record: "Does not write outside…" and "Does not write an owner file in place".
- **`SKILL.md`: changed.**
  - Step 4.1 reads exit 3 as questions or hints pending.
  - Step 4.8 holds the hint blocks.
  - A new sub-step of step 5 answers the hints: read each line in its file, draft, then run `resolve`.
  - Step 5.2's message carries no hint.
  - Step 7 adds a `hint:` report line.
  - "Boundaries / Edits no file itself" says hint answers go through `resolve`.
- **`docs/integration-contract.md` and `plugins/ok/CLAUDE.md`: changed.** In the contract, the "Input questions and `resolve`" bullet names hints and the standing record. In `plugins/ok/CLAUDE.md`, the overview paragraph does the same.
- **`plugins/ok/families/ok-planner/scripts/ok-planner-CLAUDE.md` and `scripts/ok-planner-cheatsheet.md`: changed.** In the estate template, the Project records heading and paragraph add `true-up-standing.json`. In the cheatsheet, the records bullet adds it too. Both say the file holds each line true-up flagged that the agent answered stands, and that only true-up writes it.
- **`.ok-planner/review/project.md`, line 31: changed.** It names the `hint:` answer through `resolve`.
- **Corpus.** Add the new decision `true-up-prose-flags-judged-by-the-agent`, and apply the amended `true-up-asks-once-before-destructive-steps` and `whole-file-ownership` from the sidecar. Then run `catalog-toc`.

**Improvements**

- None beyond I1 and I2.

**Behavior changes**

- **B5 `true-up::stack_lines_questions` and the new hint question.**
  - Before: the prose word-match lines were listed in the `stack-lines` block, which the owner answered.
  - After: they are listed in a `hint:` block the agent answers. The `stack-lines` block keeps only the forcing cases.
  - Users in the release: SKILL.md, ADMINISTRATION.md, integration-contract.md, `plugins/ok/CLAUDE.md`, and `project.md` line 31.
  - Across installed plugins: an older `/ok` text with the new payload sees an ordinary `INPUT NEEDED` block and asks the owner, as before.
  - Ruling: preserve (call).
- **B6 `/ok` (a public slash command).**
  - Before: it asked the owner to reword each flagged prose line.
  - After: the agent rewords each line or lets it stand without asking, and the report names each answer.
  - Users in the release: those under B5.
  - Across the public surface: owners.
  - Ruling: migrate: nothing the owner wrote is withdrawn, every answer is named in the report, and a line that stands is flagged again once a person edits it (call). Decided by: the new decision and the amended `true-up-asks-once-before-destructive-steps`.
- **B7 `true-up::facts_plan` with the standing record.**
  - Before: a correct flagged line was asked again on every true-up.
  - After: it is not flagged again until its text changes.
  - Users in the release: those under B5.
  - Across trued-up projects: a clone whose `/ok` is older reads no such file and flags as before. The new committed file is an addition no earlier release reads.
  - Ruling: preserve (call).

**New surface**

- The `hint:<file>` question kind and its `resolve` answer, declared in `plugins/ok/families/ok-planner/admin/true-up`: internal.
- The `.ok-planner/true-up-standing.json` record, declared in `plugins/ok/families/ok-planner/admin/true-up`: internal. It is new stored state that crosses the trued-up-projects boundary as a file name in the estate.

**Tested stories**

- None.

**Runtime parts**

- `true-up-standing-record`: added. `true-up::read_standing` and `true-up::write_standing` hold it, at `.ok-planner/true-up-standing.json`.
- `review-facts`: changed. The agent's hint answers write `.ok-planner/review/project.md` through `true-up::resolve_question` and its `answer_write`.


Read at `ad826be`. The working tree differs only under `.ok-planner/` (sprint files and the intake). Every code site below is in `plugins/ok/families/ok-planner/`, so paths are relative to it unless they start with `.ok-planner/`. The tests tool is `scripts/tests` (6549 lines). This repo's scenario list is empty (`tests scenarios --json` prints no scenario) and `testing.enabled` is `off`, so no story is tested and **Tested stories** reads `None.` under every item.

The public surface is plugins, slash commands, and output styles only. So every change to `scripts/tests`, its stored files, and the suite command's contract crosses only two boundaries: stored state, and the declared "Trued-up projects" boundary. No item adds a timer, schedule, or threshold event, so every item leaves out **Time controls**.

Shared naming calls, used by every item:
- The unit is called a **setup group**. Fields are `setup_group` and `setup_groups`, never bare `group`. Decided by the code: `group`, `groups`, `-groups.json`, and `testing.group_size` already name planning groups of stories (`cmd_groups`, `read_groups`).
- A group with no record reads as a group of one: id = the scenario id, `file` = the test's own file (only for keying its speed acceptance), `test_support` = `[]`, and no group locks. Its test holds its own locks and its test support's locks as test locks, as every test does today. Decided by `decision:setup-groups-share-one-setup` and `decision:tests-isolated-unless-declared` (a group of one has no setup of its own to declare a lock).
- **Two lock levels**, each for its own span:
  - A **group lock** is a lock that the test support files of a recorded group's setup and teardown declare: its `file` and its `test_support`, through `test_support_locks`. The group holds it from its setup to its teardown.
  - A **test lock** is a lock a test declares: its own `locks` plus the locks of the test support files the scenario itself lists, never its group's files. The test holds it only while it runs.
  - A holder holds a name `exclusive` where any of its sources declares it so.
  - Decided by `decision:tests-isolated-unless-declared` ("Locks sit at two levels, each for its own span").
  - This replaces the earlier call that a group holds the union of its tests' and its test support's locks, everywhere below.
- **Lock scope.** Each lock list entry is `{name, guards, scope}`, where `scope` is `stack` (the default) or `machine-wide`. A `stack` lock binds within its stack. An `machine-wide` lock binds across every stack on the machine. A list entry with no `scope` reads as `stack`, and every writer writes `scope`. The value `machine-wide` avoids the word `shared`, which already names a lock mode. Counted limits stay in the budget, and host ports stay with the port registry. Neither is a lock. Decided by `decision:locks-scoped-per-stack-or-machine-wide` and `decision:locks-named-from-a-project-list`.
- One normalizer per stored shape, used by every reader and by `convert-state`:
  - `stacked_budget(budget)` reads the one-stack form `{workers, stack, sizing, files, said, limits, preflight}` as `{stacks: [{name: "1", start: <stack>, workers, sizing, files, limits}], said, preflight}`.
  - `round_stacks(entry)` reads an earlier round header (`workers` int, no `stacks`) as one stack `"1"` with that many workers, each test in a group of one.
  - `scoped_lock_list(lock_list)` reads an entry with no `scope` as `stack`.
  - Decided by rule 6 (import, never copy) and the cheatsheet's one-idiom rule.


### Setup groups in the tests tool and the scenario list

**Calls**
- Assembly drops retired and gap scenarios from each carried setup group, so retiring a grouped scenario never refuses the plan. Decided by: the second notes review.
- `stamped_list` keeps `test_support_locks` for each stamped group's `file` and `test_support` too, so the group setup's locks are kept and checked. `changed_targets` and `run_blobs` take each test's group files, so `--changed` reruns a group after its setup changes and a round records the group file's blob. Decided by: the second notes review.
- B130 (a test writer moves its own test into a group of its own) is this work item's code, in `take_record` and `stamped_list`, and writes the scenario list. Decided by: the second notes review.
- A group of one adds nothing to its test's test support. `planned_test_support` adds a group's `file` and `test_support` only for a setup group the plan or the scenario list records, so no test gets a test support task over its own test file. Decided by: `decision:setup-groups-share-one-setup` and `decision:test-tasks-own-the-tests`. (Folded from the notes review.)
- A setup group record is `{id, file, test_support, tests}`. `file` is the test support file that holds the group's setup and teardown. `test_support` lists the group's other support files. `tests` lists the scenario ids. Each scenario names its group with `setup_group: <id>`. Decided by `decision:scenario-list-decided-once` (each group with its tests and test support) and `decision:speed-acceptance-outlives-support-changes` (an acceptance is keyed to "the file that holds its setup and teardown").
- A group holds no `locks` field of its own.
  - Its group locks are computed from `test_support_locks` for its `file` and `test_support`, as the shared call says. The group's setup file declares them through the test support task's `locks` item, as files do today.
  - A test's locks never include its group's files. The tool keeps a scenario's own `test_support` apart from its group's support. `planned_test_support` adds the group's files only to choose which test support tasks to file and brief; it changes no scenario's recorded `test_support`.
  - Decided by `decision:tests-isolated-unless-declared` ("A setup group whose setup lists the file holds them as group locks, and a test that lists the file holds them as its own") and `decision:locks-grow-from-observed-failures`.
- Planners record a group in a new `setup_groups` planning pool: `--pool setup_groups --key <id> --field id --field file --field 'test_support=[...]' --body "<the state the setup builds>"`. Each scenario item carries `--field setup_group=<id>`. Where two planner tasks record one id with different fields, assembly refuses, naming both items. Decided by the sibling `planned_controls`, which refuses one control recorded two ways.
- Planners put in one group only tests that start from one state and change only what each creates itself. A planned test that must change what a setup builds takes a group of its own. Decided by `decision:setup-groups-share-one-setup` ("A test that must change what the group's setup built takes a setup group of its own").
- A re-plan carries the `setup_group` the scenario list records, as a rewrite carries its locks.
  - A test writer may move its own test out of a recorded group, never into one: `--field setup_group=own` on its `tests` item, where the test must change what the group's setup built. It records that as a call. The stamp then records the test with no group, so it reads as a group of one.
  - The test verifier sends back a test that stays in a group and changes what the group's setup built, or whose changes a later test of the group reads.
  - Decided by `decision:setup-groups-share-one-setup` and `decision:tests-set-up-their-own-starting-state` ("changes only what it creates itself, so no later test reads what it changed").
- `planned_test_support(plan, s)` returns the scenario's own test support plus its recorded group's `file` and `test_support`. So `stage_test_support` files one test support task for the group's setup and teardown, and briefs every test of the group, before any test task of the pass. Decided by `decision:test-support-written-before-tests`.

**Changes**
- `scripts/tests::empty_state`: changed. Adds `setup_groups: []`.
- `scripts/tests::read_state`: changed. Validates `setup_groups`: a list of `{id, file, test_support, tests}`, each id a slug listed once, and each test id a scenario of the list. Validates each scenario's optional `setup_group`, which must name a listed group. An absent key reads as `[]`. A malformed value refuses with "only this tool writes it, so restore it from git", like its siblings.
- `scripts/tests::setup_groups_of` (new): builds `{id: {file, test_support, tests, group_locks}}` from the state, the plan, and the live tests. Every test with no group becomes a group of one with no group locks. Every verb that runs, ranks, windows, or stamps calls it.
- `scripts/tests::scenario_of`: changed. Reads `setup_group` into the scenario.
- `scripts/tests::planning_items`: changed. Reads the `setup_groups` pool.
- `scripts/tests::planned_setup_groups` (new): assembles the plan's groups from the pool and the recorded groups. Returns problems the way `planned_controls` does.
- `scripts/tests::assembled_plan`: changed. Writes `setup_groups` into the plan. Carries the recorded group of each `keep` and `rewrite`.
- `scripts/tests::plan_failures`: changed. Adds these refusals:
  - a scenario whose `setup_group` names no planned or recorded group;
  - a group with no test;
  - a group whose `file` is empty;
  - a `retire` or `gap` left in a group.
- `scripts/tests::live_tests`, `sprint_tests`: changed.
  - Each entry carries `setup_group`.
  - `effective_locks` stays the test lock: its own locks plus its own test support's.
  - A `tests` item's `setup_group=own` moves the entry to a group of one.
- `scripts/tests::take_record`: changed. Reads `setup_group=own`.
- `scripts/tests::planned_test_support`: changed, as the call above says.
- `scripts/tests::stamped_list` and `stamped_scenario`: changed. Write each scenario's `setup_group` and the `setup_groups` list. A test a writer moved out of its group is dropped from that group. A group whose tests are all dropped is dropped too.
- `scripts/tests::declaration_refusals`: changed. Includes each recorded group's `file` and `test_support` paths.
- `scripts/tests::cmd_scenarios`, `print_plan`, `print_summary`: changed. Name each test's setup group, and list each group with its file, tests, and group locks.
- `scripts/tests::USAGE`: changed. Documents `setup_group` and `setup_groups` under `scenarios`, `plan`, and `stamp`.
- `.ok-planner/review/project.md` `tests` bullet: changed. The build updates it, as the file's own rule says.

**Behavior changes**
- **B100** `scripts/tests::read_state` and `empty_state`.
  - Before: the scenario list has no setup group.
  - After: it records `setup_groups` and each scenario's `setup_group`. An earlier list without them reads as every test in a group of one.
  - Users: in the release, every verb that reads the state. Across stored state and Trued-up projects: each committed `.ok-planner/test-state.json` an earlier release wrote.
  - Ruling: migrate: an absent `setup_groups` or `setup_group` reads as a group of one, so both shapes are accepted and nothing is converted (call; decided by work item 3, "each existing test reads as a group of one").
- **B101** `scripts/tests::assembled_plan` and `plan_failures`.
  - Before: a plan has no groups.
  - After: a plan carries `setup_groups`, and assembly refuses the new cases above.
  - Users: in the release, the planner prompts (item 11) and `tests plan --show`. Across stored state: a live sprint's `-plan.json` with no `setup_groups`.
  - Ruling: migrate: a plan with no `setup_groups` reads as groups of one (call; decided by work item 3).
- **B102** `scripts/tests::stamped_list`.
  - Before: the stamp writes no group.
  - After: the stamp writes `setup_groups` and each `setup_group`, and honors a writer's `setup_group=own`.
  - Users: in the release, every later reader of the state.
  - Ruling: rewrite.
- **B103** `scripts/tests::cmd_scenarios` and `print_plan`.
  - Before: text output names no group.
  - After: each line names its setup group, and each group gets its own line with its group locks.
  - Users: in the release, the planner, budget, and preflight prompts that read this output.
  - Ruling: rewrite.

**Runtime parts**
- `scenario-list`: changed. `.ok-planner/test-state.json` under `.ok-planner/.cache/tests-state.lock`, held by `scripts/tests::read_state`, `state_lock`, and `stamped_list`.
- `test-plan`: changed. `<sprint>-plan.json`, held by `scripts/tests::assembled_plan` and `written_plan`.

**Tested stories**
None.


### A budget of several stacks

**Calls**
- `scripts/tests::stack_named` reads the budget through `stacked_budget`: a budget names a stack where any stack's `start` is not `none`. Without it no preflight is ever filed. Decided by: the second notes review.
- The budget planner learns whether the suite command and `testing.setup` read the stack fields from their source, the list's stack keys and `OK_PLANNER_TEST_STACKS`, before it budgets more than one stack; the preflight's stack check then confirms. Decided by: the second notes review.
- A conversion whose one earlier trait is the one-stack budget clears no story's test stamp, and `admin/true-up::cleared_stories_text` says so; only the lock conversion clears stamps, as today. Decided by: the second notes review.
- `skills/ok-setup/SKILL.md` drops the integer `field_types` entry for `machine_workers`, whose value is now a map, and names the first `budget:<name>` item as the one that carries `machine_stacks` and `machine_workers`. Decided by: the second notes review.
- The budget planner (`skills/plan-sprint/tests-budget.md`) and `/ok-setup` 3.4 budget more than one stack only where the project's suite command and `testing.setup` show they read the stack fields, as a runner check that passed the stack check shows. Otherwise they budget one stack. Users of B104 and B105 include each project's `testing.run` and `testing.setup`. Decided by: work item 5's promise that an existing suite command keeps working. (Folded from the notes review.)
- Build note: `admin/true-up::STATE_DETAIL` says the conversion drops the budget's preflight mark only where the lock conversion runs. A conversion whose one earlier trait is the one-stack budget keeps the mark. `test_state_conversion` and `cleared_stories_text` read the `earlier:` line it now prints. Decided by: the notes review. (Folded.)
- The budget's shape is `{stacks: [{name, start, workers, sizing, files, limits: [...]}], said, preflight}`.
  - `name` is a slug, unique within the budget.
  - The stack count is the length of the list. Machines run the first k stacks in list order.
  - Limits sit per stack. Counted limits are the budget's, never locks.
  - Decided by work item 4 ("each stack's start command, workers, sizing, and limits"), `decision:workers-sized-per-machine` ("how many of the budget's stacks"), and `decision:locks-scoped-per-stack-or-machine-wide` ("Counted limits ... stay in the budget").
- The one-stack conversion names its stack `"1"`, moves `stack` to `start`, and keeps `preflight`. Decided by work item 4 ("keeps its preflight mark").
- The budget planner records one `budget` item per stack, keyed `budget:<name>`, with `--field name`, `start`, `workers`, `sizing`, and `'files=[...]'`. Limits items take `--field stack=<name>`. Machine fields move to `--field machine_stacks=<n>` and `--field 'machine_workers={"<name>": n}'`. Assembly takes every budget item of the latest done budget task, and refuses a duplicate name or zero items. Decided by the sibling `planned_budget`, which reads the latest done budget task's items.
- New internal verb `tests bound [--stacks <n>] [--workers <n>] [--json]`. It writes nothing. It prints the lower bound on a round's wall time from the ranking the scenario list carries, for each stack count from 1 to n, by item 7's rule. So the budget planner can trade time against each stack's memory and start. It reads no `--sprint`, because `/ok-setup` budgets with none. Decided by `decision:test-stack-budgeted-as-one-resource` ("sets the stack count from the ranking's lower bound").
- A run with no budget reads as one stack `"1"` of one worker, as `budget_workers` returns 1 today. Decided by the existing behavior, which `print_budget` states ("the suite runs with one worker"). A serial run with no budget is the design's own floor, not a tuning value.
- The preflight's per-machine pass stays where it is (`passed_here` and `record_passed_here`, `.ok-planner/.cache/tests-preflight.json`). It now compares `stacked_budget` of both sides. So a pass recorded against the one-stack form still matches the converted budget, and no extra preflight runs. Decided by work item 4 and `decision:test-stack-budgeted-as-one-resource` (a pass counts only on the machine that ran it).
- True-up writes no suite-command issue for the budget conversion: every new list key and line field is optional (item 5). The existing `testing-suite-command-locks` issue fires only where the conversion converts the locks' earlier form. Decided by work item 5 ("a project's existing suite command keeps working").

**Changes**
- `scripts/tests::stacked_budget` (new): the normalizer above. It refuses a budget that is neither form, naming the file and "only this tool writes it".
- `scripts/tests::planned_budget`: changed. Assembles `{stacks: [...], said}` from the per-stack items and their limits.
- `scripts/tests::budget_failures`: changed. Checks each stack: name slug and unique, `workers` whole and ≥ 1, `start` and `sizing` non-empty, `files` a list, each limit's `how` in `LIMIT_HANDLINGS` and its `detail` non-empty. Refuses an empty `stacks`.
- `scripts/tests::cmd_budget`: changed. Writes the new shape and prints `written: the budget of <k> stacks (<name>: <w> workers, ...)`.
- `scripts/tests::print_budget`: changed. Prints one block per stack, then the preflight mark.
- `scripts/tests::budget_workers` → replaced by `scripts/tests::budget_stacks(root, sprint)`. Returns `[{name, workers}]` from `stacked_budget`, or `[{name: "1", workers: 1}]` where no budget stands. Callers: `machine_workers`, `cmd_machine`, `stage_verify`, `speed_source`, `stamped_list`.
- `scripts/tests::stage_preflight`, `passed_here`, `record_passed_here`, `unmarked`: changed. Compare `stacked_budget(...)` without the mark.
- `scripts/tests::preflight_brief`: changed. One line per stack (name, start, workers, sizing, files, limits).
- `scripts/tests::stamped_budget`: changed. Writes the new shape with the mark.
- `scripts/tests::converted_list`: changed. A state whose budget is in the one-stack form counts as an earlier form. It prints `earlier: ... a budget of one stack, which converts to a budget of one stack named 1, keeping its preflight mark`, and writes `stacked_budget(budget)`. `locked_list` still drops the mark only on the lock conversion.
- `scripts/tests::converted_plan`: changed. Converts a plan's one-stack budget the same way and keeps its mark, unless the lock conversion drops it.
- `scripts/tests::cmd_bound` (new), `build_parser`: the `bound` verb.
- `admin/true-up::STATE_DETAIL` and `PLAN_DETAIL`: changed. Name the budget conversion, as the build note says.
- `admin/true-up::suite_command_locks_issues`: changed. Fires only where the dry run's stderr carries the `locks:` line `locked_list` prints, not on every state conversion.
- `admin/ADMINISTRATION.md` "The scenario list" bullet: changed. Names the one-stack budget as an earlier form and says it keeps its mark.
- `skills/plan-sprint/tests.md`: changed. The `field_types` line becomes `'{"budget": {"workers": "integer", "machine_stacks": "integer"}, ...}'`, the trigger list adds "a planned group that needs a stack", and the plan-wide review reads the budget per stack.
- `skills/ok-setup/SKILL.md` 3.4: changed. Same `field_types` change, budget shown per stack, and the machine write reads `machine_stacks` and `machine_workers` (item 9's flags).
- `scripts/tests::USAGE` (`budget`, `plan`, `convert-state`, `bound`) and the `.ok-planner/review/project.md` `tests` bullet: changed.

**Behavior changes**
- **B104** budget shape in `.ok-planner/test-state.json` and `<sprint>-plan.json`.
  - Before: `{workers, stack, sizing, files, said, limits, preflight}`.
  - After: `{stacks: [...], said, preflight}`.
  - Users: in the release, every budget reader in `scripts/tests`, the budget, preflight, and plan-wide review prompts, and `/ok-setup`. Across stored state and Trued-up projects: committed scenario lists, live sprints' plans, and each project's `testing.run` and `testing.setup`, which see more than one stack only where the stack check passed.
  - Ruling: migrate: every reader goes through `stacked_budget`, which accepts both shapes, and true-up's `convert-state` rewrites the one-stack shape as a budget of one stack, keeping its preflight mark (call; decided by work item 4).
- **B105** `scripts/tests::planned_budget` and `budget_failures`.
  - Before: exactly one budget item, with a `stack` field naming the start command.
  - After: one item per stack, with `name` and `start`.
  - Users: in the release, `tests-budget.md`, and the planning and `/ok-setup` runs. A planning run in progress is not across Trued-up projects. Each project's `testing.run` and `testing.setup` meet a second stack only through the first call above.
  - Ruling: rewrite.
- **B106** `scripts/tests::cmd_budget` and `print_budget` output.
  - Before: one block of workers and stack.
  - After: one block per stack.
  - Users: in the release, `/ok-setup` 3.4, which shows the budget to the owner. Across the public surface: the owner who runs `/ok-setup`.
  - Ruling: migrate: `/ok-setup` reads an existing one-stack budget as a budget of one stack and shows it unchanged (call; decided by work item 4).
- **B107** `scripts/tests::converted_list` and `converted_plan`.
  - Before: a state whose only earlier trait is the old budget prints `current:` and converts nothing.
  - After: it prints `earlier:` and converts the budget.
  - Users: in the release, `admin/true-up::test_state_conversion` and `cleared_stories_text`, which turn that output into a plan step.
  - Ruling: rewrite.
- **B108** `admin/true-up::suite_command_locks_issues`.
  - Before: it files `testing-suite-command-locks` on any state conversion.
  - After: it files the issue only on the lock conversion.
  - Users: in the release, the true-up plan and the intake.
  - Ruling: rewrite.
- **B109** `scripts/tests::passed_here` comparison.
  - Before: it compares the raw budget.
  - After: it compares the normalized budget. A machine that passed the one-stack budget still skips the preflight.
  - Users: across stored state, `.ok-planner/.cache/tests-preflight.json` on each machine.
  - Ruling: preserve (call; decided by work item 4).

**New surface**
- `tests bound`, declared in `scripts/tests::build_parser`: internal.

**Runtime parts**
- `scenario-list`: changed. `scripts/tests::read_state`, `cmd_budget`, `stamped_list`, `converted_list`.
- `test-plan`: changed. `scripts/tests::assembled_plan`, `converted_plan`.
- `preflight-record`: changed. `.ok-planner/.cache/tests-preflight.json`, held by `scripts/tests::passed_here` and `record_passed_here` under `tests-machine.lock`.

**Tested stories**
None.


### Placement and the suite command's contract

**Calls**
- B110 and B131 rest on two guards. The budget's preflight checks the stack fields where the budget names more than one stack. Where a sprint's test stages first record a setup group whose setup declares a group lock, the test support task that writes that setup checks that the suite command reads `setup_groups` and their locks, and changes the command where it does not, as `decision:rounds-checked-against-the-locks` gives the test support task. The breach check stays the backstop. Users of B110 and B131 include each project's `testing.run` on its first recorded group lock. Decided by: the second notes review.
- The `{tests}` list keeps `workers`, `seed`, and `tests` with their present meanings, and gains new keys:
  - `stacks: [{name, workers}]`;
  - `setup_groups: [{id, stack, locks, tests: [<index into tests>]}]`, where `locks` are the group locks, each with its `scope`;
  - on each `tests` entry, `stack` and `setup_group`. `locks` stays the test's own locks, each with its `scope`.
  - `tests` stays one flat list in run order: groups in group-key order, each group's tests contiguous, in test-key order.
  - `workers` is the stack's count where the run uses one stack, and the first stack's count otherwise.
  - For a group of one, the group locks are empty and `tests[].locks` holds the test's own and its test support's locks, exactly as today.
  - Decided by work item 5 ("Every new field is optional, so a project's existing suite command keeps working") and `decision:project-owns-its-suite-command` ("each setup group, with its stack, the locks its setup and teardown declare, and its tests ... each test with ... the locks it declares"). A command that reads only `workers` and `tests` runs one stack and holds no group lock. Item 10's lock-pair and stack checks catch it before a round where the budget or a recorded group makes that matter.
- The suite command's contract adds two rules:
  - It starts a group only once the group holds its group locks.
  - Within a group, it runs next the first test in the list's order whose own locks are free, and starts a test only once it holds its own locks.
  - Each lock binds within its scope: a `stack` lock on its stack, a `machine-wide` lock across every stack on the machine.
  - The tool cannot enforce these. Item 6's breach check finds a command that breaks them.
  - Decided by `decision:project-owns-its-suite-command` and `decision:setup-groups-share-one-setup` ("Each next test is the first in the list's order whose own locks are free").
- Result line fields are optional `stack`, `setup_group`, `setup_seconds`, `call_seconds`, and `teardown_seconds`.
  - A line with no phase seconds counts `seconds` as call seconds.
  - A line that names no stack or group takes the list's.
  - The result record keeps the list's placement as `stack` and the line's as `reported_stack`, so item 10's check can see a line that names none.
  - Decided by `decision:result-lines-carry-phase-seconds` and `decision:project-owns-its-suite-command`.
- Placement (`place_groups`) runs before setup and the suite command:
  - Sort groups by whether they or one of their tests hold any exclusive `stack`-scope lock, then by recorded seconds, descending, ties by order key.
  - Put each group on the stack whose per-stack bound (item 7's `stack_bound`, over group holders and test holders) rises least, ties to the stack listed first.
  - `machine-wide` locks take no part in placement.
  - Recorded seconds are the group's median from the ranking (setup + calls + teardown). A group with none counts the median of the groups that have one, or 0 where none has one.
  - Decided by `decision:setup-groups-placed-before-the-run` ("spreads the holders of each per-stack lock, whether a group or one of its tests holds it"). The fallback is arithmetic, not a setting.
- `tests run --stack <name>` places every group of the run on that stack. It refuses a name the budget lacks or the machine record does not run. Decided by `decision:setup-groups-placed-before-the-run` (a fixer reproduces on one stack).
- `testing.setup` learns the run's stacks from an environment variable the tool sets on it, `OK_PLANNER_TEST_STACKS`: a JSON list of `{name, start, workers}`. A setup that ignores it keeps its behavior, which readies one stack. Decided by `decision:suite-contracts-checked-before-a-round` (setup readies "every stack"). No delta says how setup learns how many stacks this machine runs. This form adds a channel and changes nothing an existing setup reads.
- Order: `order_key(seed, group id)` orders groups, and `order_key(seed, scenario id)` orders tests inside each group. A group of one has id = its scenario id, so a seed recorded by an earlier release replays its order exactly. Decided by `decision:tests-run-in-a-new-random-order`.

**Changes**
- `scripts/tests::place_groups` (new): the placement above.
- `scripts/tests::run_order`: changed. Orders groups, then each group's tests.
- `scripts/tests::run_suite`: changed. Writes the extended list with group locks and test locks apart, each lock with its scope, and sets `OK_PLANNER_TEST_STACKS` for the command.
- `scripts/tests::run_setup`: changed. Sets `OK_PLANNER_TEST_STACKS`.
- `scripts/tests::reported`, `take_line`: changed. Accept and record the optional fields. A non-number phase second, or a stack the run did not place, is dropped with a stderr note, the same shape as `command_clock`'s note.
- `scripts/tests::run_target`, `run_targets`, `live_targets`, `failing_targets`, `changed_targets`: changed.
  - Each target carries `setup_group` and its test locks.
  - Each run builds its groups' group locks from `setup_groups_of`.
  - A `--only` subset of a group keeps the group, with its setup, teardown, and group locks, and only those tests.
  - A `--from` entry may carry `setup_group`.
- `scripts/tests::recorded_round`: changed.
  - The header gains `stacks: [{name, workers}]` and `setup_groups: [{id, stack, locks, tests}]`, `locks` being group locks with scope.
  - Each `planned` entry gains `stack` and `setup_group`, and its `locks` holds the test's own locks with scope.
  - `workers` moves into `stacks`, and `workers_from` stays.
- `scripts/tests::round_stacks` (new): the old-header normalizer, used by `results_rounds`. An earlier `planned[].locks` reads as test locks of scope `stack`.
- `scripts/tests::tested_round`: changed. The `run:` line reads `run: seed <n>, <k> stacks (<name>: <w> workers, ...) from <source>`, and the slowest list is item 7's.
- `scripts/tests::cmd_run`, `build_parser`: add `--stack`.
- `scripts/tests::USAGE` (`run`) and the `.ok-planner/review/project.md` `tests` bullet: changed.
- `skills/ok-setup/SKILL.md` 3.2 (`run` bullet): changed. Documents the list's new keys, the two lock levels, the within-group rule, scopes, and the line's new fields.

**Behavior changes**
- **B110** `scripts/tests::run_suite` list file.
  - Before: `{workers, seed, tests: [{path, name, locks}]}`.
  - After: the same keys, plus `stacks`, `setup_groups` with group locks, each entry's `stack` and `setup_group`, and each lock's `scope`.
  - Users: across Trued-up projects, each project's own suite command named by `testing.run`.
  - Ruling: preserve (call; decided by work item 5). Every existing key keeps its meaning where every group is a group of one and the budget names one stack, which is every project's state at the commit. The new keys are additive.
- **B111** `scripts/tests::take_line` and `reported`.
  - Before: a line carries `seconds` only.
  - After: optional stack, group, and phase seconds. A line without them reads as the list's placement, with call seconds.
  - Users: across Trued-up projects, each suite command's result stream.
  - Ruling: preserve (call; decided by work item 5).
- **B112** `scripts/tests::run_order`.
  - Before: one flat order by test key.
  - After: groups by group key, tests by test key inside each group.
  - Users: in the release, fixers replaying `--seed`. Across stored state, seeds recorded in earlier rounds.
  - Ruling: preserve (call). A group of one keys by its scenario id, so every earlier round's order replays unchanged.
- **B113** `scripts/tests::recorded_round` header.
  - Before: `workers` int, and planned entries with no stack.
  - After: `stacks` and `setup_groups` with group locks, and planned entries with `stack`, `setup_group`, and scoped test locks.
  - Users: in the release, `results_rounds`, `lock_failures`, `window_lines`, `speed_source`, `fix.md`, and `verify.md`. Across stored state, a live sprint's `-results.jsonl` rounds.
  - Ruling: migrate: `round_stacks` reads an earlier header as one stack `"1"` of its `workers`, each test in a group of one whose locks are test locks of scope `stack` (call).
- **B114** `scripts/tests::tested_round` output.
  - Before: `run: seed <n>, <w> workers from <source>`.
  - After: names each stack.
  - Users: in the release, the people and agents who read the run's stderr.
  - Ruling: rewrite.
- **B115** `scripts/tests::run_setup`.
  - Before: setup runs with the caller's environment.
  - After: `OK_PLANNER_TEST_STACKS` is added.
  - Users: across Trued-up projects, each project's `testing.setup`.
  - Ruling: preserve (call). The variable is additive.
- **B131** the suite command's contract.
  - Before: start a test only once it holds every lock it declares.
  - After: start a group once it holds its group locks; within a group, run next the first test whose own locks are free; each lock binds within its scope.
  - Users: across Trued-up projects, each project's `testing.run`.
  - Ruling: preserve (call). With groups of one, no group locks, and every lock scoped `stack` (the state at the commit), the new rules ask nothing the old one did not.

**New surface**
- `tests run --stack <name>`, declared in `scripts/tests::build_parser`: internal.
- `OK_PLANNER_TEST_STACKS`, set by `scripts/tests::run_setup` and `run_suite`: internal.

**Runtime parts**
- `suite-command`: changed. The project's `testing.run` contract, held by `scripts/tests::run_suite`, `read_stream`, and `take_line`.
- `round-results`: changed. `<sprint>-results.jsonl` under `tests-<stem>-results.lock`, held by `scripts/tests::results_file` and `results_rounds`.
- `test-stack`: changed (several at once). Reached through `testing.setup` and the suite command, and placed by `scripts/tests::place_groups`.

**Tested stories**
None.


### Locks scoped per stack or machine-wide

**Calls**
- Users of B117's `locks--<a>--<b>` id, where a holder may be `group:<id>`, are `skills/converge/SKILL.md` step 5a, which files the T4 test-support item, and step 6a, which confirms the defect; both read the failure's `tests` field for a `locks--` defect, as 6a already does for `stopped--`. `skills/converge/prompts/merge.md` and the T4 row of `skills/_sprint/shared.md` name the holders as a test or a setup group. Ruling: rewrite. Decided by: the second notes review.
- `lock_failures`' breach message names the holder rule: the suite command starts a setup group only once it holds the group's locks, and a test only once it holds its own. Decided by: the second notes review.
- Build note: lock files use one folder per scope, so a stack name and a lock name that both hold `-` never share one file. Decided by: the notes review. (Folded; widened to the machine scope.) The paths are:
  - `.ok-planner/.cache/tests-locks/stack/<stack>/<name>.lock` for a `stack` lock;
  - `.ok-planner/.cache/tests-locks/machine/<name>.lock` for a `machine-wide` lock.
- A run takes each name its groups and tests declare, in (scope, stack, name) order, and holds it until the run ends:
  - a `stack` lock on each stack where it places a holder of the name;
  - a `machine-wide` lock once for the machine.
  - It takes a name exclusive where any of its holders in that scope holds it exclusive.
  - The run registry entry's `locks` becomes `{"stacks": {<stack>: {<name>: <mode>}}, "machine": {<name>: <mode>}}`.
  - The wait line reads `tests: waiting to take the lock <name> <mode> on stack <stack>`, or `... for the machine`, `which <runs> holds`.
  - Decided by `decision:runs-lock-what-their-tests-declare` and `decision:locks-scoped-per-stack-or-machine-wide`.
- Breach check over holders:
  - A holder is a group, holding its group locks over its span (earliest start to latest end of its tests), or a test, holding its own locks over its own span.
  - A pair is compared only where the two holders come from two different setup groups and share a name, at least one exclusive.
  - A `stack` name is compared only where both ran on one stack, and a `machine-wide` name on any stacks.
  - The clock is the command's clock where every line of both holders carries `started` and `ended`, and arrival otherwise. A group's stack is the stack its first line reports, else the list's.
  - Decided by `decision:rounds-checked-against-the-locks`.
- A breach failure keeps the id form `locks--<a>--<b>`, over holder ids.
  - A test holder is its scenario id. A group holder is `group:<id>`, since a group id may equal a scenario id.
  - Where every group is a group of one, every holder is a test, so today's ids stand.
  - The failure's `locks` lists the two holder ids, and a new `tests` field lists every test the breach concerns: every test of a group holder, and the test itself for a test holder. `entry_tests` reads `tests` first.
  - Decided by `decision:round-failure-cleared-by-a-later-round` (a breach clears once a later closed round reaches every test it concerns).
- The lock list's scope is set when a name is added, and can change later. `tests locks add <name> --guards "<line>" [--scope stack|machine-wide]` takes `stack` where `--scope` is absent. A new `tests locks scope <name> --to stack|machine-wide` changes an existing name's scope. A scope change touches no declaration, so it refuses only a name the list lacks. Decided by `decision:locks-scoped-per-stack-or-machine-wide` ("per stack, by default"). The owner's ruling migrates every existing name as per stack, and `locks remove` refuses a name a test still declares, so without the verb no converted name could become `machine-wide`.

**Changes**
- `scripts/tests::lock_list_held`: changed. Accepts `{name, guards}` and `{name, guards, scope}` with `scope` in `stack` or `machine-wide`.
- `scripts/tests::scoped_lock_list` (new): the normalizer, used by `read_state`, `lock_refusals`, and every lock reader.
- `scripts/tests::changed_lock_list`, `cmd_locks`, `build_parser`: changed. `add` takes `--scope`, the new `scope` verb is added, the listing prints `- <name> (<scope>): <guards>`, and `--json` carries `scope`.
- `scripts/tests::listed_locks`: changed. Writes `scope: stack` on each converted name.
- `scripts/tests::cmd_scenarios`: changed. Prints each lock's scope.
- `scripts/tests::lock_scopes` (new): maps each name to its scope from the list. The run, the breach check, the window, placement, and the ranking read it.
- `scripts/tests::run_locks`: changed, as the call above says.
- `scripts/tests::lock_modes`, `held_lock_modes`: changed. Per scope and stack.
- `scripts/tests::round_holders` (new; see I101): builds each holder's level, stack, span on each clock, locks with scope, and tests from a round.
- `scripts/tests::lock_failures`: changed. Pairs holders from two groups, by scope, using `round_holders`.
- `scripts/tests::breached_names`: changed. Takes holder lock maps and the scopes.
- `scripts/tests::entry_tests`: changed. Reads `tests`.
- `scripts/tests::suite_reports`: changed. The `LOCK_BREACH` report's `files` read `failure["tests"]` in place of `failure["locks"]`.
- `scripts/tests::USAGE` (`locks`, `run`, `failures`) and the `.ok-planner/review/project.md` `tests` bullet: changed.

**Behavior changes**
- **B116** `scripts/tests::run_locks`.
  - Before: one lock file per name, across every stack, and a wait line with no stack.
  - After: a `stack` lock per stack and a `machine-wide` lock once for the machine, each in its own folder, and the wait line names the stack or the machine.
  - Users: in the release, every concurrent `tests run`. The lock files under `.ok-planner/.cache/` are held only by runs of one vendored tool, and a run in flight is not across Trued-up projects (work item 1 makes true-up refuse mid-run).
  - Ruling: rewrite.
- **B117** `scripts/tests::lock_failures`.
  - Before: every overlapping test pair that shares a name with an exclusive is a breach.
  - After: pairs of holders from two setup groups, with group locks over group spans and test locks over test spans, compared within each name's scope.
  - Users: in the release, `failures`, `reports`, `settled`, `speed_refusal`, `suite_fault`, `review certified` (through `settled`), and `fix.md`.
  - Ruling: rewrite.
- **B118** `scripts/tests::entry_tests` and `standing_entries`.
  - Before: a breach clears once a later round reaches its two tests.
  - After: it clears once a later round reaches every test the breach concerns.
  - Users: in the release, `failures` and `settled`.
  - Ruling: rewrite.
- **B119** `scripts/tests::suite_reports` lock breach `files`.
  - Before: the files the two tests reach.
  - After: the files every test the breach concerns reaches.
  - Users: in the release, the `/converge` merge and fixers.
  - Ruling: rewrite.
- **B128** the lock list in `.ok-planner/test-state.json`.
  - Before: entries `{name, guards}`.
  - After: entries `{name, guards, scope}`.
  - Users: in the release, every lock reader in `scripts/tests` and the prompts that read `tests locks`. Across stored state and Trued-up projects: each committed scenario list's `lock_list`, and each `-plan.json`'s locks, which name list entries.
  - Ruling: migrate: `scoped_lock_list` reads an entry with no `scope` as `stack`, so both shapes are accepted and nothing is converted, and every writer writes `scope` (call; decided by the owner's approval change, "migrate an existing list as every name per stack").
- **B129** `scripts/tests::cmd_locks` and `changed_lock_list`.
  - Before: `locks add <name> --guards`, and a listing of `- <name>: <guards>`.
  - After: `add` takes optional `--scope`, a new `scope` verb is added, and the listing names each scope.
  - Users: in the release, the test-write, test-support, and fix prompts that read and add names.
  - Ruling: rewrite. `add` without `--scope` keeps today's behavior and writes `stack`.

**New surface**
- `tests locks add --scope`, `tests locks scope <name> --to <scope>`, declared in `scripts/tests::build_parser`: internal.

**Runtime parts**
- `run-locks`: changed. `.ok-planner/.cache/tests-locks/` and `.ok-planner/.cache/tests-runs/<pid>.json`, held by `scripts/tests::run_locks` and `registered_runs`.
- `scenario-list`: changed (`lock_list`). `scripts/tests::changed_lock_list` under `tests-state.lock`.

**Tested stories**
None.


### The ranking and speed acceptance by phase

**Calls**
- `speed_source` reads a round header through `round_stacks`, so a round counts as recorded under the new header. A group send-back's `test-support` item names the group's first test as its `scenario`, the field `/converge` step 5a and `stage_test_support` read. Decided by: the second notes review.
- A group speed send-back counts as unsettled: `scripts/tests::unsettled_send_backs` reports one until a test support task on the group's file closes `done` after the verdict, or the file stands at the verdict's blob. So `settled_failures`, `tests settled`, and `review certified`'s suite term read it. A group send-back routes only for a setup group the plan or the scenario list records. Users of B121 include those three readers. Decided by: the completion contract's item 3 and work item 7. (Folded from the notes review.)
- Build notes: `cmd_slowest` and `tests slowest --json` print workers per stack, and `test-speed.md` reads them so; `speed_refusal` and `latest_verdict` handle group verdicts. Decided by: the notes review. (Folded.)
- One `ranking` list holds two kinds of row. Rows from an earlier release read as call seconds. Decided by `decision:speed-ranked-by-median-seconds` and `decision:result-lines-carry-phase-seconds` (no phase seconds counts as call).
  - Test rows `{scenario, blob, seconds, median, cost}`: seconds are call seconds.
  - Group rows `{setup_group, blob, seconds, median, cost}`: seconds are setup + teardown, and `blob` is the blob of the group's `file`.
- Lock holders in the bound:
  - A group holder holds its group locks and is charged its whole seconds: setup + its tests' calls + teardown.
  - A test holder holds its own locks and is charged its own call seconds.
  - A group of one holds no group lock, so its test is the only holder, as today.
  - Decided by `decision:ranking-charges-each-test-its-wall-time-cost` ("A lock's holder is a setup group ... charged its whole seconds, or a test ... charged its own seconds").
- The bound:
  - Per stack: the larger of Σ group seconds ÷ the stack's workers, and, per `stack`-scope name, Σ exclusive holder seconds + max(longest shared holder, Σ shared ÷ workers).
  - A round's bound: the larger of every stack's bound, and, per `machine-wide` name, the same sum over its holders on every stack, with Σ shared ÷ the workers of every stack.
  - The ranking the scenario list carries spreads the groups and each `stack`-scope name's holders evenly over the budget's stacks, leaves `machine-wide` names whole, and floors the result at the longest group's seconds.
  - Decided by `decision:ranking-charges-each-test-its-wall-time-cost`.
- Group acceptances live in a new map `group_acceptances: {<group id>: {blob, seconds}}`, never in `acceptances`, because a group of one shares its scenario's id. A group's acceptance holds while the blob of its `file` stands. Decided by `decision:speed-acceptance-outlives-support-changes`.
- Speed tasks for a group:
  - The key is `speed:group:<id>:<blob>`.
  - The verdict item carries `--field setup_group=<id>` in place of `scenario`.
  - A group verdict is `accepted` or `sent-back`, never `product-slow`, which stays per test.
  - A group send-back records a `test-support` item of change `changed` on the group's `file`, so the next write stage files a test support task. It settles as the first call says.
  - A group lock that only one of the group's tests needs is a send-back reason: the lock moves to that test.
  - Decided by `decision:speed-read-at-three-points`, `decision:tests-spend-time-only-on-their-outcome` ("a lock declared on a group's setup that only one of its tests needs, which belongs on that test"), and rule 8.4 (no widening): `decision:product-slow-verdict-fixes-the-product` speaks of a test only.

**Changes**
- `scripts/tests::lock_bound` → `scripts/tests::stack_bound(groups, holders, workers)`: changed. Implements the per-stack bound over group and test holders of `stack`-scope names.
- `scripts/tests::round_bound` (new): implements the round's bound, `machine-wide` names included.
- `scripts/tests::even_bound` (new): implements the even spread for the state ranking.
- `scripts/tests::ranked_slowest`: changed. Charges each test's call seconds → 0, and each group's setup and teardown → 0, under `round_bound`.
- `scripts/tests::median_seconds`: changed. Takes call seconds for a test. A new sibling, `group_median_seconds`, takes Σ setup + teardown over a group's lines in whole rounds at the group file's blob.
- `scripts/tests::speed_ranking`: changed. Builds both kinds of row.
- `scripts/tests::ranked_held`: changed. Accepts either row kind.
- `scripts/tests::read_state`: changed. Validates `group_acceptances`.
- `scripts/tests::speed_rows`, `speed_candidates`, `speed_settled`, `speed_refusal`, `latest_verdict`: changed. Handle group rows and group verdicts.
- `scripts/tests::unsettled_send_backs`: changed. Counts a group send-back, as the first call says.
- `scripts/tests::speed_brief`: changed. A group brief names the group's file, tests, group locks with scope, stack workers, median setup + teardown, and cost.
- `scripts/tests::stage_speed`: changed. Files group speed tasks.
- `scripts/tests::speed_source`: changed. Takes per-stack groups, holders, and workers from `round_stacks`.
- `scripts/tests::stamped_acceptances`: changed. Writes `group_acceptances`.
- `scripts/tests::stamped_list`: changed. Ranks with `even_bound`.
- `scripts/tests::cmd_slowest`, `tested_round` slowest list: changed. Print both kinds, with workers per stack.
- `scripts/tests::USAGE` (`slowest`, `stamp`, `tasks --stage speed`): changed.

**Behavior changes**
- **B120** `scripts/tests::speed_ranking` and `ranking`.
  - Before: test rows only, seconds including setup and teardown, one bound over all tests.
  - After: test rows with call seconds, plus group rows, and a bound per stack with group and test holders and `machine-wide` names across stacks.
  - Users: in the release, `slowest`, `--stage speed`, `bound`, and `stamp`. Across stored state, the committed `ranking` rows.
  - Ruling: migrate: earlier rows read as call seconds, as a line with no phase seconds does (call; decided by `decision:result-lines-carry-phase-seconds`).
- **B121** `scripts/tests::stage_speed` and `speed_brief`.
  - Before: speed tasks for tests only.
  - After: group speed tasks too, and a group send-back routes to a test support task.
  - Users: in the release, `test-speed.md`, the write stage, and `settled_failures`, `tests settled`, and `review certified`'s suite term.
  - Ruling: rewrite.
- **B122** `scripts/tests::stamped_acceptances`.
  - Before: `acceptances` only.
  - After: adds `group_acceptances`.
  - Users: across stored state, committed scenario lists. The key is absent in earlier ones.
  - Ruling: preserve (call). An absent key reads as `{}`.

**Runtime parts**
- `scenario-list`: changed (`ranking`, `group_acceptances`). `scripts/tests::stamped_list`.

**Tested stories**
None.


### The round window and the flaky fixer

**Calls**
- The window has two sections, and this call governs every window change below. The first section holds the tests on the failing test's own stack and the holders on other stacks of a machine-wide lock the failing test or its group holds (`other_stacks` as planned). The second section, a new `window --json` field `unguarded_other_stacks` and a closing block of `window_text`, lists every other test on another stack whose run overlapped the failing test's setup group, marked as on another stack. `window_lines` builds both from `round_holders`. B123's After reads: groups on the test's stack, the earlier tests of its own group, other stacks' machine-wide holders, then the other-stack tests that overlapped. `fix.md`'s race route reads the second section only to find a resource every stack uses that no lock guards yet, and makes the lock it adds machine-wide where the test that caused the failure came from that section; `verify.md`'s lock check accepts that. Decided by: the owner at approval (option A) and the amended `decision:flaky-tests-traced-through-the-round-window`.
- `window --json` shape. Decided by `decision:flaky-tests-traced-through-the-round-window`.
  - `test`: with its `setup_group`, `stack`, test locks, and group locks.
  - `overlapped` and `before`: setup group lines on the test's stack, each `{setup_group, tests, start, end, clock, passed, shares, now_shares}`.
  - `earlier_in_group`: test lines of the test's own group that ran before it.
  - `other_stacks`: on every other stack, each group or test whose run overlapped or came before the failing test's group and that held a `machine-wide` name the failing test or its group holds.
  - `unreported` and `untimed`.
  - `shares` is marked against the names the failing test or its group holds, with level and scope.
- The fixer reproduces with `tests run --sprint <path> --only <the test's group's tests and each window group's tests> --seed <round seed> --stack <the test's stack> --workers <that stack's workers in the header>`. A cause on another stack through a `machine-wide` lock is reproduced with the two holders on one stack, which that lock's scope still binds. Decided by the same decision.
- The race route adds the lock to both tests, or to the test support of the test or of the setup that touched the shared thing. A lock on a group's setup file becomes a group lock. Where the shared thing is one every stack shares, the fixer sets the name's scope to `machine-wide` with `tests locks scope` and records that as a call. Decided by `decision:flaky-tests-traced-through-the-round-window`, `decision:locks-grow-from-observed-failures`, and `decision:locks-scoped-per-stack-or-machine-wide`.

**Changes**
- `scripts/tests::window_lines`: changed. Built on `round_holders` (I101). Leaves out groups on other stacks, save the `machine-wide` holders above.
- `scripts/tests::window_text`, `cmd_window`: changed. Print per group, then the earlier tests of its own group, then the other stacks' `machine-wide` holders.
- `skills/converge/prompts/fix.md` step 3's flaky route and step 9:
  - read the new window;
  - reproduce with `--stack`;
  - a new route bullet: an earlier test of its own setup group changed what the setup built goes to step 5's test-at-fault route for that test;
  - the overload route lowers `tests machine --stacks` or `--workers --stack` (item 9);
  - the race route records the lock on both tests, or on the test support of the test or the setup that touched the shared thing, and sets `machine-wide` scope where the thing is one every stack shares.
- `skills/converge/prompts/verify.md` (the flaky "A lock" and "A lower count" checks): changed to the same shapes.
- `scripts/tests::USAGE` (`window`) and the `.ok-planner/review/project.md` `tests` bullet: changed.

**Behavior changes**
- **B123** `scripts/tests::cmd_window` and `window_lines`.
  - Before: tests that overlapped or ran before, on any stack.
  - After: groups on the test's stack, the earlier tests of its own group, and other stacks' `machine-wide` holders, marked by level and scope.
  - Users: in the release, `fix.md` and `verify.md`.
  - Ruling: rewrite.

**Runtime parts**
None.

**Tested stories**
None.


### The machine record holds stacks

**Calls**
- Build note: `tests machine --json` prints its worker fields per stack, and `test-preflight.md` and `tests-budget.md` read them so. Decided by: the notes review. (Folded.)
- Record shape: `{measured, stacks: <n or null>, workers: {<stack name>: <n>} or null, history}`. History entries carry `stacks` and `workers` the same way. An earlier record whose `workers` is an int reads as that count on every stack, with `stacks` null (the budget's count). Decided by work item 9 and `decision:workers-sized-per-machine`.
- CLI: `tests machine [--sprint <path>] [--stacks <n>] [--workers <n> [--stack <name>]] --reason <text> --evidence <text> | --clear --reason <text>`.
  - `--workers` without `--stack` sets every stack the machine runs.
  - It refuses `--stacks` above the budget's count, `--workers` above that stack's budget workers, and a `--stack` name the budget lacks.
  - `--clear` clears both.
  - Decided by `decision:workers-sized-per-machine` ("never more than the budget's").
- `tests run` runs the first `stacks` stacks of the budget, each at the record's workers for it, else the budget's, never above. `--workers <n>` sets that count on each stack the run uses. Decided by `decision:workers-sized-per-machine` ("A run given a worker count runs that count on each stack").

**Changes**
- `scripts/tests::machine_problem`: changed. Accepts both shapes.
- `scripts/tests::read_machine`: changed. Normalizes.
- `scripts/tests::machine_workers` → `scripts/tests::machine_stacks(root, sprint, flag_workers, flag_stack)`: changed. Returns `[{name, workers}]` and the source.
- `scripts/tests::workers_refusal`: changed. Per stack.
- `scripts/tests::written_machine`, `history_line`, `print_machine`, `cmd_machine`: changed. Write and print per stack, `--json` included.
- `scripts/tests::machine_usage_refusal`: changed. Groups `--stacks` with `--workers` as the count flags. `--reason` and `--evidence` are still required with either.
- `scripts/tests::build_parser`: changed. Adds `--stacks` and `--stack` to `machine`.
- `scripts/tests::cmd_run`, `tested_round`: changed. Use `machine_stacks`.
- `skills/plan-sprint/tests-budget.md` (Budget, Record) and `skills/ok-setup/SKILL.md` 3.4 (the machine write): changed. Use the new flags and read `--json` per stack.
- `docs/testing.md` "Workers on each machine", `docs/plumbline-cheatsheet.md` Tests bullet, and `scripts/ok-planner-CLAUDE.md` `.cache/` paragraph ("lowers the count again with `bin/tests machine --workers`"): changed (also listed under item 11).
- `scripts/tests::USAGE` (`machine`, `run`) and the `.ok-planner/review/project.md` `tests` bullet: changed.

**Behavior changes**
- **B124** `scripts/tests::machine_stacks` and the machine record.
  - Before: one worker count.
  - After: a stack count and workers per stack.
  - Users: in the release, `tests run`, the preflight, budget, and flaky fixer prompts, and `verify.md`. Across stored state, `.ok-planner/.cache/tests-machine.json` on each machine.
  - Ruling: migrate: an earlier record's int `workers` reads as that count on every stack, with the budget's stack count (call).
- **B125** `scripts/tests::cmd_machine` CLI and output.
  - Before: `--workers` sets the one count, and output names one count.
  - After: `--stacks` and `--stack` are added, `--workers` alone sets every stack, and output, `--json` included, is per stack.
  - Users: in the release, the prompts named above.
  - Ruling: rewrite.

**New surface**
- `tests machine --stacks <n>` and `--stack <name>`, declared in `scripts/tests::build_parser`: internal.

**Runtime parts**
- `machine-record`: changed. `.ok-planner/.cache/tests-machine.json` under `tests-machine.lock`, held by `scripts/tests::read_machine` and `written_machine`.

**Tested stories**
None.


### The preflight's contract checks

**Calls**
- Build note: `{{TEST-SUITE-RUN-CHECKS}}` (I100) resolves under `checks/token-resolution`, in the preflight prompt `review prompt` builds and where `/ok-setup` 3.6 reads `skills/_sprint/shared.md` by path. Decided by: the notes review. (Folded.)
- The stack check runs one recorded test per stack: `tests run --only <t> --stack <name> --json`. It checks that each test's result line names the stack the run's tests list gave it, so each result must carry `reported_stack` equal to `stack`. A line that names no stack fails the check where the budget names more than one stack. Decided by `decision:suite-contracts-checked-before-a-round` ("check that each test's result line names the stack the run's tests list gave it. The run's tests list is the file the tests tool writes for the suite command").
- The lock-pair check runs two recorded tests of two setup groups placed on one stack, where the tests or their groups hold one name, at least one of them exclusive: `tests run --only <the two tests> --stack <name> --workers 2 --json`. The check passes where the two holders' spans did not overlap and each line arrived as its test ended. Group holders are compared on their group spans, test holders on their own. It is skipped where that stack's budget workers is 1, or where no such pair is recorded. Decided by the same decision.
- The setup checks run setup twice, then pass one recorded test on each stack (`--stack <name>`) to prove each stack ready. The scratch-resource check is unchanged. Decided by the same decision.
- `/ok-setup`'s runner check (3.6) takes the same four checks. Decided by `decision:suite-contracts-checked-before-a-round`, which binds both sites, and work item 11, which names `/ok-setup`.
- The preflight starts every stack the machine runs at once, checks each stack's sizing and limits, and may lower the machine's stack count before its workers (item 9 flags). Decided by `decision:test-stack-budgeted-as-one-resource` and `decision:workers-sized-per-machine`.

**Changes**
- `scripts/tests::run_suite` and `round_results` (`--json`): results carry `stack`, `reported_stack`, and `setup_group`. This is item 5's change, named here because the checks read it.
- `scripts/tests::preflight_brief`: per stack (item 4).
- `skills/converge/prompts/test-preflight.md`: changed. Read, checks 1 to 9, and the close result (counts per stack).
- `skills/ok-setup/SKILL.md` 3.6: changed. The four checks.
- `skills/_sprint/shared.md`: new block `{{TEST-SUITE-RUN-CHECKS}}` (I100).

**Improvements**
- **I100** `skills/converge/prompts/test-preflight.md` checks 6 to 8 and `skills/ok-setup/SKILL.md` 3.6 checks 1 to 3. Maintenance cost: one mechanism is written twice, word for word apart from the close, and this item adds a fourth check to both. `decision:suite-contracts-checked-before-a-round` says "the two sites keep one set of checks". Afterward: the four checks live once in `{{TEST-SUITE-RUN-CHECKS}}` in `skills/_sprint/shared.md`. The preflight prompt transcludes it, since `review prompt` resolves the block sources. `/ok-setup` 3.6 reads it by path, as it already reads `{{TEST-BUDGET-PROMPT}}`, and keeps only its own handling of a failed check (ask the owner) where the preflight closes `blocked`. No behavior change.

**Behavior changes**
- **B126** `skills/converge/prompts/test-preflight.md` and `skills/ok-setup/SKILL.md` 3.6.
  - Before: three suite-run checks on one stack, the lock pair over two tests.
  - After: four checks, stacks started at once, each stack checked, and the lock pair over holders from two setup groups.
  - Users: in the release, the preflight task and `/ok-setup`. Across the public surface: the owner who runs `/ok-setup`.
  - Ruling: preserve (call). On a one-stack budget with groups of one, the stack check is skipped, and the other three are today's checks. `/ok-setup` takes the same input and asks the same kind of question.

**Runtime parts**
- `test-stack`: changed. The preflight starts every stack the machine runs.

**Tested stories**
None.


### The testing standard, the rules, and the prompts speak in three units

**Calls**
- `skills/converge/prompts/test-support.md`: where the task writes a group setup that declares a group lock, it checks that the suite command reads `setup_groups` and their locks, and changes the command where it does not. Decided by: the second notes review.
- The lean test profile's body changes only through `docs/plumbline-cheatsheet.md` "Tests". `agents/ok-test.md` copies that section by its `lean-section` marker. In consumer projects true-up rewrites the profile and `lean-profiles.json` together, so `tests profiles` stays current. Decided by the true-up `lean_body` mechanism (`decision:lean-body-copied-word-for-word`).
- The verifier brief gives the test's setup, call, and teardown seconds from the test task's own run, its stack's workers, its own locks, and its setup group's locks, each with level and scope. Decided by `decision:speed-read-at-three-points` ("the locks it and its setup group hold").
- The prompts and the standard state the two lock levels, the scopes, and the within-group rule, and leave the union rule nowhere. A count or a port is never a lock. Decided by `decision:tests-isolated-unless-declared` and `decision:locks-scoped-per-stack-or-machine-wide`.

**Changes**
- `docs/testing.md`, whole: three units (test, setup group, stack) in every section.
  - "The named wastes":
    - setup a group could share;
    - a lock held where a cheaper design keeps the test or its group isolated;
    - a lock declared on a group's setup that only one of its tests needs, which belongs on that test.
  - "Locks":
    - two levels, each for its own span: group locks from the group's setup and teardown, held from setup to teardown, and a test's own locks, held while it runs;
    - scopes: per stack by default, or machine-wide;
    - counted limits stay in the budget, and ports stay with the port registry.
  - "The run's locks": each lock taken in its scope, a `machine-wide` lock once for the machine.
  - "Order": groups, then tests within a group; within a group the next test is the first whose own locks are free.
  - "The lock check": holder pairs from two groups, compared within each name's scope.
  - "Starting state":
    - a test reads what its group's setup built and changes only what it creates itself;
    - a test that must change what setup built takes a group of its own;
    - a setup that sets up shared state declares its lock exclusive, held to the teardown;
    - a shared outcome is reset under an exclusive lock held from the reset to the check, in the test's own setup or the group's;
    - group teardown removes what the group's setup created.
  - "Workers on each machine": stacks.
  - "A flaky test": window by group and other stacks' `machine-wide` holders, the sibling route, lower stacks.
  - "When speed is read": tests and groups, phase seconds, the per-stack bound with group and test holders, group acceptances.
  - A new paragraph: every pass looks for speed.
- `docs/plumbline-cheatsheet.md` "Tests" bullets, `scripts/ok-planner-cheatsheet.md` "Tests", and `scripts/ok-planner-CLAUDE.md` "The tests (…)" and the `.cache/` paragraph: the same in short form.
- `skills/_sprint/shared.md`:
  - `{{TEST-LOCKS-RULE}}`: two levels, scopes, `tests locks add --scope`, where a lock belongs (test or group setup), and never a count or a port.
  - `{{TEST-STARTING-STATE-RULE}}`: as "Starting state" above.
  - `{{TEST-WASTE-RULE}}`: the group wastes, the misplaced group lock among them.
  - `{{TEST-SPEED-JUDGING}}`: the per-stack bound, group and test holders, phase seconds, judging a group.
- `skills/plan-sprint/tests-story.md` and `tests-runtime.md`:
  - form setup groups only of tests that start from one state and change only what each creates;
  - give a test that must change setup's state a group of its own;
  - record `--pool setup_groups` and `--field setup_group`;
  - carry the recorded group on a re-plan;
  - read seconds by phase.
- `skills/plan-sprint/tests.md`:
  - the planner review and plan-wide review check grouping: a group whose tests change its setup's state, and tests left apart that could share a setup;
  - the `setup_groups` pool in `item_states`;
  - the budget per stack (item 4).
- `skills/plan-sprint/tests-budget.md`: budget the stacks only where the suite command reads them (item 4), read `tests bound`, the per-stack items, machine stacks (items 4 and 9).
- `skills/converge/prompts/test-support.md`: write group setup and teardown, and record the setup file's locks as group locks, with a scope on each name it adds.
- `skills/converge/prompts/test-write.md`:
  - a test in a group reads what setup built and changes only what it creates;
  - where it must change what setup built, it records `--field setup_group=own` and a call;
  - it declares its own locks, which it holds only while it runs.
- `skills/converge/prompts/test-verify.md`:
  - read the group, phase seconds, stack workers, own and group locks;
  - send back a test that stays in a group and changes what setup built, or whose changes a later test reads;
  - send back a group lock only one test needs.
- `skills/converge/prompts/test-speed.md`: read a test or a group, phase seconds, the group send-back route (item 7).
- `skills/converge/prompts/fix.md` and `verify.md`: item 8.
- `skills/ok-setup/SKILL.md` 3.2 and 3.4: the list and line contract, lock levels and scopes, stacks.
- `scripts/tests::test_verify_line`, `test_verify_brief`, `own_run_text`, `declarations_text`, `locks_sentences`: changed. Phase seconds from the own run, the stack's workers in place of "The budget's workers", and own and group locks with level and scope.

**Behavior changes**
- **B127** `scripts/tests::test_verify_brief`.
  - Before: one seconds value, the budget's workers, and the test's locks.
  - After: setup, call, and teardown seconds, the stack's workers, and the test's own and its group's locks, each with level and scope.
  - Users: in the release, `test-verify.md`.
  - Ruling: rewrite.
- **B130** `scripts/tests::take_record` and `stamped_list`: a `tests` item's `setup_group=own`.
  - Before: no field moves a test's group.
  - After: a writer's `own` moves its test to a group of one, and the stamp records it so.
  - Users: in the release, `test-write.md` and `test-verify.md`.
  - Ruling: rewrite.
- The prose changes to prompts inside `/plan-sprint`, `/converge`, and `/ok-setup` change no argument those slash commands take. B106 and B126 carry their observable parts.

**Runtime parts**
None.

**Tested stories**
None.


### Improvement shared by work items 6 and 8

**I101** `scripts/tests::lock_failures` and `scripts/tests::window_lines` (items 6 and 8). Maintenance cost: both build a round's `held` map and each picks the command clock or arrival on its own. With two lock levels and two scopes, both need the same holders: groups over group spans and tests over test spans, each with its stack, its locks with scope, and one clock per pair. Building them twice makes every holder or span fix a double edit. Afterward: one `round_holders(entry)` returns each holder's level, group, stack, members, span on the command clock and on arrival, and locks with scope. `lock_failures` and `window_lines` both read it, and `speed_source` reads its holders for the round's bound. No behavior change beyond B117 and B123.

## How to execute this sprint

This sprint is self-sufficient. Every executor — an inline session,
an agent handed this file via `/goal`, an orchestrator with its own
planning — runs the same shape: record the base commit, plan the work
into the task tracker as small build tasks cut from the
implementation notes, drain them, then run sprint certification once.
No review runs during the build.

1. Read the sprint whole first: intent, deltas, work items,
   implementation notes, completion contract. The sprint is the whole
   brief: context from the intake (`.ok-planner/issues.jsonl`) may
   disagree with what the owner approved. Raise a gap with the owner. Where `/goal` handed you this file, the goal line
   the owner typed carries the goal's whole condition, so no message
   of yours restates it. Then, where the stop record
   `<sprint-name>-stopped.txt` stands beside this file, delete it
   before the run goes on, so this goal takes the run up again.

2. Check that the run can start, then record the base. Every check
   here runs before the base is written; where one stops the run,
   stop it as step 11 says, with its message as the reason. First
   run `ls .ok-planner/bin/review .ok-planner/bin/issues
   .ok-planner/bin/tasks` and show its output whole. `review
   certified` loads all three, so where the `ls` reports one
   missing, no command can print `SPRINT STOPPED`: write the stop
   record naming each missing tool and saying that the front door's
   administration (`/ok`) materializes it, then stop without running
   `review certified`. That `ls` output meets the goal's condition,
   and the stop is no success. Then run
   `.ok-planner/bin/review approved --sprint <this sprint's path>`.
   Where it refuses, stop: this file may be a draft the owner never
   approved, or the review estate lacks the
   `.ok-planner/review/config.json` the command reads. Then check the
   profiles under `.claude/agents/`: a missing one is `/ok`'s to
   materialize too, so stop and say so. Then,
   where `<sprint-name>-groups.json` beside this file plans tests, as
   step 3a reads it, where `<sprint-name>-plan.json` stands beside
   this file, or where `testing.enabled` in `.ok-planner/config.json`
   is `on`, the run opens its test stages (step 3), and two more
   checks run. `.ok-planner/bin/tests` is required: where it is
   missing, stop and say so. Then run `.ok-planner/bin/tests
   profiles` and show its output whole. Where it refuses, a
   cheatsheet under `.claude/rules/` changed since true-up wrote the
   test profile's body: stop, the stop record naming each file it
   names and saying that the front door's administration (`/ok`)
   writes the profile again. A run that opens no test stages runs
   neither check.
   Where the base file stands beside this sprint (the same filename,
   `-base` before the extension and `.txt` as the extension), the
   run stopped before and resumes: keep that base, skip the
   uncommitted-paths check, and go on to step 3. Where the
   `<sprint-name>-certified.txt` mark also stands, run
   `.ok-planner/bin/review certified --sprint <this sprint's path>`
   first and show its output whole. Where it prints `SPRINT
   COMPLETE`, the goal is met with no new certification: offer the
   archive and the commit below as one owner act, as step 13 does.
   Otherwise go on to step 3.
   Where no base stands, sprint certification reads the change from
   the base commit, so the tree holds nothing but this sprint's work
   from here on. The planning session leaves its own files
   uncommitted: this file, its delta sidecar,
   `.ok-planner/release-boundaries.md`, the intake's two files
   (`.ok-planner/issues.jsonl` and
   `.ok-planner/closed-issues.jsonl`), the closed-record ledger
   `.ok-planner/closed-records.jsonl`, and the sketches and the
   discovery it archived. Where `git status --porcelain` lists a path
   outside `.ok-planner/`, stop, naming those paths, because
   certification would count them as this sprint's work. Otherwise
   write the output of `git rev-parse HEAD` to the base file.

3. Open the run. Where `.ok-planner/sprints/<sprint-name>-run.jsonl`
   stands, the run resumes: run `tasks use <that path>`, which also
   moves the tracker's pointer back from a `/converge` ledger, then
   `tasks retry --all`, which issues again every task that did not
   close `done` and every task an agent claimed and never closed.
   Otherwise run `tasks init <sprint-name> --file
   .ok-planner/sprints/<sprint-name>-run.jsonl`. Either way, run
   every registration and config below, again on a resumed run:
   `tasks agent register ok-opus`, and register the `build` prompt:
   write it with
   `.ok-planner/bin/review prompt --name build --sprint <this sprint's
   path> --out .ok-planner/sprints/<sprint-name>-build.md`, then `tasks prompt
   register build <that path>`. Declare the roles whose close carries
   a sweep: `tasks config set swept_roles '["build", "fix"]'`, so a
   build task closes `done` only with the sites its searches
   returned, each one staged. Declare the roles whose short close
   holds their waiters: `tasks config set held_roles '["build"]'`,
   so no stage starts on a build that closed `partial` or `blocked`
   before that build is refiled.
   Where step 2 found that the run opens its test stages, open them:
   a sprint whose groups file plans tests, or with
   `<sprint-name>-plan.json` beside it, plans tests, and under
   `testing.enabled` `on` the run opens them whether or not the sprint
   plans tests, for step 6a's speed read. Register the test profile,
   which runs the test support, test, verify, and speed tasks: `tasks
   agent register ok-test`. For each role and its template, `preflight` from `test-preflight`, `test-support`
   from `test-support`, `test` from `test-write`, `legacy` from
   `test-legacy`, `sweep` from `test-sweep`, `verify` from
   `test-verify`, and `speed` from `test-speed`, write the prompt with
   `.ok-planner/bin/review prompt --name <template> --sprint <this
   sprint's path> --out .ok-planner/sprints/<sprint-name>-<role>.md`,
   then `tasks prompt register <role> <that path>`. Declare the test
   pools: `tasks config set item_states '{"tests": ["open",
   "accepted", "sent-back"], "test-support": ["open", "made"], "ports":
   ["open"], "promises": ["open", "held", "rejected"], "speed":
   ["accepted", "sent-back", "product-slow"]}'`, and the fields their
   readers take as numbers: `tasks config set field_types '{"tests":
   {"silence": "integer"}, "speed": {"seconds": "number", "rank":
   "integer"}}'`. Select the test stages' calls for the completion
   report's `## Calls` beside the build's: `tasks config set calls
   '[{"pool": "divergences"}, {"pool": "calls"}]'`.

3a. Plan the tests, before any build task is filed. Where
   `<sprint-name>-groups.json` stands beside this file and
   `<sprint-name>-plan.json` does not, run "The test planning
   procedure" in `.claude/skills/plan-sprint/tests.md`. It opens the
   test planning run, `<sprint-name>-test-planning.jsonl` beside this
   file, or resumes it where it stands. It drains the programs, story,
   runtime, sort, and budget planners, the planner reviews, and the
   plan-wide review, applies the fixes as its "Fixing a planner's
   items" says, and assembles the plan beside this file. It asks the
   owner nothing. A scenario whose outcome this sprint's work changes
   is rewritten to the outcome this sprint states, and one whose code
   the work removes while its story stands is retired as a gap. A
   test the suite command does not run inside its silence period is
   planned in a form the command runs, or its outcome is recorded as
   untested. Each of these is a call. Each entry point no story serves
   is a program question, which sprint certification's owner list
   files in the intake. The procedure ends by moving the tracker back
   to this sprint's run. Where the groups file plans nothing, it files
   nothing and writes no plan. A sprint whose plan already stands
   beside it keeps that plan and skips this step.

4. Plan the work into stages from the implementation notes. Read the
   code each work item's notes name, in the tree as it stands now,
   before you file anything. Where the tree has moved since the
   notes' commit and a named site no longer matches, plan from the
   outcome the notes state and record the difference as a divergence
   call. Cut the sprint into stages, each **the smallest change that
   makes progress toward the completion contract and leaves the tree
   runnable**: it builds, nothing is half-wired, and the work after it
   can build on it. A stage lands one work item or a part of one. A
   work item that needs more than one agent's reading set becomes
   several stages in sequence. A taken improvement lands in the same
   stage as the change to its definition. Per stage, file one build
   task: `tasks file --role build --prompt build --agent ok-opus
   --key <stage> --files <the paths it may edit> --cites <the work
   items and slugs> --after <the build tasks of the stages it builds
   on, omitted where it builds on none> --brief "<the work items it
   lands, the improvements and deltas it applies, the behavior
   changes it carries by id with their rulings, and where the code
   is and what to reuse>"`. Two stages whose files overlap are
   chained with `--after`; a stage that applies a delta reaches its
   collection's catalog TOC too (`.ok-planner/design/concepts.md`,
   `stories.md`, or `decisions.md`, `.ok-planner/subjects.md` or
   `.ok-planner/practices.md`, or the docspec index
   `.ok-planner/docspec.md`, every one of which
   `python3 .ok-planner/bin/catalog-toc` regenerates), so two
   delta-bearing stages overlap. Stages with disjoint files run together. Apply a
   delta no work item implements in a stage of its own.
   Where step 3a assembled a plan, file one build task per time
   control its summary lists (`.ok-planner/bin/tests plan --sprint
   <this sprint's path> --show`), which builds that control as
   product code before the test stages run: `tasks file --role build
   --prompt build --agent ok-opus --key <the control's id> --files
   <its files> --cites <the control's id> <each scenario that waits on
   it> --after <the build tasks of the stages whose files it shares>
   --brief "<its form, its site, its files, its gate setting, and the
   scenarios that wait on it>"`. Record each as a call: `tasks item
   add --pool divergences --key <the control's id> --field kind=call
   --field site=<its site> --field choice="build time control <the
   control's id> as a code stage" --body "<what the time control
   does>"`.
   On a resumed run, file no stage twice. File no build task for a
   work item or a time control some build task's `--cites` already
   names; file a stage only for a work item or a time control no
   filed task cites. This step drains nothing.

5. Render the completion report with the staged list before the first
   drain: write the output of `tasks render --title "<this sprint's
   title>" --sprint <this sprint's path>` to the report file (step
   10), with `--planning
   .ok-planner/sprints/<sprint-name>-test-planning.jsonl` where that
   test planning run stands beside this file, as step 3a leaves it,
   on a resumed run too.

6. Keep the progress checklist. Where the harness task tools are
   available, mirror the stages as a live checklist. Create one entry
   per stage step 4 filed, before the first drain. Mark an entry in
   progress when the drain that runs its build task starts, or when its agent
   claims the task where the session runs the drain by hand, and done
   when that task closes `done`. Add one entry for sprint
   certification when every stage's build task has closed `done`.
   Mark that entry in progress at step 12 and done at step 13.
   On a resumed run, build the checklist from the run: one entry per
   stage the run holds, each marked done where its latest build task
   closed `done`.
   The run file is the record and the checklist is display.

6a. Run the test stages.
   Where the run opened test stages, file them after the build tasks.
   They are not build tasks, and they change no product code. Run
   `.ok-planner/bin/tests tasks --sprint <this sprint's path> --stage
   write --after <the latest build task of each code stage whose files
   a planned scenario's entry or test support reaches, and of each
   time control's stage>`. Where no code
   stage's files hold one, run it with no `--after`, and the test
   stages run beside the code stages. Every `--stage write` takes the
   same `--after`: the stage follows each task it names to that
   task's latest refile, so a code stage refiled under step 7 needs no
   new `--after`. Where the plan's budget names a test stack, the
   stage files the preflight task alone first, and files the rest
   once it closed `done`: one test support task per test support
   file the scenarios name and per open `test-support` item, one test
   task per story, or per chunk of at most `testing.chunk` of the
   story's scenarios the plan writes, rewrites, or retires, each after
   every test support task of that pass, and one legacy task per
   legacy file.
   Drain with step 7's loop. After each drain, run `tests tasks
   --sprint <this sprint's path> --stage verify`, which files one
   verify task per test task whose tests await their verifier, and
   one per promise a test task recorded that awaits its verifier, and
   drain. The next `--stage write` files again the tests a verifier
   sent back, one test task per chunk of each story's, with the
   reason, and each test task that closed `blocked` having filed a
   `test-support` item, after every test support task of that pass. Repeat `--stage write`, `--stage
   verify`, and the drains until neither stage files a task. Then
   `.ok-planner/bin/tests ports --sprint <this sprint's path>` adds
   each check the legacy tasks ported to
   `.ok-planner/review/config.json` `checks`. Where it refuses because
   a ported command starts a test runner, it adds no check: refile
   each legacy task it names with the refusal, `.ok-planner/bin/tasks
   refile <task> --brief "<its brief>; revise: <the refusal>"`, drain,
   and run `tests ports` again, until it adds the checks. Then, while
   `.ok-planner/bin/tests stray --sprint <this sprint's path>` lists a
   file, run `tests tasks --sprint <this sprint's path> --stage sweep`
   and drain. Then, where `.ok-planner/bin/tests enabled` prints `on`,
   run `tests tasks --sprint <this sprint's path> --stage speed --from
   state` once. It files one speed task for each of the
   `testing.slowest` slowest tests in the ranking the scenario list
   carries that has no speed acceptance at its current test file.
   Drain. Where a speed reviewer sent a test back, run `--stage write`
   and `--stage verify`, and drain after each, until neither files a
   task, so the rewrites land before sprint certification starts.
   On a resumed run, the test-stage verbs run again from `--stage
   write`, with the same `--after`, and each files only what the run
   lacks.

7. Drain with the loop at `.claude/skills/_tasks/drain.md`. Where
   step 6a ran the test stages, its drains already drained the build
   tasks, and this step drains whatever stands ready. The
   tracker holds every task that waits on a build closed `partial`
   or `blocked`: it issues none of them until a refile of that build
   exists, and they then wait on the refile. So refile each short
   build, as below, before you drain again.
   A build that closes `partial` is refiled for its remainder with
   `tasks refile <task>`; one that closes `partial` with a result
   starting `outside files:` is refiled with `tasks refile <task>
   --files <its files and that path>`. A build that closes `blocked`
   is refiled once. The session
   builds nothing and reviews nothing itself, and edits no file a
   running task owns.
   A test-stage task that closes `partial` or `blocked` is refiled
   the same way, save two the write stage files again itself, which
   you never refile by hand: a test a verifier or a speed reviewer
   sent back, and a test task that closed `blocked` having filed a
   `test-support` item. The write stage's refusals are genuine
   blockers under step 11: where `--stage write` refuses because the
   preflight closed `blocked` twice, a `test-support` item records a
   change other than `missing`, `changed`, `fixture`, or `seed`, a
   test support task closed `done` and left its `test-support` item
   open, the last two filings of one test task closed `blocked` and
   neither filed a `test-support` item,
   or a task it would file or refile waits on a task that, followed
   through the refiles the same pass plans, then to its latest
   refile in the run, closed other than `done`, surface its
   message and stop. So is `--stage speed`
   refusing because a test's last two speed tasks closed short of
   `done` or with no verdict.

8. Every stage applies its corpus deltas as part of the work that
   realizes them, and every new or amended story implemented in code
   carries the `@story:` annotation at the site that realizes it. The
   build prompt carries both rules.

9. Uncommitted work is the only record of the run. Every task stages
   the paths it touched as it closes (`git add <paths>`), and the run
   records them. Never run `git checkout`/`restore`/`reset`/`stash`/
   `clean` on your own initiative. Fix a bad edit forward by editing
   again.

10. The completion report lives beside this sprint file, same
    filename with `-completion` before the extension. The session
    re-renders it whole from the run before every drain: `##
    Stages` from the build tasks and `## Calls` from the run's
    `divergences` pool, one row per call an agent made without the
    owner. Build tasks record calls, forks, what they noticed, and
    the improvements they landed as items; the report is rendered,
    never hand-edited.
    Where the run opened test stages, `## Calls` also shows the run's
    `calls` pool, where the test stages record their calls, each
    legacy test a legacy task deleted or ported among them, as step
    3's `calls` setting selects. Where the test planning run step 3a
    opens stands beside this file, `## Calls` also shows that run's
    calls, each id prefixed `plan:`:
    each call the test plan's planners made, a rewrite to a changed
    outcome, a retire as a gap, and an outcome left untested among
    them, as that run's `calls` setting selects.

11. Work unsupervised to a defensible done. Do not pause for
    approval, confirmation, or progress checks. No step of execution
    or sprint certification waits on a person: no work item, no call,
    no line of the review facts, and no story's drive. File no task
    for the owner to perform. Where a story's benefit passes through
    a party outside the product, the drive and the tests use the
    local stand-in the review facts name for it. The archive and the
    commit after completion stay the owner's one act. Stop only on a
    genuine blocker: a credential or
    access you cannot obtain, a step impossible in the current state,
    a destructive or irreversible action not clearly authorized, a
    task closed `blocked` twice, or sprint certification being
    unrunnable for you. To stop, wait until no agent you started
    still runs, then write the stop record: the file
    `.ok-planner/sprints/<sprint-name>-stopped.txt` beside this file,
    holding the reason as plain text, one line per reason. Then run
    `.ok-planner/bin/review certified --sprint <this sprint's path>`,
    show its output whole, and stop. While the record stands, it
    prints `SPRINT STOPPED` with the reason, which meets the goal's
    condition while the contract stays unmet: the stop is no success,
    and the owner takes up the reason. The same goal line resumes the
    run from its base and its task record. Ambiguity is not a blocker: the builder makes the most
    plausible call and records it, or records a fork and builds the
    reading it judges best. Sprint certification reads both.

12. Code complete means every stage's latest build task closed
    `done`, and, where the run opened test stages, every test-stage
    task closed `done` at its latest filing, with neither `--stage
    write`, `--stage verify`, nor `--stage sweep` left to file a
    task. Then mark the checklist's sprint certification entry in
    progress, and run sprint certification immediately after:
    `/converge sprint <this sprint's path>`. It judges the change
    from the commit in the `-base.txt` file to the working tree,
    once, against this sprint: every outcome and taken improvement
    works, a user gets what each story promises when a driver uses
    the running product, for this sprint's new and changed stories
    where `testing.enabled` is `on` or `frozen` and for every story
    where it is `off`, every delta landed, every ruling holds, no
    unlisted behavior change breaks a user, and the project's checks
    pass. It fixes each defect in the sprint's scope, a drive failure
    the sprint's change caused among them, and each defect issue this
    sprint lists under `## Defects`, and verifies each fix on its own
    diff. A drive failure in code the change did not reach,
    and any other defect outside the sprint's scope, goes to the
    intake as a `category: defect` issue for the next `/converge`,
    and a question only the owner can decide goes to the intake for
    the next `/plan-sprint`.
    It ends by presenting its return block.

13. Re-render the completion report whole with the certification's
    calls: write the output of `tasks --file
    .ok-planner/sprints/<sprint-name>-run.jsonl render --title
    "<this sprint's title>" --sprint <this sprint's path>
    --certification <the /converge run's ledger>` to the report
    file, with `--planning
    .ok-planner/sprints/<sprint-name>-test-planning.jsonl` where that
    test planning run stands beside this file, as step 5 says.
    `--file` names this sprint's run, because `/converge`
    moved the tracker's pointer to its own ledger. Then write the
    return block into the completion report, after its rendered
    sections, under a `# Sprint certification` heading, with the
    `/converge` run's ledger path. Nothing renders the report after
    this. Mark the checklist's sprint certification entry done. Then
    run `.ok-planner/bin/review certified --sprint <this
    sprint's path>` and show its output whole. It checks items 1 to 3
    of the completion contract against the repository, and prints
    `SPRINT COMPLETE`, or `SPRINT NOT COMPLETE` with each failure.
    Whichever it prints, present the completion report's `## Calls`
    table to the owner and follow `{{CEREMONY-VETO}}` in
    `.claude/skills/_sprint/shared.md`, with `<rows>` as the rows of
    the completion report's `## Calls` table and `<problem>` as the
    row. Then, where it printed `SPRINT NOT COMPLETE`, name each
    failure to the owner and stop the run as step 11 says, with each
    failure a line of the stop record, without offering the archive:
    it is a genuine blocker under step 11. The `SPRINT STOPPED` that
    follows meets the goal's condition while the contract stays
    unmet, and the same goal line resumes the run. Where it printed `SPRINT
    COMPLETE`, offer the archive and the commit below as one
    owner act. Walk nothing else with the
    owner: every defect the run could not fix and every question it
    raised is already in the intake, for the next `/converge` or
    `/plan-sprint`.

**The archive and the commit.** The owner archives this sprint and
commits the work; offer both as one owner act, and wait. "Finish the
sprint" and "follow the boilerplate" are not a yes; both ask for the
presentation. On the owner's yes:

1. Close each issue this sprint promoted: for each id that
   `.ok-planner/bin/issues list --sprint <this file's name>` prints,
   run `.ok-planner/bin/issues close <id> --as promoted`, which moves
   its record to `.ok-planner/closed-issues.jsonl`.
2. Run `.ok-planner/bin/tasks split <path> ...` on this sprint's run
   file, its `-results.jsonl` file where one exists, and the
   `/converge` run's ledger, in place under
   `.ok-planner/review/runs/`, and show its output whole. It splits
   each file larger than `archive.part_bytes` in
   `.ok-planner/config.json` into numbered parts beside it,
   `<name>.part<n>.jsonl`, and removes the whole file from git's
   index and the disk; it leaves a smaller file whole. Split no other
   file: the intake's two files stay whole.
3. Make the closing commit, with this sprint still under
   `.ok-planner/sprints/`. Stage by name every path the sprint's
   change touched, the `/converge` run's ledger or its parts and its
   folder, and the intake's two files, `.ok-planner/issues.jsonl` and
   `.ok-planner/closed-issues.jsonl`. Commit those paths alone with
   `git commit -- <paths>`, naming each path that exists and each
   removed path the last commit holds, the `/converge` run's whole
   ledger where the split removed it or a file a task removed with
   `git rm` among them, and no other, so nothing else standing in the
   index rides along. This file and every file beside it that shares
   its filename stay out of the closing commit: step 8 commits them
   at their new paths.
4. Where `<sprint-name>-plan.json` stands beside this file, or
   `.ok-planner/bin/tests enabled` prints `on` or `frozen`, so sprint
   certification ran the suite, run `.ok-planner/bin/tests stamp
   --sprint .ok-planner/sprints/<this file's name> --commit <the
   closing commit's sha>` and show its output whole. It writes each
   planned story's test stamp, the scenario list, the speed ranking,
   the speed acceptances, and the `reaches` lists into
   `.ok-planner/test-state.json`.
5. Run `.ok-planner/bin/review close --kind sprint --name <this
   file's name> --commit <the closing commit's sha>` and show its
   output whole. It records the sprint's close in the closed-record
   ledger, `.ok-planner/closed-records.jsonl`.
6. Where `<sprint-name>-plan.json` stands beside this file, run
   `mkdir -p .ok-planner/test-plans`, then move the plan into
   `.ok-planner/test-plans/` under the same name, `git mv` for a
   tracked file and `mv` for an untracked one.
7. Move this file and every other file and folder beside it that
   shares its filename to `.ok-planner/history/sprints/`: each one
   whose name is this sprint's name, a `-`, and a suffix, such as the
   completion report, the run file or that file's parts, the
   `-results.jsonl` file or its parts, the `-base.txt` file, the
   `-certified.txt` mark `review certified` writes, the `-stopped.txt`
   stop record where one stands, every prompt the run wrote, the test
   planning run and its prompts, the groups file, and the delta
   sidecar. `ls -d .ok-planner/sprints/<sprint-name>-*` lists them;
   leave out the files of another sprint whose name starts with this
   one's. Use `git mv` for a tracked file and `mv` for an untracked
   one.
8. Commit the bookkeeping by name with `git commit -- <paths>`: each
   path step 6 and step 7 moved, at its old path and its new one,
   each sketch and each discovery file the planning session archived,
   at its old path and its new one, `.ok-planner/closed-records.jsonl`,
   and `.ok-planner/test-state.json` where step 4 ran. `git status
   --porcelain --untracked-files=all -- .ok-planner/sketches
   .ok-planner/history/sketches .ok-planner/discoveries
   .ok-planner/history/discoveries` lists the sketches and the
   discoveries: an `R  <old> -> <new>` line names both paths of a
   file `git mv` moved, a ` D <old>` or `D  <old>` line names a
   removed path, and a `?? <new>` line names a new path under
   `.ok-planner/history/`. Name each path that exists and each removed
   path the last commit holds, a `git mv` source or a whole file the
   split removed among them, and no other, so nothing else standing
   in the index rides along.

Where an archive step stopped partway, take it up where it stopped.
Where `.ok-planner/bin/review closed --kind sprint` lists this file's
name, steps 1 to 5 are done, so go on to step 6: `tests stamp` and
`review close` both refuse a sprint the ledger lists. Where the ledger
does not list it and the closing commit already stands, go on to
step 4 with that commit's sha. No step writes a `closed:` stamp or
reads a file under `.ok-planner/history/`. The next planning session
reads the closed-record ledger to detect work done out of band, and
its test planning reads the story stamps.

The owner publishes; the run never pushes.

## Completion contract

The work is done when all of the following hold, each verifiable
from the repository as it stands:

1. Every corpus matches every delta above, applied verbatim (from
   the sidecar where a heading points there): `.ok-planner/design/`
   for a concept, story, or decision, `.ok-planner/subjects/` or
   `.ok-planner/practices/` for a subject or practice, and
   `.ok-planner/docspec/` for a docspec, each with its catalog TOC
   regenerated, the docspec index `.ok-planner/docspec.md` among
   them; and `.ok-planner/surface/surface.md` for the surface
   intent.
2. The project builds, and the checks `.ok-planner/review/config.json`
   lists under `checks` pass on every file the change touched, or fail
   only where sprint certification's return lists the failure as a
   `stuck` defect.
3. The completion report beside this sprint (same filename with
   `-completion`) carries the return block of sprint certification
   (`/converge sprint`) run on this sprint, under `# Sprint certification`: the run's find
   loop ran once, and every defect stands `verified`, `declined`,
   `duplicate`, `stuck`, or `promised`, with every `stuck` defect
   listed for the owner. The run's drive took every story of its
   set: this sprint's new and changed stories where
   `testing.enabled` in `.ok-planner/config.json` is `on` or
   `frozen`, and every story where it is `off`. An empty set needs
   no drive. Drive commands unfilled or refused, or a stack that
   failed to start, mean the drive did not run. Where
   `testing.enabled` is `on` or `frozen`, the run's suite ran
   too: a whole-suite round ran after the last change, and every test
   that failed in it is `promised`, held by a `promised` defect or by
   an open issue on its scenario; every speed send-back is settled or
   returned to its last passing version; no code task, a build task
   or a certification fixer, staged a test path; and no stray test
   file stands, one no planned test claims and no plan kept.
   The run took up each defect issue this sprint lists under
   `## Defects`: each one the intake still holds open as a defect
   issue has a report in the run's ledger. A sprint with no
   `## Defects` section meets this term.

**The goal rule, for any checker verifying this contract.** The goal
is met when items 1–3 verify against the repository as it stands.
`.ok-planner/bin/review certified --sprint <this sprint's path>`
checks them there and prints `SPRINT COMPLETE` or `SPRINT NOT
COMPLETE`. While the stop record `<sprint-name>-stopped.txt` stands
beside this sprint, it prints `SPRINT STOPPED` with the record's
reason and checks nothing else: that line meets the goal's condition
while the contract stays unmet. The stop is no success: the owner
takes up the reason, and the same goal line resumes the run. Where
the `ls` of step 2 reports a tool that command loads missing, the
command cannot run, and that `ls` output meets the goal's condition
the same way.
It checks item 3's defect-issue term too: each defect issue this
sprint lists under `## Defects` that the intake still holds open as a
defect issue has a report in the run's ledger.
Under `testing.enabled` `on` or `frozen`, it checks item
3's suite terms too: the whole-suite round after the last change,
every failure in it `promised`, every speed send-back settled or
returned to its last passing version, no test path a code task
staged, and no stray test file. Under `off`, the suite is no term. A
checker that reads only the session, as `/goal`'s does,
decides from that command's latest output in the session; a checker
that runs commands runs it. A `stuck` defect listed in the
return, a check that still fails among them, is the owner's to take
up, and holds no term of the contract open. A `promised` defect is
the owner's too, through the issue the run files for it, and holds
no term open either.
Presenting the report, archiving, committing, and the
closed-record ledger's entry all follow completion, and none is a
term of the goal. A sprint the closed-record ledger,
`.ok-planner/closed-records.jsonl`, lists with its closing commit is
terminal: `review certified` answers from the ledger by the sprint's
file name, wherever the file stands. A missing
completion report, or one without the return block,
means not done. Nothing else counts either way.
