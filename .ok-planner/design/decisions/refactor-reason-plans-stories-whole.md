---
decision: refactor-reason-plans-stories-whole
---

# A `refactor` reason plans a story's recorded tests whole against the current guidance

## Choice

A test scope may name a story, or a recorded runtime part, with the
reason `refactor`. A test planner given a `refactor` story plans its
recorded scenarios whole against the testing guidance as it stands: it
keeps a test as it stands, puts kept tests into setup groups (see
also: setup-groups-share-one-setup), and rewrites a test where the
guidance asks for another form, such as setup the test repeats or a
wait on elapsed time. It retires a test the guidance no longer counts
as a scenario, such as one that checks the code's shape, as a call,
and ports that check as a legacy sort does (see also:
legacy-suites-sorted-automatically). It plans no new scenario and no
gap: those answer what a story promises, and a `refactor` re-plan
plans no new outcome. The budget task then sizes the stacks for the
groups the plan forms (see also: test-stack-budgeted-as-one-resource).
`/refactor-ops` names the stories and parts its audit finds short of
the guidance.

## Rationale

A sprint re-plans a story only where its work changes the story, its
deltas add it, or the owner takes it from an offer, and a widen adds
only the outcomes an earlier plan left out, leaving every recorded
scenario as recorded. So no scope brings a story's existing tests to
a new form the guidance asks for, such as setup groups. A reason of
its own lets a planner read the story's tests whole, with the bounds
that keep the re-plan to form alone.

## Alternatives

- Reuse widen with a second mode: a reason that adds outcomes an
  earlier plan left out would also mean the opposite job.
- Re-plan the story as a changed story: the planner may add and
  retire outcomes, and the run plans new promises with no owner
  sign-off.
