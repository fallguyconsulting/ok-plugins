---
decision: ranking-charges-each-test-its-wall-time-cost
---

# The ranking charges each test and setup group what it costs a round's wall time

## Choice

The tests tool charges each test and each setup group in the
slowest-tests ranking by what it costs a round's wall time (see also:
speed-ranked-by-median-seconds). It takes a lower bound on the
round's wall time under the stacks and the locks. A test's cost is how
much the bound drops when its call seconds drop to zero, and a setup
group's cost is how much the bound drops when the group's setup and
teardown seconds drop to zero (see also:
result-lines-carry-phase-seconds). A setup group runs on one worker,
so its seconds are its setup, its tests' calls, and its teardown, one
after another (see also: setup-groups-share-one-setup). A lock's
holder is a setup group, for a lock its setup and teardown declare,
charged its whole seconds, or a test, for a lock the test declares,
charged its own seconds (see also: tests-isolated-unless-declared). On
one stack, the bound is the larger of all its groups' seconds over its
workers and, for each per-stack lock name, the seconds its exclusive
holders take one after another plus the seconds its shared holders
need side by side: the larger of the longest shared holder's seconds
and their total over the stack's workers. A round's bound is the
largest of its stacks' bounds, each taken over the groups and the
workers the round ran there, and, for each machine-wide lock, the same
sum over its holders on every stack, with its shared holders' total
over every stack's workers. The ranking the scenario list carries
takes the budget's stacks and workers, and spreads the groups, and
each per-stack lock's holders, evenly over the stacks, never below the
longest group's seconds. A test's or setup group's seconds count only
the time it runs, never time it waits on a lock.

## Rationale

A holder of an exclusive lock adds its whole seconds to the time that
lock is busy, and a test or group that holds no lock adds only a share
of its seconds over the workers, so a ranking by seconds alone
misjudges which test or group costs the round the most. A bound per
lock charges each holder for the time no other holder can use, over
the span it holds the lock. A per-stack lock binds only within its
stack (see also: locks-scoped-per-stack-or-machine-wide), so its
holders split over the stacks, and a bound per stack charges each
holder only for its own stack's time. A machine-wide lock binds across
the stacks, so its bound sums its holders on every stack. The time a
test or group waits on a lock is time another holder runs, which the
bound already charges to that holder, so counting the wait would
charge one stretch of time twice. The ranking the scenario list
carries serves every machine that runs the suite, so it takes the committed
budget's stacks and workers, not one machine's (see also:
workers-sized-per-machine).

## Alternatives

- Rank by seconds alone: charges a test the workers spread as if it
  ran alone.
- Count a test's or group's seconds from its listing to its end,
  waits on locks included: a test that waits behind another holder
  ranks as slow for time that holder spent.
- One bound over every stack's groups together: charges the holders of
  one lock as if one stack ran them all.
