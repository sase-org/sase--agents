# Chat History - ace-run (sase-29m--mon)

- **TIMESTAMP:** 2026-12-30 20:18:36 EST
- **MODEL:** agy/gemini-4-neon-xhigh
- **AGENT:** sase-29m--mon

## Prompt

sase monitor start --command 'just fix-tui-screenshots -- tests/ace/tui/visual/test_ace_png_snapshots_config_center_statistics_usage.py tests/ace/tui/visual/test_ace_png_snapshots_config_center_statistics_overview.py::test_config_center_statistics_help_png_snapshot && cp .pytest_cache/sase-visual/latest-report.json .pytest_cache/sase-visual/update-report.json && just fix-tui-screenshots --check -- tests/ace/tui/visual/test_ace_png_snapshots_config_center_statistics_usage.py tests/ace/tui/visual/test_ace_png_snapshots_config_center_statistics_overview.py::test_config_center_statistics_help_png_snapshot && TZ=UTC just fix-tui-screenshots --check -- tests/ace/tui/visual/test_ace_png_snapshots_config_center_statistics_usage.py tests/ace/tui/visual/test_ace_png_snapshots_config_center_statistics_overview.py::test_config_center_statistics_help_png_snapshot' --reason 'Update and stability-check Usage and Statistics help PNG snapshots for bead sase-29m'

## Response

sase: running unwrapped (no profile (monitor.tool_wrap is verify))
[validate_sase_core_rs_version] sase-core checkout is ahead of sase's compatibility window: source version 0.48.0 from /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18/sase/repos/linked/sase-core/Cargo.toml does not satisfy `sase`'s `sase-core-rs==0.47.4` dependency in pyproject.toml. No action is needed: editable installs build from the checkout regardless, and `tools/ratchet_core_pin` moves the published pin on the release branch at release time.
[setup] Note: the sase-core checkout is ahead of the published sase-core-rs pin in pyproject.toml; dev installs build from /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18/sase/repos/linked/sase-core regardless. This is normal — the release-branch reconciler ratchets the published pin at release time, so no action is needed here.
.venv/bin/python tools/setup_required_plugins
[setup] Installing required plugin sase-github>=0.2.24.
[setup] Installing required plugin sase-research-artifacts>=0.2.0.

┌───────────────────────────────────────────────────────┐
│                RUNNING: just fix-tui-screenshots      │
└───────────────────────────────────────────────────────┘

