# Refactor-ops — Design Sketch

**Date:** 2026-11-21
**Status:** Sketch (not a sprint; not authorization to build)

## Idea

A new ok-planner verb, working name `/refactor-ops`, brings a project's
test and ops machinery current with the guidance the suite carries,
without changing what the product does, and then certifies that
everything still works. True-up refreshes the suite's own files, but
it never touches the files a project owns, so a release that changes
the testing guidance leaves each project's tests, test support, suite
command, and stack tooling in the old form. Today nothing brings them
current as a whole. `/plan-sprint` re-plans only stories a sprint's
work changes, adds, or the owner takes from an offer. Widen adds only
`new` and `gap` items, and leaves each recorded scenario as recorded.
A speed send-back cannot form a setup group, because a test task never
joins one: the plan forms them. A sprint whose only goal is a regroup
gives `tests groups` no story to plan whole, so it plans nothing. The
owner should not have to plan this upkeep. The verb runs on its own,
does nothing where the guidance has not changed, and does up to a full
refactor where it has.

## Shape

### The verb

- An automated verb, like `/discover-design`: it runs end to end and
  asks the owner nothing. Where it meets a real tradeoff, it files a
  judgment issue for `/plan-sprint` and goes on with the rest.
- A family verb, never part of `/ok`. The front door never runs a
  work-driving verb and edits no file itself, and true-up writes only
  suite-owned files. This verb changes project-owned files and runs
  agents and certification.
- `/ok`'s report recommends it in one line wherever a machinery stamp
  is behind the carried guidance: "the machinery is behind the
  guidance since v<n>; run /refactor-ops". True-up files no issue per
  guidance change; the recommendation stays true until the verb runs.

### The machinery stamp

- One stamp per area: the suite version and a digest of that area's
  guidance files.
- A stamp that matches the carried guidance means nothing to do: the
  verb says so in one line and stops.
- A stamp that does not match scopes the run to what the changed
  guidance calls for, from one prompt's change up to a regroup of the
  whole test plan into setup groups and stacks.
- The run writes the new stamp at its close, after certification
  passes, the way `docs stamp` writes a docspec's stamp after a
  documentation sprint.
- Tests are the first area. Documentation joins as a second area
  later, and the docspec stamps `/plan-docs` keeps fold into the same
  mechanism.

```
carried guidance ──digest──► compare ◄── machinery stamp (per area)
                                │
                 match ─────────┴───────── differ
                   │                          │
           "nothing to do"          plan the changed guidance's work
                                              │
                                   build → test stages → certification
                                              │
                                     write the new stamp
```

### The test area's scope

The stamp covers this guidance, all suite-owned:

- `.ok-planner/docs/testing.md`, the testing standard;
- `.ok-planner/docs/stack-helpers.md`, the stack helpers' reference;
- the suite command contract `.ok-planner/bin/tests` writes and reads:
  the tests list and the result line;
- the test rules in the vendored skills: the test planning procedure,
  the planner prompts, the test stage prompts, and the shared test
  rules.

The verb may change this machinery, all project-owned:

- test files and test support, at the paths `tests` in
  `.ok-planner/config.json` names;
- the scenario list and the budget, only through
  `.ok-planner/bin/tests`;
- `testing.run`, `testing.setup`, and the files each runs;
- the stack tooling: the `stack` key, the files it runs, and the stack
  lines in `.ok-planner/review/project.md`;
- configuration only the test stack reads, such as its memory and pool
  sizes.

It never changes product code, save the testability changes below, the
design corpus, the coding standards, the docspecs, the surface intent,
or documentation. Certification fails the run where a changed path
falls outside the machinery set and the testability changes.

### Testability changes

Some test optimizations need the product to support them. A
testability change is a product change that exists only so tests prove
an outcome more cheaply, and changes no outcome a user sees. The verb
builds these, as test planning already files a build task for each
time control its plan finds the product lacks, and as a `perf:` fixer
already changes the product for a product-slow verdict:

- a time control behind its gate setting (coding rule 11); a gated
  element stays internal under the surface rules;
- an event at the site that settles a promised outcome (rule 12),
  unless the surface intent makes events public;
- a service's own entry point, or its clock and outside dependencies
  as explicit parameters (rule 13);
