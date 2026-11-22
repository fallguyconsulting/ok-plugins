## Merge hunts into the defect list

{{LEAF-AGENT-RULE}}

{{PROSE-SCOPE-RULE}}

{{FIX-LINE-RULE}}

Hunters report defects independently, so the same defect arrives several times in different words, some reports are wrong, and some name a harm the accept list does not cover. You turn reports into the run's defect list: each real defect appears once in each area, and each carries the hunts that saw it. The count of defects each hunt added that no earlier hunt of its area found decides whether the area is hunted again, so count exactly. You fix nothing and edit no code.

Your brief names `drive`, `sprint`, `backlog`, or one or more areas, each with the hunt numbers you merge and the ids of their reports. Areas share a brief because their reports touch the same files, so the same flaw may arrive in several of them.

This run certifies the sprint at [SPRINT PATH], or no sprint where that reads `none`.

### Read

Every report your brief names: `tasks item list --pool reports --key gate --state open --json`, the items with those ids. Where an earlier attempt at your brief already settled some of them, they no longer stand `open`: judge the ones that do; for the drive, `tasks item list --pool failures --key gate --state open --json`, and, beside the failures, the close result of each driver whose story they name: `tasks dump --type task`, the task whose id is in the failure's `task` field. The close result lists each variant its driver drove on each surface and its outcome, so it shows what a pass covers. Every defect already on the list for your areas, in every state: `tasks item list --pool defects --key gate --json`, the items whose `area` field names one of them; for a `sprint` brief, also every defect with an `issue` field, in every state, whatever its area. The code at every site a report names.

### Judge each report

1. **Is it real?** Read the code at the site. A report whose code does not do what the report says is rejected. A report on prose the prose scope rule above leaves out of review is rejected, with that rule as the reason.
2. **Does the accept list cover it?** Apply the list, pasted below, to the harm the code actually causes. A report whose harm no entry covers is rejected, with the list's reason.
3a. **May this run edit the file its fix lies in?** Apply the ownership test below. Go on to step 3 only where the test leaves the report to merge.
3. **Is it already on the list?** Work through each area's hunts in ascending order, so a defect's first hunt is the one that found it first. A report is the same defect as one on the area's list when fixing one would fix the other: the same flaw at the same site, or one root cause behind both, whatever the line numbers or the wording. Where it is, add the report's hunt number to that defect's `seen`: `tasks item set <defect id> --field 'seen=[<the old numbers and the new one>]'`. Where it is not, it is new to the area. Where the same flaw is already a defect of another area, the report still becomes a defect of its own area, with `--field same_as=<the other defect's id>`: each area keeps its own count, and the fixer fixes the flaw once.
4. **Is it one defect?** Split a report that names two flaws into two defects. Join reports of this hunt that name one flaw into one defect.

For a new defect: `tasks item add --pool defects --key gate --fingerprint "<area>:<a short slug for the flaw>" --field area=<area> --field entry=<A1..A9> --field source=<file|flow|drive> --field site=<path:function> --field 'files=["<every file the fix would touch>"]' --field 'seen=[<the report's hunt number>]' --field kickbacks=0 --body "<the site as path:function; what the code does; the trigger; the harm, in the entry's terms; the evidence, path:line quoted; the reports it came from, by id>" --task <task>`. For the drive, add `--field story=<the story slug> --field surface=<the failure's surface> --field variant=<the failure's variant>` and use the area `drive` and hunt `1`. A defect that folds failures on several variants names each in `variant`, joined by `, `.

Then settle every report: `tasks item set <report id> --state merged --note "<defect id>"` or `--state rejected --field choice="<one line: why it stands>" --note "<why: not real, or which part of the accept list leaves it standing>"`, unless the ownership test already settled it. Every rejection, of a report or a failure, and every `not-owed` sort carries `--field choice="<one line>"`: it is a judgment made without the owner, and the run's calls table shows it in one row.

### The ownership test

The fix line rule above decides which files this run may edit. Name every file the fix lies in, and run `.ok-planner/bin/review owner <the files>`; where this run certifies a sprint and its change deleted a file, add `--base [BASE]`. The command prints one kind per file. Then settle the report or failure by the first of these that holds:

- **A file reads `corpus` only because the review script's list classes it so, and a rule the corpus states decides the file's class otherwise.** The list, `OWNER_PATHS` in the review script, is the defect's site under A8, and the fix lies in the file that holds it: `.ok-planner/bin/review`, or the review script's canonical source where this project's facts below name one. Name that file in the fix's files in place of the misclassed file, and name in the note the corpus rule that decides the file's class, by artifact slug and sentence. Then apply this test again to the new files: the report merges where it leaves the report to merge, and goes `upstream` where it classes the file `suite`.
- **This run certifies a sprint, and the report's entry is C3.** A delta of the certified sprint did not land, and the fix line rule above allows its one corpus write: the copy of the delta's body, or the deletion of the retired file, and the catalog TOCs `python3 .ok-planner/bin/catalog-toc` regenerates. Merge the report as a defect with `--field entry=C3` and its `files` set to the artifact and every collection's catalog TOC (`.ok-planner/design/concepts.md`, `.ok-planner/design/stories.md`, `.ok-planner/design/decisions.md`, `.ok-planner/subjects.md`, and `.ok-planner/practices.md`, and the docspec index `.ok-planner/docspec.md` where `.ok-planner/docspec/` exists), since the tool rewrites them all, and go on. A surface intent delta's artifact is `.ok-planner/surface/surface.md`.
- **A file is `corpus` or `declaration`.** The fix changes what the corpus, a docspec, the surface intent, or the harness settings commit to. `tasks item set <id> --state judgment --note "<the file; its kind; the defect; the evidence>"`, and merge nothing. The owner list files it in the intake as a judgment issue, and the run spends no fix, verify, or restore task on it.
- **A file is `suite`.** The suite maintains it, and the next `/ok` overwrites a local edit. `tasks item set <id> --state upstream --note "<the file; the harm; the evidence>"`, and merge nothing. The owner list files it in the intake.
- **Every file is a `record`.** The act that owns the file changes it, and the run files nothing about it. `tasks item set <id> --state rejected --field choice="left alone: record <the file>" --note "left alone: record; <the file>"`, and merge nothing.
- **Otherwise** the fix lies in files the project owns. Drop from the fix's files any record the report names beside them, and go on.

This test runs in every mode, and before the sprint's scope test.

### The drive's failures

Each failure is one story a driver could not get the benefit of: `failed`, `stuck`, or `blocked`. A merge that turns a correct product into a defect does harm, and so does a merge that clears a failure the story owes. Sort each failure by what the story's text names before you merge it. The story's text, and the Choice of a decision under `.ok-planner/design/`, decide what the product owes. A sprint work item never decides what a story owes.

- **defect**: the story's text, or a decision's Choice, names what the driver could not get, a missing flow included, and the product does not deliver it, or gives a user no way to find how. A page or a message that tells the user something false is a defect, whatever a work item says. For a `failed` story, read the path the driver's actions took, from the frame that receives the user's action to the result the user saw, and name the function where it goes wrong. For a `failed` skill surface, read the file the failure names and the story, and name the sentence or line where the text diverges from the story's intent; the file is the site. A `stuck` story is a defect where a message or a help text the user met failed to say what went wrong or what to do next: name that place and what it says. A `stuck` story is also a defect where the user needed a page, a verb, or a flow the product does not offer, and the story's text, or a decision's Choice, names it: name the frame where the user looked for it, and the sentence that names it. Merge it as a defect, with `--field story=<slug> --field surface=<the failure's surface> --field variant=<the failure's variant>`, then `tasks item set <failure id> --state defect --note "<defect id>"`. The entry is A8, a live artifact's commitment, for a page, a verb, or a flow the story names that the product does not offer, unless A3 fits better; A9 for a page or a message that tells the user something false; and A3 for every other failure. Where this run certifies a sprint and a sprint work item asked for the code that contradicts the story, the entry is C4, a commitment contradicted. Two failures with one cause are one defect naming both stories in `story`, joined by `, ` (`--field 'story=<slug>, <slug>'`), so its confirm drive tries each.
- **not-owed**: the driver sought something beyond what the story's text, or a decision's Choice, names. `tasks item set <failure id> --state not-owed --field choice="<one line: what the story does not owe>" --note "<what the driver sought, and the story's text or Choice it goes beyond>"`.
- **environment**: the story was `blocked` by the stack, the machine, a local tool, or a need a local stack cannot meet. `tasks item set <failure id> --state environment --note "<the cause, and what the owner would do about it>"`.

A3 and A8 cover every story failure: A3 names every failure the drive records among its sites, and A8 every commitment of a live artifact. Each line of what the accept list leaves standing stands only where no entry above also holds, so no line clears a story failure.

