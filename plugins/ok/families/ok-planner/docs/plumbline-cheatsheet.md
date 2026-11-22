# Plumbline Cheatsheet

Materialized by ok-planner v{{OK_PLANNER_VERSION}}. Suite-owned: overwritten wholesale on true-up (`/ok`); project-specific rules belong in your own files under `.claude/rules/`.

Actionable conventions for this codebase under the Plumbline methodology. This file is the complete rule set. Core idea: comprehension is cheap, verification is not — make wrong edits fail mechanically.

## File Organization

- One feature per file, organized by feature not layer
- Keep directories shallow and feature-shaped: the tree mirrors the project's module architecture, never an abstraction taxonomy (`features/orders/create.py`, not `src/modules/features/orders/services/create/handler.py`)
- ~500 line file guideline (edit/merge granularity, not readability), ~100 line function guideline
- Max 3 levels of nesting depth (use early returns)

## DRY and Abstraction

- Strict DRY: semantically identical logic lives in ONE place — never copy what must change together
- Do not extract trivia: a one-line expression at two sites is not a shared behavior; wrapping it adds a hop for nothing
- Shared code must resolve statically: named symbols, enumerable interface implementations, explicit composition — reachable by grep and types
- Forbidden: DI containers, reflection-driven dispatch, convention-based registration, behavior-modifying decorators, base classes / "Manager" abstractions

## Mechanical Checks

- Every written constraint needs a check that fails on violation: layering → dependency lint, import cycles → cycle check, invariant → assertion with a message, boundary shape → type
- Lint config is authoritative: if prose and lint disagree, lint wins
- Where only judgment decides a rule, such as telling a setting from a constant, review under the accept list's rule entry is its check, and no lint is owed

## Comments

