# Chat History - ace-run (1pv--mon-0)

- **TIMESTAMP:** 2026-12-30 23:37:05 EST
- **MODEL:** codex/gpt-6.3-astra
- **AGENT:** 1pv--mon-0

## Prompt

sase monitor start --command 'just check' --reason 'Finish verification for sase-29o. Symvision passed with the linked sase-bob checkout available. A refreshed Rust binding selects all 6684 test files and the previous slot wait was 26 minutes.'

## Response

sase tool run fdfd58c2929b4056d8b390581cf70a6b
[validate_sase_core_rs_version] sase-core checkout is ahead of sase's compatibility window: source version 0.48.0 from /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_24/sase/repos/linked/sase-core/Cargo.toml does not satisfy `sase`'s `sase-core-rs==0.47.4` dependency in pyproject.toml. No action is needed: editable installs build from the checkout regardless, and `tools/ratchet_core_pin` moves the published pin on the release branch at release time.
[setup] Note: the sase-core checkout is ahead of the published sase-core-rs pin in pyproject.toml; dev installs build from /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_24/sase/repos/linked/sase-core regardless. This is normal — the release-branch reconciler ratchets the published pin at release time, so no action is needed here.
.venv/bin/python tools/setup_required_plugins
[setup] Installing required plugin sase-github>=0.2.24.
[setup] Installing required plugin sase-research-artifacts>=0.2.0.
✓ epic-symbol freshness
✓ fmt (python)
✓ fmt (markdown)
✓ fmt (generated docs)
✓ fmt (sase-backed docs)
✓ model policy
✓ lint (keep-sorted)
✓ lint (ruff)
✓ lint (mypy)
✓ lint (feature flags)
✓ lint (pyscripts)
✓ lint (test waits)
✓ lint (shared utilities)
✓ lint (eager annotations)
✓ lint (changelog)
✓ lint (patch/stitch terminology)
✓ lint (symvision)
✓ lint (docs contract)
✓ SASE validation
[core-floor-probe] stale_actionable: sase-core-rs==0.47.4 is missing 28 capability(s) that exist in a published sase-core release.
[core-floor-probe] agent_hijack_provenance: first appears in sase-core d1ec1d4 (feat(agent-hijack): record whether a person or a restart holds a turn); release v0.48.0 contains it.
[core-floor-probe] agent_hijack_reboot_expiry: first appears in sase-core 1b483da (feat(machine-restart)!: bind continuation to a verified reboot hold); release v0.48.0 contains it.
[core-floor-probe] agent_hijack_reboot_pause: first appears in sase-core 1b483da (feat(machine-restart)!: bind continuation to a verified reboot hold); release v0.48.0 contains it.
[core-floor-probe] artifact_link_project_identity_accepted_keys: first appears in sase-core a08d086 (feat(artifact-link): add the project identity record for renamed projects); release v0.48.0 contains it.
[core-floor-probe] artifact_link_project_identity_adopt: first appears in sase-core a08d086 (feat(artifact-link): add the project identity record for renamed projects); release v0.48.0 contains it.
[core-floor-probe] artifact_link_project_identity_parse: first appears in sase-core a08d086 (feat(artifact-link): add the project identity record for renamed projects); release v0.48.0 contains it.
[core-floor-probe] artifact_link_project_identity_wire_schema_version: first appears in sase-core a08d086 (feat(artifact-link): add the project identity record for renamed projects); release v0.48.0 contains it.
[core-floor-probe] bead_delivered_by: first appears in sase-core 37a8d4d (feat(bead): close the bead a run works on together with the run); release v0.48.0 contains it.
[core-floor-probe] bead_runs: first appears in sase-core 0e5a669 (feat(bead): enforce standing task and run lifecycles); release v0.48.0 contains it.
[core-floor-probe] bead_standing_hold: first appears in sase-core 0e5a669 (feat(bead): enforce standing task and run lifecycles); release v0.48.0 contains it.
[core-floor-probe] bead_standing_pause: first appears in sase-core 0e5a669 (feat(bead): enforce standing task and run lifecycles); release v0.48.0 contains it.
[core-floor-probe] bead_standing_resume: first appears in sase-core 0e5a669 (feat(bead): enforce standing task and run lifecycles); release v0.48.0 contains it.
[core-floor-probe] bead_standing_settle: first appears in sase-core 0e5a669 (feat(bead): enforce standing task and run lifecycles); release v0.48.0 contains it.
[core-floor-probe] bead_standing_start: first appears in sase-core 0e5a669 (feat(bead): enforce standing task and run lifecycles); release v0.48.0 contains it.
[core-floor-probe] bead_takeover_evaluate: first appears in sase-core 6d3e483 (feat(bead-takeover): add pure bead takeover rule and Python binding); release v0.48.0 contains it.
[core-floor-probe] check_automatic_project_add: first appears in sase-core 1803e80 (feat(project-onboarding): match configured projects and guard automatic adds); release v0.48.0 contains it.
[core-floor-probe] decide_standing_start: first appears in sase-core 6304777 (feat(axe-chop): validate standing job findings and decide run starts and verdicts); release v0.48.0 contains it.
[core-floor-probe] decide_standing_verdict: first appears in sase-core 6304777 (feat(axe-chop): validate standing job findings and decide run starts and verdicts); release v0.48.0 contains it.
[core-floor-probe] machine_restart_hold: first appears in sase-core 1b483da (feat(machine-restart)!: bind continuation to a verified reboot hold); release v0.48.0 contains it.
[core-floor-probe] machine_restart_next: first appears in sase-core b93cd57 (feat(reboot): verify unsaved holds and decide when a planned restart can proceed); release v0.48.0 contains it.
[core-floor-probe] match_configured_projects: first appears in sase-core 1803e80 (feat(project-onboarding): match configured projects and guard automatic adds); release v0.48.0 contains it.
[core-floor-probe] match_project_onboarding_record: first appears in sase-core 1803e80 (feat(project-onboarding): match configured projects and guard automatic adds); release v0.48.0 contains it.
[core-floor-probe] memory_read_owner: first appears in sase-core df733e6 (feat(memory-reads): summarize target reads and return outgoing ones); release v0.48.0 contains it.
[core-floor-probe] memory_target_reads_query: first appears in sase-core 542a5e4 (feat(memory-reads): carry and query the target of a memory read); release v0.48.0 contains it.
[core-floor-probe] provider_disable_clear_if_matches: first appears in sase-core defa23f (feat(provider): clear a disable only if it matches the reviewed record); release v0.48.0 contains it.
[core-floor-probe] provider_usage_project_pacing: first appears in sase-core d8e891b (feat(provider-usage): pace size alias choices against weekly allowances); release v0.48.0 contains it.
[core-floor-probe] provider_usage_validate_pacing_config: first appears in sase-core d8e891b (feat(provider-usage): pace size alias choices against weekly allowances); release v0.48.0 contains it.
[core-floor-probe] resolve_turn_queue_weight: first appears in sase-core 5307ec6 (feat(runner-capacity): lift small launch budgets to weight and add role weight resolver); release v0.48.0 contains it.
{"cache_hit": true, "capabilities": [{"commit": "d1ec1d4", "name": "agent_hijack_provenance", "release": "v0.48.0", "subject": "feat(agent-hijack): record whether a person or a restart holds a turn"}, {"commit": "1b483da", "name": "agent_hijack_reboot_expiry", "release": "v0.48.0", "subject": "feat(machine-restart)!: bind continuation to a verified reboot hold"}, {"commit": "1b483da", "name": "agent_hijack_reboot_pause", "release": "v0.48.0", "subject": "feat(machine-restart)!: bind continuation to a verified reboot hold"}, {"commit": "a08d086", "name": "artifact_link_project_identity_accepted_keys", "release": "v0.48.0", "subject": "feat(artifact-link): add the project identity record for renamed projects"}, {"commit": "a08d086", "name": "artifact_link_project_identity_adopt", "release": "v0.48.0", "subject": "feat(artifact-link): add the project identity record for renamed projects"}, {"commit": "a08d086", "name": "artifact_link_project_identity_parse", "release": "v0.48.0", "subject": "feat(artifact-link): add the project identity record for renamed projects"}, {"commit": "a08d086", "name": "artifact_link_project_identity_wire_schema_version", "release": "v0.48.0", "subject": "feat(artifact-link): add the project identity record for renamed projects"}, {"commit": "37a8d4d", "name": "bead_delivered_by", "release": "v0.48.0", "subject": "feat(bead): close the bead a run works on together with the run"}, {"commit": "0e5a669", "name": "bead_runs", "release": "v0.48.0", "subject": "feat(bead): enforce standing task and run lifecycles"}, {"commit": "0e5a669", "name": "bead_standing_hold", "release": "v0.48.0", "subject": "feat(bead): enforce standing task and run lifecycles"}, {"commit": "0e5a669", "name": "bead_standing_pause", "release": "v0.48.0", "subject": "feat(bead): enforce standing task and run lifecycles"}, {"commit": "0e5a669", "name": "bead_standing_resume", "release": "v0.48.0", "subject": "feat(bead): enforce standing task and run lifecycles"}, {"commit": "0e5a669", "name": "bead_standing_settle", "release": "v0.48.0", "subject": "feat(bead): enforce standing task and run lifecycles"}, {"commit": "0e5a669", "name": "bead_standing_start", "release": "v0.48.0", "subject": "feat(bead): enforce standing task and run lifecycles"}, {"commit": "6d3e483", "name": "bead_takeover_evaluate", "release": "v0.48.0", "subject": "feat(bead-takeover): add pure bead takeover rule and Python binding"}, {"commit": "1803e80", "name": "check_automatic_project_add", "release": "v0.48.0", "subject": "feat(project-onboarding): match configured projects and guard automatic adds"}, {"commit": "6304777", "name": "decide_standing_start", "release": "v0.48.0", "subject": "feat(axe-chop): validate standing job findings and decide run starts and verdicts"}, {"commit": "6304777", "name": "decide_standing_verdict", "release": "v0.48.0", "subject": "feat(axe-chop): validate standing job findings and decide run starts and verdicts"}, {"commit": "1b483da", "name": "machine_restart_hold", "release": "v0.48.0", "subject": "feat(machine-restart)!: bind continuation to a verified reboot hold"}, {"commit": "b93cd57", "name": "machine_restart_next", "release": "v0.48.0", "subject": "feat(reboot): verify unsaved holds and decide when a planned restart can proceed"}, {"commit": "1803e80", "name": "match_configured_projects", "release": "v0.48.0", "subject": "feat(project-onboarding): match configured projects and guard automatic adds"}, {"commit": "1803e80", "name": "match_project_onboarding_record", "release": "v0.48.0", "subject": "feat(project-onboarding): match configured projects and guard automatic adds"}, {"commit": "df733e6", "name": "memory_read_owner", "release": "v0.48.0", "subject": "feat(memory-reads): summarize target reads and return outgoing ones"}, {"commit": "542a5e4", "name": "memory_target_reads_query", "release": "v0.48.0", "subject": "feat(memory-reads): carry and query the target of a memory read"}, {"commit": "defa23f", "name": "provider_disable_clear_if_matches", "release": "v0.48.0", "subject": "feat(provider): clear a disable only if it matches the reviewed record"}, {"commit": "d8e891b", "name": "provider_usage_project_pacing", "release": "v0.48.0", "subject": "feat(provider-usage): pace size alias choices against weekly allowances"}, {"commit": "d8e891b", "name": "provider_usage_validate_pacing_config", "release": "v0.48.0", "subject": "feat(provider-usage): pace size alias choices against weekly allowances"}, {"commit": "5307ec6", "name": "resolve_turn_queue_weight", "release": "v0.48.0", "subject": "feat(runner-capacity): lift small launch budgets to weight and add role weight resolver"}], "declared_floor": "0.47.4", "exit_code": 3, "message": "sase-core-rs==0.47.4 is missing 28 capability(s) that exist in a published sase-core release.", "status": "stale_actionable"}
✓ committed plans
✓ docs (build + links)
✗ test (scoped)
[validate_sase_core_rs_version] sase-core checkout is ahead of sase's compatibility window: source version 0.48.0 from /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_24/sase/repos/linked/sase-core/Cargo.toml does not satisfy `sase`'s `sase-core-rs==0.47.4` dependency in pyproject.toml. No action is needed: editable installs build from the checkout regardless, and `tools/ratchet_core_pin` moves the published pin on the release branch at release time.
[setup] Note: the sase-core checkout is ahead of the published sase-core-rs pin in pyproject.toml; dev installs build from /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_24/sase/repos/linked/sase-core regardless. This is normal — the release-branch reconciler ratchets the published pin at release time, so no action is needed here.
.venv/bin/python tools/setup_required_plugins
[setup] Installing required plugin sase-github>=0.2.24.
[setup] Installing required plugin sase-research-artifacts>=0.2.0.

