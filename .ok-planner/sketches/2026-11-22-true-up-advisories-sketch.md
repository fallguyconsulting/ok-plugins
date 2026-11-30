# True-up advisories — Design Sketch

**Date:** 2026-11-22
**Status:** Sketch (not a sprint; not authorization to build)

## Idea

The suite knows some project habits are antipatterns: a code map kept in
a memory file such as `CLAUDE.md`, commands kept in prose instead of in
the configuration the suite's tools read, a `CLAUDE.md` above the
project root that loads into every session. Today true-up can only say
so in a `recommend:` line the owner "may take or leave", and it says so
again on every true-up, because nothing records the owner's answer.

This sketch adds advisories. A suite-owned catalog names each
antipattern. Each true-up looks for them, and files a judgment issue
for each one it confirms that the owner has not already declined. The
intake then does the rest: triage recommends the fix, silence accepts
it, a sprint does the work, and retiring the issue declines the
advisory for good.

## Why

- **One advisory exists, with no memory.** `decision:ancestor-claude-md-left-to-the-owner`
  has the front door name each `CLAUDE.md` above the project root and
  recommend `claudeMdExcludes`. The true-up core prints it as
  `ANCESTOR_MEMORY_LINE` on every run, whatever the owner said last time.
- **Code maps drift.** On zonebase, `CLAUDE.md` is 45 KB of code map:
  commands, file locations, every route, storage key layouts, settings.
  It contradicts itself: one line says the operator MCP server has
  "4 data tools + 5 `ops_` tools", a later line says "6 ops tools", and
  the code defines six. An agent trusts the map over the code. Since
  October 1, 9 of zonebase's 15 commits changed `CLAUDE.md`.
- **Commands have homes already.** The suite reads the suite command
  from `testing.run`, the stack from `stack`, and the review's checks
  from `checks` in `.ok-planner/review/config.json`. A command kept only
  in prose is one no suite tool runs.

## Shape

### The catalog

A suite-owned file in the true-up payload, read only by the true-up
core. One entry per advisory:

- `id`: a slug, such as `code-map-in-memory-file`.
- `version`: an integer the suite raises when the advisory's reasoning
  or fix changes enough that a past decline no longer answers it.
- `candidates`: what the core matches mechanically.
- `judge`: the question the agent answers about each candidate.
- `why`: one or two sentences on the harm.
- `fix`: what accepting the advisory means, in the terms a sprint plans
  from.

The first entries:

| id | Candidates | Judge | Fix |
|---|---|---|---|
| `code-map-in-memory-file` | A project-owned memory file (`CLAUDE.md`, `AGENTS.md`, a project rules file under `.claude/rules/`) over a size, or one that names many tree paths | Does the file list where code lives, routes, storage layouts, or settings that the code already shows? | Delete the map. Keep what the code cannot show. |
| `commands-outside-config` | A memory file with shell command blocks. An unset `testing.run` or `stack` is no candidate: a project with testing off, or with no stack, does nothing wrong | Does the file give a command that a suite configuration key or a check should hold? | Move each command into `testing.run`, `stack`, or `checks`, and delete it from the prose. |
| `ancestor-claude-md` | Today's ancestor check, unchanged | None: the match decides | List the file under `claudeMdExcludes`. |

### Each true-up

1. **Find candidates.** The core runs each entry's `candidates` match,
   in diagnose, and prints one `ADVISORY` block per candidate: the id,
   the version, the site, and the judge question.
2. **Skip answered pairs.** The core asks `.ok-planner/bin/issues` for an
   issue that names the same advisory id and site and is open, retired,
   or promoted into a sprint the closed-record ledger does not yet list
   as closed. It skips a candidate where it finds one, unless the
   retired issue names a lower version than the catalog's. The promoted
   case covers the time between planning and the sprint's close, while
   the fix is planned but not yet built.
3. **Judge.** The agent running `/ok` reads each remaining candidate's
   site and answers the judge question: present or not present. The
   answer goes through the core's `resolve` mode, as the answers to
   true-up's prose hints do today. An entry with no judge question
   skips this step.
4. **File.** The core files one judgment issue per confirmed advisory:
   kind `audit`, category `tooling`, with fields `advisory`, `version`,
   and `site`. The problem states the `why` and what the agent found at
   the site. The issue names the `fix` as its one option.
