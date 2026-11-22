# Completion report: Refactor-ops, and the corpus for the setup group checks

Sprint: `.ok-planner/sprints/2026-11-22-refactor-ops.md`

## Stages

- t1 — wi7-as-built. work item 7; decision:rounds-checked-against-the-locks; decision:round-failure-cleared-by-a-later-round; decision:suite-contracts-checked-before-a-round; decision:live-sprints-brought-current-on-true-up; story:plan-a-sprint — done
- t2 — wi2-true-up. work item 2; decision:true-up-judges-guidance-changes — done
- t3 — wi4-refactor-reason. work item 4; decision:refactor-reason-plans-stories-whole; decision:setup-groups-share-one-setup — done
- t4 — wi1-verb. work item 1; concept:ops-machinery; story:bring-ops-machinery-current; decision:refactor-ops-runs-as-a-generated-sprint; decision:refactor-ops-audits-the-whole-machinery; decision:testability-changes-bounded; decision:refactor-ops-follows-the-testing-state; decision:testing-runs-inside-the-sprint — done
- t5 — wi5-speed-planner. work item 5; decision:speed-verdicts-planned-as-one-pass; decision:failed-speed-rewrite-returns-to-its-last-passing-version — done
- t6 — wi5-breach-read. work item 5; decision:speed-read-at-three-points — done
- t7 — wi3-certification. work item 3; decision:refactor-ops-routes-fixes-by-reach; decision:refactor-ops-runs-as-a-generated-sprint — done
- t8 — wi6-batch-drain. work item 6; decision:relevance-scoped-queue-gate — done

## Calls