---------- Running TUI screenshot maintenance... ----------
Waiting for a SASE pytest worker-token grant of 4 worker tokens; 2 tokens were available below the floor. Current holders: 12 tokens: pid 1425967, grant 12, age 1850s, heartbeat 42s, argv 'tools/run_pytest scoped'; 10 tokens: pid 1872780, grant 10, age 1030s, heartbeat 3s, argv 'tools/run_pytest scoped'
Waiting for a SASE pytest worker-token grant of 4 worker tokens; 2 tokens were available below the floor. Current holders: 12 tokens: pid 1425967, grant 12, age 1880s, heartbeat 11s, argv 'tools/run_pytest scoped'; 10 tokens: pid 1872780, grant 10, age 1060s, heartbeat 4s, argv 'tools/run_pytest scoped'
Waiting for a SASE pytest worker-token grant of 4 worker tokens; 2 tokens were available below the floor. Current holders: 10 tokens: pid 1872780, grant 10, age 1090s, heartbeat 4s, argv 'tools/run_pytest scoped'; 6 tokens: pid 2173965, grant 6, age 25s, heartbeat 4s, argv '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_16/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/pytest/__main__.py -q --maxfail=20 -p no:cacheprovider -n 6 tests/test_macro_sase_block.py tests/test_agent_name_key_markers.py tests/test_directive_diagnostics.py tests/test_directive_edit_identity.py tests/test_directive_edit.py tests/test_directive_edit_wait.py tests/test_directives_agent_session.py tests/test_directives_bead.py tests/test_directives_effort.py tests/test_directives_extract.py tests/test_directives_flags.py tests/test_directives_has_helpers.py tests/test_directives_name.py tests/test_directives_name_wait.py tests/test_directives_repeat.py tests/test_directives_split_alternatives.py tests/test_directives_split_models_alts.py tests/test_directives_split_models_naming.py tests/test_directives_split_models.py tests/test_directives_split_projects_naming.py tests/test_directives_strip.py tests/test_directives_time_parsing.py tests/test_directives_time.py tests/test_directives_time_repeat.py tests/test_directives_wait_for_epic.py tests/test_directives_wait.py tests/test_directives_wait_target.py tests/project_onboarding tests/test_macro_processor_args.py tests/test_macro_processor_pattern.py tests/test_macro_processor_shorthand.py tests/test_macro_processor_workflow_execute.py tests/test_macro_processor_workflow_flatten.py tests/test_macro_processor_workflow.py'; 6 tokens: pid 2173966, grant 6, age 25s, heartbeat 2s, argv '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_16/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/pytest/__main__.py -q --maxfail=20 -p no:cacheprovider -n 6 tests/test_macro_swarm_composition.py tests/test_macro_swarm_edge_cases.py tests/test_macro_swarm_expansion.py tests/test_macro_swarm_local_helpers.py tests/test_macro_swarm_parsing.py tests/test_macro_swarm_vcs_inheritance.py tests/test_launch_slots.py tests/test_project_accents.py tests/test_project_alias_map_tick_cache.py tests/test_project_alias_services_alias_map.py tests/test_project_alias_services_allocate.py tests/test_project_alias_services_display_name_lock.py tests/test_project_alias_services_prompts.py tests/test_project_alias_services_ref_conflicts.py tests/test_project_axis.py tests/test_project_display_names.py tests/test_project_display_presentation_audit.py tests/test_project_local_macros.py tests/test_project_management.py tests/test_project_name_validation.py tests/test_project_pr_prefix.py tests/test_project_spec_duplicate_blocks.py tests/test_project_tag_clusters.py tests/test_project_tag_cluster_surfaces.py tests/test_project_tag_launch_paths.py tests/test_project_tag_launch.py tests/test_project_tags_catalog.py tests/test_project_tags_expansion.py tests/test_project_tags_from_macros.py tests/test_project_tags.py tests/test_project_tags_tagify.py tests/test_project_tags_trigger.py tests/test_project_tag_surfaces.py tests/test_multi_prompt_e2e.py tests/test_multi_prompt_launcher_fork.py tests/test_multi_prompt_launcher_launch_env.py tests/test_multi_prompt_launcher_launch.py tests/test_multi_prompt_launcher_macro_groups.py tests/test_multi_prompt_launcher_macros_models.py tests/test_multi_prompt_launcher_naming.py tests/test_multi_prompt_launcher_planned_name_allocator.py tests/test_multi_prompt_launcher_serialization.py tests/test_multi_prompt_launcher_template_refs.py tests/test_multi_prompt_launcher_wait_vcs.py tests/test_multi_prompt.py tests/test_multi_prompt_reference_directives.py tests/test_plan_coder_bind.py tests/test_cmdsub_guard_nesting.py tests/test_cmdsub_provenance_landing.py tests/test_cmdsub_source_provenance.py'
Waiting for a SASE pytest worker-token grant of 4 worker tokens; 2 tokens were available below the floor. Current holders: 10 tokens: pid 1872780, grant 10, age 1120s, heartbeat 3s, argv 'tools/run_pytest scoped'; 6 tokens: pid 2173965, grant 6, age 55s, heartbeat 24s, argv '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_16/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/pytest/__main__.py -q --maxfail=20 -p no:cacheprovider -n 6 tests/test_macro_sase_block.py tests/test_agent_name_key_markers.py tests/test_directive_diagnostics.py tests/test_directive_edit_identity.py tests/test_directive_edit.py tests/test_directive_edit_wait.py tests/test_directives_agent_session.py tests/test_directives_bead.py tests/test_directives_effort.py tests/test_directives_extract.py tests/test_directives_flags.py tests/test_directives_has_helpers.py tests/test_directives_name.py tests/test_directives_name_wait.py tests/test_directives_repeat.py tests/test_directives_split_alternatives.py tests/test_directives_split_models_alts.py tests/test_directives_split_models_naming.py tests/test_directives_split_models.py tests/test_directives_split_projects_naming.py tests/test_directives_strip.py tests/test_directives_time_parsing.py tests/test_directives_time.py tests/test_directives_time_repeat.py tests/test_directives_wait_for_epic.py tests/test_directives_wait.py tests/test_directives_wait_target.py tests/project_onboarding tests/test_macro_processor_args.py tests/test_macro_processor_pattern.py tests/test_macro_processor_shorthand.py tests/test_macro_processor_workflow_execute.py tests/test_macro_processor_workflow_flatten.py tests/test_macro_processor_workflow.py'; 6 tokens: pid 2173966, grant 6, age 55s, heartbeat 12s, argv '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_16/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/pytest/__main__.py -q --maxfail=20 -p no:cacheprovider -n 6 tests/test_macro_swarm_composition.py tests/test_macro_swarm_edge_cases.py tests/test_macro_swarm_expansion.py tests/test_macro_swarm_local_helpers.py tests/test_macro_swarm_parsing.py tests/test_macro_swarm_vcs_inheritance.py tests/test_launch_slots.py tests/test_project_accents.py tests/test_project_alias_map_tick_cache.py tests/test_project_alias_services_alias_map.py tests/test_project_alias_services_allocate.py tests/test_project_alias_services_display_name_lock.py tests/test_project_alias_services_prompts.py tests/test_project_alias_services_ref_conflicts.py tests/test_project_axis.py tests/test_project_display_names.py tests/test_project_display_presentation_audit.py tests/test_project_local_macros.py tests/test_project_management.py tests/test_project_name_validation.py tests/test_project_pr_prefix.py tests/test_project_spec_duplicate_blocks.py tests/test_project_tag_clusters.py tests/test_project_tag_cluster_surfaces.py tests/test_project_tag_launch_paths.py tests/test_project_tag_launch.py tests/test_project_tags_catalog.py tests/test_project_tags_expansion.py tests/test_project_tags_from_macros.py tests/test_project_tags.py tests/test_project_tags_tagify.py tests/test_project_tags_trigger.py tests/test_project_tag_surfaces.py tests/test_multi_prompt_e2e.py tests/test_multi_prompt_launcher_fork.py tests/test_multi_prompt_launcher_launch_env.py tests/test_multi_prompt_launcher_launch.py tests/test_multi_prompt_launcher_macro_groups.py tests/test_multi_prompt_launcher_macros_models.py tests/test_multi_prompt_launcher_naming.py tests/test_multi_prompt_launcher_planned_name_allocator.py tests/test_multi_prompt_launcher_serialization.py tests/test_multi_prompt_launcher_template_refs.py tests/test_multi_prompt_launcher_wait_vcs.py tests/test_multi_prompt.py tests/test_multi_prompt_reference_directives.py tests/test_plan_coder_bind.py tests/test_cmdsub_guard_nesting.py tests/test_cmdsub_provenance_landing.py tests/test_cmdsub_source_provenance.py'
Waiting for a SASE pytest worker-token grant of 4 worker tokens; 2 tokens were available below the floor. Current holders: 10 tokens: pid 1872780, grant 10, age 1150s, heartbeat 3s, argv 'tools/run_pytest scoped'; 6 tokens: pid 2173961, grant 6, age 9s, heartbeat 4s, argv '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_16/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/pytest/__main__.py -q -x --maxfail=20 -p no:cacheprovider -n 6 tests/test_bead/test_work_sase_block_cli.py tests/test_bead/test_work_sase_block_model.py tests/test_bead/test_work_sase_block.py tests/test_bead/test_work_sase_swarm_cli.py tests/test_bead/test_work_sase_swarm_planner.py tests/test_bead/test_work_sase_swarm.py tests/test_bead/test_work_sase_swarm_real_plugin.py tests/test_bead/test_task_type_section_cli.py tests/test_bead/test_launch_refusal.py'; 6 tokens: pid 2173966, grant 6, age 85s, heartbeat 2s, argv '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_16/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/pytest/__main__.py -q --maxfail=20 -p no:cacheprovider -n 6 tests/test_macro_swarm_composition.py tests/test_macro_swarm_edge_cases.py tests/test_macro_swarm_expansion.py tests/test_macro_swarm_local_helpers.py tests/test_macro_swarm_parsing.py tests/test_macro_swarm_vcs_inheritance.py tests/test_launch_slots.py tests/test_project_accents.py tests/test_project_alias_map_tick_cache.py tests/test_project_alias_services_alias_map.py tests/test_project_alias_services_allocate.py tests/test_project_alias_services_display_name_lock.py tests/test_project_alias_services_prompts.py tests/test_project_alias_services_ref_conflicts.py tests/test_project_axis.py tests/test_project_display_names.py tests/test_project_display_presentation_audit.py tests/test_project_local_macros.py tests/test_project_management.py tests/test_project_name_validation.py tests/test_project_pr_prefix.py tests/test_project_spec_duplicate_blocks.py tests/test_project_tag_clusters.py tests/test_project_tag_cluster_surfaces.py tests/test_project_tag_launch_paths.py tests/test_project_tag_launch.py tests/test_project_tags_catalog.py tests/test_project_tags_expansion.py tests/test_project_tags_from_macros.py tests/test_project_tags.py tests/test_project_tags_tagify.py tests/test_project_tags_trigger.py tests/test_project_tag_surfaces.py tests/test_multi_prompt_e2e.py tests/test_multi_prompt_launcher_fork.py tests/test_multi_prompt_launcher_launch_env.py tests/test_multi_prompt_launcher_launch.py tests/test_multi_prompt_launcher_macro_groups.py tests/test_multi_prompt_launcher_macros_models.py tests/test_multi_prompt_launcher_naming.py tests/test_multi_prompt_launcher_planned_name_allocator.py tests/test_multi_prompt_launcher_serialization.py tests/test_multi_prompt_launcher_template_refs.py tests/test_multi_prompt_launcher_wait_vcs.py tests/test_multi_prompt.py tests/test_multi_prompt_reference_directives.py tests/test_plan_coder_bind.py tests/test_cmdsub_guard_nesting.py tests/test_cmdsub_provenance_landing.py tests/test_cmdsub_source_provenance.py'
============================= test session starts ==============================
platform linux -- Python 3.14.7, pytest-9.1.1, pluggy-1.6.0
rootdir: /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18
configfile: pyproject.toml
plugins: cov-7.1.0, hypothesis-6.167.1, asyncio-1.4.0, inline-snapshot-0.35.4, xdist-3.8.0, platformdirs-4.16.0, mock-3.15.1
asyncio: mode=Mode.AUTO, debug=False, asyncio_default_fixture_loop_scope=None, asyncio_default_test_loop_scope=function
created: 4/4 workers
4 workers [4 items]

