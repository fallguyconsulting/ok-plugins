---
decision: owner-approves-corpus-edits-outside-a-sprint
---

# The owner approves corpus edits made outside a sprint, and a record keeps each approval

## Choice

Outside a sprint, an agent building a feature that bears on the design
corpus drafts the corpus edits before it writes code, and shows them to
the owner. The owner approves, changes, or declines each edit. An
approved edit is written at once, and the freeform record keeps one
entry per approval: the date, the request in one sentence, each corpus
file the edit wrote, and that file's git blob id after the edit. A
declined edit is not written. The route covers the design corpus alone:
the coding standards, the docspecs, and the surface intent change only
through a sprint. An always-loaded rule governs the route, and no
command starts or ends it (see also: freeform-work).

## Rationale

Reconcile already accepts a direct corpus edit as corpus catches up, so
forbidding the edit only delays the corpus and adds no check. Asking the
owner while the feature is built keeps the owner's approval behind every
commitment and keeps the corpus current while the code lands. The record
lets the next Reconcile pass over an edit the owner already approved
instead of asking again. A feature states its promises in the design
corpus; the coding standards, the docspecs, and the surface intent bind
every later change, and a sprint's sign-off review reads them, so they
keep the one route. A rule rather than a command keeps freeform work as
cheap as any session.

## Alternatives

- Corpus edits only through an approved sprint — the corpus falls behind every feature built outside a sprint until the next Reconcile.
- The agent edits the corpus with no owner review — fast, and a commitment lands that the owner never saw.
- A command that starts and ends freeform work — explicit, and one more ceremony for work meant to be quick.
- No record — Reconcile asks the owner again about each edit already approved.

