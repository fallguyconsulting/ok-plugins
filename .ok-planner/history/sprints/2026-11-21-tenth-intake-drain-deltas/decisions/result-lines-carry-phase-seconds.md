---
decision: result-lines-carry-phase-seconds
---

# Each result line carries its setup, call, and teardown seconds apart

## Choice

Each result line the suite command writes carries the test's setup,
call, and teardown seconds apart, beside its seconds (see also:
project-owns-its-suite-command). The tests tool charges a line's
setup and teardown seconds to the test's setup group, and its call
seconds to the test (see also: setup-groups-share-one-setup,
speed-ranked-by-median-seconds). A line that carries no phase seconds
counts its seconds as call seconds.

## Rationale

One seconds value per line adds a shared setup to whichever test runs
it: on one project, the first test of one file took 110.3 seconds
against the file's 1.5-second median, because the file's shared setup
landed on it. Phase seconds apart let the tests tool charge that setup
to the setup group, and point a speed reader at the setup instead of
at the test. Charging every line's setup to its group also shows a
setup each test of a group repeats as the group's cost, the setup the
group could share. A line with no phase seconds still counts, so a
suite command that writes one value keeps running, and the ranking
charges its setup to its tests. The cost: a change to the
suite command's result contract, which shows a setup's cost and makes
no round faster by itself.

## Alternatives

- One seconds value per line: a shared setup lands on whichever test
  the order puts first.
- A line of its own for each group's setup and teardown, apart from
  the test lines: a second kind of line, and a runner that reports per
  test must regroup its own output.
- The tests tool times each setup itself: the suite command runs the
  tests, so the tool sees only the lines it writes.
