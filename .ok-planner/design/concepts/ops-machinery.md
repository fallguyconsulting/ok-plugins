---
concept: ops-machinery
aliases:
  - machinery
---

# Ops machinery

## What it is

Ops machinery is the part of a project that runs and checks the
product without being the product: its tests, and the tooling and
configuration that exist only to run and check the product. A user of
the product never meets it. A change to it changes how the product is
checked, never what the product does.

## Purpose

Naming the machinery as its own part lets the suite bring a project's
checking up to new guidance without touching the product, and lets a
reviewer tell from a changed path alone whether a change could reach a
user.

## Boundaries

Ops machinery is project-owned, never suite-owned: the guidance that
says how it should look is the suite's (see also: true-up,
materialized-artifact). The product's own code, configuration, and
public surface are not machinery, even where a change to them exists
only to make a test cheaper (see also: surface-intent). Outside them,
a passage that exists only to run or check the product is machinery,
even where it stands in a file that is not. The design corpus, the
coding standards, the docspecs, and documentation are not machinery
(see also: design-corpus, docspec). The project's checks that review
runs read are not machinery either: they check the code's shape, not
the product's behavior.
