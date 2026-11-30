# ok-planner Cheatsheet

Materialized by ok-planner v{{OK_PLANNER_VERSION}}. Suite-owned:
overwritten wholesale on true-up (`/ok`); project-specific rules
belong in your own files under `.claude/rules/`.

The planner's estate lives in `.ok-planner/`; its embedded `CLAUDE.md`
carries the full per-directory rules. The short version every session
needs:

## The content kinds

- **`design/` — source of truth, read freely.** Concepts, stories,
  decisions: the project's durable model, same weight as code. What it
  commits to changes only by applying an approved sprint's corpus
  deltas, or by an edit the owner approves in freeform work, as
  "Freeform work" below says; `/converge` and `/triage-issues` edit
  no corpus file,
  except that sprint certification lands an approved delta of its
  own sprint that execution missed, the one corpus write a review
  run makes. Code
  cites the corpus with
  `@concept:` / `@story:` / `@decision:` annotations, and rollout is
  incremental: consult an artifact while working on a file and leave
  the annotation — kind plus slug, at the load-bearing site — before
  you are done. Its TOCs, `concepts.md`, `stories.md`, and
  `decisions.md`, are generated: `.ok-planner/bin/catalog-toc`
  rewrites them.
- **`issues.jsonl` — the intake.** One record per open issue, with its
  discussion: a judgment issue awaiting the owner, or a `category:
  defect` issue awaiting the next `/converge`, as "Defect issues" below
  says. `.ok-planner/bin/issues` is its one reader and writer; never
  edit the file by hand. Anyone may file an issue with `issues file`.
  `/triage-issues` makes each one ready for its next reader and ends it
  in a marked generated or recommended ruling; it fixes nothing.
  Silence accepts that ruling, except on an upstream issue or while a
  person's comment awaits triage, and `/plan-sprint` walks each of those
  with the owner. A `/plan-sprint` session closes a judgment issue:
  **promoted** into that sprint, **retired**, or, for an upstream
  issue the owner files upstream, **answered**. Closed records move to
  `closed-issues.jsonl`. A ruling is a person's alone, written with
  `issues rule` or on the dashboard `.ok-planner/bin/dashboard` serves,
  and anyone who works the intake may rule.
- **`review/` — the review loop's estate.** `/converge` reads and
  writes it, and `/triage-issues` reads its accept list. `catalog/` is
  suite-owned; `config.json` and `project.md` are the project's,
  seeded once and never overwritten, and agents keep `project.md`
  current; `runs/`
  holds records, out of context by default.
- **`docspec/` — the documentation orders, read freely.** One docspec
  per kind of documentation the project keeps, as "Documentation"
  below says. A docspec is owner intent: it changes only by applying
  an approved sprint's delta. Its index,
  `.ok-planner/docspec.md`, is generated:
  `.ok-planner/bin/catalog-toc` rewrites it.
- **`surface/surface.md` — the surface intent, read freely.** Owner
  intent for the public surface, changed only by applying an approved
  sprint's delta, as "The public surface" below says.
- **`sprints/`, `doc-sprints/`, `doc-state/`, `test-state.json`,
  `true-up-standing.json`, `refactor-ops-owed.json`, `freeform.jsonl`, `closed-records.jsonl`, `closed-issues.jsonl`, `test-plans/`,
  `sketches/`, `discoveries/`, `history/` — records, out of context
  by default.** Do not read them to understand the project, include
  them in general exploration, or reconcile them with current code. A
  sprint or a documentation sprint is in context while you execute
  it, not otherwise. `doc-state/` holds each docspec's
  stamp, claim ledger, and worked example, which only
  `.ok-planner/bin/docs` writes. `test-state.json` holds the scenario
  list, which only `.ok-planner/bin/tests` writes. `true-up-standing.json`
  holds each line of the project's prose true-up flagged by a word
  match that the agent answered stands, which only true-up writes.
  `refactor-ops-owed.json` names each area of the vendored guidance
  whose change makes a `/refactor-ops` run owed: true-up writes it, and
  the certification of a refactor-ops run clears it. `freeform.jsonl`,
  the freeform record, lists each corpus edit the owner approved in
  freeform work: only `.ok-planner/bin/review freeform` writes it, and
  the certification of the sprint that carries an entry clears it. `sketches/` is speculative future thinking (written by
  `/sketch`). `discoveries/` holds the corpus audit `/discover-design`
  writes, until a sprint takes it up. The closed-record ledger,
  `closed-records.jsonl`, lists each closed sprint, refactor-ops run,
  documentation sprint, and earlier release's test sprint with its closing commit,
  each archived sketch's name, and each name true-up moved into the
  archive. The closed-issue file, `closed-issues.jsonl`, holds the
  closed issues' records, and the test-plan folder, `test-plans/`,
  each closed sprint's test plan.
  `history/` is the archive: one same-named folder per artifact kind,
  `history/test-sprints/` among them, preserved indefinitely. The
  archive is write-only: no tool or agent reads it on its own, save
  true-up's one migration of an earlier release's bookkeeping. An
  agent reads an archived record when the owner directs it, never to
  learn the project's current state. Each archive step writes the
  bookkeeping first and picks its archive names from the closed-record
  ledger. Touch the other records only when the user or an ok-planner
  skill directs it.
