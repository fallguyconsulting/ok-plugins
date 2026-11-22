# Completion report: Sprint: Tenth intake drain

Sprint: `.ok-planner/sprints/2026-11-21-tenth-intake-drain.md`

## Stages

- t1 — deltas-recorded. decision:archive-read-by-nothing; decision:docspec-stamp-opens-the-window; issue:closed-record-ledger-rollback-on-failed-conversion; issue:docs-stamp-rerun-after-dropped-claim — done
- t2 — true-up-mid-run. work-item:1; decision:live-sprints-brought-current-on-true-up; story:true-up-project-estate; issue:true-up-refuses-during-a-sprint-run — done
- t3 — true-up-hints. work-item:2; decision:true-up-prose-flags-judged-by-the-agent; decision:true-up-asks-once-before-destructive-steps; decision:whole-file-ownership; story:true-up-project-estate; issue:true-up-judgment-moves-to-the-agent — done
- t4 — setup-groups. work-item:3; decision:setup-groups-share-one-setup; decision:scenario-list-decided-once; decision:tests-isolated-unless-declared; issue:test-stacks-carry-their-own-locks — done
- t5 — budget-stacks. work-item:4; work-item:9; decision:test-stack-budgeted-as-one-resource; decision:workers-sized-per-machine; story:suite-fits-the-machine-it-runs-on; issue:preflight-pass-counted-per-machine — done
- t6 — lock-scope-list. work-item:6; decision:locks-scoped-per-stack-or-machine-wide — done
- t7 — placement-contract. work-item:5; decision:setup-groups-placed-before-the-run; decision:project-owns-its-suite-command; decision:result-lines-carry-phase-seconds; decision:tests-run-in-a-new-random-order — done
- t8 — run-locks-scoped. work-item:6; decision:runs-lock-what-their-tests-declare; decision:locks-scoped-per-stack-or-machine-wide — done
- t9 — breach-check. work-item:6; I101; decision:rounds-checked-against-the-locks; decision:round-failure-cleared-by-a-later-round — done
- t10 — ranking-phases. work-item:7; decision:ranking-charges-each-test-its-wall-time-cost; decision:speed-ranked-by-median-seconds; decision:speed-acceptance-outlives-support-changes — done
- t11 — window-fixer. work-item:8; I101; decision:flaky-tests-traced-through-the-round-window — done
- t12 — preflight-checks. work-item:10; I100; decision:suite-contracts-checked-before-a-round; decision:test-stack-budgeted-as-one-resource — done
- t13 — standard-three-units. work-item:11; work-item:9; decision:tests-spend-time-only-on-their-outcome; decision:tests-set-up-their-own-starting-state; decision:tests-remove-what-they-create; decision:shared-outcomes-checked-for-a-new-instance; decision:locks-named-from-a-project-list; decision:locks-grow-from-observed-failures; decision:second-whole-suite-round-refuses; decision:testing-set-up-by-its-own-verb; story:suite-gets-faster-over-time — done
- t14 — prompts-three-units. work-item:11; decision:speed-read-at-three-points; decision:test-support-written-before-tests; story:suite-gets-faster-over-time — done

## Calls

