# Chat History - ace-run (sase-1yx.8.1.8.1.land--mon)

- **TIMESTAMP:** 2026-12-18 08:27:01 EST
- **MODEL:** agy/gemini-4-neon-xhigh
- **AGENT:** sase-1yx.8.1.8.1.land--mon

## Prompt

sase monitor start --command '/home/bryan/.gemini/antigravity-cli/brain/cb707900-19d6-4a02-bbe8-1a1ec9a34f83/scratch/verify_epic.sh' --reason 'Build debug bob, install source sase-bob venv, and run full exit-proof verification across sase-bob, bob-plugins, and sase for epic sase-1yx.8.1.8.1'

## Response

sase tool run 0a49f0cbc97ccd6e199f1024642a256c
=== [1/7] REPO HEADS ===
sase_15                    f3c0e1ad89
sase-bob                   b07d145
sase-core                  8203e7cd
bob-cli                    e4fcad51
sase-research-artifacts    b9aecfc
chezmoi                    33012325
bob-plugins                7e6e494b
=== [2/7] BUILD DEBUG BOB ===
cargo_build_rc=0
BOB_BIN=/home/bryan/.cache/sase/tmp/cargo-targets/gh_sase-org__sase-ws0-261217_215945/debug/bob
bob 0.10.0+unstamped
=== [3/7] INSTALL SOURCE SASE-BOB VENV + RESEARCH PLUGIN ===
install_venv_rc=0
=== [3b/7] PROBE LOADED PATHS, BINDING, ENTRY POINTS ===
{
  "bob_sase": "/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_15/sase/repos/linked/sase-bob/src/bob_sase/__init__.py",
  "capabilities_sample": [
    "approved_launch_dry_run",
    "approved_launch_evaluate_admission",
    "approved_launch_grant",
    "approved_launch_mark_launched",
    "approved_launch_mark_submitted",
    "approved_launch_pause",
    "approved_launch_release",
    "approved_launch_report_source",
    "approved_launch_reserve",
    "approved_launch_resume",
    "approved_launch_retire",
    "approved_launch_revoke",
    "approved_launch_status",
    "approved_launch_wire_schema_version",
    "bead_needs_task_type_migration",
    "bead_record_return",
    "bead_task_type_migration_sql",
    "host_completion_verdict",
    "parse_task_type_snapshot",
    "render_task_type_body",
    "serialize_task_type_snapshot",
    "task_type_spec_digest",
    "task_type_spec_wire_schema_version",
    "validate_task_type_field_values",
    "validate_task_type_spec"
  ],
  "entry_points": {
    "sase_artifact_refs": [
      "builtin=sase.artifact_providers._builtin:BuiltinArtifactProviders",
      "research=sase_research_artifacts.provider:RESEARCH_REF_PROVIDER"
    ],
    "sase_commands": [
      "bob=bob_sase.cli"
    ],
    "sase_config": [
      "bob_sase=bob_sase",
      "sase_research_artifacts=sase_research_artifacts"
    ],
    "sase_file_hooks": [
      "research-highlights=sase_research_artifacts.provider:RESEARCH_HIGHLIGHTS_HOOK"
    ],
    "sase_macros": [
      "bob_sase=bob_sase",
      "sase_research_artifacts=sase_research_artifacts"
    ]
  },
  "sase": "/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_15/src/sase/__init__.py",
  "sase_core_rs": "/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_15/sase/repos/linked/sase-core/crates/sase_core_py/python/sase_core_rs/__init__.py",
  "sase_core_rs_version": "0.46.9",
  "sase_research_artifacts": "/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_15/sase/repos/linked/sase-bob/.venv/lib/python3.14/site-packages/sase_research_artifacts/__init__.py",
  "sase_research_artifacts_version": "0.3.1"
}
╭──────────────────────────────── SASE Runtime ────────────────────────────────╮
│ Executable  .venv/bin/sase                                                   │
│ Python      /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_15/s │
│             ase/repos/linked/sase-bob/.venv/bin/python 3.14.7                │
╰──────────────────────────────────────────────────────────────────────────────╯
                                    Packages                                    