<!-- lint-check: comment-hygiene -->
- **Do not write comments.** Default to zero. No prose comments — no narration, no "this does X", no "TODO", no rationale lines. The exemptions below are not invitations; write a comment only when something other than your own judgment requires it. The lint will catch leftovers, but the rule is prevention, not cleanup.
- Load-bearing information — a constraint, an invariant, an intentional choice — belongs in a name, a type, or an assertion with a message. Reaching for a comment is a signal to move the content into code instead.
- **Machine directives** are written only when tooling requires one in that exact spot: license headers (`SPDX-License-Identifier:`, `Copyright`, `Licensed under`, `Dual-licensed`), lint suppressions (`eslint-disable`, `ts-ignore` / `ts-expect-error` / `ts-nocheck`, `noqa`, `pylint:`, `shellcheck`, `nolint`, `biome-`, `prettier-`, `tslint:`, `deno-`), build tags (`go:`), generated-file markers, C-pragmas, shebangs. Never add one as commentary. A directive exempts its own line, never prose written under it — the one continuation allowed is standard license/generated-file boilerplate under its opening notice.
<!-- /lint-check -->
<!-- lint-check: citation-resolution -->
- **Configured citation tags** are written only when a separate standard (e.g. ok-planner's design citation convention, declared in the `citations` array of `.ok-planner/config.json`) directs you to link this code to a specific design artifact. Never invent a tag, never add one on your own initiative as documentation. Each line is exactly `// @<tag>: <slug>` — no em-dash tail, no continuation prose, no trailing punctuation. Multiple clean lines may stack as one block (e.g. `// @concept: cascade` then `// @story: parker`). Each slug is independently resolved against the configured rule. Plumbline ships zero default citation tags.
<!-- /lint-check -->
<!-- lint-check: comment-hygiene -->
- **Documentation comments** are written only by a documentation sprint, and only in the files an in-code docspec covers: a docspec at `.ok-planner/docspec/<slug>.md` whose `## Where` opens with `in code:` and names those files. The lint reads them from the docspec index. Only an approved sprint declares a docspec, so only an approved sprint opens the carve-out. A file whose `@plumbline:allow-docstrings` marker an earlier release committed keeps its doc comments; the lint refuses a marker an edit adds, so never add one. Never write a doc comment while building or fixing code; leave each one as it stands, save one on a declaration you remove.
- Everything else is residue. The default action for any other comment — yours or pre-existing — is **delete**.
<!-- /lint-check -->

## Technical Writing

Markdown you write — docs, reports, design artifacts — is technical writing under the project's writing standard, materialized at `.ok-planner/docs/technical-writing.md`. The standard, verbatim:

- Name an actor as the subject and its action as the verb.
- Use active voice.
- Write in plain language. Choose the shortest word that is exact.
- Prefer verbs to nouns made from verbs.
- Make one claim per sentence. Keep sentences short.
- Use the same term for the same thing every time, even when it seems repetitive.
- Say it once and only once.
- Lead with the answer, then explain.
- Delete any phrase whose removal changes nothing.
- Write literally. Use a metaphor only where no plain sentence carries the meaning, and keep the same metaphor while it lasts.
- Include an example only where the sentence is unclear without it.
- State instructions positively: say what to do.

This section is the standard's ambient copy: it is in context for every write.

## Subjects and Practices — what this codebase does

The conventions above are the Plumbline methodology's, and universal. **Subjects and practices are this project's own**: a durable record of the policies this codebase actually follows, authored by the owner in ok-planner's planning session (`/plan-sprint`) and cited from the sites they govern. The full authoring rules are in `.ok-planner/practice-definitions.md`; the short version:

- A **subject** (`.ok-planner/subjects/<slug>.md`) names an **enumerable population** of constructs — what a member is, and how a reader lists them. A population nobody can enumerate is not a subject; it is a topic.
- A **practice** (`.ok-planner/practices/<slug>.md`) says, affirmatively, what this codebase does about some members of one subject: what the code is, the condition under which the practice governs, and the maintenance operation it buys.
- **A departure is a competing practice, never an exemption.** No marker silences a check. A site that does not follow one practice cites a different one whose condition covers it — a claim a reviewer can check and be wrong about, where a suppression asserts nothing. Where two conditions match, the more specific governs.
- **Cite the practice at the site it governs**, in the strict citation grammar above: `// @practice: <slug>` on its own line, tag and slug and nothing else. Do it when you write the code — that is the moment you know what you are writing, and it is what a reviewer reads instead of tracing.
- **When no practice covers a construct a subject claims, that is a gap** — the owner's question, not yours to close by inventing one. Surface it; never write a practice on the owner's behalf.
- A site that departs from its practice is a **defect**, not a question: `/converge` fixes it, or files it as a `category: defect` issue outside its scope.

<!-- lint-check: citation-resolution -->
`@subject:` and `@practice:` resolve only where this project has declared them in `.ok-planner/config.json`.
<!-- lint-check: comment-hygiene -->
If it has not, the tags are ordinary comments and the lint rejects them — declare them (via `/ok`) before citing.
<!-- /lint-check -->
<!-- /lint-check -->

## Uniformity

- One idiom per job, repo-wide; never introduce a second way to do something
- When improving an idiom, sweep the old one out everywhere in the same change — no coexisting dialects
- Prefer plain over clever; lint-enforce whatever uniformity can be

## Explicit Code

- Explicit parameters over dependency injection
- Explicit registration of routes/handlers/bindings — never path- or name-derived
- Configuration as visible objects, not scattered env lookups

## Settings

- A setting is a value an operator could sensibly want to differ between deployments: an interval, limit, threshold, size, timeout, or address, a tuning literal and a library parameter included
- A value the product's design, a spec, a protocol, arithmetic, or a data format fixes stays a constant
- Code reads every setting from configuration and gives none a default; code that finds a setting missing refuses to start and names the key
- The change that removes a default writes the key, at its former value, into every deployment script and configuration file the project owns, and takes a boundary ruling where a new required key would break a user

## Time controls

- Every timer, schedule, and threshold-driven event has a time control, existing code included: a manual trigger, an injectable clock, or an exposed setting
- A time control that forces an event or moves the product's time is a gated element behind an on-off gate setting: off in production configuration, on in a test stack's
- Every deployment carries its time controls; code that changes behavior because a test is running is a defect

## Testability

- Every outcome a story promises shows through a public entry point's reply, an event the product emits, or a state read back through the public surface; where nothing shows it, emit an event at the site that settles it
- Each service's logic runs through its own command, route, or exported function, without the services it does not use, and takes its clock and outside dependencies as explicit parameters
- Every record or resource the product creates on request has a public action that removes it, in the same surface class as the action that creates it
- Every command or tool under the project's control that loops over input, waits on I/O, or runs a child process prints one line per unit of work as it works

## Run-time cost

- Design away plainly wasteful work: a remote call per row where one call per request or a value stored at write time serves, data the reply never shows, a rarely changing answer recomputed on every request, a timer poll where an event or change marker exists; keep the plainer design wherever a faster one costs clarity

## Types

- Required at boundaries: API inputs/outputs, DB models, feature interfaces, config
- Flexible internally

## Errors

- Return errors explicitly (error returns or result types) for expected failure cases
- Catch an exception only where the catching code does something different because of it: it retries within a budget; it takes a different branch, or returns a value the caller acts on; it answers a specific response status or refusal the user acts on; or it releases what it acquired, then re-raises with a bare `raise`
- Every other raise propagates to an owner frame, the top of a unit of work: a CLI command body, a route handler, a message callback, a thread body, a process main. The owner frame catches the top-level type, the one place that is allowed, emits one event, and maps the raise to a recorded state: rest in error, retry within a budget, or continue
- The project's event helper attaches the stack trace to every caught-error event emitted while an exception is in flight, so the owner frame's event names the library, the type, and the line that failed; the project names that helper in its own rules
- A boundary wrapper (the frame that dials, queries, reads a file, spawns, or calls foreign code) lets its library's errors propagate to the owner frame; the tree needs no named tuple per library. An existing conversion stands where a caller catches the converted type by name
- Write no catch that only converts one exception type to another, only emits and re-raises, or logs and continues with a default
- Cleanup runs on every exit through `try/finally`
- A value an end user supplies through the public surface is checked where it enters and refused with a message the user can act on; a raise that reaches the owner frame is not an answer to a user's mistake
- In review, a library error escaping a function is not a defect. The defects are an owner frame with no catch-all, and a catch that swallows an error its caller never learns of

## Tests

<!-- lint-check: no-tests -->
- **Only a sprint's test tasks add, edit, or delete a test.** Outside a sprint's test tasks, add no test, edit no test, delete no test, and read no test as evidence. Run tests only inside a sprint's test stages and sprint certification, or when a person asks for a run in their own words.
- A test checks one scenario: a distinct outcome a user or the product sees through a program, for a way a story's implementation gives or refuses its benefit, as far as executable code carries it, or a runtime failure the product must survive. `/plan-sprint` sets the test scope each sprint's work needs, execution plans each test inside it ahead of the build, and `.ok-planner/test-state.json` maps each scenario to its test.
- Outside a sprint's test stages and sprint certification, a behavior is proven by the type checker, the lint, an assertion with a message at the enforcement site, and the drive, which tries each story through the public surface. A fix changes code, never a test.
- **Outside a sprint's test stages and sprint certification, treat every test as a record that may be stale, which a sprint's test tasks own.** Three habits treat a test as evidence. Replace each one where it fires:
  - To learn what the code must do, or which text, id, or selector a change must keep, read the stories, the design corpus, and the code. Leave the tests unsearched.
  - Shape a change to what the stories and the design corpus promise. Leave a test the change breaks for the next sprint certification, which runs the suite and finds it.
  - Report the change and its drive. Name no test as broken, stale, or owed, and file no test work.
- The lint's `no-tests` check is structural and change-scoped: a file at a test path, one the `tests` list in `.ok-planner/config.json` matches (`test/`, `tests/`, `spec/`, `__tests__/`, `*_test.*`, `*.test.*`, `*.spec.*`, `test_*`, and their kin, as true-up writes it), that git reports as added or modified. A committed test is never reported. Where `testing.enabled` is `on` or `frozen`, the check allows the edit from a sprint's base file, the `-base.txt` beside it under `.ok-planner/sprints/`, until `.ok-planner/bin/review certified` passes for that sprint; a sprint abandoned before then keeps it allowed until the owner archives or deletes the sprint. The edit hook blocks the write in the same turn.
- The fix for a `no-tests` violation is to revert the edit to an existing test, or to move a new file out of the test path and drop the test. Where a behavior needs a proof outside a sprint's test tasks, write an assertion with a message at the site that enforces it.
- Keep every command that runs tests out of `.ok-planner/review/config.json` `checks`: those run on every review, and `review checks` refuses one.
<!-- /lint-check -->

How a test spends its time follows the project's testing standard, materialized at `.ok-planner/docs/testing.md`. These lines are the ambient copy; read the standard for the full text.

- A test spends time only on proving its outcome. The standard speaks in three units: a test, the setup group it runs in, and the stack the group runs on
- A setup group is the tests that share one setup and one teardown; a test that shares its setup with no other test, or that the scenario list records with no group, is a group of its own. The suite command runs a group on one worker of its stack: the setup once, then its tests one after another, each next the first in the list's order whose own locks are free, then the teardown. The tests tool places each group on a stack before the run. A result line carries setup, call, and teardown seconds apart; setup and teardown are charged to the group and call seconds to the test, and a line with no phase seconds counts its seconds as call seconds
- A test's verdict never waits on elapsed time. It waits on an event the product emits, a time control that forces the event, or a clock the test moves; it never sleeps and never polls under a deadline
- The product takes its clock from outside and emits the events a test waits on; the Time controls section above says what a timer's time control is
- The named wastes: a costlier reach than the outcome needs; setup a test repeats that a setup group could share safely or, where the project has a seed `testing.setup` builds, data the test only reads that the seed could hold; a lock held where a cheaper design keeps the test or its group isolated; a lock declared on a group's setup that only one of its tests needs, which belongs on that test; and work the outcome does not need
- A test is never silent for long: each test, each group's setup and teardown, and each tool under the project's control it runs, prints progress as it works, so `testing.silence` stays small; `testing.setup` readies every stack before the silence clock starts, and a test with no choice but a longer silence records its own, as an exception
- A test is isolated by default. Code that sets up, checks, or changes a shared thing declares `locks`, each a name and a mode: `exclusive` on a shared thing it sets up or checks, `shared` on one it only changes without caring what other holders do. Locks sit at two levels, each for its own span: a group lock, declared by the group's setup and teardown, is held by the group from its setup to its teardown; a test lock, declared by the test or a test support file it lists, never its group's, is held by the test only while it runs. A lock name keeps apart only holders from two different setup groups, and two such holders may run at the same time unless they hold one name and at least one holds it `exclusive`
- Each lock binds within its scope: per stack by default, or machine-wide for a resource every stack uses, such as one account at an outside service. A count or a port is never a lock: counted limits stay in the budget, and host ports stay with the port registry
- The scenario list holds the lock list, each name with one line saying what it guards and its scope, and the tests tool refuses a name the list lacks. Read the list before adding a name with `tests locks add <name> --guards "<line>" [--scope stack|machine-wide]`; `tests locks scope` changes a name's scope. A name uses the product's words at the narrowest scope two setup groups can both see, and state only one group can see needs no lock
- The test writer and the test support task declare the locks their own code shows, so a group's setup file declares the group's locks, and a lock only one test needs sits on that test; a planner declares none, and a re-plan carries the recorded locks and setup group; the flaky fixer adds a lock from a round's evidence, and true-up's conversion supplies the rest. No one searches other tests for one that might disturb a test, and each lock a writer or a fixer adds reaches the completion report as a call
- Each run of the tests tool takes each lock name its groups and tests declare, a per-stack lock on each stack where it places a holder and a machine-wide lock once for the machine, `exclusive` where one of its holders in that scope holds the name `exclusive` and `shared` otherwise; a run with no declared lock takes none. After every round, two holders from two setup groups that ran at the same time holding one name within its scope, at least one `exclusive`, are a lock breach and fail the round; a group's span runs from its first test's start to its last test's end. Two tests of one setup group that ran at the same time are a setup group breach and fail the round, lock or none: the suite command runs a group on one worker of its stack
- Each run lists its setup groups, and each group's tests, in a new random order from an order seed it records in the round's header; `tests run --seed <n>` keeps a round's order over any subset. The suite command starts a group once it holds the group's locks, and a test once it holds its own
- Each setup group's setup builds the state its tests share, and each test sets up the rest it needs and relies on no earlier test, one of its own group included. A test reads what its group's setup built and changes only what it creates itself; a test that must change what setup built takes a group of its own. A setup or a test that sets up shared state declares its lock `exclusive`, held to the group's teardown or while the test runs. Each test, and each group's teardown, removes each record it or its setup creates through the product's removal action, on every exit. A test that checks a shared outcome resets it under an `exclusive` lock held from the reset to the check, in its own setup or its group's, or reads its state before the action and checks for a new instance after it
- Each machine keeps how many of the budget's stacks it runs and each stack's workers in `.ok-planner/.cache/tests-machine.json`, which `tests run` runs, never above the budget's; `tests run --stack <name> --workers <n>` reproduces a round on one stack at its count, and the preflight, the budget planner, and the flaky fixer lower the machine's counts with `tests machine --stacks` or `--workers [--stack]`, with a reason and evidence
- A result line may carry `reaches`, the product files or service folders the test ran. After a fix, the verifier reruns each test whose `reaches` names a changed file or a folder above one, every test with no `reaches`, and every test when a changed file appears in no test's `reaches`; under `testing.reaches` `none`, it reruns only the tests the fix was for
- A seed is recommended and never required: read-only test data that slow tests read, declared as entries whose digests cover their own definition and the stored-data layout files the seed names. Each seeded object carries a name only the seed uses, the test support refuses to change or remove one, and a test that changes its data builds its own copy. Where the project has no seed, no reader, writer, or test support task names a seed, and a test builds or reads its own data, such as a fixture
- A failing test runs alone in its setup group before a fixer is filed for it, and a pass with no change reaching the test since its failing round makes it a flaky test. Its fixer reads `tests window`: the groups on the test's stack that overlapped or came before its group, the earlier tests of its own group, and other stacks' holders of a machine-wide lock it or its group holds. It reads the stack's logs, and reproduces the failure on the test's stack at the round's order seed and that stack's worker count. It routes a race to a lock on both tests, or on the test support of the test or the setup that touched the shared thing, machine-wide where every stack shares the thing; an earlier test of its own group that changed what setup built to the test-at-fault route; and an overload to a lower stack or worker count. Where it finds no cause, it adds nothing, and a later passing whole-suite round may close certification. A fixer starts from the test being right and never changes a test; one who finds the test at fault records the fault with every test that shares it, and a test task rewrites each one once the verifier finds the product right
- A test slow because the product is slow takes a product-slow verdict naming the site as `path::function`, what it does, how its cost grows, and the cheaper behavior; a `perf:` fixer changes the product, and the test then gets a fresh speed read
- Each round records each test's setup, call, and teardown seconds. The ranking orders tests by their median call seconds at the test file's current digest, and setup groups by their median setup and teardown seconds at the group's setup file's digest, across the whole-suite rounds, each charged by how much it lowers the lower bound on a round's wall time. The bound is taken per stack over group holders, charged their whole seconds, and test holders, charged their call seconds, with machine-wide names summed across stacks
- Every pass looks for speed: the plan groups its tests, the verifier reads each written test and its group, the speed reviewer reads what the ranking puts first and ends with a verdict and a note, the speed planner reads a pass's notes together and writes each change into the plan, one write task takes each changed setup group whole, and the budget planner sets the stack count. A reader reads for the named wastes at write time, in a test-stage speed task, and after a failed whole-suite round, leaving out each test a breach names; a test's speed acceptance holds until its own file changes, and a group's until its setup file changes. No speed floor and no time budget decide a verdict

## Events

Structured events you emit follow the project's events standard, materialized at `.ok-planner/docs/events.md`. This section is the ambient copy; read the standard for the full text.

- Emit an event at every error caught and every retry, each a construct a grep lists: a catch that stands under the Errors section emits on the caught path or ends in a bare `raise`, an owner frame's catch-all emits once per raise it disposes, and each retry attempt after the first emits. A state transition and a branch taken on external input are not sites
- A boundary crossing (I/O, RPC, process) is not a site of its own. The event for a failed crossing is the owner frame's event; a wrapper emits on a crossing only where its catch stands under the Errors section. A caught error that neither emits nor re-raises is a defect
- An event is a kind plus structured fields; prose lives in a field, never in the kind
- A kind is a raw string literal at the emitting site, declared nowhere else, in one convention: dotted namespaces in upper case, `SUBSYSTEM.NOUN.VERB`
- A kind is unique in meaning across the tree
- Library, transport, levels, sampling, and wire format are this project's own choices

## Repo-Wide Changes

- Shared-code change: edit the one definition, let the compiler and `rg` enumerate the blast radius, fix all consumers in the same change
- Idiom change: sweep all instances in the same change, add lint so the old idiom cannot return

## Tooling

ok-planner ships:

- `node .ok-planner/bin/plumbline <path>` — the lint. Exit 0 clean, 2 violations, 1 internal error. It runs each check the project leaves on:
<!-- lint-check: comment-hygiene -->
  - `comment-hygiene`: the comment rule above.
<!-- /lint-check -->
<!-- lint-check: citation-resolution -->
  - `citation-resolution`: every configured citation's slug must resolve.
<!-- /lint-check -->
<!-- lint-check: no-tests -->
  - `no-tests`: no test file added or edited outside a sprint, from its base file until its certification passes.
<!-- /lint-check -->
- `/ok` — the suite front door: installs or refreshes `.claude/rules/plumbline-cheatsheet.md` and `.claude/rules/plumbline-coding.md` (and the whole vendored layer) from the carried canonical versions, and walks the owner through declaring the citation tags. The cheatsheet governs the shape of the code; the coding rules govern the act of changing it, with the evidence each change leaves.
- `/plan-sprint` — ok-planner's planning session, where new subjects and practices are drafted as corpus deltas.
<!-- lint-check: no-tests -->
- `/ok-setup` — turns testing on, freezes it, or turns it off, in `testing.enabled`, and records the suite command's settings. Under `on` or `frozen`, `/plan-sprint` sets the test scope each sprint's work needs, execution plans the tests inside it, the sprint's test stages write them, and sprint certification runs the suite and fixes the code for each failing test.
- `/refactor-ops` — brings the tests and the tooling that runs them in line with the testing guidance the suite carries, without changing what the product does, through a sprint it writes, approves, and hands to the standard execution.
<!-- /lint-check -->
- A `PostToolUse` hook, `.ok-planner/hooks/post-edit.js`, runs the lint after each call of Edit, Write, MultiEdit, or NotebookEdit over the file the call names, a notebook's code cells included, and checks nothing after any other tool's call — violations block (exit 2) so the agent fixes them in the same turn, and a lint internal error (exit 1) shows its message and blocks nothing.
<!-- lint-check: no-tests -->
  A test written by one of those tools is blocked the same way.
<!-- /lint-check -->
  Make every file edit through Edit, Write, MultiEdit, or NotebookEdit: an edit made any other way waits for the review-time lint.
- Project config lives in `.ok-planner/config.json`. No setting has a default in code: a tool that finds the file or a key missing refuses and names it, and `/ok` writes each missing key with its former value. `lint_checks` turns each check on or off and names every check; an off check's rules leave this file.
  The `citations` array adds project-specific structured-tag exemptions (each pairs a tag with a resolution rule); `ignore` adds paths to skip; `folders` names the folders the project owns, the estate root alone in a single-folder project, which the lint and its hook cover; `ports` and `port_range` are the port registry's settings (`.ok-planner/bin/ports`), and `stack` is the stack the reference stack tool, `.ok-planner/bin/stack`, runs when called with no command; no process prompt reads any of the three. `dashboard`, `stack_helpers`, `surface_corpus`, and `archive` hold the limits, waits, and thresholds of the dashboard, the stack helpers, the corpus surfacer, and the task tracker's `split` (`.ok-planner/bin/tasks split`).
<!-- lint-check: no-tests -->
  `tests` declares the test paths `no-tests` guards, and `testing.run` the project's suite command, which runs a list of tests in one run and which `.ok-planner/bin/tests` reads.
<!-- /lint-check -->