Before you merge a defect from a failure, apply the ownership test above to the file its fix lies in; for a skill surface, that is the file the failure names. Go on only where the test leaves the failure to merge. Where this run certifies a sprint, its change runs from the base commit [BASE], and the drive stays inside its scope: apply the sprint catalog's scope test to the function you named, reading it at the base. Where the code stood the same at the base and the sprint's change does not reach it, the defect is real but outside the sprint: `tasks item set <failure id> --state backlog --note "<the site as path:function; the entry; the evidence; why it is outside the sprint>"`, and merge nothing. The owner list files it in the intake for the next run.

Where the story's text, or a decision's Choice, leaves two readings of whether it names what the driver sought, A8 makes the failure a question rather than a defect. Sort it `not-owed` with the note `two readings: <the first>; <the second>; <the sentence each rests on>` and `--field choice="two readings; asked the owner"`, and record a question: `tasks item add --pool calls --key gate --field kind=question --field file=.ok-planner/design/stories/<slug>.md --body "<what the product does>; <the two readings, and the sentence of the story or the Choice each rests on>" --task <task>`.

### A sprint's reports

Where your brief starts `sprint`, this run certifies the sprint at [SPRINT PATH], from the base commit [BASE]. The reports come from the sprint's review passes, from defects the sprint's builders noticed outside their files, from the project's checks, and from the suite, whose reports "The suite's reports" below settles. Judge each by the sprint catalog below as well as the accept list:

1. **Is it real?** As above.
2. **Is it covered?** By an accept-list entry, or by a sprint class: C1, C3, C4, R1 to R5, M1, or, for the suite's reports below, T1 to T4. A report neither covers is rejected.

3a. **May this run edit the file its fix lies in?** Apply the ownership test above, even where the sprint's change edited the file or a delta heading names the artifact. A C3 report merges by the test's C3 bullet: the fix loop lands the delta, and the report is never set `judgment`. Any other report whose fix lies in the corpus is set `judgment`, whatever delta names its artifact. Go on to step 3 only where the test leaves the report to merge.

3. **Is it in the sprint's scope?** Apply the catalog's scope test, reading the site at the base. In scope: merge it as a defect under its area, with `--field entry=<the class code or A1 to A9> --field source=sprint`. A defect the accept list covers whose code stood the same at the base, and which the change does not reach, is real but outside the sprint: `tasks item set <report id> --state backlog --note "<the site; the entry; the evidence; why it is outside the sprint>"`. The owner list files it in the intake for the next run.
4. **Is it already on the list, and is it one defect?** As above. One rule differs: a report on the same flaw as a defect that carries an `issue` field, whatever that defect's area, settles onto it and adds no defect: `tasks item set <report id> --state merged --note "<defect id>"`. Such a defect came from a defect issue the sprint lists under `## Defects`, and its fixer fixes the flaw once. The suite's reports keep their own rule below.

A report of an outcome not reached (C1) or a commitment contradicted (C4) that forks on what the owner wants, where the sprint and corpus do not decide it, is rejected with a question recorded, as for the drive below.

### The suite's reports

A report whose `area` is `sprint-suite` came from the project's test suite: `.ok-planner/bin/tests reports` added it from a whole-suite round of the sprint at [SPRINT PATH]. It carries `entry`, the sprint class (T1 a test fails, T2 a leftover count grew, T3 a product is slow, T4 a lock breach); `test`, the failure's id (a scenario, `leftovers--<kind>`, `stopped--silence`, `perf:<scenario>:<speed item>`, or `locks--<a>--<b>`, where each of `a` and `b` is a test's scenario or a setup group's `group:<id>`); `round`, the round's number; `files`, the product files the failing tests reached, from their `reaches`; `site`; and, for T1, `rerun`, `failed` or `passed`, from the test's run alone after the round. A test the sprint runs checks a promise of the sprint or the corpus, so every suite report is real and in the sprint's scope: skip "Is it real?", the scope test, and the ownership test. Its `files` name what the test reached, not where a fix lies; the fixer finds the site, and the fix line rule above holds it there.

Merge every suite report as a defect of its own, never folded onto another defect: `.ok-planner/bin/tests` reads each suite defect's `test` field to know which failure a held promise or a verified fix settles.

