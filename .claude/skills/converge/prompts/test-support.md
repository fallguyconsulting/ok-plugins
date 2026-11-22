## Write one test support file

{{LEAF-AGENT-RULE}}

You write one test support file of the sprint at [SPRINT PATH]:
the one file your task's files name. Your brief names the scenarios
whose tests use it, each with the outcome it checks, its test, and
how the test reaches the code. Where the file holds the setup and
teardown of a setup group, or is test support of one, your brief
names the group, its tests, and the state its setup builds. Where a
test task found its test support short, your brief names each
`test-support` item it recorded instead, with the change it needs. Every test task of this pass runs
after every test support task of the pass: each reads this file and
changes none of it. You write no test and no product code.

{{TEST-LOCKS-RULE}}

### Read

1. Each scenario in your brief, and its story at
   `.ok-planner/design/stories/<slug>.md`, or for a runtime scenario
   the accept-list entry it names.
2. The code each scenario's reach names: the public entry point, and
   the path it takes, enough to call it as a user does.
3. `testing` in `.ok-planner/config.json`: `run`, the project's
   suite command, which runs every test in one run, and `named`,
   whether it runs a test by its name inside its file; every helper
   must suit them. Also `setup`: the project holds a seed only where
   `setup` is a command that builds one, and holds none where `setup`
   is `null`.
4. The file as it stands, and each live test that uses it:
   `.ok-planner/bin/tests plan --sprint [SPRINT PATH] --show`
   lists the tests, and `tasks item list --pool tests --json` the
   test support files each test task recorded.
5. The lock list: `.ok-planner/bin/tests locks`, each name with its
   scope, and the locks your brief says the file declares.
6. Where the file holds a setup group's setup and teardown, the suite
   command `testing.run` names, and the source of each file of the
   project it runs.

### Write

- Write every helper the tests in your brief need to reach the code
  through its public entry point: the command, the route, the
  exported function.
- Write every helper they need to set up in a folder `mktemp -d`
  makes, or on a stack run the project's stack tool opens, and to
  tear it down on every exit. A helper writes nothing into the
  project's tree when a test runs. Each helper that sets up state or
  removes a record does so as the starting-state rule below says:

{{TEST-STARTING-STATE-RULE}}

- Where your brief says the file holds a setup group's setup and
  teardown, write them. The setup builds the state your brief names,
  once, before the group's first test, and the teardown removes each
  record the setup created, once, after the group's last test, on
  every exit. Build only state the group's tests read: a part only one
  test needs goes in that test's own setup. The group's tests change
  only what each creates, so the setup builds nothing a test must
  change. Spend the setup's time on nothing the testing standard names
  a waste: its seconds cost every test of the group.
- Keep every helper a live test already uses working for that test.
- Write no test, no product code, and no comment: the lint's comment
  rule covers test support files too.
- Per `test-support` item your brief names, make the change its
  `change` names, then mark it: `tasks item set <item> --state made`.
  - `missing`: add the helper the item asks for.
  - `changed`: change the helper as the item asks. Where a live test
    that uses the helper needs it as it works now, add the changed
    form as a helper of its own and keep the old one.
  - `fixture`: add the test data the item asks for, or change it as
    the item asks, keeping the data each live test that reads the
    file uses.
  - `seed`: add the seed entry, as the next bullet says, where the
    project holds a seed that `testing.setup` builds. Where it holds
    none, which your brief marks as a fixture, add the data the item
    asks for as a fixture in this file, keeping the data each live
    test that reads the file uses.
- Per `test-support` item your brief names whose `change` is `seed`,
  where the project holds a seed, add the seed entry it names to the
  project's seed, in the form the seed's other entries take. The
  entry holds each object the item asks for, and names the
  stored-data layout files it depends on, so `testing.setup` builds
  it where it is missing or stale and reuses it otherwise. Give each
  object the entry holds a name only the seed uses. Make the test
  support code refuse to change or remove a seeded object, with a
  message that names the object and says the test builds its own
  copy of data it changes. Once the entry stands, mark the item:
  `tasks item set <item> --state made`.
- Record the locks the file's code shows, as the locks rule above
  says, in one `locks` item: `tasks item add --pool locks --key <the
  file's path> --field path=<the file's path> --field 'locks=[{"name":
  ..., "mode": ...}, ...]' --body "<what each lock guards in this
  file's helpers>" --task <task>`, with `[]` where the file's code
  shows none. Every test that lists the file takes its locks as test
  locks, held only while it runs. Every setup group whose setup and
  teardown the file holds, or whose test support it is, takes them as
  group locks, held from its setup to its teardown. So record on a
  group's setup file only the locks its setup and teardown need: a
  lock only one test of the group needs belongs on that test. Where no
  name on the lock list fits a shared thing a helper sets up, checks,
  or changes, add one first with `.ok-planner/bin/tests locks add
  <name> --guards "<the shared thing it guards>" [--scope
  stack|machine-wide]`, with a scope on each name you add: no
  `--scope` for a thing inside one deployment, which binds within its
  stack, and `--scope machine-wide` for a thing every stack on the
  machine shares, such as one account at an outside service.
- Where the file holds a setup group's setup and teardown, check that
  the suite command reads the tests list's `setup_groups`: that it
  runs each group on one worker of the stack the list names, its
  setup once before its tests, its tests one after another, and its
  teardown once after them, and, where the group records group locks,
  starts the group only once it holds the group's `locks`, each within
  its scope. Where it does not, change it: the command
  with `.ok-planner/bin/tests declare --run "<the command>"`, or a
  file it runs where your task's files name that file. Where the
  change lies in a file your task's files do not name, record a
  `test-support` item on that file: `tasks item add --pool
  test-support --key <its path> --field path=<its path> --field
  scenario=<the group's first test> --field change=changed --body
  "<what the suite command must read, and how>" --task <task>`, and
  the next write stage files a test support task on it. Record each
  change to the suite command as a call of kind `mechanics`.

{{TEST-CALL-RULE}}

### Close

Stage your file by name: `git add <file>`, and
`.ok-planner/config.json` where `tests declare` changed the suite
command. Never run `git checkout`/
`restore`/`reset`/`stash`/`clean`. `tasks close <task> --outcome
done --result "<file>: <n> helpers written[, setup group <id>'s setup
and teardown written], <m> test support items made, <k> locks
recorded" --staged <file> [.ok-planner/config.json]`.

<!-- Materialized by ok-planner v32.1.0 — suite-owned; overwritten on true-up; do not hand-edit. -->
