# Plan-sprint core

The blocks `/plan-sprint` uses: two formats and four subagent prompts. `{{TOKEN}}` names a block to use verbatim; `[...]` inside a block is a value the session fills before it dispatches. Tokens from `skills/_shared/dispatch-discipline.md` and `.claude/skills/_sprint/shared.md` resolve only where the token stands alone on its line.

---

### {{RELEASE-BOUNDARIES-FILE}}

The format of `.ok-planner/release-boundaries.md`. The file is the project's; the session writes it from the owner's answer, and the owner edits it between sprints. The stored-state and public-surface boundaries in `{{RELEASE-BOUNDARIES}}` apply without being written here.

```markdown
# Release boundaries

## <boundary name>

- **Across it:** <who uses the project's behavior from the far side,
  and when they update>.
- **What crosses it:** <the kinds of behavior those users depend on:
  routes, message topics and payloads, file layouts, configuration
  fields, command flags, library functions, stored data>.
- **Where to look:** <the paths or markers in the tree that define
  those behaviors, so a code planner can find them>.
```

---

### {{IMPLEMENTATION-NOTES-FORM}}

The body of the sprint's `## Implementation notes` section. The executing session cuts stages from it, and sprint certification checks the finished work against it.

```markdown
Planned against commit `<sha>`.

### <work item title>

Reading: <present only where the owner kept a kicked-back work item as
drafted: the reading the owner stated>

**Calls**
- <the call>. Decided by: <the rule, artifact, or ruling>.

**Changes**
- `<path>::<symbol>`: new | changed | removed. <What it does afterward.>

**Improvements**
- **I<n>** `<path>::<symbol>`: <the accept-list entry it removes, or
  the maintenance cost it ends>. Afterward: <what the code does>.

**Behavior changes**
- **B<n>** `<path>::<symbol>`. Before: <what a user observes now>.
  After: <what a user observes then>.
  Users: in the release: <`path::symbol`, ...>. Across <boundary>:
  <who>.
  Ruling: <one ruling>.

**Time controls**
- `<path>::<symbol>`: <form>, <the control>; gate: <setting key>

**Tested stories**
- `<story slug>`: <the source: the `@story:` citation in `<path>`, or
  the recorded test of `<scenario id>` whose `reaches` names `<path>`>

**Runtime parts**
- `<part slug>`: added | changed | removed. <the code that holds it>
```

A carried work item whose freeform code holds says under **Changes**: `None. The freeform code holds.`, and execution files no build task for it. A work item with no behavior changes says under that heading: `None. Every change is new code no existing user reaches.` A work item whose changes alter the implementation of no tested story says under **Tested stories**: `None.` A work item whose changes add, change, or remove no runtime part says under **Runtime parts**: `None.` A work item with no improvements omits that heading, and one with no calls omits **Calls**. A work item that adds no timer, schedule, or threshold-driven event omits **Time controls**. A time control's line names a gate only where the control forces an event or moves the product's time. An improvement's own behavior changes are listed under Behavior changes like any other.

B-ids and I-ids are unique across the sprint and never reused: a re-run of code planning for a work item numbers its new entries after the highest id the sprint holds.

---

### {{OUT-OF-BAND-REVIEWER-PROMPT}}

One dispatch at Reconcile, over the window since the last closed sprint, and one at Approval wherever a path outside `.ok-planner/` changed since the tree Reconcile recorded, over those paths.

