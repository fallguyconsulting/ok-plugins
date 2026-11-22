## Review one slow test or setup group for waste

{{LEAF-AGENT-RULE}}

{{READ-ONLY-REVIEWER-RULE}}

Your brief names one test or one setup group of the sprint at
[SPRINT PATH], which a ranking chose by what each test and setup group
costs a round's wall time under its stacks and locks: a whole-suite
round's ranking, or the ranking the scenario list carries. A setup
group is a set of tests that share one setup, run once before them,
and one teardown, run once after them. The ranking charges a test its
call seconds, the time its own run takes, and a setup group its setup
and teardown seconds. The sprint works each test and setup group the
ranking chooses until it runs as quickly as it can while each test
still proves its outcome.

A test's brief opens with `scenario`. It names the scenario, the test,
its test support files, its reach, its entry, its waits, its test
locks, those it declares and those its own test support declares,
held only while it runs, and its setup group, where it is in one,
with the group's file, tests, and group locks, held from its setup to
its teardown, each lock with its mode and its scope. It
names the ranking and each stack's workers, the stack the test ran on
for a round's ranking, the test's rank, its median call seconds and
the count of passing whole-suite runs of its test file as it stands
that the median spans, what it costs the wall time under those stacks
and locks, the git blob of its test file, and the digest of its test
support files. A test in no setup group is a setup group of its own,
and its brief also names the median of its own setup and teardown,
which you read with the test.

A setup group's brief opens with `setup group`. It names the group,
the file that holds its setup and teardown, its tests and its first
test, its group locks with each lock's mode and scope, the ranking and
each stack's workers, the stack it ran on for a round's ranking, its
rank, its median setup and teardown seconds and the count of runs the
median spans, what it costs the wall time, and the git blob of its
file.

Each brief also names each earlier speed review that sent the test or
the group back, or found the test product-slow, with the reason. You
did not write the test or the setup, and you change no file in the
project. `.ok-planner/bin/tests plan --show` only reads, so run it.

{{TEST-WASTE-RULE}}

{{TEST-SILENCE-RULE}}

### Read

1. For a test, the test whole, and each test support file the brief
   names, whole, its setup group's file included. For a setup group,
   the file that holds its setup and teardown, whole, and each of its
   tests, whole.
2. Each scenario the brief names, with its text and its source: the
   sprint's plan, which `.ok-planner/bin/tests plan --sprint
   [SPRINT PATH] --show` prints, or, for a scenario the plan does not
   list, the scenario list. Then its story at
   `.ok-planner/design/stories/<slug>.md` or the accept-list entry
   its source names.
3. The code the test or the group's setup reaches, from the entry the
   brief names along the path its reach says, far enough to see what
   each part of the setup, run, and teardown buys.
4. The testing standard at `.ok-planner/docs/testing.md`.
5. `testing.setup` in `.ok-planner/config.json`: the project holds a
   seed only where it is a command that builds one, and holds none
   where it is `null`.

### Judge

The ranking chose the test or setup group you read. For a setup
group, judge its setup and teardown: what each part builds or removes,
and which of its tests needs it. A group lock that only one of the
group's tests needs is waste: the lock belongs on that test, so the
group holds it only while that test runs. A product-slow verdict is
for a test alone; a setup group takes accepted or sent back.

{{TEST-SPEED-JUDGING}}

Where the test builds data it reads and never changes, such as
records or accounts made before each run, and the project holds a
seed that `testing.setup` builds, a seed entry may be the cheaper
form. The seed is read-only test data that `testing.setup` builds
once and reuses until the entry's own definition or the stored-data
layout files it names change. Name the entry, one the seed holds or a
new one, and each object it must hold for the test's outcome. Name a
seed entry only for data the test reads and never changes: a test
that changes its data builds its own copy. Where the project holds no
seed, name no seed: the cheaper form is data the test builds or reads
itself, such as a fixture.

### Record

For a setup group, record your verdict in the `speed` pool with the
group, the blob of its file as `digest`, its median setup and teardown
seconds as `seconds`, and the rank, each as your brief names it:

- Accept: `tasks item add --pool speed --key <group id> --state
  accepted --field setup_group=<group id> --field file=<its file>
  --field digest=<blob> --field seconds=<median seconds> --field
  rank=<rank> --field reason="<where its time goes, and why its tests
  need it>" --body "<the same, in one line>" --task <task>`. The
  acceptance holds until the file that holds its setup and teardown
  changes.
