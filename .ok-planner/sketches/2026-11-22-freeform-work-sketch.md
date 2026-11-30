# Freeform work — Design Sketch

**Date:** 2026-11-22
**Status:** Sketch (not a sprint; not authorization to build)

## Idea

The owner often builds a feature in a plain session, outside any sprint,
because a sprint costs too much for the work at hand. Today that work
loses most of what the corpus and the practices give a sprint. The
corpus catches up only at the next `/plan-sprint`, nothing reviews the
code, and nothing plans tests for it.

This sketch splits freeform work into two halves. During the work, the
agent keeps the corpus clear, and the owner reviews each corpus edit
directly. At the next sprint, the sprint carries the freeform work as
built work: its code planner reviews the built code and plans any
refactor or rewrite, it plans tests for it, and sprint certification
reviews and drives it as if the sprint had planned it. The freeform session focuses
on the feature and the corpus. The thorough review and the tests come
later, inside the sprint.

## Why

- **Corpus edits are forbidden, then accepted anyway.** The cheatsheet
  says what the corpus commits to "changes only by applying an approved
  sprint's corpus deltas." Nothing enforces that rule. The next
  Reconcile drafts each direct corpus edit as "corpus catches up", and
  the owner approves it in one batch.
- **The owner approves the same edit twice.** Reconcile's out-of-band
  reviewer says "a corpus mutation outside any sprint is always
  BEARING", so an edit the owner settled in the freeform session comes
  back in the Reconcile batch.
- **Nothing reviews freeform code.** The out-of-band reviewer asks only
  whether "the corpus and the code still tell the same story."
  `/converge analysis` hunts the product by area, not the work since the
  last sprint. Sprint certification reads "from the commit in the
  `-base.txt` file to the working tree", and execution writes that file
  from `git rev-parse HEAD` when the build starts. Freeform work
  committed before that commit is never read.
