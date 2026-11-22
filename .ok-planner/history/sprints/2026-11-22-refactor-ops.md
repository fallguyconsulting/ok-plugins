---
approved: 2026-11-22
---
# Sprint: Refactor-ops, and the corpus for the setup group checks

## Intent

This sprint builds `/refactor-ops`, a verb that brings a project's ops
machinery in line with the testing guidance the suite carries, without
changing what the product does, and then certifies the result. It
takes up `sketch:2026-11-21-refactor-ops-sketch`, as settled with the
owner in this session: the verb writes and approves its own sprint,
audits the whole machinery against the whole guidance, runs only while
true-up's record says a run is owed, follows the project's testing
state, may make a bounded class of testability change to the product,
and routes each failing test by its reach. True-up judges each change
to the vendored guidance and records a run as owed. A new `refactor`
reason re-plans a story's recorded tests whole, and the speed path
gains one planner per pass that reads every reader's note together,
with the writing run per setup group.

The sprint also lands the corpus for the setup group breach and the
fifth suite run check, built outside a sprint on the owner's ruling,
and carries the four rulings the intake held.

Promoted issues: `suite-command-setup-groups-unchecked`,
`two-live-sprints-amend-one-artifact`,
`batch-intake-drain-skips-relevance-pass`,
`malformed-archive-ledger-blocks-every-true-up-mode`,
`carried-speed-send-back-lifetime`.

Reconciled against commit `bf83bfbbb1f8b0ad45349cfd5a6616e2de2e6437`, tree `e81df6995707d21fb3778fa798eee6b3f61c2450`.

## Corpus deltas

### New concept: ops-machinery

body: in the sidecar

### New story: bring-ops-machinery-current

body: in the sidecar

### New decision: refactor-ops-runs-as-a-generated-sprint

body: in the sidecar

### New decision: true-up-judges-guidance-changes

body: in the sidecar

### New decision: refactor-ops-audits-the-whole-machinery

body: in the sidecar

### New decision: testability-changes-bounded

body: in the sidecar

### New decision: refactor-ops-routes-fixes-by-reach

body: in the sidecar

### New decision: refactor-ops-follows-the-testing-state

body: in the sidecar

### New decision: refactor-reason-plans-stories-whole

body: in the sidecar

### New decision: speed-verdicts-planned-as-one-pass

body: in the sidecar

### Amend decision: testing-runs-inside-the-sprint

body: in the sidecar

### Amend decision: setup-groups-share-one-setup

body: in the sidecar

### Amend decision: speed-read-at-three-points

body: in the sidecar

### Amend decision: failed-speed-rewrite-returns-to-its-last-passing-version

body: in the sidecar

### Amend decision: rounds-checked-against-the-locks

body: in the sidecar

### Amend decision: round-failure-cleared-by-a-later-round

body: in the sidecar

### Amend decision: suite-contracts-checked-before-a-round

body: in the sidecar

### Amend decision: relevance-scoped-queue-gate

body: in the sidecar

### Amend decision: live-sprints-brought-current-on-true-up

body: in the sidecar

### Amend story: plan-a-sprint

body: in the sidecar

## Work items

1. **The `/refactor-ops` verb.** A new family skill, vendored like the
   others, that a project owner runs to bring the ops machinery in
   line with the carried guidance. Where true-up's record says no run
   is owed and the invocation does not name `full`, it says nothing is
   owed and stops. Otherwise one planner audits the whole guidance
   against the whole machinery and writes an ordinary sprint under
   `.ok-planner/sprints/`, with work items, implementation notes, and
   a test scope, and no corpus delta; one reviewer reads the plan
   against the guidance and the run's bounds and sends back what it
   misses or oversteps. The verb writes the sprint's approval mark,
   marks its scope as a refactor-ops run, files a judgment issue for
   each real tradeoff it meets, and hands the sprint to the standard
   execution. What the run plans follows `testing.enabled`: the whole
   machinery under `on`, the machinery but no test file under
   `frozen`, and the drive's stack tooling under `off`. The product
   changes only by a testability change. Makes true
   `story:bring-ops-machinery-current`,
   `decision:refactor-ops-runs-as-a-generated-sprint`,
   `decision:refactor-ops-audits-the-whole-machinery`,
   `decision:testability-changes-bounded`, and
   `decision:refactor-ops-follows-the-testing-state`, and the amended
   `decision:testing-runs-inside-the-sprint`.
2. **True-up judges each guidance change.** Where a plan would rewrite
   a vendored guidance file the ops machinery follows, diagnose names
   the area and the command that shows the change. The administration
   document states the criteria the front door's agent applies, and
   the front door's report names each call and its reason. On a call
   that a run is owed, true-up writes a committed record in the estate
   naming the area, the suite version, and the reasons, and every
   front-door report recommends `/refactor-ops` in one line while the
   record stands. A project bootstrapped with tests in its tree gets
   the record once. Under `testing.enabled` `off`, a change to the
   testing standard alone makes no run owed. Makes true
   `decision:true-up-judges-guidance-changes`.
3. **Certification of a refactor-ops run.** Sprint certification reads
   the refactor-ops mark on a sprint's scope. It fails the run where a
   changed path is neither ops machinery nor a testability change,
   routes a failing test whose `reaches` names no product file a
   testability change changed to a test task or a test support task
   and never to a product fixer, drives each story a testability
   change reaches, and clears true-up's owed record once the run's
   certification passes. Depends on work items 1 and 2. Makes true
   `decision:refactor-ops-routes-fixes-by-reach` and the certification
   half of `decision:refactor-ops-runs-as-a-generated-sprint`.
4. **The `refactor` reason.** `tests groups` takes stories and recorded
   runtime parts under a `refactor` reason, and the story and runtime
   planners plan each such story's recorded scenarios whole against
   the current guidance: keep, group, rewrite where the guidance asks,
   retire as a call where the guidance no longer counts the test as a
   scenario, and no new scenario or gap. The budget task runs on the
   groups such a plan forms. Makes true
   `decision:refactor-reason-plans-stories-whole`.
5. **Speed verdicts planned as one pass.** A speed reader ends with
   its verdict word and a note in its own words. Every `sent-back`
   verdict of a pass goes to one speed planner, which reads the pass's
   notes together with the recorded setup groups, decides what to act
   on, and writes each change into the plan; the plan-wide review
   checks it. One write task takes each changed setup group whole,
   and the test verifier reads the group whole after it. A carried
   send-back stays open while its file stands as the reader read it,
   as the tests tool already does. Makes true
   `decision:speed-verdicts-planned-as-one-pass` and the amended
   `decision:speed-read-at-three-points` and
   `decision:failed-speed-rewrite-returns-to-its-last-passing-version`.
6. **A batch drain checks the issues it leaves out.** A `/plan-sprint`
   drain over a batch of issues the owner names runs the relevance
   pass over the unruled open issues outside the batch, at Resolve
   and again at Approval, and walks each bearing one; a drain over
   the whole intake still skips it. Makes true the amended
   `decision:relevance-scoped-queue-gate`.
7. **The corpus records the code as built.** The setup group breach,
   the fifth suite run check, the ledger refusal in every true-up mode
   that writes, and the end of a carried speed send-back are in the
   tree, built on the owner's rulings. This item lands their deltas
   and brings any site that still states the earlier rule in line
   with them, such as a count of the suite run's checks. Makes true
   the amended `decision:rounds-checked-against-the-locks`,
   `decision:round-failure-cleared-by-a-later-round`,
   `decision:suite-contracts-checked-before-a-round`,
   `decision:live-sprints-brought-current-on-true-up`, and
   `story:plan-a-sprint`.

## Defects

- `discover-design-base-file-unchecked-commit`: `plugins/ok/families/ok-planner/skills/discover-design/SKILL.md:step 1` — in a repository with no commit, the whole audit runs, then fails at its last step with an error that never says to commit first
- `plan-sprint-reconcile-reads-live-sprint-as-out-of-band`: `plugins/ok/families/ok-planner/skills/plan-sprint/SKILL.md:Reconcile` — the out-of-band check is never told which sprints are running, so a running sprint's uncommitted design edits read as outside work
- `tests-stamp-drops-reach-and-entry`: `plugins/ok/families/ok-planner/scripts/tests:stamp` — recording a sprint's tests drops each test's reach and entry, so later speed briefs lack both
- `port-probe-counts-time-wait-as-holder`: `plugins/ok/families/ok-planner/scripts/ports:probe` — a socket the run's own server left closing counts as an outside holder, so the stack tool restarts for nothing and `stack cleanup` leaves the run behind
- `review-facts-omit-stamp-send-backs`: `.ok-planner/review/project.md:the tests tool` — the review facts describe `tests stamp` without the two keys it writes

