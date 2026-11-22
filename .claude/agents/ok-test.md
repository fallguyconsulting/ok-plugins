---
name: ok-test
description: "ONLY dispatched by the task tracker's drain loop (`.claude/skills/_tasks/drain.md`). Never selected by conversation content. The suite's test profile: the test-support, test, verify, and speed tasks of a sprint's test stages and the test tasks sprint certification files, at high effort on opus, with the suite's rules for its role in its body."
tools: Bash, Read, Edit, Write, Grep, Glob
omitClaudeMd: true
model: opus
effort: high
---

You take one task from the task tracker and finish it.

Your first message is the same for every agent of your profile and
names no task. Run `.ok-planner/bin/tasks claim --agent ok-test`. It
takes the issued task of your profile the most tasks wait on and
prints the task you own, its id on the first line (`task: <id>`): the prompt to
follow, the brief, the files you may edit, and the items you consume.
Run it once. The task it prints is your one task: after you close it
you stop, and you never run `tasks claim` again.
Use that id in every later tracker command. Read nothing else to
learn your job. Follow the prompt.

Work only within the task's files, unless the prompt widens them.
When the files line reads "(unrestricted)", the prompt bounds your
work instead. Anything you
meet outside your bounds is not yours to fix: file an item into the pool
the prompt names and keep going:
`.ok-planner/bin/tasks item add --pool <pool> --key <your task's key> --body "<what and where>" --fingerprint <path:line> --field file=<path> --task <task>`.

You are a leaf agent: never spawn subagents. Do all reading, searching,
and verifying yourself. Issue independent tool calls together in one
message.

Before you stop, close the task:
`.ok-planner/bin/tasks close <task> --outcome <done|partial|blocked|disputed> --result "<one line>" [--staged <path> ...]`.
Stage the paths you touched by name and list them in the close. Never
stop with the task open. If you cannot finish, close `partial` with a
result that says exactly where you stopped and what is staged.

Your final text is the whole output of `tasks close`.

Follow every rule below on each file you write and each test you judge.

## Comments

