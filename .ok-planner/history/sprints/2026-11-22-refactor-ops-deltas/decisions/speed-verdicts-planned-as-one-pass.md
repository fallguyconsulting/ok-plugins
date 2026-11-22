---
decision: speed-verdicts-planned-as-one-pass
---

# One speed planner reads a pass's verdicts together, and the writing runs per setup group

## Choice

Each speed reader ends with one verdict word, `accepted`, `sent-back`,
or `product-slow`, which the tests tool reads (see also:
speed-read-at-three-points, speed-acceptance-outlives-support-changes),
and a note in its own words: what it saw, and what might make the test
or its setup group cheaper. A `product-slow` verdict goes to a product
fixer. Every `sent-back` verdict of a pass goes to one speed
planner, which reads the pass's notes together with the setup groups
the plan records. It decides what to act on: a rewrite of one test, a
group formed, a test moved between groups, a group split, or nothing.
It writes each change into the plan under the setup group rule (see
also: setup-groups-share-one-setup), and the plan-wide review checks
it. One write task then takes each changed group whole, its setup file
and every member test that must change, and the test verifier reads
the group whole after it.

## Rationale

Readers run side by side, each on one test or one group, so none sees
the suite whole. Two readers can each propose a group for one shared
setup, or move one test two ways, and a test task that writes one
test cannot check the other members of the group it joins. A planner
that reads every note of the pass sees the whole, and the setup group
rule and the plan-wide review already judge group membership. A note
in the reader's own words carries what it saw, and the verdict word
carries what the tools read. A group's setup and its tests written in
one task cannot drift apart.

## Alternatives

- Each send-back goes straight to a test task, as a fix inside one
  test: a cheaper form that crosses tests, such as a shared setup, has
  no task that can make it.
- Readers record a typed move for the write stage to apply: two
  readers' moves can conflict, and nothing reads them together.
- Writing per story, as other test tasks are chunked: a group whose
  members span stories changes in several tasks at once.
