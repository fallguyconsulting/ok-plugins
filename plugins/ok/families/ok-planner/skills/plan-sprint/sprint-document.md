# The sprint document

The planning session's terminal artifact, defined once. `/plan-sprint` writes every sprint from this template and never restates it.

`{{SPRINT-DOCUMENT-TEMPLATE}}` is the whole document. Its **How to execute this sprint** and **Completion contract** sections are fixed boilerplate: copy them verbatim into every sprint. The how frames the executor's approach; the contract is the stop condition; sprint certification (`/converge sprint`) discharges the contract. Every executor — `/goal`, an orchestrator, an inline session — works from the same brief.

The template carries no approval mark, so a draft never has one. The planning session writes the mark once the owner approves the sprint: YAML frontmatter above the title, a `---` line, `approved: <date>`, and a `---` line. Every executor refuses an unmarked sprint that has no base file beside it.

---

### {{SPRINT-DOCUMENT-TEMPLATE}}

```markdown
# Sprint: <title>

## Intent

<What this sprint is for, in a few sentences. A sprint with no single
theme says so. List the ids of the issues promoted into this sprint,
if any. The defect issues the sprint takes go under `## Defects`, not
here.>

<The section ends on the line below. `/plan-sprint`'s Reconcile
writes it with the commit and the tree it read, and the Approval
comparison rewrites it with the commit and the tree it compared.>

Reconciled against commit `<sha>`, tree `<tree>`.

## Corpus deltas

<Authored per {{CORPUS-DELTA-FORM}} in `artifact-definitions.md`.
Each delta sits under a heading naming the operation and target:>

### New story: <slug>
### Amend concept: <slug>
### Retire decision: <slug>
### New docspec: <slug>
### Amend surface intent

<Every delta is a complete final-form body. New artifacts and
amendments carry the whole file content; a retirement carries only
its heading. Large bodies go in the sidecar folder beside this file
(`<sprint-name>-deltas/<kind>s/<slug>.md`, a docspec at
`<sprint-name>-deltas/docspecs/<slug>.md`, the surface intent at
`<sprint-name>-deltas/surface/surface.md`), and the line under the
heading reads `body: in the sidecar`. No delta carries a diff, a base
pin, or a derivation.>

## Work items

<The implementation units that realize the deltas: a flat, unordered
list. Each names the stories and decisions it makes true, as
`story:<slug>` and `decision:<slug>`, and describes the outcome, not
the method. Each changes the product:
its code, configuration, documents, or design corpus. An item that
consists of using what the sprint builds is reshaped into the
feature, script, or seed asset that lets a user reach the outcome.
No item needs a person during execution or certification; a story
whose benefit passes through a party outside the product gets a work
item that builds its local stand-in. State real dependencies between
items. Sequencing is the executor's job.>

<A carried work item is freeform work Reconcile carried, one per entry
under `## Freeform work`. Its first line reads `Built: freeform entry
<entry id>, by <the commits or files that built it>`, and it names the
stories it realizes and states the request as its outcome. Code
planning decides whether execution changes its code.>

## Defects

<One line per defect issue the owner took at Frame, in this form:>

- `<issue id>`: `<site as path:function>` — <harm>

<Omit the section when the sprint takes no defect issue. A taken
defect gets no work item, no code planning, and no test scope. Sprint
certification takes up each listed issue as a report, fixes it with
the sprint's other defects, and its owner list closes each fixed
one.>

## Freeform work

<One line per entry of the freeform record, `.ok-planner/freeform.jsonl`,
that Reconcile carried, in this form, the id and the at stamp as
`.ok-planner/bin/review freeform list --json` prints them:>

- `<entry id>` `<at>`: <request>

<Omit the section when the sprint carries no freeform work. Each file
an entry wrote is a delta of this sprint, and each entry has one
carried work item. On `SPRINT COMPLETE`, `.ok-planner/bin/review
certified` removes each listed entry from the record, where the record
still holds it at that at stamp.>

## Tests

