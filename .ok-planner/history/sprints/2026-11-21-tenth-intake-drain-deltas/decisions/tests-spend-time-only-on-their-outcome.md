---
decision: tests-spend-time-only-on-their-outcome
---

# A test spends time only on proving its outcome

## Choice

The suite keeps a testing standard beside its events and writing
standards. The always-loaded rules carry its condensed copy in their
Tests section, and the test-writing, verify, and speed prompts
cite it. Its principle: a test spends time only on proving its
outcome. The standard speaks in three units: a test, the setup group
it runs in (see also: setup-groups-share-one-setup), and the stack the
group runs on (see also: test-stack-budgeted-as-one-resource).

A test's verdict never waits on elapsed time. A test waits on an event
the product emits, a time control that forces the event, or a clock
the test moves (see also: every-timer-has-a-time-control). The product
takes its clock from outside and emits the events a test waits on.

The standard names the other ways a test wastes time, and the test
plan's review, the test verifier, and the speed reviewer read for
each:

- A costlier reach than the outcome needs. An outcome inside one
  service is tested through that service's own entry point, its
  command, its route, or its exported function, with its clock
  injected. An outcome that crosses services
  is tested on a test stack. Only an outcome about bringing
  up a deployment brings one up. A cheaper reach drops the services
  the outcome does not cross, and fakes none it checks.
- Setup a test repeats that a setup group could share safely, such as
  a sign-in or a stack per test, or, where the project has a seed,
  data the test only reads that the seed could hold (see also:
  seed-recommended-never-required).
- A lock held where a cheaper design keeps the test or its setup group
  isolated, or a lock declared on a group's setup that only one of its
  tests needs, which belongs on that test (see also:
  tests-isolated-unless-declared).
- Work the outcome does not need, such as extra devices, records, or
  steps.

Every pass of the test process looks for speed: the test plan groups
its tests and its review reads the plan, the test verifier reads each
written test, the speed reviewer reads what the ranking puts first,
and the budget planner sets the stack count. When a reader reads a
written test for these wastes is a decision of its own (see also:
speed-read-at-three-points).

## Rationale

Each named waste is a finding a reader can confirm. On one project
the first test plan held 505 tests, 224 of them told to poll or wait
under a deadline and about 434 sent through the full stack. Its suite
took three and a half hours per round, and tests on an injected clock
ran eight in four seconds. Each pass that plans, writes, reads, or
sizes the tests can remove a waste, so each pass looks for one. The
wait rules bind product code as much as tests, and only the
always-loaded rules reach the agents that write product code.

## Alternatives

- A mechanical scan of each test for sleeps and deadline reads:
  patterns per language, and false hits on sleeps against a fake
  clock.
- The wait rules in the test-writing prompts alone: the rules that
  bind product code reach no agent that writes it.
- Speed read only after a test is written: a plan that leaves apart
  tests that could share a setup, or a budget with one stack where a
  lock keeps workers idle, waits for a reader to find it in a round.
