---
decision: refactor-ops-runs-as-a-generated-sprint
---

# `/refactor-ops` runs as a sprint it writes and approves itself

## Choice

`/refactor-ops` brings a project's ops machinery in line with the
guidance the suite carries (see also: ops-machinery,
story:bring-ops-machinery-current) by writing an ordinary sprint and
executing it. The sprint holds work items and implementation notes,
and no corpus delta. The owner's invoking the verb is the sprint's
approval, so the verb writes the approval mark itself. The sprint's
scope names it a refactor-ops run, and that mark sets the rules its
certification applies: every changed file `review changed` lists is
ops machinery or a testability change (see also:
testability-changes-bounded), failing tests are routed by their reach
(see also: refactor-ops-routes-fixes-by-reach), and the drive takes
each story a testability change reaches. The verb asks the owner
nothing while it runs: where it meets a choice reasonable owners would
make differently, it files a judgment issue for `/plan-sprint` and
goes on with the rest. Every call its agents make reaches the
completion report's calls table for the owner's veto. The base file,
the lint's test-path window, sprint certification, `review
certified`, the stop record and resume, and the archive step run on it as on any sprint, save two things: its base is the commit it starts from, and the archive step records its close under a kind of its own (see also: closing-commit-baseline). The next sprint's Reconcile and certification read its closing commit as process work it already certified.

## Rationale

A run that edits tests must open the lint's test-path window and close
it through certification, and the window opens only at a sprint's base
file. A sprint the verb writes reuses every step a sprint already has,
so the run gains a resumable task record, a certification, and an
archive with no machinery of its own. The owner should not have to plan
upkeep that changes nothing the product does: the guidance decides
what the machinery should be, so the owner's word adds nothing until a
real tradeoff arises, and the calls table keeps every judgment in
front of the owner afterward.

## Alternatives

- A run kind of its own, like a documentation sprint, with its own
  folder, stop check, ledger kind, lint window, and archive step: each
  duplicates what a sprint already has.
- A sprint the owner plans with `/plan-sprint`: the owner plans upkeep
  the guidance already decides, and nothing in planning takes in a
  goal that changes no story.
- Fold the work into true-up: true-up becomes an act that drives
  work, so a true-up the owner runs for suite upkeep starts agents
  that rewrite the project's tests.
