# Structured review — Design Sketch

**Date:** 2026-11-22
**Status:** Sketch (not a sprint; not authorization to build)

## Idea

The suite runs one job in at least five places: read a set of texts against a set of rules and list what fails. Each place has its own copy, in its own loop shape: repeat until clean, repeat until few new, up to three cycles, or one verdict per text and rule. Only the last shape converged in practice. This sketch proposes one shared procedure, the structured review, that every thorough review runs. It lists the units under review, cuts them into batches, reads each unit against each rule, reads across units for the defects only a whole view shows, merges the findings, and labels each one with a state the caller defines. It stops there. The caller decides what each state means: file fix tasks, ask the owner, file issues, or write a report.

Beside it, `/plan-sprint` changes in two ways that need no shared procedure: a design check before drafting, and an order that puts every step that writes or changes the plan ahead of one review.

## Terms

The sketch uses these terms from `/plan-sprint` as that skill defines them:

- **Body.** The final-form text a corpus delta writes for one artifact, inline in the sprint or in the sprint's sidecar.
- **Sidecar.** The folder beside a sprint, `<sprint-name>-deltas/`, that holds the bodies too long to carry inline.
- **Checklist.** Sign-off's shape since the ninth sprint: each reader records one verdict per body and rule, and the fixer rechecks only the bodies it changed.
- **Calls.** A heading in each work item's implementation notes. Each call is a planning question the planner answered without the owner, with the rule, artifact, or ruling that decides it.
- **Owner question test.** The rule that sends a planning question to the owner only when its answer changes a promise, breaks compatibility across a release boundary, or picks between two readings of a person's ruling that a user could tell apart. Every other question is a call.
- **Approval list.** What `/plan-sprint` gathers for the owner at Approval, its last step: each finding sign-off left unsettled, each gap no reader covered, and each call the session wrote on a judgment finding.

## Why: what the transcripts show

Seventeen `/plan-sprint` runs, Oct 4 to Nov 22, read from the three sessions that ran them.

- **Sign-off loops ran 1 to 12 rounds.** Oct 4: 8. Oct 5: 12. Oct 14–15: 6. Oct 17: 6. Nov 6–7: 7. Nov 8: 6. The eighth sprint (Nov 11): 9 rounds over 39 to 43 deltas.
- **Most "one more thing" finds came from the previous fix.** The session settled findings by splitting decisions, adding decisions, rewording, and inventing mechanisms as calls. The eighth sprint grew from 39 to 43 deltas during sign-off. On Oct 5, round 2 created `decision:runs-fix-what-the-project-owns`, and rounds 3, 4, 6, 7, and 10 each found a problem in it or in a fix to it. Round 7's summary: "My last rewording of the fix-line sentence made it list the files a run fixes as the exceptions."
- **The next most came from a rule stated in two places.** A fix changed a rule, and another artifact still stated the old one. Oct 5, round 4: "The fourth pass found two more live decisions that contradict the new rules, so the sprint now amends them too."
- **The rest were misses.** The ninth sprint's second hunt round found 51 new problems in text the first round had read, with no fix between the rounds.
- **The checklist shape converged.** After the ninth sprint, sign-off records one verdict per body and rule, and the fixer rechecks only what it changed. The tenth sprint's sign-off took about 10 minutes end to end.
- **The loop moved downstream.** Code planning, the notes review, and Approval each found another thing, and each find went back through sign-off. Five of 17 runs sent a code planning change back (Oct 16, Oct 23, Nov 6–7, Nov 8, Nov 21). The tenth sprint ran three amendment cycles after its first sign-off.
- **Some defects passed every review.** After the tenth sprint was certified, nothing checked a setup group with no lock. Its implementation notes said "The breach check stays the backstop." No review checks the notes' Calls for truth, and no review checks a claim that one mechanism covers every case of another.

Why the same model writes defects it then finds: the fixer and the reader got different inputs. Through the ninth sprint, fixer briefs named `artifact-definitions.md` and the writing standard, never the reader's grounding, cross-reference, and agreement rules. The fixer read one passage; the reader read every body and its live file. When the ninth sprint's fixer was told to check its own edits, it found 8 of its own slips. The current fixer prompt reads the whole rules file and rechecks what it changed, which closes most of this.

