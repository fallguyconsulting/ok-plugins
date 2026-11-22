---
decision: tests-remove-what-they-create
---

# Each test and each setup group removes the records it creates in its teardown

## Choice

A test removes the records it creates in its teardown, and a setup
group's teardown removes the records the group's setup creates, each
through the product's removal action (see also:
tests-set-up-their-own-starting-state, setup-groups-share-one-setup).

## Rationale

Removing what a test creates, through the action a user has for it,
leaves the next test a clean start, and the leftover counts catch what
a teardown misses (see also: leftovers-counted-around-each-round). A
group's teardown runs once, after the group's last test, so what the
group's setup built stands for every test of the group and is gone
before the next group starts on its worker.

## Alternatives

- Remove what the tests create once, after the round: a test meets the
  records of every test before it, and a leak shows only at the
  round's end.
