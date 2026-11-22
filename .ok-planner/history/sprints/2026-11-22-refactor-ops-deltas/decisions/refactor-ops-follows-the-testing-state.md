---
decision: refactor-ops-follows-the-testing-state
---

# What a refactor-ops run changes follows the project's testing state

## Choice

A `/refactor-ops` run changes as much of the ops machinery as
`testing.enabled` lets the project's sprints change (see also:
testing-runs-inside-the-sprint, ops-machinery):

- `on`: the whole machinery. The run brings the suite command, its
  setup, the budget, the stack tooling, and test support in line,
  re-plans the tests that fall short of the guidance (see also:
  refactor-reason-plans-stories-whole), and makes testability changes
  (see also: testability-changes-bounded). Certification runs
  whole-suite rounds.
- `frozen`: the machinery but no test file. The run brings the suite
  command, its setup, the budget, and the stack tooling in line, and
  changes test support only where the suite command's contract needs
  it. It re-plans no test and makes no testability change.
  Certification runs the frozen suite.
- `off`: the stack tooling the drive uses, and the stack lines in the
  review facts. No suite runs, and certification drives every story.
  Under `off`, a change to the testing standard alone makes no run
  owed (see also: true-up-judges-guidance-changes).

## Rationale

An owner who freezes the suite has chosen to stop paying to keep its
tests current, and one who turns testing off has set the tests aside,
so a run that rewrote their tests would undo that choice. The suite
command, its setup, and the stack tooling still serve a frozen suite's
rounds, and the stack tooling still serves the drive under `off`, so
each tier keeps in line the machinery the project still runs.

## Alternatives

- Run the whole machinery whatever the state: the run rewrites tests
  the owner froze or set aside.
- Run only under `on`: a frozen suite's command falls behind the
  contract its rounds read, and the drive's stack tooling falls behind
  under `off`.
