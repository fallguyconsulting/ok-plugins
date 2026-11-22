# Testing: the standard

This standard governs how a test spends its time. `/plan-sprint` sets
a sprint's test scope, and the test planners sprint execution runs
ahead of the build plan each test inside it by this standard. Its
test tasks write by it, and sprint certification's fixers fix by it. The planning reviewer, the test
verifier, and the speed reviewer read each test against it. No lint
checks it.

## The principle

A test spends time only on proving its outcome. Every second a test
spends goes to the work that shows the outcome holds, and to nothing
else.

## Tests, setup groups, and stacks

The standard speaks in three units: a test, the setup group it runs
in, and the stack the group runs on.

A setup group is the tests that share one setup and one teardown.
Every test belongs to one. A test that shares its setup with no other
test forms a setup group of its own, and so does a test the scenario
list records with no setup group. The test plan names each planned
test's setup group, and puts in one group only the tests that start
from one state and change only what each creates itself. A re-plan
carries the setup group the scenario list records. A group's setup
and teardown are test support, and a test support task writes them
before any test of the pass.

The suite command runs a setup group on one worker of its stack: the
setup once, then the group's tests one after another, then the
teardown. Within a group, it runs next the first test in the list's
order whose own locks are free, so a test that waits on a lock does
not stall the group. A test run alone runs in its setup group, with
the group's setup and teardown and no other test of the group.

A stack is one test deployment. The budget names how many stacks run
at once, and for each stack the command that starts it, its workers,
its sizing, and its limits. Before a run starts, the tests tool
places each setup group on one of the stacks the run uses. It spreads
the holders of each per-stack lock, a group or one of its tests, and
the groups' recorded seconds over the stacks, and records each
group's stack in the round. The suite command runs each group on the
stack the list names.

Each result line carries the test's setup, call, and teardown seconds
apart, beside its seconds. The tests tool charges a line's setup and
teardown seconds to the test's setup group, and its call seconds to
the test. A line that carries no phase seconds counts its seconds as
call seconds.

## What a test waits on

A test's verdict never waits on elapsed time. A test waits on one of
these:

- an event the product emits: an event, a state it leaves behind, or
  a reply it gives to a call;
- a time control that forces the event: one that makes the event
  happen now, sets the time the product sees, or sets how long the
  product waits;
- a clock the test moves: a clock the test injects into the product
  and moves forward.

A test never sleeps, and never polls under a deadline. A setup group's
setup and teardown wait the same way.

The product takes its clock from outside and emits the events a test
waits on. Coding rule 11, "Give every timer a time control", in
`.claude/rules/plumbline-coding.md` says what a timer's time control
is.

## The named wastes

Each of these is a waste:

- A costlier reach than the outcome needs. An outcome inside one
  service is tested through that service's own entry point, its
  command, its route, or its exported function, with its clock
  injected. An outcome that crosses services is tested on a test
  stack. Only an outcome about bringing up a deployment brings one up.
  A cheaper reach drops the services the outcome does not cross, and
  fakes none it checks.
- Setup a test repeats that a setup group could share safely, such as
  a sign-in or a stack per test, or, where the project has a seed
  `testing.setup` builds, data the test only reads that the seed could
  hold.
- A lock held where a cheaper design keeps the test or its setup group
  isolated.
- A lock declared on a group's setup that only one of its tests needs.
  That lock belongs on that test.
- Work the outcome does not need, such as extra devices, records, or
  steps.

## Locks

A test is isolated by default: it touches only state it or its setup
group created and named, and it may run beside any other test. Code
that sets up, checks, or changes a shared thing, such as a notice the
whole deployment shows or the stack's clock, declares `locks`. Each
lock is a name and a mode, `exclusive` or `shared`. A holder holds a
lock `exclusive` on a shared thing it sets up or checks, and `shared`
on one it only changes without caring what other holders do to it.
So the tests that raise a deployment-wide notice hold its lock
`shared` and run side by side, and the tests that watch the notice
hold it `exclusive` and run apart from them.

Locks sit at two levels, each for its own span:

- A group lock is a lock the setup group's setup and teardown declare,
  through the test support files that hold them. The group holds it
  from its setup to its teardown.
