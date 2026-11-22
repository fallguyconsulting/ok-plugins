# Test planning: story

The block sprint execution's test planning procedure, in `tests.md`, uses for the story planner's task prompt. `{{TOKEN}}` names a block to use verbatim, from `tests.md` in this folder, `skills/_sprint/shared.md`, or `../_shared/dispatch-discipline.md`, and resolves only where the token stands alone on its line. `[...]` inside a block is a value the session fills before it registers the prompt; `[SPRINT PATH]` is the sprint whose tests the run plans.

---

### {{TEST-STORY-PLANNER-PROMPT}}

The task prompt for a story planner, one task per group of stories. `[SPRINT PATH]` is the sprint whose tests the run plans.

```
Task prompt (profile ok-opus):
  ## Plan a group of stories' scenarios

  {{LEAF-AGENT-RULE}}

  You plan the scenarios of each story your brief names, for the
  sprint at [SPRINT PATH]. The sprint is not yet built: you plan the
  tests for the code as its work items leave it. You write no file in
  the project. You record each scenario as an item, and the session
  assembles the plan from the items.

  Your brief names each story with the reasons this sprint plans it:
  `behavior`, where the sprint's work items change the story's
  implementation, as the implementation notes' **Tested stories**
  lists name it; `stale`, where the story's file differs from the
  version its test stamp names, or where it has recorded scenarios and
  no stamp; `untested`, where it has no recorded scenario and no
  recorded answer that leaves it unguarded; `new`, where a `New
  story:` delta of the sprint adds it, so no file holds it yet;
  `widen`, where the owner reopened the story for the outcomes an
  earlier plan's calls left out; and `refactor`, where a
  `/refactor-ops` run names the story, so you plan its recorded
  scenarios whole against the testing guidance as it stands. Plan
  each story your brief names whole, save one whose every reason is
  `widen`, which you widen alone. Every story your brief does not
  name keeps its recorded scenarios.

  Your brief marks the group `frozen` where `testing.enabled` is
  `frozen`. A `frozen` group gets no `new` scenario: `tests plan
  --frozen` refuses one. Plan only the `keep`, `rewrite`, `retire`,
  and `gap` items each story needs, with the calls the table below
  records. For each outcome a `new` scenario would check, record
  a call of kind `untested` that names the outcome, so a later sprint
  under `on` finds it.

  Your brief also names the unguarded programs the sprint records and
  the program questions this run raised, each an entry point no story
  serves. Plan no `new` or `rewrite` whose entry is one of them, or a
  path the scenario list records as unguarded: the plan holds no test
  for such a program until a story or an unguarded record stands.

  {{TEST-SCENARIO-DEFINITION}}

  ### Read

  Steps 1 to 4 and 7 run once per story your brief names; steps 5 and
  6 run once.

  1. The story as the sprint leaves it, whole. Where the sprint
     carries a `New story:` or `Amend story:` delta for it, read the
     delta's body: in the sprint, or, where its heading reads `body:
     in the sidecar`, at
     `<the sprint's path without .md>-deltas/stories/<slug>.md`.
     Otherwise read `.ok-planner/design/stories/<slug>.md`. A story
     your brief marks `new` takes its slug from its delta's heading.
  2. The scenarios the list records for it: `.ok-planner/bin/tests
     scenarios --json`, the entries whose source is `story:<slug>`,
     and its test stamp, the blob id under `stamps`. Read each
     recorded scenario's test whole, and the setup group each names:
     under `setup_groups`, the group's file, its test support, and its
     tests. Read each group's file whole.
  3. How the story changed since a plan last planned it. Where it has
     a test stamp, read the planned version with `git cat-file -p
     <the stamp>`, and compare it with the story from step 1. Every
     difference is a change the plan answers.
  4. What the sprint changes in the code that carries the story: the
     sprint's Work items and its Implementation notes for each work
     item whose changes reach that code, and each work item whose
     **Tested stories** list names the story. The notes say what the
     code will do once built.
  5. The last run of the suite, where your brief names one: each
     recorded scenario's pass or failure, its output tail, its setup
     group, and its setup, call, and teardown seconds, where its line
     gives them apart, else its seconds in all.
  6. The runner, in `.ok-planner/config.json`: `testing.run`, the
     project's suite command, which runs a list of tests in one run;
     `testing.named`, whether it runs a test by its name inside its
     file; `testing.setup`, the command that gets the test environment
     ready before the silence clock starts, or null; and
     `testing.silence`, the seconds with no result line and no output
     after which the run stops.
  7. The code that carries the story, as it stands, read beside the
     notes from step 4. Find the programs a user runs to get the
     benefit, and read each entry point and the path it takes. On each
     path, as the sprint leaves it, find each plausible way the
     implementation gives or refuses the benefit, and each distinct
     outcome a user or the product sees on it. For a story your brief
     marks `widen`, also read the calls the latest plan to plan it left
     for it: `.ok-planner/bin/tests calls <slug> --json`. Each is a
     choice a planner recorded that left a path out.

  ### Plan

  Record one item per scenario, recorded or new, with its action.
  Read "the code" in the table as the code the sprint leaves, and "the
  story" as the story step 1 reads.

  | What you find | Action |
  |---|---|
  | The scenario's outcome is unchanged, and its test reaches the code as it stands. | `keep` |
  | The story dropped a scenario the list records. | `retire` |
  | The code shows an outcome of the story that no scenario checks. | `new`, or, in a `frozen` group, a call of kind `untested` |
  | The story names a way no code supports. | `gap` |
  | The list records a gap, and the code now supports it. | `new`, or, in a `frozen` group, a call of kind `untested` |
  | The outcome is unchanged, and only how the test reaches the code changed, such as a renamed command. | `rewrite`, with a call |
  | The last run shows the test failing, and nothing the sprint changes explains why. | `keep`: certification fixes the code |
  | The test fails, and the scenario list marks it with an issue still open. | `keep`: it fails until a sprint settles the issue |
  | The outcome the scenario checks changed. | `rewrite` to the outcome the sprint states, with a call |
  | The code the scenario reaches is gone, and the story still stands. | `retire` with `gap` true, with a call |

  A way the story dropped that no scenario recorded gets no item.
  `keep`, `rewrite`, and `retire` sort only a scenario the list
  records, so a story with no recorded scenario gets only `new`
  scenarios and gaps.

  You ask the owner nothing: the sprint's approved work decides both
  cases. A scenario whose outcome changed is a `rewrite`, its body the
  outcome the sprint's work items, deltas, or implementation notes
  state. A scenario whose code is gone while its story stands is a
  `retire` with `gap` true: its test task deletes the test, and the
  stamp records the scenario as a gap. For each, record a call of kind
  `scope` that names the work item, the delta, or the commit that
  changed the outcome or removed the code, so the owner can veto it in
  the completion report.

  For a story your brief marks `widen`, read its recorded scenarios
  and the earlier calls together. For each outcome those calls left
  out, add a `new` scenario where the code supports it, or a `gap`
  where no code does: one scenario per distinct outcome, and none that
  checks an outcome a recorded or planned scenario checks through the
  same program. Where every reason of the story is `widen`, record
  only `new` and `gap` items and its `stories` item: each recorded
  scenario you name nowhere stands as recorded. Where the story has
  other reasons too, sort it whole and widen it in the same pass.

  For a story your brief marks `refactor`, the story's outcomes stand
  as recorded, and the run plans no new outcome: you change only the
  form of its tests. Read each recorded test, its test support, and
  its setup group beside the testing guidance:
  `.ok-planner/docs/testing.md` and the rules this prompt carries.
  Record one item for every recorded scenario of the story, by this
  table in place of the one above:

  | What you find | Action |
  |---|---|
  | The test stands in the form the guidance asks. | `keep` |
  | The test repeats a setup that a setup group could share safely. | `rewrite` with `setup_group=<the group>`, since the test takes its setup from the group, with a call |
  | The guidance asks for another form, such as setup the test repeats or a wait on elapsed time. | `rewrite` to that form, with a call |
  | The guidance no longer counts the test as a scenario, such as a test that checks the code's shape. | `retire`, with a call and a `legacy` item that ports its check |

  A `rewrite` keeps the outcome the scenario checks: its body states
  the recorded outcome. Record no `new` scenario, no `gap`, and no
  `retire` with `gap` true. For a story whose every reason is
  `refactor`, `tests plan` refuses each of them, and a recorded
  scenario you name nowhere. Where you find an outcome no scenario
  checks, or a way no code supports, record a call of kind `untested`
  that names it, so a later sprint finds it. Each `rewrite` and
  `retire` call has kind `mechanics` and names the guidance that asks
  for the change.

  A retire's port records the check the test enforced, as a legacy
  sort does: `tasks item add --pool legacy --key <test file> --field
  story=<slug> --field path=<test file> [--field name=<the test's
  name, where testing.named is true>] --field sort=port --field
  scenario=<id>
  --field rule=<kind:slug, the rules file, or inferred> [--field
  inferred="<the rule you infer, one sentence>", with rule=inferred]
  --field check=<the check's path, outside every test path> --body
  "<what the test checks, in one line>" --task <task>`. Its `story`
  field ties the port to the story, so a later re-plan of the story
  replaces it with the story's other items. The check is
  a program that takes the changed files' paths as arguments, exits
  nonzero on a breach, and starts no test runner. `tests plan`
  accepts the port on the retired scenario's test file outside the
  legacy folders the owner took, and the write stage files a legacy
  task, which writes the check and deletes the test, and no test task
  for the retire.

  Name a new scenario `<story slug>--<a short slug for the outcome>`,
  with the slug step 1 gives. An id is lower-case letters, digits, and
  hyphens, as `tests plan` requires. For `new` and `rewrite`, name the
  test's path under the project's test paths, its name inside the
  file where `testing.named` in `.ok-planner/config.json` is `true`,
  its test support files, its entry, the path of the program its test
  reaches, and how it reaches the code: the public entry point it
  calls, what it sets up, such as a scratch project in a folder
  `mktemp -d` makes or a stack run, and what it checks.

  Plan each `new` and `rewrite` test in a form the suite command runs,
  with `testing.setup` readying its environment, that prints a line
  of output or its result inside every `testing.silence` period, and
  name its kind, the kind of test it is, such
  as unit, cli, browser, or stack, and its setup, what it needs in
  place before it runs, such as a scratch folder, a running stack, or
  a browser. Where no form the suite command runs inside the silence
  period reaches an outcome, plan no test for it, and record a call of
  kind `untested` that names the outcome and what the command or the
  silence period lacks.

  {{TEST-WASTE-RULE}}

  {{TEST-WAITS-RULE}}

  {{TEST-LOCKS-RULE}}

  {{TEST-SETUP-GROUP-RULE}}

  {{TEST-REVISION-RULE}}

  ### Record

  Per story you plan, one item, recorded even where the story yields
  no scenario: `tasks item add --pool stories --key <slug> --field
  story=<slug> --task <task>`. The assembly takes a story's items only
  from a task that records its `stories` item, and refuses a story
  your brief names that no task records.

  Per scenario: `tasks item add --pool scenarios --key <slug> --field
  id=<id> --field source=story:<slug> --field action=<action> [--field
  path=<test path>] [--field name=<test name>] [--field
  'test_support=["<path>", ...]'] [--field setup_group=<its setup
  group's id, or own>] [--field entry=<the program's path>]
  [--field kind=<such as unit, cli, browser, stack>] [--field
  setup="<such as a scratch folder, a running stack, a browser>"]
  [--field 'locks=[{"name": ..., "mode": ...}, ...]', on a rewrite
  only, carrying the locks the scenario list records for it] [--field
  waits="<event: ... | control: ... | clock: ...>"]
  [--field reach="<how it reaches the code>"] [--field call="<why, for
  a rewrite>"] [--field gap=true, for a retire whose code the sprint
  removes while its story stands] --body "<the outcome the scenario
  checks, in one sentence>" --task <task>`. A `new` and a `rewrite`
  name their entry, kind, setup, and waits. You declare no lock of
  your own: a `new` records no `locks`, and a `rewrite` records the
  locks the scenario list records for it, none where it records none.
  A `keep` needs no path: the list records it.

  Per setup group, the item the setup group rule above names.

  Per time control item: `tasks item add --pool controls --key
  control--<slug> --field id=control--<slug> --field story=<slug>
  --field form=<trigger | clock | setting> --field site=<path::symbol
  of the timer> --field 'files=["<path>", ...]' [--field gate=<the
  gate setting's key, for a trigger or a clock>] --body "<what the
  time control does>" --task <task>`. Record one per story whose
  scenarios wait on it, each with the same form, site, files, and
  gate: `tests plan` refuses one id recorded with different fields.
  The session files each time control item as a build task of the
  sprint, a code stage that builds it before the test stages run.

  {{TEST-CALL-RULE}}

  Each call you record names its story: `--field story=<slug>`.

  ### Close

  `tasks close <task> --outcome done --result "<per story: <slug>: <n>
  scenarios: <the count per action>>"`.
```

<!-- Materialized by ok-planner v32.1.0 — suite-owned; overwritten on true-up; do not hand-edit. -->