| id | kind | stage or role | site | choice |
|---|---|---|---|---|
| i1 | improvement | true-up-mid-run | plugins/ok/families/ok-planner/admin/true-up::rewrite_plan | I1: rewrite_plan and LIVE_SPRINT_KINDS read SPRINTS_DIR and DOC_SPRINTS_DIR |
| i2 | improvement | true-up-mid-run | plugins/ok/families/ok-planner/admin/true-up::earlier_certified_sprints | I2: certification names read from carried_review(); SPRINT_BASE, SPRINT_CERTIFIED, CERTIFICATION_HEA |
| i3 | call | true-up-mid-run | plugins/ok/families/ok-planner/admin/true-up::mid_run_sprints | malformed closed-record ledger refuses with exit 4, not 1 |
| i4 | call | true-up-mid-run | plugins/ok/families/ok-planner/admin/true-up::mid_run_refusal | refusal line = notes' verbatim form plus the abandon and restore-from-HEAD sentences the calls requi |
| i5 | call | true-up-mid-run | plugins/ok/families/ok-planner/admin/true-up::live_sprints | live_sprints moved up beside the guard, which reuses it |
| i6 | call | true-up-mid-run | plugins/ok/families/ok-planner/scripts/tests::lean_profile_failures | the LEAN_RECORD read_json refusal on the tests profiles path also names the restore |
| i7 | call | true-up-hints | plugins/ok/families/ok-planner/admin/true-up::diagnose (bash wrapper) | exit-3 line reads 'the input questions above await an answer' |
| i8 | call | true-up-hints | plugins/ok/families/ok-planner/admin/true-up::resolve_hint | refuse a file that no longer holds a listed line where the block names it |
| i9 | call | true-up-hints | plugins/ok/families/ok-planner/admin/true-up::resolve_hint | write the standing record only where pruning or a new stand changes it |
| i10 | call | true-up-hints | plugins/ok/skills/ok/SKILL.md::step 5 | hint answer is step 5.1; later sub-steps renumbered to 5.2-5.5 |
| i11 | call | true-up-hints | plugins/ok/families/ok-planner/admin/true-up::stack_facts_questions | one function, stack_facts_questions, yields stack-lines then hint |
| i12 | call | setup-groups | plugins/ok/families/ok-planner/scripts/tests::setup_group_problems | a setup group id may equal no scenario id, refused in read_state and plan_failures |
| i13 | call | setup-groups | plugins/ok/families/ok-planner/scripts/tests::planned_setup_groups | a planner's scenarios item may carry setup_group=own to take no group, so a keep or rewrite need not |
| i14 | call | setup-groups | plugins/ok/families/ok-planner/scripts/tests::stray_paths | group files count as claimed by each test of the group and as recorded test support |
| i15 | call | setup-groups | plugins/ok/families/ok-planner/scripts/tests::cmd_scenarios | text output lists only recorded setup groups; a scenario with none prints Setup group: its own |
| i16 | call | setup-groups | plugins/ok/families/ok-planner/scripts/tests::scenario_brief | briefs list the scenario's own test support and test locks, then a Setup group sentence naming the g |
| i17 | call | setup-groups | plugins/ok/families/ok-planner/scripts/tests::take_record | a tests item's setup_group other than own refuses, naming the item and its task |
| i18 | call | setup-groups | plugins/ok/families/ok-planner/scripts/tests::setup_groups_of | setup_groups_of(state, plan, live, support) is pure; live entries carry setup_group and group_files; |
| i19 | call | setup-groups | plugins/ok/families/ok-planner/scripts/tests::cmd_plan | plan --show computes group locks from the scenario list's test_support_locks alone |
| i20 | call | budget-stacks | plugins/ok/families/ok-planner/scripts/tests::read_state | stacked_budget runs in read_state, written_plan, and passed_here, so every reader sees the stacked f |
| i21 | call | budget-stacks | plugins/ok/families/ok-planner/scripts/tests::tested_round | run line already takes item 5's form; the tests list's workers and the header's workers are the firs |
| i22 | call | budget-stacks | plugins/ok/families/ok-planner/scripts/tests::speed_source | ranking under the current lock_bound counts the budget's workers summed over its stacks |
| i23 | call | budget-stacks | plugins/ok/families/ok-planner/scripts/tests::cmd_bound | tests bound defaults: --stacks the budget's stack count, --workers the budget's first stack's worker |
| i24 | call | budget-stacks | plugins/ok/families/ok-planner/scripts/tests::planned_budget | a limit whose stack no budget item names refuses the assembly; the budget's said joins each item's f |
| i25 | call | budget-stacks | plugins/ok/families/ok-planner/scripts/tests::machine_counts | a machine write merges: --stacks alone keeps the stacks' workers, --workers alone sets every stack t |
| i26 | call | budget-stacks | plugins/ok/families/ok-planner/scripts/tests::machine_stacks | flag_stack is built now and refuses a name the budget lacks or the machine does not run; cmd_run pas |
| i27 | call | budget-stacks | plugins/ok/families/ok-planner/scripts/tests::converted_list | convert-state --clear drops stamps only where the support or locks form converts; the budget trait p |
| i28 | call | budget-stacks | plugins/ok/families/ok-planner/admin/true-up::test_state_conversion | true-up imports BUDGET_EARLIER, earlier_line, and LOCKED_LINE from the carried tests tool; a budget- |
| i29 | call | budget-stacks | plugins/ok/families/ok-planner/scripts/tests::print_plan | the plan summary's heading becomes 'The test stacks' budget', and its readers in test-preflight.md a |
| i30 | call | budget-stacks | plugins/ok/families/ok-planner/scripts/tests::test_verify_brief | the verify brief's last line reads 'The budget's workers, per stack: <name>: <w> workers, ...' |
| i31 | call | budget-stacks | plugins/ok/families/ok-planner/skills/converge/prompts/test-preflight.md::Read 1 | the preflight reads tests machine --json per stack and writes --stacks or --workers [--stack]; check |
| i32 | call | lock-scope-list | plugins/ok/families/ok-planner/scripts/tests::changed_lock_list | locks scope to the scope a name already has prints unchanged and rewrites the list, refusing nothing |
| i33 | call | lock-scope-list | plugins/ok/families/ok-planner/scripts/tests::changed_lock_list | locks add prints the scope it wrote: 'added: the lock <name>, which guards <line>, scoped <scope>' |
| i34 | call | lock-scope-list | plugins/ok/families/ok-planner/scripts/tests::LOCK_LIST_SHAPE | one LOCK_LIST_SHAPE constant names the entry shape in the three lock list refusals (read_state, conv |
| i35 | call | placement-contract | plugins/ok/families/ok-planner/scripts/tests::stack_bound | stack_bound(groups, holders, workers) defined here; lock_bound is now a wrapper over it |
| i36 | fork | placement-contract | plugins/ok/families/ok-planner/scripts/tests::place_groups | ties go to the stack with the fewest tests placed, then the stack listed first |
| i37 | call | placement-contract | plugins/ok/families/ok-planner/scripts/tests::placed_seconds | a recorded group's unranked tests count 0; a fallback group's tests share its seconds equally |
| i38 | call | placement-contract | plugins/ok/families/ok-planner/scripts/tests::run_targets | a --from entry's setup_group groups entries with no group lock; a non-slug or a scenario-colliding i |
| i39 | call | placement-contract | plugins/ok/families/ok-planner/scripts/tests::line_placement | optional line fields read in a new line_placement called by take_line; reported() keeps checking onl |
| i40 | call | placement-contract | plugins/ok/families/ok-planner/scripts/tests::round_stacks | an earlier header with no workers reads as stacks null; earlier result rows keep no stack field |
| i41 | call | placement-contract | plugins/ok/families/ok-planner/scripts/tests::lock_modes | a run now also takes its setup groups' group locks, in today's one-file-per-name form |
| i42 | call | placement-contract | plugins/ok/families/ok-planner/scripts/tests::cmd_run | stacks carry each budget stack's start into OK_PLANNER_TEST_STACKS through stack_starts; start is no |
| i43 | call | placement-contract | plugins/ok/families/ok-planner/scripts/tests::tested_round | the run: line already had item 5's form (t5); the slowest list stays for item 7 |
| i44 | call | placement-contract | plugins/ok/families/ok-planner/skills/converge/prompts/fix.md::step 1 | fix.md and verify.md still name the header's workers, which moved into stacks; t11 owns both files |
| i45 | call | run-locks-scoped | plugins/ok/families/ok-planner/scripts/tests::taken_locks | stack locks first (by stack, then name), then machine-wide locks by name |
| i46 | improvement | breach-check | plugins/ok/families/ok-planner/scripts/tests::round_holders | I101: one round_holders(entry) builds every lock holder of a round |
| i47 | call | breach-check | plugins/ok/families/ok-planner/scripts/tests::round_holders | a group's stack is the reported_stack of its earliest-arriving line, else the header's group stack;  |
| i48 | call | breach-check | plugins/ok/families/ok-planner/scripts/tests::lock_failures | a group holder's tests field lists every test the header places in the group, run or not; its span r |
| i49 | call | breach-check | plugins/ok/families/ok-planner/scripts/tests::lock_failures | breach tail names each holder with its stack, each lock with its stack or machine-wide scope and bot |
| i50 | call | breach-check | plugins/ok/families/ok-planner/scripts/tests::entry_tests | the failure locks branch is removed: every lock breach now carries tests, so entry_tests reads tests |
| i51 | call | breach-check | plugins/ok/families/ok-planner/skills/converge/SKILL.md::step 5a and 6a | 5a and 6a read the tests field of the defect's failure from tests failures --json, the entry whose s |
| i52 | call | ranking-phases | plugins/ok/families/ok-planner/scripts/tests::call_seconds_of | a line with some phase seconds and no call_seconds counts seconds less the setup and teardown it giv |
| i53 | call | ranking-phases | plugins/ok/families/ok-planner/scripts/tests::group_median_seconds | a setup group's round value counts only where every line of the group passed and at least one gives  |
| i54 | call | ranking-phases | plugins/ok/families/ok-planner/scripts/tests::speed_rows | groups of one get ranking rows (placement and the bound read them) but no speed task; the test's bri |
| i55 | call | ranking-phases | plugins/ok/families/ok-planner/scripts/tests::support_written | a test support task settles a group send-back when its closed timestamp is later than the verdict it |
| i56 | call | ranking-phases | plugins/ok/families/ok-planner/scripts/tests::speed_refusal | --stage speed --from state refuses while a setup group stands sent back with no test support task on |
| i57 | call | ranking-phases | plugins/ok/families/ok-planner/scripts/tests::speed_source | a round recorded without stacks or locks ranks under the even bound over the budget's stacks, the sc |
| i58 | call | ranking-phases | plugins/ok/families/ok-planner/scripts/tests::live_layout | slowest, bound, speed, and stamp refuse a lock name the lock list lacks with the run's refusal messa |
| i59 | call | ranking-phases | plugins/ok/families/ok-planner/scripts/tests::cmd_slowest | slowest --json rows carry stacks [{name, workers}] and stack in place of the workers count; group ro |
| i60 | call | ranking-phases | plugins/ok/families/ok-planner/scripts/tests::stack_bound | stack_bound takes an explicit spread argument; placement passes 1, even_bound passes the stack count |
| i61 | call | ranking-phases | plugins/ok/families/ok-planner/scripts/tests::group_settled | a setup group's latest verdict reads only accepted and sent-back items; a product-slow item on a gro |
| i62 | noticed | ranking-phases | plugins/ok/families/ok-planner/skills/converge/SKILL.md::step 2 (the speed read) | left as it stands; outside this stage's files |
| i63 | improvement | window-fixer | plugins/ok/families/ok-planner/scripts/tests::window_lines | I101: window_lines reads its holders from round_holders |
| i64 | call | window-fixer | plugins/ok/families/ok-planner/scripts/tests::window_lines | earlier_in_group lists each sibling that started before the failing test ended |
| i65 | call | window-fixer | plugins/ok/families/ok-planner/scripts/tests::window_lines | window selects machine-wide holders by the lock list's scopes as they stand |
| i66 | call | window-fixer | plugins/ok/families/ok-planner/scripts/tests::window_text | text prints other_stacks and the second section only where the round ran more than one stack |
| i67 | call | window-fixer | plugins/ok/families/ok-planner/scripts/tests::window_lines | every window line carries level and id in place of scenario |
| i68 | call | window-fixer | .ok-planner/review/project.md::tests | tests bullet drops the window refusal of a test with no recorded run |
| i69 | call | window-fixer | plugins/ok/families/ok-planner/skills/converge/prompts/fix.md::step 1 | fix.md step 1 reads the round header's stacks and setup_groups |
| i70 | improvement | preflight-checks | plugins/ok/families/ok-planner/skills/_sprint/shared.md::TEST-SUITE-RUN-CHECKS | I100: the suite run's four checks live once in {{TEST-SUITE-RUN-CHECKS}} |
| i71 | call | preflight-checks | plugins/ok/families/ok-planner/skills/_sprint/shared.md::TEST-SUITE-RUN-CHECKS | one scratch resource name, suite-check-<stamp>, for both sites |
| i72 | call | preflight-checks | plugins/ok/families/ok-planner/skills/_sprint/shared.md::TEST-SUITE-RUN-CHECKS | lock-pair check skipped whole where no stack has budget workers of 2 or more, as the notes say |
| i73 | call | preflight-checks | plugins/ok/families/ok-planner/skills/_sprint/shared.md::TEST-SUITE-RUN-CHECKS | block reads stacks from tests machine --json with no --sprint, and sets OK_PLANNER_TEST_STACKS for h |
| i74 | call | preflight-checks | plugins/ok/families/ok-planner/skills/converge/prompts/test-preflight.md::Check-1 | lower stacks first; lower the first stack's workers only where it alone does not fit |
| i75 | call | standard-three-units | plugins/ok/families/ok-planner/agents/ok-test.md | left unchanged: its body is lean-section markers that true-up fills from docs/plumbline-cheatsheet.m |
| i76 | call | standard-three-units | plugins/ok/families/ok-planner/docs/testing.md::Tests, setup groups, and stacks | added a section defining the three units, placement, and phase seconds after The principle |
| i77 | call | standard-three-units | plugins/ok/families/ok-planner/docs/testing.md::The run's locks | stated the second-whole-suite-round refusal in The run's locks |
| i78 | call | standard-three-units | plugins/ok/families/ok-planner/docs/testing.md::When speed is read | wrote the speed points from the speed-read-at-three-points sidecar, which another stage lands |
| i79 | call | prompts-three-units | plugins/ok/families/ok-planner/scripts/tests::scenario_brief | every scenario brief names lock level and scope, and a group-of-one sentence |
| i80 | call | prompts-three-units | plugins/ok/families/ok-planner/scripts/tests::scoped_locks | a lock name the lock list lacks reads as scoped stack in a brief |
| i81 | call | prompts-three-units | plugins/ok/families/ok-planner/scripts/tests::own_run_text | verify line names the own run's stack and the round's workers for it; a line with no run names the b |
| i82 | call | prompts-three-units | plugins/ok/families/ok-planner/skills/plan-sprint/tests.md::TEST-SETUP-GROUP-RULE | one setup group rule block in tests.md, used by the story, runtime, planner review, and plan-wide re |
| i83 | call | prompts-three-units | plugins/ok/families/ok-planner/skills/converge/prompts/test-support.md::Write | a test support task changes the suite command through tests declare --run, a file it holds, or a tes |
| i84 | noticed | prompts-three-units | plugins/ok/families/ok-planner/CLAUDE.md::Layout | left as it stands; outside this stage's files |
| i85 | call | prompts-three-units | plugins/ok/families/ok-planner/skills/converge/prompts/test-verify.md::A test | a group lock only one test needs: send the test back and record a test-support item on the group's f |
| cert:i9 | rejected | session | plugins/ok/families/ok-planner/scripts/tests | gone: true-up now refuses while a sprint is mid-run, so no conversion lands between prompt registrat |
| cert:i10 | rejected | session | checks/owned-paths:check_planner | gone: checks/owned-paths now matches true-up's record_archived and convert_moving and passes |
| cert:i14 | unlisted | pass | plugins/ok/families/ok-planner/admin/true-up::diagnose (bash wrapper) | exit-3 closing line now says the input questions await an answer; users read the exit code, not the  |
| cert:i15 | unlisted | pass | plugins/ok/families/ok-planner/scripts/tests::stray_paths | each live test claims its setup group's file and test support, so a group file is no stray while a t |
| cert:i16 | unlisted | pass | plugins/ok/families/ok-planner/scripts/tests::changed_lock_list | tests locks add confirmation line now ends ', scoped <scope>' |
| cert:i17 | unlisted | pass | plugins/ok/families/ok-planner/scripts/tests::scenario_brief | scenario briefs name each lock's level and scope and give a group-of-one sentence |
| cert:i20 | unlisted | pass | plugins/ok/families/ok-planner/scripts/tests::test_support_brief | The test support task's brief now names each setup group whose setup or test support the file is, it |
| cert:i22 | unlisted | pass | plugins/ok/families/ok-planner/scripts/tests::speed_rows | tests slowest and --stage speed number a row by its place in the whole ranking, so a group row speed |
| cert:i25 | unlisted | pass | plugins/ok/families/ok-planner/admin/true-up::rewrite_defects | The reword resolve refusal no longer lists 'line N still names a retired estate path' beside 'line N |
| cert:i26 | unlisted | pass | plugins/ok/families/ok-planner/admin/true-up::(bash wrapper diagnose, exit 3 line) | Diagnose's exit-3 closing line now reads 'the input questions above await an answer' in place of 'th |
| cert:i29 | not-owed | drive | plugins/ok/families/ok-planner/skills/plan-sprint/SKILL.md | two readings; asked the owner |
| cert:i31 | not-owed | drive | plugins/ok/families/ok-planner/skills/plan-sprint/SKILL.md | two readings; asked the owner |
| cert:i42 | duplicate | merge | plugins/ok/families/ok-planner/scripts/review:tally_report | duplicate of i36 |
| cert:i52 | duplicate | merge | plugins/ok/families/ok-planner/scripts/tests:scoped_locks | duplicate of i51 |
| cert:i53 | duplicate | merge | plugins/ok/families/ok-planner/scripts/tests:scoped_locks | duplicate of i51 |


# Sprint certification

- **mode**: `sprint` — `.ok-planner/sprints/2026-11-21-tenth-intake-drain.md`, base commit `14ff8e409c3a6dfcbf42ed645578fd2fb6f34dbf`.
- **hunt**: the drive took every story, 30, because `testing.enabled` is `off`. The project declares no stack (`review drive-stack` printed `none`), so no stack start or stop ran. 30 drivers closed `done`; 25 stories were achieved on every surface and variant they drove. Five stories had a failed variant: `bootstrap-design-corpus` (skill:discover-design, empty repo), `find-and-fix-defects` (skill:converge), `plan-a-sprint` (skill:plan-sprint: goals, open-questions, unreconciled-work), `suite-fits-the-machine-it-runs-on` (skill:converge flaky fixer), and `suite-gets-faster-over-time` (skill:converge speed read); `concurrent-stacks-without-port-collisions` recorded one failure on its materialized scripts. Failures: 8 — 2 `defect`, 2 `not-owed`, 4 `backlog`. All 30 resource-stop tasks passed. No failure called for a one-at-a-time redrive. Listed defect issues: 8 taken up; 6 merged and fixed; 2 (`preflight-refile-keeps-earlier-form-prompt`, `true-up-archive-moves-fail-owned-paths-check`) found gone, their merge rejecting the report because the code no longer shows the defect. No merge closed unfinished.
- **sprint**: the review root (t1) and its eight passes (t9–t16) closed `done`. Work items 1–11 and improvements I1, I2, I100, I101 each have an entry point the completion passes walked end to end: WI1 true-up's guarded modes → `mid_run_sprints`, exit 4, `/ok` step 4.1; WI2 diagnose → `stack_facts_questions`/`facts_plan` hints, `resolve hint:<file>` → `resolve_hint` → `write_standing`; WI3 `tests plan`/`stamp`/`scenarios` → `assembled_plan`, `planned_setup_groups`, `stamped_setup_groups`; WI4 `tests budget`/`convert-state`/`bound`, `stage_preflight`; WI5 `tests run` → `place_groups` → `run_suite`/`take_line`; WI6 `tests locks add|scope`, `run_locks`, `tests failures` → `lock_failures`/`round_holders`; WI7 `tests slowest`, `--stage speed` → `stage_speed`; WI8 `tests window` → `window_lines`/`window_text`, fix.md, verify.md; WI9 `tests machine` → `machine_counts`, `tests run` → `machine_stacks`; WI10 + I100 test-preflight.md and ok-setup 3.6 → `{{TEST-SUITE-RUN-CHECKS}}`; WI11 the testing standard, cheatsheets, shared.md blocks, planner and test prompts, `test_verify_brief`. The review's reports merged into 10 defects: 2 completion (C1), 1 regression (R1), and 7 under the accept list; all are verified below. The drive took every story, as above. Checks: all 7 project checks passed on the first run and on the closing run. Reports sent to the intake as outside the sprint's scope: the 4 `backlog` drive failures.
- **deltas**: 34 compared, 34 landed at build, 0 landed by this run, 0 stuck. None unsettled; no C3 defect unmatched.
- **suite**: skipped under `off`.
- **fixed**: 18 defects. 15 `verified` (A8: 7, A3: 3, A9: 2, C1: 2, R1: 1), 3 `duplicate` (A8: 2, A3: 1), 0 `declined`, 0 `promised`, 0 `stuck`. Fix rounds: 2. Send-backs: `i37` once (docspec generator with no checker; fixed again in round 2 and verified). Waits: `i35` once (its fix needed `skills/converge/prompts/owner-list.md`; fixed in round 2 and verified). Final confirm: drive defects `i36` (folding `i42`) and `i43` confirmed by confirm drivers t102 and t103; none left unconfirmed.
- **ledger**: `.ok-planner/review/runs/converge-2026-11-21T064520.jsonl`, with its folder beside it.
- **intake**: the owner list (t113) wrote 9 issues and closed 8. Written: `discover-design-base-file-unchecked-commit`, `plan-sprint-reconcile-reads-live-sprint-as-out-of-band`, `tests-stamp-drops-reach-and-entry`, `port-probe-counts-time-wait-as-holder`, `review-facts-omit-stamp-send-backs` (defect); `two-live-sprints-amend-one-artifact`, `batch-intake-drain-skips-relevance-pass`, `malformed-archive-ledger-blocks-every-true-up-mode`, `carried-speed-send-back-lifetime` (product-intent). Closed `fixed`: `backlog-drive-defects-skip-confirm-driver`, `tally-reports-backlog-as-hunting-area`, `docspec-generator-unrun-without-checker`, `sign-off-passes-listed-class-without-declaring-line`, `legacy-sort-tasks-race-story-planners`, `speed-send-back-not-carried-to-next-sprint`. Closed `answered`: `preflight-refile-keeps-earlier-form-prompt`, `true-up-archive-moves-fail-owned-paths-check`. No stuck defect, no `environment` failure, no report set to `judgment` or `upstream`. `/triage-issues` (ledger `.ok-planner/tasks/triage-issues-2026-11-21T080320.jsonl`) routed all 9 written issues: the 5 defect issues `defect`, each with a generated ruling, for the next `/converge`; the 4 product-intent issues `question`, each with a recommended ruling, for the next `/plan-sprint`; it closed or retired none, and gave each a clarity pass and a links pass.
- **cost**: 10,253,332 tokens across 113 tasks in the certification ledger.