## Tests

off

## Implementation notes

Planned against commit `bf83bfbbb1f8b0ad45349cfd5a6616e2de2e6437`.

### The `/refactor-ops` verb

**Calls**
- The verb is the family skill `skills/refactor-ops/SKILL.md`. Its two prompt blocks, `{{REFACTOR-OPS-PLANNER-PROMPT}}` and `{{REFACTOR-OPS-REVIEWER-PROMPT}}`, live in `skills/refactor-ops/prompts.md`. The session resolves their tokens itself and registers them, the way `plan-sprint/tests.md` handles its planner prompts. Decided by: `review prompt` reads only `prompts_dir` (`converge/prompts`), and `plan-sprint/tests.md` already uses this pattern.
- The gate reads true-up's record through a new `review owed [--json]` verb. Where the verb prints `nothing owed` and the invocation does not name `full`, the skill says nothing is owed and stops. Decided by: decision:refactor-ops-audits-the-whole-machinery.
- The sprint is written to `.ok-planner/sprints/<date>-refactor-ops.md`, with `-<n>` added where that name is taken. Its run is `<name>-refactor.jsonl` beside it, and its prompts are `<name>-refactor-plan.md` and `<name>-refactor-review.md`. Every one of these files shares the sprint's prefix, so archive step 7 moves them with the sprint. A sprint and run that stand with no approval mark resume through `tasks use` and `tasks retry --all`. Decided by: the sprint document's archive step and the stopped-run-resumes pattern.
- The planner and the reviewer each run as one `ok-opus` task, with roles `refactor-plan` and `refactor-review`. A send-back refiles the planner with the reviewer's findings in a `revise` brief, and the reviewer reads again. There are at most two send-back rounds. Each point still standing after the second round becomes a judgment issue, and the plan stands as the last round left it. Certification's bounds pass (work item 3) catches an overstep that remains. Decided by: plumbline-coding rule 4.7, and decision:refactor-ops-runs-as-a-generated-sprint ("asks the owner nothing… files a judgment issue").
- The planner records each tradeoff in a `tradeoffs` pool. The session files each one with `issues file`: kind `audit`, category `tooling`, or category `product-intent` for a removal action or a change to a story's outcome or a public contract. Decided by: decision:testability-changes-bounded, and the `{{ISSUE-FILE-FORMAT}}` kinds.
- The refactor-ops mark is a line `Scope: refactor-ops` in the sprint's `## Tests` section, under the state line. It is written under every testing state. `review scope --sprint <path>` prints `refactor-ops` or `sprint`. Decided by: the decision's words "the sprint's scope names it", and the fact that `## Tests` is the sprint's scope record and exists under `off`, where no groups file does.
- The planner names each story a testability change reaches as `story:<slug>`, in that change's work item. As a result, `review stories --sprint` (`sprint_stories` reads work-item citations) gives certification its drive set with no new code. Decided by: decision:refactor-ops-runs-as-a-generated-sprint ("the drive takes each story a testability change reaches").
- The verb ends with `{{PLANNING-HANDOFF}}` and its goal line, as `/plan-sprint` does. Every file the verb writes lies under `.ok-planner/`. Decided by: the work item ("hands the sprint to the standard execution"), and the decision ("base file … archive step run on it as on any sprint").
- Under `frozen`, a test support change the suite command's contract needs becomes a `tests groups --refactor-ops --support <path>=<change>` entry, and a test support task builds it in the test stages. Build tasks may not stage test paths: the contract's "no code task staged a test path" term forbids it. Decided by: decision:refactor-ops-follows-the-testing-state, and the completion contract.
- README.md is left alone. Decided by: it is documentation under docspec `readme`, and only a documentation sprint writes documentation.
- Staging, for the executing session. Chain every pair of stages whose files overlap:
  - Work items 1, 4, and 5 all edit `scripts/tests` (item 1 through `cmd_groups`) and `plan-sprint/sprint-document.md`.
  - Work items 4 and 5 both edit `plan-sprint/tests.md` and `_sprint/shared.md`.
  - Work items 1 and 2 both edit `admin/true-up`.
  - Work items 1, 2, and 3 all edit `scripts/review`.
  - Work items 2 and 7 both edit `plugins/ok/skills/ok/SKILL.md` and `admin/ADMINISTRATION.md`.
  - Work items 3, 5, and 7 all edit `converge/SKILL.md` and `converge/prompts/merge.md`.
  - Work items 1, 2, 3, 4, 5, and 7 all edit `.ok-planner/review/project.md`.
  - Work item 3 depends on work items 1 and 2, as the sprint says.
  - The B9 boilerplate edit also carries work item 3's archive-step line, so file it in one stage with the `retired-boilerplate.json` update.

  Decided by: step 4 of "How to execute this sprint" (stages whose files overlap are chained).
- The verb's preconditions refuse where `git status --porcelain` lists a path outside `.ok-planner/`, naming each path, and the verb writes the sprint's ``Reconciled against commit `<sha>`, tree `<tree>`.`` line from `git rev-parse HEAD` and the tree section 3 of `/plan-sprint` computes. So `{{PLANNING-HANDOFF}}` meets no path outside `.ok-planner/` and never asks the owner to commit. Decided by: decision:refactor-ops-runs-as-a-generated-sprint ("asks the owner nothing").
- The run file `<name>-refactor.jsonl` is a `task-run` runtime part this item adds, with the pools `tradeoffs` and `review` and the planner's `refactor` and `support` items. Decided by: the implementation notes review (a new run's pools are a runtime part).

**Changes**
- `plugins/ok/families/ok-planner/skills/refactor-ops/SKILL.md`: new. The frontmatter carries an "ONLY activated by explicit /refactor-ops…" description and the `full` argument. The steps run in this order:
  1. Preconditions: `tasks`, `issues`, `review`, and `tests` under `.ok-planner/bin/`, and the profiles under `.claude/agents/`. Refuse, naming each path, where `git status --porcelain` lists a path outside `.ok-planner/`.
  2. The `review owed` gate. Keep each area and its `at` stamp that `review owed --json` prints, for the sprint's `Owed:` line.
  3. `tests enabled` decides the tier.
  4. Open the run, register the `ok-opus` agent and the two prompts, and declare the pools `tradeoffs` and `review`.
  5. File the planner and drain. File the reviewer and drain. Handle the send-back loop.
  6. Under `on`, run `tests groups --sprint <path> --refactor-ops --refactor <slugs> --refactor-parts <parts> [--support …]` from the planner's `refactor` items. Under `frozen`, run the same with `--frozen --refactor-ops [--support …]` only. Under `off`, run no `tests groups`. Then write `## Tests` from the verb's output, with the Scope line and, beside it, an `Owed:` line naming each area and its `at` stamp kept at step 2 (`Owed: none` on a `full` run with no record).
  7. File each tradeoff issue.
  8. Write the sprint's ``Reconciled against commit `<sha>`, tree `<tree>`.`` line from `git rev-parse HEAD` and the current tree, then the frontmatter `approved: <date>`.
  9. Hand off.
  10. Report: what is owed, the work items, the issues filed, and the goal line.
- `plugins/ok/families/ok-planner/skills/refactor-ops/prompts.md`: new.
  - The planner prompt transcludes `{{LEAF-AGENT-RULE}}`, `{{BEHAVIOR-CHANGE-DEFINITION}}`, `{{RELEASE-BOUNDARIES}}`, `{{BEHAVIOR-RULINGS}}`, `{{OWNER-QUESTION-TEST}}`, `{{NO-PERSON-RULE}}`, `{{TEST-SCENARIO-DEFINITION}}`, and `{{TEST-WASTE-RULE}}`.
  - It reads the whole guidance: `.ok-planner/docs/testing.md`, `.ok-planner/docs/stack-helpers.md`, the Tests, Time controls, and Testability sections of `.claude/rules/plumbline-cheatsheet.md`, the TEST-* blocks of `.claude/skills/_sprint/shared.md`, `.claude/skills/converge/prompts/test-*.md`, `.claude/skills/plan-sprint/tests*.md`, `.claude/skills/ok-setup/SKILL.md`, and `.ok-planner/bin/tests --help` for the suite command's contract.
  - It reads the whole machinery: `testing.*`, the suite command, `testing.setup`, and the files they run, the test paths and test support, the stack tooling, and the stack lines of `.ok-planner/review/project.md`.
  - It states the ops-machinery boundary, the testability class, and the tier rules.
  - It writes the sprint from `{{SPRINT-DOCUMENT-TEMPLATE}}` with no corpus delta. The implementation notes follow `{{IMPLEMENTATION-NOTES-FORM}}`.
  - It records `refactor` items (story or part), `support` items, and `tradeoffs` items.
  - The reviewer prompt checks the plan against the guidance and the bounds, and records `review` findings with `fix`.