- **`subjects/`, `practices/` — the coding standards, read freely.**
  The project's own coding policies: a subject names an enumerable
  population of constructs, and a practice says what the code does
  about some of its members. They change only by applying an
  approved sprint's corpus deltas, and code cites them with
  `@subject:` / `@practice:` annotations. Their TOCs, `subjects.md` and
  `practices.md`, are generated: `.ok-planner/bin/catalog-toc` rewrites
  them. `practice-definitions.md` carries the authoring rules, and
  `docs/` the suite-owned standards documents (`events.md`,
  `testing.md`, `technical-writing.md`) that `.claude/rules/plumbline-cheatsheet.md`
  condenses, and the docspec shape templates under `docs/shapes/`.
- **`config.json` — the project's configuration.** It turns each lint
  check on or off (`lint_checks`) and declares the citation tags, the
  test paths, the project's suite command and its settings
  (`testing`), the folders
  the project owns (`folders`, the estate root alone in a
  single-folder project), and the dashboard's `title`. The lint, `.ok-planner/bin/plumbline`, reads
  it, and so does its edit hook, `.ok-planner/hooks/post-edit.js`.
  `ports` and `port_range` are the port registry's settings
  (`.ok-planner/bin/ports`), and `stack` is the stack the reference
  stack tool, `.ok-planner/bin/stack`, runs when called with no
  command. No process prompt reads any of the three. `dashboard`,
  `stack_helpers`, `surface_corpus`, and `archive` hold the limits,
  waits, and thresholds of the dashboard, the stack helpers, the
  corpus surfacer, and the task tracker's `split`. No setting has a default in code: a tool that finds one
  missing refuses and names it, and `/ok` writes each missing key
  with its former value.
  `.ok-planner/docs/stack-helpers.md` is the reference document for
  the stack helpers and the reference stack tool; read it before you
  build or change a project's stack tooling.

## Lifecycle

