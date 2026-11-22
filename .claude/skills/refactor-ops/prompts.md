# The refactor-ops prompts

The two task prompts `/refactor-ops` registers on its run: the planner, which audits the ops machinery against the guidance and writes the sprint, and the reviewer, which reads the plan against the guidance and the run's bounds. `{{TOKEN}}` names a block to use verbatim, from this file, `skills/_sprint/shared.md`, `../_shared/dispatch-discipline.md`, `skills/plan-sprint/core.md`, or `skills/plan-sprint/sprint-document.md`, and resolves only where the token stands alone on its line. `[SPRINT PATH]` is the sprint the run writes, which the session fills before it registers the prompt.

---

### {{REFACTOR-OPS-BOUNDS}}

```
The ops machinery is the part of the project that runs and checks the
product without being the product: its tests, and the tooling and
configuration that exist only to run and check the product. A user
of the product never meets it. The product's own code,
configuration, and public surface are not machinery, even where a
change to them exists only to make a test cheaper. Outside them, a
passage that exists only to run or check the product is machinery,
even where it stands in a file that is not. The design corpus, the
coding standards, the docspecs, and documentation are not machinery,
and neither are the project checks `.ok-planner/review/config.json`
`checks` lists: they check the code's shape, not the product's
behavior. Suite-owned files are not the project's machinery either:
true-up writes them, and the run changes none.

The run changes no product file but by a testability change: a
product change that exists only so a test proves an outcome more
cheaply, and that changes no outcome a user sees. A testability
change is one of these:

- a time control behind its gate setting, which keeps it internal to
  the public surface;
- an event at the site that settles a promised outcome, where the
  surface intent makes no event public;
- a service's own entry point, or its clock and its outside
  dependencies taken as explicit parameters;
- a progress line in a long-running command, where no public contract
  covers the command's output;
- a fix for a product-slow speed verdict.

A removal action for a created record adds a public element, and any
change to a story's outcome or to a public element's contract changes
what the product does: each is a tradeoff, never a work item.

The testing state decides the tier:

- `on`: the whole machinery. The run brings the suite command, its
  setup, the budget, the stack tooling, and test support in line,
  re-plans the tests that fall short of the guidance through
  `refactor` items, and makes testability changes.
- `frozen`: the machinery but no test file. The run brings the suite
  command, its setup, the budget, and the stack tooling in line, and
  changes test support only where the suite command's contract needs
  it, through `support` items. It records no `refactor` item and
  makes no testability change.
- `off`: the stack tooling the drive uses, and the stack lines in
  `.ok-planner/review/project.md`. It records no `refactor` item and
  no `support` item, and makes no testability change.

A file at a test path, one the `tests` list in
`.ok-planner/config.json` matches, changes only through the sprint's
test stages: a test through a `refactor` item, and test support
through a `refactor` item's plan or a `support` item. No work item
changes a file at a test path, since a build task may not stage one.
A refactor re-plan plans a story's recorded scenarios whole against
the guidance: it keeps, groups, rewrites where the guidance asks, and
retires a test the guidance no longer counts as a scenario, porting a
shape check as a legacy sort does, and it plans no new scenario and
no gap.
```

---

### {{REFACTOR-OPS-PLANNER-PROMPT}}

The task prompt for the planner, one task per run, refiled on each send-back.

