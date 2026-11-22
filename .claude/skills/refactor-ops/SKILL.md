---
name: refactor-ops
description: "ONLY activated by explicit /refactor-ops slash command. Never auto-triggered by conversation content. Brings the project's tests and the tooling that runs them in line with the testing guidance the suite carries, through a sprint it writes, approves, and hands to the standard execution."
argument-hint: "[full]"
---

# Refactor the ops machinery

`/refactor-ops` brings a project's ops machinery in line with the guidance the suite carries, without changing what the product does. The ops machinery is the part of the project that runs and checks the product without being the product: its tests, and the tooling and configuration that exist only to run and check the product. The verb writes an ordinary sprint under `.ok-planner/sprints/`, with work items, implementation notes, and a test scope, and no corpus delta. The owner's invoking the verb is the sprint's approval, so the verb writes the approval mark itself and hands the sprint to the standard execution, whose certification checks it as it checks any sprint.

**The invocation** takes one optional argument, `full`. With no argument, the verb runs only while true-up's record, `.ok-planner/refactor-ops-owed.json`, names a run owed. With `full`, it audits whether or not the record names one.

**The verb asks the owner nothing while it runs.** Where it meets a choice reasonable owners would make differently, it files a judgment issue for `/plan-sprint` and goes on with the rest. Every file it writes lies under `.ok-planner/`: the sprint, its run `<name>-refactor.jsonl`, its prompts `<name>-refactor-plan.md` and `<name>-refactor-review.md`, the groups file `tests groups` writes, and the issues it files through `.ok-planner/bin/issues`. Each of these files shares the sprint's name as its prefix, so the sprint's archive step moves them with it.

**The product changes only by a testability change**, a product change that exists only so a test proves an outcome more cheaply and that changes no outcome a user sees. `{{REFACTOR-OPS-BOUNDS}}` in `prompts.md` names the machinery's boundary, the testability changes, and the tier each testing state sets. A removal action for a created record, and any change to a story's outcome or to a public element's contract, becomes a judgment issue instead.

The blocks live beside this body: `prompts.md` holds `{{REFACTOR-OPS-PLANNER-PROMPT}}` and `{{REFACTOR-OPS-REVIEWER-PROMPT}}`, and `{{REFACTOR-OPS-BOUNDS}}`, which both prompts transclude. A `{{TOKEN}}` names a block to use verbatim, from `prompts.md` in this folder, `.claude/skills/_sprint/shared.md`, `.claude/skills/_shared/dispatch-discipline.md`, `.claude/skills/plan-sprint/core.md`, or `.claude/skills/plan-sprint/sprint-document.md`, and resolves only where the token stands alone on its line. Every agent is a task in the task tracker at `.ok-planner/bin/tasks` under the profile `ok-opus`, and every drain uses the drain loop at `.claude/skills/_tasks/drain.md`. Below, `<name>` is the sprint's filename without `.md`, `<sprint>` is `.ok-planner/sprints/<name>.md`, and `<run>` is `.ok-planner/sprints/<name>-refactor.jsonl`.

## 1. Preconditions

Run `ls .ok-planner/bin/tasks .ok-planner/bin/issues .ok-planner/bin/review .ok-planner/bin/tests .claude/agents/ok-opus.md`. Where it reports one missing, say that `/ok` materializes it, and stop.

Run `git status --porcelain`. Where it lists a path outside `.ok-planner/`, refuse: name each such path, and say that the verb starts only on a tree whose every change outside `.ok-planner/` is committed, because execution's base step counts each such path as the run's own work. Stop. A renamed path counts as both its old and its new path.

## 2. The gate

Run `.ok-planner/bin/review owed` and `.ok-planner/bin/review owed --json`. Where either refuses, relay its message whole and stop: the record is malformed, and the message says how to restore it.