- `checks/token-resolution::DEFINITIONS`: changed. It adds `plugins/ok/families/ok-planner/skills/refactor-ops/prompts.md`, so its blocks' tokens are checked.
- `plugins/ok/families/ok-planner/admin/true-up::SKILLS`, `::UNPREFIXED`: changed. They add `"refactor-ops": "refactor-ops"` and `refactor-ops` to the alternation.
- `plugins/ok/families/ok-planner/scripts/review::refactor_ops_run`, `::cmd_scope`: new. Together they make the `scope --sprint <path>` verb. It reads `## Tests` through `section_lines`, prints `refactor-ops` or `sprint`, and takes the sprint at `.ok-planner/sprints/` or at the archived path, as `stories --sprint` does.
- `plugins/ok/families/ok-planner/scripts/review::cmd_owed`, `::REFACTOR_OWED`, `::read_owed`: new. `owed [--json]` prints each area with its version and reasons, or `nothing owed`. The verb is added to `VERB_HELP` and to `build_parser`.
- `plugins/ok/families/ok-planner/scripts/tests::cmd_groups` (`--refactor-ops`, `--support`): changed. See work item 4. This item needs `--support <path>=<change>`. Under a refactor scope the verb records `support: [{path, change}]`, and `plans_anything` counts it.
- `plugins/ok/families/ok-planner/skills/plan-sprint/sprint-document.md::{{SPRINT-DOCUMENT-TEMPLATE}}`: changed in the `## Tests` comment only, not in the boilerplate. It says that a sprint `/refactor-ops` writes carries `Scope: refactor-ops` and an `Owed:` line under the state line.
- `plugins/ok/families/ok-planner/CLAUDE.md`: changed. "ten verbs" becomes eleven, `/refactor-ops` is added, and a layout line is added for `skills/refactor-ops/`.
- `docs/integration-contract.md` §Current conformance: changed. It adds `refactor-ops` to the vendored skills, and adds the record `.ok-planner/refactor-ops-owed.json`, naming every writer: the core's `owe`, `apply_plan`'s bootstrap record, and `review certified`'s clear.
- `plugins/ok/families/ok-planner/scripts/ok-planner-cheatsheet.md` (Lifecycle and Tests), `scripts/ok-planner-CLAUDE.md` (Lifecycle summary and records list), and `docs/plumbline-cheatsheet.md` (Tooling list): changed. Each gains one line naming `/refactor-ops` and what it does. `scripts/ok-planner-cheatsheet.md` also adds `refactor-ops-owed.json` to its records list, beside `true-up-standing.json`.
- `.ok-planner/review/project.md` "Scripts for developers and operators": changed. It adds `review scope`, `review owed`, and the new `tests groups` flags.
- Corpus: apply concept:ops-machinery, story:bring-ops-machinery-current, decision:refactor-ops-runs-as-a-generated-sprint, decision:refactor-ops-audits-the-whole-machinery, decision:testability-changes-bounded, and decision:refactor-ops-follows-the-testing-state, plus the amendment of decision:testing-runs-inside-the-sprint, verbatim from the sidecar. Then run `python3 .ok-planner/bin/catalog-toc` to regenerate the catalog TOCs. Leave `@story:bring-ops-machinery-current` and the four `@decision:` tags at the skill's gate and planner steps.

**Behavior changes**
- **B1** `plugins/ok/families/ok-planner/admin/true-up::SKILLS`. Before: true-up vendors ten family skills. After: it also vendors `.claude/skills/refactor-ops/`.
  Users: in the release: `checks/vendored-layer::payload_skills`, which reads the skills folder and needs no edit, and the integration contract list. Across Trued-up projects: each project gets the folder on its next `/ok`. A project that holds its own `.claude/skills/refactor-ops/` meets true-up's existing collision rule (`COLLIDED`/`owned`).
  Ruling: preserve (call). The folder is an addition no existing caller reaches, and a name collision is settled by the existing whole-file-ownership rule.

**New surface**
- `/refactor-ops [full]`, declared in `plugins/ok/families/ok-planner/skills/refactor-ops/SKILL.md`: public by the "Slash commands" class rule.
- `review scope --sprint`, `review owed`, and `tests groups --refactor-ops/--refactor/--refactor-parts/--support`: internal.

**Tested stories**
- None.

**Runtime parts**
- `refactor-ops-record`: added. It is `.ok-planner/refactor-ops-owed.json`, read by `scripts/review::read_owed`.
- `groups-file`: changed. The `-groups.json` beside a sprint gains the refactor keys, written by `scripts/tests::cmd_groups`.
- `task-run`: changed. A new run, `<name>-refactor.jsonl` beside the sprint, holds the pools `tradeoffs` and `review` and the planner's `refactor` and `support` items, written by `scripts/tasks` through the verb.

### True-up judges each guidance change

**Calls**
- A fixed table `GUIDANCE_AREAS` in the core maps vendored paths to areas:
  - `testing-standard`: `.ok-planner/docs/testing.md`.
  - `stack-helpers`: `.ok-planner/docs/stack-helpers.md`.
  - `suite-command`: `.ok-planner/bin/tests`.
  - `test-rules`: `.claude/skills/_sprint/shared.md`, `.claude/skills/converge/prompts/test-*.md`, `.claude/skills/plan-sprint/tests*.md`, `.claude/skills/ok-setup/SKILL.md`, `.claude/rules/plumbline-cheatsheet.md`, and `.claude/agents/ok-test.md`.

  Decided by: the decision's list ("the testing standard, the stack helpers' reference, the suite command's contract, or the test rules in the vendored skills").
- Diagnose prints one `guidance: <area>: <path>; show: bash "<core>" show <path>` line for each table path whose on-disk text differs from `exp[path]`. These lines change no exit code. Decided by: the work item, and the way `recommend:` lines already print.
- `guidance_lines` skips a table path absent on disk: a first vendoring has no vendored copy to compare, and the bootstrap record covers it. Decided by: decision:true-up-judges-guidance-changes ("a project bootstrapped … gets the record once").
- `show <path>` also prints the diff from the vendored copy to `exp[path]` for a vendored file. Today it covers only `rewrite_plan()`, so the command the work item names would refuse. Decided by: the work item ("the command that shows the change").
- The record is written by a new core mode, `owe <area> --reason <text>`, and `owe --drop <area>` removes one area for the owner's overrule. `owe` joins `MID_RUN_MODES`, so it refuses mid-run and on a malformed ledger. `owe <area>` refuses an area the table lacks. `owe --drop` takes any area the record holds, `bootstrap` included, and refuses only an area the record does not hold. It refuses `owe testing-standard` while `testing.enabled` is `off`. Decided by: "All writes happen inside the true-up core" (`ok/SKILL.md` Boundaries), and the decision's `off` clause.
- The record's shape is `{"areas": {<area>: {"version": <carried suite version>, "reasons": [..], "at": <UTC>}}}`. It is written by `scripts/review::write_owed` through `issues::write_records`, under a lock `.ok-planner/.cache/refactor-ops.lock`, read and written inside that lock. The core calls it through `carried_review()`. Decided by: plumbline-coding rules 3 and 6, and the project facts naming the atomic-replace helper.
- The agent judges each `guidance:` line at step 4.2, before the plan runs, because after apply `show` has nothing left to diff. It runs `owe` after the apply succeeds. On abort it writes nothing. Decided by: the core's `show` reads the plan as it stands.
- A bootstrap apply writes the record once, area `bootstrap`, with the reason "the project holds tests and no earlier vendored guidance". Bootstrap means no `.ok-planner/CLAUDE.md` stamp stood before the apply. "Tests in its tree" means a tracked file matches the `tests` patterns. Decided by: the decision's "gets the record once".
- Every report recommends the run: diagnose and the `report` mode print `recommend: run /refactor-ops: <record path> names a run owed for <areas> since v<version>` while the record stands. Decided by: the work item ("every front-door report recommends `/refactor-ops` in one line").
- Step 7 of `plugins/ok/skills/ok/SKILL.md` relays the recommendation from a read made after step 4.6's `owe` (`review owed`), not from the bare true-up's `report`, which runs before `owe`. Decided by: the report must name the record as `owe` left it.

