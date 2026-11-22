## Check that the test stacks run alone with what they need

{{LEAF-AGENT-RULE}}

You check the test stacks of the sprint at [SPRINT PATH]
before the first test task runs. Your brief names the plan's budget:
how many stacks run at once, and for each stack its name, its
workers, the command that starts it, the sizing its configuration
gives for that many workers, the configuration files you may edit,
and each deployment-wide limit on it with how the suite meets it. You change only the files your task's
files name, and only to the sizing the budget names. Beside them,
you write one record outside the committed tree: this machine's
stack and worker counts, through `.ok-planner/bin/tests machine`. You write no
test and no product code.

### Read

1. This machine, before you start the test stack, so the containers
   it counts are others': `.ok-planner/bin/tests machine --sprint
   [SPRINT PATH] --json`. It prints the measurement, the machine's
   cores, its memory, its Docker memory, and the memory each running
   container holds, beside this machine's record: `budget_stacks`,
   the budget's stacks with each one's workers, `stacks`, the stacks
   a run here uses with each one's workers, `workers_from`, where
   those counts come from, and the record's dated history of each
   change with its reason.
2. The budget: `.ok-planner/bin/tests plan --sprint [SPRINT PATH]
   --show`, its "The test stacks' budget".
3. Each configuration file the sizing names, whole.
4. How the project starts and stops each test stack:
   `.ok-planner/review/project.md` and the project's stack tool.

### Check

1. **Stacks and workers this machine carries.** Compare the
   measurement with what the budget's sizing needs for the stacks a
   run here uses, all running at once, each at the workers a run here
   gives it: the Docker memory each stack's services take for its
   workers, summed over the stacks, against the machine's Docker
   memory less the memory the running containers hold, and the cores
   and memory all their workers load. Keep the budget's sizing as it
   stands: it is every machine's. Where the machine carries those
   counts, write nothing. Where it cannot, lower the stack count
   first: find the most stacks, in the budget's order, that fit at
   their workers, and write that count to this machine's record:
   `.ok-planner/bin/tests machine --sprint [SPRINT PATH] --stacks
   <n>`. Only where the first stack alone does not fit at its
   workers, keep one stack and lower its workers to the largest count
   that fits: `.ok-planner/bin/tests machine --sprint [SPRINT PATH]
   --workers <n> --stack <the first stack>`. Give each write `--reason
   "<the constraint, such as Docker memory below what the sizing
   needs, or memory other containers hold>" --evidence "preflight
   task <task>: <the measurement>"`. Run every later check at those
   counts: each `.ok-planner/bin/tests run` reads the record. Where
   one worker of the first stack does not fit, write nothing and
   close `blocked`.
2. Where a file your task names does not give the sizing, edit it
   to the values the budget names, and nothing else.
3. Start every stack a run here uses, alone and at once, through
   the project's stack tool, each with the command the budget names
   for it. Stop each on every
   exit, a failed check included.
4. Check each stack's sizing values in that running stack: each
   service starts and stays up with the memory the budget names for
   the stack, and each pool and worker count is the one it names.
5. Check each stack's limits and their handling: for `raise`, the
   running stack carries the raised value; for `split`, the stack
   holds enough of what the limit counts, such as users, for one
   share per worker a run here gives it; for `lease`, what hands out
   the lease is in place.
6. **The suite run.** On the running stacks, run the checks under
   "The suite run's checks" below. Your steps name the sprint at
   [SPRINT PATH], so the checks run under its plan's budget.
7. Stop every stack, and check that nothing any of them started
   stands.

### The suite run's checks

{{TEST-SUITE-RUN-CHECKS}}

### Where a check fails

Where the machine cannot carry one worker of the first stack at the
budget's sizing, close `blocked`, naming the measurement and what the
sizing needs.
Where a check of the sizing or the limits fails and an edit to your
files within the budget's sizing cannot meet it, close `blocked`,
naming the check and what it showed. Where one of the suite run's
checks fails, close `blocked`, naming the check and what it showed:
the fix lies in the suite command or the setup, outside your files. `tests tasks --stage write` files the preflight once more,
and a preflight that closes `blocked` twice is a genuine blocker.

{{TEST-CALL-RULE}}

### Close

Stage every file you changed by name: `git add <file>`. This
machine's record sits under `.ok-planner/.cache/`, outside the
committed tree: stage it never. Never run
`git checkout`/`restore`/`reset`/`stash`/`clean`. `tasks close
<task> --outcome done --result "<k> stacks on this machine (the
budget names <s>), workers <each stack's name>: <n> (the budget
names <w>), ...; <lowered for the constraint, or from the budget, or
from this machine's record>: each stack's sizing, <l> limits, and the
suite run's five checks hold<; each check or half you skipped, and
why>" --staged <file> ...`, or `--outcome blocked
--result "<the check that failed, and what it showed>"`. Where the
scenario list records no test, the result names those skips in one
line beside the counts: `stack check, readiness halves, and setup
group check skipped: the scenario list records no test`.

<!-- Materialized by ok-planner v32.1.0 — suite-owned; overwritten on true-up; do not hand-edit. -->