- Where `review owed` prints `nothing owed` and the invocation does not name `full`, say in one line that nothing is owed, that true-up writes the record when a suite release changes the guidance the machinery follows, and that `/refactor-ops full` audits anyway. Stop.
- Otherwise go on. Keep each area the JSON object names with its `at` stamp, and each area's reasons, for the planner's brief and for the sprint's `Owed:` line. A `full` run with no record standing keeps none.

## 3. The tier

Run `.ok-planner/bin/tests enabled`. Where it refuses for want of `testing.enabled`, relay its message, say that `/ok` writes the key, and stop. It prints the testing state, `on`, `frozen`, or `off`, which sets the tier `{{REFACTOR-OPS-BOUNDS}}` gives: the whole machinery under `on`; the machinery but no test file under `frozen`; and the stack tooling the drive uses, with the stack lines of `.ok-planner/review/project.md`, under `off`.

## 4. The run

**Resume a run that stands.** Sort each `.ok-planner/sprints/<name>-refactor.jsonl` by its sprint, `.ok-planner/sprints/<name>.md`:

- Where the sprint does not stand, the run stopped before its planner wrote the sprint: it is this verb's unfinished run.
- Otherwise run `.ok-planner/bin/review approved --sprint .ok-planner/sprints/<name>.md`. Where it refuses for want of an approval mark, the run is this verb's unfinished run.
- Where it exits 0, the run handed its sprint over. The sprint awaits execution or its certification where no `.ok-planner/sprints/<name>-certified.txt` stands and `.ok-planner/bin/review closed --kind sprint --json` lists no entry whose `name` is `<name>.md`. True-up's record clears only when that certification passes, so a new run would audit the same guidance again.

Where a handed-over sprint awaits execution or its certification, say so in one line naming it, hand over its goal line whole, as `{{PLANNING-HANDOFF}}` in `.claude/skills/_sprint/shared.md` gives it for a sprint with `<goal path>` set to that sprint's path, and stop: the run audits nothing. Otherwise, where a run is unfinished, take its name, run `.ok-planner/bin/tasks use <run>`, then `.ok-planner/bin/tasks retry --all`, and go on below with each task that closed `done` standing. Where no run is unfinished, start a new run.

**Name a new run.** The sprint's path is `.ok-planner/sprints/<date>-refactor-ops.md`, `<date>` the output of `date +%Y-%m-%d`. A name is taken where `.ok-planner/sprints/` holds a file of that name, where `.ok-planner/bin/review closed --kind sprint --json` lists an entry whose `name` is that file name, or where `.ok-planner/bin/review closed --kind archived --json` lists `sprints/<that file name>`. Read nothing under `.ok-planner/history/`. Where `review closed` refuses, relay its message, say that `/ok` materializes the tool, and stop before writing anything. Where `<date>-refactor-ops.md` is taken, use `<date>-refactor-ops-<n>.md`, `<n>` the lowest integer from 2 whose name is free. Open the run:

```bash
.ok-planner/bin/tasks init <name>-refactor --file .ok-planner/sprints/<name>-refactor.jsonl
```

Either way, run every registration and config below, again on a resumed run:

```bash
.ok-planner/bin/tasks agent register ok-opus
.ok-planner/bin/tasks config set item_states '{"refactor": ["open"], "support": ["open"], "tradeoffs": ["open", "filed"], "calls": ["open"], "review": ["open", "resolved", "standing"]}'
.ok-planner/bin/tasks config set field_types '{"refactor": {"kind": "text", "slug": "text"}, "support": {"path": "text", "change": "text"}, "tradeoffs": {"id": "text", "category": "text", "title": "text", "options": "list", "artifacts": "list"}, "calls": {"site": "text", "choice": "text"}, "review": {"site": "text", "fix": "text"}}'
.ok-planner/bin/tasks config set calls '[{"pool": "calls", "latest": true}]'
```

Then, for each of `{{REFACTOR-OPS-PLANNER-PROMPT}}` as `refactor-plan` and `{{REFACTOR-OPS-REVIEWER-PROMPT}}` as `refactor-review`, write the block, its transclusions resolved and `[SPRINT PATH]` filled with `<sprint>`, to `.ok-planner/sprints/<name>-<role>.md`, and register it: `.ok-planner/bin/tasks prompt register <role> <that path>`. The blocks live under `.claude/skills/refactor-ops/`, and `review prompt` reads only the review estate's prompts, so the session resolves each token itself.