┏━━━━━━━━━━━━━━━━━━━━━━━━━┳━━━━━━━━┳━━━━━━━━━━━━━━━━━━━━━━━━━━━┳━━━━━━━━━━━━━━━┓
┃                         ┃        ┃                           ┃ Code          ┃
┃ Package                 ┃ Role   ┃ Version                   ┃ directory     ┃
┡━━━━━━━━━━━━━━━━━━━━━━━━━╇━━━━━━━━╇━━━━━━━━━━━━━━━━━━━━━━━━━━━╇━━━━━━━━━━━━━━━┩
│ sase                    │ host   │ 0.19.0+667.gf3c0e1ad8     │ /home/bryan/. │
│                         │        │                           │ local/state/s │
│                         │        │                           │ ase/workspace │
│                         │        │                           │ s/sase-org/sa │
│                         │        │                           │ se/sase_15/sr │
│                         │        │                           │ c/sase        │
│ sase-core-rs            │ core   │ 0.46.9                    │ /home/bryan/. │
│                         │        │                           │ local/state/s │
│                         │        │                           │ ase/workspace │
│                         │        │                           │ s/sase-org/sa │
│                         │        │                           │ se/sase_15/sa │
│                         │        │                           │ se/repos/link │
│                         │        │                           │ ed/sase-core  │
│ sase-bob                │ plugin │ 0.1.0+untagged.gb07d14517 │ /home/bryan/. │
│                         │        │                           │ local/state/s │
│                         │        │                           │ ase/workspace │
│                         │        │                           │ s/sase-org/sa │
│                         │        │                           │ se/sase_15/sa │
│                         │        │                           │ se/repos/link │
│                         │        │                           │ ed/sase-bob/s │
│                         │        │                           │ rc/bob_sase   │
│ sase-research-artifacts │ plugin │ 0.3.1                     │ /home/bryan/. │
│                         │        │                           │ local/state/s │
│                         │        │                           │ ase/workspace │
│                         │        │                           │ s/sase-org/sa │
│                         │        │                           │ se/sase_15/sa │
│                         │        │                           │ se/repos/link │
│                         │        │                           │ ed/sase-bob/. │
│                         │        │                           │ venv/lib/pyth │
│                         │        │                           │ on3.14/site-p │
│                         │        │                           │ ackages/sase_ │
│                         │        │                           │ research_arti │
│                         │        │                           │ facts         │
└─────────────────────────┴────────┴───────────────────────────┴───────────────┘
=== [4/7] BOB-PLUGINS PROOF 4 ===
plugins_npm_ci_rc=0
plugins_npm_test_rc=0
  duration_ms: 19.206588
  duration_ms: 9.854093
  duration_ms: 159.099865
  duration_ms: 175.851423
  duration_ms: 0.227334
  duration_ms: 0.148974
  duration_ms: 3.809002
  duration_ms: 0.454267
  duration_ms: 44.253928
  duration_ms: 1.050445
  duration_ms: 0.22534
  duration_ms: 34.280466
  duration_ms: 107.634969
  duration_ms: 14.848919
  duration_ms: 49.099918
  duration_ms: 28.023954
  duration_ms: 167.929029
  duration_ms: 43.107578
  duration_ms: 69.961565
  duration_ms: 92.173363
  duration_ms: 238.513064
  duration_ms: 292.27273
  duration_ms: 4.770046
  duration_ms: 3.567431
# tests 53
# pass 53
# fail 0
# cancelled 0
# todo 0
# duration_ms 33950.457575
plugins_agents_dash_direct_rc=0
TAP version 13
# Subtest: DASH1: exact five-section order, newest first with stem tie-break
ok 1 - DASH1: exact five-section order, newest first with stem tie-break
  ---
  duration_ms: 2.739811
  ...
# Subtest: DASH2: redo next: chain folds into one delegation with a generation count
ok 2 - DASH2: redo next: chain folds into one delegation with a generation count
  ---
  duration_ms: 0.406827
  ...
# Subtest: DASH3: closed tasks and resolved-terminal notes are omitted
ok 3 - DASH3: closed tasks and resolved-terminal notes are omitted
  ---
  duration_ms: 0.416756
  ...
# Subtest: DASH4: Epic k/n, stale Checking, Review thin, and gh_* suppression
ok 4 - DASH4: Epic k/n, stale Checking, Review thin, and gh_* suppression
  ---
  duration_ms: 1.187998
  ...
# Subtest: DASH5: real zero state carries no badge
ok 5 - DASH5: real zero state carries no badge
  ---
  duration_ms: 0.166187
  ...
# Subtest: DASH6: dash stays inert until agents_dash.enabled is true
ok 6 - DASH6: dash stays inert until agents_dash.enabled is true
  ---
  duration_ms: 0.830225
  ...
# Subtest: DASH7: keyboard map covers Enter, t, and o with focusable rows
ok 7 - DASH7: keyboard map covers Enter, t, and o with focusable rows
  ---
  duration_ms: 0.188119
  ...
