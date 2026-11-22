---
decision: tests-set-up-their-own-starting-state
---

# Each test starts from state it or its setup group sets up

## Choice

Each setup group's setup builds the starting state its tests share,
and each test sets up the rest of the starting state it needs. A test
relies on no earlier test, one of its own setup group included, to
leave the system clean. It reads what its group's setup built, and
changes only what it creates itself, so no later test reads what it
changed. A test that must change what the group's setup built takes a
setup group of its own (see also: setup-groups-share-one-setup). A
setup that sets up shared state declares that state's lock exclusive,
and the setup group holds it to its teardown; a test that sets up
shared state declares the lock exclusive, and holds it while it runs
(see also: tests-isolated-unless-declared). How a test and its group
remove what they create, and how a test checks a shared outcome, are
decisions of their own (see also: tests-remove-what-they-create,
shared-outcomes-checked-for-a-new-instance).

## Rationale

Tests run in a new order every round, the tests of each setup group
included (see also: tests-run-in-a-new-random-order), so a test that
relies on an earlier one to leave the system clean passes in one order
and fails in the next. A test that changed what its group's setup
built would hand the test after it a state the setup did not build, so
that test would fail in one order and pass in the next. Setup under an
exclusive lock keeps every other holder of the lock from changing the
state between the setup and the check.

## Alternatives

- Reset the whole stack between tests: every test pays a reset, and no
  two tests run side by side.
- Run the tests in a fixed order, each starting from what the one
  before it left: a race hides in the same order every round, and one
  failure fails every test after it.