Below, `<owed>` stands for each kept area with its reasons, as `owed: <area> (<reason>; ...), ...`, or `owed: none: a full run with no record standing`.

## 5. The plan and its review

On a resumed run, where `.ok-planner/bin/tasks status` lists an open task, the retry at step 4 reopened it: drain first, before any step below files a task, so no task this step files runs beside one the retry reopened.

1. **The planner.** Where no `refactor-plan` task of the run has closed `done`, and no task that first drain ran closed `partial` or `blocked`, file it: `.ok-planner/bin/tasks file --role refactor-plan --prompt refactor-plan --agent ok-opus --key plan --files <sprint> --brief "testing: <the state step 3 printed>; <owed>"`. Drain. A planner task that closes `partial` or `blocked`, the one that first drain ran among them, is refiled whole once with `.ok-planner/bin/tasks refile <task>`, and drained again. Where the refile closes short too, name its result to the owner and stop: the next `/refactor-ops` resumes the run.
2. **The reviewer.** File one reviewer task per round, `<n>` counting from 1 past the rounds a resumed run already holds, as `.ok-planner/bin/tasks report` lists them: `.ok-planner/bin/tasks file --role refactor-review --prompt refactor-review --agent ok-opus --key review:<n> --brief "review task <the latest done planner task's id>; testing: <the state>; <owed>"`. Drain. List the findings: `.ok-planner/bin/tasks item list --pool review --state open --json`.
3. **The send-back.** Where the round's findings list is empty, go on to step 6. Otherwise, while fewer than two send-backs have run, refile the planner once with every open finding: `.ok-planner/bin/tasks refile <the latest done planner task> --brief "testing: <the state>; <owed>; revise task <that task>: <each finding: its id, its site, and its fix>"`. Drain. Mark each finding `resolved` with `.ok-planner/bin/tasks item set <finding> --state resolved`, then run step 2 again for the next round, which reads the plan afresh.
4. **What still stands.** After the second send-back's round, mark each finding that round recorded `standing` with `.ok-planner/bin/tasks item set <finding> --state standing`. The plan stands as the last round left it: each standing finding becomes a judgment issue at step 7, and the bounds pass of the sprint's certification catches an overstep that remains.

Below, the planner's items are the items of the latest planner task that closed `done`: the entries of `.ok-planner/bin/tasks item list --pool <pool> --json` whose `task` is that task's id.

## 6. The test scope

Write the sprint's `## Tests` section in place of the `pending` the planner left there.

- Under `on`, run `.ok-planner/bin/tests groups --sprint <sprint> --refactor-ops`, with `--refactor` and the `slug` of each planner `refactor` item of `kind` `story`, `--refactor-parts` and the `slug` of each of `kind` `part`, and `--support` with one `<path>=<change>` for each planner `support` item. Leave out each flag that would carry no value.
- Under `frozen`, run `.ok-planner/bin/tests groups --sprint <sprint> --frozen --refactor-ops`, with `--support` as under `on`, and no other flag.
- Under `off`, run no `tests groups`.

Where `tests groups` refuses, it names each refused value: refile the planner once, as step 5's send-back does, with the refusal as its one finding, drain, and run the verb again. Where it refuses a second time, relay the refusal and stop: the next `/refactor-ops` resumes the run.