1..7
# tests 7
# suites 0
# pass 7
# fail 0
# cancelled 0
# skipped 0
# todo 0
# duration_ms 381.707784
plugins_docs_check_rc=0
tools/docs/tests/test_publish_verify.py ...........                      [ 75%]
tools/docs/tests/test_publish_workflow.py .........................      [ 81%]
tools/docs/tests/test_search_smoke.py ........                           [ 83%]
tools/docs/tests/test_templates.py .....                                 [ 84%]
tools/docs/tests/test_tutorial.py ..................                     [ 88%]
tools/docs/tests/test_urls.py .........................                  [ 93%]
tools/docs/tests/test_weekly_issue.py ......                             [ 95%]
tools/docs/tests/test_weekly_workflow.py ....................            [ 99%]
tools/docs/tests/test_yaml_tools.py ..                                   [100%]

=========================== short test summary info ============================
SKIPPED [1] tools/docs/tests/test_assets.py:75: generation dependencies are absent (run with --group fonts)
======================= 449 passed, 1 skipped in 45.37s ========================
running: uv run --project tools/docs --group material pytest tools/docs/tests
docs-check: passed (documentation unit tests)

docs-check: follow-on gates
skipped: CLI reference golden is a cargo test, not a docs-check gate

docs-check: all implemented gates passed
=== [5/7] SASE-BOB GUARDED CHECK (BOB_E2E_BIN UNSET) ===
sase_bob_check_rc=1
src/bob_sase/__main__.py           3      3      0      0     0%   3-7
src/bob_sase/bob_client.py       253      2     68      3    98%   245, 608
src/bob_sase/bridge.py           172      2     52      2    98%   258, 265
src/bob_sase/cli.py              190      5     64      5    96%   262, 264, 426-427, 434, 454->457
src/bob_sase/commands.py         333     61     98     17    79%   136, 140, 144->exit, 276, 356, 373-374, 409-424, 432-433, 452, 474-479, 500, 548-551, 569->577, 623-625, 638-639, 672-673, 677, 711-712, 714, 740-744, 746, 758, 763-787, 829->831
src/bob_sase/config.py           196      2     60      1    99%   227-230
src/bob_sase/draft.py            262      1     92      3    99%   487, 586->588, 633->638
src/bob_sase/enforcement.py      231     25     94      6    90%   78, 141, 289->295, 315, 365, 383, 405-409, 413-417, 423-424, 431-432, 439-440, 451-452, 457-458
src/bob_sase/errors.py            38      1      6      1    95%   60
src/bob_sase/handoff.py          345    118    172     44    62%   37, 78-79, 81-82, 94-95, 100-101, 123-124, 126-127, 132-134, 141-142, 157-158, 169-179, 182-186, 194-198, 200-208, 210-213, 218-221, 234-236, 246-249, 256-259, 262-266, 272-283, 285-286, 291, 301-304, 311-312, 328-348, 351-354, 364-365, 374-375, 384-385, 390, 394-407, 410-429, 436, 439->434, 483-484, 490, 506, 530, 538, 540, 562-568, 579, 580->588, 589, 590->exit
src/bob_sase/harvest.py          943    252    382     63    70%   223-224, 238, 252, 301, 311, 314, 321, 323-324, 327-328, 335, 352, 353->359, 376, 378, 405-406, 411-413, 418-419, 425, 437-438, 440-441, 463-467, 472, 484-486, 490-493, 494->498, 496, 501, 539-542, 558->563, 574-575, 580, 583-585, 587-588, 628-630, 648, 649->651, 662-965, 979-1018, 1026-1028, 1051-1052, 1147-1148, 1191, 1196, 1201, 1206, 1212, 1222-1225, 1239-1240, 1243-1244, 1248->1256, 1262->1267, 1278-1281, 1289-1290, 1298-1300, 1302-1305, 1306->1314, 1314->1316, 1323-1324, 1336-1337, 1356, 1395, 1401, 1410-1419, 1428, 1441-1442, 1457, 1466, 1478, 1496->exit, 1514, 1524-1525, 1530-1533, 1539-1551, 1648, 1666-1669, 1678->1682, 1699, 1747-1748, 1760, 1776, 1780, 1803-1810, 1873-1874
src/bob_sase/health.py           223      5     68     10    95%   389, 395, 441->443, 443->445, 491->493, 493->495, 529, 531, 533, 534->536
src/bob_sase/intake.py           297      2    112      4    99%   460, 462->467, 532, 594->582
src/bob_sase/journal.py          109      3     18      1    97%   71-72, 97
src/bob_sase/launch_gate.py      673     46    264     37    91%   372, 380->387, 418, 428, 431, 446-447, 451-453, 464->482, 466-467, 476-477, 502, 506, 509-511, 512->500, 518, 520, 522, 531-532, 535-536, 542, 545-547, 564->570, 566->570, 573-574, 586, 660->662, 677->exit, 690, 788->exit, 839, 855, 891, 906, 942, 1028-1029, 1071->1073, 1084, 1086, 1099, 1104, 1106, 1131
src/bob_sase/ledger/rows.py      168      2      2      0    99%   98-99
src/bob_sase/ledger/store.py     416     12    110      9    96%   143, 315, 317, 528, 533, 541-542, 545, 556, 602-603, 846
src/bob_sase/macro_steps.py      190      4     40      2    97%   203-204, 209, 453
src/bob_sase/models.py           317      5     52      5    97%   93, 135->139, 137->135, 387, 391, 458-459
src/bob_sase/prompt.py            57      0     20      2    97%   67->74, 74->83
src/bob_sase/reactions.py        402     80    174     31    80%   128->exit, 134-136, 141-144, 156, 160, 184, 188, 248-252, 257, 275-276, 282, 289, 292-293, 295, 329, 344, 362-363, 393, 403, 407, 416, 430-435, 436->438, 466-467, 470, 473, 477, 494, 501-503, 523-525, 531, 536-537, 550, 555, 594-602, 604-605, 614-616, 622, 625, 638-646, 649-651, 660, 667, 681-683
src/bob_sase/returns.py          134      1     44      1    99%   73
src/bob_sase/sase_api.py         799    126    178     35    81%   104, 180, 184, 415, 509, 516, 518, 537-543, 625, 681, 685-691, 764-765, 778-783, 801, 804-805, 807, 810, 814->816, 816->818, 858, 941-942, 948, 988, 994, 1046->1050, 1048->1047, 1160, 1182, 1200-1207, 1234-1235, 1310, 1314-1324, 1328, 1330, 1333, 1347, 1350, 1353, 1365-1396, 1401, 1406, 1410, 1413, 1416-1434, 1437-1455, 1467, 1485-1493, 1499-1502, 1534, 1540, 1551, 1553, 1576, 1578, 1583-1589, 1619, 1629, 1639
src/bob_sase/sase_client.py      161      4     36      3    96%   81, 175, 200, 288
src/bob_sase/task_types.py        49      2     14      2    94%   134->140, 137-139
src/bob_sase/tick.py             185      9     28      3    94%   355, 376-378, 382, 388, 413-415
src/bob_sase/visibility.py       265     19     98      9    91%   70, 237-248, 276->275, 297-298, 356-357, 366->368, 380, 396-397, 406, 412-413, 417, 423-424
--------------------------------------------------------------------------
TOTAL                           7902    792   2470    299    88%

