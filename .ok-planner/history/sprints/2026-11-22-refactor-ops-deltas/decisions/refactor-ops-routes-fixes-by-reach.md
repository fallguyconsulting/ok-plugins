---
decision: refactor-ops-routes-fixes-by-reach
---

# A refactor-ops run's certification routes each failing test by its reach

## Choice

In a refactor-ops run's certification (see also:
refactor-ops-runs-as-a-generated-sprint), a failing test whose
`reaches` names a product file a testability change changed may show a
product fault, and a fixer takes it as in any sprint (see also:
test-loop-fixes-code-never-tests). Every other failing test shows a
fault in a test, its test support, or the suite command, since the
product did not change under it: it goes to a test task or a test
support task, and no product fixer takes it.

## Rationale

A fixer starts from the test being right because a sprint changes the
product and keeps its tests' promises. A refactor-ops run inverts
that: it changes the tests and the tooling and leaves the product as
the base left it, save its testability changes. A test that passed at
the base and fails now, with no changed product file in its reach,
fails for something the run changed in the machinery, and a product
fixer would hunt a fault the product does not have.

## Alternatives

- Route every failure to a product fixer, as in any sprint: each
  fixer hunts a product fault that is not there, and its verifier
  sends it back.
- Route every failure to a test task: a fault a testability change
  put in the product goes to a task that may not change the product.
