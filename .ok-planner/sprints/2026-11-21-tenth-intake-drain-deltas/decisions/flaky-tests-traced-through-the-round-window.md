---
decision: flaky-tests-traced-through-the-round-window
---

# A flaky test is traced through its round's window

## Choice

A test that fails in a round and passes alone, with no change since
that reached it, is flaky (see also: failing-tests-rerun-alone). No
fixer records a flaky test as passing as the tree stands: its fixer
looks for the cause. It reads the round's window, which
`tests window` prints for a test and a round in two sections. The
first section shows only the tests that could have disturbed the
failing test under the lock list's scopes as they stand: the tests on
its own stack, and any test on another stack that holds, itself or
through its setup group, a machine-wide lock the failing test or its
group also holds (see also: locks-scoped-per-stack-or-machine-wide).
Of those, it shows each test whose run overlapped the failing test's
setup group or came before it, the earlier tests of its own group
included (see also: setup-groups-share-one-setup), and marks each that
holds a lock name the failing test or its group holds. The second
section shows each other test on another stack whose run overlapped
the failing test's setup group, marked as on another stack. The fixer
reads the second section only to find a resource every stack uses that
no lock guards yet. The fixer also reads the tests that failed with it
and the stack's logs for that window, and reproduces the failure, running the test's group and its
window on one stack, at the worker count the round ran there and in
the round's order (see also: tests-run-in-a-new-random-order,
setup-groups-placed-before-the-run, workers-sized-per-machine). It
then routes the cause:

- A test in the window disturbed it: the fixer adds the lock to both
  tests, or to the test support of the test or the setup that touched
  the shared thing, with the evidence, and makes the lock machine-wide
  where the test that disturbed it came from the second section (see
  also: locks-grow-from-observed-failures).
- A test earlier in its own setup group changed what the group's setup
  built: the test-at-fault route for that test (see also:
  tests-set-up-their-own-starting-state).
- The machine was overloaded: the fixer lowers this machine's count,
  of stacks or of a stack's workers, with the round as its evidence,
  and adds no lock (see also: workers-sized-per-machine).
- The product fails under load: a product fix.
- A test leaves something behind: a count the project's leftover
  command prints (see also: leftovers-counted-around-each-round).
- The test or its test support is at fault: the test-at-fault route
  (see also: fixers-never-edit-tests).

Where the fixer finds none of these, it records that it found none,
adds no lock, and the next whole-suite round runs the test again. Once
a later whole-suite round passes, certification may close with that
cause unfound (see also: whole-suite-rounds-repeat-until-one-passes).

## Rationale

A test that fails in a round and passes alone still has a cause, such
as another test, load, or a leak, and that cause can fail a later
round until it is found. A disturbing test hides among the tests that
overlapped the failing test's group or ran before it, so a window of
them, with each that holds a lock the failing test or its group holds
marked, starts the fixer where the evidence lies. A test stack is a
deployment of its own, so a test on another stack can disturb the
failing test only through a resource every stack uses. Once a lock
names that resource machine-wide, the first section carries the other
stacks' holders of the lock. Until a lock names it, no lock links the
two tests, so the second section shows the other stacks' overlapping
tests apart, where the fixer can find the resource and add its
machine-wide lock. A race and an overload look alike from the failing
test alone. The window and the stack's logs tell them
apart, and each takes the one change that removes it: a lock for a
race, a lower count for an overload. A fixer that finds no cause adds
nothing, so the fixer adds no lock a run did not show. A race can
leave no record a fixer finds, so a found-none record lets a later
passing round close certification rather than hold it open on a cause
no run shows.

## Alternatives

- Add a lock against every test that ran beside the failing one: locks
  grow with every failure, whatever caused it.
- Record a missing lock as a fault of the test, for a test task to
  rewrite: a test task and a verifier per lock, where the lock changes
  no test file.
- Read the failing test alone, with no window: the fixer cannot tell a
  race from an overload, or name the test that disturbed it.
- Reproduce at the machine's current count: a failure that needed the
  round's load may not repeat at another count.
- A window of only the failing test's own stack and the other stacks'
  holders of a machine-wide lock it holds: a race on a resource every
  stack uses that no lock guards yet shows in no window, so no failure
  adds its machine-wide lock.
- One section of every test that overlapped the failing test or came
  before it, whatever its stack, marked alike: the fixer reads a test
  on another stack as if any lock could bind it, where only a resource
  every stack uses can.
- Hold certification open on a found-none flaky test until its cause
  is found: a race that leaves no record keeps the sprint from
  closing.