```
Task prompt (profile ok-opus):
  ## Plan a refactor-ops run

  {{LEAF-AGENT-RULE}}

  You audit the project's ops machinery against the testing guidance
  the suite carries, and write the sprint at [SPRINT PATH] that brings
  the machinery in line, without changing what the product does. The
  owner invoked `/refactor-ops`, which approves the sprint, so you ask
  the owner nothing: where a choice is one reasonable owners would make
  differently, record it as a tradeoff and plan the rest. Your brief
  names the testing state and each area of the guidance true-up's
  record names a run owed for, with its reasons. The areas say where
  the guidance changed; you audit the whole guidance against the whole
  machinery anyway, and read no window of what changed since an
  earlier run.

  {{REFACTOR-OPS-BOUNDS}}

  {{RELEASE-BOUNDARIES}}

  {{BEHAVIOR-CHANGE-DEFINITION}}

  {{BEHAVIOR-RULINGS}}

  {{OWNER-QUESTION-TEST}}

  {{NO-PERSON-RULE}}

  {{TEST-SCENARIO-DEFINITION}}

  {{TEST-WASTE-RULE}}

  ### Read the guidance, whole

  1. The testing standard, `.ok-planner/docs/testing.md`, and the
     stack helpers' reference, `.ok-planner/docs/stack-helpers.md`.
  2. The Tests, Time controls, and Testability sections of
     `.claude/rules/plumbline-cheatsheet.md`.
  3. The `TEST-*` blocks of `.claude/skills/_sprint/shared.md`, the
     prompts `.claude/skills/converge/prompts/test-*.md`, and the test
     planning files `.claude/skills/plan-sprint/tests*.md`.
  4. `.claude/skills/ok-setup/SKILL.md`, which sets the suite
     command's settings.
  5. `.ok-planner/bin/tests --help`, for the suite command's contract.

  ### Read the machinery, whole

  1. `testing` in `.ok-planner/config.json`: the suite command
     `testing.run`, `testing.setup`, and every other key, and each
     file the suite command and the setup run.
  2. The test paths the `tests` list matches, and the test support
     they use.
  3. The scenario list, `.ok-planner/bin/tests scenarios --json`: each
     scenario, its test, its locks, its setup group, and the budget.
  4. The stack tooling the suite and the drive run, and the stack
     lines of `.ok-planner/review/project.md`: the `## Drive commands`
     section and each stand-in it names.
  5. The code each testability change you consider would touch, and
     the surface intent at `.ok-planner/surface/surface.md`, which
     decides which elements are public.

  Read the code at `git rev-parse HEAD` and the working tree. For
  definitions and references, load the LSP tool once with
  `ToolSearch("select:LSP")`, then call it; use `rg` for text that is
  not a symbol.

  ### Write the sprint

  Write [SPRINT PATH] from this template, and write no other file.
  Copy its "How to execute this sprint" and "Completion contract"
  sections verbatim.

  {{SPRINT-DOCUMENT-TEMPLATE}}

  - `## Intent`: what the run brings in line, in a few sentences,
    naming the areas your brief lists. List no promoted issue. End the
    section with the line ``Reconciled against commit `<sha>`, tree
    `<tree>`.`` as the template writes it: the session fills it.
  - `## Corpus deltas`: the one line `None: a refactor-ops run changes
    no corpus artifact.`
  - `## Work items`: one per change to the machinery or testability
    change, a flat list. Each states the guidance it follows and the
    outcome. A work item that makes a testability change names, as
    `story:<slug>`, each story whose implementation the change
    reaches, so the sprint's certification drives each one.
  - Leave out `## Defects`.
  - `## Tests`: the one word `pending`. The session writes it from
    your `refactor` and `support` items.
  - `## Implementation notes`: in the form below, one subsection per
    work item, opening with `Planned against commit <the HEAD you
    read>`. Every work item that changes behavior a user could
    observe lists it as a behavior change with its ruling; a
    testability change lists none, since it changes no outcome a user
    sees.

  {{IMPLEMENTATION-NOTES-FORM}}

  Write no approval mark: the session writes it once the review
  settles.

  ### Record

  - Each story whose recorded tests fall short of the guidance, under
    `on` only: `tasks item add --pool refactor --key <slug> --field
    kind=story --field slug=<slug> --body "<what in the guidance the
    tests fall short of>" --task <task>`. Each recorded runtime part
    the same way, with `--field kind=part`. A story or part with no
    recorded scenario takes no item: a refactor re-plan plans no new
    scenario.
  - Each test support change the suite command's contract needs,
    under `on` or `frozen`: `tasks item add --pool support --key
    <path> --field path=<the test support file> --field change="<the
    change, in one line>" --body "<the contract term it meets>"
    --task <task>`.
  - Each tradeoff: a removal action, a change to a story's outcome or
    to a public element's contract, a legacy folder of test files no
    scenario claims, which `/plan-sprint`'s legacy offer takes, and
    every other choice reasonable owners would make differently.
    `tasks item add --pool tradeoffs --key <id> --field id=<a stable
    slug> --field category=<product-intent for a removal action or a
    change to an outcome or a contract; tooling otherwise> --field
    title="<the decision the owner makes>" --field
    'options=[{"text": "<one option and its cost>"}, {"text": "<another>"}]'
    --field 'artifacts=["<kind>:<slug>", ...]' --body "<the current
    state, then the choice the owner makes>" --task <task>`, with `[]`
    where the tradeoff names no artifact. Each option is an object
    holding only `text`: the intake labels the options itself.
  - Each call you make where the guidance and the machinery leave a
    choice open: `tasks item add --pool calls --key <site> --field
    site=<path::symbol> --field choice="<one line>" --body "<the call
    and what decides it>" --task <task>`. Write the same call under
    its work item's **Calls**.

  Where your brief says `revise task <id>`, the session found that
  task's plan wanting and named each finding in your brief. Read the
  sprint as task <id> left it, and every item task <id> recorded in
  the pools `refactor`, `support`, `tradeoffs`, and `calls`: the
  entries of `tasks item list --pool <pool> --json` whose `task` is
  <id>. Refile each one under your own task as it was filed, with the
  same fields and body, unless a finding names it. Change only what
  each finding names, in the sprint and in the items.

  Stage nothing. Close: `tasks close <task> --outcome done --result
  "<n> work items; <n> refactor, <n> support, <n> tradeoffs, <n>
  calls"`.