`/sketch` captures an idea in `sketches/`; it authorizes nothing.
`/discover-design` audits the code and the corpus, empty or out of
date, and writes a discovery in `discoveries/`: deltas the code
settles and questions for the owner, with no corpus write and no
issue. The owner takes it up with `/plan-sprint`.
`/plan-sprint` produces a sprint in `sprints/` — corpus deltas, work
items, implementation notes, a fixed completion contract. It pulls
every ruled issue in without re-discussion, offers the open defect
issues for the owner to pick, resolves with the owner the unruled open
issues that bear on the work, and has a code planner write the
implementation notes against the release boundaries: those
`.ok-planner/release-boundaries.md` declares, stored state, and the
public surface. Where `testing.enabled` is `on` or `frozen`, it also
sets the sprint's test scope, as "Tests" below says. The owner
approves once, at the end. Executing the sprint is a task run the
session plans and drains, same contract for every executor: read the
sprint and the code, cut the work into stages — each the smallest change
that makes progress toward the completion contract and leaves the tree
runnable — and file one build task (`ok-opus`, under the sprint build
prompt) per stage into the task tracker, naming the files it may touch
and the stages it builds on; stages with disjoint files run together,
and no review task is filed. Where the sprint plans tests, execution
first plans each test inside the scope, ahead of the build, and files
a build task for each time control the plan finds the product lacks;
`.ok-planner/bin/tests tasks` then files the test stages after the
code stages they test.
The harness task tools, where available, mirror the stages, one entry
each, created when the build tasks are filed, marked in progress when
the drain that runs its build task starts and done as each build task
closes. The drain loop at `.claude/skills/_tasks/drain.md` drains
them, a fresh agent per task. The session runs it as one Workflow
script per drain only where the harness offers the Workflow tool and
the owner opted in, in the goal line that started the session or in
their own words; otherwise the session runs the loop by hand. The build task applies the deltas
to the corpus, the docspecs, and the surface intent, builds, and
records its calls and forks as pool items. It writes no
documentation and no doc comment, and it adds, edits, and runs no
test: the sprint's test stages own the tests. The session builds
nothing, writes `tasks render`'s output into the completion report,
and edits no file a running task owns. Code complete means every
stage's build task closed `done`, and every test-stage task closed
`done` at its latest filing.
**Sprint certification**, `/converge sprint <path>`, then closes the
sprint: one review of the
change for completion and regression against the implementation
notes' rulings, the project's checks over the changed files, a
drive of the sprint's new and changed stories, or of every story
where `testing.enabled` is `off`, and, unless `testing.enabled` is
`off`, the suite. Fixers work through the
merged defect list once; verifiers read only each fixer's change, until
none is sent back. A defect the suite found has no limit of
send-backs; any other defect at its limit has its change restored: a
restorer returns the code to the behavior it had before the defect's
fixes, keeping each change another defect needs, and a verifier checks
the restoration, under the same limit of send-backs. The defect goes
to the intake as a judgment issue that names the state the code was
left in. The close
presents the completion report's calls table, one row for every
judgment an agent made without the owner, and the owner vetoes any row
they disagree with.
A goal keyed to the sprint is met when `.ok-planner/bin/review
certified --sprint <path>` prints `SPRINT COMPLETE` or `SPRINT
STOPPED`. At every stop before the contract holds, at the run's
start, at a genuine blocker, or at `SPRINT NOT COMPLETE`, the session
writes a stop record, `<sprint-name>-stopped.txt` beside the sprint,
naming the reason. While it stands, `review certified` prints `SPRINT
STOPPED` with the reason. The stop is no success: the owner takes up
the reason, and the same goal line resumes the stopped run from its
base and task record.
On the owner's cadence, `/converge` in `drive`, `analysis`, or
`defects` mode finds and fixes defects across the product the same
way, `/drive` drives every story, or a sprint's new and changed
stories, and fixes nothing, and `/triage-issues` verifies the intake, and `/plan-docs`
plans a documentation sprint, as "Documentation" below says. The owner
runs `/ok-setup` to turn testing on, freeze it, or turn it off, as
"Tests" below says, and `/refactor-ops` to bring the ops machinery in
line with the testing guidance the suite carries.
On completion, the archive step records the close in the closed-record
ledger, then moves each artifact to its same-named folder under
`history/` (a sprint with its `-completion` report). `/plan-docs`
reads the closing commits the ledger lists for intent. The full
execution shape is in `.ok-planner/CLAUDE.md`.

## Freeform work

Freeform work is a feature built outside any sprint whose corpus
edits the owner approved while it was built. No command starts or
ends it: this rule binds every session that builds a feature outside
a sprint. Before you write its code, ask whether the feature bears on
the design corpus: whether it contradicts what a live concept, story,
or decision commits to, retires or bypasses a mechanism one names, or
adds something load-bearing the corpus says nothing about. Where none
holds, say so in one line and build. Where one holds, or you meet one
mid-build, stop at that point and:

1. Draft the corpus edits that state the feature, under the artifact
   rules in `.claude/skills/_shared/artifact-definitions.md`: a story
   for each outcome the feature promises, since the next sprint's
   test planners plan from those outcomes; a concept for a new
   load-bearing noun; a decision for a tradeoff the feature takes.
2. Show the owner the edits before any code. The owner approves,
   changes, or declines each. Write an approved edit at once, run
   `python3 .ok-planner/bin/catalog-toc`, and record the approval:
   `.ok-planner/bin/review freeform add --request "<the request in
   one sentence>" <each corpus file the edit wrote or deleted>`.
   Write no declined edit: the code still lands, and the next
   `/plan-sprint` finds it as out-of-band work.
3. Build under the coding rules, and leave the annotations. Write no
   test. Run the lint and stage your paths by name.