....                                                                     [100%]

═══════════════════════════════ inline-snapshot ════════════════════════════════
INFO: inline-snapshot was disabled because you used xdist. This means that tests
with snapshots will continue to run, but snapshot(x) will only return x and 
inline-snapshot will not be able to fix snapshots or generate reports.


============================= slowest 20 durations =============================
5.92s call     tests/ace/tui/visual/test_ace_png_snapshots_config_center_statistics_usage.py::test_config_center_statistics_usage_drilldown_png_snapshot
5.10s call     tests/ace/tui/visual/test_ace_png_snapshots_config_center_statistics_usage.py::test_config_center_statistics_usage_overview_png_snapshot
4.85s call     tests/ace/tui/visual/test_ace_png_snapshots_config_center_statistics_usage.py::test_config_center_statistics_usage_cold_start_narrow_png_snapshot
4.54s call     tests/ace/tui/visual/test_ace_png_snapshots_config_center_statistics_overview.py::test_config_center_statistics_help_png_snapshot
0.35s setup    tests/ace/tui/visual/test_ace_png_snapshots_config_center_statistics_usage.py::test_config_center_statistics_usage_cold_start_narrow_png_snapshot
0.35s setup    tests/ace/tui/visual/test_ace_png_snapshots_config_center_statistics_usage.py::test_config_center_statistics_usage_drilldown_png_snapshot
0.35s setup    tests/ace/tui/visual/test_ace_png_snapshots_config_center_statistics_overview.py::test_config_center_statistics_help_png_snapshot
0.35s setup    tests/ace/tui/visual/test_ace_png_snapshots_config_center_statistics_usage.py::test_config_center_statistics_usage_overview_png_snapshot
0.03s teardown tests/ace/tui/visual/test_ace_png_snapshots_config_center_statistics_usage.py::test_config_center_statistics_usage_cold_start_narrow_png_snapshot