| id | kind | stage or role | site | choice |
|---|---|---|---|---|
| i1 | call | wi7-as-built | plugins/ok/skills/ok/SKILL.md::step 4.1 | B14 preserve: ledger refusal reports its own outcome, matched by the core's fixed lead |
| i2 | call | wi7-as-built | .ok-planner/review/project.md::true-up bullet | names owe among the ledger-refusal modes before work item 2 lands the mode |
| i3 | call | wi7-as-built | plugins/ok/families/ok-planner/skills/converge/prompts/merge.md::defect body | T4 defect body also names a groups-- breach's group and its two tests |
| i4 | call | wi7-as-built | plugins/ok/skills/ok/SKILL.md::step 4.1 exit codes; ADMINISTRATION.md lines 12 and 105 | exit 4 descriptions add 'or the closed-record ledger is unreadable' |
| i5 | call | wi2-true-up | plugins/ok/families/ok-planner/admin/true-up::apply_plan | B4 preserve: bootstrap writes the record once where tests stand |
| i6 | call | wi2-true-up | plugins/ok/skills/ok/SKILL.md::step 7 | B5 migrate: /ok report adds guidance calls, owed lines, and the refactor-ops recommendation |
| i7 | call | wi2-true-up | plugins/ok/skills/ok/SKILL.md::step 7 | step 7 reads .ok-planner/bin/review owed, the verb work item 1 (t4) lands |
| i8 | call | wi2-true-up | plugins/ok/families/ok-planner/scripts/review::write_owed | an area owed again keeps its first version and at stamp and gains the new reason |
| i9 | call | wi2-true-up | plugins/ok/families/ok-planner/admin/true-up::owed_recommendation | since v<version> names the area owed longest; a malformed record prints recommend: <refusal> |
| i10 | call | wi2-true-up | plugins/ok/families/ok-planner/admin/true-up::apply_plan | node missing on bootstrap: no record, one recommend: line naming /refactor-ops full |
| i11 | call | wi2-true-up | plugins/ok/families/ok-planner/admin/true-up::guidance_lines | skip a guidance path the project owns (COLLIDED) as well as one absent on disk |
| i12 | noticed | wi2-true-up | docs/integration-contract.md::true-up modes list | mode list lacks owe and the widened show |
| i13 | call | wi4-refactor-reason | plugins/ok/families/ok-planner/scripts/tests::main | --refactor, --refactor-parts, and --support are refused without --refactor-ops |
| i14 | call | wi4-refactor-reason | plugins/ok/families/ok-planner/scripts/tests::cmd_groups | refactor_ops, refactor, refactor_parts, and support are written only under --refactor-ops |
| i15 | call | wi4-refactor-reason | plugins/ok/families/ok-planner/scripts/tests::support_entries | --support <path>=<change> takes the change as free text |
| i16 | call | wi4-refactor-reason | plugins/ok/families/ok-planner/scripts/tests::refactor_refusals | also refuses a gap the scenario list does not record, and every new runtime scenario under --refacto |
| i17 | call | wi4-refactor-reason | plugins/ok/families/ok-planner/scripts/tests::plan_failures | the legacy port exception outside taken folders holds only for a retire of a refactor story or refac |
| i18 | call | wi4-refactor-reason | plugins/ok/families/ok-planner/scripts/tests::stamped_list | the stamp counts a retire a legacy port covers as made once the latest legacy task of its file recor |
| i19 | call | wi4-refactor-reason | plugins/ok/families/ok-planner/skills/plan-sprint/tests-story.md::refactor port item | a story planner's port item carries story=<slug>; the revision rule and the planner review carry leg |
| i20 | call | wi4-refactor-reason | plugins/ok/families/ok-planner/scripts/tests::assembled_plan | the plan's support key is written only under a refactor scope; print_counts and --show print it only |
| i21 | call | wi4-refactor-reason | .ok-planner/design/decisions/setup-groups-share-one-setup.md | the amended body names see also: speed-verdicts-planned-as-one-pass, which work item 5's stage lands |
| i22 | call | wi1-verb | plugins/ok/families/ok-planner/admin/true-up::SKILLS | B1 preserve (call): true-up also vendors .claude/skills/refactor-ops/ |
| i23 | call | wi1-verb | checks/materialized-standalone::CITATION | corpus tags land in code, not in the skill's markdown |
| i24 | call | wi1-verb | plugins/ok/families/ok-planner/skills/refactor-ops/SKILL.md::step 6 | Owed line form: Owed: <area> <at>, <area> <at> (or Owed: none) |
| i25 | call | wi1-verb | plugins/ok/families/ok-planner/scripts/review::CONFIG_FREE_VERBS | review owed reads no review config, as close and closed do |
| i26 | call | wi1-verb | plugins/ok/families/ok-planner/skills/refactor-ops/prompts.md::{{REFACTOR-OPS-BOUNDS}} | a third block holds the boundary, testability class, and tiers both prompts transclude |
| i27 | call | wi1-verb | plugins/ok/families/ok-planner/skills/refactor-ops/SKILL.md::frontmatter | the full argument is declared as argument-hint: "[full]" |
| i28 | call | wi1-verb | plugins/ok/families/ok-planner/skills/refactor-ops/SKILL.md::step 5 | review, then at most two send-backs each followed by a fresh review; findings of the last review sta |
| i29 | call | wi1-verb | plugins/ok/families/ok-planner/skills/refactor-ops/SKILL.md::step 6 | a tests groups refusal goes back to the planner once; a second refusal stops for resume |
| i30 | call | wi1-verb | plugins/ok/families/ok-planner/skills/refactor-ops/SKILL.md::step 4 | a run resumes where a <name>-refactor.jsonl stands beside a sprint review approved refuses |
| i31 | call | wi1-verb | docs/integration-contract.md::The administration files | the contract's mode lists gain owe and the widened show |
| i32 | call | wi1-verb | plugins/ok/families/ok-planner/scripts/ok-planner-CLAUDE.md::Project records | the CLAUDE template's records list names refactor-ops-owed.json too |
| i33 | fork | wi1-verb | plugins/ok/families/ok-planner/skills/refactor-ops/SKILL.md::step 10 | built: planner calls stand in the run's calls pool and the notes' Calls, and the verb's report lists |
| i34 | noticed | wi1-verb | plugins/ok/CLAUDE.md::Plugin purpose | the front door's mode list omits owe |
| i35 | call | wi5-speed-planner | plugins/ok/families/ok-planner/scripts/tests::speed_passes | B7 rewrite: speed-plan, merge, plan-review, one revision, then Pass C, all inside --stage write |
| i36 | call | wi5-speed-planner | plugins/ok/families/ok-planner/scripts/tests::planned_verdict | a speed verdict carrying a note field is one the speed planner takes; one without is an earlier rele |
| i37 | call | wi5-speed-planner | plugins/ok/families/ok-planner/scripts/tests::support_written | B8 rewrite: a noted group verdict settles on a same-run test task keyed speed:group:<id>[:<n>] or ci |
| i38 | call | wi5-speed-planner | plugins/ok/families/ok-planner/scripts/tests::merged_speed_plan | speed_changes items: action rewrite/keep/group/nothing, verdicts list, scenario/setup_group/plan tex |
| i39 | call | wi5-speed-planner | plugins/ok/families/ok-planner/scripts/tests::merged_speed_plan | each merge restores the pass's pre-merge entries from the plan's speed_bases before applying, so the |
| i40 | call | wi5-speed-planner | plugins/ok/families/ok-planner/scripts/tests::merged_speed_plan | a failing merge refuses --stage write as a genuine blocker, naming each item; the stage does not ref |
| i41 | call | wi5-speed-planner | plugins/ok/families/ok-planner/scripts/tests::merged_speed_plan | merged groups' tests list both plan scenarios and recorded scenarios outside the plan; a recorded gr |
| i42 | call | wi5-speed-planner | plugins/ok/families/ok-planner/scripts/tests::speed_passes | a pass whose every change is nothing files no plan-review and no write task |
| i43 | call | wi5-speed-planner | plugins/ok/families/ok-planner/scripts/tests::cmd_tasks | --stage write prints an unfinished list beside filed in its JSON |
| i44 | call | wi5-speed-planner | plugins/ok/families/ok-planner/scripts/tests::planned_speed_writes | a group task cites every member test and the verdicts; its files are the setup file and each rewritt |
| i45 | call | wi5-speed-planner | plugins/ok/families/ok-planner/scripts/tests::stage_write | stage_test_support and the story-chunk path skip every scenario a merged speed change names |
| i46 | call | wi5-speed-planner | plugins/ok/families/ok-planner/scripts/tests::speed_refusal | --from state also refuses while a noted test send-back has neither an accepted rewrite nor a speed-p |
| i47 | call | wi5-speed-planner | plugins/ok/families/ok-planner/scripts/tests::LEAN_ROLES | LEAN_ROLES stays a tuple: speed-plan and plan-review fall to ok-opus through file_task's existing ru |
| i48 | call | wi5-speed-planner | plugins/ok/families/ok-planner/scripts/tests::refiled_tests | B6 rewrite: refiled briefs say 'The verifier sent the test back'; sender_of and SPEED_SENDER removed |
| i49 | call | wi5-speed-planner | plugins/ok/families/ok-planner/scripts/tests::scenario_shape_failures | plan_failures' per-scenario shape checks moved into one helper the merge reuses; reach and entry may |
| i50 | call | wi5-speed-planner | plugins/ok/families/ok-planner/skills/plan-sprint/sprint-document.md::{{SPRINT-DOCUMENT-TEMPLATE}} | B9 migrate: the seven retired released lines appended to admin/retired-boilerplate.json |
| i51 | call | wi5-speed-planner | plugins/ok/families/ok-planner/skills/converge/SKILL.md::steps 3a.2, 4, 5, 5a, 2a | B10 migrate: same invocations and return block; registrations, pools, the planner path, and unfinish |
| i52 | call | wi5-speed-planner | plugins/ok/families/ok-planner/scripts/tests::stamped_send_backs | B11 preserve: stored speed items keep state, digest, reason, support, seconds; earlier by=speed item |
| i53 | call | wi5-speed-planner | plugins/ok/families/ok-planner/skills/_sprint/shared.md::{{TEST-SETUP-GROUP-RULE}} | the group lock sentence names the task that writes the group's file, a test support task or a speed  |
| i54 | call | wi5-speed-planner | plugins/ok/families/ok-planner/scripts/tests::test_verify_brief | a verify brief for a speed:group: task opens with a line naming the group's file and every member te |
| i55 | noticed | wi5-speed-planner | plugins/ok/families/ok-planner/CLAUDE.md::Layout | layout lines still place the setup group rule and the plan-wide review in tests.md and list no speed |
| i56 | noticed | wi5-speed-planner | .ok-planner/design/decisions/test-support-written-before-tests.md::Choice | the decision still says a speed reviewer sends a test back to a rewrite |
| i57 | call | wi5-breach-read | plugins/ok/families/ok-planner/scripts/tests::stage_speed | every-left-out line goes to stderr; stdout stays the stage's JSON |
| i58 | call | wi5-breach-read | plugins/ok/families/ok-planner/scripts/tests::cmd_tasks | --stage speed JSON gains left_out beside filed, [] under --from state |
| i59 | call | wi5-breach-read | plugins/ok/families/ok-planner/scripts/tests::speed_candidates | left_out lists the breached tests among the rows the read reached before testing.slowest filled; a g |
| i60 | call | wi5-breach-read | plugins/ok/families/ok-planner/scripts/tests::cmd_slowest | --from state --json keeps the bare list; only --round prints {picked, left_out} |
| i61 | call | wi3-certification | plugins/ok/families/ok-planner/scripts/review::clear_owed | clear_owed takes an optional stamps map; true-up's owe --drop keeps calling clear_owed(root, [area]) |
| i62 | call | wi3-certification | plugins/ok/families/ok-planner/scripts/review::cmd_certified | certified refuses with exit 1 a refactor-ops sprint whose ## Tests holds no Owed: line, several, or  |
| i63 | call | wi3-certification | plugins/ok/families/ok-planner/skills/converge/prompts/sprint-pass.md::bounds | a file the bounds pass finds neither machinery nor testability gets a C5 report and no bounds item;  |
| i64 | fork | wi3-certification | plugins/ok/families/ok-planner/skills/converge/prompts/merge.md::suite-reports-refactor-ops-routing | a leftovers-- report in a refactor-ops run merges open with route=machinery; its fixer finds the tes |
| i65 | call | wi3-certification | plugins/ok/families/ok-planner/skills/converge/prompts/merge.md::suite-reports-refactor-ops-routing | no @decision tag in merge.md: checks/materialized-standalone refuses a citation in vendored skill te |
| i66 | call | wi3-certification | plugins/ok/families/ok-planner/skills/converge/SKILL.md::loop-2-step-6a | a route=machinery defect confirmed still failing stays at rewrite with kickbacks raised and its test |
| i67 | call | wi6-batch-drain | plugins/ok/families/ok-planner/skills/plan-sprint/SKILL.md::6. Resolve | B12 migrate: batch drain adds the relevance pass and walk at Resolve and Approval |
| i68 | call | wi6-batch-drain | plugins/ok/families/ok-planner/skills/plan-sprint/SKILL.md::6. Resolve | no @decision tag at the Resolve bullet: checks/materialized-standalone refuses it |
| i69 | call | wi6-batch-drain | plugins/ok/families/ok-planner/skills/plan-sprint/SKILL.md::13. Approval | owner's change at approval also routes through the relevance pass on a batch drain |
| i70 | noticed | wi6-batch-drain | plugins/ok/families/ok-planner/CLAUDE.md:78 | left: outside files |
| cert:i1 | rejected | session | docs/integration-contract.md | the contract already lists owe and the widened show; its diagnose summary states nothing false |
| cert:i2 | rejected | session | plugins/ok/CLAUDE.md | plugins/ok/CLAUDE.md is prose the sprint did not change |
| cert:i4 | rejected | session | .ok-planner/design/decisions/test-support-written-before-tests.md | the decision's sentence still holds: a speed send-back's rewrite still runs after its test support |
| cert:i22 | unlisted | pass | plugins/ok/families/ok-planner/scripts/tests::cmd_tasks | --stage speed JSON gains left_out beside filed ([] under --from state); every reader reads filed or  |
| cert:i25 | unlisted | pass | plugins/ok/families/ok-planner/scripts/tests::plan_failures | tests plan lists a scenario's gap, locks, and testing.named refusals before its frozen-new, unguarde |
| cert:i32 | unlisted | pass | plugins/ok/families/ok-planner/scripts/review::OWNER_PATHS | review owner/changed now class .ok-planner/refactor-ops-owed.json as record, not project; no file st |
| cert:i52 | duplicate | merge | plugins/ok/families/ok-planner/skills/refactor-ops/SKILL.md | duplicate of i50 |
| cert:i54 | duplicate | merge | plugins/ok/families/ok-planner/CLAUDE.md:Family purpose (the intake gate paragraph) | duplicate of i46 |
| cert:i55 | duplicate | merge | plugins/ok/families/ok-planner/skills/refactor-ops/SKILL.md:4. The run (Resume a run that stands) | duplicate of i47 |
| cert:i56 | duplicate | merge | plugins/ok/families/ok-planner/scripts/review::clear_owed | duplicate of i49 |
| cert:i57 | duplicate | merge | plugins/ok/families/ok-planner/skills/refactor-ops/SKILL.md:7. The judgment issues | duplicate of i51 |