## Shape

### Part 1: the structured review

**What it is.** Shared process text that callers run by path, the way `/drive`, `/converge`, and sprint certification run `.claude/skills/_converge/drive.md`. Proposed home: `.claude/skills/_review/review.md`, with its prompt blocks beside it. Under `concept:skill`, process text that answers to no verb is not a skill, so this is not a skill unless it later gets a verb of its own.

**What a caller hands it.** A spec file the caller names explicitly, read as plain data. No registration, no discovery by name. The spec holds:

| Field | What it says | Sign-off example | `/converge` analysis example |
|---|---|---|---|
| `units` | What a unit is, and the command or rule that lists every unit | Each delta body, each work item, each implementation-notes subsection, and each corpus edit the sprint carries from freeform work (see the freeform-work sketch); a finding on a carried edit becomes a delta | Each file area and flow area `review areas` cuts |
| `batch` | Most units per batch, and which units must share one | At most ten; bodies that cite each other or amend one artifact stay together | One area per batch |
| `rules` | Each rule, with the units it binds and the text of the rule | The compliance rules file, by kind | The accept-list entries, as lenses |
| `topics` | Each kind of holistic read, and how a lister finds its members | Rule in many places; trace; coverage claim | Flow along each entry point |
| `states` | The labels the merge may assign, each with the rule for when it applies | `mechanical`, `judgment`, `unsettled` | `open`, `backlog`, `judgment`, `upstream`, `rejected` |
| `domain` | Extra instructions every reader carries | Settled findings; stated prohibitions | The release boundaries; the fix-line rule |
| `run` | The tracker run and the key to write under | `<sprint>-sign-off.jsonl`, key `sign-off` | The converge run, key `gate` |

**The six steps.**

1. **List the units.** Run the spec's lister. Copy each unit's text into the run folder before any reader starts. This copy is the review's record of what it read. A fixer changes the live text after the review, so only the copy shows the exact passage a finding quotes. The seeded test below scores each finding against that copy.
2. **Cut batches.** Apply the spec's size and grouping rules. Every unit lands in exactly one batch.
3. **Isolated reads.** One reader per batch, forked from one root that reads the rules once, so every reader reuses one cached prefix. Each reader records one `verdicts` item per unit and rule: `passes`, or `fails` with the passage quoted, the rule's sentence, and the fix or the owner's question. A reader enumerates before it judges: it records a verdict for every pair, not only the failures.
4. **Holistic reads.** Two phases.
   - **List the topics.** One lister reads every unit and records one `topics` item per member of each topic kind the spec names.
   - **Read each topic.** One reader per topic, forked from the same root. The reader gets the whole set of units and searches outside it for the topic's members. It records `fails` items with every site involved, or one `passes` item naming what it checked.

   The topic kinds this sketch proposes:
   - **Rule in many places.** For each rule a unit states, the reader finds every artifact, in the sprint or live, that rules on the same subject, cited or not, and checks that they agree. This closes the gap in today's agreement rule, which reads only bodies "that it cites or that cites it".
   - **Trace.** For each link the spec names, the reader checks both ends. In a sprint: each delta's promise has a work item, each work item has notes, each note's Changes build what its work item says, and no note contradicts a delta.
   - **Coverage claim.** For each sentence that says one mechanism covers every case of something ("the breach check stays the backstop"), the reader lists every case and checks the mechanism against each one.
5. **Merge.** One merge task consumes the verdicts and the topic results. It folds duplicates, including an isolated failure and a topic failure on the same passage, and writes one `findings` item per distinct defect. A unit-and-rule pair with no verdict becomes a `gaps` item; the review files one reader per batch with a gap, then refiles the merge once, as sign-off does today.
6. **Label.** The merge assigns each finding one state from the spec's list, by the rule the spec gives for it. The review ends with every finding labeled.

**Rules the review keeps.**

- One pass. No round 2, no cap, no "few new" threshold. A missing verdict is a visible gap, filled once.
- The review edits nothing. It writes only tracker items and its copy of the units.
- Readers run on the `ok-review` profile and fork from one root. The merge runs on `ok-opus`.
- The review never asks the owner anything. A finding the owner must decide carries a state that says so, and the caller asks.

