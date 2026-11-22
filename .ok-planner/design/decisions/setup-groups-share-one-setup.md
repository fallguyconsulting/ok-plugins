---
decision: setup-groups-share-one-setup
---

# Tests that share one setup and one teardown form a setup group

## Choice

Every test belongs to one setup group: the tests that share one setup
and one teardown. A test that shares its setup with no other test
forms a setup group of its own, and so does a test the scenario list
records with no setup group. A setup group owns its setup, its
teardown, and the locks its setup and teardown declare (see also:
tests-isolated-unless-declared), and runs on one stack (see also:
setup-groups-placed-before-the-run). The suite command runs a setup
group on one worker of its stack: the setup once, then the group's
tests one after another, then the teardown. Each next test is the
first in the list's order whose own locks are free, so a test that
waits on a lock does not stall the group. A test run alone runs in its
setup group, with the group's setup and teardown and no other test of
the group.

The test plan names each planned test's setup group, and puts in one
group the planned tests that start from one state their outcomes do
not change. A re-plan carries the setup group the scenario list
records for each scenario, save that a `refactor` re-plan may regroup
a story's recorded tests (see also:
refactor-reason-plans-stories-whole), and a speed planner may form a
group, move a test between groups, or split a group (see also:
speed-verdicts-planned-as-one-pass). A group's setup and teardown are
test support (see also: test-support-written-before-tests). A test in
a setup group relies on no earlier test of the group: it reads what the
group's setup built, and changes only what it creates itself, such as
its own records inside that state, and no later test reads what it
changed. A test that must change what the group's setup built takes a
setup group of its own (see also: tests-set-up-their-own-starting-state).
The scenario list records each setup group (see also:
scenario-list-decided-once).

## Rationale

On one project, 47 of 52 per-test fixtures called the stack or built
data on it, and each ran again before every test that used it. A
setup that several tests share runs once for all of them only where
one unit owns it, and the tests tool can place, order, and charge
only a unit it records. One worker keeps the setup's state in one
process, and a new order of the group's tests each round (see also:
tests-run-in-a-new-random-order) shows a test that relies on an
earlier test of its group. A test that changes only what it created
leaves the setup's state as the setup built it for every test after
it, so the group's verdicts do not depend on its order. On the same
project, a prepared state mounted afresh for each group or each stack,
so tests could change it, would save at most about a minute a round.
A test that must change the shared state pays for a setup of its own
instead. Taking the next test whose locks are free keeps the worker
busy while a test waits on another holder.

The cost: a lock a group's setup declares binds for the group's whole
run, so it keeps each other holder of the name waiting for that whole
run. The flip case: where tests that share a setup come to
change what it built, so a group's verdicts depend on round order,
the group is no safe unit, and its tests take setup groups of their
own.

## Alternatives

- Each test sets up its own starting state, and no unit shares a
  setup: every test pays the setup it shares with others.
- The runner's own fixture scopes share setup, and nothing records
  them: the tests tool cannot charge a setup to the tests that share
  it, place them, or keep its locks for the setup's span.
- Share setup through the seed alone: a seed holds only data tests
  read, and a project may have none (see also:
  seed-recommended-never-required).
- A prepared state the suite mounts afresh for each group or each
  stack, so a test may change what it holds: a fixture to build and
  keep in every project, for about a minute a round on the project
  that measured it.
- Spread a group's tests over several workers: the setup's state must
  cross processes, and the group's tests run side by side under one
  hold of its locks.
- Run a group's tests strictly in the list's order: a test that waits
  on a lock stalls every test after it in the group.
- Name the unit a test suite: the word already names the whole suite,
  the whole-suite round, and the suite command.
