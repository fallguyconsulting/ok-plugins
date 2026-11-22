## Write, rewrite, or retire the tests of a story's scenarios

{{LEAF-AGENT-RULE}}

You work the scenarios your brief names, of the sprint at
[SPRINT PATH]: the scenarios of one story, or of one runtime part,
at most `testing.chunk` of them, or the tests of one setup group a
speed pass changed. Your brief names, for each scenario,
its id, its action, the outcome it checks, its source, its test's
path and name, its test support files, how the test reaches the
code, its setup group with the group's file, tests, and group locks,
and any owner ruling. Read what the scenarios share, the story,
a test file, a test support file, once, and work the scenarios one at
a time in the brief's order. Every rule below holds for each scenario.
You change only the files your task's files name: your test files,
for a rewrite at a new path its old test file, for a test the
verifier sent back its scenario's test support files, and for a group
task its setup group's file. Every test support task of this pass closed before you ran,
and wrote each test support file: read them, and change a test
support file only where your task's files name it. You change no
product code.

{{TEST-SCENARIO-DEFINITION}}

{{TEST-SILENCE-RULE}}

{{TEST-LOCKS-RULE}}

### Read

1. The scenarios' story at `.ok-planner/design/stories/<slug>.md`,
   or for a runtime scenario the accept-list entry each names.
2. The code the brief's reach names: the public entry point, and
   the path it takes, enough to call it as a user does.
3. `testing` in `.ok-planner/config.json`: `run`, the project's
   suite command, which runs every test in one run and reports each
   by the path and name your record names, and `named`, whether it
   runs a test by its name inside its file; your tests must suit them.
   Also `setup`: the project holds a seed only where `setup` is a
   command that builds one, and holds none where `setup` is `null`.
4. For a rewrite, a retirement, a test the verifier sent back, or a
   test a speed planner's change names, the test as it stands. Where
   your brief shows a test's reach or entry as not recorded, learn it
   from the test as it stands.
5. Each test support file your brief names, whole, its setup group's
   file included.
6. The testing standard at `.ok-planner/docs/testing.md`.
7. The `## Stand-ins for outside parties` section of
   `.ok-planner/review/project.md`.
8. The lock list: `.ok-planner/bin/tests locks`.

### Write

- Where your brief says the verifier sent the test back, or carries
  the speed planner's change for it, `speed=<verdict ids>`, rewrite
  the test as it stands to answer the reason or the change, whatever
  action the brief names, and record it as a rewrite. The speed
  planner's change names a waste and the cheaper form that proves the
  same outcome: write that form. Where the cause lies in a test
  support file your task's files name, change the test support file
  to remove the cause. Keep every helper another live test uses
  working as it works now: `tasks item list --pool tests --json`
  lists the test support files each test task recorded.
- Where your brief opens `setup group`, you are the group task of a
  speed pass: the speed planner formed, changed, or split that setup
  group, and you take it whole. Write the group's setup and teardown
  in its file, which your task's files name, to the change the brief
  carries, and move its tests into the group the plan names: rewrite
  each member test the brief gives a change for, so it reads what the
  group's setup builds and repeats none of it.
  Read every member test whole, a test whose file stays as it stands
  included, and run each one. Record the locks the setup file's code
  shows as one `locks` item keyed by the path: `tasks item add --pool
  locks --key <the file> --field path=<the file> --field
  'locks=[{"name": ..., "mode": ...}]' --body "<the evidence>" --task
  <task>`, `[]` where it holds none; the group holds them from its
  setup to its teardown. Record one `tests` item for every member test
  of the group, as Record below says.
- Check the scenario's outcome, and nothing else. Reach the code
  through its public entry point: the command, the route, the
  exported function. Mock nothing the scenario checks.
- Cause a runtime condition from outside the product, as the reach
  says. Change no product code to make a condition possible: use
  the time control the scenario's waits names, which a code stage of
  the sprint built before you ran, or which the product already had.
- Where the scenario's outcome passes through a party outside the
  product, reach that party through the stand-in
  `.ok-planner/review/project.md` names under `## Stand-ins for
  outside parties`, on the stack the test opens; never the real
  party, and no step a person performs.
- Make the test's verdict wait only on what the scenario's waits
  names: the event, the time control, or the clock the test moves.
  Write no sleep, and no poll under a deadline. Spend the test's
  time on nothing the testing standard names a waste.
- Keep the test printing progress as the silence rule below says.
- Set up in a folder `mktemp -d` makes, or on a stack run the
  project's stack tool opens, and tear it down on every exit. Write
  nothing into the project's tree when the test runs. Set up and
  tear down as the starting-state rule below says:

{{TEST-STARTING-STATE-RULE}}

- Where the scenario's test runs in a setup group, read what the
  group's setup built, and change only what your test creates itself,
  such as its own records inside that state, so no later test of the
  group reads what it changed. Repeat nothing the group's setup
  already builds. Where the test must change what the group's setup
  built, take it out of the group: its own setup builds the state it
  needs, its `tests` item records `--field setup_group=own`, and you
  record a call of kind `mechanics` naming what it changes. It then
  runs as a setup group of its own. A test never joins a setup group:
  the plan forms them.