┌───────────────────────────────────────────────────────┐
│                RUNNING: just test-scoped              │
└───────────────────────────────────────────────────────┘

---------- Running diff-scoped pytest selection... ----------
test selection escalated to the full suite (rules: context-baseline-stale, context-selection, contract-set-always, marker-audit, no-baseline-depth-boost, serial-budget-exceeded); 6684 test files in scope
coverage contexts: baseline 96183d71b3ef (stale, 6268 commits behind HEAD) matched 8 changed file(s) and contributed 36 test file(s)
middle gear: running the over-budget selection at 4 worker(s), leased from the suite gate (ceiling 4)
============================= test session starts ==============================
platform linux -- Python 3.14.7, pytest-9.1.1, pluggy-1.6.0
rootdir: /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_24
configfile: pyproject.toml
plugins: hypothesis-6.168.0, cov-7.1.0, asyncio-1.4.0, inline-snapshot-0.35.4, xdist-3.8.0, platformdirs-4.16.0, mock-3.15.1
asyncio: mode=Mode.AUTO, debug=False, asyncio_default_fixture_loop_scope=None, asyncio_default_test_loop_scope=function
created: 4/4 workers
4 workers [15680 items]

........................................................................ [  0%]
........................................................................ [  0%]
........................................................................ [  1%]
........................................................................ [  1%]
........................................................................ [  2%]
........................................................................ [  2%]
........................................................................ [  3%]
........................................................................ [  3%]
........................................................................ [  4%]
........................................................................ [  4%]
........................................................................ [  5%]
........................................................................ [  5%]
........................................................................ [  5%]
........................................................................ [  6%]
........................................................................ [  6%]
........................................................................ [  7%]
........................................................................ [  7%]
........................................................................ [  8%]
........................................................................ [  8%]
........................................................................ [  9%]
........................................................................ [  9%]
........................................................................ [ 10%]
........................................................................ [ 10%]
........................................................................ [ 11%]
........................................................................ [ 11%]
........................................................................ [ 11%]
........................................................................ [ 12%]
........................................................................ [ 12%]
........................................................................ [ 13%]
........................................................................ [ 13%]
........................................................................ [ 14%]
........................................................................ [ 14%]
........................................................................ [ 15%]
........................................................................ [ 15%]
........................................................................ [ 16%]
........................................................................ [ 16%]
........................................................................ [ 16%]
........................................................................ [ 17%]
........................................................................ [ 17%]
........................................................................ [ 18%]
........................................................................ [ 18%]
........................................................................ [ 19%]
........................................................................ [ 19%]
........................................................................ [ 20%]
........................................................................ [ 20%]
........................................................................ [ 21%]
........................................................................ [ 21%]
........................................................................ [ 22%]
........................................................................ [ 22%]
........................................................................ [ 22%]
........................................................................ [ 23%]
........................................................................ [ 23%]
........................................................................ [ 24%]
........................................................................ [ 24%]
........................................................................ [ 25%]
........................................................................ [ 25%]
........................................................................ [ 26%]
........................................................................ [ 26%]
........................................................................ [ 27%]
........................................................................ [ 27%]
........................................................................ [ 28%]
........................................................................ [ 28%]
........................................................................ [ 28%]
........................................................................ [ 29%]
........................................................................ [ 29%]
........................................................................ [ 30%]
........................................................................ [ 30%]
........................................................................ [ 31%]
........................................................................ [ 31%]
........................................................................ [ 32%]
........................................................................ [ 32%]
.........s.............................................................. [ 33%]
........................................................................ [ 33%]
........................................................................ [ 33%]
........................................................................ [ 34%]
........................................................................ [ 34%]
........................................................................ [ 35%]
........................................................................ [ 35%]
........................................................................ [ 36%]
............................................................s.....ss.... [ 36%]
........................................................................ [ 37%]
........................................................................ [ 37%]
........................................................................ [ 38%]
........................................................................ [ 38%]
........................................................................ [ 39%]
........................................................................ [ 39%]
........................................................................ [ 39%]
........................................................................ [ 40%]
........................................................................ [ 40%]
........................................................................ [ 41%]
........................................................................ [ 41%]
........................................................................ [ 42%]
........................................................................ [ 42%]
........................................................................ [ 43%]
........................................................................ [ 43%]
........................................................................ [ 44%]
........................................................................ [ 44%]
........................................................................ [ 45%]
........................................................................ [ 45%]
........................................................................ [ 45%]
........................................................................ [ 46%]
........................................................................ [ 46%]
........................................................................ [ 47%]
........................................................................ [ 47%]
........................................................................ [ 48%]
........................................................................ [ 48%]
........................................................................ [ 49%]
........................................................................ [ 49%]
........................................................................ [ 50%]
........................................................................ [ 50%]
........................................................................ [ 50%]
........................................................................ [ 51%]
........................................................................ [ 51%]
........................................................................ [ 52%]
........................................................................ [ 52%]
........................................................................ [ 53%]
........................................................................ [ 53%]
........................................................................ [ 54%]
........................................................................ [ 54%]
........................................................................ [ 55%]
........................................................................ [ 55%]
..................................F.........F..........F................ [ 56%]
..................................................................F..... [ 56%]
.....F.................................................................. [ 56%]
...................................F.F.......F...F.F.................... [ 57%]
......ssss.............................................................. [ 57%]
........................................................................ [ 58%]
........................................................................ [ 58%]
........................................................................ [ 59%]
........................................................................ [ 59%]
........................................................................ [ 60%]
.......................ssss............................................. [ 60%]
........................................................................ [ 61%]
........................................................................ [ 61%]
........................................................................ [ 61%]
........................................................................ [ 62%]
....................................s................................... [ 62%]
........................................................................ [ 63%]
........................................................................ [ 63%]
........................................................................ [ 64%]
........................................................................ [ 64%]
........................................................................ [ 65%]
........................................................................ [ 65%]
........................................................................ [ 66%]
........................................................................ [ 66%]
........................................................................ [ 67%]
........................................................................ [ 67%]
........................................................................ [ 67%]
........................................................................ [ 68%]
........................................................................ [ 68%]
........................................................................ [ 69%]
........................................................................ [ 69%]
........................................................................ [ 70%]
........................................................................ [ 70%]
........................................................................ [ 71%]
........................................................................ [ 71%]
........................................................................ [ 72%]
........................................................................ [ 72%]
........................................................................ [ 73%]
........................................................................ [ 73%]
........................................................................ [ 73%]
........................................................................ [ 74%]
........................................................................ [ 74%]
........................................................................ [ 75%]
........................................................................ [ 75%]
........................................................................ [ 76%]
........................................................................ [ 76%]
........................................................................ [ 77%]
........................................................................ [ 77%]
........................................................................ [ 78%]
........................................................................ [ 78%]
........................................................................ [ 78%]
........................................................................ [ 79%]
........................................................................ [ 79%]
........................................................................ [ 80%]
........................................................................ [ 80%]
........................................................................ [ 81%]
........................................................................ [ 81%]
........................................................................ [ 82%]
........................................................................ [ 82%]
........................................................................ [ 83%]
........................................................................ [ 83%]
........................................................................ [ 84%]
........................................................................ [ 84%]
........................................................................ [ 84%]
........................................................................ [ 85%]
........................................................................ [ 85%]
........................................................................ [ 86%]
........................................................................ [ 86%]
........................................................................ [ 87%]
........................................................................ [ 87%]
........................................................................ [ 88%]
........................................................................ [ 88%]
........................................................................ [ 89%]
........................................................................ [ 89%]
........................................................................ [ 90%]
........................................................................ [ 90%]
........................................................................ [ 90%]
........................................................................ [ 91%]
........................................................................ [ 91%]
........................................................................ [ 92%]
........................................................................ [ 92%]
........................................................................ [ 93%]
........................................................................ [ 93%]
..................................................F..................... [ 94%]
........................................................................ [ 94%]
........................................................................ [ 95%]
........................................................................ [ 95%]
........................................................................ [ 95%]
........................................................................ [ 96%]
........................................................................ [ 96%]
........................................................................ [ 97%]
........................................................................ [ 97%]
........................................................................ [ 98%]
........................................................................ [ 98%]
........................................................................ [ 99%]
........................................................................ [ 99%]
........................................................                 [100%]