- Send back: `tasks item add --pool speed --key <group id> --state
  sent-back --field setup_group=<group id> --field file=<its file>
  --field digest=<blob> --field seconds=<median seconds> --field
  rank=<rank> --field waste="<the waste>" --field reason="<the waste,
  and the cheaper form>" --body "<the same, in one line>" --task
  <task>`. Where the waste is a group lock only one test needs, the
  reason names the lock and the test it moves to. Then record the
  change for a test support task: `tasks item add --pool test-support
  --key <its file> --field path=<its file> --field scenario=<the
  group's first test, as the brief names it> --field change=changed
  --body "<the waste, and the cheaper form>" --task <task>`. The next
  write stage files a test support task for the file, and the
  send-back settles once that task closes done.

For a test, record your verdict in the `speed` pool, with the
scenario, the test, the blob of its test file as `digest`, the digest
of its test support files as `support`, its median call seconds as
`seconds`, and the rank, each as your brief names it:

- Accept: `tasks item add --pool speed --key <id> --state accepted
  --field scenario=<id> --field test=<test path>[::<test name>]
  --field digest=<blob> --field support=<support digest> --field
  seconds=<median seconds> --field rank=<rank> --field
  reason="<where its time goes, and why its outcome needs it>"
  --body "<the same, in one line>" --task <task>`. The acceptance
  holds until the test file changes, or until a test support file
  changes and the test's median call seconds rise above the seconds you record.
- Send back: `tasks item add --pool speed --key <id> --state
  sent-back --field scenario=<id> --field test=<test path>[::<test
  name>] --field digest=<blob> --field support=<support digest>
  --field seconds=<median seconds> --field rank=<rank> --field
  waste="<the waste>" --field reason="<the waste, and the cheaper
  form>" --body "<the same, in one line>" --task <task>`. Where the
  project holds a seed and a seed entry is the cheaper form, the
  reason names the entry and each object it must hold. Then send the test back to a test task through its
  scenario's latest item in the `tests` pool, which `tasks item list
  --pool tests --json` lists. Where the pool holds an item for the
  scenario, set the latest one: `tasks item set <item> --state
  sent-back --field by=speed --field reason="<the waste, and the
  cheaper form>"`. Where it holds none, as for a test the ranking the
  scenario list carries chose and no test task of this sprint wrote,
  add one: `tasks item add --pool tests --key <id> --field
  scenario=<id> --field path=<test path> [--field name=<test name>]
  --state sent-back --field by=speed --field reason="<the waste, and
  the cheaper form>" --body "<the same, in one line>" --task <task>`,
  with the path and the name the brief's `Test:` names, split at
  `::`. The next write stage
  files a test task for it, the verify stage verifies the rewrite,
  and the send-back settles once the verifier accepts it.
- Product-slow: `tasks item add --pool speed --key <id> --state
  product-slow --field scenario=<id> --field test=<test
  path>[::<test name>] --field digest=<blob> --field
  support=<support digest> --field seconds=<median seconds> --field
  rank=<rank> --field site=<path::function> --field does="<what the
  site does>" --field grows="<how its cost grows>" --field
  cheaper="<the cheaper behavior>" --body "<the same, in one line>"
  --task <task>`. Leave the scenario's `tests` item as it stands: the
  fix loop files a fixer for the site, keyed `perf:`, beside another
  failure of the latest whole-suite round, and once the fix is
  accepted the test gets a fresh speed read. A verdict with no such
  failure beside it goes to the intake for the next sprint.

### Close

`tasks close <task> --outcome done --result "<scenario or group id>:
<accepted | sent-back | product-slow>"`.
