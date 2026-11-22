---
decision: failed-speed-rewrite-returns-to-its-last-passing-version
---

# A failed speed rewrite returns to its last passing version

## Choice

A speed send-back settles when the verifier accepts the rewrite. A
speed rewrite that fails returns to its last passing version, and its
send-back stays open for the next sprint to take up (see also:
speed-read-at-three-points). A carried send-back stays open while its
test's file, or its setup group's setup file, stands as the reader
read it, and ends when that file changes.

## Rationale

A failed rewrite that returns to its last passing version leaves the
test as fast as it was and passing, so speed work never costs a sprint
an extra whole-suite round. A speed walk that reruns the whole suite
after every batch until a batch comes back clean pays one round per
batch. The open send-back carries the waste the reader found to the
next sprint's speed read. A send-back and an acceptance are both
verdicts a reader gives on a test's or a group's code, and an acceptance ends when the accepted file
changes, because a changed file holds a version no reader judged (see
also: speed-acceptance-outlives-support-changes). The same reason ends
a send-back. The finding is not lost: a rewritten test that stays
slow holds no acceptance at its new file, so the ranking can send it
to a reader again (see also: story:suite-gets-faster-over-time).

## Alternatives

- A speed walk at the end of sprint certification, batch by batch
  until a batch comes back clean: each batch's rewrites cost another
  whole-suite round.
- A carried send-back stays open until a later speed verdict on its
  test or setup group, whatever its file becomes: the next brief may
  quote a waste in code that no longer holds it.