(3 durations < 0.005s hidden.  Use -vv to show these durations.)
============================== 4 passed in 12.06s ==============================
============================= test session starts ==============================
platform linux -- Python 3.14.7, pytest-9.1.1, pluggy-1.6.0
rootdir: /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18
configfile: pyproject.toml
plugins: cov-7.1.0, hypothesis-6.167.1, asyncio-1.4.0, inline-snapshot-0.35.4, xdist-3.8.0, platformdirs-4.16.0, mock-3.15.1
asyncio: mode=Mode.AUTO, debug=False, asyncio_default_fixture_loop_scope=None, asyncio_default_test_loop_scope=function
created: 10/10 workers
10 workers [1 item]

.                                                                        [100%]

═══════════════════════════════ inline-snapshot ════════════════════════════════
INFO: inline-snapshot was disabled because you used xdist. This means that tests
with snapshots will continue to run, but snapshot(x) will only return x and 
inline-snapshot will not be able to fix snapshots or generate reports.


============================= slowest 20 durations =============================
4.83s call     tests/ace/tui/visual/test_ace_png_snapshots_config_center_statistics_usage.py::test_config_center_statistics_usage_overview_png_snapshot
0.16s setup    tests/ace/tui/visual/test_ace_png_snapshots_config_center_statistics_usage.py::test_config_center_statistics_usage_overview_png_snapshot

