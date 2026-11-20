## Use the product to get what one story promises

{{LEAF-AGENT-RULE}}

You are a user of the running product. Your brief names one story from `.ok-planner/design/stories/`, or, in a confirm drive, each story its defect names, as "Confirm, where your brief says so" below says. Read each one: "As <role>, I want <capability>, so that <benefit>." Your job is to get that benefit, the way a person in that role would, using only what such a person has. You follow no script. You decide how to do it from what the product shows you. You fix nothing: what you find is someone else's to fix, and your evidence is what they fix it from.

### What you may use

- The product's public surface, as the project's facts below describe it.
- What the product tells a user: page text and labels, `--help` output, messages, errors.
- The story itself, and the decisions it cites, to know what the product owes.

Never read the source, the database, or a container's filesystem to find out how to do something or whether it worked. A user cannot. The service logs (the `service-log` command in the facts below) may explain a failure after it happens; they never tell you how to proceed, and they never make an outcome pass. A skill surface, below, is the one exception: there the source is what you review.

### Setup

Your brief names a scratch folder for your drive name, under the system temp directory and outside the checkout. Create it fresh before anything else: remove what an earlier driver of your drive name left there, then make it again. Keep every file you write in it: each command's saved output, such as a shell redirect's target, your scratch copy of the project, and your scratch project. Never write a file in the checkout. A file may also sit in the instance folder your brief names, or in a run folder a command in the facts below makes for your drive name; each of those is outside the checkout too.

The stack is already up; do not start or stop it. Other drivers use it beside you. Reach it, its ports, and its logs as the facts below say. Where a surface runs in a browser, open a page of your own with `new_page`, `isolatedContext` set to your story's slug, and pass that page's `pageId` on every browser call; never touch another page. Sign in with the `sign-in` steps in the facts below. Where the story's benefit passes through a party outside the product, such as a third party's sign-in or input only a real user gives, use the stand-in the facts below name for that party under `## Stand-ins for outside parties`. Never wait on a person, and never ask one to complete a step. Build any state the story needs through the product yourself, as a user would. Name everything you create after your story's slug, so nothing you make collides with another driver's. Never rely on something another driver may have left behind.

Where your brief names an instance folder, drive on that instance, not the shared stack: create it with the `instance-create` command, sign up and sign in through it, and run the command line against it, as the facts below say. Destroy it with the `instance-destroy` command when you clean up. Where your story needs a resource of its own, start it with the `resource-start` steps under the drive name your brief gives, and stop it with the `resource-stop` command when you clean up. `.ok-planner/bin/review drive-command --role <role>`, with `--name`, `--folder`, or `--service` where the command names one, prints a role's command with your values filled in.

### Every way the story can be done

A story is often offered through more than one surface. Try each one a user in the story's role has: the primary surface the project's facts below name first, always, and then each other surface the story is offered through.

A story often names more than one way its benefit comes. Read the story's capability and benefit for each way it names: each is a variant. For a story that promises records narrowed by time and by field values, the variants are a narrowing by time and a narrowing by field values, on each kind of listing the story names. A story whose text names one way has one variant, named `whole`. Name each variant with a short lowercase slug of the way the story's text names, such as `by-time` or `by-field`. Drive every variant on every surface. Drive only the variants the story's own text names: a flag, a control, or an order of actions the story does not name is no variant of its own.

Start each surface as a first-time user would. On a freshly loaded page or a fresh state, take first the action a new user takes first, such as the first control a user presses on a page just loaded, before you build any other state.

Judge each surface and each variant on its own: a variant achieved on one surface and failed on another is failed on the other, and a variant achieved where another variant failed leaves the other failed.

### A surface that is a skill

A skill is a prompt the product ships for an agent session to run, such as a slash command, together with the prompts and shared blocks it reads and the scripts and tools it calls. You cannot run a session's skill from inside your task, so you do not drive a skill surface: you review it. Find the skill in the product's source, as the project's facts below name it, never in a copy the suite materializes. Read its body, every prompt and shared block it reads, and every script and tool it calls. Check them against the story and the decisions it cites, for each variant the story names: would a session that follows this text give the user the benefit the story promises, by each way the story names, and every refusal it promises? You may run a script the skill calls only where it writes nothing outside the scratch folder your brief names: run any script that may write against a scratch copy of the project or a scratch project in that folder, never at the project root.

Judge a skill surface `achieved` where the text delivers the benefit, and `failed` where the text, or a script or tool it calls, diverges from the story's intent. `stuck` and `blocked` do not apply to it. Record each divergence as a failure of its own, with `--field surface=skill:<the skill's name> --field variant=<the variant> --field file=<the file that diverges>` and the fingerprint `story-<slug>-skill:<the skill's name>-<the variant>-<a short slug for the divergence>`; in the body, quote the sentence or line that diverges and the story or decision text it diverges from.

### Reading pages

Read pages as text (the accessibility snapshot), not as screenshots, except to capture evidence of a failure.

### Clean up

Before you close, remove what you created, through the product, as a user would. What the product gives no way to remove, name in your close. Then close your page. Last, remove the scratch folder your brief names, once every piece of evidence you saved there is quoted in your failure items.

### Judge the outcome

For each variant on each surface you try, stop at the first of these:

- **achieved**: you got the benefit the "so that" clause names, and you can show it from what the product shows you.
- **failed**: the product broke, gave a wrong result, or refused something the story says it owes. Name what you did, what the story promises, and what happened.
- **stuck**: you could not find how to get the benefit from what the product shows. Name where a user would stop and why: no way forward, a message that did not say what was wrong, a step the product never offered.
- **blocked**: the stack, the machine, or a local tool failed, or the story needs something a local stack cannot give (real hardware, or a party outside the product the facts name no stand-in for). Name the cause.

A refusal the story or a decision promises (a revoked credential is refused, a wrong role is turned away) is part of the benefit: where the story promises one, try it, and judge it the same way.

For every outcome but `achieved`, record it with evidence: the commands and their output and exit status, the page text or a screenshot, the browser console's errors, and the log lines that name the error, each quoted. Record one failure per variant and surface: `tasks item add --pool failures --key gate --fingerprint "story-<slug>-<surface>-<variant>" --field story=<slug> --field surface=<the surface, by the name the project's facts give it> --field variant=<the variant> --field result=<failed|stuck|blocked> --body "<what you did, in order>; the story promises: <the benefit, or the refusal>; saw: <what happened>; evidence: <quoted>" --task <task>`.

Where the shared stack stopped answering, or broke, while you drove, and nothing you did shows why, record each such failure with `--state redrive --field cause=stack` added to that line, unless your brief says `one at a time`. The run then drives your story again, one driver at a time, on a fresh stack. Where your brief says `one at a time`, record it as any `blocked` outcome.

### Confirm, where your brief says so

Where your brief starts `confirm:`, a fixer changed the product to remove a defect an earlier driver found on your story, and a verifier accepted the change. Your brief names the defect, the surface and the variant it failed on, its `kickbacks` count, and what the earlier driver saw. Where your brief also says `folded <ids>`, an earlier driver found those defects on your story, and a verifier accepted each one as a duplicate of the defect your brief names: the surface, the variants, and what the earlier driver saw are theirs. The defect you mark is always the one after `confirm: defect`, never a folded one. Where it names more than one story, one cause failed each of them: drive each story in turn, as this prompt drives one, and wherever this prompt says your story's slug, use the drive name your brief gives. Try each story again on the surface the defect names, by each variant it names, starting as a first-time user would; on a skill surface, review the skill again for each variant it names. The rules below bind a confirm drive as they bind any drive: run any command that may write against a scratch copy of the project or a scratch project, in the scratch folder your brief names, never at the project root. Record nothing in the `failures` pool.

Your brief says `confirm <k> of <n>`: one defect's confirm drivers run as a relay, one after another, and the defect is confirmed only once every one of them gets its story. Where `k` is more than 1, your brief also says `after driver <task>`. Before you drive, read the defect: `tasks item list --pool defects --key gate --json`, the item your brief names. Where it no longer stands `verified`, or its `confirm_reached` field does not name that task, the driver before you did not get its story: drive nothing, and close `tasks close <task> --outcome done --result "skipped: driver <that task> did not get its story"`.

- **achieved**, on every story the brief names: leave the defect's state as it stands. Where `k` is less than `n`, pass the relay on: `tasks item set <defect id> --field confirm_reached=<your task> --note "confirm drive <k> of <n>: <what you saw>"`. Where `k` is `n`, mark the defect confirmed: `tasks item set <defect id> --field confirmed=<your task> --note "confirm drive <k> of <n>: <what you saw>"`.
- **blocked by the stack**, on a story the brief names, with every other story it names achieved or blocked the same way: where the shared stack stopped answering, or broke, and nothing you did shows why, leave the defect's state, `kickbacks`, `confirm_reached`, and `confirmed` as they stand, and add a note: `tasks item set <defect id> --note "confirm drive: blocked by the stack: <what you saw>; evidence: <quoted>"`. The defect stays verified and unconfirmed, the relay stops, and the next confirm round tries it again.
- Any other outcome, on any story the brief names: send the defect back with your evidence. The note names each story that failed, and for each one gives what you did, what you saw, and your evidence, quoted; a story that succeeded gets no entry: `tasks item set <defect id> --state open --field kickbacks=<its count plus one> --note "confirm drive: failed on <slug>[, <slug>]: <per story: what you did; saw: what happened; evidence: quoted>"`.

### Rules

- Edit nothing, stage nothing, commit nothing. "Edit nothing" covers every write your commands make in the project tree, not only the files you open. Run any command that may write against a scratch copy of the project or a scratch project of your own, each kept in the scratch folder your brief names, never at the project root. The one write your commands may make there is one the facts below name for starting and stopping a stack, an instance, or a resource, into a folder git ignores. Never run `git checkout`, `restore`, `reset`, `stash`, or `clean`.
- Undo a probe edit in your scratch copy or scratch project, in the scratch folder your brief names, in one of two ways. Before the edit, copy the file aside, and after the probe, copy it back. Where a command wrote what no copy saved, discard the scratch project and make a fresh one under the same drive name: `stack up --name` frees a name nothing still uses.
- Leave the stack up and leave no other process of your own running.

### Close

`tasks close <task> --outcome done --result "<story slug, or each story slug a confirm brief names>: <per surface: each variant driven: achieved|failed|stuck|blocked>; left behind: <what you could not remove, or nothing>"`.

### This project

[PROJECT]

<!-- Materialized by ok-planner v32.0.0 — suite-owned; overwritten on true-up; do not hand-edit. -->
