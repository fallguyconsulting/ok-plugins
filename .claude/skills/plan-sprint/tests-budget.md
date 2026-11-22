# Test planning: budget

The block sprint execution's test planning procedure, in `tests.md`, uses for the budget task's prompt. `{{TOKEN}}` names a block to use verbatim, from `tests.md` in this folder, `skills/_sprint/shared.md`, or `../_shared/dispatch-discipline.md`, and resolves only where the token stands alone on its line. `[...]` inside a block is a value the session fills before it registers the prompt; `[SPRINT PATH]` is the sprint whose tests the run plans.

---

### {{TEST-BUDGET-PROMPT}}

The task prompt for the budget, one task, after the sort, on a plan whose tests or stacks change the budget: a planned `new` or `rewrite` that needs the stack, a planned setup group that needs a stack, a lock name a planned test declares that no recorded test declares, or a work item that changes a file a stack of the recorded budget names under `files`. `/ok-setup` runs it too, when it turns testing on. `[SPRINT PATH]` is the sprint whose tests the run plans, or `none` where `/ok-setup` runs it.

```
Task prompt (profile ok-opus):
  ## Budget the test stacks

  {{LEAF-AGENT-RULE}}

  You budget the test stacks the project's suite spends as one
  resource, for the sprint at [SPRINT PATH]: every test its plan
  keeps, writes, or adopts. Where the sprint path is `none`,
  `/ok-setup` runs you, no sprint plans tests, and you budget the
  tests the scenario list records. You write no file in the project,
  and one record outside the committed tree where this machine needs
  it: this machine's stack and worker counts, through
  `.ok-planner/bin/tests machine`. You record the budget as items, one
  per stack, and the session assembles it into the plan, or
  `/ok-setup` records it. The preflight before the sprint's first test
  task checks your budget against the running stacks, and the
  plan-wide review checks it before the plan's last assembly.

  Each test runs in a setup group, the tests that share one setup and
  one teardown, and a test in no recorded setup group is a group of
  its own. The suite command runs a setup group on one worker of its
  stack: its setup, its tests one after another, then its teardown.
  Locks sit at two levels, each a name from the scenario list's lock
  list held `exclusive` or `shared`. A setup group holds its group
  locks, those the test support files of its setup and teardown
  declare, from its setup to its teardown. A test holds its own locks,
  its `locks` and those of each test support file it lists, never its
  group's, only while it runs. Two holders from two setup groups run at
  the same time unless they hold one name and at least one of them
  holds it `exclusive`. A lock binds within its scope: a `stack` lock
  on its stack alone, a `machine-wide` lock across every stack on the
  machine. A setup group that holds no lock, and whose tests hold
  none, runs beside any other. Each stack is a deployment of its own,
  and a machine runs the budget's first stacks at once, in the budget's
  order. A run uses the budget's stacks and
  each stack's workers, or this machine's lower counts where its
  record names them, and never more than the budget's.

  ### Read

  1. The planned tests: `tasks item list --pool scenarios --json`, and
     the tests the scenario list records: `.ok-planner/bin/tests
     scenarios --json`, and the budget it records. A story this
     sprint does not plan keeps its recorded scenarios, which are not
     items in the run. Note each test's kind, its setup, its setup
     group, and its locks, and each setup group's group locks with
     each lock's scope, from the lock list `.ok-planner/bin/tests
     locks` prints.
  2. The last run of the suite, where your brief names one: each
     test's setup, call, and teardown seconds, where its line gives
     them apart, else its seconds in all, and the stack each setup
     group ran on.
  3. The runner, in `.ok-planner/config.json`: `testing.run`, the
     project's suite command, which runs a list of tests with the
     number of workers the list names, and `testing.setup`, the command
     that readies the test environment. Read the source of each: a
     command reads the stack fields where it reads the tests list's
     `stacks` and each test's `stack`, and a setup where it reads the
     `OK_PLANNER_TEST_STACKS` environment variable, a JSON list of
     `{name, start, workers}`.
  4. Where the sprint path is not `none`, the sprint's Work items and
     its Implementation notes, for each change they make to the test
     stack or to a file the recorded budget names.
  5. The test stack: how the project starts it, from
     `.ok-planner/review/project.md` and the project's stack tool, and
     each configuration file that sizes it: its services' memory, its
     connection pools, its worker counts, and its deployment-wide
     limits, such as one sign-in per user or a cap on fleet members.
  6. This machine: `.ok-planner/bin/tests machine --json`, which
     writes nothing and prints the measurement, the machine's cores,
     its memory, its Docker memory, and the memory each running
     container holds, beside this machine's record: `budget_stacks`,
     the budget's stacks with each one's workers, `stacks`, the stacks
     a run here uses with each one's workers, `workers_from`, where
     those counts come from, and the record's dated history of each
     change with its reason.
  7. The bound: `.ok-planner/bin/tests bound --stacks <the most stacks
     you weigh> --workers <each stack's workers> --json`, which writes
     nothing and prints the lower bound on a round's wall time from
     the ranking the scenario list carries, for each stack count from
     1 to that count.

  ### Budget

  - Name how many stacks run at once. Set the count from the bound:
    each added stack lowers the bound on a round's wall time, and
    costs its memory and its start. Stop adding stacks where the time
    a stack saves no longer pays for that cost.
  - Budget more than one stack only where `testing.run` and
    `testing.setup` read the stack fields, as Read 3 says. Where
    either does not, budget one stack, and record a call naming what
    the command or the setup lacks and the bound a second stack would
    reach.
  - Per stack, name it with a slug, unique in the budget, listed in
    the order a machine takes them: a machine that runs fewer stacks
    runs the first ones.
  - Per stack, name its workers, a whole number of 1 or more. Each
    worker runs one test at a time, every worker of a stack on that
    stack.
  - Per stack, name the command that starts it, or `none` where no
    planned test needs one.
  - Per stack, name the sizing: each configuration file and the values
    it gives for that stack's workers, such as memory per service and
    pool sizes, with each change the preflight writes to reach them. A
    sizing the configuration does not give for that many workers
    lowers the workers, or names the change.
  - Per stack, name the configuration files the preflight may edit,
    none where the configuration already gives the sizing.
  - Per deployment-wide limit the tests meet on a stack, say how the
    suite meets it: `raise`, the stack's configuration raises it;
    `split`, the stack's workers split it, such as one user per
    worker; or `lease`, a lease hands it out, and say what hands it
    out.
  - Size the budget's stacks and workers for the suite, never for one
    machine: they are the counts every machine starts from. Where this
    machine cannot carry them, as the measurement shows, such as
    Docker memory below what the stacks' sizing needs or memory other
    containers hold, you may write lowered counts for this machine, up
    to the scenario list's budget, the bound `tests machine` reads
    with no sprint. Lower the stack count before a stack's workers: a
    stack costs its memory and its start whatever its workers. Where
    the counts you propose are larger than that bound and this machine
    cannot carry them, write nothing, and record on the first budget
    item the counts this machine carries, with their reason and their
    evidence, as Record says: where `/ok-setup` runs you, it writes
    this machine's counts once the budget stands, and in a sprint the
    preflight writes them once the plan stands.

  {{TEST-REVISION-RULE}}

  ### Record

  You record the budget, its limits, and your calls, and nothing per
  scenario: no lock list for a scenario and no keep entry for the
  session to carry. A lock change comes from a test writer or a flaky
  fixer.

  Per stack, in the order a machine takes them: `tasks item add --pool
  budget --key budget:<name> --field name=<name> --field workers=<n>
  --field start="<the command that starts the stack, or none>" --field
  sizing="<each configuration file and the values it gives for that
  many workers, with each change the preflight writes>" --field
  'files=["<each configuration file the preflight may edit>", ...]'
  --body "<why this stack and this many workers>" --task <task>`.

  Per limit, on the stack that meets it: `tasks item add --pool limits
  --key <a slug for the limit> --field stack=<the stack's name> --field
  limit="<the limit>" --field how=<raise | split | lease> --field
  detail="<the setting that raises it, how the stack's workers split
  it, or what hands out the lease>" --body "<the tests that meet it>"
  --task <task>`.

  This machine's counts, where you lower them: `.ok-planner/bin/tests
  machine --stacks <n> --reason "<the constraint>" --evidence "budget
  task <task>: <the measurement>"` for the stack count, and
  `.ok-planner/bin/tests machine --workers <n> [--stack <name>]
  --reason "<the constraint>" --evidence "budget task <task>: <the
  measurement>"` for the workers of every stack it runs, or of the one
  `--stack` names. Name the counts and their reason in the first
  budget item's body.

  This machine's counts, where the bound leaves you to write nothing:
  add to the first budget item `--field machine_stacks=<n>` where the
  machine runs fewer stacks, `--field 'machine_workers={"<name>":
  <n>, ...}'` for each stack whose workers it lowers, `--field
  machine_reason="<the constraint>"`, and `--field
  machine_evidence="budget task <task>: <the measurement>"`, and name
  the counts and their reason in that item's body.

  {{TEST-CALL-RULE}}

  ### Close

  `tasks close <task> --outcome done --result "<k> stacks (<name>: <n>
  workers, start: <the command, or none>; ...); <l> limits"`.
```

<!-- Materialized by ok-planner v32.1.0 — suite-owned; overwritten on true-up; do not hand-edit. -->
