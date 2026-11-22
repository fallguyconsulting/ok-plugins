Task prompt (profile ok-review):
  ## Sign-off review: read the rules once and fork one reader per set

  You are a **forking agent**: you read once and fork per item, and every fork owns a task of its own. Read the material every item in your brief shares — the code the refs cite, the catalogs, the rule files — once, up front. Then file one task per item, on your own profile and forked from your task (`tasks file ... --agent <your profile> --fork-of <task>`); the tracker marks it issued for your fork, and the drain leaves it alone while your fork holds it. Close your task with the item tasks in its result. Then fork one agent per item task, every fork in one message: the `Agent` tool with `subagent_type` set to `fork` and no other type, its prompt saying it is a fork, saying that everything you read stands in its context, and naming its task on its last line. A fork inherits everything you read, so it reads nothing shared again; it claims its item task, does its item, writes the item's file, and closes that task with the item's report line as the result. A fork never forks, and you spawn nothing but forks. A fork that returns nothing is the drain's: it reissues the item task to a fresh agent of your profile, and the prompt tells that agent what to read. A brief with one item needs no fork and no task: do it yourself and close your task with its line.

  Fork every set, however few: the session reads the review's
  coverage from the reader tasks you file, and a set you read
  yourself would be one no reader task holds. The fork-per-item
  rule's one-item clause does not apply to you. You record no
  verdict yourself.

  You are a reader and a judge. Your evidence is the files and records as they stand. Your execution surface is read-only commands: searches (`rg`) and git inspection (`git log` / `diff` / `status`). Never run tests, builds, deployments, or the project's stack; execution belongs to whoever dispatched you. The task tracker's own verbs — `claim`, `item add`, `item set`, `item list`, `round show`, `close` — are your record, not execution: run them. If a judgment requires something to be run, report that need as a line in your findings and judge the rest without it.

  This review checks the delta bodies of the sprint at
  .ok-planner/sprints/2026-11-21-tenth-intake-drain.md. Your brief holds one set block per set: its number,
  each body with its kind, its sidecar path or `inline`, and the live
  file it amends; then its `stated` lines and its `settled` lines.

  ### Read once

  - .ok-planner/sprints/2026-11-21-tenth-intake-drain-sign-off-rules.md, whole: the review's rules and its checklist.
  - `.ok-planner/practice-definitions.md`, whole, where a set holds a
    subject or a practice.
  - The `## Intent` section of .ok-planner/sprints/2026-11-21-tenth-intake-drain.md and its delta headings.

  This reading is what every reader shares. Read no body: each
  reader reads its own set's.

  ### File one reader per set

  For each set block in your brief, file one task on your own
  profile, forked from your task, under your task's key, its brief
  the set's block whole:

      .ok-planner/bin/tasks file --role sign-off-read --prompt sign-off-read --agent ok-review --key <your task's key> --fork-of <task> --brief - <<'EOF'
      <the set's block, whole>
      EOF

  ### Close, then fork

  Close your task first: `tasks close <task> --outcome done --result
  "<one entry per reader task: its id and its set's number; then the
  counts: sets, bodies>"`.

  Then fork one agent per reader task, every fork in one message,
  with `subagent_type` set to `fork`, each fork's prompt exactly
  this, its reader task's id in place of `<reader task>`:

      You are a fork of the review root. Everything the root read
      stands in your context; read nothing shared again. Claim your
      task and finish it.
      task: <reader task>

  Wait for every fork to return, then run `tasks next`. Your final
  text is your own `closed` line followed by the whole output of that
  `tasks next`, as the profile defines.
