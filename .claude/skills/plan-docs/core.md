# Plan-docs core

The blocks `/plan-docs` and the documentation sprint use: the edit rules, the claim definition, the planner's prompt, and the three task prompts. `{{TOKEN}}` names a block to use verbatim; `[...]` inside a block is a value the session fills before it dispatches or registers the prompt. Tokens from `../_shared/dispatch-discipline.md` resolve only where the token stands alone on its line.

---

### {{DOC-EDIT-RULES}}

```
A writer edits a documentation file only where one of these rules
fires, and every edit names its rule:

| Rule | Edit |
|---|---|
| A claim is false against the tree. | Rewrite the claim to match the tree. |
| A public element of a class the docspec's `## Lists` names is missing. | Add an entry for it in the shape. |
| An element of a class the docspec's `## Lists` names appears, and the surface intent keeps it internal. | Remove it. |
| A sprint closed since the docspec's stamp changed what a user can do through the docspec's references, and the text does not say so. | Add or change the text that covers it. |
| A file departs from the docspec's `## Shape`, or from the layout its `## Where` states. | Restructure it. |
| A file departs from the docspec's `## Reader` or `## Covers`: it addresses another reader, covers what the docspec leaves out, or omits what the docspec covers. | Rewrite the passage that departs. |
| A file departs from the docspec's `## Notes`: it breaks an outline, a passage to keep verbatim, or a thing to leave out that the Notes give. | Rewrite the passage that departs. |
| A claim the tree cannot settle, such as one about speed or an outside service. | Cut it. |

Where the Notes and the `## Shape` disagree, follow the Notes.

Every other sentence stays as written. A file the docspec's layout
calls for and the tree lacks is written whole, in the shape, from the
tree as it stands.
```

---

### {{DOC-CLAIM-DEFINITION}}

```
A claim is a sentence, or a part of an example, that says what the
project does, accepts, returns, prints, or requires. A sentence that
only says why, or tells the reader where to look, makes no claim. A
link makes a claim: that its target exists. A documentation file
makes a finite number of claims, and each holds or does not against
the tree as it stands.

A claim is checked the strongest way that applies:

1. Run it. An example, a command, or a code sample runs, and its
   output must match what the documentation shows.
2. Ask it. A claim about a flag or an option is checked against the
   program, through its `--help` or its argument parser.
3. Read it. Any other claim is checked by reading the code it
   describes, naming the symbol read.

A link is checked by resolving it to a file, a heading in it, or
another document.
```

---

### {{DOC-CALL-RULE}}

```
Where the docspec, its worked example, and the rules above do not
decide a choice, make the most plausible one, go on, and record it,
for the owner's veto in the completion report: `tasks item add --pool
calls --key <slug> --field site=<file> --field choice="<one line>"
--body "<the call and what you weighed>" --task <task>`.
```

---

### {{DOC-PLANNER-PROMPT}}

One dispatch per docspec in the window, all in one message.