(1 durations < 0.005s hidden.  Use -vv to show these durations.)
============================== 1 passed in 11.55s ==============================
fix-tui-screenshots: update applied
scope: targeted
counts: created=0 updated=1 unchanged=3 stale=0
manifest: .pytest_cache/sase-visual/runs/70281d920e62426c8bdab23aa5e2fb34/manifest.json
run-dir: .pytest_cache/sase-visual/runs/70281d920e62426c8bdab23aa5e2fb34
report: .pytest_cache/sase-visual/runs/70281d920e62426c8bdab23aa5e2fb34/report/visual-failure-report.html
report-summary: .pytest_cache/sase-visual/runs/70281d920e62426c8bdab23aa5e2fb34/report/summary.md
[validate_sase_core_rs_version] sase-core checkout is ahead of sase's compatibility window: source version 0.48.0 from /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18/sase/repos/linked/sase-core/Cargo.toml does not satisfy `sase`'s `sase-core-rs==0.47.4` dependency in pyproject.toml. No action is needed: editable installs build from the checkout regardless, and `tools/ratchet_core_pin` moves the published pin on the release branch at release time.
[setup] Note: the sase-core checkout is ahead of the published sase-core-rs pin in pyproject.toml; dev installs build from /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18/sase/repos/linked/sase-core regardless. This is normal — the release-branch reconciler ratchets the published pin at release time, so no action is needed here.
.venv/bin/python tools/setup_required_plugins
[setup] Installing required plugin sase-github>=0.2.24.
[setup] Installing required plugin sase-research-artifacts>=0.2.0.