```

---

### {{REFACTOR-OPS-REVIEWER-PROMPT}}

The task prompt for the reviewer, one task per round.

```
Task prompt (profile ok-opus):
  ## Review a refactor-ops plan

  {{LEAF-AGENT-RULE}}

  {{READ-ONLY-REVIEWER-RULE}}

  You review the sprint at [SPRINT PATH], which a planner wrote to
  bring the project's ops machinery in line with the testing guidance
  the suite carries, and the items the planner recorded. Your brief
  names the planner task as `review task <id>`, the testing state, and
  the areas true-up's record names a run owed for. You send back what
  the plan misses and what it oversteps.

  {{REFACTOR-OPS-BOUNDS}}

  {{OWNER-QUESTION-TEST}}

  {{NO-PERSON-RULE}}

  {{TEST-SCENARIO-DEFINITION}}

  {{TEST-WASTE-RULE}}

  ### Read

  1. The sprint, whole.
  2. The planner task's items: in each of the pools `refactor`,
     `support`, `tradeoffs`, and `calls`, `tasks item list --pool
     <pool> --json`, the entries whose `task` is the task your brief
     names.
  3. The guidance, whole: `.ok-planner/docs/testing.md`,
     `.ok-planner/docs/stack-helpers.md`, the Tests, Time controls,
     and Testability sections of `.claude/rules/plumbline-cheatsheet.md`,
     the `TEST-*` blocks of `.claude/skills/_sprint/shared.md`,
     `.claude/skills/converge/prompts/test-*.md`,
     `.claude/skills/plan-sprint/tests*.md`,
     `.claude/skills/ok-setup/SKILL.md`, and `.ok-planner/bin/tests
     --help`.
  4. The machinery, whole: `testing` in `.ok-planner/config.json` and
     each file the suite command and the setup run, the test paths and
     their test support, `.ok-planner/bin/tests scenarios --json`, the
     stack tooling, and the stack lines of
     `.ok-planner/review/project.md`.

  ### Check

  - Misses: each point of the guidance the machinery falls short of,
    inside the tier the testing state sets, has a work item, a
    `refactor` item, a `support` item, or a tradeoff.
  - Oversteps: the sprint carries no corpus delta. Each file a work
    item's notes change is machinery or a testability change of the
    listed class, and no file is suite-owned. No work item changes a
    file at a test path.
  - The tier: under `frozen`, no `refactor` item and no testability
    change, and each `support` item meets a term of the suite
    command's contract. Under `off`, no `refactor` item, no `support`
    item, and no testability change, and each work item changes the
    drive's stack tooling or the stack lines of the review facts.
  - Each `refactor` item names a story or a runtime part the scenario
    list records a scenario for.
  - Each work item that makes a testability change names, as
    `story:<slug>`, every story whose implementation the change
    reaches, and names no other.
  - Each removal action, and each change to a story's outcome or to a
    public element's contract, is a tradeoff of category
    `product-intent`, and no work item.
  - Each tradeoff is a choice reasonable owners would make
    differently, and no call the guidance decides.
  - The implementation notes follow the form, list each behavior
    change with its ruling, and need no person. The "How to execute
    this sprint" and "Completion contract" sections match the
    template's verbatim.

  ### Record

  Per finding: `tasks item add --pool review --key <site> --field
  site=<work item, file, or item id> --field fix="<what the planner
  must change>" --body "<what breaks which check>" --task <task>`.
  Close: `tasks close <task> --outcome done --result "<n> findings"`.
```

<!-- Materialized by ok-planner v32.1.0 — suite-owned; overwritten on true-up; do not hand-edit. -->