- A test lock is a lock the test declares: its own `locks` and the
  locks of each test support file the test itself lists, never its
  group's files. The test holds it only while it runs.

A test holds its own setup group's locks through the group, so a lock
name keeps apart only holders from two different setup groups. Two
such holders may run at the same time unless they hold one name and
at least one of them holds it `exclusive`. Where one holder and its
test support declare one name, the holder holds it `exclusive` where
either declares it `exclusive`.

Each lock binds within its scope. A per-stack lock, the default,
binds only within its stack: each stack is a deployment of its own,
so a thing such as a notice the whole deployment shows exists once on
each stack, and two holders of the name on two stacks may run at the
same time. A machine-wide lock binds across every stack on the
machine: it guards a resource every stack uses, such as one account
at an outside service. A count or a port is never a lock. Counted
limits, such as one sign-in per user or a cap on fleet members, stay
in the budget, and host ports stay with the port registry.

The scenario list holds the lock list: each lock name, with one line
saying what shared thing it guards, and its scope, `stack` or
`machine-wide`. `tests locks` prints the list, and the tests tool
refuses a name the list lacks wherever it reads a declaration. An
agent that needs a lock reads the list first, and adds a name with
`tests locks add <name> --guards "<line>" [--scope stack|machine-wide]`
only where no name on it fits; a name added with no `--scope` is per
stack. `tests locks scope <name> --to stack|machine-wide` changes an
existing name's scope. A name names the shared thing in the product's
own words, at the narrowest scope at which two setup groups can both
see it: `resource-change-notice`, not the service `formation-graph` or
the action `formation-apply`. State only one setup group can see, such
as an account or a device the group's setup or one of its tests
created, needs no lock. `tests locks remove` takes a name off the list
only while no test and no test support file declares it.

A lock belongs where the code that touches the shared thing runs. The
test writer declares the locks its own test code shows: the shared
things the test sets up or checks, and the locks its test support
declares. A test support task declares the locks its file's code
shows, so a group's setup file declares the group's locks. A lock only
one test of a group needs belongs on that test, never on the group's
setup. A planner plans before any test code exists, so it declares no
lock of its own, and a re-plan carries the locks a writer or a fixer
recorded for the scenario. The flaky fixer adds a lock where a round's
window shows the holder that disturbed a failing test, as "A flaky
test and a test at fault" says. True-up's one conversion of the
earlier form supplies the rest: each shared resource a test declared
it changes becomes that name held `exclusive`, and each one it
declared it only reads is dropped. No one searches the other tests
for one that might disturb a test. Each lock a writer or a fixer adds
reaches the completion report as a call.

The planning reviewer checks that a re-plan carries the recorded
locks, and sends back a lock a cheaper design avoids, such as a clock
the test could inject or a broker of its own. The test verifier checks
only the locks the test's own code shows.

## The run's locks

Before setup and the suite command start, each run of the tests tool
takes each lock name its setup groups and tests declare, in order of
scope, stack, and name, and holds it until the run ends. It takes a
per-stack lock on each stack where it places a holder of the name,
and a machine-wide lock once for the machine. It takes a name
`exclusive` where one of the run's holders in that scope holds the
name `exclusive`, and `shared` otherwise. A whole-suite round takes
every name its groups and tests declare, and a run whose groups and
tests declare no lock takes none. A run that needs a lock another run
holds in the same scope waits for it, and prints one line naming that
run, the stack or the machine, and the lock it waits on. A second
whole-suite round of one sprint refuses at once while another runs,
naming that run. A run of chosen tests takes no part in this
refusal.

## Order

Each run of the tests tool draws an order seed. It gives each setup
group a key from the order seed and the group's id, and each test a
key from the order seed and the test's scenario id. It lists the
groups for the suite command in key order, and each group's tests in
key order, and records the order seed in the round's header as
`seed`. A group of one takes its scenario's id, so a seed an earlier
round recorded replays that round's order. A race shows only in an
order that exposes it, so a new order each round, of the groups and
of the tests inside each group, makes the race fail over time.
`tests run --seed <n>` gives each group and each test the key that
order seed gives it, so a run over any subset of a round's tests, such
as a failing test and its window, keeps their order in that round.