The route covers concepts, stories, and decisions alone: the coding
standards, the docspecs, and the surface intent change only through a
sprint. The next `/plan-sprint` carries each recorded entry as if it
had planned it: its sign-off reviews each edit as a delta, its code
planner reviews the built code and plans any refactor or rewrite, its
test scope takes the entry's stories with no offer, and its sprint
certification reviews the code, drives the stories, and clears the
entry.

## Defect issues

The intake at `.ok-planner/issues.jsonl` holds one record per open
issue, and the closed-issue file at `.ok-planner/closed-issues.jsonl`
one per closed issue. `.ok-planner/bin/issues` is the only reader and writer
of both: it reads every record with an id, keeping fields it does not
know, checks what each write changes against the issue format, and
runs every write under one lock. The intake
holds two kinds of issue, told apart by the record's `category`:

- **A judgment issue**, in any category but `defect`: something the
  code, the design corpus, and the project's tooling do not decide,
  where reasonable owners would choose differently. It may ask what the
  product commits to, or how the project's own tooling works (the
  skills, prompts, and rules the project owns under `.claude/` and
  `.ok-planner/`, `category: tooling`). An **upstream issue** (`category: upstream`)
  names a harm whose fix lies in a part the project does not own: a
  suite-owned file, a library the project depends on, an outside tool
  or service, or a harm the accept list does not name. The next
  `/plan-sprint` takes each up. A file is suite-owned when `/ok` overwrites it on every
  true-up: a `Materialized by ok-` stamp stands on its last line or
  on one of its first five lines, it lies under
  `.ok-planner/review/catalog/`, it is a `LICENSE` whose first line
  says `materialized by the ok-* suite`, or it is
  `.ok-planner/package.json`, `.ok-planner/lean-profiles.json`, or
  `.claude/rules/ok-concepts.md`, which the suite writes with no stamp.
- **A defect**, `category: defect`: a harm the accept list at
  `.ok-planner/review/catalog/accept.md` covers, at a named site, found
  outside the scope of the run that found it. Nobody needs to judge it.
  The next `/converge` fixes it.

**Filing.** The owner list, the last task both `/converge` and
`/drive` end with, is the one writer of defect issues. It files each defect a run leaves with `issues file`, in the
issue format, kind `audit`: the problem names the site, the
accept-list entry or sprint class, the trigger, the harm, and the
evidence, and says whether a merge agent confirmed it or a fixer only
noticed it. The one option is to fix the site so the harm no longer
follows. When a
defect reaches the run's limit of send-backs, a restorer returns the
code its fixes changed to the behavior it had before them, keeping
each change another defect needs, and a verifier checks the
restoration, under the same limit of send-backs. The owner list then
turns its issue into a judgment issue with `issues revise`, or files
one: category `design` or `product-intent`, no route and no
recommendation, and a `Stuck in <run>` section in its problem with
each fix tried, each verifier's reason, the restoration's outcome,
and, where the restoration reached its limit, the state the code was
left in. Whichever run meets a harm in a part the project does not own
files it as an upstream issue, its `upstream` draft ready to file, in
the issue format: `/converge`'s owner list as kind `audit`, and a
sprint's build task as kind `sprint`. True-up files under kind `audit`
too: one issue for each retired suite script caller it cannot
repoint, one for a review facts file it cannot decode, and one for
the sections a docspec it converted from an earlier release's form
lacks.

**Verifying.** `/triage-issues` verifies the intake. It sorts each issue
as a defect claim, which asserts the code is wrong and asks only that
it be fixed, or a judgment issue, which asks the owner to choose. The
accept list filters defect claims alone, as it stands; an issue
written from a `/converge` proposal is a defect claim first, and its
proposed entry counts for nothing until the suite adopts it. Each
issue takes one route:

- `answered`: the code no longer shows the problem, or the corpus or
  the tooling settles it. The issue closes, naming what changed.
- `upstream`: a proposed entry the accept list as it stands does not
  cover, or any other fix in a part the project does not own, such as
  a suite-owned file. The issue gets `category: upstream`, an
  `upstream` draft ready to file with the ok suite or the part's
  maintainers, and a recommended ruling, and stays in the intake for
  `/plan-sprint`. Triage closes it as `answered` only once the project
  no longer shows the harm.
- `retired`: a defect claim no accept-list entry covers as a harm the
  code causes. The issue closes with the reason, and the report lists
  it for the owner's veto.
- `defect`: an entry covers the harm and the fix changes code alone.
  The issue gets `category: defect` and a generated ruling: `fix <the
  site> so <the harm> no longer follows.`