═══════════════════════════════ inline-snapshot ════════════════════════════════
INFO: inline-snapshot was disabled because you used xdist. This means that tests
with snapshots will continue to run, but snapshot(x) will only return x and 
inline-snapshot will not be able to fix snapshots or generate reports.


=================================== FAILURES ===================================
____ test_launch_controls_and_trailing_prose_survive_unchanged_and_in_order ____
[gw3] linux -- Python 3.14.7 /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_24/.venv/bin/python

    def test_launch_controls_and_trailing_prose_survive_unchanged_and_in_order() -> None:
        compiled = compile_sase_block_task_prompt(
            _bob_task(
                issue_id="sase-7",
                sase_block=(
                    "+sase %effort:high %q(1, p=20)\n"
                    "%wait:builder\n"
                    "Fix {{ bead_id }} carefully. #rollover_step\n"
                    "Trailing prose one.\n"
                    "Trailing prose two."
                ),
            ),
            vcs_context=_vcs("sase"),
        )
        assert compiled.query == (
            "#git:sase\n"
            "%id(!sase-7, bead=sase-7)\n"
            "%m:@small\n"
            "#bd/work_task:sase-7\n"
            "%effort:high %q(1, p=20)\n"
            "%wait:builder\n"
            "Fix sase-7 carefully. #rollover_step\n"
            "Trailing prose one.\n"
            "Trailing prose two."
        )
        assert [d.canonical_name for d in compiled.rendered_analysis.directives] == [
            "effort",
            "queue",
            "wait",
        ]
    
