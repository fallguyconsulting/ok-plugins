---
decision: setup-groups-placed-before-the-run
---

# The tests tool places each setup group on a stack before the run starts

## Choice

Before a run starts, the tests tool places each setup group of the
run on one of the stacks the run uses (see also:
setup-groups-share-one-setup). It spreads the holders of each
per-stack lock, whether a group or one of its tests holds it, and the
groups' recorded seconds, over the stacks, and records each group's
stack in the round. The list the tool gives the suite command names
each group's stack, and the suite command runs the group there (see
also: project-owns-its-suite-command). A fixer that reproduces a round
runs the failing test's group and its window on one stack (see also:
flaky-tests-traced-through-the-round-window).

## Rationale

A run takes its per-stack locks on each stack before the suite command
starts (see also: runs-lock-what-their-tests-declare), so the run must
know each group's stack before then. The tests tool already holds the
locks of each group and of its tests, and the recorded seconds, which
the ranking reads (see also:
ranking-charges-each-test-its-wall-time-cost), so it can keep one
stack from drawing every exclusive holder of one per-stack lock. A
machine-wide lock binds wherever its holders run, so placement
cannot spread it. A placement
the tool makes and records serves every project the same way,
whatever runner its suite command drives, and a fixer reads the
recorded placement to know which groups shared a stack.

## Alternatives

- The suite command places each group and reports its stack: a run
  cannot take its locks per stack before the command starts, and each
  runner spreads the groups its own way, or not at all.
- Place each group by a key from the round's order seed: one stack
  may draw every exclusive holder of one per-stack lock.
- The project records each group's stack by hand: each new group
  waits on a placement someone writes.
