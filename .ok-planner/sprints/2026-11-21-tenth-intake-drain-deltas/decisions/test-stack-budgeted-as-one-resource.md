---
decision: test-stack-budgeted-as-one-resource
---

# The test plan budgets the test stacks as one resource

## Choice

The test plan budgets the test stacks as one resource the whole suite
spends. The budget names how many test stacks run at once, and for
each stack the command that starts it, its workers, and the sizing
its configuration gives for that many workers: memory, connection
pools, and deployment-wide limits. Each stack is a deployment of its
own, and a per-stack lock binds only within its stack (see also:
locks-scoped-per-stack-or-machine-wide). For each deployment-wide limit the
tests meet, such as one sign-in per user or a cap on fleet members,
the budget says whether each stack's configuration raises it, the
stack's workers split it, or a lease hands it out. The budget planner
sets the stack count from the ranking's lower bound on a round's wall
time (see also: ranking-charges-each-test-its-wall-time-cost) and from
the memory and start each stack costs.

A preflight before the sprint's first test task checks that the
budget's stacks run at once with what each needs, and checks the
suite command's contracts (see also:
suite-contracts-checked-before-a-round). A machine runs the preflight
in a sprint that changes the budget, and in a sprint whose recorded
budget no preflight has passed on that machine. A preflight pass
counts only on the machine that ran it, and the machine records it
outside the committed tree, so each machine runs one preflight per
budget before it skips one. The budget's stacks and workers are the
counts every machine starts from, and one machine's own counts are a
decision of their own (see also: workers-sized-per-machine).

## Rationale

On one project, eight workers on one shared stack failed 179 of 456
tests: services ran out of memory, a connection pool ran dry, and
deployment-wide limits refused parallel work. A budget that sizes each
stack for its workers, and names how the suite meets each limit, puts
those failures in the plan instead of the first round. A second stack
runs a second holder of one per-stack exclusive lock at the same time
(see also:
locks-scoped-per-stack-or-machine-wide), and on one project would cut a
16.2-minute round to about 9 minutes. The stack count trades that time
against each stack's memory and start, so the budget planner reads
both.

A preflight that starts the stacks with the budget's sizing finds a
shortfall at a cost of minutes, before a whole-suite round meets it. A
shortfall belongs to one machine: its memory, and what its owner runs
beside the stacks. A pass on one machine shows nothing about another,
and each machine already keeps its own fit on that machine (see also:
workers-sized-per-machine). The cost: every machine, fresh clone, and
cleaned cache pays one preflight, minutes long, per budget.

## Alternatives

- Size the stack by hand, outside the plan: a sprint that adds tests
  meets a dry pool or a refused limit in its first round.
- One stack per worker: each worker pays a stack's memory and start.
- One shared stack, with a lock that names a stack of its own for the
  tests that hold it exclusive: a second lock dialect beside the
  first, and each family of tests named by hand.
- One budgeted stack, with the project's suite command running more
  stacks inside it: the lock check fails each round in which holders
  of one lock overlap on two stacks.
- Leave each limit to the tests that meet it: tests on several workers
  race for one sign-in or one fleet slot.
- A preflight pass on any machine counts for every machine: a machine
  that never ran the stacks under the budget skips its preflight and
  meets its shortfall in a round.
- A preflight in every sprint that names a test stack: minutes in
  every sprint on a budget the machine already passed.