10 files skipped due to complete coverage.
FAIL Required test coverage of 90.0% not reached. Total coverage: 87.94%
=========================== short test summary info ============================
FAILED tests/test_harvest.py::test_plan_gate_is_needs_you_and_tale_delivery_requires_a_return
FAILED tests/test_harvest.py::test_plan_rejection_is_failed_never_review - At...
FAILED tests/test_harvest.py::test_epic_plan_gate_preserves_child_progress - ...
FAILED tests/test_harvest.py::test_epic_plan_reports_running_with_fresh_sparse_progress
FAILED tests/test_harvest.py::test_canceled_or_superseded_child_epic_is_failed[canceled]
FAILED tests/test_harvest.py::test_canceled_or_superseded_child_epic_is_failed[superseded]
FAILED tests/test_harvest.py::test_closed_epic_with_withheld_parent_return_is_failed
FAILED tests/test_harvest.py::test_landed_epic_with_return_is_review_and_keeps_final_progress
=========== 8 failed, 863 passed, 63 skipped, 41 warnings in 49.01s ============
error: recipe `test` failed on line 77 with exit code 1
failed  exit=1  duration=64095ms
verdict: undetermined; exit 1
=== [6/7] SASE-BOB FULL JUST E2E ===
sase_bob_e2e_rc=0
============================= test session starts ==============================
platform linux -- Python 3.14.7, pytest-9.2.0, pluggy-1.7.0 -- /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_15/sase/repos/linked/sase-bob/.venv/bin/python
cachedir: .pytest_cache
rootdir: /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_15/sase/repos/linked/sase-bob
configfile: pyproject.toml
testpaths: tests
plugins: cov-7.1.0, platformdirs-4.16.0
collecting ... collected 934 items / 871 deselected / 63 selected

