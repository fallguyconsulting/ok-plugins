---
decision: runs-lock-what-their-tests-declare
---

# Each run of the tests tool locks what its setup groups and tests declare

## Choice

Before setup and the suite command start, each run of the tests tool
takes each lock its setup groups and its tests declare, in name order,
and holds it until the run ends (see also:
tests-isolated-unless-declared). It takes a per-stack lock on each
stack it places a holder of the name on, and a machine-wide lock once
for the machine (see also: locks-scoped-per-stack-or-machine-wide,
setup-groups-placed-before-the-run). It takes a name exclusive where
one of the run's holders in that scope holds the name exclusive, and
shared where every such holder holds it shared. A whole-suite round
takes every lock its groups and tests declare, and a run whose groups
and tests declare no lock takes none. A run that needs a lock another
run holds in the same scope waits for it, and prints one line naming
that run, the stack or the machine, and the lock it waits on.

## Rationale

The suite command sees only its own run's groups and tests, so two
runs at once, such as a fixer's rerun beside another's, would
otherwise run side by side two holders of one lock, one of them
exclusive. A run's lock takes the strongest mode any of its holders in
that scope holds, so two runs never run side by side a pair that one
run would keep apart. A per-stack lock a run takes on one stack leaves
every other stack free, and a machine-wide lock binds wherever its
holders run, so a run takes it once for the machine. A run whose
groups and tests declare no lock can disturb no other, so it waits on
nothing. A line that names what a run waits on tells its caller why
the run has not started.

## Alternatives

- Refuse a run that needs a lock another run holds: a rerun that could
  wait a few minutes fails instead.
- One lock for every run of the suite: a rerun of isolated tests waits
  on a round it cannot disturb.
- Every lock taken once for the machine, whatever its scope: a fixer's
  rerun on one stack waits on a holder on another stack that cannot
  disturb it.
- No lock across runs: a fixer's rerun runs beside a round whose
  holders hold the same lock exclusive.