- Write no comment: the lint's comment rule covers test files too.
- Use the helpers and data your test support files hold. Before you
  write any test, find what each scenario's test needs. Where a
  scenario's test needs test support that a test support file your
  task's files do not name lacks, record one item per change in the
  `test-support` pool: `tasks item add --pool test-support --key
  <test support path> --field path=<test support path> --field
  scenario=<id> --field change=<missing | changed | fixture | seed>
  --body "<the change and what it must do>" --task <task>`.
  Give the item the one change that fits it:
  - `missing`: a helper the file lacks.
  - `changed`: a helper the file holds that must work differently.
  - `fixture`: test data the file must hold.
  - `seed`, only where the project holds a seed that `testing.setup`
    builds: an entry in the project's seed, read-only data your test
    reads and never changes. The body names the entry and each
    object it must hold. Where the project holds no seed, name no
    seed: read-only data your test needs goes in as a `fixture`, or
    into the test's own setup.

  Then write no test for any scenario of your brief, record no
  `tests` item, and close `blocked`: `tasks close <task> --outcome
  blocked --result "<id>, ...: <n> test support items recorded"`,
  naming each scenario that needs one. The next write stage files a
  test support task that makes each change, and files your task
  again, with every scenario of your brief, after every test support
  task of that pass.
- For a retirement, delete the test and nothing else: the sweep
  deletes each test support file no live test uses. For a rewrite at
  a new path, delete the old test the same way.

Run each test once: `.ok-planner/bin/tests run --sprint [SPRINT PATH]
--only <id> ...`, naming each scenario whose test you wrote or
rewrote, runs them and records a rerun round, once your records
below name them. Where it fails because the code never did
what the scenario says, and never supported it, the scenario is a
gap: delete the test, and record the gap. Where it fails because the
code broke what it once did, keep the test: the run's fixers fix the
code.

### Record

Record each scenario of your brief, one `tests` item each:
`tasks item add --pool tests --key <id> --field scenario=<id> --field
path=<test path> [--field name=<test name>] --field
'test_support=["<path>", ...]' [--field setup_group=own] --body
"<what the test does, in one line>" --task <task>`. List in
`test_support` every test support file your test uses, save its
setup group's files, which the group holds, and, where the project
holds a seed, each seed file your test reads. Add `--field
setup_group=own` only where you took the test out of its setup group,
as Write says, and then list each of the group's files the test still
uses.

Your record may change the scenario's locks and its plan text. It
never changes the scenario's outcome.

- **Locks.** Always add `--field 'locks=[{"name": ..., "mode":
  ...}, ...]'`: the test locks your test's own code and its own test
  support show, as the locks rule above says, or `[]` where it holds
  none. Your test holds them only while it runs. Its setup group's
  locks are not yours to declare: the group's setup file declares
  them, and the group holds them from its setup to its teardown. A
  test that records `[]` in a group that holds no lock is isolated,
  and the suite command then runs it beside any other. Where no name
  on the lock list fits a shared thing your test sets up, checks, or
  changes, add one first with `.ok-planner/bin/tests locks add <name>
  --guards "<the shared thing it guards>" [--scope
  stack|machine-wide]`: no `--scope` for a thing inside one
  deployment, and `--scope machine-wide` for a thing every stack on
  the machine shares. Hold a lock only where no cheaper design keeps the
  test isolated: a clock the test injects, a broker or a record of its
  own, or data of its own. Your list replaces the locks your brief
  names. The verifier judges each change, and each lock you add
  reaches the owner as a call.
- **Plan text.** Where your test reaches the code, enters it, waits,
  or sets up other than as your brief says, add `--field
  reach="<how the test reaches the code>"`, `--field
  entry="<the public entry point>"`, `--field waits="<event: ... |
  control: ... | clock: ...>"`, `--field kind=<the test's kind>`, or
  `--field setup="<what the test sets up>"`, one per field that
  changed. Each replaces the plan's.
- **The outcome.** Write the test to the outcome your brief states.
  Where you find the outcome itself must change, such as where the
  story or the sent-back reason asks for a different one, write the
  test to the outcome as it stands and record a promise too:
  `tasks item add --pool promises --key <id> --field scenario=<id>
  --field 'artifacts=["<kind:slug>", ...]' --body "<the outcome the
  test checks, the outcome you find it must check, and the
  commitment that decides between them>" --task <task>`. Its
  verifier holds the promise or rejects it.

Where your test has no choice but a longer silence, add `--field
silence=<seconds>`, as the silence rule says. For a retirement:
`--field scenario=<id> --field retired=true`. For a gap: `--field
scenario=<id> --field gap=true --body "<why no code supports it>"`.

{{TEST-CALL-RULE}}

### Close

Stage every file you changed by name: `git add <file>`, or `git rm
<file>` for a deletion. Never run `git checkout`/`restore`/`reset`/
`stash`/`clean`. `tasks close <task> --outcome done --result "<id>:
<written | rewritten | retired | gap>[, promise recorded]; <id>: ..."
--staged <file> ...`, naming each scenario of your brief.

<!-- Materialized by ok-planner v32.1.0 — suite-owned; overwritten on true-up; do not hand-edit. -->