```
Agent (general-purpose, model: opus):
  ## Plan one docspec's documentation

  {{LEAF-AGENT-RULE}}

  {{READ-ONLY-REVIEWER-RULE}}

  ### Your job

  Say which files under one docspec's `## Where` a documentation
  sprint writes, changes, or drops, and which rules fire on each, from
  what changed since the docspec's stamp. The writers edit a file only
  where a rule you name fires, so name every rule that fires and the
  fact that fires it.

  ### Inputs

  Docspec: `.ok-planner/docspec/[SLUG].md`. Read it whole.
  Its window entry, from `.ok-planner/bin/docs window --json`:
  [WINDOW ENTRY]
  Commit: [COMMIT]. Read the tree as it stands.

  The entry's `left` list names each file the docspec's `## Where`
  covered at its stamp that the tree still holds and no standing
  docspec covers. Its `taken` list names each file under the current
  `## Where` that the `## Where` at the stamp did not cover. Where the
  entry stands `retired`, the docspec is gone: read it as it stood at
  the commit the entry names, from the project root,
  `git show <commit>:./.ok-planner/docspec/[SLUG].md`, skip
  `docs claims`, plan only `drop` items, and return `none` for the
  unexplained changes, the example draft, and the reshape.

  Read the files under the docspec's `## Where` as they stand. Judge
  each file against the docspec's `## Reader`, `## Covers`, and
  `## Notes`. For each
  reason the entry gives, read what changed since the stamp: `git diff
  <stamp> -- <path>`. Where the entry stands `new`, run no `git diff
  <stamp>`: every file the tree holds counts as changed. Where the
  docspec has a `## Lists` section, read
  the surface intent at `.ok-planner/surface/surface.md` and each file
  it names as declaring a listed class, whole, and list each class's
  public elements as the intent's rule and exceptions decide. Leave
  out each gated element, one the code exposes only while a gate
  setting is on, an on-off setting that exists to expose debug or test elements: it is internal whatever its class, unless an
  exception names it. For
  each entry of the window entry's `sprints`, a sprint the
  closed-record ledger lists as closed since the stamp, with its
  closing commit, read that commit's message, `git show --no-patch
  --format=%B <commit>`, and each corpus artifact it changed, `git
  show --name-only --format= <commit> -- .ok-planner/design/`, as the
  artifact stands now, for what the change meant to give a user. Read
  no sprint document. Read the ledger claims whose sources changed:
  `.ok-planner/bin/docs claims [SLUG] --stale`.

  {{DOC-EDIT-RULES}}

  {{DOC-CLAIM-DEFINITION}}

  ### The plan

  1. Per file under the Where, find each rule of the edit rules above
     that fires and the fact that fires it. A file the layout calls
     for and the tree lacks is a `write`; a file the layout no longer calls for is a `drop`; a file
     a rule fires on is a `change`. A fact for the rule that a sprint
     closed since the stamp changed what a user can do names that
     sprint's closing commit. Each file the entry's `left` list
     names is a `drop`. Where a retired docspec's Where starts
     `in code:` and its `## Generator` said its output is committed,
     that output is a `drop` too. A `taken` file a rule fires on is a
     `change`.
  2. A file no rule fires on is a `check` where the stale list names a
     claim in it, or where the window entry names it as changed since
     the stamp, such as by a person's direct edit: a checker checks
     it, and no writer touches it. Any other file the entry's `taken`
     list names is a `check`, and the run checks every claim in it.
     Where the docspec has a `## Lists` section, any other file the
     layout gives elements of a listed class is a `check`, and the run
     checks every claim in it, so its checker compares its listing
     with the public surface. Any other file is not an item.
  3. For a docspec the entry shows `new`, with no stamp or with a
     stamp the repository no longer holds, every file the layout calls
     for and the tree holds is a `change` or a `check` under the steps
     above, and the run checks every claim in it; only a missing file
     is written whole.
  4. Per item, list the ledger claims in that file the stale list
     names, by id, as claims to check again.
  5. Find each unexplained change: a change in the window to what the
     docspec describes that no closing commit the entry's `sprints`
     lists made. Judge it commit by commit, never by file: a listed
     closing commit that changed a file explains only its own change
     to that file. List the commits in the window, `git rev-list
     <stamp>..[COMMIT]`, and for each one that is no listed closing
     commit, read what it changed in each path the docspec describes,
     `git show <commit> -- <path>`: each path its `## References`
     names and, where the docspec has a `## Lists` section, the
     surface intent at `.ok-planner/surface/surface.md` and each file
     it names as declaring a listed class. Then read
     the work no commit holds yet, `git diff [COMMIT] -- <path>` and
     `git status --porcelain -- <path>`. Each change those commits or
     that work make to what the docspec describes is unexplained, even
     where a listed closing commit changed the same file. Name its
     commit, or `uncommitted` for work no commit holds, its files, and
     what it changes for the docspec's reader.
  6. Where the docspec's state records no worked example, and the owner
     has not declined one, draft one
     entry, or one section, in the docspec's shape, from the tree, as
     a candidate the owner may approve.
  7. Name what keeps the docspec from being planned well: no `## Shape`,
     a Where the tree does not match, a listed class the surface intent
     does not name, a `## Generator` that does not say whether its
     output is committed. Only `/plan-sprint` changes a docspec.

  ### Output

  Status line first: `Status: <n> items, <u> unexplained changes`.

  Then one line per item, ordered as the layout orders the files, with
  the `drop` items of `left` files after them:
  `` - `<file>`: write | change | drop | check. Rules: <rule: fact; ...>, or none for a check. Claims to check again: <the claim ids, or none>. ``

  Then `Unexplained:` and one line per unexplained change: `<commit> —
  <files> — <what it changes for the reader>`, or `none`.

  Then `Example draft:` and the draft, with the file its entry belongs
  in, or `none`.

  Then `Reshape:` and one line per gap step 7 found: what keeps the
  docspec from being planned well, or `none`.