>       dispatched = compile_sase_block_task_prompt(
            _bob_task(
                issue_id="sase-8",
                sase_block="%dispatch:mac %effort:high\nWork on it\n#rollover_step",
            ),
            vcs_context=_vcs("sase"),
        )

tests/test_bead/test_work_sase_block.py:439: 
_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ 
src/sase/bead/work_sase_block.py:112: in compile_sase_block_task_prompt
    _raise_on_error_diagnostics(discovery, task_id=issue.id)
_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ 

analysis = SaseBlockAnalysis(schema_version=1, project_refs=(), macros=(SaseBlockResolvedMacro(name='rollover_step', start=38, en...essage='Remove `%dispatch` to run locally or use `sase run` for remote launches.', suggestions=()),), sets_model=False)
task_id = 'sase-8'

    def _raise_on_error_diagnostics(
        analysis: SaseBlockAnalysis,
        *,
        task_id: str,
    ) -> None:
        errors = analysis.errors
        if errors:
>           raise diagnostic_compile_error(
                f"Invalid SASE block for task {task_id}: "
                f"{_format_diagnostic_errors(errors)}",
                [error.code for error in errors],
            )
E           sase.bead._work_sase_block_errors.SaseBlockCompileError: Invalid SASE block for task sase-8: [unsupported_dispatch_directive] Remove `%dispatch` to run locally or use `sase run` for remote launches.

src/sase/bead/work_sase_block.py:355: SaseBlockCompileError
_ test_rendering_cannot_add_or_remove_launch_controls[{% set v = '%dispatch:mac' %}\n{{ v }}\nWork-%dispatch] _
[gw3] linux -- Python 3.14.7 /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_24/.venv/bin/python

monkeypatch = <_pytest.monkeypatch.MonkeyPatch object at 0x7fafe12f1160>
block = "{% set v = '%dispatch:mac' %}\n{{ v }}\nWork", name = '%dispatch'

    @pytest.mark.parametrize(("block", "name"), _INJECTED_CONTROLS)
    def test_rendering_cannot_add_or_remove_launch_controls(
        monkeypatch: pytest.MonkeyPatch, block: str, name: str
    ) -> None:
        monkeypatch.setenv("SASE_PROMPT_AUTHORSHIP", "human")
>       with pytest.raises(
            SaseBlockCompileError, match="added or removed directives"
        ) as exc:
E       AssertionError: Regex pattern did not match.
E         Expected regex: 'added or removed directives'
E         Actual message: 'Invalid SASE block for task sase-7: [unsupported_dispatch_directive] Remove `%dispatch` to run locally or use `sase run` for remote launches.'

tests/test_bead/test_work_sase_block.py:532: AssertionError
_ test_rendering_cannot_add_or_remove_launch_controls[$(printf '%%dispatch:mac\\n')\nWork-%dispatch] _
[gw3] linux -- Python 3.14.7 /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_24/.venv/bin/python

monkeypatch = <_pytest.monkeypatch.MonkeyPatch object at 0x7fafe1fea970>
block = "$(printf '%%dispatch:mac\\n')\nWork", name = '%dispatch'

    @pytest.mark.parametrize(("block", "name"), _INJECTED_CONTROLS)
    def test_rendering_cannot_add_or_remove_launch_controls(
        monkeypatch: pytest.MonkeyPatch, block: str, name: str
    ) -> None:
        monkeypatch.setenv("SASE_PROMPT_AUTHORSHIP", "human")
>       with pytest.raises(
            SaseBlockCompileError, match="added or removed directives"
        ) as exc:
E       AssertionError: Regex pattern did not match.
E         Expected regex: 'added or removed directives'
E         Actual message: 'Invalid SASE block for task sase-7: [unsupported_dispatch_directive] Remove `%dispatch` to run locally or use `sase run` for remote launches.'

tests/test_bead/test_work_sase_block.py:532: AssertionError
_ test_cli_refuses_rejected_blocks_before_any_mutation[{% set v = '%dispatch:mac' %}\n{{ v }}\nWork-added or removed] _
[gw3] linux -- Python 3.14.7 /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_24/.venv/bin/python

project_dir = PosixPath('/var/tmp/sase-f777dba6/pytest-of-bryan/pytest-0/popen-gw3/test_cli_refuses_rejected_bloc0')
monkeypatch = <_pytest.monkeypatch.MonkeyPatch object at 0x7fafe32041a0>
block = "{% set v = '%dispatch:mac' %}\n{{ v }}\nWork"
message = 'added or removed'

    @pytest.mark.parametrize(
        ("block", "message"),
        [
            ("#bd/work_task: other-99", "conflicts with task"),
            ("#note:: Review this\n%wait:other", "move it before the call"),
            ("{% set v = '%dispatch:mac' %}\n{{ v }}\nWork", "added or removed"),
            ("Work\n{{ '%wait:other' }}", "added or removed"),
            ("$(printf '%%dispatch:mac\\n')\nWork", "added or removed"),
            ("$(printf '%%wait:other\\n')\nWork", "added or removed"),
            ("#three_phase(login)", "task_dispatch"),
            ("#fork_macro", "task_dispatch"),
            ("%if::\n```bash\nexit 1\n```\nFix it.", "%if::"),
            ('%proc(bash="echo hi")', "%proc"),
            ("%proc::\n```bash\necho hi\n```", "%proc"),
        ],
    )
    def test_cli_refuses_rejected_blocks_before_any_mutation(
        project_dir: Path,
        monkeypatch: pytest.MonkeyPatch,
        block: str,
        message: str,
    ) -> None:
        monkeypatch.setenv("SASE_PROMPT_AUTHORSHIP", "human")
        monkeypatch.setattr(
            "sase.bead.cli_work_task.resolve_task_vcs_launch_context",
            lambda: _vcs("sase"),
        )
        called: list[str] = []
        monkeypatch.setattr(
            "sase.bead.cli_work_task.confirm_cleanup",
            lambda *_a, **_k: called.append("cleanup") or True,
        )
        monkeypatch.setattr(
            "sase.bead.cli_work_task.checkpoint_task_work_launch",
            lambda *_a, **_k: called.append("checkpoint"),
        )
        monkeypatch.setattr(
            "sase.bead.cli_work_task.launch_bead_work_agents",
            lambda *_a, **_k: called.append("launch") or [FakeLaunchResult()],
        )
    
        with BeadProject(project_dir) as proj:
            created = proj.create(
                "Bob task",
                IssueType.TASK,
                task_type="bob",
                size=PhaseSize.MEDIUM,
                task_type_fields={"sase_block": block},
            )
            proj.update(created.id, status=Status.READY.value)
            task_id = created.id
        # Seed an orphan meta so any pre-compile cleanup would invoke confirm_cleanup.
        write_orphan_meta(Path.home(), task_id)
    
        with BeadProject(project_dir) as proj:
>           with pytest.raises(TaskBeadWorkError, match=message):
                 ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
E           AssertionError: Regex pattern did not match.
E             Expected regex: 'added or removed'
E             Actual message: 'Invalid SASE block for task test_cli_refuses_rejected_bloc0-1: [unsupported_dispatch_directive] Remove `%dispatch` to run locally or use `sase run` for remote launches.'

/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_24/tests/test_bead/test_work_sase_block_cli.py:80: AssertionError
_ test_cli_refuses_rejected_blocks_before_any_mutation[$(printf '%%dispatch:mac\\n')\nWork-added or removed] _
[gw3] linux -- Python 3.14.7 /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_24/.venv/bin/python

project_dir = PosixPath('/var/tmp/sase-f777dba6/pytest-of-bryan/pytest-0/popen-gw3/test_cli_refuses_rejected_bloc1')
monkeypatch = <_pytest.monkeypatch.MonkeyPatch object at 0x7fafe0fea740>
block = "$(printf '%%dispatch:mac\\n')\nWork", message = 'added or removed'

    @pytest.mark.parametrize(
        ("block", "message"),
        [
            ("#bd/work_task: other-99", "conflicts with task"),
            ("#note:: Review this\n%wait:other", "move it before the call"),
            ("{% set v = '%dispatch:mac' %}\n{{ v }}\nWork", "added or removed"),
            ("Work\n{{ '%wait:other' }}", "added or removed"),
            ("$(printf '%%dispatch:mac\\n')\nWork", "added or removed"),
            ("$(printf '%%wait:other\\n')\nWork", "added or removed"),
            ("#three_phase(login)", "task_dispatch"),
            ("#fork_macro", "task_dispatch"),
            ("%if::\n```bash\nexit 1\n```\nFix it.", "%if::"),
            ('%proc(bash="echo hi")', "%proc"),
            ("%proc::\n```bash\necho hi\n```", "%proc"),
        ],
    )
    def test_cli_refuses_rejected_blocks_before_any_mutation(
        project_dir: Path,
        monkeypatch: pytest.MonkeyPatch,
        block: str,
        message: str,
    ) -> None:
        monkeypatch.setenv("SASE_PROMPT_AUTHORSHIP", "human")
        monkeypatch.setattr(
            "sase.bead.cli_work_task.resolve_task_vcs_launch_context",
            lambda: _vcs("sase"),
        )
        called: list[str] = []
        monkeypatch.setattr(
            "sase.bead.cli_work_task.confirm_cleanup",
            lambda *_a, **_k: called.append("cleanup") or True,
        )
        monkeypatch.setattr(
            "sase.bead.cli_work_task.checkpoint_task_work_launch",
            lambda *_a, **_k: called.append("checkpoint"),
        )
        monkeypatch.setattr(
            "sase.bead.cli_work_task.launch_bead_work_agents",
            lambda *_a, **_k: called.append("launch") or [FakeLaunchResult()],
        )
    
        with BeadProject(project_dir) as proj:
            created = proj.create(
                "Bob task",
                IssueType.TASK,
                task_type="bob",
                size=PhaseSize.MEDIUM,
                task_type_fields={"sase_block": block},
            )
            proj.update(created.id, status=Status.READY.value)
            task_id = created.id
        # Seed an orphan meta so any pre-compile cleanup would invoke confirm_cleanup.
        write_orphan_meta(Path.home(), task_id)
    
        with BeadProject(project_dir) as proj:
>           with pytest.raises(TaskBeadWorkError, match=message):
                 ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
E           AssertionError: Regex pattern did not match.
E             Expected regex: 'added or removed'
E             Actual message: 'Invalid SASE block for task test_cli_refuses_rejected_bloc1-1: [unsupported_dispatch_directive] Remove `%dispatch` to run locally or use `sase run` for remote launches.'