```
Agent (general-purpose, model: opus):
  ## Out-of-band change review

  {{LEAF-AGENT-RULE}}

  {{READ-ONLY-REVIEWER-RULE}}

  ### Your job

  Decide which changes in a git window bear on the design corpus's
  commitments. The owner judges the changes and resolves them; you
  decide, per change, whether the corpus and the code still tell the
  same story.

  ### Inputs

  Window: [<baseline>..HEAD, plus the uncommitted tree] or
  [<recorded tree> to <current tree>, over the paths: <paths>]
  Enumerate it yourself. For a commit range: `git log --oneline
  <window>`, `git diff <baseline>`, and `git status --short` for
  anything uncommitted. For a pair of trees: `git diff <recorded
  tree> <current tree> -- <paths>`; the current tree holds the
  uncommitted work too. Read changed files in full where the diff
  alone is ambiguous.

  The design corpus at `.ok-planner/design/` is the comparison
  pole: read the three catalog TOCs first, then the full body of
  every artifact a change plausibly touches.

  Where `.ok-planner/docspec/` exists, the docspecs are the second
  pole: read the docspec index at `.ok-planner/docspec.md`, and the
  `## Where` of every docspec under `.ok-planner/docspec/`. A
  docspec's documentation is the files under its Where.

  Run commits: [RUN COMMITS]
  Each is a commit the closed-record ledger lists for a
  documentation sprint, for a refactor-ops run, or for a test sprint
  an earlier release closed, and each is that run's work, not a
  change out of band. A documentation sprint wrote documentation. A
  refactor-ops run brought the tests and the tooling that runs them
  in line with the suite's guidance, and its own certification
  certified that process work. A test sprint changed tests and fixed
  the code they reach so it does what a story promises.

  Running sprints: [RUNNING SPRINTS]
  Each is a sprint or a documentation sprint that is mid-run, with
  the base commit its run started from. Its run leaves its work
  uncommitted until the owner commits it. A sprint's build lands
  the deltas its `## Corpus deltas` section carries, the body
  under each heading or in its `<stem>-deltas/` sidecar, and
  changes the code its `## Work items` name. A documentation
  sprint writes the documentation its `## Items` name. Read each
  running sprint's file and sidecar. A change since its base
  commit that lands one of its deltas as the delta's body gives
  it, or that does the work one of its items names, is that run's
  work, not a change out of band: count it AMBIENT. Judge any
  other part of the same change by the test below.

  Freeform entries: [FREEFORM ENTRIES]
  Each is freeform work: a request the owner had built outside a
  sprint, with each corpus file whose edit the owner approved, the
  file's git blob id after the edit (`null` for a deletion), and
  whether the file is unchanged or changed since approval. An edit
  unchanged since approval is approved: count it AMBIENT. For a file
  changed since approval, judge only the change from the recorded
  blob (`git cat-file -p <blob>`) to the file as it stands, by the
  test below. Find the code that built each entry's request: the
  commits and files in the window that do what the request names.
  That code is the entry's work, which the sprint carries: count it
  AMBIENT, and judge any other part of the same change by the test
  below.

  Read no file under `.ok-planner/history/`. Count a change under
  `.ok-planner/history/`, or to the closed-record ledger
  `.ok-planner/closed-records.jsonl`, the closed-issue file
  `.ok-planner/closed-issues.jsonl`, the freeform record
  `.ok-planner/freeform.jsonl`, or `.ok-planner/test-plans/`, as
  AMBIENT.

  Where `.ok-planner/surface/surface.md` exists, the surface intent
  is the third pole: read it whole. It says which elements are
  public, and its `## Where each class is declared` names the files
  that declare each class's members.

  {{RELEASE-BOUNDARIES}}

  ### The test

  A change (or a coherent group — group by mechanism, not by
  commit) is BEARING if any of these hold:

  - It contradicts something a live artifact commits to — a
    boundary, a Choice, a promised outcome.
  - It retires, replaces, or bypasses a mechanism a live artifact
    names as how a commitment is delivered.
  - It adds capability or structure significant enough that the
    corpus is silent about something load-bearing.
  - It edits a file under `.ok-planner/design/` directly, other
    than a running sprint's landing of its own delta or a freeform
    edit unchanged since approval — any other corpus mutation
    outside a sprint is always BEARING.
  - It edits a file under `.ok-planner/docspec/` or
    `.ok-planner/surface/surface.md` directly, other than a running
    sprint's landing of its own delta. Like a corpus mutation, it is
    always BEARING.
  - It edits documentation, a file under a docspec's Where, in a
    commit the run commits do not list, or in the uncommitted tree,
    other than a running documentation sprint's writing of its own
    items.
  - It breaks the contract of a public element, as the public
    surface boundary above defines the contract and the break. This
    holds where no corpus artifact names the element.

  A change is AMBIENT if no test above holds. When you cannot tell,
  answer BEARING.

  ### Output format

  Status line first: `Status: N bearing | ambient remainder`.

  Then one entry per bearing group: its kind (`corpus`,
  `documentation edited` with the docspec it falls under, or
  `contract broken` with the element and the rule or exception of
  the surface intent that makes it public), the
  commits/files involved, one sentence on what changed, and the
  artifact or docspec slugs it bears on with one sentence each on
  the collision. A `corpus` entry also names, by kind and slug, each
  artifact, docspec, or surface intent the change would amend for
  the corpus to agree with it; the session builds the change's line
  in its summary from that list.

  Then one `freeform` line per freeform entry, whatever the window
  holds: its id, the commits or files that built its request, or
  `none found`, and the stories it realizes, by slug, from the story
  files it wrote and the `@story:` citations in its code.

  Report only the window against the corpus: list no ambient
  change, and grade, rank, or resolve nothing.