tests/e2e/test_crash_suite.py::test_crash_after_draft_adopts_the_same_bead PASSED [  1%]
tests/e2e/test_crash_suite.py::test_crash_between_bob_writes_reuses_the_orphan_note PASSED [  3%]
tests/e2e/test_crash_suite.py::test_crash_after_claim_keeps_the_link_and_records_once PASSED [  4%]
tests/e2e/test_crash_suite.py::test_launch_ack_crash_before_ack_harvest_recovers PASSED [  6%]
tests/e2e/test_crash_suite.py::test_launch_ack_crash_after_ack_preserves_the_submit PASSED [  7%]
tests/e2e/test_crash_suite.py::test_lost_handoff_holds_unproven_once PASSED [  9%]
tests/e2e/test_crash_suite.py::test_double_submit_is_a_noop PASSED       [ 11%]
tests/e2e/test_crash_suite.py::test_digest_race_then_fresh_settle PASSED [ 12%]
tests/e2e/test_crash_suite.py::test_claim_race_with_warning_reuses_the_draft PASSED [ 14%]
tests/e2e/test_crash_suite.py::test_restored_tag_reclaims_without_a_new_generation PASSED [ 15%]
tests/e2e/test_crash_suite.py::test_restored_idless_block_holds_changed PASSED [ 17%]
tests/e2e/test_crash_suite.py::test_identical_twins_are_isolated PASSED  [ 19%]
tests/e2e/test_crash_suite.py::test_two_writers_refuse_then_busy PASSED  [ 20%]
tests/e2e/test_crash_suite.py::test_budget_restarts_at_new_york_midnight PASSED [ 22%]
tests/e2e/test_crash_suite.py::test_public_store_refuses_until_public_ok PASSED [ 23%]
tests/e2e/test_crash_suite.py::test_mid_flight_close_lets_the_worker_finish PASSED [ 25%]
tests/e2e/test_privacy_timing.py::test_sentinels_stay_in_the_vault PASSED [ 26%]
tests/e2e/test_privacy_timing.py::test_worker_read_is_the_cleaned_snapshot PASSED [ 28%]
tests/e2e/test_privacy_timing.py::test_tag_to_link_within_two_minutes PASSED [ 30%]
tests/e2e/test_privacy_timing.py::test_scanner_negative_control_names_surface_and_marker PASSED [ 31%]
tests/e2e/test_privacy_timing.py::test_snapshot_and_redo_feedback_stay_in_their_sections PASSED [ 33%]
tests/e2e/test_real_sase_authority.py::test_pending_gate_busy_then_apply_is_durable_after_reopen PASSED [ 34%]
tests/e2e/test_real_sase_authority.py::test_approved_path_grants_once_and_admission_submits_each_request_once PASSED [ 36%]
tests/e2e/test_real_sase_authority.py::test_apply_interrupt_before_authority_write_retries_from_gate PASSED [ 38%]
tests/e2e/test_real_sase_authority.py::test_apply_interrupt_after_authority_write_keeps_approved PASSED [ 39%]
tests/e2e/test_real_sase_authority.py::test_lost_acknowledgement_stays_reserved_without_a_second_submit PASSED [ 41%]
tests/e2e/test_real_sase_authority.py::test_rollback_revokes_unsubmitted_grant_and_preserves_consumed_launches PASSED [ 42%]
tests/e2e/test_real_sase_authority.py::test_unresolved_reservation_keeps_rollback_fenced PASSED [ 44%]
tests/e2e/test_real_sase_capture.py::test_research_highlights_captures_only_canonical_adds_once[capture_default-False-failure] PASSED [ 46%]
tests/e2e/test_real_sase_capture.py::test_research_highlights_captures_only_canonical_adds_once[capture_linker_url_success-True-success] PASSED [ 47%]
tests/e2e/test_real_sase_capture.py::test_research_highlights_captures_only_canonical_adds_once[capture_linker_url_failure-True-failure] PASSED [ 49%]
tests/e2e/test_real_sase_close.py::test_enforced_close_paths_refuse_then_accept_with_return PASSED [ 50%]
tests/e2e/test_real_sase_completion.py::test_failed_finalizer_with_return_stays_failed_and_settled_reaches_review PASSED [ 52%]
tests/e2e/test_real_sase_completion.py::test_legacy_completion_survives_the_switch_and_fresh_gen_is_strict PASSED [ 53%]
tests/e2e/test_real_sase_fixture.py::test_tagged_task_reaches_a_real_source_sase_launch_gate PASSED [ 55%]
tests/e2e/test_real_sase_fixture.py::test_real_sase_driver_ignores_hostile_inherited_paths PASSED [ 57%]
tests/e2e/test_real_sase_fixture.py::test_recorded_submit_attempts_survive_a_fresh_process PASSED [ 58%]
tests/e2e/test_real_sase_plans.py::test_real_plan_tale_delivery_requires_return_close_and_settled PASSED [ 60%]
tests/e2e/test_real_sase_plans.py::test_real_plan_rejection_maps_to_failed PASSED [ 61%]
tests/e2e/test_real_sase_plans.py::test_real_plan_epic_progress_gates_and_opt_in_parent_closure PASSED [ 63%]
tests/e2e/test_real_sase_plans.py::test_real_plan_delegated_closure_controls_and_failures[non_opted_in_control-None-open] PASSED [ 65%]
tests/e2e/test_real_sase_plans.py::test_real_plan_delegated_closure_controls_and_failures[withheld_parent_return-ended without a return-in_progress] PASSED [ 66%]
tests/e2e/test_real_sase_plans.py::test_real_plan_delegated_closure_controls_and_failures[canceled_epic-epic canceled-in_progress] PASSED [ 68%]
tests/e2e/test_real_sase_plans.py::test_real_plan_delegated_closure_controls_and_failures[land_finalizer_failed-finalizer failed-closed] PASSED [ 69%]
tests/e2e/test_real_sase_privacy.py::test_real_privacy_sentinels_cover_return_redo_grants_and_logs PASSED [ 71%]
tests/e2e/test_real_sase_redo.py::test_real_redo_repairs_lineage_and_advances_once PASSED [ 73%]
tests/e2e/test_real_sase_research.py::test_research_delivery_approved_and_gate_default_and_linker[approved_default-approved-False] PASSED [ 74%]
tests/e2e/test_real_sase_research.py::test_research_delivery_approved_and_gate_default_and_linker[gate_default-gate-False] PASSED [ 76%]
tests/e2e/test_real_sase_research.py::test_research_delivery_approved_and_gate_default_and_linker[approved_linker-approved-True] PASSED [ 77%]
tests/e2e/test_real_sase_research.py::test_research_delivery_approved_and_gate_default_and_linker[gate_linker-gate-True] PASSED [ 79%]
tests/e2e/test_real_sase_research.py::test_research_negative_and_refusal_histories[absent_registration-report not registered] PASSED [ 80%]
tests/e2e/test_real_sase_research.py::test_research_negative_and_refusal_histories[intermediate_only-report not registered] PASSED [ 82%]
tests/e2e/test_real_sase_research.py::test_research_negative_and_refusal_histories[linker_missing_own_registration-report not registered] PASSED [ 84%]
tests/e2e/test_real_sase_research.py::test_research_negative_and_refusal_histories[linker_failed-run failed] PASSED [ 85%]
tests/e2e/test_real_sase_research.py::test_research_negative_and_refusal_histories[linker_finalizer_failed-finalizer failed] PASSED [ 87%]
tests/e2e/test_real_sase_research.py::test_research_negative_and_refusal_histories[researcher_failed_lead_unstarted-run failed] PASSED [ 88%]
tests/e2e/test_real_sase_routes.py::test_routes_preview_parity_matches_dispatch PASSED [ 90%]
tests/e2e/test_real_sase_routes.py::test_routes_preview_refusals_match_without_dispatch PASSED [ 92%]
tests/e2e/test_real_sase_routes.py::test_routes_area_check_clean_reports_private_stores PASSED [ 93%]
tests/e2e/test_real_sase_routes.py::test_routes_area_check_matrix_fails_each_store_closed PASSED [ 95%]
tests/e2e/test_real_sase_sandbox.py::test_mixed_projects_are_isolated_with_direct_dispatch PASSED [ 96%]
tests/e2e/test_real_sase_sandbox.py::test_mixed_state_survives_reopen_without_new_submits PASSED [ 98%]
tests/e2e/test_real_sase_sandbox.py::test_mixed_visibility_is_configurable_per_store PASSED [100%]

=============== 63 passed, 871 deselected in 1009.35s (0:16:49) ================
=== [7/7] SASE GUARDED CHECK ===