<Written by the planning session's test scope step. One line names
the testing state `tests enabled` printed: `on`, `frozen`, or `off`.
Under `off` the section holds that line alone, and the sprint plans no
tests. Under `on` or `frozen` the section then records the test scope
the owner approves, inside which execution plans each test:>

- **Groups taken:** each offer group the owner took at Frame, by its
  key from `tests offers`, and each story the owner named to widen.
- **Stories:** each story that gets new, revised, or retired tests,
  with the reasons `tests groups` gives it, each tested story whose
  behavior the work items change among them, as code planning listed
  it and the notes review checked it.
- **Runtime:** the runtime parts the sprint plans, from the runtime
  planner's brief line `tests groups` prints, or none.
- **Unguarded programs:** each program a ruled issue leaves
  unguarded, with the owner's reason, or none.
- **Groups file:** the path of `<sprint-name>-groups.json` beside this
  file, the scope execution plans inside.

<Where `tests groups` printed `nothing to plan`, the section holds the
state line, `Groups taken: none`, and `Plan: none: nothing to plan;
kept: <n> test files, left as they stand`, with the count the verb's
`kept` line prints.>

<A sprint `/refactor-ops` writes carries two more lines under the state
line, under every testing state: `Scope: refactor-ops`, which marks
the sprint as a refactor-ops run, and `Owed: <area> <at>, ...`, each
area true-up's record named a run owed for and its `at` stamp, or
`Owed: none` on a `full` run with no record standing.>

## Paths outside the project root

<Only where a work item changes files outside the project root: one
line per folder, a bullet holding the path relative to the project
root in backticks, such as:>

- `../runtime`

<Omit the section when every work item stays inside the project root.
Sprint certification reviews, checks, and fixes the files under each
listed path beside the files under the project root.>

## Implementation notes

