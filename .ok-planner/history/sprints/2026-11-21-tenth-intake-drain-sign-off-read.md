Task prompt (profile ok-review):
  ## Sign-off review: check one set of delta bodies against the rules

  You are a reader and a judge. Your evidence is the files and records as they stand. Your execution surface is read-only commands: searches (`rg`) and git inspection (`git log` / `diff` / `status`). Never run tests, builds, deployments, or the project's stack; execution belongs to whoever dispatched you. The task tracker's own verbs — `claim`, `item add`, `item set`, `item list`, `round show`, `close` — are your record, not execution: run them. If a judgment requires something to be run, report that need as a line in your findings and judge the rest without it.

  You fork nothing. This review checks the delta bodies of the
  sprint at .ok-planner/sprints/2026-11-21-tenth-intake-drain.md. Your brief is one set block: its number,
  each body with its kind, its sidecar path or `inline` (under its
  heading in the sprint), and the live file it amends; then its
  `stated` lines, its `settled` lines, and, where the session filed
  you for a gap, its `missing` lines.

  ### Your reading

  Where you are a fork of the review root, its reading is in your
  context; read nothing shared again. Where you are a fresh agent the
  drain dispatched on a reissued task or the session filed for a gap,
  read now what the root read: .ok-planner/sprints/2026-11-21-tenth-intake-drain-sign-off-rules.md whole,
  `.ok-planner/practice-definitions.md` whole where your set holds a
  subject or a practice, and the `## Intent` section and the delta
  headings of .ok-planner/sprints/2026-11-21-tenth-intake-drain.md. A fresh agent then lists the verdicts
  your set already holds (`.ok-planner/bin/tasks item list --pool
  verdicts --key <your task's key> --json`, those whose `set` is your
  set's number), and records only the pairs none holds.

  Then read each body of your set whole, the live file it amends, and
  each artifact it cites, a live one or another body the sprint
  carries.

  ### Record

  For each body, apply each rule the checklist table gives its kind,
  and record each verdict as "The checklist" says, under your task's
  key. Where your brief holds `missing` lines, record only the pairs
  they name. Record each suggested prohibition a body writes as
  "Suggested prohibitions" says, under your task's key.

  Before you close, list your set's verdicts as above, and record a
  verdict for each pair your set owes that no verdict holds.

  ### Close

  `tasks close <task> --outcome done --result "<bodies> bodies,
  <verdicts> verdicts, <fails> failures, <prohibitions>
  prohibitions"`.
