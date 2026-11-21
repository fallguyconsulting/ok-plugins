---
decision: speed-ranked-by-median-seconds
---

# The slowest-tests ranking orders tests and setup groups by their median seconds

## Choice

The ranking orders the tests by each test's median call seconds, and
the setup groups by each group's median setup and teardown seconds,
across the whole-suite rounds that ran each at its current digest: the
test's file for a test, and the file that holds its setup and teardown
for a group. Each is charged by what it costs a round's wall time
under the stacks and the locks (see also:
ranking-charges-each-test-its-wall-time-cost). Each round records each
test's setup, call, and teardown seconds apart (see also:
result-lines-carry-phase-seconds). The ranking chooses which tests and
setup groups a speed reader reads (see also: speed-read-at-three-points).

## Rationale

The ranking points each sprint's speed read at the tests and setup
groups that cost a round the most. Round time moves with machine load:
on one project two rounds ran about 25% slower than the round after
them, so a median moves little where one round's seconds reorder the
list.

## Alternatives

- Rank by one round's seconds: machine load in that round reorders the
  list.