┌───────────────────────────────────────────────────────┐
│                RUNNING: just fix-tui-screenshots      │
└───────────────────────────────────────────────────────┘

---------- Running TUI screenshot maintenance... ----------
============================= test session starts ==============================
platform linux -- Python 3.14.7, pytest-9.1.1, pluggy-1.6.0
rootdir: /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18
configfile: pyproject.toml
plugins: cov-7.1.0, hypothesis-6.167.1, asyncio-1.4.0, inline-snapshot-0.35.4, xdist-3.8.0, platformdirs-4.16.0, mock-3.15.1
asyncio: mode=Mode.AUTO, debug=False, asyncio_default_fixture_loop_scope=None, asyncio_default_test_loop_scope=function
created: 9/9 workers
9 workers [4 items]

....                                                                     [100%]

═══════════════════════════════ inline-snapshot ════════════════════════════════
INFO: inline-snapshot was disabled because you used xdist. This means that tests
with snapshots will continue to run, but snapshot(x) will only return x and 
inline-snapshot will not be able to fix snapshots or generate reports.


============================= slowest 20 durations =============================
5.67s call     tests/ace/tui/visual/test_ace_png_snapshots_config_center_statistics_usage.py::test_config_center_statistics_usage_drilldown_png_snapshot
5.48s call     tests/ace/tui/visual/test_ace_png_snapshots_config_center_statistics_usage.py::test_config_center_statistics_usage_overview_png_snapshot
4.98s call     tests/ace/tui/visual/test_ace_png_snapshots_config_center_statistics_usage.py::test_config_center_statistics_usage_cold_start_narrow_png_snapshot
4.36s call     tests/ace/tui/visual/test_ace_png_snapshots_config_center_statistics_overview.py::test_config_center_statistics_help_png_snapshot
0.23s setup    tests/ace/tui/visual/test_ace_png_snapshots_config_center_statistics_overview.py::test_config_center_statistics_help_png_snapshot
0.17s setup    tests/ace/tui/visual/test_ace_png_snapshots_config_center_statistics_usage.py::test_config_center_statistics_usage_drilldown_png_snapshot
0.16s setup    tests/ace/tui/visual/test_ace_png_snapshots_config_center_statistics_usage.py::test_config_center_statistics_usage_cold_start_narrow_png_snapshot
0.15s setup    tests/ace/tui/visual/test_ace_png_snapshots_config_center_statistics_usage.py::test_config_center_statistics_usage_overview_png_snapshot

(4 durations < 0.005s hidden.  Use -vv to show these durations.)
============================== 4 passed in 12.87s ==============================
fix-tui-screenshots: check clean
scope: targeted
counts: created=0 updated=0 unchanged=4 stale=0
dirty-before:
  tests/ace/tui/visual/snapshots/png/config_center_statistics_usage_overview_120x40.png
manifest: .pytest_cache/sase-visual/runs/3de98caed29b4ce4ad2443af1081076f/manifest.json
run-dir: .pytest_cache/sase-visual/runs/3de98caed29b4ce4ad2443af1081076f
report: .pytest_cache/sase-visual/runs/3de98caed29b4ce4ad2443af1081076f/report/visual-failure-report.html
report-summary: .pytest_cache/sase-visual/runs/3de98caed29b4ce4ad2443af1081076f/report/summary.md
[validate_sase_core_rs_version] sase-core checkout is ahead of sase's compatibility window: source version 0.48.0 from /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18/sase/repos/linked/sase-core/Cargo.toml does not satisfy `sase`'s `sase-core-rs==0.47.4` dependency in pyproject.toml. No action is needed: editable installs build from the checkout regardless, and `tools/ratchet_core_pin` moves the published pin on the release branch at release time.
[setup] Note: the sase-core checkout is ahead of the published sase-core-rs pin in pyproject.toml; dev installs build from /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18/sase/repos/linked/sase-core regardless. This is normal — the release-branch reconciler ratchets the published pin at release time, so no action is needed here.
.venv/bin/python tools/setup_required_plugins
[setup] Installing required plugin sase-github>=0.2.24.
[setup] Installing required plugin sase-research-artifacts>=0.2.0.