The section holds the state line, `on`, `frozen`, or `off`, then `Scope: refactor-ops`, then the `Owed:` line: `Owed: <area> <at>, <area> <at>` for each area step 2 kept, its `at` stamp as the record holds it, or `Owed: none` on a `full` run with no record standing. Sprint certification reads the `Scope:` line to apply a refactor-ops run's rules, and clears from the record only the areas the `Owed:` line names at the stamps it names. Under `on` or `frozen`, the section then records the scope as `{{SPRINT-DOCUMENT-TEMPLATE}}` in `sprint-document.md` gives it, from what the verb printed: `Groups taken: none`, since a refactor-ops run takes no offer; each refactor story with its reasons; the runtime parts, from the runtime planner's brief line; `Unguarded programs: none`; each test support change the verb printed; and the groups file's path. Where the verb prints `nothing to plan`, write the state line, the `Scope:` and `Owed:` lines, `Groups taken: none`, and `Plan: none: nothing to plan; kept: <n> test files, left as they stand`, with the count the verb's `kept` line prints.

## 7. The judgment issues

Each planner `tradeoffs` item at `open`, and each `review` finding at `standing`, becomes one judgment issue. First run `.ok-planner/bin/issues list`: where an open issue already carries the item's `id`, file nothing for it. Otherwise file it with `.ok-planner/bin/issues file --from -`, one JSON object on stdin in the format `{{ISSUE-FILE-FORMAT}}` in `.claude/skills/_shared/artifact-definitions.md` gives:

- `kind`: `audit`.
- For a tradeoff: `category` from the item, `product-intent` for a removal action, or a change to a story's outcome or to a public element's contract, `tooling` for every other tradeoff; `id`, `title`, `artifacts`, and `options` from the item, each option a `{"text": ...}` object, a string option written as `{"text": "<the string>"}`; and the item's body as the `problem`.
- For a standing finding, which records only its `site`, its `fix`, and a body: `category` `tooling`; `id` `refactor-ops-<the finding's site as a slug>`; `title` `Settle the refactor-ops review's standing finding on <the site>`; `artifacts` `[]`; `options` `[{"text": "<the finding's fix>, made by a later run"}, {"text": "the plan stands as the last review round left it"}]`; and the finding's body as the `problem`.
- Either way, the `problem` ends by saying that the `/refactor-ops` run of `<sprint>` met the choice and went on without it.

Where `issues file` refuses, relay its message for that item and go on with the rest. Mark each filed tradeoff `filed` with `.ok-planner/bin/tasks item set <item> --state filed`. Keep each filed issue's id for the report.

## 8. The approval mark

Record the commit, `git rev-parse HEAD`, and the tree, the id that `GIT_INDEX_FILE="$(git rev-parse --git-path ok-planner-window-index)" sh -c 'git read-tree --empty && git add -A && git write-tree'` prints, as `/plan-sprint` section 3 computes it. Write both into the sprint's last line of `## Intent`, in place of the line the planner left there: ``Reconciled against commit `<sha>`, tree `<tree>`.`` Then write the approval mark at the top of the sprint file, above its title, as YAML frontmatter: a `---` line, then `approved: <the output of date +%Y-%m-%d>`, then a `---` line. Write the mark last, so a run that dies earlier leaves an unmarked sprint that step 4 resumes.

## 9. The handoff

Follow `{{PLANNING-HANDOFF}}` in `.claude/skills/_sprint/shared.md`, with `<goal path>` set to `<sprint>`. Step 1 refused a tree with a path outside `.ok-planner/`, so the handoff finds none and hands over the goal line.

## 10. The report

Tell the owner, one line each:

- what is owed: each line `review owed` printed at step 2, or that the run is `full` with nothing owed;
- the testing state and the tier it set;
- each work item's title, and the test scope's line: the refactor stories and parts, the test support changes, or `nothing to plan`;
- each issue step 7 filed, by its id and title, and each open issue it found already filed;
- each planner `calls` item, its `site` and its `choice`, for the owner's veto: a vetoed call becomes an issue the owner files for the next `/plan-sprint`; the sprint's render steps also carry each call of `<run>` into the completion report's calls table;
- the goal line, whole, as the handoff gives it.

Then stop. The approved sprint is this verb's terminal artifact, and its own execution boilerplate describes how execution works.

<!-- Materialized by ok-planner v32.1.0 — suite-owned; overwritten on true-up; do not hand-edit. -->