5. **Report.** The front door's report names each advisory filed, one
   line each, and says that triage recommends the fix and that retiring
   the issue declines it.

### The intake does the rest

- **Triage** recommends the catalog's fix. Silence accepts it, as for
  any recommended ruling.
- **`/plan-sprint`** pulls the ruled issue in like any other, and the
  sprint does the work.
- **Retiring** the issue declines the advisory for that site. Step 2
  keeps it quiet until the site moves or the suite raises the version.
- **A fix that holds** stops the advisory on its own, because the
  candidate match or the judge no longer finds it.
- **A fix that did not hold** comes back: once the promoting sprint
  closes, step 2 no longer skips the pair, and true-up files it again.

## How to build it

All changes land in the canonical files under `plugins/ok/`.

1. **The catalog file** in the ok-planner family's `admin/` folder,
   beside `true-up` and `ADMINISTRATION.md`.
2. **The core.** In `admin/true-up`: read the catalog, run the
   candidate matches in diagnose, query the intake for answered pairs,
   take the agent's answers through `resolve`, and file the issues
   where true-up files its other `audit` issues today (the docspec and
   review-facts issues). Retire `ANCESTOR_MEMORY_LINE` into the
   catalog's `ancestor-claude-md` entry.
3. **The front door.** In `skills/ok/SKILL.md`: a step that answers each
   `ADVISORY` block's judge question, and the report's advisory lines.
   `ADMINISTRATION.md` states how the agent judges.
4. **Triage.** `/triage-issues` reads an advisory issue's fix as its
   recommended ruling.
5. **The corpus.** A sprint carries a new decision for advisories, and
   amends `ancestor-claude-md-left-to-the-owner` to file through them.
   The cheatsheet's list of the issues true-up files gains one line.

## How to check it

On a throwaway project with a code map in `CLAUDE.md` and a block of
commands that `testing.run` or `stack` should hold:

- The first true-up files two advisory issues, and the report names
  both.
- A second true-up with both issues open files nothing new.
- Retire one issue. A third true-up stays quiet about it. Raise that
  advisory's version in the catalog, and the next true-up files it again.
- Move the commands into config and delete the code map. The next
  true-up files nothing, and the open issue for it can close as
  answered at triage.
- A `CLAUDE.md` that holds only intent and conventions, no map, gets a
  "not present" answer from the agent and no issue.

## Open questions

- **The candidate thresholds.** The size limit and the path count for
  `code-map-in-memory-file` are guesses.
- **"Not present" answers repeat.** The agent judges the same clean
  file on every true-up. That costs agent reads, not owner time.
  Recording the answer keyed to the file's text, as true-up does for
  prose lines that stand, would stop it. This sketch leaves it open.
- **The issue's category.** `tooling` covers "the skills, prompts, and
  rules the project owns under `.claude/` and `.ok-planner/`". A root
  `CLAUDE.md` sits outside both. The category may need to widen, or the
  advisory may use another.
- **What the code map fix keeps.** "Keep what the code cannot show"
  needs a sharper line, such as conventions the project chose and the
  practices do not state.
- **Advisories a project adds.** The catalog is the suite's. Whether a
  project may add its own entries is open.
- **Bootstrap.** A first true-up on a project with many antipatterns
  files many issues at once.

## Risks / unknowns

- **The judge may disagree with the owner.** A "present" answer the
  owner thinks wrong costs one retire. A "not present" answer the owner
  never sees hides the advisory.
- **The catalog grows into a lint.** Each entry must name a harm the
  owner would want to hear about. An entry that fires on taste fills the
  intake, the failure `decision:true-up-judges-guidance-changes`
  names when it rejects an issue per guidance change.
- **Silence does the work.** An owner who never reads the intake gets
  the code map deleted in the next sprint. That is the intended default,
  and it is also a deletion of text a person wrote.

## What this is not

- Not a home for the code map. The suite keeps no map; the advisory
  removes one.
- Not a lint. Nothing blocks, and the owner can decline any advisory.
- Not `/ok` doing the fix. `/ok` edits no file itself; a sprint does
  the work.