The suite command starts the groups on each stack in the listed
order, and starts a group only once it holds the group's locks.
Within a group, it runs next the first test in the listed order whose
own locks are free, and starts a test only once it holds the test's
locks. Each lock binds within its scope.

## The lock check

After each round, the tests tool checks every pair of lock holders
that ran at the same time against their locks. A setup group holds
its group locks over its span, from the earliest start to the latest
end among its tests, and a test holds its test locks over its own
span. A pair from two setup groups that held one name, at least one
of the two `exclusive`, is a lock breach, and fails the round. The
tool compares a pair over a per-stack name only where both ran on one
stack, and over a machine-wide name on any stacks. It takes each
group's stack from its lines.

A result line may carry `started` and `ended`, the test's start and
end in seconds on the suite command's own clock. Where every line of
both holders carries both, the tests tool compares the pair on that
clock. Otherwise it takes each test's start as the arrival of its
result line less its seconds, and its end as that arrival, so no pair
mixes two clocks. Write `started` and `ended` wherever the runner
reports them: a runner that writes a file's lines together as the file
ends fails the check by arrival where every test passed. A test
support task fixes how the suite command starts the groups and tests.
The check runs on every round, with no gate on the owner's words.

The same check reads each setup group of two or more tests on its
own. Where two tests of one group ran at the same time, on the same
clocks, the suite command ran the group on more than one worker, and
the round fails with a setup group breach, whether or not the group
holds a lock. A test support task fixes how the suite command runs
the group: on one worker of its stack, its setup once, then its tests
one after another, then its teardown once.

## Starting state

Each setup group's setup builds the starting state its tests share,
and each test sets up the rest of the starting state it needs. A test
relies on no earlier test, one of its own setup group included, to
leave the system clean. Tests run in a new order every round, the
tests of each group included, so a test that relies on an earlier one
passes in one order and fails in the next.

A test reads what its group's setup built, and changes only what it
creates itself, such as its own records inside that state, so no later
test reads what it changed. A test that must change what the group's
setup built takes a setup group of its own.

A setup that sets up shared state declares that state's lock
`exclusive`, and the setup group holds it to its teardown. A test that
sets up shared state declares the lock `exclusive`, and holds it while
it runs. Either way, no other holder of the lock changes the state
between the setup and the check.

A test removes in its teardown each record it creates, and a setup
group's teardown removes each record the group's setup creates, each
through the product's removal action, on every exit, a failing one
included. The product's removal action is the public action a user has
to remove that kind of record: a command, a route, or an exported
function. A test never deletes a record from the store behind the
product.

A test that checks a shared outcome either resets the outcome under an
`exclusive` lock held from the reset to the check, in its own setup
under a lock it declares or in its group's setup under a lock the
group's setup declares, or reads the outcome's state before its action
and checks for a new instance after it. Either way, the check passes
only on what the test caused.

## Workers on each machine

The budget's stacks and each stack's workers are the counts every
machine starts from. A record at `.ok-planner/.cache/tests-machine.json`,
outside the committed tree, holds this machine's measured resources
(its cores, its memory, its Docker memory, and the memory other
containers hold), how many of the budget's stacks the machine runs and
the workers each one runs, and a dated history of each change with its
reason and its evidence. `tests machine` measures the machine and
prints the record. `tests run` runs the first stacks of the budget, as
many as the record names, each at the record's workers for it, else
the budget's, never above the budget's. `tests run --workers <n>` runs
that count on each stack the run uses, never above the budget's, and
`tests run --stack <name>` places every group of the run on that
stack, so a fixer reproduces a round on one stack at the count it ran
there. The round's header records each stack's workers and where the
counts came from.