**Changes**
- `plugins/ok/families/ok-planner/admin/true-up` (bash): changed. `USAGE` and the mode `case` gain `owe`.
- `plugins/ok/families/ok-planner/admin/true-up::GUIDANCE_AREAS`, `::guidance_lines`: new. They are called in the `diagnose` branch after `print_plan`.
- `plugins/ok/families/ok-planner/admin/true-up` `show` branch: changed. It falls back to `exp` for a vendored path that differs.
- `plugins/ok/families/ok-planner/admin/true-up` `owe` branch and `::MID_RUN_MODES`: new and changed.
- `plugins/ok/families/ok-planner/admin/true-up::owed_recommendation`: new. It runs in `diagnose` and in `report`.
- `plugins/ok/families/ok-planner/admin/true-up::apply_plan`: changed. It writes the bootstrap record.
- `plugins/ok/families/ok-planner/scripts/review::write_owed`, `::clear_owed`, `::OWNER_PATHS`: new and changed. The record path is added under `record`.
- `checks/owned-paths::check_planner`: changed. It adds a needle for the record path, taken from `carried_review()`, and an `owe` region. The build places the `owe` branch, `guidance_lines`, and `owed_recommendation` so every existing region keeps its start and end anchors.
- `plugins/ok/families/ok-planner/admin/ADMINISTRATION.md`: changed.
  - §The core's modes gains `owe`.
  - A new section, "Judge each guidance change", states the criteria: does following the change mean rewriting tests, test support, the suite command, or stack tooling? A new unit, a new field the command reads, or a new check meets the criteria; a rewording does not. The section also states the `off` clause.
  - §What the administration does NOT do adds the record to the owned set.
- `plugins/ok/skills/ok/SKILL.md`: changed.
  - Step 4.2: judge each `guidance:` line with `show`.
  - Step 4.6: after apply, run `owe` for each owed area.
  - Step 7: add a line per call with its reason, relay diagnose's `recommend:` lines, and relay the refactor-ops recommendation from `review owed`, read after step 4.6's `owe`.
  - The modes paragraph gains `owe`.
- `.ok-planner/review/project.md` (the true-up bullet): changed. It adds `owe` and the widened `show`.
- Corpus: apply decision:true-up-judges-guidance-changes, then run catalog-toc. Leave a `@decision:` tag at `guidance_lines` and at the `owe` branch.

**Behavior changes**
- **B2** `plugins/ok/families/ok-planner/admin/true-up` `show`. Before: refuses a path outside `rewrite_plan()`. After: prints the diff of a vendored file that differs from its carried rendering.
  Users: in the release: the front door's step 4.
  Ruling: rewrite.
- **B3** `plugins/ok/families/ok-planner/admin/true-up` `diagnose`/`report` output. Before: no `guidance:` lines and no refactor `recommend:` line. After: both are printed, and exit codes are unchanged.
  Users: in the release: the front door's steps 4 and 7. `back-out`'s `trial_plan` reads only the `PLAN:` and `DESTRUCTIVE:` lines, so it is unaffected.
  Ruling: rewrite.
- **B4** `plugins/ok/families/ok-planner/admin/true-up::apply_plan` on bootstrap. Before: writes no record. After: writes `.ok-planner/refactor-ops-owed.json` where tests stand.
  Users: in the release: `review owed` and `/refactor-ops`. Across Trued-up projects: the estate's file names; this is an addition no earlier reader reaches.
  Ruling: preserve (call).
- **B5** `plugins/ok/skills/ok/SKILL.md` steps 4 and 7. Before: the report holds no guidance calls. After: each call, its reason, and the recommendation.
  Users: across the public surface: owners running `/ok`, who get the new text with the plugin.
  Ruling: migrate: `/ok` takes every invocation it took before and ends at the same outcomes. The report adds the calls and the recommendation decision:true-up-judges-guidance-changes states, which the owner approved in this sprint (call).

**New surface**
- `true-up owe <area> --reason <text>` and `owe --drop <area>`, declared in `plugins/ok/families/ok-planner/admin/true-up`: internal.

**Tested stories**
- None.

**Runtime parts**
- `refactor-ops-record`: changed. Written by `scripts/review::write_owed` and called from `true-up` `owe` and `apply_plan`.

### Certification of a refactor-ops run

