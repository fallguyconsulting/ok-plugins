---
decision: live-sprints-brought-current-on-true-up
---

# True-up refuses while a run is mid-run, and brings every sprint and documentation sprint not yet archived current

## Choice

True-up refuses to run while a sprint or a documentation sprint is
mid-run. A run is mid-run from the moment its execution writes the
base file beside it until the run is done: a sprint once its
certification passed, as its certified mark or the certification's
return block in its completion report shows, and a documentation
sprint once the closed-record ledger lists its close. A stopped run
keeps its base file and is still mid-run. While a run is mid-run,
true-up writes nothing, names each such sprint, and tells the owner
to true up once the run is done. True-up reads the closed-record
ledger before every mode that writes. Where the ledger holds a line
true-up cannot read, every such mode refuses, writes nothing, and
names the line, so the owner can repair it. When to true up is otherwise the
owner's choice, and a sprint that is done but not yet archived is
brought current like any other.

Where no run is mid-run, true-up brings each sprint and documentation
sprint not yet archived to the structure and boilerplate the carried
release reads, and leaves the rest of it as written. In a sprint, it
brings the retired boilerplate current, line for line. In a
documentation sprint, it brings the plan's shape current, such as
filling a field the carried tools require from the project's
configuration. Each change to the shape of either ships with the
true-up step that brings an approved one forward. A test sprint an
earlier release left open is no kind the carried release runs, so
true-up moves it to the archive as it stands instead, and files one
intake issue naming it. True-up's conversion clears the test stamp of
each story the abandoned run planned, so each such story returns as
untested or stale, and planning offers it where `testing.enabled` is
`on` and `testing.offers` lists that kind (see also:
testing-runs-inside-the-sprint, scenario-list-written-at-the-archive-step).

## Rationale

A sprint or documentation sprint not yet archived is the one record an
executor still acts on, and its boilerplate and plan shape are what
the carried tools read; a line naming a retired path, or a plan
missing a field the tools now require, sends the executor to
something that no longer works. Bringing an approved run that has not
started current changes no work the owner approved. A run that has
started holds more than its sprint: it writes its own prompts once,
at its start, and true-up leaves a run's own files as written. A
true-up mid-run that changes how tests declare what they share leaves
the run following the earlier prompts beside tools that read the new
form. Refusing while a run is mid-run keeps each run on one release from
its base to its certification, and the base file is the mark every
run already writes. A run that is done writes nothing more but its
archive, so true-up may bring it current, and true-up still closes the
test-edit window of a sprint an earlier release certified and left
unarchived (see also: earlier-release-windows-closed-without-a-verdict). A test sprint left
open has no executor in the carried release. Archiving it as it
stands keeps its record whole, the intake issue puts the unfinished
run in front of the owner, and the untested and stale offers bring its
unwritten work back through the sprints the owner already runs. The
suite writes the closed-record ledger itself, so a line true-up cannot
read is a fault it stops on rather than runs past: one refusal rule,
checked before any write, holds every mode to one promise, that
true-up never acts over a ledger it cannot read, and the refusal
names the line to repair.

## Alternatives

- Leave approved sprints as written: a sprint planned under an earlier
  release runs retired steps, and a documentation sprint's plan fails
  the carried tools.
- Ask the owner per sprint: a question every migrated project meets on
  its first true-up.
- Bring every run not yet archived current, a run in flight included,
  and rebuild each live run's prompts: true-up must know every file
  each kind of run writes, and a run's earlier tasks still ran under
  the earlier prompts.
- True up mid-run and leave the run's files as written: the run
  follows prompts the carried tools no longer read.
- Refuse until the archive step moves the base file: a sprint that is
  done waits on its archive for a true-up, and true-up can no longer
  close the window of a sprint an earlier release certified.
- Read the ledger only where a documentation sprint's base file
  stands, and refuse only then: a bad line surfaces later, at
  whichever step next reads the ledger, such as the archive step.
- Run an open test sprint to its end under the retired boilerplate:
  the carried release keeps tools and prompts alive for one record.
- Convert an open test sprint into a sprint: its plan was approved
  without the sprint's deltas and work items, so the conversion writes
  approved intent the owner never saw.