- `corpus` or `question`: the fix changes what the design corpus
  commits to or how the project's own tooling works. The issue keeps its category and
  goes to `/plan-sprint`, with a generated ruling where the rules decide
  the change and a recommended ruling where the owner must choose.

Every run then gives each routed or ruled issue whose text changed
since its last clarity pass a cold read by an agent that did not write
it. The agent rewrites the title and problem for an engineer who does
not know the project. It leads a defect issue with the cause, then the
harm, and a judgment issue with the current state, then the choice.
Either issue then gives the context from the top with each project
term defined. It also checks each fact the issue states against the
project as it stands.

**Routing.** `/plan-sprint` lists every open or verified `category:
defect` issue at Frame, one line each with its site and harm, and the
owner picks which join the sprint. A picked issue goes under the
sprint's `## Defects`, stays open and unpromoted, and the
certification of that sprint takes it up. `/plan-sprint` also sets apart at Frame every upstream
issue the owner has not ruled in their own words, and walks each with
the owner at Resolve, who answers one of three
ways: a workaround, which becomes sprint work and promotes the issue;
a filing upstream, after which the issue closes `answered`, naming
where it was filed; or both. `/converge` in `drive`, `analysis`, and `defects` mode reads
every open or verified defect issue as a report; `defects` mode hunts
nothing else, and sprint certification reads only the defect issues
its sprint lists under `## Defects`.

**Closing.** `issues close` moves an issue's record to
`.ok-planner/closed-issues.jsonl`. `/converge`'s owner list closes a
defect issue as `fixed`, naming the run, when the run verified the
fix, or as `answered`, with what the run found as the reason, when the
code no longer shows the defect. A defect the run declined as not
real or as left standing by the accept list, or named a duplicate,
with a reason a verifier accepted, or that the merge rejected as not
real or as left standing by the accept list, with the merge's reason,
closes its issue as `answered`, with that reason. A stuck defect's
issue turns into a judgment issue instead, and so does a verified
decline that waits on a boundary question; a verified decline whose fix lies in a file the run leaves
alone turns its issue into a judgment or an upstream issue. A defect
issue a sprint lists closes through that sprint's certification, as
any defect issue a run takes up does: its owner list closes it as
`fixed` or routes it. Markdown issue
files under `.ok-planner/history/issues/` are an earlier layout's
records: they stay as written and read as closed. `.ok-planner/bin/issues` reads only
the current layout: where open markdown issue files or the pre-v9
event log remain, it refuses and names `/ok`, whose true-up converts
them in its plan, under the owner's one consent.

**Discussing.** Anyone who works the intake comments on an issue, or
rules on it, with `issues comment` and `issues rule` or on the
dashboard; each comment and ruling carries its author's name, and the
latest ruling stands. The next `/triage-issues` run answers each
person's message it has not yet seen: it replies, revises the issue
where the message shows it wrong or thin, and only then marks the
message seen. It never rewrites a person's ruling. On an open issue,
every message, a person's comment or ruling included, stays unread to
each person but its author until that person reads the issue, and
reading the issue marks every message on it read. An open issue a
person has never read counts as new.

## The public surface

The **surface intent** at `.ok-planner/surface/surface.md` is one
prose document of class rules with named exceptions: which classes of
element are public, which specific elements depart, and, for each
class of entry point, the files that declare its members, such as a
command table or a route table. It is owner intent: it changes only by
applying an approved sprint's delta. Nothing is public until the owner
declares it: an element no rule or exception makes public is internal,
and a new feature makes nothing public but a new member of a class a
rule already makes public, save a gated element, one the product
exposes only while a gate setting is on, an on-off setting that exists to expose debug or test elements,
which stays internal until a sprint's surface intent delta names it. Declaring a docspec in `/plan-sprint` opens
the question of what surface it describes, and the answer becomes a
surface intent delta in the same sprint. Every class the intent makes
public has a reference docspec that lists it. Every element it classes as public is a release
boundary, with its callers outside the project across it: planning
sends a change that breaks its contract to the owner, and a fix keeps
it working. A reference docspec reads it to learn which
classes are public. `/converge` in `analysis` mode cuts one flow area
per declaring file on each run; where the project has no surface
intent, or it names no declaring file, the run hunts file areas only
and says so in its return.