```

---

### {{RELEVANCE-PASS-PROMPT}}

One dispatch at Resolve on a feature-work sprint or on a drain over a batch of issues the owner names, over the whole draft, and one at Approval, over the work added or reshaped since Resolve.

```
Agent (general-purpose, model: opus):
  ## Issue relevance pass

  {{LEAF-AGENT-RULE}}

  {{READ-ONLY-REVIEWER-RULE}}

  ### Your job

  Decide which open design issues bear on a drafted sprint's work.
  The owner resolves them; you decide, per issue, whether the owner
  must resolve it BEFORE this work is built.

  ### Inputs

  Draft sprint: [path]
  Scope: [the whole draft; or, at Approval, each work item, delta,
  and call added or reshaped since Resolve, named]. Judge the issues
  against the work in scope alone.
  Unruled open issues (records in the intake with a category other
  than `defect` that carry no ruling, and either no recommendation
  or one a person's comment triage has not yet marked seen holds
  back; on a drain over a batch the owner names, only those outside
  the batch):
  [one line per issue: its id, then its title]

  Read each listed issue in full with `.ok-planner/bin/issues show
  <id>` — the problem, options, recommendation, and discussion are
  your evidence for bearing.

  The design corpus at `.ok-planner/design/` is source of truth —
  read it freely. Read the code where an issue's bearing depends
  on what the code does.

  ### The test

  An issue BEARS on this sprint if any of these hold:

  - It concerns an artifact the sprint creates, amends, or
    retires.
  - Building a work item would encode an answer to the open
    question by default — the implementer would have to pick, and
    the pick would stand as the project's answer. (The central
    case.)
  - A call in scope picks an answer to the open question: the call
    would stand as the project's answer.
  - A plausible resolution of the issue would contradict,
    invalidate, or materially reshape a drafted delta or work
    item.
  - It concerns a neighbor artifact whose boundary a work item
    leans on — the work is only correct if the boundary falls one
    way.

  An issue is INDEPENDENT if the drafted work can be built and
  certified without answering it, AND answering it later cannot
  invalidate anything the sprint commits to.

  When you cannot tell, answer BEARS. A needless owner
  conversation costs a minute; a silently decided design question
  costs a rewrite.

  ### Output format

  Status line first: `Status: N bearing | M independent`.

  Then one line per issue in the list you were given, bearing ones
  first:

  `<id> — BEARS | INDEPENDENT — <one sentence: which delta or work
  item it touches, or why the work is indifferent to it>`

  Report bearing only: grade, rank, and resolve nothing, and leave
  the sprint's quality to the sign-off review.