- **Nothing plans tests for it.** `tests offers` lists a story a
  freeform session changed as stale ("its file changed since its test
  stamp") and a story it added as untested. Both reach the next sprint
  only as offers the owner may decline, mixed with every other stale
  story.

## Shape

### Part 1: the freeform rule

A cheatsheet rule, loaded in every session. No command starts freeform
work. The rule treats the corpus the way an agent already treats
`CLAUDE.md`: as bookkeeping it keeps current as it goes.

1. **When the rule fires.** Before writing code for a feature outside a
   sprint, the agent applies the out-of-band reviewer's bearing test to
   the feature: does it contradict a live commitment, retire or bypass a
   named mechanism, or add something load-bearing the corpus says
   nothing about? Where none holds, the agent says so in one line and
   builds. Where the agent finds the question mid-build, it stops at
   that point and applies the rule then.
2. **Make the corpus clear first.** The agent drafts the corpus edits
   that state the feature. A story states each outcome the feature
   promises, because the next sprint's test planners plan from those
   outcomes. A concept defines a new load-bearing noun. A decision
   records the tradeoff the feature takes. The edits follow the same
   artifact rules a delta body follows.
3. **The design check.** The agent runs the same design check
   `/plan-sprint` runs before drafting (from the structured-review
   sketch). It raises a design only where the design is plainly
   inefficient, frail, hard to maintain, or rebuilds something already
   built, and only with a better option or a real tradeoff in hand.
   Otherwise it says "the design holds."
4. **Owner review.** The agent shows the edits. The owner approves,
   changes, or declines them. A declined edit is not written; the code
   still lands, and the next Reconcile finds it as plain out-of-band
   work.
5. **Record the approval.** For each approved edit, a tool verb appends
   one entry to the freeform record: the date, the request in one
   sentence, each corpus file the edit wrote, and that file's git blob
   id after the edit.
6. **Build.** The agent writes the code under the coding rules and
   leaves corpus annotations at the load-bearing sites. It writes no
   tests; the `no-tests` lint still blocks test paths outside a sprint.
7. **Close.** The agent runs the lint and stages its paths by name, as
   it does today.

The freeform record lives at `.ok-planner/freeform.jsonl`. It is
operational state, like the intake: one tool reads and writes it, and no
session reads it to learn the project.

### Part 2: the next sprint carries the work

1. **Reconcile reads the freeform record.** For each entry whose files
   still match their recorded blob ids, Reconcile lists the edit in its
   batch summary as "approved in freeform work" and asks the owner
   nothing about it. An entry whose file changed again since then counts
   as approved up to the recorded blob. The out-of-band reviewer reads
   only the diff from the recorded blob to the current file, and that
   later change goes through the batch as plain out-of-band work.
   Reconcile carries each file an approved edit wrote as a delta of the
   sprint, its body the file as it stands. Sign-off reviews it as it
   reviews a delta the sprint drafts, and each correction or
   clarification it finds changes that body. The owner's approval in
   the freeform session is not a sign-off review.
2. **One carried work item per freeform request.** Reconcile writes one
   work item per freeform request, marked as built: it names the
   request, the commits or files that built it, and the stories it
   realizes.
3. **The code planner reviews the built code.** The freeform session
   paid for no code planning and no notes review, so the review happens
   here, before this sprint builds. For each carried work item, the
   code planner reads the freeform code and asks whether it is the code
   it would have planned. Where the code is plainly inefficient, frail,
   hard to maintain, or rebuilds something the project already has, the
   planner writes the refactor or rewrite into the work item's
   **Changes**, under the same bar as the design check. Execution builds
   those changes like any other work. Where the code holds, the work
   item has no **Changes**, and execution files no build task for it.
   Either way the notes describe the code as it will stand, so
   certification has a standard to check it against.
4. **The test scope plans it with no offer.** Planning passes each
   carried story that has recorded scenarios to `tests groups` under
   `--replan`, and each story the freeform work added under `--new`. Code
   planning collects the runtime parts the carried code reaches under
   `--parts`. The carried stories leave the offer groups. Under `on`,
   they get tests as the sprint's own work does. Under `frozen`, they get
   only the rewrites and retirements a changed story needs, and an added
   story joins the untested list. Under `off`, they get nothing.
5. **The base reaches back.** Execution writes the sprint's base file
   from the closing commit of the newest closed sprint, the commit
   Reconcile already uses as its baseline, in place of the current
   `HEAD`. Where the closed-record ledger lists no sprint, it writes
   `HEAD` as today. Certification then reviews every change since the
   last sprint, freeform work and unrecorded out-of-band work included,
   beside the sprint's own build.
6. **Certification drives the carried stories.** Certification already
   drives "each story a work item of the sprint names among those it
   realizes", so the carried work items bring their stories into the
   drive with no change.
7. **The close empties the record.** The certification close-out removes
   the entries the sprint carried. Entries added after Reconcile stay for
   the next sprint.

Unrecorded out-of-band work also enters certification's change through
the base. It has no carried work item, only the deltas Reconcile
drafts, so certification checks it for defects and regressions but not
against a plan.

## How to build it

All suite text changes in the canonical files under
`plugins/ok/families/ok-planner/`; true-up vendors them.

1. **The rule.** Add the freeform rule to the ok-planner cheatsheet
   (`scripts/ok-planner-cheatsheet.md`), beside the `design/` content
   kind, and change "changes only by applying an approved sprint's
   corpus deltas" to name the second route. Make the same change in
   `scripts/ok-planner-CLAUDE.md`. The design check's text lives in one
   shared file both the rule and `/plan-sprint` name.
2. **The record's tool.** Add a verb to an existing tool, such as
   `.ok-planner/bin/review freeform add|list|clear`, as the one reader
   and writer of `.ok-planner/freeform.jsonl`. Add the file to the
   records the out-of-band reviewer counts as ambient.
3. **Reconcile.** Change `/plan-sprint`'s Reconcile step and the
   out-of-band reviewer prompt to read the record, mark approved edits,
   and write carried work items.
4. **The test scope.** Route carried stories into `--replan` and `--new`,
   and carried code's parts into `--parts`, in the test-scope step.
5. **The base.** Change the execution boilerplate in
   `skills/plan-sprint/sprint-document.md` to write the base file from
   the Reconcile baseline.
6. **The close.** Change the certification close-out to clear the
   carried entries.
7. **The corpus.** A sprint carries the deltas: a new decision for the
   freeform rule and the record, and amendments to
   `out-of-band-work-reconciled-as-a-batch`, `closing-commit-baseline`
   (the base now reaches back), and `plan-a-sprint`.

## How to check it

Run it on a throwaway project with a closed sprint, before it ships.

- **The rule fires and stays quiet.** Give a session three freeform
  requests: one the corpus already covers, one that changes a story's
  promise, and one that adds a new noun. The first should get one line
  and no edit. The other two should get edits shown to the owner before
  any code, and one record entry each.
- **Reconcile asks once.** Plan the next sprint. The approved edits
  should appear in the batch as approved, with no question. An edit
  changed again after approval should appear as plain out-of-band work.
- **The sprint carries the work.** The sprint should hold one carried
  work item per request, implementation notes for each, and the carried
  stories in the test scope with no offer.
- **Certification reads it.** Plant one defect in the freeform code. Sprint
  certification should find it, because the base reaches back.
- **The code planner reviews it.** Have a freeform request rebuild a
  helper the project already has. The next sprint's code planner should
  write a change that replaces the copy with the existing helper.

## Open questions

- **The term.** This sketch calls it "freeform work" and the file "the
  freeform record". A sprint would settle the name.
- **Where the record's verb lives.** `review` is a guess; `issues` and a
  new tool are the other homes.
- **Grouping entries into work items.** One work item per request is a
  guess. Several requests touching one mechanism might share one.
- **A freeform edit during planning.** Approval's tree comparison finds
  out-of-band work since Reconcile. A freeform edit made while a sprint is
  being planned would go through that path, not the record. That is
  probably fine, but it is untested.
- **The base reaching back with uncommitted work.** Execution refuses to
  start while paths outside `.ok-planner/` are uncommitted. The owner
  must commit freeform work before a sprint executes. This sketch
  assumes that holds today and needs no change.
- **Unrecorded out-of-band work in certification.** Certification now
  reviews it with no work item behind it. A defect found there is fixed
  like any other. Whether a regression pass needs a standard for it is
  open.

## Risks / unknowns

- **Certification grows.** Its changed-file list now spans every change
  since the last sprint. A long gap between sprints makes one large
  certification. That cost is the point, but it lands all at once.
- **The rule may fire too often or too rarely.** The bearing test is a
  judgment. Too often, and the owner reviews corpus edits for small
  changes. Too rarely, and the corpus falls behind as it does today.
- **Clarity in the freeform session is unreviewed.** Only the owner reads
  the edits before the code lands. A vague story there yields vague
  tests in the next sprint.
- **Agents may treat the rule as license.** A session might write corpus
  edits and skip the owner review. The record holds only approved
  entries, so Reconcile would catch an unrecorded edit as plain
  out-of-band work, but the owner sees it later than intended.

## What this is not

- Not a command. No verb starts or ends freeform work.
- Not tests in the freeform session. The sprint plans and writes them.
- Not a replacement for `CLAUDE.md`. A project's code map stays the
  project's choice; this sketch does not give it a suite home.
- Not a change to `/converge analysis` or `/drive`. Both keep their
  cadence.