# Sprint certification

Ledger: `.ok-planner/review/runs/converge-2026-11-22T062114.jsonl`, with the run's folder `.ok-planner/review/runs/converge-2026-11-22T062114/` beside it.

- **mode**: sprint, `.ok-planner/sprints/2026-11-22-refactor-ops.md`, base `94a85ac7d20b5754ae808058fb0e729bb0df29f5`. The build run file stands; the testing state is `off`.
- **hunt**: the drive took every story (31), since the testing state is `off`. The project declares no stack (`review drive-stack` printed `none`), so no start, stop, instance, or resource task ran. 25 stories were achieved on every surface and variant. 6 stories recorded 9 failures: `bring-ops-machinery-current` 3 failed (skill:refactor-ops), `plan-a-sprint` 1 failed (skill:plan-sprint), `project-spans-folders` 1 failed (hooks), `rule-on-the-whole-intake` 1 blocked (dashboard page), `veto-calls-made-in-my-absence` 2 failed (skill:refactor-ops, skill:plan-sprint), `suite-gets-faster-over-time` 1 failed (skill:converge). Failures sorted: defect 4, backlog 4, environment 1, not-owed 0, redrive 0, judgment 0, upstream 0, rejected 0. No driver closed `partial`; no story was driven one at a time. The sprint's listed defect issues: 5 taken up, 5 merged, 0 found gone, 0 naming only left-alone files, 0 no longer open. No merge closed unfinished.
- **sprint**:
  - Work item 1, the `/refactor-ops` verb (entry `/refactor-ops [full]`, `skills/refactor-ops/SKILL.md`): works end to end after its fixes.
  - Work item 2, true-up judges guidance changes (entry `admin/true-up` diagnose, show, owe, bare apply, and the `/ok` report): works end to end.
  - Work item 3, certification of a refactor-ops run (entry `/converge sprint` to `review scope`; `review certified` to `cmd_certified`): works end to end.
  - Work item 4, the refactor reason (entry `tests groups --refactor-ops` to `cmd_groups`, `tests plan`, `tests tasks --stage write`, `tests stamp`): works end to end.
  - Work item 5, speed verdicts planned as one pass (entry `test-speed.md` Record to `tests tasks --stage write` to `speed_passes`; `tests slowest` and `--stage speed --round`): works end to end after its fixes.
  - Work item 6, the batch drain's relevance pass (entry `/plan-sprint` batch drain, SKILL.md sections 2, 6, and 13, to core.md's relevance pass prompt): works end to end.
  - Work item 7, the corpus records the code as built (entry `/converge sprint` steps 3a.2, 5, and 6a; true-up's mid-run ledger refusal; `/ok` step 4.1): works end to end.
  - Taken improvements: none. Behavior changes judged: 42 changed definitions with users, read by five regression passes; 3 unlisted changes judged to meet every user's goal, which stand as calls; the regression passes' findings that became defects are among the 23 below.
  - The drive set was every story; the stories driven and their outcomes are under **hunt**.
  - Checks: 7 (`plumbline`, `token-resolution`, `materialized-standalone`, `vendored-layer`, `owned-paths`, `sprint-boilerplate`, `oscillation`), all passing at the start and at the close. The oscillation check noted, without failing, that the section 'Issue > What it is' of `.ok-planner/design/concepts/issue.md` was edited in consecutive closes.
  - Reports sent to the intake as outside the sprint's scope: the 4 drive failures set to `backlog`, and the 1 `environment` failure.
- **deltas**: 20 compared, 20 landed at build, 0 landed by this run, 0 stuck. None unsettled; no C3 defect unmatched.
- **suite**: skipped under `off`.
- **fixed**: 23 defects. 18 `verified`: A3 4, A8 6, A9 1, A2 1, C1 2, C4 3, R3 1. 5 `duplicate`, each verified: A8 2, C4 1, A3 1, C1 1. 0 declined, 0 promised, 0 stuck; none left `promise`, `at-fault`, or `rewrite`. Fix rounds run: 3. Send-backs: `i39` (`scripts/ports:held`) 1, `i49` (`scripts/review::write_owed`) 1, `i47` (`skills/refactor-ops/SKILL.md`, resume) 1. Waits: none. Verified and still unconfirmed at the end: `i47`, story `bring-ops-machinery-current`; its confirm driver sent it back once, its round-3 fix was verified, and the run's one final confirm had already run. Confirmed: `i48`, `i50` (with folded duplicate `i52`, surface skill:refactor-ops, story `veto-calls-made-in-my-absence`), `i51`.
- **ledger**: `.ok-planner/review/runs/converge-2026-11-22T062114.jsonl`.
- **intake**: The owner list closed the 5 listed defect issues as `fixed`: `discover-design-base-file-unchecked-commit`, `plan-sprint-reconcile-reads-live-sprint-as-out-of-band`, `tests-stamp-drops-reach-and-entry`, `port-probe-counts-time-wait-as-holder`, `review-facts-omit-stamp-send-backs`. It wrote 10 issues: 5 defect (`refactor-ops-resume-can-run-two-planners`, `plan-sprint-approval-check-skips-corpus-edits`, `edit-hook-silent-on-broken-folders`, `converge-speed-revert-send-back-lacks-task`, `sprint-resume-skips-calls-veto`), 4 product-intent (`true-up-owed-area-since-version`, `refactor-ops-leftover-report-routing`, `port-probe-misses-specific-address-listener`, `speed-rewrite-of-adopted-legacy-test-fields`), and 1 tooling (`dashboard-drive-lacks-browser-tool`). No stuck defect. The `environment` failure: `rule-on-the-whole-intake` on the dashboard page, blocked for want of the browser tool, filed as `dashboard-drive-lacks-browser-tool`. No report or failure went to `judgment` or `upstream`; none was rejected as a record.
  - `/triage-issues` (ledger `.ok-planner/tasks/triage-issues-2026-11-22T073406.jsonl`) took 10 issues. It closed 3 as `answered`: `true-up-owed-area-since-version` (`admin/true-up:owed_recommendation` now names every owed area), `refactor-ops-resume-can-run-two-planners` (SKILL.md step 5 now drains every reopened task before it files any), and `port-probe-misses-specific-address-listener` (`ports:bind_addresses` now adds every interface address). It routed 4 `defect` for the next `/converge`: `plan-sprint-approval-check-skips-corpus-edits`, `edit-hook-silent-on-broken-folders`, `sprint-resume-skips-calls-veto`, `converge-speed-revert-send-back-lacks-task`. It routed 3 `question` for the next `/plan-sprint`: `refactor-ops-leftover-report-routing` (recommended: keep the build, a grown leftover count goes to a machinery fixer), `speed-rewrite-of-adopted-legacy-test-fields` (recommended: keep the build, the planner fills each missing record field), and `dashboard-drive-lacks-browser-tool` (tooling). Messages: none unseen. Clarity: 7 rewritten. Links: 7 checked.
- **cost**: certification usage 10,772,089 tokens over 89 tasks; triage ran on its own ledger.
