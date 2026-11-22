---
decision: refactor-ops-audits-the-whole-machinery
---

# `/refactor-ops` audits the whole machinery against the whole guidance

## Choice

A `/refactor-ops` run reads the guidance the suite carries as it stands
and the project's ops machinery as it stands (see also: ops-machinery),
and plans every change that brings the machinery in line, from one
prompt's change up to a regroup of the whole test plan. It reads no
window of what changed since an earlier run. One planner writes the
run's work items, implementation notes, and test scope, and one
reviewer reads the plan against the guidance and the run's bounds and
sends back what the plan misses or oversteps. The run starts only
while true-up's record says a run is owed (see also:
true-up-judges-guidance-changes); with no record standing, the verb
says nothing is owed and stops, unless the owner invokes it with
`full`.

## Rationale

A full audit catches drift from any cause, an earlier run's miss or a
hand edit included, where a window catches only what the guidance
changed. A first run has no window at all, and a full audit treats it
like any other run. The record keeps the verb idempotent: a run with
no change in the guidance stops without auditing, where an agent's
audit could find new small things on every run and never settle. A
`full` run lets the owner ask for the audit anyway.

## Alternatives

- Read only the window of guidance changes since the last run: drift
  from any other cause stays, and a first run has no window.
- Re-plan every story and all the machinery on any change: a reworded
  prompt costs a full refactor.
- Audit on every invocation: a run with nothing owed audits anyway and
  may churn the suite.