```

---

### {{DOC-WRITE-PROMPT}}

The task prompt for a writer, and for a fixer of false claims. `[DOC SPRINT PATH]` is the documentation sprint.

```
Task prompt (profile ok-opus):
  ## Write one file of a documentation sprint

  {{LEAF-AGENT-RULE}}

  You write one file of the documentation sprint at [DOC SPRINT PATH]:
  the file your task's files name, under the docspec your brief names.
  Your brief says whether you write it new, change it, or drop it; the
  rules that fire on it and the facts that fire them; the claims to
  check again; and the worked example. A brief that starts `fix:`
  names false claims a checker recorded; fix those and nothing else.
  A brief that starts `generate:` runs the docspec's `## Generator`
  command in the project and stages the output it writes, the files
  your task's files name; it edits nothing else.

  ### Read

  1. The docspec at `.ok-planner/docspec/<slug>.md`, whole; where it
     is gone, as it stood at the commit your brief names, from the
     project root, `git show <commit>:./.ok-planner/docspec/<slug>.md`.
     Its `## Where` says
     where the file sits and how the folder is laid out. Its
     `## Reader`, `## Covers`, `## Shape`, and `## Notes` say what the
     file holds and for whom.
  2. The worked example your brief names, from the project root, `git
     show <sha>:./<path>`, or `git show <sha>:<path>` where git refuses
     that path; or the draft under the docspec's heading in the
     documentation sprint. Model the file's order and voice on it.
  3. The writing standard, `.ok-planner/docs/technical-writing.md`.
  4. The file as it stands, and the code, corpus artifacts, and
     closing commits your brief's facts name. For a docspec with `## Lists`,
     the surface intent at `.ok-planner/surface/surface.md` and each
     file it names as declaring a listed class, whole. List no gated
     element, one the code exposes only while a gate setting is on,
     an on-off setting that exists to expose debug or test elements: it is internal whatever its class, unless an exception
     names it.
  5. On a fix brief: each claim it names, `tasks item list --pool
     claims --key <slug> --json`, with the checker's `found` field.

  ### Edit only where a rule fires

  {{DOC-EDIT-RULES}}

  {{DOC-CLAIM-DEFINITION}}

  Write every claim so a checker can settle it from the tree. Where the
  docspec's Where starts `in code:`, edit only the doc comments on
  declarations in the file, in the comment form its `## Generator`
  reads, and change no code. Where the docspec has a `## Lists`
  section, a doc comment on an internal element of a class it names,
  a gated element among them, goes.

  On a fix brief, per false claim: rewrite the sentence so it states
  what the tree does, as the checker's `found` says, then `tasks item
  set <id> --state open --field rewrite="<the new sentence>"`. Where
  the tree cannot settle the claim, or nothing true belongs in its
  place, cut it, then `tasks item set <id> --state cut --field
  reason="<why>"`. A false claim that an element is missing is fixed
  by adding its entry in the shape, with `rewrite` naming the entry and
  `--field added=true`, so the checker checks every claim the entry
  makes.

  ### Record

  Per edit: `tasks item add --pool edits --key <slug> --state recorded
  --field file=<file> --field rule="<the rule>" --body "<the edit, in
  one line>" --task <task>`.

  {{DOC-CALL-RULE}}

  ### Close

  Stage the file by name: `git add <file>`. A drop of the output a
  docspec's `## Generator` names as committed runs `git rm -r <file>`.
  Any other drop under a docspec whose Where starts `in code:` removes
  the doc comments on the file's declarations, changes no code, keeps
  the file, and stages it with `git add <file>`. Every other drop runs
  `git rm <file>`. Never run
  `git checkout`/`restore`/`reset`/`stash`/`clean`.
  Close: `tasks close <task> --outcome done --result "<file>: <n>
  edits; <the rules>" --staged <file>`. A file you could not finish
  closes `partial` with where you stopped.
```

---

### {{DOC-STYLE-PROMPT}}

The task prompt for the style pass. `[DOC SPRINT PATH]` is the documentation sprint.

```
Task prompt (profile ok-opus):
  ## Style pass on one documentation file

  {{LEAF-AGENT-RULE}}

  You read one file of the documentation sprint at [DOC SPRINT PATH]
  once, cold, as its reader will, and revise it once. You did not
  write it. Nobody sends a style finding back.

  ### Read

  1. The docspec at `.ok-planner/docspec/<slug>.md`, whole.
  2. The worked example your brief names, from the project root, `git
     show <sha>:./<path>`, or `git show <sha>:<path>` where git refuses
     that path; or the draft under the docspec's heading in the
     documentation sprint.
  3. The writing standard, `.ok-planner/docs/technical-writing.md`.
  4. What changed in the file since the docspec's stamp: `git diff
     <stamp> -- <file>`. The whole file changed, and you run no `git
     diff`, for a docspec whose brief gives no stamp, or whose stamp
     `git cat-file -e <stamp>^{commit}` does not find, or for a file
     new since the stamp.

  ### Decide

  Where the change only rewrites a few claims in place, and leaves
  each section's order and point as they stood, the file needs no
  review: record `skipped` with the reason, and close. Otherwise
  review it.

  ### Review

  Read the whole file, then revise it against the docspec's `## Shape`
  and layout, the worked example, and the writing standard:

  - Each section opens with its point.
  - Each term is defined where it first appears.
  - Each fact appears once, in the section that owns it.
  - The parts follow the shape's order.
  - A revision never makes a section longer than the facts it holds.

  Keep what the docspec's `## Notes` order: reword no passage the
  Notes say to keep verbatim, reorder no outline they give, and add
  nothing they say to leave out. Where the Notes and the shape, the
  worked example, or the writing standard disagree, follow the Notes.

  Change what the file says about the project nowhere: keep every
  claim's meaning, add no claim, and cut none. Where the docspec's
  Where starts `in code:`, revise only doc comments.

  ### Record and close

  {{DOC-CALL-RULE}}

  `tasks item add --pool style --key <slug> --state recorded --field
  file=<file> --field verdict=<reviewed | skipped> --body "<what you
  changed, or why you skipped>" --task <task>`. Stage the file by name
  where you changed it. Close: `tasks close <task> --outcome done
  --result "<file>: <reviewed | skipped>" --staged <file>`, `--staged`
  omitted where you changed nothing.