┌───────────────────────────────────────────────────────┐
│                RUNNING: just fix-tui-screenshots      │
└───────────────────────────────────────────────────────┘

---------- Running TUI screenshot maintenance... ----------
============================= test session starts ==============================
platform linux -- Python 3.14.7, pytest-9.1.1, pluggy-1.6.0
rootdir: /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18
configfile: pyproject.toml
plugins: cov-7.1.0, hypothesis-6.167.1, asyncio-1.4.0, inline-snapshot-0.35.4, xdist-3.8.0, platformdirs-4.16.0, mock-3.15.1
asyncio: mode=Mode.AUTO, debug=False, asyncio_default_fixture_loop_scope=None, asyncio_default_test_loop_scope=function
created: 12/12 workers
12 workers [4 items]

....                                                                     [100%]

═══════════════════════════════ inline-snapshot ════════════════════════════════
INFO: inline-snapshot was disabled because you used xdist. This means that tests
with snapshots will continue to run, but snapshot(x) will only return x and 
inline-snapshot will not be able to fix snapshots or generate reports.


============================= slowest 20 durations =============================
5.63s call     tests/ace/tui/visual/test_ace_png_snapshots_config_center_statistics_usage.py::test_config_center_statistics_usage_drilldown_png_snapshot
5.11s call     tests/ace/tui/visual/test_ace_png_snapshots_config_center_statistics_usage.py::test_config_center_statistics_usage_overview_png_snapshot
4.52s call     tests/ace/tui/visual/test_ace_png_snapshots_config_center_statistics_usage.py::test_config_center_statistics_usage_cold_start_narrow_png_snapshot
4.26s call     tests/ace/tui/visual/test_ace_png_snapshots_config_center_statistics_overview.py::test_config_center_statistics_help_png_snapshot
0.14s setup    tests/ace/tui/visual/test_ace_png_snapshots_config_center_statistics_overview.py::test_config_center_statistics_help_png_snapshot
0.14s setup    tests/ace/tui/visual/test_ace_png_snapshots_config_center_statistics_usage.py::test_config_center_statistics_usage_overview_png_snapshot
0.14s setup    tests/ace/tui/visual/test_ace_png_snapshots_config_center_statistics_usage.py::test_config_center_statistics_usage_drilldown_png_snapshot
0.14s setup    tests/ace/tui/visual/test_ace_png_snapshots_config_center_statistics_usage.py::test_config_center_statistics_usage_cold_start_narrow_png_snapshot

(4 durations < 0.005s hidden.  Use -vv to show these durations.)
============================== 4 passed in 12.44s ==============================
fix-tui-screenshots: check clean
scope: targeted
counts: created=0 updated=0 unchanged=4 stale=0
dirty-before:
  tests/ace/tui/visual/snapshots/png/config_center_statistics_usage_overview_120x40.png
manifest: .pytest_cache/sase-visual/runs/50db2f65e9554c5b967d70c711fb1a87/manifest.json
run-dir: .pytest_cache/sase-visual/runs/50db2f65e9554c5b967d70c711fb1a87
report: .pytest_cache/sase-visual/runs/50db2f65e9554c5b967d70c711fb1a87/report/visual-failure-report.html
report-summary: .pytest_cache/sase-visual/runs/50db2f65e9554c5b967d70c711fb1a87/report/summary.md