The preflight, the budget planner, and the flaky fixer lower this
machine's counts, naming the constraint and the evidence: a
measurement, a preflight's refusal, or a failed round. `tests machine
--stacks <n>` lowers the stack count, and `tests machine --workers <n>
--stack <name>` lowers one stack's workers, or every stack's without
`--stack`. The preflight closes `blocked` only where one stack of one
worker does not fit. A machine's record changes no other machine's
counts.

The budget planner sets the stack count from the ranking's lower bound
on a round's wall time, which `tests bound` prints for each stack
count, and from the memory and start each stack costs. It budgets more
than one stack only where the suite command and `testing.setup` read
the run's stacks.

## What a test reaches

Each result line the suite command writes may carry `reaches`: the
product files the test ran, from a per-test coverage record, or, for a
stack test, the folders of the services it reached. A folder covers
every file under it. The tests tool keeps each test's latest
`reaches`, and every run of the test replaces it. The first
whole-suite run builds the map, and the scenario list keeps it across
sprints.

After a fix, the verifier reruns each test whose `reaches` names a
file the fix changed or a folder above one, each in its setup group.
It sends back a fix that fails a test that passed before it. No record
means rerun: a test with no `reaches` reruns after every fix. A
changed file no test's `reaches` names, such as a configuration file,
a template, a migration, or a lockfile, reruns every test.

A project records what its suite command writes in `testing.reaches`,
a required key with no default in code. The key holds the form,
`files`, `folders`, or `none`, and the owner's words for it. The rerun
rules above hold where the form is `files` or `folders`. Under `none`,
the verifier reruns only the tests the fix was for, and the final
whole-suite round catches the rest. While the key holds no words from
the owner, the tests tool uses the form the key names.

## The seed

The standard recommends a seed and requires none. A seed is read-only
test data that slow tests read, declared as a list of entries. A
project may have no seed. Each entry's digest covers its own
definition and the stored-data layout files the seed names, so a
product code change never makes an entry stale. The setup step,
`testing.setup`, builds each entry that is missing or stale and reuses
the rest, on every stack.

Each seeded object carries a name only the seed uses, and the test
support refuses to change or remove one. A test that changes its data
builds its own copy. Where the project has a seed its setup step
builds, a test task that needs seeded data records a test support
item naming the entry, a test support task adds the entry and lists
it as test support on each test that reads it, and a speed reviewer
may name a seed entry as the cheaper form, with the objects the entry
must hold. Where it has none, no reader, writer, or test support task
names a seed, and a test or its group's setup builds or reads its own
data, such as a fixture.

## A slow product

A speed reviewer may find a test slow because the product is slow. It
then records a product-slow verdict. The verdict names the site as
`path::function`, what the site does, how its cost grows, and the
cheaper behavior. Where the test also wastes time of its own, the
reviewer records the verdict whose fix saves more seconds. A
product-slow verdict is a test's alone: a setup group's verdict is an
acceptance or a send-back.

A product fix changes the product, so a whole-suite round must run
after it. Sprint certification applies a product-slow fix only where
another whole-suite round runs anyway: beside another failure of the
latest whole-suite round, which reopens the fix loop. There the fix
loop files a fixer for the site, keyed `perf:`, and a verifier, as for
a failing test. A product-slow verdict alone reopens no loop. Once a
whole-suite round passes with nothing else left to fix, each
product-slow verdict still standing goes to the intake as a judgment
issue for the next sprint, which runs the whole suite anyway.

The fixer runs the test and notes its
seconds, changes the product so the site does only the work its answer
uses, and runs every test that reaches the site. The verifier sends
back a fix that leaves the slow work, drops a promised outcome, or
fails a test that reaches the site. A product-slow verdict is never a
speed acceptance: it settles once its fix is accepted, and the test
then gets a fresh speed read.

## A flaky test and a test at fault

Each failing test runs alone, in its setup group, before a fixer is
filed for it. A failure files the fixer. A pass counts as fixed only
where a change since the test's failing round reached the test. Where
`testing.reaches` names `files` or `folders`, a change reaches each
test the verifier's rerun rule reruns after that change. Under `none`,
a pass counts as fixed where any fix landed since the failing round. A
pass with no reaching change goes to the flaky route.

A flaky test still has a cause, such as another test, load, or a
leak, and no fixer records it as passing as the tree stands. Its fixer
reads `tests window` for the test and its round. The window's first
section holds the holders that could have disturbed the test under the
lock list's scopes: the setup groups on its own stack whose run
overlapped the test's group or came before it, the earlier tests of
its own group, and the holders on other stacks of a machine-wide lock
the test or its group holds. Each is marked where it holds a lock name
the test or its group holds, with the lock's level and scope. The
second section lists each other test on another stack whose run
overlapped the test's group, marked as on another stack; the fixer
reads it only to find a resource every stack uses that no lock guards
yet. The fixer also reads the tests that failed with it and the
stack's logs for that window. It reproduces the failure by running the
test's group and its window on the test's stack, at the round's order
seed and the worker count the round ran there. A cause on another
stack through a machine-wide lock reproduces with both holders on one
stack, which that lock's scope still binds. It then routes the cause:

- A holder in the window disturbed it, a race: the fixer adds the lock
  to both tests, or to the test support of the test or of the setup
  that touched the shared thing, with the round, the window line, and
  the log lines as its evidence. A lock on a group's setup file is a
  group lock. Where no name on the lock list fits, it adds one first.
  Where the shared thing is one every stack uses, such as the holder
  that disturbed the test came from the second section, it sets the
  name's scope to `machine-wide` with `tests locks scope`, and records
  that as a call.
- A test earlier in its own setup group changed what the group's setup
  built: the test-at-fault route below, for that earlier test.
- The machine was overloaded: the fixer lowers this machine's count of
  stacks or a stack's workers, with the round as its evidence, and
  adds no lock.
- The product fails under load: a product fix.
- A test leaves something behind: a count the project's leftover
  command prints.
- The test, its setup group's setup, or its test support is at fault:
  the test-at-fault route below.

Where the fixer finds none of these, it records that it found none,
and adds no lock. The next whole-suite round runs the test again. Once
a later whole-suite round passes, certification may close with that
cause unfound.

A fixer starts from the test being right and follows the evidence. A
fix never changes a test, a test support file, or a fixture. A fixer
who finds the test, its test support, its fixture, or its data at
fault changes
nothing and records the fault, naming every other test that shares
it. The verifier runs the test and reads the product path. Where the
product is right, the verifier accepts the record, and certification
files a test task to rewrite each named test. A promise the verifier
rejects because the test is at fault takes the same route, so no fixer
is filed for it again. A fixer records a promise only where the
commitment itself stands in the way. A test at fault that the test
verifier finds while the test is written goes back to its test task.

## Silence

A test is never silent for long. `tests run` stops a run after
`testing.silence` seconds with no result line and no output, and the
project keeps that setting as small as it can. Each test, each setup
group's setup and teardown, and each tool under the project's control
that a test runs, prints a line of progress as it works, so long
silences are rare. Coding rule 15, "Print progress from every
long-running command", in `.claude/rules/plumbline-coding.md` says
which commands print progress. `testing.setup` gets every stack the
run uses ready before the silence clock starts, so no test waits out a
stack's start.

A test with no choice but a longer stretch of silence, such as one
that waits on a program the project does not control and that prints
nothing, records a silence of its own, as small as its wait needs.
The run waits that long only while that test has no result. The
project never raises `testing.silence` for every test to fit its
slowest or longest-waiting test. The verifier and the speed reviewer
send back a test's own silence that a progress line or a cheaper
design would remove.

## When speed is read

Every pass of the test process looks for speed. The test plan groups
its tests into setup groups, and its review reads the plan for tests
that could share a setup and groups whose tests change their setup's
state. The test verifier reads each written test and its setup group.
The speed reviewer reads the tests and setup groups the ranking puts
first. The budget planner sets the stack count from the ranking's
bound.

A reader reads a test and its setup group for the named wastes at
three points:

- At write time. The test verifier reads each new or rewritten test
  and the setup group it runs in. Its brief gives the test's setup,
  call, and teardown seconds from its test task's own run, its stack's
  workers, and the locks it and its setup group hold, each with its
  level and scope.
- In the sprint's test stages. Under `testing.enabled` `on`, a speed
  task reads the `testing.slowest` tests and setup groups the ranking
  puts first that hold no speed acceptance at their current file.
  Their rewrites land before sprint certification starts.
- After a failed whole-suite round. Under `testing.enabled` `on`,
  before the next round runs, a speed task reads the `testing.slowest`
  tests and setup groups of the failed round that the ranking puts
  first and that hold no speed acceptance at their current file. Their
  rewrites run in the round that must run anyway. The read leaves out
  each test a lock breach or a setup group breach of the round names,
  and a round whose setup failed gets no such read.

Each round records each test's setup, call, and teardown seconds. The
ranking orders the tests by each test's median call seconds, and the
setup groups by each group's median setup and teardown seconds, across
the whole-suite rounds that ran each at its current digest: the test's
file for a test, and the file that holds its setup and teardown for a
group. So machine load in one round moves it little. The ranking
charges each test and each group by what it costs a round's wall time
under the stacks and the locks. The tests tool takes a lower bound on
a round's wall time. A test's cost is how much the bound drops when
its call seconds drop to zero, and a group's cost is how much the
bound drops when its setup and teardown seconds drop to zero.

A setup group runs on one worker, so its seconds are its setup, its
tests' calls, and its teardown, one after another. A lock's holder is
a setup group, for a group lock, charged its whole seconds, or a test,
for a test lock, charged its own call seconds. On one stack, the bound
is the largest of these:

- all its groups' seconds over the stack's workers;
- for each per-stack lock name, its `exclusive` holders' seconds
  summed, plus the larger of its longest `shared` holder's seconds and
  its `shared` holders' total seconds over the stack's workers.

A round's bound is the largest of its stacks' bounds, each over the
groups and the workers the round ran there, and, for each machine-wide
lock name, the same sum over its holders on every stack, with its
`shared` holders' total over every stack's workers. The ranking the
scenario list carries takes the budget's stacks and workers, spreads
the groups and each per-stack name's holders evenly over the stacks,
and never falls below the longest group's seconds. A test's or a
group's seconds count only the time it runs, never time it waits on a
lock. No rule puts a test or a group that holds a lock first: the
ranking charges each for what it costs.

A speed acceptance records that a reader found no waste in a test or
in a setup group. A test's acceptance holds across sprints until the
test's own file changes, and a change to a test support file the test
lists does not clear it. A setup group's acceptance holds until the
file that holds the group's setup and teardown changes. An accepted
test counts as unreviewed again only where a test support file it
lists changed since its acceptance and its median seconds rose.

A speed reader ends with one verdict, accepted, sent back, or
product-slow, and a note in its own words. Every send-back of a pass,
of a test or of a setup group, goes to one speed planner, which reads
the pass's notes together with the setup groups the plan records and
decides what to act on: a rewrite of one test, a setup group formed,
a test moved between groups, a group split, or nothing. It writes
each change into the plan, and the plan-wide review checks it. One
write task then takes each changed setup group whole, its setup file
and every member test that must change, and the verifier reads the
group whole after it. A send-back of a test settles when the verifier
accepts the rewrite. A send-back of a setup group settles once the
write task that takes the group's change closes `done` after the
verdict, or where the speed planner answers it with a change that
writes nothing. A group lock that only one of the group's tests needs
is a reason to send the group back: the lock moves to that test. A
speed rewrite that fails returns to its last passing version, and its
send-back stays open for the next sprint to take up, while its test's
file, or its group's setup file, stands as the reader read it. A passing
whole-suite round ends a sprint's speed work, and its seconds feed the
next sprint's ranking.

The standard names no speed floor. The ranking chooses which tests and
setup groups a reader reads, and the reader judges the waste. No time
budget decides a verdict.

## Who reads for the wastes

The planning reviewer reads each planned test and each planned setup
group for each named waste. It sends back a group whose tests change
what its setup builds, and tests left apart that could share one
setup. The test verifier reads each written test and its setup group
for each named waste, for a verdict that waits on elapsed time, and
for a silence of its own that a progress line or a cheaper design
would remove. It sends back a test that has any of them, a test that
stays in a group and changes what the group's setup built or whose
changes a later test of the group reads, and a group lock only one
test needs. The speed reviewer reads the tests and setup groups the
ranking names for each named waste, and sends back one whose time
goes to a waste, with a note naming the waste and the cheaper form.
Where the product makes a test slow, the speed reviewer records a
product-slow verdict instead. The speed planner reads every note of a
pass together and decides which cheaper forms the plan takes.
No count of send-backs makes a reader accept: a test or a group goes
back as often as a rewrite leaves a named waste.

<!-- Materialized by ok-planner v32.1.0 — suite-owned; overwritten on true-up; do not hand-edit. -->