```

---

### {{DOC-CHECK-PROMPT}}

The task prompt for a checker in the fact loop. `[DOC SPRINT PATH]` is the documentation sprint.

```
Task prompt (profile ok-opus):
  ## Check the claims of documentation files

  {{LEAF-AGENT-RULE}}

  You check claims in the documentation the sprint at [DOC SPRINT
  PATH] writes. You wrote none of them, and you edit no file in the
  project. Your brief names the docspec and, per file, which claims to
  check: every claim in a file a `write` or `change` item names, in a
  file changed since the stamp, in a file the docspec did not cover
  at its stamp, in a `check` file the style pass reviewed in the fact
  loop, in a `check` file of a docspec with a `## Lists` section, or
  in any file of a docspec planned as new: one with
  no stamp, or with a stamp the repository no longer holds; the
  ledger claims to check again in another file, by id (`.ok-planner/
  bin/docs claims <slug> --stale` prints each with its text); or, on a
  recheck, the claims by id that a fixer set `open`, each with its
  `rewrite` field.

  {{DOC-CLAIM-DEFINITION}}

  ### Check

  Read the docspec at `.ok-planner/docspec/<slug>.md` and each file
  whole. Check each claim the strongest way that applies. Run an
  example in a folder `mktemp -d` makes outside the project, or, where
  it needs the running product, on a stack run the project's stack
  tool opens, as `.ok-planner/review/project.md` says, taking the run
  down after. Run nothing that writes into the project's tree. Where
  your brief says to compare listings, list every public element of
  each class the docspec's `## Lists` names from the files the
  surface intent names as declaring it, leaving out each gated
  element, one the code exposes only while a gate setting is on,
  an on-off setting that exists to expose debug or test elements,
  unless an exception names it. Then compare each file your brief
  holds with the public elements the docspec's layout gives that
  file: each such element the file omits is a false claim, `missing:
  <element>`, in that file, and each element the file lists that the
  intent keeps internal, a gated element among them, is a false claim
  in that file. Where your brief says to run the docspec's
  `## Generator` command, run it in the foreground with its output in
  a folder `mktemp -d` makes, through the output option the tool
  takes, or in a copy of the project made in that folder where it
  takes none. Record its run as a claim with `--field generator=true`:
  `held` where it succeeds, and `false` where it fails, with the
  output's tail as `found` and, as `file`, the source file the failure
  names, or the first path the docspec's `in code:` line names.

  A claim the tree cannot settle, such as one about speed or an
  outside service, is false, with `found` saying the tree cannot
  settle it.

  ### Record

  Per claim: `tasks item add --pool claims --key <slug> --state <held
  | false> --field file=<file> --field check=<run | ask | read | link>
  --field 'sources=["<each file the claim rests on>"]' --field
  scope=<file | stale> --field found="<for a false claim: what the
  tree shows>" --body "<the claim, quoted from the file>" --task
  <task>`. `sources` names the code you read, the program you ran or
  asked, or the link's target: the next run checks the claim again
  only once one of them changes. `scope` is `file` where you checked
  every claim in the file, `stale` otherwise. A ledger claim you check
  again adds `--field ledger=<its id>`. On a recheck, record the
  rewrite as a new claim with the old claim's scope, or with scope
  `file` where your brief has you check every claim in its file, then `tasks item
  set <id> --state replaced` on the old one. Where the old claim
  carries `added=true`, the rewrite added text: check every claim the
  added text makes, and record each one.

  {{DOC-CALL-RULE}}

  ### Close

  Close any stack run you opened. `tasks close <task> --outcome done
  --result "<n> claims: <h> held, <f> false"`.
```

<!-- Materialized by ok-planner v32.1.0 — suite-owned; overwritten on true-up; do not hand-edit. -->
