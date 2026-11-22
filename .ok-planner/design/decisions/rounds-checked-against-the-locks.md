---
decision: rounds-checked-against-the-locks
---

# Each round is checked against the locks its setup groups and tests hold, and against one worker per setup group

## Choice

After each round, the tests tool checks every pair of lock holders
that ran at the same time against their locks. A setup group holds the
locks its setup and teardown declare over the group's span, and a test
holds the locks it declares over the test's own span (see also:
tests-isolated-unless-declared). A pair from two setup groups that
held one lock name, at least one of the two exclusive, is a lock
breach, and fails the round. The tool compares a pair that holds a
per-stack lock only where both ran on one stack, and a pair that holds
a machine-wide lock on any stacks (see also:
locks-scoped-per-stack-or-machine-wide). A group's span runs from the
earliest start to the latest end among its tests.

The same check reads each setup group of two or more tests on its
own, whether or not the group holds a lock. Two tests of one setup
group that ran at the same time are a setup group breach, and fail
the round: the suite command runs a group on one worker of its stack,
its tests one after another (see also: setup-groups-share-one-setup).
A test support task of the test stages changes how the suite command
starts the groups and tests, for either breach.

The tool takes each test's start and end from its result line, as the
suite command's own clock reads them (see also:
project-owns-its-suite-command), and, for a line that carries neither,
takes the test's start as the line's arrival less its seconds and its
end as that arrival. It compares a pair on one clock: the command's,
where every line of both holders carries both, and arrival otherwise.
It takes each group's stack from its lines.

## Rationale

The suite command starts each group and each test, so only its results
show whether it kept apart two holders of one lock, or ran one group's
tests one after another. The check reads the times the results
already carry, so a suite command that runs a forbidden pair fails the
round that ran it, where the pair would otherwise show as a flaky test
far from its cause. Each lock binds over the span its holder holds it,
so the check compares a group's lock over the group's span and a
test's lock over the test's span. A per-stack lock binds only within
its stack, so two holders on different stacks breach nothing, and a
machine-wide lock binds across them, so the check compares its
holders wherever they ran. A suite command that spreads one group's
tests over several workers builds the group's setup more than once, or
runs its tests side by side on one copy of it, and either way the
group's tests fail at random. Such a group holds no lock the lock check
reads, so only a check of the group's own tests finds it. A start and
an end the command reads from one clock compare two holders on that
clock alone. A start taken as a line's arrival less its seconds
subtracts a time on the command's clock from a time on the tool's: on
one project a runner that wrote a file's result lines together as the
file ended, and overlaps of a few milliseconds, failed two rounds in
which every test passed.

## Alternatives

- Trust the suite command to honor the locks and the setup groups,
  with no check: a breach shows only as a test that fails now and
  then.
- Check only the groups that hold a lock: a group with no lock that
  runs on several workers goes unchecked, and its tests fail at random.
- Compare every pair that overlapped, whatever its stack and its
  lock's scope: a round that runs one per-stack lock's exclusive
  holders on two stacks at once fails though no stack ran two of them
  together.
- Compare every lock over its group's whole span, a test's lock
  included: a test's lock reads as held while the test's siblings run,
  and the check fails a round that kept every pair apart.
- Take every start as a line's arrival less its seconds: a runner that
  writes its lines late, or a few milliseconds of noise, fails a round
  in which every test passed.
- A tolerance of a set number of seconds on each pair: the check bends
  to fit the noise, and passes a real overlap shorter than the
  tolerance.