**What the caller does after.** Everything from the labeled pool on. Sign-off's caller files a fixer for `mechanical` findings, walks the owner through `judgment` findings that pass the owner question test, and reads the rest into the Approval list. `/converge`'s caller files fixers, verifiers, and restorers, and its owner list files issues. Another caller can render the pool as a report and file nothing.

### Part 2: the callers

| Caller | Today | Under the structured review |
|---|---|---|
| `/plan-sprint` sign-off | Checklist over delta bodies only | One review over the deltas, the work items, and the implementation notes, with the three topic kinds. It replaces both the sign-off and the narrow notes review |
| `/plan-sprint` notes review | One reader; four checks, "nothing else" | Folded into the sprint review above |
| `/converge` analysis mode | Two lenses; each area hunted "at least twice"; stops "when a hunt adds few new defects" | One pass: one verdict per area and accept-list entry, plus flow topics |
| `/discover-design` review | "Run up to three review cycles" | One pass over the discovery's deltas and questions |
| Test plan review, `plan-sprint/tests.md` | One review task per planner task | Units are the planners' tasks; rules are the test plan review's checks |

**Not callers.** The out-of-band reviewer and the relevance pass are one-shot filters by a single agent. The drive uses the product rather than reading text. The structured review would add agents to each and find nothing more.

### Part 3: `/plan-sprint` changes that need no shared procedure

**A design check before drafting.** After the dialogue and the ruled-issue sweep, before any delta is drafted, the planning session checks every new or changed design the sprint carries: one discussed in the session, and one that arrives as a ruled issue. It looks for a design choice that is plainly inefficient, frail, or hard to maintain, or that rebuilds something already built or solved, in the project or outside it. It raises one only with a better alternative or a real tradeoff in hand, and checks the alternative against the code or the corpus first. Its default result is one line: the design holds. Its text lives in one shared file that `/plan-sprint` and the freeform rule both name, so a freeform session runs the same check (see the freeform-work sketch). This replaces the tenth sprint's pattern, where a ruled issue went to a drafting agent 13 minutes into the session and its design problem surfaced at Approval.

**The new order.**

1. Frame, Reconcile, the dialogue, and the ruled-issue sweep
2. The design check
3. Draft
4. Resolve: the issue walk and the relevance pass
5. Code planning, reading the draft deltas
6. The owner's judgments
7. The structured review, once, over the deltas, the work items, and the notes
8. The fix and its recheck
9. Approval

After step 7, only a change the owner makes at Approval sends anything back to review.

**The fixer's recheck grows by one topic.** Today the fixer rechecks "each body you changed or drafted, and on no other body". Where a fix changes a rule, the fixer also runs the rule-in-many-places read for that rule, so the clash with an uncited live decision is found in the same pass.

## How to build it

What gets built, in the order each piece needs the one before it:

1. **The shared text and its prompts.** `_review/review.md` with the six steps; prompt blocks for the root, the isolated reader, the topic lister, the topic reader, and the merge; the spec format. The task tracker needs nothing new: pools, states, forks, `--consumes`, and `refile` already exist.
2. **The sign-off spec.** Move today's compliance rules into a spec; add the work-item and notes units, the grounding rule for notes, and the three topic kinds. Sign-off already has the checklist shape, so this is the move with the least change in behavior.
3. **The `/plan-sprint` reorder and design check.** The reorder and the fixer's extended recheck go in `plan-sprint/SKILL.md`. The design check's text goes in one shared file that `plan-sprint/SKILL.md` and the freeform rule both name.
4. **The seeded test**, below, on the sign-off spec. The review moves to other callers only once sign-off passes it.
5. **`/discover-design`, then `/converge` analysis, then the test plan review.** Each gets its spec and its own seeded test. `/converge` comes last because its area slicing and rotation are tuned and its loop has the most to regress.

The shared text is suite-owned and vendored like the other `_` folders, so true-up carries it to every project.

## How to test it

**Seeded defects.** Plant known defects in a copy of text that already passed review, run the review once on the copy, and score the result against an answer key. No second review runs beside it, so the cost is a few runs, once.

