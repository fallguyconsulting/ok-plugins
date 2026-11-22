---
decision: tests-isolated-unless-declared
---

# A test is isolated unless it or its setup group holds a lock on a shared thing

## Choice

A test is isolated by default: it touches only state it or its setup
group created and named, and it may run beside any other test (see
also: setup-groups-share-one-setup). Code that sets up, checks, or
changes a shared thing declares `locks`: each a name from the
project's lock list (see also: locks-named-from-a-project-list) with a
mode, `exclusive` or `shared`. Locks sit at two levels, each for its
own span. A lock that a setup group's setup and teardown declare is
held by the setup group from its setup to its teardown. A lock a test
declares is held by that test alone, only while the test runs. A
test holds its own setup group's locks through the group, so a lock
name keeps apart only holders from two different setup groups: two
such holders may run at the same time unless they hold the same lock
name and at least one of them holds it `exclusive`, and a lock binds
within its scope (see also: locks-scoped-per-stack-or-machine-wide).
How the suite command starts a group and a test under their locks is
a decision of its own (see also: project-owns-its-suite-command).

A test or a setup that sets up or checks a shared thing declares its
lock `exclusive`. One that only changes it, and does not care what
other changers do, declares it `shared`. The tests that watch a
deployment-wide notice declare the notice's lock exclusive, and the
tests that raise the notice declare it shared, so the raisers run side
by side and only the watchers run apart from them.

A test support file may declare locks. A setup group whose setup lists
the file holds them as group locks, and a test that lists the file
holds them as its own. Where one holder and its test support declare
one name, the holder holds it exclusive where either declares it
exclusive. The scenario list records each test's locks and each test
support file's locks, a group's setup included (see also:
scenario-list-decided-once). Which locks a writer declares up front,
and how the rest are added, is a decision of its own (see also:
locks-grow-from-observed-failures).

## Rationale

Unique names keep one test's data apart from another's, and do
nothing for a thing every test can see, such as a notice the whole
deployment shows. A lock names that thing, and its mode says whether
the test cares what other tests do to it. Two modes let the tests that
only raise a notice share it while the tests that watch it run apart.
Declarations of what a test changes and what it reads sort a test by
what it does to a thing, not by whether its verdict depends on what
others do: on one project of 1,088 tests on 8 workers, `reads` lists
grew from 49 tests to 870, with a median of 21 entries, and two tests
that watch a deployment-wide page notice still failed, since only
about 500 more `reads` entries would have kept the tests that raise it
apart from them. A declaration on a test support file covers every
holder that calls its helper, so the helper that applies a formation
declares once what every caller takes. A group's setup builds state
that stands from the setup to the teardown, so a lock its setup
declares binds for that span. A lock one test needs binds only while
that test runs, so it keeps no other holder waiting while the test's
siblings run.

## Alternatives

- Declare the shared resources a test changes and those it reads, and
  run two tests apart where one changes what the other changes or
  reads: a test that watches an outcome needs a `reads` entry against
  every test that can cause it.
- Group the tests that change one shared resource, and let the group
  keep them apart in place of a lock: every changer of the resource
  runs one after another on one worker, whatever each test cares
  about.
- Run every test one after another: nothing to declare, and about
  three times the wall time of a round on a suite of a thousand tests.
- Derive each test's reads from what it contacts during a run: a
  measurement to build and keep, and a test that watches a
  deployment-wide output still needs every changer to declare against
  it.
- One full stack per test: isolated, and every test pays a stack's
  start.
- Fixed phases of tests, such as shared, deployment, and disruptive:
  mixes what breaks other tests with what costs memory, and runs every
  disruptive test alone.
- Each project works out isolation for itself: every project meets the
  same failures under its first parallel run.
- Locks declared on each test alone, with none on test support: every
  test that calls a shared helper repeats the helper's declaration,
  and one that forgets runs beside a test it disturbs.
- Each setup group holds every lock its tests declare, for its whole
  span: a lock one test needs keeps every other holder of the name off
  the stack while the test's siblings run.
- Each test holds every lock, its group's setup's included: a lock on
  the state the setup built ends at the test's own end while that
  state still stands for the next test.