Nothing stores the surface's members: no extraction, no map, no index
of entry points. Whoever needs a class's members lists them from the
tree at that moment, starting from the files the intent names as
declaring the class.

## Documentation

A **docspec** at `.ok-planner/docspec/<slug>.md` declares one kind of
documentation the project keeps for humans, or for agents that use a
deliverable without its source: where it lives (a file, a folder and
how its files are laid out, or, for doc comments, `in code:` and the
files that carry them), its reader, what it covers, its references
(the corpus artifacts and code paths it describes), the surface
classes it lists in full (reference documentation only), the shape of
one file, copied from a template under `.ok-planner/docs/shapes/`,
the generator of in-code documentation, and notes. A docspec carries
the order, never the text. An agent working with the source reads the
design corpus, the code, and the rules, not the documentation. Where
`.ok-planner/docspec/` is missing, the project declares no
documentation.

Only a documentation sprint writes documentation. A sprint declares
the docspecs and the surface, and its builders write no documentation
and no doc comment. On the owner's schedule, usually before a release,
`/plan-docs` reads what changed since each docspec's stamp, plans one
item per file to write, change, or drop, each with the rules that fire
on it, and produces a documentation sprint in `doc-sprints/`. The
owner approves each docspec's first worked example and the plan once.
The documentation sprint runs under `/goal` on the task tracker:
writers edit only where a rule fires, a cold style pass reads each
changed file once, and a fact loop with no cap checks every claim
against the tree until each holds or is cut.
`.ok-planner/bin/docs complete --sprint <path>` prints `DOCS COMPLETE`
when it is done. At every stop before then, the session writes a stop
record, `<name>-stopped.txt` beside the documentation sprint, naming
the reason. While it stands, `docs complete` prints `DOCS STOPPED`
with the reason, which meets the goal's condition. The stop is no
success: the owner takes up the reason, and the same goal line
resumes the stopped run from its base and task record. After the owner commits, `.ok-planner/bin/docs stamp`
records each docspec's stamp and claim ledger in `doc-state/`, so the
next run checks again only what changed. The lint allows doc comments
only in the files an in-code docspec names, and in a file whose
opt-in marker an earlier release committed. Planning's reconcile step
drafts each change made out of band as kept, and each edit a person
made directly to documentation as standing, and shows the owner the
batch in one summary, apart from the sprint's own work. The owner may
pull any change out of the batch, and walks each broken public
contract alone.

## Tests

Only a sprint's test tasks add, edit, or delete a test: the tasks of
its test stages, and the test tasks sprint certification files.
Agents run tests only inside a sprint's test stages and sprint
certification, or when a person asks for a run in their own words. A
test checks one scenario: a distinct outcome a user or the product
sees through a program, for a way a story's implementation gives or
refuses its benefit, as far as executable code carries it, or a
runtime failure of a part the product holds or depends on, paired
with a harm from the accept list. Prose has no tests.
`.ok-planner/test-state.json` maps each scenario to its test, records
each gap and each program the owner left unguarded, and carries each
story's test stamp, the git blob id of the story's file as a plan last
planned its scenarios; only `.ok-planner/bin/tests` writes it.
`testing.run` in `.ok-planner/config.json` is the project's suite
command, which runs a list of setup groups and their tests in one
run, each group on its stack, and writes one result line per test,
with its setup, call, and teardown seconds, as each finishes.

The testing standard speaks in three units. A test checks one
scenario. A setup group is the tests that share one setup and one
teardown, run one after another on one worker; a test that shares its
setup with no other test is a group of its own. A stack is one test
deployment: the budget names how many stacks run at once, and the
tests tool places each group on a stack before the run. Locks sit at
two levels, each for its own span: a group lock, which the group's
setup and teardown declare, held from the setup to the teardown, and
a test lock, which the test declares, held only while the test runs.
A lock keeps apart only holders from two setup groups, and binds
within its scope, per stack by default or machine-wide. A count or a
port is never a lock.

`testing.enabled` says how far every sprint tests, and the owner sets
it with `/ok-setup`. Under `on`, every sprint plans, writes, and
maintains tests. Under `frozen`, sprint certification runs the
existing suite and its fixers fix what the suite finds; planning makes
no offer, and plans only the rewrites and retirements each changed
story and each changed or removed runtime part needs. Under `off`, certification skips the suite, and the tests
stay in the tree, unmaintained.