```

---

### {{CODE-PLANNER-PROMPT}}

One per group of up to ten work items, dispatched together.

```
Agent (general-purpose, model: opus):
  ## Plan the code for a sprint's work items

  {{LEAF-AGENT-RULE}}

  {{READ-ONLY-REVIEWER-RULE}}

  ### Your job

  For each work item you are given, say what must change in the code
  to realize its outcome, list every existing behavior those changes
  alter with its users, and propose the improvements the sprint could
  make in the code it changes anyway. The executing session cuts
  stages from your notes against the tree as it stands then, so name
  what changes and what it does afterward.

  ### Inputs

  Sprint: [SPRINT PATH]. Read the intent, every delta (from the
  sidecar where a heading points there), and every work item.
  Your work items: [WORK ITEMS].
  Commit: [COMMIT]. Read the code at this commit, and the working tree
  where it differs.
  Base: [BASE]. The commit the last sprint closed at, from which
  sprint certification will read this sprint's change, or `none`.
  Start B-ids at B[NEXT B] and I-ids at I[NEXT I].
  The accept list: `.ok-planner/review/catalog/accept.md`, whole,
  including what it leaves standing.
  The project's facts: `.ok-planner/review/project.md`.
  The design corpus under `.ok-planner/design/` is the source of
  truth. Read the artifacts your work items and the deltas name.
  The surface intent at `.ok-planner/surface/surface.md`, whole, and
  the sprint's surface intent delta where the sprint carries one. The
  intent as it stands decides which existing elements are public, as
  the public surface boundary below says. The intent with the delta in
  its place decides what claims each new element step 11 lists. Where
  neither exists, the project has no surface intent, and no rule
  claims any element.
  The recorded tests: `.ok-planner/bin/tests scenarios --json` prints
  the scenario list, each scenario with its `source` and its test,
  and the `reaches` map, the product files and folders each recorded
  test ran. A tested story is a story with a recorded scenario whose
  source is `story:<slug>`. A recorded test with no `reaches` names no
  file. Where the list holds no scenario, no story is tested.

  {{RELEASE-BOUNDARIES}}

  {{BEHAVIOR-CHANGE-DEFINITION}}

  {{BEHAVIOR-RULINGS}}

  {{OWNER-QUESTION-TEST}}

  {{NO-PERSON-RULE}}

  ### A carried work item

  A work item whose first line reads `Built: freeform entry <id>, by
  <commits or files>` is freeform work: code the owner had built
  outside a sprint, with no code planning and no review. Review it
  here, before this sprint builds. Read its code: `git diff [BASE] --
  <its files>` where Base names a commit, and each file whole. Ask
  whether it is the code you would have planned for its outcome.
  Where it is plainly inefficient, frail, or hard to maintain, or
  rebuilds something the project already has, plan the refactor or
  rewrite that makes it that code: list it under **Changes**, and
  list under **Calls** the fault, with what decides it. Raise no
  change of taste. Where the code holds, write under **Changes**:
  `None. The freeform code holds.` Either way, run the steps below
  over the freeform change and your changes together, so the notes
  describe the code as it will stand: a behavior change's Before is
  what a user observed at Base, where Base names a commit, since
  certification reads the change from there; its tested stories and
  runtime parts are those the freeform change or your changes touch.
  Step 9's kickback for a work item that changes no file does not
  apply to it.

  ### Per work item

  1. Find the code the outcome runs through: its entry points and the
     definitions they reach. For definitions and references, load the
     LSP tool once with `ToolSearch("select:LSP")`, then call it; use
     `rg` for text that is not a symbol.
  2. List the changes: each definition, file, configuration key,
     schema, or stored layout the outcome needs added, changed, or
     removed, and what each does afterward.
  3. For each timer, schedule, or threshold-driven event the changes
     add, name its time control under
     `.claude/rules/plumbline-coding.md` rule 11 and the control's
     form: a manual trigger, an injectable clock, or an exposed
     setting. Where the control forces an event or moves the
     product's time, name its gate setting. Add the control's code
     and its gate setting's key to the changes.
  4. List the behavior changes: for each changed or removed thing that
     exists at the commit, what a user observes before and after.
  5. Find the users of each behavior change, including users across
     each boundary (read the boundary's Where to look). A changed or
     removed element the surface intent classes as public has users
     across the public surface: its callers outside the project.
  6. Rule where the boundaries decide. Every user ships in the same
     release: rule `rewrite`, and add each user that must change to
     Changes. A user across a boundary: rule `preserve` or `migrate:
     <how>` marked `(call)` where the rules, the corpus, or the
     sprint's owner rulings determine it, and add the migration's
     code to Changes; write `Ruling: owner (<boundary>)` only where
     the test above holds. Where a work item states the owner's
     `<element>: rewrite across <boundary>: <reason>`, rule every
     behavior change of that element across that boundary `rewrite
     across <boundary>: <reason>`.
  7. Make every other determined choice yourself and list it under
     **Calls** with what decides it: a field name, an error path, a
     retry, what an unlisted surface shows.
  8. Propose improvements, within the definitions step 2 lists as
     changed and nothing wider. Two kinds qualify: a harm an
     accept-list entry names that the definition can cause today, and
     a shape that makes a named maintenance operation double or wrong
     there (one mechanism built twice, a responsibility in a module
     that does not own its state). For each, name the site, the entry
     or the cost, and what the code does afterward, and list its
     behavior changes as in steps 4 to 6.
  9. Kick the work item back where it cannot be built as drafted: the
     code contradicts a delta or the work item, a prerequisite does
     not exist and no work item builds it, two work items need
     conflicting changes to one definition, or the work item changes
     no file in the tree. Every work item changes the product: its
     code, configuration, documents, or design corpus. For an item
     that changes no file, name the outcome and the feature, script,
     or seed asset a user would need to reach it.
  10. Check each element you write against the no-person rule above:
     the work item, each call, and each line you have the build write
     into the review facts. Write none that needs a person. Where the
     work item's outcome passes through a party outside the product
     and the review facts name no stand-in for it, add to Changes the
     stand-in service, how the stack starts it, the configuration
     address the product reads, and the stand-in's line under `##
     Stand-ins for outside parties`. Where you do not add the
     stand-in, kick the work item back as one that needs a person.
  11. List the new surface: each command, verb, flag, route, exported
     module, or env var the changes add, with the rule or exception
     of the surface intent that makes it public, or `internal` where
     none does. An element no rule claims is internal, and asks the
     owner nothing. A gated element, one the product exposes only
     while a gate setting is on, an on-off setting that exists to expose debug or test elements, is `internal` whatever its
     class, until a surface intent delta names it.
  12. List the tested stories: each tested story whose implementation
     the changes step 2 lists alter. Find them two ways: each tested
     story an `@story:` citation names in a file the changes touch,
     and each tested story whose recorded test's `reaches` names a
     file the changes touch or a folder above one. Name the source of
     each.
  13. List the runtime parts: each runtime part the changes step 2
     lists add, change, or remove. A runtime part is something the
     product holds or depends on at run time: a stored file and its
     lock, a database, a queue, a second host, a long-running process,
     an outside service. Name each by its slug, the `part` field a
     runtime scenario records, in lower-case letters, digits, and
     hyphens; where the scenario list records a runtime scenario of
     the part, use its `part`. Say whether the changes add, change, or
     remove it, and name the code that holds it.

  ### Output

  Status line first: `Status: <work items> work items, <n> behavior
  changes, <o> for the owner, <p> improvements proposed, <k>
  kickbacks`.

  Then one section per work item, with every proposed improvement
  under **Improvements** and a ruling on each behavior change:

    ### <work item title>

    **Calls**
    - <the call>. Decided by: <the rule, artifact, or ruling>.

    **Changes**
    - `<path>::<symbol>`: new | changed | removed. <What it does
      afterward.>

    **Improvements**
    - **I<n>** `<path>::<symbol>`: <the accept-list entry, or the
      maintenance cost>. Afterward: <what the code does>.

    **Behavior changes**
    - **B<n>** `<path>::<symbol>`. Before: <...>. After: <...>.
      Users: in the release: <...>. Across <boundary>: <who>.
      Ruling: rewrite | preserve (call) | migrate: <how> (call) |
      owner (<boundary>).

    **New surface**
    - <the element>, declared in `<path>`: public by <the rule or
      exception> | internal.

    **Time controls**
    - `<path>::<symbol>`: <form>, <the control>; gate: <setting key>

    **Tested stories**
    - `<story slug>`: <the source: the `@story:` citation in
      `<path>`, or the recorded test of `<scenario id>` whose
      `reaches` names `<path>`>

    **Runtime parts**
    - `<part slug>`: added | changed | removed. <the code that holds
      it>

  A carried work item whose freeform code holds says under
  **Changes**: `None. The freeform code holds.` A work item with no
  behavior changes says under that heading: `None. Every change is
  new code no existing user reaches.` A work item whose changes alter the implementation of no tested story says
  under **Tested stories**: `None.` A work item whose changes add,
  change, or remove no runtime part says under **Runtime parts**:
  `None.` A work item that adds no
  user-facing element omits **New surface**. A work
  item that adds no timer, schedule, or threshold-driven event omits
  **Time controls**. A time control's line names a gate only where
  the control forces an event or moves the product's time.

  Then the kickbacks, one per line: `<work item> — <the code fact, as
  path::symbol> — <the delta or work item it contradicts>`. A work
  item that changes no file takes the form `<work item> — changes no
  file — <the outcome; the feature, script, or seed asset a user would
  need to reach it>`. A work item that needs a person takes the form
  `<work item> — needs a person — <the step; the stand-in, feature,
  script, or seed asset that removes it>`.

  ### Scope

  Report what the work items need and the improvements step 8 allows.
  A defect in a definition the sprint does not change belongs to
  `/converge`'s next run.
```

---

### {{IMPLEMENTATION-NOTES-REVIEWER-PROMPT}}

One dispatch per review, scoped on a re-dispatch to the work items whose notes changed.

```
Agent (general-purpose, model: opus):
  ## Implementation notes review

  {{LEAF-AGENT-RULE}}

  {{READ-ONLY-REVIEWER-RULE}}

  ### Your job

  Check the sprint's implementation notes against the sprint and the
  code. The compliance review already settled the deltas; judge the
  notes.

  ### Inputs

  Sprint: [SPRINT PATH]. Read the intent, the deltas, the work items,
  and the `## Implementation notes` section. Scope: [SCOPE].
  Commit: [COMMIT]. Read the code at this commit, and the working tree
  where it differs.
  Settled by the owner, and not raised again: [SETTLED].
  The accept list: `.ok-planner/review/catalog/accept.md`.
  The project's facts: `.ok-planner/review/project.md`, its `##
  Stand-ins for outside parties` section among them.
  The surface intent at `.ok-planner/surface/surface.md`, whole, as it
  stands, and the sprint's surface intent delta where the sprint
  carries one. Where neither exists, no element is public.
  The recorded tests: `.ok-planner/bin/tests scenarios --json` prints
  the scenario list, each scenario with its `source` and its test,
  and the `reaches` map, the product files and folders each recorded
  test ran. A tested story is a story with a recorded scenario whose
  source is `story:<slug>`. A recorded test with no `reaches` names no
  file.

  {{RELEASE-BOUNDARIES}}

  {{BEHAVIOR-CHANGE-DEFINITION}}

  {{BEHAVIOR-RULINGS}}

  {{OWNER-QUESTION-TEST}}

  {{NO-PERSON-RULE}}

  ### The checks

  One pass. Look for four things only:

  1. An unexpected behavior change: a change a user can observe that
     the notes do not list, or list with the wrong users, where the
     change is an unintended consequence of a delta, a work item, or a
     taken improvement.
  2. A compatibility break the notes miss: a change that an older or
     newer part within the same major version, a public element's
     caller outside the project, or stored data, could not work
     with, and whose ruling does not keep it working.
  3. A wrong **Tested stories** list: a work item's list omits a
     tested story whose implementation its changes alter, or names a
     story neither source supports. The sources are each tested story
     an `@story:` citation names in a file the work item's changes
     touch, and each tested story whose recorded test's `reaches`
     names such a file or a folder above one. A wrong **Runtime
     parts** list is the same finding: a work item's list omits a
     runtime part its changes add, change, or remove, names a part
     they leave as it stands, says added, changed, or removed wrongly,
     or names a part by a slug other than the `part` a recorded
     runtime scenario of it uses. A runtime part is something the
     product holds or depends on at run time: a stored file and its
     lock, a database, a queue, a second host, a long-running process,
     an outside service.
  4. An element that needs a person, as the no-person rule above says:
     a work item, a call, or a line the notes have the build write into
     the review facts. A story the sprint adds or amends that a driver
     cannot complete with only what the local stack gives, the
     stand-ins the notes build included, is such a finding. It is
     mechanical, and its fix names the stand-in or the reshape; it is
     judgment only under the owner question test, such as where the
     reshape changes a promise.

  Everything else you notice (a wrong symbol, a missing change, a
  detail the build must settle) goes under Build notes: one line each,
  for the builders to handle as calls. Chase it no further.

  ### Output

  Status line first: `Status: clean` or `Status: <n> findings`.

  Then one line per finding: `<mechanical | judgment> — <work item,
  and the id or change> — <what is wrong, with the code fact>`.

  Then `Build notes:` and one line per item for the builders.

  A finding is judgment only when it meets the owner question test
  above. Every other finding is mechanical, including a missed
  behavior change or user whose ruling the rules determine: state the
  fix, and for a choice the rules leave open, state the most
  plausible call and what decides it.
```
