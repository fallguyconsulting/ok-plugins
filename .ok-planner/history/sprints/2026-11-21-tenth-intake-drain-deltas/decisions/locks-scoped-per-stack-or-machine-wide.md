---
decision: locks-scoped-per-stack-or-machine-wide
---

# A lock binds within its stack unless the lock list makes it machine-wide

## Choice

Each lock name in the project's lock list has a scope: per stack, by
default, or machine-wide (see also: locks-named-from-a-project-list).
A per-stack lock binds only within its stack. Each test stack is a
deployment of its own, so each shared thing a per-stack lock names,
such as a notice the whole deployment shows, exists once on each
stack, and two holders of the name on different stacks may run at the
same time. A machine-wide lock binds across every stack on the
machine: it guards a resource every stack uses, such as one account at
an outside service. Counted limits, such as one sign-in per user or a
cap on fleet members, stay in the budget (see also:
test-stack-budgeted-as-one-resource), and host ports stay with the
port registry (see also: ports-leased-from-a-project-range). The
round's lock check compares the holders of a lock within its scope
(see also: rounds-checked-against-the-locks), and each run takes each
lock in its scope (see also: runs-lock-what-their-tests-declare).

## Rationale

A notice one stack shows, or a service one stack stops, is a thing
no test on another stack can see. A lock that bound across stacks
would keep apart tests that cannot disturb each other. On one
project, 71 tests that stop or break a service held one lock
exclusive, and ran one at a time for 8.7 minutes of a 16.2-minute
round while 7 of 8 workers sat idle. A lock scoped to its stack lets a
second stack run a second holder at the same time. Stacks that run
side by side already keep apart their ports and their resources (see
also: story:concurrent-stacks-without-port-collisions). One outside
account that every stack calls is still one thing, so a test that
checks it on one stack can be disturbed by a test on another, and a
machine-wide lock keeps those two apart. A count of slots, or a port,
is not a thing a test checks: the budget hands out a counted limit,
and the port registry leases a port. Per stack as the default keeps
the common case, a thing inside one deployment, free of a choice on
every new name. A scope named apart from the mode keeps `shared` for
one meaning, the mode.

## Alternatives

- Every lock binds across every stack of the round: the holders of one
  exclusive lock run one at a time however many stacks run, and the
  lock check fails a round that splits them over two stacks.
- Every lock binds within its stack, and a resource every stack uses
  goes to the budget as a limit: a test that checks one outside
  account runs beside a test on another stack that changes it.
- Each lock declaration names its scope where a test declares it: one
  thing takes two scopes from two declarations, and the lock check
  cannot say which binds.
