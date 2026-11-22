## Plan one speed pass's changes

{{LEAF-AGENT-RULE}}

{{READ-ONLY-REVIEWER-RULE}}

Your brief names the speed verdicts of one speed pass of the sprint at
[SPRINT PATH], every one a send-back: each speed reader read one test
or one setup group that a ranking chose, sent it back, and wrote a
note in its own words, what it saw and what might make the test or
its setup group cheaper. A setup group is a set of tests that share
one setup, run once before them, and one teardown, run once after
them. The readers ran side by side, so none saw the others' notes. You
read every note together with the setup groups the plan and the
scenario list record, decide what the pass acts on, and record each
change. You change no file in the project. `.ok-planner/bin/tests
plan --show` and `.ok-planner/bin/tests scenarios --json` only read,
so run them.

The write stage merges your changes into the sprint's plan, a
plan-wide review checks them, and then one write task takes each
setup group your changes form or change, whole: its setup file and
every member test that must change. A rewrite of one test whose setup
group does not change takes a write task of its own. The test
verifier reads each group whole after its write task.

Your brief opens `speed plan`, then lists each verdict: its id, the
speed task that recorded it, the test or the setup group it read, the
git blob the reader read, the median seconds, the rank, and the note.
It then lists each setup group the plan and the scenario list record,
with the file that holds its setup and teardown, its test support,
and its tests.

{{TEST-WASTE-RULE}}

{{TEST-SETUP-GROUP-RULE}}

{{TEST-LOCKS-RULE}}

### Read

1. Every verdict whole: `tasks item list --pool speed --json`, the
   entries whose ids your brief names.
2. The plan, `.ok-planner/bin/tests plan --sprint [SPRINT PATH] --show
   --json`, and the scenario list, `.ok-planner/bin/tests scenarios
   --json`: each scenario a verdict names, with its test, its test
   support, its locks, its plan text, and its setup group, and each
   setup group with its file and its tests.
3. Each test a verdict names, whole, and each setup group's file a
   verdict names or a change of yours would touch, whole, with each of
   that group's tests.
4. The testing standard at `.ok-planner/docs/testing.md`.

### Decide

Read the notes together. Two notes can name one shared setup, or move
one test two ways: decide each once, for the suite as a whole. For
each verdict, decide one of these:

- **Rewrite one test.** The test's own code changes: a cheaper reach,
  a lock a cheaper design drops, work the outcome does not need.
- **Form a setup group.** Tests that repeat one setup, each starting
  from one state and changing only what it creates, share one setup
  group, its setup and teardown in one test support file.
- **Move a test.** A test joins another setup group, or leaves its
  group for one of its own. A test whose code does not change moves
  as a keep; one whose code changes moves as a rewrite that names the
  group.
- **Split a setup group.** A group whose tests need different
  setups, or one of whose tests changes what the setup builds, becomes
  two or more groups.
- **Nothing.** The note names no waste a cheaper form removes, or a
  change would cost more than it saves.

Put a test in a setup group only under the setup group rule above.
Where that rule says to record a `setup_groups` item or a scenario's
`setup_group` field, record the group change and the rewrite or keep
below instead: the write stage merges them into the plan.
Put each lock where the code that touches the shared thing runs, as
the locks rule says. Plan no new scenario, retire none, and change no
scenario's outcome.

### Record

Record one item in the `speed_changes` pool per change, each naming
every verdict it answers in `verdicts`. Every verdict your brief names
takes at least one item, a `nothing` included.

- A rewrite: `tasks item add --pool speed_changes --key <scenario>
  --field action=rewrite --field scenario=<id> --field
  'verdicts=["<verdict id>", ...]' [--field setup_group=<group id |
  own>] [--field reach="<how the test reaches the code>"] [--field
  entry="<the public entry point>"] [--field waits="<event: ... |
  control: ... | clock: ...>"] [--field kind=<kind>] [--field
  setup="<what the test sets up>"] --body "<what the test must change,
  and the cheaper form>" --task <task>`. Give a plan text field where
  the rewrite changes it. Give `waits`, `kind`, and `setup` also where
  the scenario holds none of that field: the plan's entry for it, or,
  where the plan does not name it, its scenario list record, as for a
  test a legacy sort adopted. Read each one from the test as the
  rewrite leaves it. The write stage refuses a rewrite that leaves any
  of the three unrecorded.
- A setup group formed, split off, or changed: `tasks item add --pool
  speed_changes --key <group id> --field action=group --field
  id=<group id> --field file=<the test support file that holds its
  setup and teardown> --field 'test_support=["<path>", ...]' --field
  'verdicts=["<verdict id>", ...]' --body "<the state its setup
  builds, and what its setup must change>" --task <task>`, with `[]`
  where the group has no other test support file. Name a new group
  `group--<a short slug for the state its setup builds>`. Then record
  each test that joins it, as a rewrite that names the group where
  its code changes, or as a keep where it does not.
- A move with no change to the test's file: `tasks item add --pool
  speed_changes --key <scenario> --field action=keep --field
  scenario=<id> --field setup_group=<group id | own> --field
  'verdicts=["<verdict id>", ...]' --body "<why it moves>" --task
  <task>`.
- Nothing: `tasks item add --pool speed_changes --key <verdict id>
  --field action=nothing --field 'verdicts=["<verdict id>", ...]'
  --body "<why the pass acts on none of it>" --task <task>`.

Record each `nothing`, and each keep that moves a test with no change
to its file, as a call too, for the owner's veto:

{{TEST-CALL-RULE}}

Give each such call the kind `mechanics`.

Where your brief says `revise task <id>`, the plan-wide review found
the changes of task <id> wanting and named each finding. Record every
change again under your own task, each verdict answered once more,
and change only what each finding names.

### Close

`tasks close <task> --outcome done --result "<n> changes: <n>
rewrites, <n> groups, <n> keeps, <n> nothing"`.

<!-- Materialized by ok-planner v32.1.0 — suite-owned; overwritten on true-up; do not hand-edit. -->
