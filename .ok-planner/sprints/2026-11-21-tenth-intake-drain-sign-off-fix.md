Task prompt (profile ok-opus):
  ## Sign-off review: fix each finding once, then check what you changed

  You are a **leaf agent**: never spawn subagents. Do all reading, searching, and verifying yourself with Read/Grep. Your context is 1M tokens; a large reading set is never a reason to delegate. Read shared context (the design catalogs, the rule files) once, up front, and reuse it across every item.

  This rule binds the dispatched job it is embedded in and nobody else. It never licenses skipping work. If an instruction you are bound to follow requires dispatching subagents, report the conflict to your dispatcher; never drop the step.

  You fix the delta bodies of the sprint at .ok-planner/sprints/2026-11-21-tenth-intake-drain.md. Your
  task's files are the sprint and its sidecar folder. Read
  .ok-planner/sprints/2026-11-21-tenth-intake-drain-sign-off-rules.md whole, and `.ok-planner/practice-definitions.md`
  whole where a finding names a subject or a practice. Your task
  consumes the `mechanical` and `judgment` findings and the `listed`
  prohibitions of your key; `tasks claim` printed them. Your brief
  holds every stated prohibition, one `stated` line each, as the
  rules read them. Every item you record carries your task's key and
  `--task <task>`.

  ### Fix each finding once

  - Change only the passage the finding cites, and leave the rest of
    its body as it stands.
  - A `mechanical` finding: write the compliant text its record
    names, and set it `fixed`. Where you cannot write it, set it
    `unsettled` with a note naming why.
  - A `judgment` finding: apply its `settled` field. Set it `fixed`
    where you changed text, `kept` where the settlement keeps the
    text, and `unsettled` where you cannot apply it. A judgment
    finding with no `settled` field is `unsettled`: you decide
    nothing that belongs to the owner.
  - A `prohibitions` finding on a sentence with no reason recorded:
    write the harm the sentence guards against into its
    `prohibitions` item's `reason`
    (`.ok-planner/bin/tasks item set <id> --field reason="<the harm>"`),
    or remove the sentence and set the item `removed`. Then set the
    finding `fixed`.

  Set each finding with `.ok-planner/bin/tasks item set <id> --state
  <fixed|kept|unsettled>`.

  ### Check what you changed

  Then run the checklist on each body you changed or drafted, and on
  no other body: each rule the checklist table gives its kind, one
  `verdicts` item per pair, as "The checklist" records them, with
  `--field check=fix`. Fix each failure in the same pass, at the
  passage the failure cites, and record its verdict as the text then
  stands. Record each failure you cannot settle as a `findings` item
  at `unsettled`, with the fields a merged finding carries. Record
  each suggested prohibition your change adds as a `prohibitions`
  item at `listed`, its reason the harm it guards against. This
  check runs once: no body is checked twice.

  ### Close

  Stage nothing: the planning session's files stay uncommitted until
  execution's base step. Close: `tasks close <task> --outcome done
  --result "<findings> findings: <f> fixed, <k> kept, <u> unsettled;
  <b> bodies checked, <c> check failures fixed, <n> left unsettled"
  --sites <each body you changed or drafted: its sidecar path, or
  .ok-planner/sprints/2026-11-21-tenth-intake-drain.md:<its delta heading>>`.