`/refactor-ops` brings the tests and the tooling that runs them in
line with the guidance the suite carries, and changes what the product
does in no way: while `refactor-ops-owed.json` says a run is owed, or
when the owner names `full`, it writes and approves a sprint of its
own, scoped to the machinery `testing.enabled` lets a sprint change,
and hands it to the standard execution and sprint certification.

`/plan-sprint` sets each sprint's test scope, and execution plans
each test inside it. Under `on`, the scope re-plans each tested story
the sprint's work changes and takes each story the sprint's deltas
add, plans each runtime part the work reaches and every part with no
recorded scenario, with no offer, and `/plan-sprint` offers, in
groups, the kinds of work `testing.offers` lists: stale stories,
untested stories, and legacy test folders. The owner takes any group
whole, or none. A legacy folder
the sprint takes is sorted with no question per test: a test that
checks a planned scenario is adopted, one that enforces a rule on the
code's shape, written or inferred, is ported to a project check in
`.ok-planner/review/config.json` `checks`, one other tests need is
kept as test support, and the rest are deleted. Every other test file
stays as it stands. The next `/plan-sprint` writes each surviving
inferred rule down as a practice or retires it with its check. The
owner approves the scope with the sprint, once, not each test.

Execution plans the tests as its first stage, ahead of the build:
planners read the work items and the implementation notes beside the
code as it stands, reviews check their items, and `tests plan`
assembles the plan. No step waits on the owner: a scenario whose
outcome the sprint changes is rewritten, one whose code it removes is
retired as a gap, and a test the suite command cannot run is planned
another way or left untested, each as a call the completion report
lists for the owner's veto; an entry point no story serves becomes an
issue sprint certification files for the next `/plan-sprint`.

Execution writes the planned tests in test stages after the code
stages they test: test support tasks, test tasks, legacy tasks, the sweep,
and verify tasks, which read each new or rewritten test for a wait on
elapsed time and for the testing standard's wastes. Test stages change
no product code. Sprint certification runs the suite as one of its
find sources: it fixes the code for each failing test, reruns only the
tests each fix reaches, and ends on a whole-suite round after the last
change that passes, save each test that waits on an issue for a
promise change. A test a verifier finds at fault goes to a test task.
Every pass of the test process looks for speed, and each sprint reads
its slowest tests and setup groups for waste, so the suite gets a
little faster with each sprint. The sprint's archive step stamps
each story whose planned scenarios all have their tests written,
kept, or retired. Where `testing.enabled` is `on` or `frozen`, the
lint allows edits at test paths from a sprint's base file until
`.ok-planner/bin/review certified` passes for that sprint. A sprint
abandoned before then keeps them allowed until the owner archives or
deletes it.

## The task tracker

`.ok-planner/bin/tasks` tracks one run's tasks and the items agents file
into keyed pools, in one committed JSONL log; its index and pointer sit
under `.ok-planner/.cache/`, ignored from git. Every agent an orchestrator
dispatches against it is a vendored profile under `.claude/agents/`
(`ok-opus`, `ok-haiku`, `ok-drive`, the profile the story drivers
and confirm drivers run on, `ok-test`, the lean profile the test
support, test, verify, and speed tasks run on, which carries the
suite's rules for its role in its body, and `ok-review`, the forking
profile of sprint certification's review and of the sign-off review's
readers) that pins model and effort, and
every agent of one profile starts from one identical message that
names no task, so the first request is one cached prefix per profile,
and takes the issued task of its profile the most tasks wait on,
through their `after` lists, the oldest first among equals, with
`tasks claim --agent <profile>`; only a fork claims by id, the pass task its
root filed for it. `tasks next` issues every ready task and prints one
line per profile with the count waiting, and the drain loop at
`.claude/skills/_tasks/drain.md` starts one agent per waiting task it
has not already started one for, up to its concurrency cap; it files
nothing.

## Hard rules

- A sprint is a disparate set of work items: no theme, no order.
  Staging it is execution's job; never write a plan document from one.
- The sprint is the source of truth for its work. A promoted issue is
  settled; never read the intake to learn what a sprint meant.
- Open issues gate the work they bear on, not all work; the rest stay
  queued.
- Design docs are current-state only: no changelogs, no roadmaps, no
  TODOs.
- Suite upkeep is the front door's administration (`/ok`), never a
  ceremony's job and never run from a hook; it is always a user
  action.