<Written by the planning session's code planning, in the form
{{IMPLEMENTATION-NOTES-FORM}} in `.claude/skills/plan-sprint/core.md`:
the commit the notes were planned against, then per work item the
code changes, the improvements the sprint takes, and every behavior
change with its users and ruling.>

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
   administration (`/ok`) materializes it, or, where the base file
   named below stands, that the run is mid-run, so `/ok` refuses,
   and the owner restores it from git at HEAD, then stop without running
   `review certified`. That `ls` output meets the goal's condition,
   and the stop is no success. Then run
   `.ok-planner/bin/review approved --sprint <this sprint's path>`.
   Where it refuses, stop: this file may be a draft the owner never
   approved, or the review estate lacks the
   `.ok-planner/review/config.json` the command reads. Then check the
   profiles under `.claude/agents/`: a missing one is `/ok`'s to
   materialize too, so stop and say so, or, where the base file
   stands, say to restore the profile from git at HEAD. Then,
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
   writes the profile again, or, where the base file stands, that the
   owner restores each file it names from git at HEAD. A run that
   opens no test stages runs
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
   the base commit, so from here on the tree holds nothing but this
   sprint's work and the work committed since the last sprint closed. The planning session leaves its own files
   uncommitted: this file, its delta sidecar,
   `.ok-planner/release-boundaries.md`, the intake's two files
   (`.ok-planner/issues.jsonl` and
   `.ok-planner/closed-issues.jsonl`), the closed-record ledger
   `.ok-planner/closed-records.jsonl`, and the sketches and the
   discovery it archived. Where `git status --porcelain` lists a path
   outside `.ok-planner/`, stop, naming those paths, because
   certification would count them as this sprint's work. Where
   `.ok-planner/bin/review scope --sprint <this sprint's path>` prints
   `refactor-ops`, write the output of `git rev-parse HEAD` to the
   base file: a refactor-ops run returns each file it changed outside
   its bounds to the base, so its base never reaches back. Otherwise
   run `.ok-planner/bin/review closed --kind sprint --json`, and write
   the `commit` of the last entry it prints, the closing commit of the
   newest closed sprint, to the base file. A refactor-ops run's close
   is an entry of the kind `refactor-ops`, so the base passes over it. Where it prints no entry,
   write the output of `git rev-parse HEAD`. The base reaches back to
   the last sprint's close, so certification reviews every change
   since then beside this sprint's build: the freeform work this
   sprint carries, and any other work done out of band. `review
   changed` leaves out each file only a refactor-ops run's closing
   commit changed: that run's certification certified it.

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
   `test-verify`, `speed` from `test-speed`, `speed-plan` from
   `test-speed-plan`, and `plan-review` from `test-plan-review`,
   write the prompt with
   `.ok-planner/bin/review prompt --name <template> --sprint <this
   sprint's path> --out .ok-planner/sprints/<sprint-name>-<role>.md`,
   then `tasks prompt register <role> <that path>`. Declare the test
   pools: `tasks config set item_states '{"tests": ["open",
   "accepted", "sent-back"], "test-support": ["open", "made"], "ports":
   ["open"], "promises": ["open", "held", "rejected"], "speed":
   ["accepted", "sent-back", "product-slow"], "speed_changes":
   ["open", "merged"], "review": ["open", "resolved"]}'`, and the
   fields their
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
   delta no work item implements in a stage of its own. A delta whose
   body already matches its file, as a carried freeform edit's does
   where sign-off changed nothing, needs no stage. A carried work item
   whose notes say `None. The freeform code holds.` needs no stage
   either: its code is built, and certification reads it from the
   base.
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
   and with `--refactor
   .ok-planner/sprints/<sprint-name>-refactor.jsonl` where the run
   `/refactor-ops` wrote this sprint in stands beside this file, on a
   resumed run too.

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
   The ranking ranks setup groups beside tests, and `testing.slowest`
   counts both: the stage also files one speed task for each setup
   group among the slowest that has no speed acceptance at the current
   blob of the file that holds its setup and teardown. A speed
   reviewer who sends a test or a setup group back records a verdict
   and a note, and `--stage write` serves every send-back of the pass:
   it files one speed planner, which reads the notes together and
   writes each change into the plan, then its plan-wide review, then
   one test task per setup group the changes form or change, taking
   the group whole, and one per rewrite of a test whose group did not
   change. Run the two stages and drain the same way.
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
   the same way, save those the write stage files again itself, which
   you never refile by hand: a test a verifier sent back or a speed
   planner's change names, a test task that closed `blocked` having
   filed a `test-support` item, and a speed-plan or plan-review task,
   each refiled once. Where a speed-plan or plan-review task closes
   short a second time, `--stage write` names it under `unfinished`
   in its output and the speed path stops for that pass: name it in
   the completion report as unfinished. The write stage's refusals are genuine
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
   So is `--stage speed` refusing because a setup group's last two
   speed tasks did the same.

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
    .ok-planner/sprints/<sprint-name>-test-planning.jsonl` and
    `--refactor .ok-planner/sprints/<sprint-name>-refactor.jsonl`
    where each run stands beside this file, as step 5 says.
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
5. Run `.ok-planner/bin/review close --kind <kind> --name <this
   file's name> --commit <the closing commit's sha>` and show its
   output whole, `<kind>` being `refactor-ops` where
   `.ok-planner/bin/review scope --sprint <this sprint's path>` prints
   `refactor-ops`, and `sprint` otherwise. It records the sprint's
   close in the closed-record ledger,
   `.ok-planner/closed-records.jsonl`. The next sprint's baseline and
   base pass over a `refactor-ops` entry, and read its closing commit
   as process work this run certified.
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
   `.ok-planner/test-state.json` where step 4 ran, and
   `.ok-planner/refactor-ops-owed.json` where `review certified`
   removed it, and `.ok-planner/freeform.jsonl` where `review
   certified` changed or removed it. `git status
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
Where `.ok-planner/bin/review closed --kind sprint` or `--kind
refactor-ops` lists this file's name, steps 1 to 5 are done, so go on to step 6: `tests stamp` and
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
```