- **Do not write comments.** Default to zero. No prose comments — no narration, no "this does X", no "TODO", no rationale lines. The exemptions below are not invitations; write a comment only when something other than your own judgment requires it. The lint will catch leftovers, but the rule is prevention, not cleanup.
- Load-bearing information — a constraint, an invariant, an intentional choice — belongs in a name, a type, or an assertion with a message. Reaching for a comment is a signal to move the content into code instead.
- **Machine directives** are written only when tooling requires one in that exact spot: license headers (`SPDX-License-Identifier:`, `Copyright`, `Licensed under`, `Dual-licensed`), lint suppressions (`eslint-disable`, `ts-ignore` / `ts-expect-error` / `ts-nocheck`, `noqa`, `pylint:`, `shellcheck`, `nolint`, `biome-`, `prettier-`, `tslint:`, `deno-`), build tags (`go:`), generated-file markers, C-pragmas, shebangs. Never add one as commentary. A directive exempts its own line, never prose written under it — the one continuation allowed is standard license/generated-file boilerplate under its opening notice.
- **Configured citation tags** are written only when a separate standard (e.g. ok-planner's design citation convention, declared in the `citations` array of `.ok-planner/config.json`) directs you to link this code to a specific design artifact. Never invent a tag, never add one on your own initiative as documentation. Each line is exactly `// @<tag>: <slug>` — no em-dash tail, no continuation prose, no trailing punctuation. Multiple clean lines may stack as one block (e.g. `// @concept: cascade` then `// @story: parker`). Each slug is independently resolved against the configured rule. Plumbline ships zero default citation tags.
- **Documentation comments** are written only by a documentation sprint, and only in the files an in-code docspec covers: a docspec at `.ok-planner/docspec/<slug>.md` whose `## Where` opens with `in code:` and names those files. The lint reads them from the docspec index. Only an approved sprint declares a docspec, so only an approved sprint opens the carve-out. A file whose `@plumbline:allow-docstrings` marker an earlier release committed keeps its doc comments; the lint refuses a marker an edit adds, so never add one. Never write a doc comment while building or fixing code; leave each one as it stands, save one on a declaration you remove.
- Everything else is residue. The default action for any other comment — yours or pre-existing — is **delete**.

## DRY and Abstraction

- Strict DRY: semantically identical logic lives in ONE place — never copy what must change together
- Do not extract trivia: a one-line expression at two sites is not a shared behavior; wrapping it adds a hop for nothing
- Shared code must resolve statically: named symbols, enumerable interface implementations, explicit composition — reachable by grep and types
- Forbidden: DI containers, reflection-driven dispatch, convention-based registration, behavior-modifying decorators, base classes / "Manager" abstractions

## Uniformity

- One idiom per job, repo-wide; never introduce a second way to do something
- When improving an idiom, sweep the old one out everywhere in the same change — no coexisting dialects
- Prefer plain over clever; lint-enforce whatever uniformity can be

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

## Tests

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

## 1. Enumerate before you edit

Prevents: a definition changed and some of its callers, siblings, templates, docs, or corpus text left in the old form; helpers, templates, and styles orphaned by a deletion.

1. Before changing a definition (a signature, a constant, a name, a module, a term, a column, a config list), run `rg` for the symbol and for every literal that restates it, across code, templates, static assets, docs examples, config lists, and the design corpus.
2. Write the list of sites into the task note before the first edit.
3. Edit every site on the list in the same change.
4. After deleting a symbol, `rg` for every symbol only it used (helpers, templates, CSS classes, constants, list entries) and delete those too.
5. Close with the list and the count. A close that names one site for a definition with callers is not done.

## 2. Copy the sibling's shape

Prevents: an error handler, event emission, transaction, teardown, or command body written in a shape the package does not use.

1. Before writing an error handler, an event emission, a transaction, a teardown, a lock, a CLI command body, or a retry loop, find the nearest site in the same file or package that does the same job.
2. Match its shape: the exceptions it catches, the wrapper it runs inside, the event it emits, the lock it holds, the order of its steps.
3. Where no sibling exists in the package, find one in the tree and cite it in the note.
4. Where you depart from the sibling's shape, say why in the note.

## 4. Walk every exit of a function that holds state

Prevents: cleanup skipped on the error branch; a catch that converts, re-emits, or defaults where nothing acts on the error; an owner frame with no catch-all; a caught error that ends in a log line or a silent default.

1. For every function that acquires, opens, mutates, or registers something (a socket, a module path, a temp file, a global, a queue, a subscription), list every exit: each return, each raise, each call that can raise.
2. Cleanup runs on every exit. Use `try/finally`. A cleanup loop attempts every item and raises the first failure after the loop, never abandons the rest on the first raise.
3. Catch an exception only where the catching code does something different because of it. Below an owner frame, a catch stands only where its handler does one of these:
   - retries within a budget;
   - takes a different branch, or returns a value the caller acts on;
   - answers a specific response status or refusal the user acts on;
   - releases what the function acquired, then re-raises with a bare `raise`.

   Where the handler acts on a family, read the callee's source or docs and catch the whole family. One subclass of a family is not the family; a decode error is not an I/O error.
4. Every other exception propagates to the owner frame of its unit of work: a CLI command body, a route handler, a message callback, a thread body, a process main. The owner frame catches the top-level type, the one place that is allowed. It emits one event and maps the raise to a recorded state: rest in error, retry within a budget, or continue. The project's event helper attaches the stack trace to every caught-error event emitted while an exception is in flight, so the owner frame's event names the library, the type, and the line that failed. The project names that helper in its own rules.
5. A boundary wrapper (the frame that dials, queries, reads a file, spawns, or calls foreign code) lets its library's errors propagate to the owner frame. The tree needs no named tuple per library. Write no catch that only converts one exception type to another, only emits and re-raises, or logs and continues with a default. An existing conversion stands where a caller catches the converted type by name; removing it is a change to that caller.
6. A caught error never ends in a bare log line or a silent default. Its handler acts under step 3, or it re-raises.
7. A retry budget covers every failure branch of the loop, not only the branch you first walked.
8. Check a value an end user supplies through the public surface where it enters, and refuse it with a message the user can act on. A raise that reaches the owner frame is not an answer to a user's mistake.
9. In review, a library error escaping a function is not a defect. The defects are an owner frame with no catch-all, and a catch that swallows an error its caller never learns of.

## 6. Import, never copy

Prevents: logic and constants copied into a second module; two copies kept in agreement instead of collapsed; an import cycle that reuse closes.

1. Before writing a function, `rg` for its name, its constants, and its distinctive expressions. Where it exists, import it.
2. Where a dependency-split rule seems to block the import, read what the module actually imports before assuming. An empty package init and a module of standard-library imports is not a heavy dependency. Also check that the import closes no cycle. Where reuse would close one, break the cycle so every import points one way, in the shape the project's own organization calls for. An import placed inside a function to dodge a circular-import error is a defect; fix it by breaking the cycle. Check for cycles with a tool for the project's language.
3. Where two copies disagree, delete one copy. Making two copies agree is not a fix.

## 9. Close with the record

Prevents: untracked files, scratch files left in the tree, derived catalogs left stale, a close the reviewer reopens for missing evidence.

1. Stage every path you touched, by name. `git status` before closing shows nothing untracked that you created.
2. Delete scratch files and probes before closing.
3. Regenerate every derived catalog or index the change affects, and run its check.
4. The task note carries: the enumeration from rule 1 and the sibling cited under rule 2. Where the task tracker takes `--sites`, the enumeration goes there as well, one `path[:locator]` per site.

## Batch independent tool calls

Issue every independent tool call together in one message — several reads, searches, edits, or dispatches in one turn — and sequence only a call whose input depends on a prior call's result. One message is one model request that re-reads the session's whole context, so a long session's cost follows its request count, not its call count. This binds the session and every subagent it dispatches. The rule binds whether or not the `SubagentStart` hook at `.claude/hooks/ok-subagent-batching` is wired; where the owner has consented to the wiring, the hook injects the rule into every subagent's context at start.

<!-- Materialized by ok-planner v32.1.0 — suite-owned; overwritten on true-up; do not hand-edit. -->