1. **The base.** A sprint that passed review and certification, with its sidecar, its work items, and its notes; refactor-ops once it closes is a candidate. For `/converge`, the code at one commit. For `/discover-design`, the code and the corpus at one commit. The base lives in a throwaway worktree, so nothing touches the real tree.
2. **The seeder.** A separate agent plants defects and writes the answer key to a file outside the worktree. No reader's brief names the key. Each seed records its class, its site, and the text before and after.
3. **The seed classes.** Copied from the classes that leaked in the transcripts:

   | Class | Read that should catch it | Example seed |
   |---|---|---|
   | History in a current-state body | Isolated | Add "as before" to a Choice |
   | False claim about the repo | Isolated | "the one removal of a human-edited file", where the repo holds others |
   | Dangling reference | Isolated | A `see also:` to a retired decision |
   | Two choices in one decision | Isolated | Fold a second choice into a Choice |
   | False claim in a note's Calls | Isolated (grounding on notes) | A Call naming a function that does not exist |
   | Rule in two places | Rule in many places | Change a rule in one body; leave an uncited live decision stating the old rule |
   | Work item against delta | Trace | A work item that builds less than its delta promises |
   | Note against work item | Trace | A note's Changes that leave out a file the work item names |
   | Missed case | Coverage claim | "X stays the backstop", where X skips one member of the case |
   | Code defect (`/converge`) | Isolated, per accept-list entry | A cleanup skipped on an error path; a catch that logs and continues with a default |
   | Corpus against code (`/discover-design`) | Isolated | A decision whose Choice the code no longer does |

4. **The score.**
   - Recall per class: seeds found over seeds planted.
   - Extra finds: a checker sorts each find not in the key as a real problem the base still had, or a false find. The false-find count is the noise measure.
   - Consistency: a second run on a smaller seeded copy; the overlap of the two runs' finds.
   - Cost: agent-minutes per run, against the sign-off runs in the transcripts.
5. **Design check.** The same method tests it: seed a draft whose design rebuilds something the project already has, and check that the design check raises it with the existing part as the alternative, and stays at one line on an unseeded draft.

## Open questions

- **The pass bar.** What recall per class, and what false-find count, is good enough to move a caller over? A plausible bar: every isolated seed, and most holistic seeds.
- **The topic lister's reach.** Rule in many places needs the lister to say what subject a rule governs, so the reader can search for other artifacts on it. Whether one lister can do that well across a whole sprint is unknown.
- **Fixes that are new designs.** The transcripts show fixes that add decisions and mechanisms as calls. Should a fix that adds a rule go back to the owner, or to the design check, rather than being written by the fixer?
- **A verb.** Should the structured review also get a verb, such as `/review <spec>`, for review on demand? That would make it a skill under `concept:skill`.
- **Spec format.** Markdown with fixed headings, or JSON the `review` tool validates?
- **Where the seeded test lives.** A one-time run in this repo, or a check the suite keeps and reruns when the review's prompts change?
- **Which archived base.** The cleanest base for the sprint test may be an archived sprint under `.ok-planner/history/`, which no agent reads unless the owner directs it.

## Risks / unknowns

- **Proven on design text only.** The checklist converged on delta bodies. Nothing shows it converging on code, and `/converge` analysis is the first test of that.
- **Holistic reads cost more than isolated ones.** Each topic reader searches beyond its batch. A sprint with many rules could produce many topics.
- **Seeds can mislead.** A planted defect may be easier or harder to spot than a natural one. Copying the classes that actually leaked limits this.
- **Domain instructions can get lost.** Today each reader prompt carries its own rules. A generic reader with a thin spec would read worse than the prompt it replaces.
- **The plumbline rules limit the form.** The cheatsheet forbids "base classes / 'Manager' abstractions" and "convention-based registration". The spec must be a file each caller names, read as data, with no dispatch by name.
- **Regression in `/converge`.** Its slicing, rotation, and merge grouping are tuned. Moving it carries the most risk of any caller.

## What this is not

- **Not the fix half.** Fix, verify, restore, and close stay with each caller.
- **Not the drive, the out-of-band reviewer, or the relevance pass.**
- **Not a fix for verbosity.** The owner ruled that out of scope.
- **Not a test of every caller before any moves.** Sign-off moves first on its own seeded test; each later caller earns its move with its own.
