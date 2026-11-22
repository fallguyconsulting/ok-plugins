---
decision: true-up-prose-flags-judged-by-the-agent
---

# The agent judges each line of project prose true-up flags by a word match

## Choice

True-up sorts the checks it runs on the project's own files into two
classes. A check that finds a retired suite path or a retired
configuration key keeps forcing a change: true-up rewrites the path or
the key itself where it can, and asks for a reword where it cannot
(see also: whole-file-ownership). A check that flags a line of the
project's prose by a word match, such as a drive line in the review
facts that names a retired command's words, is a hint. The agent
running the front door reads each flagged line in its file and
answers one of two ways, without asking the owner: a reword, or an
answer that the line stands. The front door's report names each
answer. Both answers pass through true-up, which stays the one writer of the
project's files. True-up records each line that stands, keyed to the
line's text, in a committed record in the estate, and flags that line
again only once its text changes.

## Rationale

A word match cannot tell a stale line from a correct one that uses
the same words; on one project true-up flagged a correct drive line
because it named a stack list, and the only answers were to reword a
correct sentence to dodge the match or to decline and meet the same
question on every true-up. The owner trues up so that upgrading the
suite costs no work they wrote (see also: story:true-up-project-estate),
and the agent
that reads the whole line can judge what the match cannot, as the
reasoning against a prose lint says of phrase lists (see also:
steering-over-prose-lint). A retired path or key names the suite's own
layout and needs no judgment, so those checks keep forcing a change.
Keeping true-up the one writer keeps the one go-ahead and the back-out
on abort whole (see also: true-up-asks-once-before-destructive-steps).
A record keyed to the line's text stops the question for good while
the line stands, and asks again once a person edits it. A committed
record stops the question on every clone and every machine.

## Alternatives

- The agent owns every judgment and writes project text itself, with
  true-up keeping only the mechanical steps: an agent's write escapes
  the back-out that restores only answers true-up wrote.
- Let every input question take an answer that the flagged text
  stands: a standing answer then keeps a retired suite path that names
  a file no longer there.
- Keep forcing a change on every flagged line, and widen each
  pattern's exceptions as false hits turn up: each project's false hit
  waits on a suite release, and the list never settles.
- Record a standing line on each machine, outside the committed tree:
  every clone and every machine meets the same question again.