- a progress line in a long-running command (rule 15), where no public
  contract covers the command's output;
- a `perf:` fix from a product-slow verdict.

These go to `/plan-sprint` as issues instead:

- a removal action (rule 14), since it adds a public element;
- any change to a story's outcome, or to a public element's contract.

### Certification

Sprint certification closes every run. The lint's test-path window
opens at the run's base file and closes only when `review certified`
passes, so a run that edits tests needs it. Its parts:

- **Review:** completion and regression against the run's notes, each
  testability change against the release boundaries and against the
  rule that no user outcome changes, and the mechanical check that
  every changed path is machinery or a testability change.
- **The project's checks** over the changed files.
- **Drive:** every story a testability change reaches. A run with no
  testability change has no story to drive.
- **Suite:** whole-suite rounds, the lock breach and setup group breach
  checks among them, ending on a whole-suite round after the last
  change that passes.
- **Fixer routing by `reaches`:** a failing test whose `reaches` names
  a changed product file may be a product fault, and a product fixer
  takes it. Every other failing test is a fault of a test, its test
  support, or the suite command, since the product did not change
  under it, and goes to a test task or a test support task. This flips
  the standing rule "a fixer starts from the test being right" for the
  tests no product change reaches.

### Why the retired test sprint's reason does not apply

`decision:testing-runs-inside-the-sprint` retired the separate test
sprint because tests planned apart "fall behind every sprint that
changes a story's behavior". This verb changes no story, and it plans
only what the guidance changed, so no story's tests fall behind it.

## Open questions

- The name. `/refactor-ops` is a working name; `/update-ops` or
  another may read better beside `/ok`.
- What the run file looks like: a sprint-shaped document under
  `.ok-planner/sprints/` so the base file, the lint window, and
  `review certified` work unchanged, or a record kind of its own with
  its own folder, closed-record kind, and archive step.
- How the verb plans a stale stamp's work without an owner-approved
  sprint: which agent reads the guidance diff, and how it turns the
  diff into test stages and testability build tasks.
- How a regroup re-plans every story whole: a new reason for `tests
  groups`, such as `regroup`, that plans each story whole and lets a
  planner put `keep` scenarios into setup groups, and the same for
  recorded runtime scenarios.
- Whether a digest of the guidance files is the right stamp, or
  whether a wording-only change to a prompt should leave the stamp
  standing; a digest makes the verb rerun on any edit.
- Who writes the stamp the first time: true-up on a project with no
  stamp, or the verb's first run, which then treats every area as
  stale.
- Whether the speed path should form setup groups, so the gradual path
  between runs regroups slow tests too; today a speed reviewer may name
  a group no task can form.
- Whether `testing.enabled` `frozen` or `off` runs the test area at
  all, and what it does there.
- Where the testability-change bounds live: a decision, the sprint
  catalog, or the accept list.
- The corpus deltas the verb needs: a new story, decisions for the
  stamp, the scope, the testability class, and the fixer routing, and
  amendments to the true-up concept's boundary and to
  `decision:testing-runs-inside-the-sprint`.

## Risks / unknowns

- A full refactor across a large suite is a long run. A failure late
  in it leaves much staged and uncertified work, so the run needs to
  resume from its base and task record as a sprint does.
- Routing by `reaches` depends on result lines that carry `reaches`.
  Under `testing.reaches` `none`, every failing test has no `reaches`,
  and the verb cannot tell a product fault from a test fault.
- "Changes no outcome a user sees" is a judgment for an event or a
  progress line. A review may disagree with the builder, and the run
  then files an issue mid-run.
- A testability change still changes product code with no owner
  sign-off. A project whose release boundaries are strict may want the
  owner's word first.
- The stamp's digest covers suite-owned files true-up rewrites. A
  project that edits a vendored copy by hand would see the stamp go
  stale, or stay current, for the wrong reason.

## What this is not

- Not a documentation run: documentation joins as a later area.
- Not a story-driven test sprint: it plans no new outcome and adds no
  scenario for a story's promise.
- Not part of true-up or `/ok`: the front door only recommends it.
- Not a way to change the product's behavior: anything outside the
  testability class goes to `/plan-sprint`.
