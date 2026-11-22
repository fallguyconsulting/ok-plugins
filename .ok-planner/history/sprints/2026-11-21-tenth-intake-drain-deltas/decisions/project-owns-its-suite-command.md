---
decision: project-owns-its-suite-command
---

# The project owns its suite run end to end

## Choice

The project declares one suite command as `testing.run` in its
configuration. The command takes a list of setup groups, each with
its stack, the locks its setup and teardown declare, and its tests in
order, each test with its path, its name, and the locks it declares;
the workers each stack runs; and a path for a results stream. It runs
them however the project's tools allow, deciding batching and setup.
It runs each setup group on the stack the list names (see also:
setup-groups-placed-before-the-run, setup-groups-share-one-setup),
starts the groups on each stack in the order the list gives, and
starts a group only once the group holds every lock its setup and
teardown declare. Within a group, it runs next the first test in the
list's order whose own locks are free, and starts a test only once the
test holds every lock it declares. Each lock binds within its scope
(see also: tests-isolated-unless-declared,
locks-scoped-per-stack-or-machine-wide, tests-run-in-a-new-random-order). It
writes one result line per test to the stream as each test finishes.
Each line names its test by the path and name the scenario list
records, names its stack and its setup group, carries the test's start
and end as the command's own clock reads them, and carries its seconds
by phase (see also: result-lines-carry-phase-seconds). A line without
its start and end still counts (see also:
rounds-checked-against-the-locks), and a line that names no stack or
no setup group reads as on the stack and in the group the list gave
its test. In a round that runs to its end, a planned test the stream
never reports reads as failed; a round stopped early records the
tests it never reached as `not run` (see also:
fixes-rerun-the-tests-they-reach). A fixer runs its own test through
the same command, with a list of its test in its setup group. How
each run is recorded is a decision of its own (see also:
sprint-runs-recorded-whole).

## Rationale

A suite command the project owns lets the project share setup and run
tests in parallel with the tools it already uses. A tool that starts
one process per test, one after another, runs shared setup for every
test: on one project such a round of 496 tests was on course to take
about three hours, and a round stopped early records nothing. A line
written as each test finishes lets the tests tool keep what a stopped
round ran. The command alone starts each group and each test, so it
alone can keep apart two holders of one lock, and it alone sees
each test start and end, so the start and the end a line carries come
from one clock. A line that names its stack and its setup group shows
where the command ran each test. A line that names neither reads as
the list's placement, so a command that writes neither keeps running
on a budget of one stack.

## Alternatives

- A command that runs one test, which the tests tool runs several at
  a time: every test still pays its own setup, and the suite, not the
  project, owns the loop.
- A suite command that writes a standard report the tool parses after
  it exits: a round records nothing until the whole suite exits.
- The tests tool reads each test's stack and setup group from the list
  alone, and no line names them: a command that runs a group on
  another stack fails no check.
