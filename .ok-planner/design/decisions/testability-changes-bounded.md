---
decision: testability-changes-bounded
---

# A testability change is a product change bounded to what a test needs and no user sees

## Choice

`/refactor-ops` changes no product file but by a testability change: a
product change that exists only so a test proves an outcome more
cheaply, and that changes no outcome a user sees. A testability change
is one of these:

- a time control behind its gate setting, which keeps it internal to
  the public surface (see also: surface-intent);
- an event at the site that settles a promised outcome, where the
  surface intent makes no event public;
- a service's own entry point, or its clock and its outside
  dependencies taken as explicit parameters;
- a progress line in a long-running command, where no public contract
  covers the command's output;
- a fix for a product-slow speed verdict.

A removal action for a created record adds a public element, and any
change to a story's outcome or to a public element's contract changes
what the product does, so the run files each as an issue for
`/plan-sprint` instead.

## Rationale

Some test optimizations need the product to support them: a test that
waits out a timer needs a time control, and a test that proves an
outcome only through private state needs an event. Execution already
builds a time control a test plan finds missing, and a product-slow
verdict already sends a fixer to the product, so the class names what
the suite already does and bounds it. Each form changes no outcome a
user sees, so the run changes what a test can see without changing
what a user meets.

## Alternatives

- No product change: each optimization that needs the product waits
  for a sprint the owner plans, and the run leaves its tests slow.
- Any product change a test would benefit from: the run changes the
  product with no owner sign-off.