**Calls**
- A new sprint class, C5 "Change outside a refactor-ops run's bounds", for a changed file (from `review changed`) that is neither ops machinery nor a testability change. It is reported by a new `bounds` pass, which the review root cuts only where `review scope` prints `refactor-ops`. Its fixer returns the path to the base (`git show <base>:./<path>`). A stuck C5 becomes a judgment issue, as any stuck defect does. `review certified` adds no term of its own, because the completion contract says a stuck defect holds no term open. Decided by: the `{{SPRINT-CATALOG}}` shape and the boilerplate contract.
- The bounds pass records one `bounds` item per changed file (`path`, `class=machinery|testability`). The merge reads those items for the product files a testability change changed. Decided by: no mechanical source tells machinery apart (the concept's "a passage … even where it stands in a file that is not").
- Routing in a refactor-ops run: a T1 or T2 report whose `files` names no `bounds` item of class `testability` merges at `rewrite` with `--field route=machinery`, plus one `tests` item set `sent-back` for its test, with the reason "fails with no changed product file in its reach: the fault is in the test, its test support, or the suite command". The write stage files the test task, and a test task blocked on test support files a `test-support` item, which is the existing route. T3 (`perf:`) still goes to a fixer, since a product-slow fix is a testability change. T4 still goes to `rewrite`. Decided by: decision:refactor-ops-routes-fixes-by-reach.
- A test with no `reaches`, including every test under `testing.reaches: none`, names no file, so it routes to a test task. Decided by: the decision's "every other failing test", and the planning rule that a recorded test with no `reaches` names no file. The residual risk is that a product fault a testability change puts in reach of such a test reaches no fixer. The completion report's calls table names this for veto.
- The record clears in `review certified`: on `SPRINT COMPLETE` for a sprint whose scope is `refactor-ops`, it calls `clear_owed` and prints `cleared: <record path>`. The record is classed `record`, so `review changed` and the bounds pass never list it. The archive step names its removal (see B9). Decided by: the work item ("clears true-up's owed record once the run's certification passes").
- `clear_owed` removes only the areas the sprint's `Owed:` line names whose `at` stamp the record still holds, under the record's lock. It removes the file only where no area is left. A `full` run whose line reads `Owed: none` clears nothing. So an area a later true-up wrote while the sprint waited unexecuted stands. Decided by: plumbline-coding rule 3.7.
- The shape line in setup step 1 and the return's `sprint` line name the scope and the C5 count only on a refactor-ops run. Every other run's shape line and return block stay as they are. Decided by: keeping the public return block's contract for every existing caller.
- Under `on`, a T2 `leftovers--` or T1 `stopped--silence` failure whose tests reach no `testability` file routes with one `tests` item set `sent-back` per test the failure's `tests` field names, as converge 6a reruns them. Decided by: decision:refactor-ops-routes-fixes-by-reach, and the 6a shape.
- Under `frozen`, the run makes no testability change and rewrites no test file, so a failing test never goes to a test task. Where the fault lies in test support or the suite command, it goes to a test support task through a `test-support` item. Where the test itself is at fault, the owner list files a judgment issue and the test stays as it stands. Decided by: decision:refactor-ops-follows-the-testing-state.
- The C5 scope also covers a file the run added that the base does not show. Its fixer deletes that file. Decided by: decision:refactor-ops-runs-as-a-generated-sprint ("every changed file … is ops machinery or a testability change").
- `bounds` is a `task-run` pool converge step 5 declares, so the certification ledger is a `task-run` runtime part this item changes. Decided by: the implementation notes review (a new pool is a runtime part).

**Changes**
- `plugins/ok/families/ok-planner/skills/_sprint/shared.md::{{SPRINT-CATALOG}}`: changed. It adds the C5 row and its fix sentence, and states the scope rule: in a refactor-ops run, C5 is in scope wherever the base shows the file, and for a file the run added that the base does not show, which the C5 fixer deletes.
- `plugins/ok/families/ok-planner/skills/converge/prompts/sprint-review.md` §Cut the passes: changed. Where `.ok-planner/bin/review scope --sprint [SPRINT PATH]` prints `refactor-ops`, it cuts one `bounds` pass over every changed file.
- `plugins/ok/families/ok-planner/skills/converge/prompts/sprint-pass.md` §The passes: changed. It adds the `bounds` row, which judges each file against the concept:ops-machinery boundary and the decision:testability-changes-bounded list, records the `bounds` items, and reports C5.
- `plugins/ok/families/ok-planner/skills/converge/prompts/merge.md` §The suite's reports: changed. It adds the refactor-ops routing: under `on`, one `tests` item per test, `leftovers--` and `stopped--silence` failures included; under `frozen`, a `test-support` item or a judgment item.
- `plugins/ok/families/ok-planner/skills/converge/prompts/merge.md` §A sprint's reports, step 2 "Is it covered?": changed. It adds C5 to the list.
- `plugins/ok/families/ok-planner/skills/converge/prompts/fix.md`: changed. It adds the C5 fix: return a changed file to the base, or delete a file the base does not show.
- `plugins/ok/families/ok-planner/skills/converge/SKILL.md` sprint mode: changed.
  - Setup step 1 runs `review scope`. On a refactor-ops run only, it names the scope in the shape line.
  - Step 5 declares a `bounds` pool `["open"]` in `item_states`.
  - The sprint-mode text says the review cuts a bounds pass on a refactor-ops run, and the merge routes by reach.
  - On a refactor-ops run only, the return's `sprint` line names the scope and the C5 count.
- `plugins/ok/families/ok-planner/scripts/review::cmd_certified`: changed. It clears the record on COMPLETE for a refactor-ops scope, through `clear_owed`.
- `plugins/ok/families/ok-planner/scripts/review::clear_owed`: changed (from work item 2). It takes the sprint's `Owed:` areas and `at` stamps, removes only the areas whose stamps match, under the record's lock, and removes the file only where none is left.
- `.ok-planner/review/project.md` (the `certified` bullet): changed.
- Corpus: apply decision:refactor-ops-routes-fixes-by-reach, then run catalog-toc. Leave a tag at the merge routing paragraph and at `cmd_certified`'s clear.

**Behavior changes**
- None. Every change is new code no existing user reaches: each branch runs only for a sprint whose `## Tests` holds `Scope: refactor-ops`, which no existing sprint holds.

**Tested stories**
- None.

**Runtime parts**
- `refactor-ops-record`: changed. Its matching areas are cleared by `scripts/review::clear_owed` from `cmd_certified`.
- `task-run`: changed. The certification ledger gains the `bounds` pool, written by `scripts/tasks` through converge step 5 and the bounds pass.

### The `refactor` reason

**Calls**
- The flags are `tests groups --refactor-ops [--refactor <story slug> ...] [--refactor-parts <part slug> ...] [--support <path>=<change> ...]`.
  - `--refactor-ops` refuses `--replan`, `--take`, `--new`, `--widen`, and `--parts`.
  - Under `--frozen`, it also refuses `--refactor` and `--refactor-parts`.
  - `--refactor` refuses a slug with no story file.
  - `--refactor-parts` refuses a part with no recorded runtime scenario.
  - With `--refactor-ops`, the runtime planner runs only for the refactor parts. This keeps the run from planning a new outcome for an uncovered part.

  Decided by: decision:testing-runs-inside-the-sprint (amended: "plans no new outcome") and decision:refactor-reason-plans-stories-whole.
- A test moved into a setup group is planned as a `rewrite` with `setup_group=<the group>`, because the test must take its setup from the group. A kept test stays `keep`. Decided by: `{{TEST-SETUP-GROUP-RULE}}` ("a test in a setup group reads what the group's setup built").
- `tests plan` refuses, for a story whose every reason is `refactor`, and for a refactor part:
  - a `new` scenario;
  - a `retire` with `gap` true;
  - a recorded scenario the planner names nowhere, because "whole" means every scenario.

  Each refusal names the item and the task, as a judgment fix. Decided by: the decision ("plans no new scenario and no gap", "plans its recorded scenarios whole").
- A retired shape-check test ports through a `legacy` item with `sort=port`, which `tests plan` accepts on that scenario's test file even outside a taken folder. The write stage files the legacy task and no test task for that retire. Decided by: the decision ("ports that check as a legacy sort does").
- The `groups-file` keys `refactor_ops`, `refactor`, `refactor_parts`, and `support` are read as false or empty where absent. An earlier release's groups file reads as it does today. Decided by: the Trued-up projects boundary (an approved sprint not yet run carries a groups file an earlier release wrote).
- A refactor re-plan takes no legacy folder, because adopting a legacy test records a new scenario. `--refactor-ops` keeps refusing `--take`. The refactor-ops planner files a tradeoff for each legacy folder of test files no scenario claims, and the verb files it as a judgment issue naming `/plan-sprint`'s legacy offer. Decided by: decision:refactor-reason-plans-stories-whole.

**Changes**
- `plugins/ok/families/ok-planner/scripts/tests::cmd_groups`, `::touched_stories`, `::runtime_marked`, `::runtime_brief`, `::plans_anything`, `::build_parser`, `::main` (refusals): changed. They add the refactor reason, the refactor parts, and the support entries, and the record keys above.
- `plugins/ok/families/ok-planner/scripts/tests::assembled_plan`, `::plan_failures`: changed. They add the refactor refusals, accept the legacy port, carry `support` into the plan, and leave out the `standing` keep for a refactor story.
- `plugins/ok/families/ok-planner/scripts/tests::stage_write`, `::stage_test_support`: changed. They file one test support task per plan `support` entry, and skip the test task for a retire that a legacy port covers.
- `plugins/ok/families/ok-planner/scripts/tests` help text (groups and plan): changed.
- `plugins/ok/families/ok-planner/skills/plan-sprint/tests-story.md`: changed. It adds the `refactor` reason: keep, group, rewrite where the guidance asks, retire with a call and a port, and no new scenario or gap.
- `plugins/ok/families/ok-planner/skills/plan-sprint/tests-runtime.md`: changed. It adds refactor parts and the record's `refactor_ops` mark.
- `plugins/ok/families/ok-planner/skills/plan-sprint/tests.md`: changed.
  - "Nothing to plan" counts `support`.
  - The budget condition list adds "a setup group a refactor re-plan formed or changed".
  - The planner review gains a check that a refactor story holds no `new` and no gap.
  - `{{TEST-SETUP-GROUP-RULE}}` carries "save a `refactor` re-plan, which may regroup".
- `.ok-planner/review/project.md` (the tests `groups`/`plan` text): changed.
- Corpus: apply decision:refactor-reason-plans-stories-whole and the amendment of decision:setup-groups-share-one-setup, which names both the refactor regroup and the speed planner. That is one artifact, so it is one delta, landed here. Then run catalog-toc.

**Behavior changes**
- None. Every change is new code no existing user reaches: every existing invocation of `groups` and `plan` keeps its output, and an earlier release's groups file reads as one with no refactor scope.

**Tested stories**
- None.

**Runtime parts**
- `groups-file`: changed. `scripts/tests::cmd_groups` and `read_groups`.
- `test-plan`: changed. The `-plan.json` gains `support`, written by `scripts/tests::assembled_plan`.

### Speed verdicts planned as one pass

**Calls**
- The sequence runs inside `tests tasks --stage write`, so the existing "repeat write and verify until neither files a task" loops in execution step 6a and in converge 3a.2/5a need no new step:
  - **Pass A**: for the `sent-back` speed verdicts that no `speed-plan` task cites, file one `speed-plan` task (`ok-opus`, key `speed-plan:<n>`, citing the verdict ids, its brief carrying each verdict's subject, digest, and note, plus the plan's and the scenario list's setup groups), and no test task for those tests.
  - **Pass B**: once that task closes `done`, merge its `speed_changes` items into `-plan.json` and file one `plan-review` task.
  - **Pass C**: where open `review` findings name the planner, refile it once with the findings and merge again, with no second review, as in planning step 5. Then file one test task per changed setup group, its `files` being the group's setup file plus each member test that must change.

  Decided by: decision:speed-verdicts-planned-as-one-pass.
- A changed test becomes a `rewrite` in the plan, carrying its recorded test, locks, and plan text, with `speed=<verdict ids>`. A moved test whose code does not change is a `keep` with its new `setup_group`. A formed or split group goes into `setup_groups`. Where no plan stands, the merge writes `-plan.json` from `sprint_plan`, carrying `kept`. Decided by: `stamp` keeps every recorded scenario the plan omits (`stamped_list`), so no recorded scenario is lost.
- `{{TEST-PLAN-WIDE-REVIEW-PROMPT}}` moves into `skills/_sprint/shared.md`, so `review prompt` can resolve it from a new template `converge/prompts/test-plan-review.md`. `tests.md` keeps the token, which it already resolves from `shared.md`. A brief that opens `speed plan <task>` reads that run's `speed_changes` items in place of the planners' `scenarios`. Decided by: `block_sources` in `.ok-planner/review/config.json` lists `shared.md` and not `plan-sprint/tests.md`.
- The speed reader stops writing `tests` and `test-support` items. It records its verdict with a `note` field and keeps `reason`, which `open_send_back` reads, plus `digest`, `seconds`, and `rank`. Product-slow is unchanged. Decided by: decision:speed-verdicts-planned-as-one-pass ("ends with one verdict word … and a note in its own words").
- A group send-back settles when a write task, role `test-support` or `test`, whose files include the group's file closes `done` after the verdict. A test send-back settles through the accepted `tests` item, as today (`rewrite_accepted`). A send-back the planner acts on with "nothing" leaves the file at its digest, so `settled` reads it as back at its last passing version and `stamp` carries it open. Decided by: decision:failed-speed-rewrite-returns-to-its-last-passing-version. "A carried send-back stays open while its file stands as the reader read it" needs no change: `tests::open_send_back` already keys it by blob.
- Both new roles run on `ok-opus`. `PROMPT_TEMPLATES` gains `speed-plan` → `test-speed-plan` and `plan-review` → `test-plan-review`. The new pools are `speed_changes` `["open", "merged"]` and `review` `["open", "resolved"]`. The planner's calls go to the `calls` pool, which is already selected. Decided by: ok-cheatsheet "Subagent models" (planning and review jobs ride `opus`).
- The speed read after a failed whole-suite round leaves out each test that a `locks--` or `groups--` entry of the round names in its `tests` field. A setup group row is left out where any of its tests is named, since a breach also corrupts the group's span. `speed_candidates` drops those rows before it counts `testing.slowest`, so the pass still fills its count from the unbreached tests. `speed_refusal --round <n>` no longer refuses a round whose only failures are breaches. It refuses a round where any failure's `tail` opens `setup failed`, and still refuses a round that is no closed whole-suite round or lists no failure. A breach round whose every ranked test a breach names files no speed task and prints a line saying so. Decided by: the amended decision:speed-read-at-three-points ("leaves out each test a lock breach or a setup group breach of the round names, and a round whose setup failed gets no such read"), and plumbline-coding rule 7.6 (a filter runs before the limit).
- This item's wording of converge `SKILL.md` 3a.2 and the return's `suite` line, and of the review facts' `--stage speed --round` refusal, replaces work item 7's wording at those three sites, which named breach rounds as getting no read. Chain this stage after work item 7's. Decided by: the owner's change at approval, which amended decision:speed-read-at-three-points after work item 7's sites were planned.
- The sentence routing a setup group's send-back leaves `{{TEST-SPEED-JUDGING}}` in `skills/_sprint/shared.md` and moves into `test-speed.md` §Record, the speed reader's own text, where it names the speed planner. `converge/prompts/test-verify.md` also transcludes the block, so the verifier keeps its own route: a group send-back to a test support task, which `stage_test_support` serves. Decided by: decision:speed-verdicts-planned-as-one-pass, which routes the speed readers' verdicts alone.
- A group send-back recorded by a speed reader settles only on two things. One is the group task Pass C files for that verdict, matched by its key or by cites naming the verdict, closed `done` after the verdict. The other is a done `speed-plan` task that answers the verdict with a decision that writes nothing (next call). A refile of some other test task whose files happen to include the group's file does not settle it, though `refiled_tests` → `rewrite_files` → `planned_test_support` adds the group's files to every new or rewrite. A group verdict recorded before this release keeps the test support task match, as B11 preserves. Decided by: decision:speed-verdicts-planned-as-one-pass.
- A done `speed-plan` task answers a verdict where its `speed_changes` item for that verdict says "nothing", or says a `keep` that moves a test into a group with no change to its file. `unwritten_groups`, the `--from state` refusal in `speed_refusal`, `unsettled_send_backs`, and `group_settled` all count such a verdict answered. The planner records each such answer as a call of kind `mechanics`, for the owner's veto. So a resumed run never meets a refusal no stage clears. Decided by: decision:speed-verdicts-planned-as-one-pass ("decides what to act on: … or nothing").
- The write stage refiles a `speed-plan` or `plan-review` task that closed `partial` or `blocked` once, as it refiles a test task. A second such close stops the speed path for that pass, and `--stage write` names it in its output, which the session names in the return as unfinished. Sprint-document step 7 and converge 5a now say the write stage files and refiles these tasks itself, along with the tests the speed planner's changes name, so the session never refiles them by hand. Decided by: the existing refile rule for test tasks (sprint step 7), and plumbline-coding rule 4.7.
- The speed planner's calls take kind `mechanics`, which converge step 5's `calls` selection (`"kinds": ["unlisted", "untested", "departure", "scope", "mechanics"]`) already lists. So `tasks calls` and the completion report show them with no new kind. Decided by: converge `SKILL.md` step 5's `calls` selection.
- A merged rewrite of a test recorded before this sprint carries only the `STAMPED_TEXT` fields (`waits`, `kind`, `setup`), with no `reach` and no `entry`. The cause is the listed defect `tests-stamp-drops-reach-and-entry`, which certification fixes. The test task's brief shows those two fields as "not recorded", and the writer reads the test to learn them. `merged_speed_plan` runs the checks of `plan_failures` that apply to a rewrite before it writes, and refuses, naming the item, where one fails. Decided by: plumbline-coding rule 6 (reuse the plan's own checks), and the sprint's `## Defects` list.
- In Pass C, a single-test rewrite whose setup group did not change takes one test task of its own, keyed `speed:<scenario>`. The ordinary story-chunk path in `stage_write` files no second task for a scenario a merged speed rewrite names. Decided by: decision:speed-verdicts-planned-as-one-pass ("a rewrite of one test").
- `tests slowest --round <n> --json` stays one JSON document. The tests a breach left out go in a `left_out` field. The text form prints them on one line, and its "no unsettled test or setup group" message allows for tests a breach left out. Decided by: the verb's `--json` contract for its one reader, `stage_speed`.

**Changes**
- `plugins/ok/families/ok-planner/skills/converge/prompts/test-speed-plan.md`: new. It reads every note of the pass and the recorded setup groups, transcludes `{{TEST-SETUP-GROUP-RULE}}` (moved to `shared.md` with the review block), and decides per verdict: rewrite, form, move, split, or nothing. It records `speed_changes` items and calls.
- `plugins/ok/families/ok-planner/skills/converge/prompts/test-plan-review.md`: new. It carries the token.
- `plugins/ok/families/ok-planner/skills/_sprint/shared.md`: changed. It receives `{{TEST-PLAN-WIDE-REVIEW-PROMPT}}` and `{{TEST-SETUP-GROUP-RULE}}`. `{{TEST-SPEED-JUDGING}}` loses its sentence "A setup group's send-back goes to a test support task on the file that holds its setup and teardown". `converge/prompts/test-verify.md` keeps that route in its own text, unchanged.
- `plugins/ok/families/ok-planner/skills/plan-sprint/tests.md`: changed. The two blocks move out, the tokens stay, and the file's opening line names where they now live.
- `plugins/ok/families/ok-planner/skills/converge/prompts/test-speed.md` §Record: changed. Verdict plus note only. It gains the sentence that a setup group's send-back, like a test's, goes to the speed planner.
- `plugins/ok/families/ok-planner/skills/converge/prompts/test-write.md`: changed. A group task may write the group's setup file and move its tests into the group the plan names. Lines 16, 40, and 51-54 ("the speed reviewer sent back", "a speed reviewer's reason") are reworded for a brief that carries the speed planner's change, `speed=<verdict ids>`. Where the brief shows `reach` or `entry` as "not recorded", the writer reads the test to learn them.
- `plugins/ok/families/ok-planner/skills/converge/prompts/test-speed-plan.md` (as above): it records each "nothing" answer, and each `keep` that moves a test with no change to its file, as a call of kind `mechanics`.
- `plugins/ok/families/ok-planner/skills/converge/prompts/test-verify.md`: changed. It reads the whole group after a group task.
- `plugins/ok/families/ok-planner/scripts/tests::stage_write`, `::refiled_tests`, `::stage_verify`, `::test_verify_brief`, `::PROMPT_TEMPLATES`, `::LEAN_ROLES` (mapping), `::support_written`, `::group_settled`, `::unwritten_groups`, `::speed_refusal`, `::unsettled_send_backs`: changed, as above.
- `plugins/ok/families/ok-planner/scripts/tests::merged_speed_plan`: new. It runs the checks of `plan_failures` that apply to a rewrite, then writes `-plan.json` through `write_json`. A rewrite of a test recorded before this sprint carries `waits`, `kind`, and `setup`, and its brief marks `reach` and `entry` "not recorded".
- `plugins/ok/families/ok-planner/scripts/tests::stage_write` (Pass C and the story-chunk path): changed. A single-test speed rewrite whose group did not change takes one test task keyed `speed:<scenario>`. The chunk path skips each scenario a merged speed rewrite names. A `speed-plan` or `plan-review` task that closed `partial` or `blocked` is refiled once. A second such close is printed as unfinished.
- `plugins/ok/families/ok-planner/scripts/tests::group_settled`, `::support_written`, `::unwritten_groups`, `::unsettled_send_backs`, `::speed_refusal` (the `--from state` branch): changed. A speed reader's group verdict settles on the Pass C group task matched by key or cites, or on a done `speed-plan` answer that writes nothing. A verdict recorded before this release still settles on the test support task match.
- `plugins/ok/families/ok-planner/scripts/tests::speed_refusal`: changed. Under `--round <n>`, the all-`suite_fault` refusal becomes a refusal where any failure's `tail` opens `setup failed`, with the message "round <n> failed its setup, which no speed rewrite fixes, so the round files no speed task".
- `plugins/ok/families/ok-planner/scripts/tests::suite_fault`: changed. It becomes `setup_failed(failure)`, the tail test alone, now that breaches no longer stop a read. `speed_refusal` is its one caller.
- `plugins/ok/families/ok-planner/scripts/tests::breached_tests`: new. From `round_failures(root, sprint, entry)` it returns the set of scenario ids that the `tests` fields of the round's `LOCKS_PREFIX` and `GROUPS_PREFIX` entries name.
- `plugins/ok/families/ok-planner/scripts/tests::speed_candidates`: changed. Under a round source, it skips a test row whose scenario `breached_tests` names, and a setup group row any of whose `tests` it names, before counting `testing.slowest`. `stage_speed` and `cmd_slowest --round` both read it.
- `plugins/ok/families/ok-planner/scripts/tests::cmd_slowest`: changed. Under `--round`, `--json` stays one document, `{"picked": [...], "left_out": [<scenario ids>]}`. The text form prints one line naming the tests a breach left out, or `none`. The "no unsettled test or setup group" message adds "or every one a breach left out".
- `plugins/ok/families/ok-planner/scripts/tests::stage_speed`: changed. It reads `picked` from the same candidates, through `speed_candidates`, not through `cmd_slowest`'s JSON.
- `plugins/ok/families/ok-planner/scripts/tests` help text (`tasks --stage speed --round` near line 738, and `slowest --round`): changed. A round's read leaves out each test a lock breach or a setup group breach names, and the stage refuses a round whose setup failed.
- `plugins/ok/families/ok-planner/skills/converge/SKILL.md` 3a.2 (the speed read): changed. Its closing sentence becomes: the speed step leaves out each test a `locks--` or `groups--` entry names, and where a failure's `tail` opens `setup failed`, run no speed step for the round. The return's `suite` line names each round that filed no speed step because its setup failed, and the tests each speed step left out for a breach.
- `plugins/ok/families/ok-planner/docs/testing.md` (the speed-read list near line 495): changed. "A round whose only failures are lock breaches, setup group breaches, or a failed setup gets no such read" becomes "The read leaves out each test a lock breach or a setup group breach of the round names, and a round whose setup failed gets no such read".
- `plugins/ok/families/ok-planner/docs/plumbline-cheatsheet.md` (the "Every pass looks for speed" line): changed. "after a failed whole-suite round" gains ", leaving out each test a breach names".
- `.ok-planner/review/project.md` (the `tasks --stage speed` and `slowest` text): changed. Under `--round <n>`, the stage refuses a round that is no closed whole-suite round, lists no failure, or holds a test whose tail opens `setup failed`. The read leaves out each test a `locks--` or `groups--` entry's `tests` names.
- `plugins/ok/families/ok-planner/skills/plan-sprint/sprint-document.md` boilerplate: changed.
  - Step 3 registers `speed-plan` from `test-speed-plan` and `plan-review` from `test-plan-review`, and adds the two pools to `item_states`.
  - Step 6a's sentences, "A speed reviewer who sends a setup group back records a `test-support` item…", say instead that `--stage write` files the speed planner, its review, and the group tasks.
  - Step 7's "a test a verifier or a speed reviewer sent back" becomes "a test a verifier sent back or a speed planner's change names, and a speed-plan or plan-review task, each refiled once". A second short close is named in the return as unfinished.
  - Archive step 8 adds "`.ok-planner/refactor-ops-owed.json` where `review certified` removed it" (work item 3's record).
- `plugins/ok/families/ok-planner/admin/retired-boilerplate.json`: changed. It gets every line those edits retire. `checks/sprint-boilerplate` checks it.
- `plugins/ok/families/ok-planner/skills/converge/SKILL.md`: changed.
  - Step 4 registers the two prompts where testing is not `off`.
  - Step 5 `item_states` adds the pools.
  - 3a.2's group sentence, and the send-back bullet of Loop 2's step 2a (the final whole-suite round), name the planner.
  - Step 5a's "the tests a verifier or a speed reviewer sent back" names the speed planner's changes, and says the write stage refiles a `speed-plan` or `plan-review` task that closed `partial` or `blocked` once. A second such close is named in the return as unfinished.
- `plugins/ok/families/ok-planner/docs/testing.md` (around line 545 and "Who reads for the wastes") and `docs/plumbline-cheatsheet.md` (the speed line): changed.
- `.ok-planner/review/project.md` (`tasks --stage`, `settled`): changed.
- Corpus: apply decision:speed-verdicts-planned-as-one-pass and the amendments of decision:speed-read-at-three-points and decision:failed-speed-rewrite-returns-to-its-last-passing-version, then run catalog-toc.

**Behavior changes**
- **B6** `plugins/ok/families/ok-planner/skills/converge/prompts/test-speed.md` §Record. Before: a send-back writes a `tests` sent-back item, or a `test-support` item for a group. After: verdict and note only.
  Users: in the release: `tests::refiled_tests` (by=speed), `tests::support_written`, `tests::group_settled`, `tests::unwritten_groups`, `tests::speed_refusal`, `tests::unsettled_send_backs`, converge 3a.2, 5a, and Loop 2's step 2a, sprint-document 6a and 7, `converge/prompts/test-write.md`, `converge/prompts/test-verify.md` (which transcludes `{{TEST-SPEED-JUDGING}}` and keeps its own test support route), `docs/testing.md`, and the cheatsheet. Each changes in this item.
  Ruling: rewrite.
- **B7** `plugins/ok/families/ok-planner/scripts/tests::stage_write`. Before: one test task per story chunk for speed-sent-back tests, and one test support task per sent-back group. After: the speed planner, the plan-wide review, a plan merge, then one task per changed group, whole.
  Users: in the release: execution step 6a and converge 3a.2/5a. Their loop semantics are kept.
  Ruling: rewrite.
- **B8** `plugins/ok/families/ok-planner/scripts/tests::group_settled`, `::support_written`, `::unwritten_groups`, `::speed_refusal`, `::unsettled_send_backs`. Before: only a test support task on the group's file settles a group send-back. After: a speed reader's group send-back settles on the Pass C group task matched to its verdict by key or cites, or on a done `speed-plan` task that answers it with "nothing" or a no-change `keep`. A verifier's group send-back, and one recorded before this release, still settles on the test support task.
  Users: in the release: `tests::cmd_settled`, `review::cmd_certified` (item 3 of the contract), `tests::speed_refusal` (both sources), and `tests::stage_write`, which reads `unwritten_groups` on a resumed run.
  Ruling: rewrite.
- **B9** `plugins/ok/families/ok-planner/skills/plan-sprint/sprint-document.md::{{SPRINT-DOCUMENT-TEMPLATE}}` boilerplate steps 3, 6a, and archive step 8. Before: the earlier text. After: the new registrations, pools, and record path.
  Users: across Trued-up projects: every approved sprint not yet in execution.
  Ruling: migrate: append each retired line to `admin/retired-boilerplate.json`, so true-up's boilerplate transform brings each approved sprint not yet run to the carried text, line for line. A mid-run sprint is refused by true-up and finishes on its own layer (call), decided by decision:live-sprints-brought-current-on-true-up.
- **B10** `plugins/ok/families/ok-planner/skills/converge/SKILL.md` steps 3a.2, 4, 5, and 2a. Before: speed send-backs go straight to the write stage. After: the planner path.
  Users: across the public surface: owners running `/converge sprint`, who get it on `/ok`.
  Ruling: migrate: the verb takes the same invocations and ends at the same return block. Its speed work follows the amended decisions this sprint lands (call).
- **B11** Stored speed items in closed and certified runs and ledgers, read by `tests::cmd_stamp`, `tests::cmd_settled`, and the scenario list's `send_backs`. Before and after: read by `state`, `digest`, `reason`, `support`, `seconds`. Earlier `tests` items marked by=speed stay readable, and a group verdict recorded before this release still settles on a test support task on its file.
  Users: across stored state: earlier ledgers.
  Ruling: preserve (call). Every field a reader takes is kept.
- **B18** `plugins/ok/families/ok-planner/scripts/tests::speed_refusal`, `::speed_candidates` (`tests tasks --stage speed --round <n>` and `tests slowest --round <n>`). Before: a round whose only failures are lock breaches, setup group breaches, or a failed setup is refused and files no speed task, and a round with other failures ranks every test, breached ones included. After: such a round is read, leaving out each test a `locks--` or `groups--` entry names and each setup group holding one, and only a round with a failed setup is refused. `slowest --round --json` prints `{"picked", "left_out"}` in place of a bare list.
  Users: in the release: converge `SKILL.md` 3a.2 and its return's `suite` line, which run the stage after a failed round and name what it filed; `docs/testing.md` and `docs/plumbline-cheatsheet.md`, which state the rule; `.ok-planner/review/project.md`, which describes the refusal. Each changes in this item. A `/converge sprint` run reads the stage's output and refusal only through those prompts.
  Ruling: rewrite.

**Tested stories**
- None.

**Runtime parts**
- `test-plan`: changed. `scripts/tests::merged_speed_plan` writes `-plan.json`.
- `task-run`: changed. A sprint run and a certification ledger gain the `speed_changes` and `review` pools, written by `scripts/tasks` through `tests tasks --stage write`.

### A batch drain checks the issues it leaves out

**Calls**
- A batch drain dispatches `{{RELEVANCE-PASS-PROMPT}}` at Resolve, its scope being the whole draft and its issues the unruled open issues outside the batch. It dispatches it again at Approval, with the same scope as a feature-work sprint's second pass. It walks each bearing issue with the owner. A drain over the whole intake skips the pass. Decided by: the amended decision:relevance-scoped-queue-gate.

**Changes**
- `plugins/ok/families/ok-planner/skills/plan-sprint/SKILL.md`: changed in §2 Frame (the Intake-drain bullet), §6 Resolve (the walk scope bullets and "Work added after the walk"), and §13 Approval ("On a feature-work sprint…" also covers a batch drain).
- `plugins/ok/families/ok-planner/skills/plan-sprint/core.md::{{RELEVANCE-PASS-PROMPT}}`: changed. The lead line covers a batch drain, and the issues input says "outside the batch" there.
- `plugins/ok/families/ok-planner/skills/_shared/artifact-definitions.md` (the relevance gate bullet) and `scripts/ok-planner-CLAUDE.md` ("A sprint convened to work the intake…"): changed. Each adds the pass over the issues outside a named batch.
- Corpus: apply the amendment of decision:relevance-scoped-queue-gate, then run catalog-toc. Leave a tag at the Resolve bullet.

**Behavior changes**
- **B12** `plugins/ok/families/ok-planner/skills/plan-sprint/SKILL.md` §6/§13. Before: a batch drain walks only the batch. After: it also walks each bearing issue outside the batch.
  Users: across the public surface: owners running `/plan-sprint`.
  Ruling: migrate: every invocation runs as before and ends at an approved sprint. A batch drain adds the walk the amended decision states, which the owner approved in this sprint (call).

**Tested stories**
- None.

**Runtime parts**
- None.

### The corpus records the code as built

**Calls**
- All four rules are built in the tree. Decided by: the code as it stands:
  - The setup group breach: `scripts/tests::group_failures`, `suite_fault`, `entry_failures`, and `suite_reports`.
  - The fifth suite run check: `shared.md` `{{TEST-SUITE-RUN-CHECKS}}` check 5.
  - The ledger refusal: `true-up` `MID_RUN_MODES` → `mid_run_sprints` → `review.closed_records`, which refuses a malformed line in every write mode. Work item 2 adds `owe` to those modes.
  - The end of a carried speed send-back: `scripts/tests::open_send_back`, keyed by blob.

  The remaining work is the deltas and the sites below that still state the earlier rule.
- The core's ledger refusal opens with a fixed lead, `true-up: the closed-record ledger is unreadable:`, distinct from the mid-run refusal's lead. Both exit 4, so `plugins/ok/skills/ok/SKILL.md` step 4.1 matches the lead to pick the outcome. Decided by: accept-list A9 (the report must not say mid-run over a ledger fault).

**Changes**
- `plugins/ok/families/ok-planner/skills/converge/SKILL.md`: changed.
  - 3a.2: "every failure … is a `locks--` entry … or a test whose `tail` opens `setup failed`" adds the `groups--` entry, a setup group breach.
  - 6a: for a `groups--<id>` defect, run each test its failure's `tests` field names. Today `--only groups--<id>` can never pass, and a suite defect has no cap, so it loops.
  - Step 5: "A T4 defect, a lock breach" becomes "a lock or setup group breach".
  - The return's `suite` line: "only failures were lock breaches or a failed setup" adds setup group breaches.
- `plugins/ok/families/ok-planner/skills/converge/prompts/merge.md` (the line 74 entry and test lists): changed. It adds "T4 a lock or setup group breach" and `groups--<id>`.
- `plugins/ok/families/ok-planner/skills/converge/prompts/test-preflight.md` (the no-test skip line): changed to "stack check, readiness halves, and setup group check skipped: the scenario list records no test".
- `plugins/ok/families/ok-planner/admin/true-up` (the `MID_RUN_MODES` guard's `ReviewError` branch): changed. Its line opens `true-up: the closed-record ledger is unreadable:`, then the review tool's refusal, then `; nothing written`.
- `plugins/ok/skills/ok/SKILL.md`, step 4.1 and §7: changed. On exit 4 from a ledger refusal, matched by the core's fixed lead, the outcome reads `refused; closed-record ledger unreadable: <the line>; stays on v<stamped>`, not `mid-run`. The modes paragraph names the ledger refusal.
- `plugins/ok/families/ok-planner/admin/ADMINISTRATION.md`: changed. It gets the same in §A run that is mid-run, on lines 12 and 105.
- `.ok-planner/review/project.md` (the tests bullet): changed.
  - `failures` lists `groups--<group>`.
  - `reports` gives T4 for each `groups--` entry.
  - The `--stage speed --round` refusal adds setup group breaches.
  - The true-up bullet names `owe` among the modes the ledger refusal covers.
- `plugins/ok/families/ok-planner/scripts/tests::group_failures`: changed. It adds `# @decision: rounds-checked-against-the-locks`.
- Corpus: apply the amendments of decision:rounds-checked-against-the-locks, decision:round-failure-cleared-by-a-later-round, decision:suite-contracts-checked-before-a-round, decision:live-sprints-brought-current-on-true-up, and story:plan-a-sprint, verbatim, then run catalog-toc.

**Behavior changes**
- **B13** `plugins/ok/families/ok-planner/skills/converge/SKILL.md` 6a, 3a.2, step 5, and the return. Before: a `groups--` T4 defect is confirmed with `--only` on its id, which never passes, so it loops back to `rewrite` with no cap. After: its group's tests are rerun.
  Users: in the release: certification's own loop. This removes an A5 harm, which keeps the contract.
  Ruling: rewrite.
- **B14** `plugins/ok/skills/ok/SKILL.md` step 4.1 and §7. Before: a ledger refusal reports `refused; mid-run: <sprints>`, which is false. After: it reports the unreadable ledger.
  Users: across the public surface: owners reading `/ok`'s report.
  Ruling: preserve (call). The fix removes only an A9 harm, on which no caller may rely.
- **B15** `.ok-planner/review/project.md` tests and true-up bullets. Before: the earlier rules. After: the setup group breach, T4 for `groups--`, and `owe`.
  Users: in the release: the review loop's prompts, which paste the file.
  Ruling: rewrite.
- **B16** `plugins/ok/families/ok-planner/skills/converge/prompts/merge.md` §The suite's reports. Before: T4 is only a lock breach. After: a lock or setup group breach, with `groups--<id>`.
  Users: in the release: the merge agents.
  Ruling: rewrite.
- **B17** `plugins/ok/families/ok-planner/skills/converge/prompts/test-preflight.md` result line. Before: it names two skips. After: three.
  Users: in the release: the completion report.
  Ruling: rewrite.

**Tested stories**
- None.

**Runtime parts**
- None.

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