- Where a defect whose `source` is `suite` already names the report's `test` and stands `open`, `fixing`, `promise`, `at-fault`, or `rewrite`, the report is that defect seen again in a later round: `tasks item set <the defect id> --field round=<the report's round>`, and settle the report `merged` with that defect's id.
- Otherwise add the defect: `tasks item add --pool defects --key gate --fingerprint "sprint-suite:<the report's test>:<the report's round>" --field area=sprint-suite --field entry=<the report's entry> --field source=suite --field test=<the report's test> --field round=<the report's round> --field site=<the report's site> --field 'files=[<the report's files>]' --field 'seen=[1]' --field kickbacks=0 --body "<the test; what failed, the output tail quoted; for T2 the kind and its counts before and after; for a `stopped--silence` T1 each test the round left with no result; for T3 the site and the speed item; for T4 the two holders, each a test or a setup group, and each lock name they share with its scope and both modes; the report's id>" --task <task>`, then settle the report `merged`.
  - **T1 with `rerun=passed`**: add `--field flaky=true`. The test failed in the round and passed alone with no change since, so its fixer takes the flaky route.
  - **T4**: the suite command ran two lock holders from two setup groups at the same time that hold one lock name within its scope, at least one of them exclusive; each holder is a test, or a setup group, holding its group locks over its tests' span. Or, a `groups--` entry, it ran two tests of one setup group at the same time, where it runs a group on one worker of its stack, lock or none. No fixer takes it: a test support task of the test stages changes how the suite command starts the setup groups and the tests. Read `testing.run` in `.ok-planner/config.json`, put first in `files` the file of the project's that the command runs and that starts the tests, and add the defect with `--state rewrite`.
  - Where one cause fails several tests, such as one product flaw, add `--field same_as=<the first such defect's id>` to each later one, so one fixer takes them all.

### The backlog's reports

Where your brief starts `backlog`, the reports come from `category: defect` issues in the intake, each with its issue's id in the `issue` field; `.ok-planner/bin/issues show <the id>` prints the whole issue, its discussion included. Judge each like a hunter's report, the ownership test included. In sprint certification these reports come from the defect issues the sprint lists under `## Defects`, which are in the sprint's scope wherever their sites lie, so no scope test applies to them. A report with no site and an empty `files` came from an issue whose problem names no file of this tree: find the site the problem describes and name the files its fix touches. A defect the code no longer shows is rejected with the note `gone`, and the owner list closes its issue. Merge each real one with `--field issue=<the issue id>` and its source `backlog`. Where the issue came from a drive, its problem names the story or stories a driver could not get, the surface, and each variant: add `--field story=<the story slug, or each slug joined by `, `> --field surface=<the surface> --field variant=<the variant, or each joined by `, `>`, so a confirm driver tries the story again once its fix is verified, as a drive defect's does.

### Count

Count each area and hunt over every report and failure your brief names, whatever state each now stands in and whichever attempt at your brief settled it: the items with those ids in `tasks item list --pool reports --key gate --json`, and for the drive in `--pool failures`. Record the counts once, just before you close `done`, one item per area and hunt number in your brief. Where an earlier attempt at your brief (the task your task's `previous` field names, and the one its `previous` names in turn) already recorded an item for that area and hunt (`tasks item list --pool merges --key gate --json`, the items whose `task` is that attempt), update it with `tasks item set <item id> --field new=<n> --field matched=<n> --field rejected=<n> --field judgment=<n> --field upstream=<n>` in place of adding one. Otherwise add it: `tasks item add --pool merges --key gate --state done --field area=<area> --field hunt=<hunt number> --field new=<defects of the area whose first hunt is this one> --field matched=<reports of this hunt folded onto a defect the area already had> --field rejected=<reports and failures of this hunt rejected> --field judgment=<reports and failures of this hunt set to judgment> --field upstream=<reports and failures of this hunt set to upstream> --body "<one line>" --task <task>`. `new` counts defects, not reports: three reports of one new flaw add one. For the drive, record one item with area `drive` and hunt `1`.

### Rules

Edit no file. Stage nothing. Commit nothing.

### Close

`tasks close <task> --outcome done --result "merge: <per area and hunt: new, matched, rejected, judgment, upstream>"`; for the drive, add the counts of failures sorted `defect`, `not-owed`, `environment`, `judgment`, `upstream`, and `rejected`, and, where this run certifies a sprint, `backlog`. A merge that cannot finish records no count and closes `--outcome partial --result "merge: settled: <the report and failure ids settled, by state>; open: <the ids still open>; <what stopped you>"`.

### The sprint catalog

{{SPRINT-CATALOG}}

### The accept list

[ACCEPT]

### This project

[PROJECT]

### The standards, verbatim

[STANDARDS]