/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_24/tests/test_bead/test_work_sase_block_cli.py:80: AssertionError
_ test_action_line_after_a_payload_follows_the_existing_conflict_rules[#deep_dive:: Frame text\n%dispatch:mac-%dispatch cannot be combined] _
[gw3] linux -- Python 3.14.7 /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_24/.venv/bin/python

install_swarm = <function install_swarm_fixture.<locals>._install at 0x7fafce6a7ed0>
block = '#deep_dive:: Frame text\n%dispatch:mac'
message = '%dispatch cannot be combined'

    @pytest.mark.parametrize(
        ("block", "message"),
        [
            ("#deep_dive:: Frame text\n#plan", "plan=true"),
            ("#deep_dive: Frame text\n#plan", "plan=true"),
            ("#deep_dive:: Frame text\n%dispatch:mac", "%dispatch cannot be combined"),
            ("#deep_dive:: Frame text\n%q:1", "Duplicate %queue capacity"),
            ("#deep_dive:: Frame text\n%id(!mine)", "reserved"),
        ],
    )
    def test_action_line_after_a_payload_follows_the_existing_conflict_rules(
        install_swarm: Callable[[Macro], None], block: str, message: str
    ) -> None:
>       with pytest.raises(SaseBlockCompileError, match=message):
             ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
E       AssertionError: Regex pattern did not match.
E         Expected regex: '%dispatch cannot be combined'
E         Actual message: 'Invalid SASE block for task sase-7.2: [unsupported_dispatch_directive] Remove `%dispatch` to run locally or use `sase run` for remote launches.'

tests/test_bead/test_work_sase_swarm.py:264: AssertionError
_ test_action_line_after_a_payload_follows_the_existing_conflict_rules[#deep_dive:: Frame text\n%id(!mine)-reserved] _
[gw3] linux -- Python 3.14.7 /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_24/.venv/bin/python

install_swarm = <function install_swarm_fixture.<locals>._install at 0x7fafce6a71c0>
block = '#deep_dive:: Frame text\n%id(!mine)', message = 'reserved'

    @pytest.mark.parametrize(
        ("block", "message"),
        [
            ("#deep_dive:: Frame text\n#plan", "plan=true"),
            ("#deep_dive: Frame text\n#plan", "plan=true"),
            ("#deep_dive:: Frame text\n%dispatch:mac", "%dispatch cannot be combined"),
            ("#deep_dive:: Frame text\n%q:1", "Duplicate %queue capacity"),
            ("#deep_dive:: Frame text\n%id(!mine)", "reserved"),
        ],
    )
    def test_action_line_after_a_payload_follows_the_existing_conflict_rules(
        install_swarm: Callable[[Macro], None], block: str, message: str
    ) -> None:
>       with pytest.raises(SaseBlockCompileError, match=message):
             ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
E       AssertionError: Regex pattern did not match.
E         Expected regex: 'reserved'
E         Actual message: 'Invalid SASE block for task sase-7.2: [user_identity_directive] SASE manages agent identities. Remove identity directives from the SASE block.'

tests/test_bead/test_work_sase_swarm.py:264: AssertionError
_ test_conflicting_blocks_are_diagnosed_before_launch[%id(!mine)\n#deep_dive-reserved] _
[gw3] linux -- Python 3.14.7 /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_24/.venv/bin/python

install_swarm = <function install_swarm_fixture.<locals>._install at 0x7fafccb3b5e0>
block = '%id(!mine)\n#deep_dive', message = 'reserved'

    @pytest.mark.parametrize(
        ("block", "message"),
        [
            ("#deep_dive\n#plan", "plan=true"),
            ("#deep_dive\n#bd/work_task:{{ bead_id }}", "worker"),
            ("%id(!mine)\n#deep_dive", "reserved"),
            ("#deep_dive\n---\nother", "fan-out"),
            ("%alt(%m:@small | %m:@large)\n#deep_dive", "alternation|fan-out"),
            ("#deep_dive(plan={{ maybe }})", "unresolvable"),
            ("#deep_dive\n#deep_dive", "declared swarms"),
            ("%m:@large\n#deep_dive", "no longer supported"),
            ("%dispatch:mac\n#deep_dive", "%dispatch cannot be combined"),
            ("+other\n#deep_dive", "project"),
        ],
    )
    def test_conflicting_blocks_are_diagnosed_before_launch(
        install_swarm: Callable[[Macro], None], block: str, message: str
    ) -> None:
>       with pytest.raises(SaseBlockCompileError, match=message):
             ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
E       AssertionError: Regex pattern did not match.
E         Expected regex: 'reserved'
E         Actual message: 'Invalid SASE block for task sase-7.2: [user_identity_directive] SASE manages agent identities. Remove identity directives from the SASE block.'

tests/test_bead/test_work_sase_swarm.py:362: AssertionError
_ test_conflicting_blocks_are_diagnosed_before_launch[#deep_dive\n#deep_dive-declared swarms] _
[gw3] linux -- Python 3.14.7 /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_24/.venv/bin/python

install_swarm = <function install_swarm_fixture.<locals>._install at 0x7fafccb3b8a0>
block = '#deep_dive\n#deep_dive', message = 'declared swarms'

    @pytest.mark.parametrize(
        ("block", "message"),
        [
            ("#deep_dive\n#plan", "plan=true"),
            ("#deep_dive\n#bd/work_task:{{ bead_id }}", "worker"),
            ("%id(!mine)\n#deep_dive", "reserved"),
            ("#deep_dive\n---\nother", "fan-out"),
            ("%alt(%m:@small | %m:@large)\n#deep_dive", "alternation|fan-out"),
            ("#deep_dive(plan={{ maybe }})", "unresolvable"),
            ("#deep_dive\n#deep_dive", "declared swarms"),
            ("%m:@large\n#deep_dive", "no longer supported"),
            ("%dispatch:mac\n#deep_dive", "%dispatch cannot be combined"),
            ("+other\n#deep_dive", "project"),
        ],
    )
    def test_conflicting_blocks_are_diagnosed_before_launch(
        install_swarm: Callable[[Macro], None], block: str, message: str
    ) -> None:
>       with pytest.raises(SaseBlockCompileError, match=message):
             ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
E       AssertionError: Regex pattern did not match.
E         Expected regex: 'declared swarms'
E         Actual message: 'Invalid SASE block for task sase-7.2: [competing_workers] A declared swarm already has an owner. Run it in its own SASE block.'

tests/test_bead/test_work_sase_swarm.py:362: AssertionError
_ test_conflicting_blocks_are_diagnosed_before_launch[%dispatch:mac\n#deep_dive-%dispatch cannot be combined] _
[gw3] linux -- Python 3.14.7 /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_24/.venv/bin/python

install_swarm = <function install_swarm_fixture.<locals>._install at 0x7fafccb3bc10>
block = '%dispatch:mac\n#deep_dive', message = '%dispatch cannot be combined'

    @pytest.mark.parametrize(
        ("block", "message"),
        [
            ("#deep_dive\n#plan", "plan=true"),
            ("#deep_dive\n#bd/work_task:{{ bead_id }}", "worker"),
            ("%id(!mine)\n#deep_dive", "reserved"),
            ("#deep_dive\n---\nother", "fan-out"),
            ("%alt(%m:@small | %m:@large)\n#deep_dive", "alternation|fan-out"),
            ("#deep_dive(plan={{ maybe }})", "unresolvable"),
            ("#deep_dive\n#deep_dive", "declared swarms"),
            ("%m:@large\n#deep_dive", "no longer supported"),
            ("%dispatch:mac\n#deep_dive", "%dispatch cannot be combined"),
            ("+other\n#deep_dive", "project"),
        ],
    )
    def test_conflicting_blocks_are_diagnosed_before_launch(
        install_swarm: Callable[[Macro], None], block: str, message: str
    ) -> None:
>       with pytest.raises(SaseBlockCompileError, match=message):
             ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
E       AssertionError: Regex pattern did not match.
E         Expected regex: '%dispatch cannot be combined'
E         Actual message: 'Invalid SASE block for task sase-7.2: [unsupported_dispatch_directive] Remove `%dispatch` to run locally or use `sase run` for remote launches.'

tests/test_bead/test_work_sase_swarm.py:362: AssertionError
________________________ test_member_slot_gives_members ________________________
[gw2] linux -- Python 3.14.7 /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_24/.venv/bin/python

    async def test_member_slot_gives_members() -> None:
        result = build_jinja_completion_result("{{ wait.", len("{{ wait."), PROMPT_SCOPE)
    
        assert result is not None
        assert result.slot == "member"
>       assert [candidate.name for candidate in result.candidates] == [
            "chats",
            "artifacts",
        ]
E       AssertionError: assert ['chats', 'ar...s', 'results'] == ['chats', 'artifacts']
E         
E         Left contains one more item: 'results'
E         Use -v to get more diff

tests/ace/tui/widgets/test_prompt_jinja_menu.py:186: AssertionError
=============================== warnings summary ===============================
.venv/lib/python3.14/site-packages/_pytest/config/__init__.py:885
.venv/lib/python3.14/site-packages/_pytest/config/__init__.py:885
.venv/lib/python3.14/site-packages/_pytest/config/__init__.py:885
.venv/lib/python3.14/site-packages/_pytest/config/__init__.py:885
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_24/.venv/lib/python3.14/site-packages/_pytest/config/__init__.py:885: PytestAssertRewriteWarning: Module already imported so cannot be rewritten; tests.ace.tui._bench_tui_jk_helpers
    self.import_plugin(import_spec)

tests/ace/tui/test_agent_archive_column_actions_interaction.py::test_J_and_K_switch_pulse_and_list_focus_without_moving_the_inbox
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_24/tests/ace/tui/_agent_archive_column_helpers.py:78: RuntimeWarning: coroutine 'AgentMetadataPagerMixin._open_agent_metadata_pager' was never awaited
    by_container.setdefault(row["container_key"], []).append(row)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/ace/tui/test_agent_bulk_kill_edit.py::test_bulk_waiting_agents_mount_forced_artifact_prompts
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_24/.venv/lib/python3.14/site-packages/textual/dom.py:1192: RuntimeWarning: coroutine 'open_archive_chooser.<locals>._hydrate_and_present' was never awaited
    for node in reversed(self.ancestors_with_self):
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_queue_role_weight_turns.py::test_the_loop_admits_a_turn_before_its_provider_runs[admitted]
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_24/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_queue_role_weight_turns.py::test_the_loop_admits_a_turn_before_its_provider_runs[admitted] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_24' to '<deleted>'; restored it.
    next(it)

tests/test_queue_role_weight_turns.py::test_the_loop_admits_a_turn_before_its_provider_runs[killed]
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_24/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_queue_role_weight_turns.py::test_the_loop_admits_a_turn_before_its_provider_runs[killed] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_24' to '<deleted>'; restored it.
    next(it)

tests/test_queue_role_weight_turns.py::test_the_loop_admits_a_turn_before_its_provider_runs[canceled]
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_24/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_queue_role_weight_turns.py::test_the_loop_admits_a_turn_before_its_provider_runs[canceled] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_24' to '<deleted>'; restored it.
    next(it)

tests/test_run_agent_runner_bootstrap_errors.py::test_preprocessing_failure_records_failed_done_and_finalizes
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_24/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_run_agent_runner_bootstrap_errors.py::test_preprocessing_failure_records_failed_done_and_finalizes changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_24' to '<deleted>'; restored it.
    next(it)

tests/test_run_agent_runner_bootstrap_errors.py::test_refreshed_bootstrap_preserves_phase_launch_metadata
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_24/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_run_agent_runner_bootstrap_errors.py::test_refreshed_bootstrap_preserves_phase_launch_metadata changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_24' to '<deleted>'; restored it.
    next(it)

tests/test_run_agent_runner_bootstrap_errors.py::test_user_kill_during_bootstrap_preserves_exit_and_skips_error_recording
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_24/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_run_agent_runner_bootstrap_errors.py::test_user_kill_during_bootstrap_preserves_exit_and_skips_error_recording changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_24' to '<deleted>'; restored it.
    next(it)

tests/test_staged_reconcile_crashes.py::test_gate_publication_survives_process_death_before_outer_receipt
tests/test_staged_reconcile_crashes.py::test_monitor_submit_survives_process_death_and_scheduler_reuses_proc
tests/test_axe_chop_bead_task_triage_admission_resume.py::test_kill_during_lease_preparation_ends_with_one_proc[job]
tests/test_axe_chop_bead_task_triage_admission_resume.py::test_kill_during_lease_preparation_ends_with_one_proc[triage]
tests/test_axe_chop_bead_task_triage_admission_resume.py::test_kill_just_after_the_marker_never_submits_again
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/multiprocessing/popen_fork.py:76: DeprecationWarning: This process (pid=672894) is multi-threaded, use of fork() may lead to deadlocks in the child.
    self.pid = os.fork()

tests/test_bead_cancel_boot.py::test_a_cancel_after_the_dispatch_stops_the_runner_at_boot
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_24/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_bead_cancel_boot.py::test_a_cancel_after_the_dispatch_stops_the_runner_at_boot changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_24' to '<deleted>'; restored it.
    next(it)

tests/test_bead_cancel_boot.py::test_a_person_may_launch_on_a_canceled_bead_again
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_24/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_bead_cancel_boot.py::test_a_person_may_launch_on_a_canceled_bead_again changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_24' to '<deleted>'; restored it.
    next(it)

tests/test_bead_cancel_boot.py::test_a_cancel_during_an_automatic_recovery_stops_it_at_boot
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_24/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_bead_cancel_boot.py::test_a_cancel_during_an_automatic_recovery_stops_it_at_boot changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_24' to '<deleted>'; restored it.
    next(it)

tests/test_bead_cancel_boot.py::test_a_recovery_that_a_person_asks_for_runs_after_the_cancel
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_24/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_bead_cancel_boot.py::test_a_recovery_that_a_person_asks_for_runs_after_the_cancel changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_24' to '<deleted>'; restored it.
    next(it)

tests/test_bead_cancel_runner.py::test_canceling_an_epic_wakes_none_of_its_waiting_agents
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_24/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_bead_cancel_runner.py::test_canceling_an_epic_wakes_none_of_its_waiting_agents changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_24' to '<deleted>'; restored it.
    next(it)

tests/test_bead_cancel_runner.py::test_a_cancel_in_the_runner_queue_stops_the_start
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_24/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_bead_cancel_runner.py::test_a_cancel_in_the_runner_queue_stops_the_start changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_24' to '<deleted>'; restored it.
    next(it)

tests/test_bead_cancel_runner.py::test_a_waiter_on_another_bead_still_starts
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_24/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_bead_cancel_runner.py::test_a_waiter_on_another_bead_still_starts changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_24' to '<deleted>'; restored it.
    next(it)

tests/test_bead_cancel_runner.py::test_a_provider_error_is_not_retried[before the wait]
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_24/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_bead_cancel_runner.py::test_a_provider_error_is_not_retried[before the wait] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_24' to '<deleted>'; restored it.
    next(it)

tests/test_bead_cancel_runner.py::test_a_provider_error_is_not_retried[during the wait]
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_24/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_bead_cancel_runner.py::test_a_provider_error_is_not_retried[during the wait] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_24' to '<deleted>'; restored it.
    next(it)

tests/test_bead_cancel_runner.py::test_a_provider_error_is_not_retried[fallback]
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_24/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_bead_cancel_runner.py::test_a_provider_error_is_not_retried[fallback] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_24' to '<deleted>'; restored it.
    next(it)

tests/test_bead_stop_finish.py::test_a_killed_runner_says_whether_the_cancel_stopped_it[at work-True]
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_24/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_bead_stop_finish.py::test_a_killed_runner_says_whether_the_cancel_stopped_it[at work-True] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_24' to '<deleted>'; restored it.
    next(it)

tests/test_bead_stop_finish.py::test_a_killed_runner_says_whether_the_cancel_stopped_it[at work-False]
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_24/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_bead_stop_finish.py::test_a_killed_runner_says_whether_the_cancel_stopped_it[at work-False] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_24' to '<deleted>'; restored it.
    next(it)

tests/test_bead_stop_finish.py::test_a_killed_runner_says_whether_the_cancel_stopped_it[waiting to retry-True]
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_24/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_bead_stop_finish.py::test_a_killed_runner_says_whether_the_cancel_stopped_it[waiting to retry-True] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_24' to '<deleted>'; restored it.
    next(it)

tests/test_bead_stop_finish.py::test_a_killed_runner_says_whether_the_cancel_stopped_it[waiting to retry-False]
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_24/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_bead_stop_finish.py::test_a_killed_runner_says_whether_the_cancel_stopped_it[waiting to retry-False] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_24' to '<deleted>'; restored it.
    next(it)

tests/ace/tui/test_dismissed_index_startup_sync.py::test_start_post_mount_background_loads_schedules_dismissed_sync_once
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_24/src/sase/ace/tui/actions/_launchable_mru.py:308: RuntimeWarning: coroutine 'Timer._run_timer' was never awaited
    log.debug("Launchable MRU tick not armed", exc_info=True)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/ace/tui/test_launchable_mru.py::test_launch_marks_pending_synchronously
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_24/src/sase/ace/tui/actions/agent_workflow/_launch_submit_helpers.py:161: RuntimeWarning: coroutine 'schedule_submit_time_vcs_replay.<locals>.record_off_thread' was never awaited
    task = spawn_pump_free_task(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_agent_auto_restart_readopt_e2e.py::test_a_torn_monitor_handoff_starts_again_by_itself[0-settled_ok-False]
tests/test_agent_auto_restart_readopt_e2e.py::test_a_torn_monitor_handoff_starts_again_by_itself[0-settled_ok-True]
tests/test_agent_auto_restart_readopt_e2e.py::test_a_torn_monitor_handoff_starts_again_by_itself[7-settled_failed-False]
tests/test_agent_auto_restart_readopt_e2e.py::test_a_torn_monitor_handoff_starts_again_by_itself[7-settled_failed-True]
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/multiprocessing/popen_fork.py:76: DeprecationWarning: This process (pid=672907) is multi-threaded, use of fork() may lead to deadlocks in the child.
    self.pid = os.fork()

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
============================= slowest 20 durations =============================
62.24s call     tests/test_launch_request_staging.py::test_typed_plan_and_continuation_survive_adoption
37.42s setup    tests/test_agent_artifact_marker_mutation_audit.py::test_tracked_marker_mutation_sites_are_reviewed
30.34s call     tests/test_project_display_presentation_audit.py::test_display_fallback_exemptions_name_existing_sites_and_rationales
27.95s call     tests/test_project_display_presentation_audit.py::test_project_display_name_fallback_lives_only_in_chokepoint
26.74s call     tests/pager/test_rendered_link_contract.py::test_kitchen_follow_copy_edit_and_media_for_each_supported_action
22.79s call     tests/test_ace_testing.py::test_ace_page_real_startup_update_status_is_hermetic
21.45s call     tests/test_ace_testing.py::test_ace_page_real_startup_preserves_caller_update_status_fake
20.38s call     tests/ace/tui/test_agents_bead_note_key.py::test_the_key_saves_a_note_on_the_selected_rows_bead
19.82s call     tests/test_patch_stitch_terminology_audit.py::test_real_repositories_keep_required_retained_categories
19.11s call     tests/ace/tui/test_agents_filter_bar_session.py::test_circumflex_history_replaces_the_live_edit_while_the_bar_is_open
16.11s call     tests/ace/tui/test_bead_note_flow.py::test_notes_sent_while_one_saves_are_stored_in_the_order_sent
15.50s call     tests/test_sdd_commit.py::test_commit_sdd_files_removes_persistent_index_lock_after_retry_exhausted
14.64s call     tests/ace/tui/test_artifacts_scaffold.py::test_number_keys_jump_artifacts_without_entering_from_other_tabs
13.20s call     tests/test_bead/test_epic_launch_collision_chain.py::test_three_clone_epic_launch_collision_chain[published-recreation-relocates]
12.09s call     tests/test_project_display_presentation_audit.py::test_path_label_exemptions_name_existing_sites_and_rationales
11.43s call     tests/test_timezone_display_guard.py::test_no_system_clock_display_sites
11.23s call     tests/ace/tui/test_bead_note_flow.py::test_a_failed_save_reopens_with_the_text_the_error_and_the_choice
11.21s call     tests/ace/tui/test_agents_filter_bar_session.py::test_explicit_empty_filter_commit_restores_unfiltered_view
10.92s call     tests/ace/tui/test_agents_filter_bar_session.py::test_filter_commit_persists_and_restores_in_fresh_session
10.86s call     tests/test_macro_terminology.py::test_macro_imports_avoid_xprompt_modules
=========================== short test summary info ============================
FAILED tests/test_bead/test_work_sase_block.py::test_launch_controls_and_trailing_prose_survive_unchanged_and_in_order
FAILED tests/test_bead/test_work_sase_block.py::test_rendering_cannot_add_or_remove_launch_controls[{% set v = '%dispatch:mac' %}\n{{ v }}\nWork-%dispatch]
FAILED tests/test_bead/test_work_sase_block.py::test_rendering_cannot_add_or_remove_launch_controls[$(printf '%%dispatch:mac\\n')\nWork-%dispatch]
FAILED tests/test_bead/test_work_sase_block_cli.py::test_cli_refuses_rejected_blocks_before_any_mutation[{% set v = '%dispatch:mac' %}\n{{ v }}\nWork-added or removed]
FAILED tests/test_bead/test_work_sase_block_cli.py::test_cli_refuses_rejected_blocks_before_any_mutation[$(printf '%%dispatch:mac\\n')\nWork-added or removed]
FAILED tests/test_bead/test_work_sase_swarm.py::test_action_line_after_a_payload_follows_the_existing_conflict_rules[#deep_dive:: Frame text\n%dispatch:mac-%dispatch cannot be combined]
FAILED tests/test_bead/test_work_sase_swarm.py::test_action_line_after_a_payload_follows_the_existing_conflict_rules[#deep_dive:: Frame text\n%id(!mine)-reserved]
FAILED tests/test_bead/test_work_sase_swarm.py::test_conflicting_blocks_are_diagnosed_before_launch[%id(!mine)\n#deep_dive-reserved]
FAILED tests/test_bead/test_work_sase_swarm.py::test_conflicting_blocks_are_diagnosed_before_launch[#deep_dive\n#deep_dive-declared swarms]
FAILED tests/test_bead/test_work_sase_swarm.py::test_conflicting_blocks_are_diagnosed_before_launch[%dispatch:mac\n#deep_dive-%dispatch cannot be combined]
FAILED tests/ace/tui/widgets/test_prompt_jinja_menu.py::test_member_slot_gives_members
==== 11 failed, 15656 passed, 13 skipped, 37 warnings in 1446.49s (0:24:06) ====
error: recipe `test-scoped` failed on line 776 with exit code 1
scoped: selected 1232 of 6684 test files (18.4%; rules: context-baseline-stale, context-selection, contract-set-always, marker-audit, no-baseline-depth-boost, serial-budget-exceeded); contexts baseline stale; est 4588s/444s; gear 4 workers
✗ 1 stage(s) failed; continued past them (first exit 1)
error: recipe `check` failed on line 1066 with exit code 1
failed  exit=1  duration=2011391ms
unattrib  28.7s
triage test (scoped): 3 KNOWN continued
KNOWN test (scoped): FAILED tests/test_bead/test_work_sase_swarm.py::test_conflicting_blocks_are_diagnosed_before_launch[%id(!mine)\n#deep_dive-reserved] — witness 3742e6b01b7bcea1ea3b3c18b4f9b8fe; no owner
KNOWN test (scoped): FAILED tests/test_bead/test_work_sase_block.py::test_launch_controls_and_trailing_prose_survive_unchanged_and_in_order — witness 3742e6b01b7bcea1ea3b3c18b4f9b8fe; no owner
KNOWN test (scoped): FAILED tests/ace/tui/widgets/test_prompt_jinja_menu.py::test_member_slot_gives_members — witness 6e8042a2b406d5eb5074c166b7bd46a2; no owner
verdict: no_new_failures — 3 KNOWN; exit 1

