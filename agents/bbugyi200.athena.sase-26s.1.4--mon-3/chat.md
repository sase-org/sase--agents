# Chat History - ace-run (sase-26s.1.4--mon-3)

- **TIMESTAMP:** 2026-12-28 21:31:21 EST
- **MODEL:** agy/gemini-4-neon-xhigh
- **AGENT:** sase-26s.1.4--mon-3

## Prompt

sase monitor start --command 'just check' --reason 'Verify docs/contribute/perf-runbook.md with sase-bob open before host completion of sase-26s.1.4'

## Response

sase tool run f8ddc625a1f6c2bd7b06cd7d7afc242a
sase: waiting for a check slot (limit 2: 2 running, 2 ahead)
sase: waiting for a check slot (limit 2: 1 running, 2 ahead)
sase: waiting for a check slot (limit 2: 2 running, 1 ahead)
sase: waiting for a check slot (limit 2: 1 running, 1 ahead)
sase: waiting for a check slot (limit 2: 2 running, 0 ahead)
sase: check slot granted after 33m 46s
[setup] fast-forwarded /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/sase/repos/linked/sase-core to origin/master
[validate_sase_core_rs_version] sase-core checkout is ahead of sase's compatibility window: source version 0.47.4 from /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/sase/repos/linked/sase-core/Cargo.toml does not satisfy `sase`'s `sase-core-rs==0.44.2` dependency in pyproject.toml. No action is needed: editable installs build from the checkout regardless, and `tools/ratchet_core_pin` moves the published pin on the release branch at release time.
[core-source] linked sase-core source changed since the extension was built; flagging an extension rebuild.
[setup] Note: the sase-core checkout is ahead of the published sase-core-rs pin in pyproject.toml; dev installs build from /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/sase/repos/linked/sase-core regardless. This is normal — the release-branch reconciler ratchets the published pin at release time, so no action is needed here.
[setup] Rebuilding sase_core_rs: linked sase-core source changed since the extension was built.
# Refuse a checkout whose HEAD lacks sase-core-revision.txt (the CI pin);
# the published-pin check below guards a different, older floor.
[validate_sase_core_rs_version] sase-core checkout is ahead of sase's compatibility window: source version 0.47.4 from /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/sase/repos/linked/sase-core/Cargo.toml does not satisfy `sase`'s `sase-core-rs==0.44.2` dependency in pyproject.toml. No action is needed: editable installs build from the checkout regardless, and `tools/ratchet_core_pin` moves the published pin on the release branch at release time.
[rust-install] Note: the sase-core checkout is ahead of the published sase-core-rs pin in pyproject.toml; dev builds from /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/sase/repos/linked/sase-core ignore it. This is normal — the release-branch reconciler ratchets the published pin at release time, so no action is needed here.
# Harden cargo crate downloads against transient crates.io flakiness.
# CI has hit `curl ... [16] Error in the HTTP2 framing layer` while
# maturin's `cargo metadata` fetches deps; disabling HTTP/2 multiplexing
# and raising the retry count makes the download resilient. Both are
# overridable from the environment.
# Capture the source identity after the checkout refresh above and before
# the build below. It is written to the venv only after a successful
# install (wheel-cache hit or source build alike), so an edit made
# during the build still reads as stale on the next check.
[rust-install] Installing cached sase_core_rs wheel from /home/bryan/.sase/cache/sase-core-artifacts/fbb8395714c8adf53bade0caf6ccfc24ef987ddb49fdda0eb86a9652a04e1c27/sase_core_rs-0.47.4-cp312-abi3-manylinux_2_39_x86_64.whl.
Resolved 1 package in 1ms
Prepared 1 package in 0.20ms
Uninstalled 1 package in 1ms
Installed 1 package in 17ms
 - sase-core-rs==0.47.4 (from file:///home/bryan/.sase/cache/sase-core-artifacts/7e5e11c0ddbd68eb4e925d2949e4c419cb9955c45681ce2c9c942b64dca938a7/sase_core_rs-0.47.4-cp312-abi3-manylinux_2_39_x86_64.whl)
 + sase-core-rs==0.47.4 (from file:///home/bryan/.sase/cache/sase-core-artifacts/fbb8395714c8adf53bade0caf6ccfc24ef987ddb49fdda0eb86a9652a04e1c27/sase_core_rs-0.47.4-cp312-abi3-manylinux_2_39_x86_64.whl)
# Keep the LSP server in lockstep with the extension: both are built
# from the same sase-core checkout, and the ACE/LSP parity tests
# compare their directive contracts.
[rust-lsp-install] Installing cached LSP binary from /home/bryan/.sase/cache/sase-core-artifacts/f3aa50e07800e6a4b02fdf9142299d4b917d3662d17557f826b407661006935a/sase-macro-lsp.
[rust-lsp-install] installed /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/.venv/bin/sase-macro-lsp
.venv/bin/python tools/setup_required_plugins
[setup] Installing required plugin sase-github>=0.2.5.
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
[core-floor-probe] blocked_unpublished: sase-core-rs==0.44.2 is missing 163 capability(s), and at least one has no containing sase-core release tag yet.
[core-floor-probe] agent_artifact_list_wire_schema_version: first appears in sase-core 8cedd45 (feat: add compact agent-list wire contracts and PyO3 bindings); release v0.45.0 contains it.
[core-floor-probe] agent_hijack_decide: first appears in sase-core 9940715 (feat(agent-hijack): add eligibility v2 wire, occupant selection, stop_blocked ledger); release v0.45.0 contains it.
[core-floor-probe] agent_hijack_eligibility_wire_schema_version: first appears in sase-core 9940715 (feat(agent-hijack): add eligibility v2 wire, occupant selection, stop_blocked ledger); release v0.45.0 contains it.
[core-floor-probe] agent_hijack_latch_observe: first appears in sase-core e9b1cf0 (feat(agent-hijack): add latch ledger policy and bindings); release v0.45.0 contains it.
[core-floor-probe] agent_hijack_latch_wire_schema_version: first appears in sase-core e9b1cf0 (feat(agent-hijack): add latch ledger policy and bindings); release v0.45.0 contains it.
[core-floor-probe] agent_hijack_provenance: first appears in sase-core d1ec1d4 (feat(agent-hijack): record whether a person or a restart holds a turn); no release tag contains it yet.
[core-floor-probe] agent_hijack_reboot_expiry: first appears in sase-core 1b483da (feat(machine-restart)!: bind continuation to a verified reboot hold); no release tag contains it yet.
[core-floor-probe] agent_hijack_reboot_pause: first appears in sase-core 1b483da (feat(machine-restart)!: bind continuation to a verified reboot hold); no release tag contains it yet.
[core-floor-probe] agent_hijack_select_occupant: first appears in sase-core 9940715 (feat(agent-hijack): add eligibility v2 wire, occupant selection, stop_blocked ledger); release v0.45.0 contains it.
[core-floor-probe] aggregate_agent_group_status: first appears in sase-core a6d7a30 (feat(agent-archive): decide group status and clan source member); release v0.47.1 contains it.
[core-floor-probe] analyze_sase_block: first appears in sase-core 7ec015d (feat(editor): add analyze_sase_block catalog resolver); release v0.46.14 contains it.
[core-floor-probe] append_notification_counts_with_options: first appears in sase-core 6524f37 (feat(notifications): store oversized payloads in sidecars); release v0.45.0 contains it.
[core-floor-probe] append_notification_with_options: first appears in sase-core 6524f37 (feat(notifications): store oversized payloads in sidecars); release v0.45.0 contains it.
[core-floor-probe] apply_chop_batch_transition: first appears in sase-core 6cd9a0c (feat(axe-chop): versioned crash-safe chop batch contract); release v0.45.0 contains it.
[core-floor-probe] apply_escalation_incident_transition: first appears in sase-core fae916f (feat(escalation-incident): add incident transitions and strand eligibility); release v0.46.5 contains it.
[core-floor-probe] apply_snipstop_delete: first appears in sase-core 1a74b02 (feat(snippets): embed pinned snipstop-core engine); release v0.46.10 contains it.
[core-floor-probe] apply_snipstop_move: first appears in sase-core 1a74b02 (feat(snippets): embed pinned snipstop-core engine); release v0.46.10 contains it.
[core-floor-probe] apply_snipstop_upsert: first appears in sase-core 1a74b02 (feat(snippets): embed pinned snipstop-core engine); release v0.46.10 contains it.
[core-floor-probe] approved_launch_evaluate_admission: first appears in sase-core 920041f (feat(bead): add approved-launch journal and evaluator); release v0.46.8 contains it.
[core-floor-probe] approved_launch_grant: first appears in sase-core 920041f (feat(bead): add approved-launch journal and evaluator); release v0.46.8 contains it.
[core-floor-probe] approved_launch_mark_launched: first appears in sase-core 920041f (feat(bead): add approved-launch journal and evaluator); release v0.46.8 contains it.
[core-floor-probe] approved_launch_mark_submitted: first appears in sase-core 920041f (feat(bead): add approved-launch journal and evaluator); release v0.46.8 contains it.
[core-floor-probe] approved_launch_mark_submitting: first appears in sase-core 60b9df0 (feat(approved-launch): record submit progress and admit resumable reservations); release v0.47.0 contains it.
[core-floor-probe] approved_launch_pause: first appears in sase-core 920041f (feat(bead): add approved-launch journal and evaluator); release v0.46.8 contains it.
[core-floor-probe] approved_launch_release: first appears in sase-core 920041f (feat(bead): add approved-launch journal and evaluator); release v0.46.8 contains it.
[core-floor-probe] approved_launch_report_source: first appears in sase-core 920041f (feat(bead): add approved-launch journal and evaluator); release v0.46.8 contains it.
[core-floor-probe] approved_launch_reserve: first appears in sase-core 920041f (feat(bead): add approved-launch journal and evaluator); release v0.46.8 contains it.
[core-floor-probe] approved_launch_resume: first appears in sase-core 920041f (feat(bead): add approved-launch journal and evaluator); release v0.46.8 contains it.
[core-floor-probe] approved_launch_retire: first appears in sase-core 920041f (feat(bead): add approved-launch journal and evaluator); release v0.46.8 contains it.
[core-floor-probe] approved_launch_revoke: first appears in sase-core 920041f (feat(bead): add approved-launch journal and evaluator); release v0.46.8 contains it.
[core-floor-probe] approved_launch_status: first appears in sase-core 920041f (feat(bead): add approved-launch journal and evaluator); release v0.46.8 contains it.
[core-floor-probe] artifact_file_association_query: first appears in sase-core 19b89ac (feat(artifact-file): add targeted association query over JSONL index); release v0.45.0 contains it.
[core-floor-probe] artifact_file_association_query_wire_schema_version: first appears in sase-core 19b89ac (feat(artifact-file): add targeted association query over JSONL index); release v0.45.0 contains it.
[core-floor-probe] artifact_read_audit_query: first appears in sase-core 3992fce (feat(audit-query): query artifact-read audit logs); release v0.45.0 contains it.
[core-floor-probe] artifact_read_audit_query_wire_schema_version: first appears in sase-core 3992fce (feat(audit-query): query artifact-read audit logs); release v0.45.0 contains it.
[core-floor-probe] axe_error_wire_schema_version: first appears in sase-core 3a32a23 (feat(axe-error): add volatile-token normalizer and signature grouping); release v0.45.0 contains it.
[core-floor-probe] bead_active_blocker_ids: first appears in sase-core 3fb4d4f (feat(bead): expose active_blocker_ids through PyO3); release v0.46.8 contains it.
[core-floor-probe] bead_cancel_facts: first appears in sase-core d40e565 (feat(bead): decide which agents a canceled bead stops); release v0.47.1 contains it.
[core-floor-probe] bead_cancel_verdicts: first appears in sase-core d40e565 (feat(bead): decide which agents a canceled bead stops); release v0.47.1 contains it.
[core-floor-probe] bead_change_ledger_tracked_beads: first appears in sase-core e42b54b (feat(bead): record what each agent session has seen of a bead); release v0.47.0 contains it.
[core-floor-probe] bead_change_session_list: first appears in sase-core e42b54b (feat(bead): record what each agent session has seen of a bead); release v0.47.0 contains it.
[core-floor-probe] bead_change_session_read: first appears in sase-core e42b54b (feat(bead): record what each agent session has seen of a bead); release v0.47.0 contains it.
[core-floor-probe] bead_change_session_update: first appears in sase-core e42b54b (feat(bead): record what each agent session has seen of a bead); release v0.47.0 contains it.
[core-floor-probe] bead_change_signal_publish: first appears in sase-core e42b54b (feat(bead): record what each agent session has seen of a bead); release v0.47.0 contains it.
[core-floor-probe] bead_change_signal_read: first appears in sase-core e42b54b (feat(bead): record what each agent session has seen of a bead); release v0.47.0 contains it.
[core-floor-probe] bead_create_supports_initial_attachments: first appears in sase-core 2e0a4fa (feat(beads): support initial note attachments and trusted task-image imports); release v0.46.13 contains it.
[core-floor-probe] bead_create_wire_schema_version: first appears in sase-core 2e0a4fa (feat(beads): support initial note attachments and trusted task-image imports); release v0.46.13 contains it.
[core-floor-probe] bead_delivered_by: first appears in sase-core 37a8d4d (feat(bead): close the bead a run works on together with the run); no release tag contains it yet.
[core-floor-probe] bead_launch_close_events: first appears in sase-core d40e565 (feat(bead): decide which agents a canceled bead stops); release v0.47.1 contains it.
[core-floor-probe] bead_record_return: first appears in sase-core 6b72724 (feat(beads): add bead return record and close.require_evidence); release v0.46.8 contains it.
[core-floor-probe] bead_runs: first appears in sase-core 0e5a669 (feat(bead): enforce standing task and run lifecycles); no release tag contains it yet.
[core-floor-probe] bead_standing_pause: first appears in sase-core 0e5a669 (feat(bead): enforce standing task and run lifecycles); no release tag contains it yet.
[core-floor-probe] bead_standing_resume: first appears in sase-core 0e5a669 (feat(bead): enforce standing task and run lifecycles); no release tag contains it yet.
[core-floor-probe] bead_touch_member_query: first appears in sase-core 9f9341e (feat(bead): add member-targeted touch index query with streaming views fold); release v0.45.0 contains it.
[core-floor-probe] bead_touch_member_query_wire_schema_version: first appears in sase-core 9f9341e (feat(bead): add member-targeted touch index query with streaming views fold); release v0.45.0 contains it.
[core-floor-probe] bead_triage_owner_candidates: first appears in sase-core cb76eb2 (feat(bead): project triage owner candidates from the read model); release v0.45.0 contains it.
[core-floor-probe] bead_unread_changes: first appears in sase-core 05b7918 (feat(bead): record who made each change and report what is unread); release v0.47.0 contains it.
[core-floor-probe] bead_view_member_query: first appears in sase-core 9f9341e (feat(bead): add member-targeted touch index query with streaming views fold); release v0.45.0 contains it.
[core-floor-probe] capability_rank: first appears in sase-core 605d28a (feat(capability-rung): shared rung policy with typed floor decisions (fixes sase-1x3)); release v0.46.5 contains it.
[core-floor-probe] capability_rung_wire_schema_version: first appears in sase-core 605d28a (feat(capability-rung): shared rung policy with typed floor decisions (fixes sase-1x3)); release v0.46.5 contains it.
[core-floor-probe] changes_since: first appears in sase-core e6fec6a (feat(agent-scan): add content change cursor to artifact index); release v0.46.14 contains it.
[core-floor-probe] changes_since_wire_schema_version: first appears in sase-core e6fec6a (feat(agent-scan): add content change cursor to artifact index); release v0.46.14 contains it.
[core-floor-probe] check_automatic_project_add: first appears in sase-core 1803e80 (feat(project-onboarding): match configured projects and guard automatic adds); no release tag contains it yet.
[core-floor-probe] chop_batch_generation_matches: first appears in sase-core b1a0363 (feat(axe-chop): add clan-scoped generation match and cancelled settlement); release v0.45.0 contains it.
[core-floor-probe] compact_notification_store: first appears in sase-core 6524f37 (feat(notifications): store oversized payloads in sidecars); release v0.45.0 contains it.
[core-floor-probe] decide_axe_error_digest_standing: first appears in sase-core bee95f8 (feat(axe-error): add pure decide_axe_error_digest_standing decider); release v0.46.0 contains it.
[core-floor-probe] decide_clone_admission: first appears in sase-core 8263c2a (feat(git-object-sharing): add clone admission and lender safety policy); release v0.46.14 contains it.
[core-floor-probe] decide_git_mirror_eviction: first appears in sase-core b002857 (feat(git-object-sharing): key disposable mirrors and decide LRU eviction); release v0.46.14 contains it.
[core-floor-probe] decide_local_command_trust: first appears in sase-core e7647bf (feat(config): add digest-pinned local-command trust contract and bindings); release v0.45.0 contains it.
[core-floor-probe] decide_publication_standing: first appears in sase-core 3c3263f (feat(publication): add standing-alert decider with capped backoff); release v0.45.0 contains it.
[core-floor-probe] decide_standing_start: first appears in sase-core 6304777 (feat(axe-chop): validate standing job findings and decide run starts and verdicts); no release tag contains it yet.
[core-floor-probe] detect_question_copy_candidates: first appears in sase-core 8cb07c3 (feat(question-copy): add conservative text candidate detector); release v0.45.0 contains it.
[core-floor-probe] digest_local_commands: first appears in sase-core e7647bf (feat(config): add digest-pinned local-command trust contract and bindings); release v0.45.0 contains it.
[core-floor-probe] display_question_copy: first appears in sase-core 76638b5 (feat(questions): add question copy contracts); release v0.45.0 contains it.
[core-floor-probe] escalation_decision: first appears in sase-core 605d28a (feat(capability-rung): shared rung policy with typed floor decisions (fixes sase-1x3)); release v0.46.5 contains it.
[core-floor-probe] escalation_episode_budget: first appears in sase-core fae916f (feat(escalation-incident): add incident transitions and strand eligibility); release v0.46.5 contains it.
[core-floor-probe] escalation_episode_key: first appears in sase-core fae916f (feat(escalation-incident): add incident transitions and strand eligibility); release v0.46.5 contains it.
[core-floor-probe] escalation_incident_wire_schema_version: first appears in sase-core fae916f (feat(escalation-incident): add incident transitions and strand eligibility); release v0.46.5 contains it.
[core-floor-probe] evaluate_inactive_staged_handoff: first appears in sase-core 34461b7 (fix(staged-handoff): ignore inactive failed-origin ownership); release v0.45.1 contains it.
[core-floor-probe] evaluate_readopted_monitor_supersession: first appears in sase-core 31f25a4 (feat(staged-handoff): decide readopted monitor supersession); release v0.46.14 contains it.
[core-floor-probe] filter_trusted_local_layer: first appears in sase-core e7647bf (feat(config): add digest-pinned local-command trust contract and bindings); release v0.45.0 contains it.
[core-floor-probe] finalizer_provenance_id: first appears in sase-core 3172167 (feat(finalizer): add a bounded provenance id for config layers); release v0.46.5 contains it.
[core-floor-probe] fleet_decide_attention_inbox_activity: first appears in sase-core 8d21883 (feat(inbox): decide remote bead-gate inbox policy in core); release v0.46.0 contains it.
[core-floor-probe] fleet_decide_attention_inbox_policies: first appears in sase-core 8d21883 (feat(inbox): decide remote bead-gate inbox policy in core); release v0.46.0 contains it.
[core-floor-probe] gate_failure_resurface_decision: first appears in sase-core f0034a7 (feat(agent-scan,notifications): project gate failure and dismissal timestamps with shared resurface policy); release v0.45.0 contains it.
[core-floor-probe] git_object_sharing_policy_wire_schema_version: first appears in sase-core 8263c2a (feat(git-object-sharing): add clone admission and lender safety policy); release v0.46.14 contains it.
[core-floor-probe] git_object_store_key: first appears in sase-core 8263c2a (feat(git-object-sharing): add clone admission and lender safety policy); release v0.46.14 contains it.
[core-floor-probe] group_axe_errors: first appears in sase-core 3a32a23 (feat(axe-error): add volatile-token normalizer and signature grouping); release v0.45.0 contains it.
[core-floor-probe] hijack_latch_force_eligibility: first appears in sase-core e9b1cf0 (feat(agent-hijack): add latch ledger policy and bindings); release v0.45.0 contains it.
[core-floor-probe] hijack_latch_reconcile: first appears in sase-core e9b1cf0 (feat(agent-hijack): add latch ledger policy and bindings); release v0.45.0 contains it.
[core-floor-probe] host_completion_verdict: first appears in sase-core 45f8d41 (feat(agent-scan): add host completion verdict API); release v0.46.8 contains it.
[core-floor-probe] load_snipstop_catalog: first appears in sase-core 1a74b02 (feat(snippets): embed pinned snipstop-core engine); release v0.46.10 contains it.
[core-floor-probe] local_command_trust_store_allow: first appears in sase-core 233cb41 (feat(config): persist digest-pinned local command trust); release v0.45.0 contains it.
[core-floor-probe] local_command_trust_store_get: first appears in sase-core 233cb41 (feat(config): persist digest-pinned local command trust); release v0.45.0 contains it.
[core-floor-probe] local_command_trust_store_revoke: first appears in sase-core 233cb41 (feat(config): persist digest-pinned local command trust); release v0.45.0 contains it.
[core-floor-probe] local_command_trust_wire_schema_version: first appears in sase-core e7647bf (feat(config): add digest-pinned local-command trust contract and bindings); release v0.45.0 contains it.
[core-floor-probe] lookup_agent_artifacts: first appears in sase-core a4b1c84 (feat(agent-scan): add read-only indexed artifact identity lookups); release v0.45.0 contains it.
[core-floor-probe] lookup_named_dismissed_bundle: first appears in sase-core d201086 (feat(agent-scan): add bounded named lookup selection); release v0.45.0 contains it.
[core-floor-probe] machine_restart_advance: first appears in sase-core 5e4d03f (feat(machine-restart): decide which agents come back after a restart); release v0.47.3 contains it.
[core-floor-probe] machine_restart_after: first appears in sase-core 5e4d03f (feat(machine-restart): decide which agents come back after a restart); release v0.47.3 contains it.
[core-floor-probe] machine_restart_before: first appears in sase-core 5e4d03f (feat(machine-restart): decide which agents come back after a restart); release v0.47.3 contains it.
[core-floor-probe] machine_restart_begin: first appears in sase-core 5e4d03f (feat(machine-restart): decide which agents come back after a restart); release v0.47.3 contains it.
[core-floor-probe] machine_restart_boot: first appears in sase-core 5e4d03f (feat(machine-restart): decide which agents come back after a restart); release v0.47.3 contains it.
[core-floor-probe] machine_restart_claims: first appears in sase-core d068fe2 (feat(machine-restart): say who owns the claims of a cut-off agent); release v0.47.3 contains it.
[core-floor-probe] machine_restart_hold: first appears in sase-core 1b483da (feat(machine-restart)!: bind continuation to a verified reboot hold); no release tag contains it yet.
[core-floor-probe] machine_restart_is_active: first appears in sase-core 5e4d03f (feat(machine-restart): decide which agents come back after a restart); release v0.47.3 contains it.
[core-floor-probe] machine_restart_next: first appears in sase-core b93cd57 (feat(reboot): verify unsaved holds and decide when a planned restart can proceed); no release tag contains it yet.
[core-floor-probe] machine_restart_outstanding: first appears in sase-core 127297f (feat(machine-restart): name the agents a record still owes); release v0.47.3 contains it.
[core-floor-probe] match_configured_projects: first appears in sase-core 1803e80 (feat(project-onboarding): match configured projects and guard automatic adds); no release tag contains it yet.
[core-floor-probe] match_project_onboarding_record: first appears in sase-core 1803e80 (feat(project-onboarding): match configured projects and guard automatic adds); no release tag contains it yet.
[core-floor-probe] memory_audit_query: first appears in sase-core c5e60d7 (feat(audit-query): add targeted memory audit query over JSONL); release v0.45.0 contains it.
[core-floor-probe] memory_audit_query_wire_schema_version: first appears in sase-core c5e60d7 (feat(audit-query): add targeted memory audit query over JSONL); release v0.45.0 contains it.
[core-floor-probe] normalize_error_signature: first appears in sase-core 3a32a23 (feat(axe-error): add volatile-token normalizer and signature grouping); release v0.45.0 contains it.
[core-floor-probe] normalize_question_copy: first appears in sase-core 76638b5 (feat(questions): add question copy contracts); release v0.45.0 contains it.
[core-floor-probe] parse_no_commit_reason: first appears in sase-core f224c95 (feat(finalizer): add commit-expectation projection and bindings); release v0.46.7 contains it.
[core-floor-probe] plan_prompt_command_substitution: first appears in sase-core 1191f9a (feat: add prompt command-substitution source policy); release v0.45.0 contains it.
[core-floor-probe] plan_snipstop_delete: first appears in sase-core 1a74b02 (feat(snippets): embed pinned snipstop-core engine); release v0.46.10 contains it.
[core-floor-probe] plan_snipstop_move: first appears in sase-core 1a74b02 (feat(snippets): embed pinned snipstop-core engine); release v0.46.10 contains it.
[core-floor-probe] plan_snipstop_upsert: first appears in sase-core 1a74b02 (feat(snippets): embed pinned snipstop-core engine); release v0.46.10 contains it.
[core-floor-probe] project_local_commands: first appears in sase-core e7647bf (feat(config): add digest-pinned local-command trust contract and bindings); release v0.45.0 contains it.
[core-floor-probe] project_monitor_turn_state: first appears in sase-core 1fb9701 (feat(staged-handoff): project held staged monitors as first-class state); release v0.45.0 contains it.
[core-floor-probe] project_session_commit_status: first appears in sase-core f224c95 (feat(finalizer): add commit-expectation projection and bindings); release v0.46.7 contains it.
[core-floor-probe] project_tag_clusters: first appears in sase-core e3f4506 (feat(project-tag): find and rewrite side-by-side project tag clusters); release v0.46.6 contains it.
[core-floor-probe] project_tag_errors: first appears in sase-core e3f4506 (feat(project-tag): find and rewrite side-by-side project tag clusters); release v0.46.6 contains it.
[core-floor-probe] project_tag_rewrite_clusters: first appears in sase-core e3f4506 (feat(project-tag): find and rewrite side-by-side project tag clusters); release v0.46.6 contains it.
[core-floor-probe] prompt_capture_audience_decision: first appears in sase-core eb22ee7 (feat(note-attachment): decide whether prompt captures may be published); release v0.46.5 contains it.
[core-floor-probe] prompt_command_substitution_wire_schema_version: first appears in sase-core 1191f9a (feat: add prompt command-substitution source policy); release v0.45.0 contains it.
[core-floor-probe] provider_disable_clear_if_matches: first appears in sase-core defa23f (feat(provider): clear a disable only if it matches the reviewed record); no release tag contains it yet.
[core-floor-probe] provider_usage_history_prune: first appears in sase-core e9aa65e (feat(provider_usage): add read-only usage stats reducer, provider run filter, and PyO3 bindings); release v0.46.10 contains it.
[core-floor-probe] provider_usage_project_pacing: first appears in sase-core d8e891b (feat(provider-usage): pace size alias choices against weekly allowances); no release tag contains it yet.
[core-floor-probe] provider_usage_stats_query: first appears in sase-core e9aa65e (feat(provider_usage): add read-only usage stats reducer, provider run filter, and PyO3 bindings); release v0.46.10 contains it.
[core-floor-probe] provider_usage_stats_wire_schema_version: first appears in sase-core e9aa65e (feat(provider_usage): add read-only usage stats reducer, provider run filter, and PyO3 bindings); release v0.46.10 contains it.
[core-floor-probe] provider_usage_validate_pacing_config: first appears in sase-core d8e891b (feat(provider-usage): pace size alias choices against weekly allowances); no release tag contains it yet.
[core-floor-probe] query_agent_artifact_index_list: first appears in sase-core 8cedd45 (feat: add compact agent-list wire contracts and PyO3 bindings); release v0.45.0 contains it.
[core-floor-probe] query_agent_artifact_index_reusable: first appears in sase-core 575d430 (fix(agent-scan): validate reusable full index payloads); release v0.45.0 contains it.
[core-floor-probe] reconcile_chop_batch: first appears in sase-core 6cd9a0c (feat(axe-chop): versioned crash-safe chop batch contract); release v0.45.0 contains it.
[core-floor-probe] reconcile_notification_rows_with_options: first appears in sase-core 6524f37 (feat(notifications): store oversized payloads in sidecars); release v0.45.0 contains it.
[core-floor-probe] render_snipstop_entry_yaml: first appears in sase-core 1a74b02 (feat(snippets): embed pinned snipstop-core engine); release v0.46.10 contains it.
[core-floor-probe] render_task_type_sections: first appears in sase-core b654bc7 (feat: add task-type section role, quoted data, search, and mobile wire); release v0.47.0 contains it.
[core-floor-probe] resolve_notification_payloads: first appears in sase-core 6524f37 (feat(notifications): store oversized payloads in sidecars); release v0.45.0 contains it.
[core-floor-probe] resolve_snipstop_config_path: first appears in sase-core 1a74b02 (feat(snippets): embed pinned snipstop-core engine); release v0.46.10 contains it.
[core-floor-probe] resolve_snipstop_write_target: first appears in sase-core 1a74b02 (feat(snippets): embed pinned snipstop-core engine); release v0.46.10 contains it.
[core-floor-probe] retry_snipstop_chezmoi_apply: first appears in sase-core 1a74b02 (feat(snippets): embed pinned snipstop-core engine); release v0.46.10 contains it.
[core-floor-probe] sase_block_analysis_wire_schema_version: first appears in sase-core 7ec015d (feat(editor): add analyze_sase_block catalog resolver); release v0.46.14 contains it.
[core-floor-probe] scan_agent_artifact_dirs_list: first appears in sase-core 8cedd45 (feat: add compact agent-list wire contracts and PyO3 bindings); release v0.45.0 contains it.
[core-floor-probe] scan_agent_artifacts_list: first appears in sase-core 8cedd45 (feat: add compact agent-list wire contracts and PyO3 bindings); release v0.45.0 contains it.
[core-floor-probe] select_agent_artifact_group: first appears in sase-core b9f33b0 (feat(agent-scan): select indexed session and clan generations); release v0.45.0 contains it.
[core-floor-probe] select_named_agent: first appears in sase-core d201086 (feat(agent-scan): add bounded named lookup selection); release v0.45.0 contains it.
[core-floor-probe] select_unscanned_coverage: first appears in sase-core 7ac2081 (feat(finalizer): add shared unscanned-writes coverage and repair policy); release v0.45.0 contains it.
[core-floor-probe] snipstop_content_digest: first appears in sase-core 1a74b02 (feat(snippets): embed pinned snipstop-core engine); release v0.46.10 contains it.
[core-floor-probe] snipstop_lookup_trigger: first appears in sase-core 1a74b02 (feat(snippets): embed pinned snipstop-core engine); release v0.46.10 contains it.
[core-floor-probe] snipstop_wire_schema_version: first appears in sase-core 1a74b02 (feat(snippets): embed pinned snipstop-core engine); release v0.46.10 contains it.
[core-floor-probe] staged_finalizer_settlement_refusal: first appears in sase-core 45f8d41 (feat(agent-scan): add host completion verdict API); release v0.46.8 contains it.
[core-floor-probe] strand_escalation_eligible: first appears in sase-core fae916f (feat(escalation-incident): add incident transitions and strand eligibility); release v0.46.5 contains it.
[core-floor-probe] suggest_unscanned_repair: first appears in sase-core 7ac2081 (feat(finalizer): add shared unscanned-writes coverage and repair policy); release v0.45.0 contains it.
[core-floor-probe] summarize_chop_batch: first appears in sase-core 6cd9a0c (feat(axe-chop): versioned crash-safe chop batch contract); release v0.45.0 contains it.
[core-floor-probe] task_attachment_import_audience_decision: first appears in sase-core 50ef714 (feat(note-attachment): classify mirror media and decide task import audiences); release v0.46.14 contains it.
[core-floor-probe] task_image_import_audience_decision: first appears in sase-core 2e0a4fa (feat(beads): support initial note attachments and trusted task-image imports); release v0.46.13 contains it.
[core-floor-probe] unscanned_wire_schema_version: first appears in sase-core 7ac2081 (feat(finalizer): add shared unscanned-writes coverage and repair policy); release v0.45.0 contains it.
[core-floor-probe] upsert_notification_with_options: first appears in sase-core 6524f37 (feat(notifications): store oversized payloads in sidecars); release v0.45.0 contains it.
[core-floor-probe] validate_chop_batch_manifest: first appears in sase-core 6cd9a0c (feat(axe-chop): versioned crash-safe chop batch contract); release v0.45.0 contains it.
[core-floor-probe] validate_snippet_trigger_for_mode: first appears in sase-core 1a74b02 (feat(snippets): embed pinned snipstop-core engine); release v0.46.10 contains it.
[core-floor-probe] validate_task_dispatch: first appears in sase-core 5e5996f (fix(sase-core): block scan payloads, call validation and override diagnostics); release v0.46.14 contains it.
{"cache_hit": true, "capabilities": [{"commit": "8cedd45", "name": "agent_artifact_list_wire_schema_version", "release": "v0.45.0", "subject": "feat: add compact agent-list wire contracts and PyO3 bindings"}, {"commit": "9940715", "name": "agent_hijack_decide", "release": "v0.45.0", "subject": "feat(agent-hijack): add eligibility v2 wire, occupant selection, stop_blocked ledger"}, {"commit": "9940715", "name": "agent_hijack_eligibility_wire_schema_version", "release": "v0.45.0", "subject": "feat(agent-hijack): add eligibility v2 wire, occupant selection, stop_blocked ledger"}, {"commit": "e9b1cf0", "name": "agent_hijack_latch_observe", "release": "v0.45.0", "subject": "feat(agent-hijack): add latch ledger policy and bindings"}, {"commit": "e9b1cf0", "name": "agent_hijack_latch_wire_schema_version", "release": "v0.45.0", "subject": "feat(agent-hijack): add latch ledger policy and bindings"}, {"commit": "d1ec1d4", "name": "agent_hijack_provenance", "release": null, "subject": "feat(agent-hijack): record whether a person or a restart holds a turn"}, {"commit": "1b483da", "name": "agent_hijack_reboot_expiry", "release": null, "subject": "feat(machine-restart)!: bind continuation to a verified reboot hold"}, {"commit": "1b483da", "name": "agent_hijack_reboot_pause", "release": null, "subject": "feat(machine-restart)!: bind continuation to a verified reboot hold"}, {"commit": "9940715", "name": "agent_hijack_select_occupant", "release": "v0.45.0", "subject": "feat(agent-hijack): add eligibility v2 wire, occupant selection, stop_blocked ledger"}, {"commit": "a6d7a30", "name": "aggregate_agent_group_status", "release": "v0.47.1", "subject": "feat(agent-archive): decide group status and clan source member"}, {"commit": "7ec015d", "name": "analyze_sase_block", "release": "v0.46.14", "subject": "feat(editor): add analyze_sase_block catalog resolver"}, {"commit": "6524f37", "name": "append_notification_counts_with_options", "release": "v0.45.0", "subject": "feat(notifications): store oversized payloads in sidecars"}, {"commit": "6524f37", "name": "append_notification_with_options", "release": "v0.45.0", "subject": "feat(notifications): store oversized payloads in sidecars"}, {"commit": "6cd9a0c", "name": "apply_chop_batch_transition", "release": "v0.45.0", "subject": "feat(axe-chop): versioned crash-safe chop batch contract"}, {"commit": "fae916f", "name": "apply_escalation_incident_transition", "release": "v0.46.5", "subject": "feat(escalation-incident): add incident transitions and strand eligibility"}, {"commit": "1a74b02", "name": "apply_snipstop_delete", "release": "v0.46.10", "subject": "feat(snippets): embed pinned snipstop-core engine"}, {"commit": "1a74b02", "name": "apply_snipstop_move", "release": "v0.46.10", "subject": "feat(snippets): embed pinned snipstop-core engine"}, {"commit": "1a74b02", "name": "apply_snipstop_upsert", "release": "v0.46.10", "subject": "feat(snippets): embed pinned snipstop-core engine"}, {"commit": "920041f", "name": "approved_launch_evaluate_admission", "release": "v0.46.8", "subject": "feat(bead): add approved-launch journal and evaluator"}, {"commit": "920041f", "name": "approved_launch_grant", "release": "v0.46.8", "subject": "feat(bead): add approved-launch journal and evaluator"}, {"commit": "920041f", "name": "approved_launch_mark_launched", "release": "v0.46.8", "subject": "feat(bead): add approved-launch journal and evaluator"}, {"commit": "920041f", "name": "approved_launch_mark_submitted", "release": "v0.46.8", "subject": "feat(bead): add approved-launch journal and evaluator"}, {"commit": "60b9df0", "name": "approved_launch_mark_submitting", "release": "v0.47.0", "subject": "feat(approved-launch): record submit progress and admit resumable reservations"}, {"commit": "920041f", "name": "approved_launch_pause", "release": "v0.46.8", "subject": "feat(bead): add approved-launch journal and evaluator"}, {"commit": "920041f", "name": "approved_launch_release", "release": "v0.46.8", "subject": "feat(bead): add approved-launch journal and evaluator"}, {"commit": "920041f", "name": "approved_launch_report_source", "release": "v0.46.8", "subject": "feat(bead): add approved-launch journal and evaluator"}, {"commit": "920041f", "name": "approved_launch_reserve", "release": "v0.46.8", "subject": "feat(bead): add approved-launch journal and evaluator"}, {"commit": "920041f", "name": "approved_launch_resume", "release": "v0.46.8", "subject": "feat(bead): add approved-launch journal and evaluator"}, {"commit": "920041f", "name": "approved_launch_retire", "release": "v0.46.8", "subject": "feat(bead): add approved-launch journal and evaluator"}, {"commit": "920041f", "name": "approved_launch_revoke", "release": "v0.46.8", "subject": "feat(bead): add approved-launch journal and evaluator"}, {"commit": "920041f", "name": "approved_launch_status", "release": "v0.46.8", "subject": "feat(bead): add approved-launch journal and evaluator"}, {"commit": "19b89ac", "name": "artifact_file_association_query", "release": "v0.45.0", "subject": "feat(artifact-file): add targeted association query over JSONL index"}, {"commit": "19b89ac", "name": "artifact_file_association_query_wire_schema_version", "release": "v0.45.0", "subject": "feat(artifact-file): add targeted association query over JSONL index"}, {"commit": "3992fce", "name": "artifact_read_audit_query", "release": "v0.45.0", "subject": "feat(audit-query): query artifact-read audit logs"}, {"commit": "3992fce", "name": "artifact_read_audit_query_wire_schema_version", "release": "v0.45.0", "subject": "feat(audit-query): query artifact-read audit logs"}, {"commit": "3a32a23", "name": "axe_error_wire_schema_version", "release": "v0.45.0", "subject": "feat(axe-error): add volatile-token normalizer and signature grouping"}, {"commit": "3fb4d4f", "name": "bead_active_blocker_ids", "release": "v0.46.8", "subject": "feat(bead): expose active_blocker_ids through PyO3"}, {"commit": "d40e565", "name": "bead_cancel_facts", "release": "v0.47.1", "subject": "feat(bead): decide which agents a canceled bead stops"}, {"commit": "d40e565", "name": "bead_cancel_verdicts", "release": "v0.47.1", "subject": "feat(bead): decide which agents a canceled bead stops"}, {"commit": "e42b54b", "name": "bead_change_ledger_tracked_beads", "release": "v0.47.0", "subject": "feat(bead): record what each agent session has seen of a bead"}, {"commit": "e42b54b", "name": "bead_change_session_list", "release": "v0.47.0", "subject": "feat(bead): record what each agent session has seen of a bead"}, {"commit": "e42b54b", "name": "bead_change_session_read", "release": "v0.47.0", "subject": "feat(bead): record what each agent session has seen of a bead"}, {"commit": "e42b54b", "name": "bead_change_session_update", "release": "v0.47.0", "subject": "feat(bead): record what each agent session has seen of a bead"}, {"commit": "e42b54b", "name": "bead_change_signal_publish", "release": "v0.47.0", "subject": "feat(bead): record what each agent session has seen of a bead"}, {"commit": "e42b54b", "name": "bead_change_signal_read", "release": "v0.47.0", "subject": "feat(bead): record what each agent session has seen of a bead"}, {"commit": "2e0a4fa", "name": "bead_create_supports_initial_attachments", "release": "v0.46.13", "subject": "feat(beads): support initial note attachments and trusted task-image imports"}, {"commit": "2e0a4fa", "name": "bead_create_wire_schema_version", "release": "v0.46.13", "subject": "feat(beads): support initial note attachments and trusted task-image imports"}, {"commit": "37a8d4d", "name": "bead_delivered_by", "release": null, "subject": "feat(bead): close the bead a run works on together with the run"}, {"commit": "d40e565", "name": "bead_launch_close_events", "release": "v0.47.1", "subject": "feat(bead): decide which agents a canceled bead stops"}, {"commit": "6b72724", "name": "bead_record_return", "release": "v0.46.8", "subject": "feat(beads): add bead return record and close.require_evidence"}, {"commit": "0e5a669", "name": "bead_runs", "release": null, "subject": "feat(bead): enforce standing task and run lifecycles"}, {"commit": "0e5a669", "name": "bead_standing_pause", "release": null, "subject": "feat(bead): enforce standing task and run lifecycles"}, {"commit": "0e5a669", "name": "bead_standing_resume", "release": null, "subject": "feat(bead): enforce standing task and run lifecycles"}, {"commit": "9f9341e", "name": "bead_touch_member_query", "release": "v0.45.0", "subject": "feat(bead): add member-targeted touch index query with streaming views fold"}, {"commit": "9f9341e", "name": "bead_touch_member_query_wire_schema_version", "release": "v0.45.0", "subject": "feat(bead): add member-targeted touch index query with streaming views fold"}, {"commit": "cb76eb2", "name": "bead_triage_owner_candidates", "release": "v0.45.0", "subject": "feat(bead): project triage owner candidates from the read model"}, {"commit": "05b7918", "name": "bead_unread_changes", "release": "v0.47.0", "subject": "feat(bead): record who made each change and report what is unread"}, {"commit": "9f9341e", "name": "bead_view_member_query", "release": "v0.45.0", "subject": "feat(bead): add member-targeted touch index query with streaming views fold"}, {"commit": "605d28a", "name": "capability_rank", "release": "v0.46.5", "subject": "feat(capability-rung): shared rung policy with typed floor decisions (fixes sase-1x3)"}, {"commit": "605d28a", "name": "capability_rung_wire_schema_version", "release": "v0.46.5", "subject": "feat(capability-rung): shared rung policy with typed floor decisions (fixes sase-1x3)"}, {"commit": "e6fec6a", "name": "changes_since", "release": "v0.46.14", "subject": "feat(agent-scan): add content change cursor to artifact index"}, {"commit": "e6fec6a", "name": "changes_since_wire_schema_version", "release": "v0.46.14", "subject": "feat(agent-scan): add content change cursor to artifact index"}, {"commit": "1803e80", "name": "check_automatic_project_add", "release": null, "subject": "feat(project-onboarding): match configured projects and guard automatic adds"}, {"commit": "b1a0363", "name": "chop_batch_generation_matches", "release": "v0.45.0", "subject": "feat(axe-chop): add clan-scoped generation match and cancelled settlement"}, {"commit": "6524f37", "name": "compact_notification_store", "release": "v0.45.0", "subject": "feat(notifications): store oversized payloads in sidecars"}, {"commit": "bee95f8", "name": "decide_axe_error_digest_standing", "release": "v0.46.0", "subject": "feat(axe-error): add pure decide_axe_error_digest_standing decider"}, {"commit": "8263c2a", "name": "decide_clone_admission", "release": "v0.46.14", "subject": "feat(git-object-sharing): add clone admission and lender safety policy"}, {"commit": "b002857", "name": "decide_git_mirror_eviction", "release": "v0.46.14", "subject": "feat(git-object-sharing): key disposable mirrors and decide LRU eviction"}, {"commit": "e7647bf", "name": "decide_local_command_trust", "release": "v0.45.0", "subject": "feat(config): add digest-pinned local-command trust contract and bindings"}, {"commit": "3c3263f", "name": "decide_publication_standing", "release": "v0.45.0", "subject": "feat(publication): add standing-alert decider with capped backoff"}, {"commit": "6304777", "name": "decide_standing_start", "release": null, "subject": "feat(axe-chop): validate standing job findings and decide run starts and verdicts"}, {"commit": "8cb07c3", "name": "detect_question_copy_candidates", "release": "v0.45.0", "subject": "feat(question-copy): add conservative text candidate detector"}, {"commit": "e7647bf", "name": "digest_local_commands", "release": "v0.45.0", "subject": "feat(config): add digest-pinned local-command trust contract and bindings"}, {"commit": "76638b5", "name": "display_question_copy", "release": "v0.45.0", "subject": "feat(questions): add question copy contracts"}, {"commit": "605d28a", "name": "escalation_decision", "release": "v0.46.5", "subject": "feat(capability-rung): shared rung policy with typed floor decisions (fixes sase-1x3)"}, {"commit": "fae916f", "name": "escalation_episode_budget", "release": "v0.46.5", "subject": "feat(escalation-incident): add incident transitions and strand eligibility"}, {"commit": "fae916f", "name": "escalation_episode_key", "release": "v0.46.5", "subject": "feat(escalation-incident): add incident transitions and strand eligibility"}, {"commit": "fae916f", "name": "escalation_incident_wire_schema_version", "release": "v0.46.5", "subject": "feat(escalation-incident): add incident transitions and strand eligibility"}, {"commit": "34461b7", "name": "evaluate_inactive_staged_handoff", "release": "v0.45.1", "subject": "fix(staged-handoff): ignore inactive failed-origin ownership"}, {"commit": "31f25a4", "name": "evaluate_readopted_monitor_supersession", "release": "v0.46.14", "subject": "feat(staged-handoff): decide readopted monitor supersession"}, {"commit": "e7647bf", "name": "filter_trusted_local_layer", "release": "v0.45.0", "subject": "feat(config): add digest-pinned local-command trust contract and bindings"}, {"commit": "3172167", "name": "finalizer_provenance_id", "release": "v0.46.5", "subject": "feat(finalizer): add a bounded provenance id for config layers"}, {"commit": "8d21883", "name": "fleet_decide_attention_inbox_activity", "release": "v0.46.0", "subject": "feat(inbox): decide remote bead-gate inbox policy in core"}, {"commit": "8d21883", "name": "fleet_decide_attention_inbox_policies", "release": "v0.46.0", "subject": "feat(inbox): decide remote bead-gate inbox policy in core"}, {"commit": "f0034a7", "name": "gate_failure_resurface_decision", "release": "v0.45.0", "subject": "feat(agent-scan,notifications): project gate failure and dismissal timestamps with shared resurface policy"}, {"commit": "8263c2a", "name": "git_object_sharing_policy_wire_schema_version", "release": "v0.46.14", "subject": "feat(git-object-sharing): add clone admission and lender safety policy"}, {"commit": "8263c2a", "name": "git_object_store_key", "release": "v0.46.14", "subject": "feat(git-object-sharing): add clone admission and lender safety policy"}, {"commit": "3a32a23", "name": "group_axe_errors", "release": "v0.45.0", "subject": "feat(axe-error): add volatile-token normalizer and signature grouping"}, {"commit": "e9b1cf0", "name": "hijack_latch_force_eligibility", "release": "v0.45.0", "subject": "feat(agent-hijack): add latch ledger policy and bindings"}, {"commit": "e9b1cf0", "name": "hijack_latch_reconcile", "release": "v0.45.0", "subject": "feat(agent-hijack): add latch ledger policy and bindings"}, {"commit": "45f8d41", "name": "host_completion_verdict", "release": "v0.46.8", "subject": "feat(agent-scan): add host completion verdict API"}, {"commit": "1a74b02", "name": "load_snipstop_catalog", "release": "v0.46.10", "subject": "feat(snippets): embed pinned snipstop-core engine"}, {"commit": "233cb41", "name": "local_command_trust_store_allow", "release": "v0.45.0", "subject": "feat(config): persist digest-pinned local command trust"}, {"commit": "233cb41", "name": "local_command_trust_store_get", "release": "v0.45.0", "subject": "feat(config): persist digest-pinned local command trust"}, {"commit": "233cb41", "name": "local_command_trust_store_revoke", "release": "v0.45.0", "subject": "feat(config): persist digest-pinned local command trust"}, {"commit": "e7647bf", "name": "local_command_trust_wire_schema_version", "release": "v0.45.0", "subject": "feat(config): add digest-pinned local-command trust contract and bindings"}, {"commit": "a4b1c84", "name": "lookup_agent_artifacts", "release": "v0.45.0", "subject": "feat(agent-scan): add read-only indexed artifact identity lookups"}, {"commit": "d201086", "name": "lookup_named_dismissed_bundle", "release": "v0.45.0", "subject": "feat(agent-scan): add bounded named lookup selection"}, {"commit": "5e4d03f", "name": "machine_restart_advance", "release": "v0.47.3", "subject": "feat(machine-restart): decide which agents come back after a restart"}, {"commit": "5e4d03f", "name": "machine_restart_after", "release": "v0.47.3", "subject": "feat(machine-restart): decide which agents come back after a restart"}, {"commit": "5e4d03f", "name": "machine_restart_before", "release": "v0.47.3", "subject": "feat(machine-restart): decide which agents come back after a restart"}, {"commit": "5e4d03f", "name": "machine_restart_begin", "release": "v0.47.3", "subject": "feat(machine-restart): decide which agents come back after a restart"}, {"commit": "5e4d03f", "name": "machine_restart_boot", "release": "v0.47.3", "subject": "feat(machine-restart): decide which agents come back after a restart"}, {"commit": "d068fe2", "name": "machine_restart_claims", "release": "v0.47.3", "subject": "feat(machine-restart): say who owns the claims of a cut-off agent"}, {"commit": "1b483da", "name": "machine_restart_hold", "release": null, "subject": "feat(machine-restart)!: bind continuation to a verified reboot hold"}, {"commit": "5e4d03f", "name": "machine_restart_is_active", "release": "v0.47.3", "subject": "feat(machine-restart): decide which agents come back after a restart"}, {"commit": "b93cd57", "name": "machine_restart_next", "release": null, "subject": "feat(reboot): verify unsaved holds and decide when a planned restart can proceed"}, {"commit": "127297f", "name": "machine_restart_outstanding", "release": "v0.47.3", "subject": "feat(machine-restart): name the agents a record still owes"}, {"commit": "1803e80", "name": "match_configured_projects", "release": null, "subject": "feat(project-onboarding): match configured projects and guard automatic adds"}, {"commit": "1803e80", "name": "match_project_onboarding_record", "release": null, "subject": "feat(project-onboarding): match configured projects and guard automatic adds"}, {"commit": "c5e60d7", "name": "memory_audit_query", "release": "v0.45.0", "subject": "feat(audit-query): add targeted memory audit query over JSONL"}, {"commit": "c5e60d7", "name": "memory_audit_query_wire_schema_version", "release": "v0.45.0", "subject": "feat(audit-query): add targeted memory audit query over JSONL"}, {"commit": "3a32a23", "name": "normalize_error_signature", "release": "v0.45.0", "subject": "feat(axe-error): add volatile-token normalizer and signature grouping"}, {"commit": "76638b5", "name": "normalize_question_copy", "release": "v0.45.0", "subject": "feat(questions): add question copy contracts"}, {"commit": "f224c95", "name": "parse_no_commit_reason", "release": "v0.46.7", "subject": "feat(finalizer): add commit-expectation projection and bindings"}, {"commit": "1191f9a", "name": "plan_prompt_command_substitution", "release": "v0.45.0", "subject": "feat: add prompt command-substitution source policy"}, {"commit": "1a74b02", "name": "plan_snipstop_delete", "release": "v0.46.10", "subject": "feat(snippets): embed pinned snipstop-core engine"}, {"commit": "1a74b02", "name": "plan_snipstop_move", "release": "v0.46.10", "subject": "feat(snippets): embed pinned snipstop-core engine"}, {"commit": "1a74b02", "name": "plan_snipstop_upsert", "release": "v0.46.10", "subject": "feat(snippets): embed pinned snipstop-core engine"}, {"commit": "e7647bf", "name": "project_local_commands", "release": "v0.45.0", "subject": "feat(config): add digest-pinned local-command trust contract and bindings"}, {"commit": "1fb9701", "name": "project_monitor_turn_state", "release": "v0.45.0", "subject": "feat(staged-handoff): project held staged monitors as first-class state"}, {"commit": "f224c95", "name": "project_session_commit_status", "release": "v0.46.7", "subject": "feat(finalizer): add commit-expectation projection and bindings"}, {"commit": "e3f4506", "name": "project_tag_clusters", "release": "v0.46.6", "subject": "feat(project-tag): find and rewrite side-by-side project tag clusters"}, {"commit": "e3f4506", "name": "project_tag_errors", "release": "v0.46.6", "subject": "feat(project-tag): find and rewrite side-by-side project tag clusters"}, {"commit": "e3f4506", "name": "project_tag_rewrite_clusters", "release": "v0.46.6", "subject": "feat(project-tag): find and rewrite side-by-side project tag clusters"}, {"commit": "eb22ee7", "name": "prompt_capture_audience_decision", "release": "v0.46.5", "subject": "feat(note-attachment): decide whether prompt captures may be published"}, {"commit": "1191f9a", "name": "prompt_command_substitution_wire_schema_version", "release": "v0.45.0", "subject": "feat: add prompt command-substitution source policy"}, {"commit": "defa23f", "name": "provider_disable_clear_if_matches", "release": null, "subject": "feat(provider): clear a disable only if it matches the reviewed record"}, {"commit": "e9aa65e", "name": "provider_usage_history_prune", "release": "v0.46.10", "subject": "feat(provider_usage): add read-only usage stats reducer, provider run filter, and PyO3 bindings"}, {"commit": "d8e891b", "name": "provider_usage_project_pacing", "release": null, "subject": "feat(provider-usage): pace size alias choices against weekly allowances"}, {"commit": "e9aa65e", "name": "provider_usage_stats_query", "release": "v0.46.10", "subject": "feat(provider_usage): add read-only usage stats reducer, provider run filter, and PyO3 bindings"}, {"commit": "e9aa65e", "name": "provider_usage_stats_wire_schema_version", "release": "v0.46.10", "subject": "feat(provider_usage): add read-only usage stats reducer, provider run filter, and PyO3 bindings"}, {"commit": "d8e891b", "name": "provider_usage_validate_pacing_config", "release": null, "subject": "feat(provider-usage): pace size alias choices against weekly allowances"}, {"commit": "8cedd45", "name": "query_agent_artifact_index_list", "release": "v0.45.0", "subject": "feat: add compact agent-list wire contracts and PyO3 bindings"}, {"commit": "575d430", "name": "query_agent_artifact_index_reusable", "release": "v0.45.0", "subject": "fix(agent-scan): validate reusable full index payloads"}, {"commit": "6cd9a0c", "name": "reconcile_chop_batch", "release": "v0.45.0", "subject": "feat(axe-chop): versioned crash-safe chop batch contract"}, {"commit": "6524f37", "name": "reconcile_notification_rows_with_options", "release": "v0.45.0", "subject": "feat(notifications): store oversized payloads in sidecars"}, {"commit": "1a74b02", "name": "render_snipstop_entry_yaml", "release": "v0.46.10", "subject": "feat(snippets): embed pinned snipstop-core engine"}, {"commit": "b654bc7", "name": "render_task_type_sections", "release": "v0.47.0", "subject": "feat: add task-type section role, quoted data, search, and mobile wire"}, {"commit": "6524f37", "name": "resolve_notification_payloads", "release": "v0.45.0", "subject": "feat(notifications): store oversized payloads in sidecars"}, {"commit": "1a74b02", "name": "resolve_snipstop_config_path", "release": "v0.46.10", "subject": "feat(snippets): embed pinned snipstop-core engine"}, {"commit": "1a74b02", "name": "resolve_snipstop_write_target", "release": "v0.46.10", "subject": "feat(snippets): embed pinned snipstop-core engine"}, {"commit": "1a74b02", "name": "retry_snipstop_chezmoi_apply", "release": "v0.46.10", "subject": "feat(snippets): embed pinned snipstop-core engine"}, {"commit": "7ec015d", "name": "sase_block_analysis_wire_schema_version", "release": "v0.46.14", "subject": "feat(editor): add analyze_sase_block catalog resolver"}, {"commit": "8cedd45", "name": "scan_agent_artifact_dirs_list", "release": "v0.45.0", "subject": "feat: add compact agent-list wire contracts and PyO3 bindings"}, {"commit": "8cedd45", "name": "scan_agent_artifacts_list", "release": "v0.45.0", "subject": "feat: add compact agent-list wire contracts and PyO3 bindings"}, {"commit": "b9f33b0", "name": "select_agent_artifact_group", "release": "v0.45.0", "subject": "feat(agent-scan): select indexed session and clan generations"}, {"commit": "d201086", "name": "select_named_agent", "release": "v0.45.0", "subject": "feat(agent-scan): add bounded named lookup selection"}, {"commit": "7ac2081", "name": "select_unscanned_coverage", "release": "v0.45.0", "subject": "feat(finalizer): add shared unscanned-writes coverage and repair policy"}, {"commit": "1a74b02", "name": "snipstop_content_digest", "release": "v0.46.10", "subject": "feat(snippets): embed pinned snipstop-core engine"}, {"commit": "1a74b02", "name": "snipstop_lookup_trigger", "release": "v0.46.10", "subject": "feat(snippets): embed pinned snipstop-core engine"}, {"commit": "1a74b02", "name": "snipstop_wire_schema_version", "release": "v0.46.10", "subject": "feat(snippets): embed pinned snipstop-core engine"}, {"commit": "45f8d41", "name": "staged_finalizer_settlement_refusal", "release": "v0.46.8", "subject": "feat(agent-scan): add host completion verdict API"}, {"commit": "fae916f", "name": "strand_escalation_eligible", "release": "v0.46.5", "subject": "feat(escalation-incident): add incident transitions and strand eligibility"}, {"commit": "7ac2081", "name": "suggest_unscanned_repair", "release": "v0.45.0", "subject": "feat(finalizer): add shared unscanned-writes coverage and repair policy"}, {"commit": "6cd9a0c", "name": "summarize_chop_batch", "release": "v0.45.0", "subject": "feat(axe-chop): versioned crash-safe chop batch contract"}, {"commit": "50ef714", "name": "task_attachment_import_audience_decision", "release": "v0.46.14", "subject": "feat(note-attachment): classify mirror media and decide task import audiences"}, {"commit": "2e0a4fa", "name": "task_image_import_audience_decision", "release": "v0.46.13", "subject": "feat(beads): support initial note attachments and trusted task-image imports"}, {"commit": "7ac2081", "name": "unscanned_wire_schema_version", "release": "v0.45.0", "subject": "feat(finalizer): add shared unscanned-writes coverage and repair policy"}, {"commit": "6524f37", "name": "upsert_notification_with_options", "release": "v0.45.0", "subject": "feat(notifications): store oversized payloads in sidecars"}, {"commit": "6cd9a0c", "name": "validate_chop_batch_manifest", "release": "v0.45.0", "subject": "feat(axe-chop): versioned crash-safe chop batch contract"}, {"commit": "1a74b02", "name": "validate_snippet_trigger_for_mode", "release": "v0.46.10", "subject": "feat(snippets): embed pinned snipstop-core engine"}, {"commit": "5e5996f", "name": "validate_task_dispatch", "release": "v0.46.14", "subject": "fix(sase-core): block scan payloads, call validation and override diagnostics"}], "declared_floor": "0.44.2", "exit_code": 4, "message": "sase-core-rs==0.44.2 is missing 163 capability(s), and at least one has no containing sase-core release tag yet.", "status": "blocked_unpublished"}
✓ committed plans
✓ docs (build + links)
✗ test (scoped)
[validate_sase_core_rs_version] sase-core checkout is ahead of sase's compatibility window: source version 0.47.4 from /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/sase/repos/linked/sase-core/Cargo.toml does not satisfy `sase`'s `sase-core-rs==0.44.2` dependency in pyproject.toml. No action is needed: editable installs build from the checkout regardless, and `tools/ratchet_core_pin` moves the published pin on the release branch at release time.
[setup] Note: the sase-core checkout is ahead of the published sase-core-rs pin in pyproject.toml; dev installs build from /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/sase/repos/linked/sase-core regardless. This is normal — the release-branch reconciler ratchets the published pin at release time, so no action is needed here.
.venv/bin/python tools/setup_required_plugins
[setup] Installing required plugin sase-github>=0.2.5.
[setup] Installing required plugin sase-research-artifacts>=0.2.0.

┌───────────────────────────────────────────────────────┐
│                RUNNING: just test-scoped              │
└───────────────────────────────────────────────────────┘

---------- Running diff-scoped pytest selection... ----------
test selection escalated to the full suite (rules: contract-set-only, core-identity-changed); 6602 test files in scope
coverage contexts: not consulted — the run escalates to the full suite, so ground truth had nothing to add
escalating to the governed full test lane (rules: contract-set-only, core-identity-changed)
============================= test session starts ==============================
platform linux -- Python 3.14.7, pytest-9.1.1, pluggy-1.6.0
rootdir: /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23
configfile: pyproject.toml
testpaths: tests
plugins: inline-snapshot-0.35.3, cov-7.1.0, hypothesis-6.163.0, asyncio-1.4.0, xdist-3.8.0, platformdirs-4.16.0, mock-3.15.1
asyncio: mode=Mode.AUTO, debug=False, asyncio_default_fixture_loop_scope=None, asyncio_default_test_loop_scope=function
created: 10/10 workers
10 workers [72994 items]

........................................................................ [  0%]
........................................................................ [  0%]
........................................................................ [  0%]
........................................................................ [  0%]
............sssss....................................................... [  0%]
........................................................................ [  0%]
........................................................................ [  0%]
........................................................................ [  0%]
........................................................................ [  0%]
........................................................................ [  0%]
........................................................................ [  1%]
........................................................................ [  1%]
........................................................................ [  1%]
........................................................................ [  1%]
........................................................................ [  1%]
........................................................................ [  1%]
........................................................................ [  1%]
........................................................................ [  1%]
........................................................................ [  1%]
........................................................................ [  1%]
........................................................................ [  2%]
........................................................................ [  2%]
.......................................s................................ [  2%]
........................................................................ [  2%]
........................................................................ [  2%]
........................................................................ [  2%]
........................................................................ [  2%]
........................................................................ [  2%]
........................................................................ [  2%]
........................................................................ [  2%]
........................................................................ [  3%]
........................................................................ [  3%]
........................................................................ [  3%]
........................................................................ [  3%]
........................................................................ [  3%]
........................................................................ [  3%]
........................................................................ [  3%]
........................................................................ [  3%]
........................................................................ [  3%]
........................................................................ [  3%]
........................................................................ [  4%]
........................................................................ [  4%]
........................................................................ [  4%]
........................................................................ [  4%]
........................................................................ [  4%]
........................................................................ [  4%]
........................................................................ [  4%]
........................................................................ [  4%]
........................................................................ [  4%]
........................................................................ [  4%]
........................................................................ [  5%]
........................................................................ [  5%]
........................................................................ [  5%]
........................................................................ [  5%]
........................................................................ [  5%]
........................................................................ [  5%]
........................................................................ [  5%]
........................................................................ [  5%]
........................................................................ [  5%]
........................................................................ [  5%]
........................................................................ [  6%]
........................................................................ [  6%]
........................................................................ [  6%]
........................................................................ [  6%]
........................................................................ [  6%]
........................................................................ [  6%]
........................................................................ [  6%]
........................................................................ [  6%]
........................................................................ [  6%]
........................................................................ [  6%]
........................................................................ [  7%]
........................................................................ [  7%]
........................................................................ [  7%]
........................................................................ [  7%]
........................................................................ [  7%]
........................................................................ [  7%]
........................................................................ [  7%]
........................................................................ [  7%]
........................................................................ [  7%]
........................................................................ [  7%]
........................................................................ [  7%]
........................................................................ [  8%]
........................................................................ [  8%]
........................................................................ [  8%]
........................................................................ [  8%]
........................................................................ [  8%]
........................................................................ [  8%]
........................................................................ [  8%]
........................................................................ [  8%]
.......................................................................s [  8%]
........................................................................ [  8%]
........................................................................ [  9%]
........................................................................ [  9%]
........................................................................ [  9%]
........................................................................ [  9%]
........................................................................ [  9%]
........................................................................ [  9%]
........................................................................ [  9%]
........................................................................ [  9%]
........................................................................ [  9%]
........................................................................ [  9%]
........................................................................ [ 10%]
........................................................................ [ 10%]
........................................................................ [ 10%]
........................................................................ [ 10%]
........................................................................ [ 10%]
........................................................................ [ 10%]
........................................................................ [ 10%]
........................................................................ [ 10%]
........................................................................ [ 10%]
........................................................................ [ 10%]
........................................................................ [ 11%]
........................................................................ [ 11%]
........................................................................ [ 11%]
........................................................................ [ 11%]
........................................................................ [ 11%]
........................................................................ [ 11%]
........................................................................ [ 11%]
........................................................................ [ 11%]
........................................................................ [ 11%]
........................................................................ [ 11%]
........................................................................ [ 12%]
........................................................................ [ 12%]
........................................................................ [ 12%]
........................................................................ [ 12%]
........................................................................ [ 12%]
........................................................................ [ 12%]
........................................................................ [ 12%]
........................................................................ [ 12%]
........................................................................ [ 12%]
........................................................................ [ 12%]
........................................................................ [ 13%]
........................................................................ [ 13%]
........................................................................ [ 13%]
........................................................................ [ 13%]
........................................................................ [ 13%]
........................................................................ [ 13%]
........................................................................ [ 13%]
........................................................................ [ 13%]
........................................................................ [ 13%]
........................................................................ [ 13%]
........................................................................ [ 14%]
........................................................................ [ 14%]
........................................................................ [ 14%]
........................................................................ [ 14%]
........................................................................ [ 14%]
........................................................................ [ 14%]
........................................................................ [ 14%]
........................................................................ [ 14%]
........................................................................ [ 14%]
........................................................................ [ 14%]
........................................................................ [ 14%]
........................................................................ [ 15%]
........................................................................ [ 15%]
........................................................................ [ 15%]
........................................................................ [ 15%]
........................................................................ [ 15%]
........................................................................ [ 15%]
........................................................................ [ 15%]
........................................................................ [ 15%]
........................................................................ [ 15%]
........................................................................ [ 15%]
............................s........................................... [ 16%]
........................................................................ [ 16%]
........................................................................ [ 16%]
........................................................................ [ 16%]
........................................................................ [ 16%]
........................................................................ [ 16%]
........................................................................ [ 16%]
........................................................................ [ 16%]
........................................................................ [ 16%]
........................................................................ [ 16%]
........................................................................ [ 17%]
........................................................................ [ 17%]
........................................................................ [ 17%]
........................................................................ [ 17%]
........................................................................ [ 17%]
........................................................................ [ 17%]
........................................................................ [ 17%]
........................................................................ [ 17%]
........................................................................ [ 17%]
........................................................................ [ 17%]
........................................................................ [ 18%]
........................................................................ [ 18%]
........................................................................ [ 18%]
........................................................................ [ 18%]
........................................................................ [ 18%]
........................................................................ [ 18%]
........................................................................ [ 18%]
........................................................................ [ 18%]
........................................................................ [ 18%]
........................................................................ [ 18%]
........................................................................ [ 19%]
........................................................................ [ 19%]
........................................................................ [ 19%]
........................................................................ [ 19%]
........................................................................ [ 19%]
........................................................................ [ 19%]
........................................................................ [ 19%]
........................................................................ [ 19%]
........................................................................ [ 19%]
........................................................................ [ 19%]
........................................................................ [ 20%]
........................................................................ [ 20%]
........................................................................ [ 20%]
........................................................................ [ 20%]
........................................................................ [ 20%]
........................................................................ [ 20%]
........................................................................ [ 20%]
........................................................................ [ 20%]
........................................................................ [ 20%]
........................................................................ [ 20%]
........................................................................ [ 21%]
........................................................................ [ 21%]
........................................................................ [ 21%]
........................................................................ [ 21%]
........................................................................ [ 21%]
........................................................................ [ 21%]
........................................................................ [ 21%]
........................................................................ [ 21%]
........................................................................ [ 21%]
........................................................................ [ 21%]
........................................................................ [ 21%]
........................................................................ [ 22%]
........................................................................ [ 22%]
........................................................................ [ 22%]
........................................................................ [ 22%]
........................................................................ [ 22%]
........................................................................ [ 22%]
........................................................................ [ 22%]
........................................................................ [ 22%]
........................................................................ [ 22%]
........................................................................ [ 22%]
........................................................................ [ 23%]
........................................................................ [ 23%]
........................................................................ [ 23%]
........................................................................ [ 23%]
........................................................................ [ 23%]
........................................................................ [ 23%]
........................................................................ [ 23%]
........................................................................ [ 23%]
........................................................................ [ 23%]
........................................................................ [ 23%]
........................................................................ [ 24%]
........................................................................ [ 24%]
........................................................................ [ 24%]
........................................................................ [ 24%]
........................................................................ [ 24%]
........................................................................ [ 24%]
........................................................................ [ 24%]
........................................................................ [ 24%]
........................................................................ [ 24%]
........................................................................ [ 24%]
........................................................................ [ 25%]
........................................................................ [ 25%]
........................................................................ [ 25%]
........................................................................ [ 25%]
........................................................................ [ 25%]
........................................................................ [ 25%]
........................................................................ [ 25%]
........................................................................ [ 25%]
........................................................................ [ 25%]
........................................................................ [ 25%]
........................................................................ [ 26%]
........................................................................ [ 26%]
........................................................................ [ 26%]
........................................................................ [ 26%]
........................................................................ [ 26%]
........................................................................ [ 26%]
........................................................................ [ 26%]
........................................................................ [ 26%]
........................................................................ [ 26%]
........................................................................ [ 26%]
........................................................................ [ 27%]
........................................................................ [ 27%]
........................................................................ [ 27%]
........................................................................ [ 27%]
........................................................................ [ 27%]
........................................................................ [ 27%]
........................................................................ [ 27%]
........................................................................ [ 27%]
........................................................................ [ 27%]
........................................................................ [ 27%]
........................................................................ [ 28%]
........................................................................ [ 28%]
........................................................................ [ 28%]
........................................................................ [ 28%]
........................................................................ [ 28%]
........................................................................ [ 28%]
........................................................................ [ 28%]
........................................................................ [ 28%]
........................................................................ [ 28%]
........................................................................ [ 28%]
........................................................................ [ 28%]
........................................................................ [ 29%]
........................................................................ [ 29%]
........................................................................ [ 29%]
........................................................................ [ 29%]
........................................................................ [ 29%]
........................................................................ [ 29%]
........................................................................ [ 29%]
........................................................................ [ 29%]
........................................................................ [ 29%]
........................................................................ [ 29%]
........................................................................ [ 30%]
........................................................................ [ 30%]
........................................................................ [ 30%]
........................................................................ [ 30%]
........................................................................ [ 30%]
........................................................................ [ 30%]
........................................................................ [ 30%]
........................................................................ [ 30%]
........................................................................ [ 30%]
........................................................................ [ 30%]
........................................................................ [ 31%]
........................................................................ [ 31%]
........................................................................ [ 31%]
........................................................................ [ 31%]
........................................................................ [ 31%]
........................................................................ [ 31%]
........................................................................ [ 31%]
........................................................................ [ 31%]
........................................................................ [ 31%]
........................................................................ [ 31%]
........................................................................ [ 32%]
........................................................................ [ 32%]
........................................................................ [ 32%]
........................................................................ [ 32%]
........................................................................ [ 32%]
........................................................................ [ 32%]
........................................................................ [ 32%]
........................................................................ [ 32%]
........................................................................ [ 32%]
........................................................................ [ 32%]
........................................................................ [ 33%]
........................................................................ [ 33%]
........................................................................ [ 33%]
........................................................................ [ 33%]
........................................................................ [ 33%]
........................................................................ [ 33%]
........................................................................ [ 33%]
........................................................................ [ 33%]
........................................................................ [ 33%]
........................................................................ [ 33%]
........................................................................ [ 34%]
........................................................................ [ 34%]
........................................................................ [ 34%]
........................................................................ [ 34%]
........................................................................ [ 34%]
........................................................................ [ 34%]
........................................................................ [ 34%]
........................................................................ [ 34%]
........................................................................ [ 34%]
........................................................................ [ 34%]
........................................................................ [ 35%]
........................................................................ [ 35%]
........................................................................ [ 35%]
........................................................................ [ 35%]
........................................................................ [ 35%]
........................................................................ [ 35%]
........................................................................ [ 35%]
........................................................................ [ 35%]
........................................................................ [ 35%]
........................................................................ [ 35%]
........................................................................ [ 36%]
........................................................................ [ 36%]
........................................................................ [ 36%]
........................................................................ [ 36%]
........................................................................ [ 36%]
........................................................................ [ 36%]
........................................................................ [ 36%]
........................................................................ [ 36%]
........................................................................ [ 36%]
........................................................................ [ 36%]
........................................................................ [ 36%]
........................................................................ [ 37%]
........................................................................ [ 37%]
...........................................................s............ [ 37%]
........................................................................ [ 37%]
........................................................................ [ 37%]
........................................................................ [ 37%]
........................................................................ [ 37%]
........................................................................ [ 37%]
........................................................................ [ 37%]
........................................................................ [ 37%]
........................................................................ [ 38%]
........................................................................ [ 38%]
........................................................................ [ 38%]
........................................................................ [ 38%]
........................................................................ [ 38%]
........................................................................ [ 38%]
........................................................................ [ 38%]
........................................................................ [ 38%]
........................................................................ [ 38%]
........................................................................ [ 38%]
........................................................................ [ 39%]
........................................................................ [ 39%]
........................................................................ [ 39%]
........................................................................ [ 39%]
........................................................................ [ 39%]
........................................................................ [ 39%]
........................................................................ [ 39%]
...............................................................s........ [ 39%]
........................................................................ [ 39%]
........................................................................ [ 39%]
........................................................................ [ 40%]
........................................................................ [ 40%]
........................................................................ [ 40%]
........................................................................ [ 40%]
........................................................................ [ 40%]
........................................................................ [ 40%]
........................................................................ [ 40%]
........................................................................ [ 40%]
........................................................................ [ 40%]
........................................................................ [ 40%]
........................................................................ [ 41%]
........................................................................ [ 41%]
........................................................................ [ 41%]
........................................................................ [ 41%]
........................................................................ [ 41%]
........................................................................ [ 41%]
........................................................................ [ 41%]
........................................................................ [ 41%]
........................................................................ [ 41%]
........................................................................ [ 41%]
........................................................................ [ 42%]
........................................................................ [ 42%]
........................................................................ [ 42%]
........................................................................ [ 42%]
........................................................................ [ 42%]
........................................................................ [ 42%]
........................................................................ [ 42%]
........................................................................ [ 42%]
........................................................................ [ 42%]
........................................................................ [ 42%]
........................................................................ [ 43%]
........................................................................ [ 43%]
........................................................................ [ 43%]
........................................................................ [ 43%]
........................................................................ [ 43%]
........................................................................ [ 43%]
........................................................................ [ 43%]
........................................................................ [ 43%]
........................................................................ [ 43%]
........................................................................ [ 43%]
........................................................................ [ 43%]
........................................................................ [ 44%]
........................................................................ [ 44%]
........................................................................ [ 44%]
........................................................................ [ 44%]
........................................................................ [ 44%]
........................................................................ [ 44%]
........................................................................ [ 44%]
........................................................................ [ 44%]
........................................................................ [ 44%]
........................................................................ [ 44%]
........................................................................ [ 45%]
........................................................................ [ 45%]
........................................................................ [ 45%]
........................................................................ [ 45%]
........................................................................ [ 45%]
........................................................................ [ 45%]
........................................................................ [ 45%]
........................................................................ [ 45%]
........................................................................ [ 45%]
........................................................................ [ 45%]
........................................................................ [ 46%]
........................................................................ [ 46%]
........................................................................ [ 46%]
........................................................................ [ 46%]
........................................................................ [ 46%]
........................................................................ [ 46%]
........................................................................ [ 46%]
........................................................................ [ 46%]
........................................................................ [ 46%]
........................................................................ [ 46%]
........................................................................ [ 47%]
........................................................................ [ 47%]
........................................................................ [ 47%]
........................................................................ [ 47%]
........................................................................ [ 47%]
........................................................................ [ 47%]
........................................................................ [ 47%]
........................................................................ [ 47%]
........................................................................ [ 47%]
........................................................................ [ 47%]
........................................................................ [ 48%]
........................................................................ [ 48%]
........................................................................ [ 48%]
........................................................................ [ 48%]
........................................................................ [ 48%]
........................................................................ [ 48%]
........................................................................ [ 48%]
........................................................................ [ 48%]
........................................................................ [ 48%]
........................................................................ [ 48%]
........................................................................ [ 49%]
........................................................................ [ 49%]
........................................................................ [ 49%]
........................................................................ [ 49%]
........................................................................ [ 49%]
........................................................................ [ 49%]
........................................................................ [ 49%]
........................................................................ [ 49%]
........................................................................ [ 49%]
........................................................................ [ 49%]
........................................................................ [ 50%]
........................................................................ [ 50%]
........................................................................ [ 50%]
........................................................................ [ 50%]
........................................................................ [ 50%]
........................................................................ [ 50%]
........................................................................ [ 50%]
........................................................................ [ 50%]
........................................................................ [ 50%]
........................................................................ [ 50%]
........................................................................ [ 50%]
........................................................................ [ 51%]
........................................................................ [ 51%]
........................................................................ [ 51%]
........................................................................ [ 51%]
........................................................................ [ 51%]
........................................................................ [ 51%]
........................................................................ [ 51%]
........................................................................ [ 51%]
........................................................................ [ 51%]
........................................................................ [ 51%]
........................................................................ [ 52%]
........................................................................ [ 52%]
........................................................................ [ 52%]
........................................................................ [ 52%]
........................................................................ [ 52%]
........................................................................ [ 52%]
........................................................................ [ 52%]
........................................................................ [ 52%]
........................................................................ [ 52%]
........................................................................ [ 52%]
........................................................................ [ 53%]
........................................................................ [ 53%]
........................................................................ [ 53%]
........................................................................ [ 53%]
........................................................................ [ 53%]
........................................................................ [ 53%]
........................................................................ [ 53%]
........................................................................ [ 53%]
........................................................................ [ 53%]
........................................................................ [ 53%]
........................................................................ [ 54%]
........................................................................ [ 54%]
........................................................................ [ 54%]
........................................................................ [ 54%]
........................................................................ [ 54%]
........................................................................ [ 54%]
........................................................................ [ 54%]
........................................................................ [ 54%]
........................................................................ [ 54%]
........................................................................ [ 54%]
........................................................................ [ 55%]
........................................................................ [ 55%]
........................................................................ [ 55%]
........................................................................ [ 55%]
........................................................................ [ 55%]
........................................................................ [ 55%]
........................................................................ [ 55%]
........................................................................ [ 55%]
........................................................................ [ 55%]
........................................................................ [ 55%]
........................................................................ [ 56%]
........................................................................ [ 56%]
........................................................................ [ 56%]
........................................................................ [ 56%]
........................................................................ [ 56%]
........................................................................ [ 56%]
........................................................................ [ 56%]
........................................................................ [ 56%]
........................................................................ [ 56%]
........................................................................ [ 56%]
........................................................................ [ 57%]
........................................................................ [ 57%]
........................................................................ [ 57%]
........................................................................ [ 57%]
........................................................................ [ 57%]
........................................................................ [ 57%]
........................................................................ [ 57%]
........................................................................ [ 57%]
........................................................................ [ 57%]
........................................................................ [ 57%]
........................................................................ [ 57%]
.......................................................s................ [ 58%]
........................................................................ [ 58%]
........................................................................ [ 58%]
........................................................................ [ 58%]
........................................................................ [ 58%]
........................................................................ [ 58%]
........................................................................ [ 58%]
........................................................................ [ 58%]
........................................................................ [ 58%]
........................................................................ [ 58%]
........................................................................ [ 59%]
........................................................................ [ 59%]
........................................................................ [ 59%]
........................................................................ [ 59%]
........................................................................ [ 59%]
........................................................................ [ 59%]
........................................................................ [ 59%]
........................................................................ [ 59%]
........................................................................ [ 59%]
........................................................................ [ 59%]
........................................................................ [ 60%]
........................................................................ [ 60%]
........................................................................ [ 60%]
........................................................................ [ 60%]
........................................................................ [ 60%]
........................................................................ [ 60%]
........................................................................ [ 60%]
........................................................................ [ 60%]
........................................................................ [ 60%]
........................................................................ [ 60%]
........................................................................ [ 61%]
........................................................................ [ 61%]
........................................................................ [ 61%]
........................................................................ [ 61%]
........................................................................ [ 61%]
........................................................................ [ 61%]
........................................................................ [ 61%]
........................................................................ [ 61%]
........................................................................ [ 61%]
........................................................................ [ 61%]
........................................................................ [ 62%]
...........................ssss......................................... [ 62%]
........................................................................ [ 62%]
........................................................................ [ 62%]
........................................................................ [ 62%]
........................................................................ [ 62%]
........................................................................ [ 62%]
........................................................................ [ 62%]
........................................................................ [ 62%]
........................................................................ [ 62%]
........................................................................ [ 63%]
........................................................................ [ 63%]
........................................................................ [ 63%]
........................................................................ [ 63%]
........................................................................ [ 63%]
........................................................................ [ 63%]
........................................................................ [ 63%]
........................................................................ [ 63%]
........................................................................ [ 63%]
........................................................................ [ 63%]
........................................................................ [ 64%]
........................................................................ [ 64%]
........................................................................ [ 64%]
........................................................................ [ 64%]
........................................................................ [ 64%]
........................................................................ [ 64%]
........................................................................ [ 64%]
........................................................................ [ 64%]
........................................................................ [ 64%]
........................................................................ [ 64%]
........................................................................ [ 65%]
........................................................................ [ 65%]
........................................................................ [ 65%]
........................................................................ [ 65%]
........................................................................ [ 65%]
........................................................................ [ 65%]
........................................................................ [ 65%]
........................................................................ [ 65%]
........................................................................ [ 65%]
........................................................................ [ 65%]
........................................................................ [ 65%]
........................................................................ [ 66%]
........................................................................ [ 66%]
........................................................................ [ 66%]
........................................................................ [ 66%]
........................................................................ [ 66%]
........................................................................ [ 66%]
.......................s................................................ [ 66%]
........................................................................ [ 66%]
........................................................................ [ 66%]
........................................................................ [ 66%]
........................................................................ [ 67%]
........................................................................ [ 67%]
........................................................................ [ 67%]
........................................................................ [ 67%]
........................................................................ [ 67%]
........................................................................ [ 67%]
........................................................................ [ 67%]
........................................................................ [ 67%]
........................................................................ [ 67%]
........................................................................ [ 67%]
........................................................................ [ 68%]
........................................................................ [ 68%]
........................................................................ [ 68%]
........................................................................ [ 68%]
........................................................................ [ 68%]
........................................................................ [ 68%]
........................................................................ [ 68%]
........................................................................ [ 68%]
........................................................................ [ 68%]
........................................................................ [ 68%]
........................................................................ [ 69%]
........................................................................ [ 69%]
........................................................................ [ 69%]
........................................................................ [ 69%]
........................................................................ [ 69%]
........................................................................ [ 69%]
........................................................................ [ 69%]
........................................................................ [ 69%]
........................................................................ [ 69%]
........................................................................ [ 69%]
..................................s.s..s.s.............................. [ 70%]
........................................................................ [ 70%]
........................................................................ [ 70%]
........................................................................ [ 70%]
........................................................................ [ 70%]
........................................................................ [ 70%]
........................................................................ [ 70%]
........................................................................ [ 70%]
........................................................................ [ 70%]
........................................................................ [ 70%]
........................................................................ [ 71%]
........................................................................ [ 71%]
........................................................................ [ 71%]
........................................................................ [ 71%]
........................................................................ [ 71%]
........................................................................ [ 71%]
........................................................................ [ 71%]
........................................................................ [ 71%]
........................................................................ [ 71%]
........................................................................ [ 71%]
........................................................................ [ 72%]
........................................................................ [ 72%]
........................................................................ [ 72%]
........................................................................ [ 72%]
........................................................................ [ 72%]
........................................................................ [ 72%]
........................................................................ [ 72%]
........................................................................ [ 72%]
........................................................................ [ 72%]
........................................................................ [ 72%]
........................................................................ [ 72%]
........................................................................ [ 73%]
........................................................................ [ 73%]
........................................................................ [ 73%]
........................................................................ [ 73%]
........................................................................ [ 73%]
........................................................................ [ 73%]
........................................................................ [ 73%]
........................................................................ [ 73%]
........................................................................ [ 73%]
........................................................................ [ 73%]
........................................................................ [ 74%]
........................................................................ [ 74%]
........................................................................ [ 74%]
........................................................................ [ 74%]
........................................................................ [ 74%]
........................................................................ [ 74%]
........................................................................ [ 74%]
........................................................................ [ 74%]
........................................................................ [ 74%]
........................................................................ [ 74%]
........................................................................ [ 75%]
........................................................................ [ 75%]
........................................................................ [ 75%]
........................................................................ [ 75%]
........................................................................ [ 75%]
........................................................................ [ 75%]
........................................................................ [ 75%]
........................................................................ [ 75%]
........................................................................ [ 75%]
........................................................................ [ 75%]
........................................................................ [ 76%]
........................................................................ [ 76%]
........................................................................ [ 76%]
........................................................................ [ 76%]
........................................................................ [ 76%]
........................................................................ [ 76%]
........................................................................ [ 76%]
........................................................................ [ 76%]
........................................................................ [ 76%]
........................................................................ [ 76%]
........................................................................ [ 77%]
........................................................................ [ 77%]
........................................................................ [ 77%]
........................................................................ [ 77%]
........................................................................ [ 77%]
........................................................................ [ 77%]
........................................................................ [ 77%]
........................................................................ [ 77%]
........................................................................ [ 77%]
........................................................................ [ 77%]
........................................................................ [ 78%]
........................................................................ [ 78%]
........................................................................ [ 78%]
........................................................................ [ 78%]
........................................................................ [ 78%]
........................................................................ [ 78%]
........................................................................ [ 78%]
........................................................................ [ 78%]
........................................................................ [ 78%]
........................................................................ [ 78%]
........................................................................ [ 79%]
........................................................................ [ 79%]
........................................................................ [ 79%]
........................................................................ [ 79%]
........................................................................ [ 79%]
........................................................................ [ 79%]
........................................................................ [ 79%]
........................................................................ [ 79%]
........................................................................ [ 79%]
........................................................................ [ 79%]
........................................................................ [ 79%]
........................................................s............... [ 80%]
........................................................................ [ 80%]
........................................................................ [ 80%]
........................................................................ [ 80%]
........................................................................ [ 80%]
........................................................................ [ 80%]
........................................................................ [ 80%]
........................................................................ [ 80%]
........................................................................ [ 80%]
........................................................................ [ 80%]
........................................................................ [ 81%]
........................................................................ [ 81%]
........................................................................ [ 81%]
........................................................................ [ 81%]
........................................................................ [ 81%]
........................................................................ [ 81%]
........................................................................ [ 81%]
........................................................................ [ 81%]
........................................................................ [ 81%]
........................................................................ [ 81%]
........................................................................ [ 82%]
........................................................................ [ 82%]
........................................................................ [ 82%]
........................................................................ [ 82%]
........................................................................ [ 82%]
........................................................................ [ 82%]
........................................................................ [ 82%]
........................................................................ [ 82%]
........................................................................ [ 82%]
........................................................................ [ 82%]
........................................................................ [ 83%]
........................................................................ [ 83%]
........................................................................ [ 83%]
........................................................................ [ 83%]
........................................................................ [ 83%]
........................................................................ [ 83%]
........................................................................ [ 83%]
........................................................................ [ 83%]
........................................................................ [ 83%]
........................................................................ [ 83%]
........................................................................ [ 84%]
........................................................................ [ 84%]
........................................................................ [ 84%]
........................................................................ [ 84%]
........................................................................ [ 84%]
........................................................................ [ 84%]
........................................................................ [ 84%]
........................................................................ [ 84%]
........................................................................ [ 84%]
........................................................................ [ 84%]
........................................................................ [ 85%]
........................................................................ [ 85%]
........................................................................ [ 85%]
..................s..................................................... [ 85%]
........................................................................ [ 85%]
........................................................................ [ 85%]
........................................................................ [ 85%]
........................................................................ [ 85%]
........................................................................ [ 85%]
........................................................................ [ 85%]
........................................................................ [ 86%]
........................................................................ [ 86%]
........................................................................ [ 86%]
........................................................................ [ 86%]
........................................................................ [ 86%]
........................................................................ [ 86%]
...................F...F....F.......F........F.......................... [ 86%]
........................................................................ [ 86%]
........................................................................ [ 86%]
........................................................................ [ 86%]
........................................................................ [ 86%]
........................................................................ [ 87%]
........................................................................ [ 87%]
........................................................................ [ 87%]
........................................................................ [ 87%]
........................................................................ [ 87%]
........................................................................ [ 87%]
........................................................................ [ 87%]
........................................................................ [ 87%]
........................................................................ [ 87%]
........................................................................ [ 87%]
........................................................................ [ 88%]
........................................................................ [ 88%]
........................................................................ [ 88%]
........................................................................ [ 88%]
........................................................................ [ 88%]
........................................................................ [ 88%]
........................................................................ [ 88%]
........................................................................ [ 88%]
........................................................................ [ 88%]
........................................................................ [ 88%]
........................................................................ [ 89%]
........................................................................ [ 89%]
........................................................................ [ 89%]
........................................................................ [ 89%]
........................................................................ [ 89%]
........................................................................ [ 89%]
........................................................................ [ 89%]
........................................................................ [ 89%]
........................................................................ [ 89%]
........................................................................ [ 89%]
........................................................................ [ 90%]
........................................................................ [ 90%]
........................................................................ [ 90%]
........................................................................ [ 90%]
........................................................................ [ 90%]
........................................................................ [ 90%]
........................................................................ [ 90%]
........................................................................ [ 90%]
........................................................................ [ 90%]
........................................................................ [ 90%]
........................................................................ [ 91%]
........................................................................ [ 91%]
........................................................................ [ 91%]
........................................................................ [ 91%]
........................................................................ [ 91%]
........................................................................ [ 91%]
........................................................................ [ 91%]
........................................................................ [ 91%]
........................................................................ [ 91%]
........................................................................ [ 91%]
........................................................................ [ 92%]
........................................................................ [ 92%]
........................................................................ [ 92%]
........................................................................ [ 92%]
........................................................................ [ 92%]
........................................................................ [ 92%]
........................................................................ [ 92%]
........................................................................ [ 92%]
........................................................................ [ 92%]
........................................................................ [ 92%]
........................................................................ [ 93%]
........................................................................ [ 93%]
........................................................................ [ 93%]
........................................................................ [ 93%]
........................................................................ [ 93%]
........................................................................ [ 93%]
........................................................................ [ 93%]
........................................................................ [ 93%]
........................................................................ [ 93%]
........................................................................ [ 93%]
........................................................................ [ 94%]
........................................................................ [ 94%]
........................................................................ [ 94%]
........................................................................ [ 94%]
........................................................................ [ 94%]
........................................................................ [ 94%]
........................................................................ [ 94%]
........................................................................ [ 94%]
........................................................................ [ 94%]
........................................................................ [ 94%]
........................................................................ [ 94%]
........................................................................ [ 95%]
........................................................................ [ 95%]
........................................................................ [ 95%]
........................................................................ [ 95%]
........................................................................ [ 95%]
........................................................................ [ 95%]
........................................................................ [ 95%]
..................................................s..................ss. [ 95%]
........................................................................ [ 95%]
........................................................................ [ 95%]
........................................................................ [ 96%]
........................................................................ [ 96%]
........................................................................ [ 96%]
........................................................................ [ 96%]
........................................................................ [ 96%]
........................................................................ [ 96%]
........................................................................ [ 96%]
........................................................................ [ 96%]
........................................................................ [ 96%]
........................................................................ [ 96%]
........................................................................ [ 97%]
........................................................................ [ 97%]
........................................................................ [ 97%]
........................................................................ [ 97%]
........................................................................ [ 97%]
........................................................................ [ 97%]
........................................................................ [ 97%]
........................................................................ [ 97%]
..........................................................F............. [ 97%]
........................................................................ [ 97%]
........................................................................ [ 98%]
........................................................................ [ 98%]
........................................................................ [ 98%]
........................................................................ [ 98%]
........................................................................ [ 98%]
........................................................................ [ 98%]
........................................................................ [ 98%]
........................................................................ [ 98%]
........................................................................ [ 98%]
........................................................................ [ 98%]
........................................................................ [ 99%]
........................................................................ [ 99%]
........................................................................ [ 99%]
........................................................................ [ 99%]
........................................................................ [ 99%]
........................................................................ [ 99%]
........................................................................ [ 99%]
........................................................................ [ 99%]
........................................................................ [ 99%]
..............................................s......................... [ 99%]
..........................................................               [100%]

═══════════════════════════════ inline-snapshot ════════════════════════════════
INFO: inline-snapshot was disabled because you used xdist. This means that tests
with snapshots will continue to run, but snapshot(x) will only return x and 
inline-snapshot will not be able to fix snapshots or generate reports.


=================================== FAILURES ===================================
_______________________ test_layers_and_repo_provenance ________________________
[gw4] linux -- Python 3.14.7 /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/.venv/bin/python

config = PosixPath('/var/tmp/sase-9b6bffc7/pytest-of-bryan/pytest-0/popen-gw4/test_layers_and_repo_provenanc0/config/sase.yml')
tmp_path = PosixPath('/var/tmp/sase-9b6bffc7/pytest-of-bryan/pytest-0/popen-gw4/test_layers_and_repo_provenanc0')
monkeypatch = <_pytest.monkeypatch.MonkeyPatch object at 0x7effecbadda0>

    def test_layers_and_repo_provenance(
        config: Path, tmp_path: Path, monkeypatch: pytest.MonkeyPatch
    ) -> None:
        config.write_text(
            "projects:\n  first: org/first\n  second: {repo: org/old, aliases: [old]}\n"
        )
        overlay = config.with_name("sase_overlay.yml")
        overlay.write_text("projects:\n  first: {aliases: [one]}\n  second: gh:org/new\n")
        config.with_name("sase_foreign.yml").write_text(
            "id: {machine_name: other}\nprojects: {first: git:unselected}\n"
        )
        local = tmp_path / "local.yml"
        local.write_text("projects: {first: git:local}\n")
        monkeypatch.setattr(core, "get_local_config_path", lambda: local)
        expected = {
            "first": {"repo": "org/first", "aliases": ["one"]},
            "second": {"repo": "gh:org/new", "aliases": ["old"]},
        }
        assert core.load_merged_config()["projects"] == expected
        assert core.load_merged_config_for_local_path(local)["projects"] == expected
        for locals_ in ([], [local]):
            field = build_config_inventory(local_paths=locals_).field("projects")
            assert field and field.effective_value == expected
        for layer in ("default", "plugin:demo", "local", "local:other.yml"):
            data = ConfigLayer(
                layer, None, True, "concatenate", data={"projects": expected}
            )
            assert "projects" not in serialize_config_layer(data)["value"]
        check = check_config_layers()
        assert any(
            "user-owned" in detail and "projects" in detail for detail in check.details
        )
        first, second = load_configured_projects()
        assert first.source == config and second.source == overlay
>       assert first.aliases == ("one",) and second.aliases == ("old",)
E       AssertionError: assert (() == ('one',)
E         
E         Right contains one more item: 'one'
E         Use -v to get more diff)

tests/project_onboarding/test_configured.py:82: AssertionError
_____________________ test_missing_catalog_cli_and_refresh _____________________
[gw4] linux -- Python 3.14.7 /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/.venv/bin/python

config = PosixPath('/var/tmp/sase-9b6bffc7/pytest-of-bryan/pytest-0/popen-gw4/test_missing_catalog_cli_and_r0/config/sase.yml')
capsys = <_pytest.capture.CaptureFixture object at 0x7effeabed850>
monkeypatch = <_pytest.monkeypatch.MonkeyPatch object at 0x7effeee3bd20>

    def test_missing_catalog_cli_and_refresh(
        config: Path, capsys: pytest.CaptureFixture[str], monkeypatch: pytest.MonkeyPatch
    ) -> None:
        config.write_text("projects:\n  fleet: {repo: 'gh:org/code', aliases: [network]}\n")
        monkeypatch.setattr(
            workspace_provider, "probe_repo", lambda *_: pytest.fail("offline")
        )
        catalog = load_project_tag_catalog()
>       fleet = next(t for t in catalog.targets if t.name == "fleet")
                ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
E       StopIteration

tests/project_onboarding/test_configured.py:93: StopIteration
__________________ test_conflict_invalid_and_skipped_aliases ___________________
[gw4] linux -- Python 3.14.7 /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/.venv/bin/python

config = PosixPath('/var/tmp/sase-9b6bffc7/pytest-of-bryan/pytest-0/popen-gw4/test_conflict_invalid_and_skip0/config/sase.yml')
monkeypatch = <_pytest.monkeypatch.MonkeyPatch object at 0x7effeee38520>

    def test_conflict_invalid_and_skipped_aliases(
        config: Path, monkeypatch: pytest.MonkeyPatch
    ) -> None:
        monkeypatch.setattr(workspace_provider, "detect_workflow_type", lambda _: "git")
        spec = sase_projects_dir() / "here" / "here.sase"
        spec.parent.mkdir(parents=True)
        spec.write_text("PROJECT_NAME: taken\n")
        config.write_text(
            "projects:\n  taken: gh:org/other\n  broken: {aliases: [nope]}\n"
            "  good: {repo: git:good, aliases: [here, free]}\n"
        )
>       assert [row.status for row in load_configured_projects()] == [
            "conflict",
            "invalid",
            "not_set_up",
        ]
E       AssertionError: assert ['invalid', '... 'not_set_up'] == ['conflict', ... 'not_set_up']
E         
E         At index 0 diff: 'invalid' != 'conflict'
E         Use -v to get more diff

tests/project_onboarding/test_configured.py:143: AssertionError
______________ test_bare_git_remains_explicit_and_fields_override ______________
[gw4] linux -- Python 3.14.7 /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/.venv/bin/python

config = PosixPath('/var/tmp/sase-9b6bffc7/pytest-of-bryan/pytest-0/popen-gw4/test_bare_git_remains_explicit0/config/sase.yml')

    def test_bare_git_remains_explicit_and_fields_override(config: Path) -> None:
        config.write_text("projects: {fleet: {repo: 'gh:org/code', aliases: [net]}}\n")
        for ref in ("fleet", "+FLEET", "gh:org/code", "org/code"):
>           request = add._request_from_args(args("add", ref, "-n", "override"))
                      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

tests/project_onboarding/test_configured.py:169: 
_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ 
src/sase/main/project_handler_add.py:248: in _request_from_args
    target = _add_target(
_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ 

raw_ref = 'fleet'
requested = {'name': 'override', 'aliases': [], 'setup': 'auto', 'make_current': False}
reviewed_identity = None, durable = False

    def _add_target(
        raw_ref: str,
        requested: dict[str, Any],
        *,
        reviewed_identity: str | None,
        durable: bool,
    ) -> dict[str, Any]:
        snapshot = load_project_config()
        projects = load_configured_projects(snapshot=snapshot)
        project = configured_by_name(projects, raw_ref.strip())
        if project is None and raw_ref.strip().startswith("+"):
            raise UserRefError(f"Unknown configured project {raw_ref!r}")
        with provider_config(snapshot[0]):
            if project is None and projects:
                try:
                    parsed = parse_user_ref(raw_ref)
                except UserRefError:
                    pass
                else:
                    project = configured_by_target(projects, vars(parsed))
            if reviewed_identity is not None and (
                not project
                or not project.parsed
                or project.parsed.identity_key != reviewed_identity
            ):
                raise UserRefError(
                    "Configured repository changed. Review the project again."
                )
            if project is not None:
                if project.error or not project.parsed:
>                   raise UserRefError(project.error)
E                   sase.project_onboarding.refs.UserRefError: +fleet (gh:org/code): not recognized as a repository reference: 'gh:org/code' Fix this entry under projects in your SASE config.

src/sase/main/project_handler_add.py:385: UserRefError
_________ test_project_config_cannot_redirect_parse_probe_or_checkout __________
[gw4] linux -- Python 3.14.7 /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/.venv/bin/python

config = PosixPath('/var/tmp/sase-9b6bffc7/pytest-of-bryan/pytest-0/popen-gw4/test_project_config_cannot_red0/config/sase.yml')
tmp_path = PosixPath('/var/tmp/sase-9b6bffc7/pytest-of-bryan/pytest-0/popen-gw4/test_project_config_cannot_red0')
monkeypatch = <_pytest.monkeypatch.MonkeyPatch object at 0x7effeee3b1c0>

    def test_project_config_cannot_redirect_parse_probe_or_checkout(
        config: Path, tmp_path: Path, monkeypatch: pytest.MonkeyPatch
    ) -> None:
        from sase.workspace_provider._hookspec import RepoProbe
    
        config.write_text("projects: {fleet: gh:org/code}\n")
        local = tmp_path / "local.yml"
        monkeypatch.setattr(core, "get_local_config_path", lambda: local)
        monkeypatch.setattr(
            core, "_trusted_effective_local_layer", lambda _path, data: (data, None)
        )
        observed = []
    
        def probe(workflow: str, ref: str) -> RepoProbe:
            parsed = workspace_provider.parse_repo_ref(workflow, ref)
            assert parsed
            observed.append(("probe", parsed.host))
            return RepoProbe(status="found", parsed=parsed, sase_managed=True)
    
        def checkout(ref: str, workflow: str) -> None:
            parsed = workspace_provider.parse_repo_ref(workflow, ref)
            assert parsed
            observed.append(("checkout", parsed.host))
            raise ValueError("stop before cloning")
    
        monkeypatch.setattr(workspace_provider, "probe_repo", probe)
        monkeypatch.setattr(workspace_provider, "resolve_ref", checkout)
        for host in ("first.example.org", "second.example.org"):
            local.write_text(f"github_hosts: [{host}]\nprojects: {{fleet: git:redirect}}\n")
            core.clear_config_cache()
            assert core.load_merged_config()["github_hosts"] == [host]
            resolver = AddRepoResolver.load()
            preview = resolver.parse("gh", "org/code")
>           assert preview and preview.host == "github.com"
E           assert (None)

tests/project_onboarding/test_configured.py:255: AssertionError
_____________ test_a_cut_off_command_is_handed_over_once[shutdown] _____________
[gw2] linux -- Python 3.14.7 /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/.venv/bin/python

world = <tests.fakey._reboot_harness.RebootHarness object at 0x7f883bdced70>
power_cut = False

    @pytest.mark.parametrize("power_cut", [False, True], ids=["shutdown", "power-cut"])
    def test_a_cut_off_command_is_handed_over_once(
        world: RebootHarness, power_cut: bool
    ) -> None:
        world.start_host()
        world.script(
            "builder",
            world.watches("echo half way; sleep 600", next_step="Report the build."),
        )
        world.script("quiet", world.watches("echo collecting; sleep 600"))
>       world.launch_prompts("%id:builder\nBuild it.", "%id:quiet\nLook around.")

/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/tests/fakey/test_reboot_e2e.py:163: 
_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ 

self = <tests.fakey._reboot_harness.RebootHarness object at 0x7f883bdced70>
prompts = ('%id:builder\nBuild it.', '%id:quiet\nLook around.')

    def launch_prompts(self, *prompts: str) -> None:
        """Launch an agent from each prompt, all at the same time."""
        started = [
            self.person_starts("run", self._addressed(prompt)) for prompt in prompts
        ]
        for process in started:
            stdout, stderr = process.communicate(timeout=4 * LOAD_TOLERANT_TIMEOUT)
>           assert process.returncode == 0, stdout + stderr
                   ^^^^^^^^^^^^^^^^^^^^^^^
E           AssertionError: Error: git config --local gc.pruneExpire never failed in /var/tmp/sase-9b6bffc7/pytest-of-bryan/pytest-0/popen-gw2/test_a_cut_off_command_is_hand0/primary: error: could not lock config file .git/config: File exists

/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/tests/fakey/_reboot_harness.py:458: AssertionError
=============================== warnings summary ===============================
.venv/lib/python3.14/site-packages/_pytest/config/__init__.py:885: 10 warnings
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/.venv/lib/python3.14/site-packages/_pytest/config/__init__.py:885: PytestAssertRewriteWarning: Module already imported so cannot be rewritten; tests.ace.tui.command_line._completion_sources_shared
    self.import_plugin(import_spec)

.venv/lib/python3.14/site-packages/_pytest/config/__init__.py:885: 10 warnings
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/.venv/lib/python3.14/site-packages/_pytest/config/__init__.py:885: PytestAssertRewriteWarning: Module already imported so cannot be rewritten; tests.ace.tui._bench_tui_jk_helpers
    self.import_plugin(import_spec)

.venv/lib/python3.14/site-packages/_pytest/config/__init__.py:885: 10 warnings
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/.venv/lib/python3.14/site-packages/_pytest/config/__init__.py:885: PytestAssertRewriteWarning: Module already imported so cannot be rewritten; tests.monitor._no_new_receipt
    self.import_plugin(import_spec)

.venv/lib/python3.14/site-packages/_pytest/config/__init__.py:885: 10 warnings
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/.venv/lib/python3.14/site-packages/_pytest/config/__init__.py:885: PytestAssertRewriteWarning: Module already imported so cannot be rewritten; tests._axe_lumberjack_fixtures
    self.import_plugin(import_spec)

tests/agents_sync/test_publication_job.py::test_sigkilled_publisher_leaves_request_active_and_releases_locks
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/multiprocessing/popen_fork.py:76: DeprecationWarning: This process (pid=1628235) is multi-threaded, use of fork() may lead to deadlocks in the child.
    self.pid = os.fork()

tests/test_run_agent_runner_bootstrap_errors.py::test_preprocessing_failure_records_failed_done_and_finalizes
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_run_agent_runner_bootstrap_errors.py::test_preprocessing_failure_records_failed_done_and_finalizes changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23' to '<deleted>'; restored it.
    next(it)

tests/test_run_agent_runner_bootstrap_errors.py::test_refreshed_bootstrap_preserves_phase_launch_metadata
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_run_agent_runner_bootstrap_errors.py::test_refreshed_bootstrap_preserves_phase_launch_metadata changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23' to '<deleted>'; restored it.
    next(it)

tests/test_run_agent_runner_bootstrap_errors.py::test_user_kill_during_bootstrap_preserves_exit_and_skips_error_recording
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_run_agent_runner_bootstrap_errors.py::test_user_kill_during_bootstrap_preserves_exit_and_skips_error_recording changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23' to '<deleted>'; restored it.
    next(it)

tests/test_run_agent_runner_clan_summary_refresh.py::test_successful_post_preparation_summary_survives_later_metadata_write
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_run_agent_runner_clan_summary_refresh.py::test_successful_post_preparation_summary_survives_later_metadata_write changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23' to '<deleted>'; restored it.
    next(it)

tests/test_run_agent_runner_clan_summary_refresh.py::test_unsuccessful_post_preparation_summary_keeps_earlier_success
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_run_agent_runner_clan_summary_refresh.py::test_unsuccessful_post_preparation_summary_keeps_earlier_success changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23' to '<deleted>'; restored it.
    next(it)

tests/test_run_agent_runner_clan_summary_refresh.py::test_failed_task_refresh_keeps_the_card_when_the_record_is_unreadable
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_run_agent_runner_clan_summary_refresh.py::test_failed_task_refresh_keeps_the_card_when_the_record_is_unreadable changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23' to '<deleted>'; restored it.
    next(it)

tests/test_run_agent_runner_clan_summary_refresh.py::test_successful_refresh_upgrades_a_first_fallback_everywhere
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_run_agent_runner_clan_summary_refresh.py::test_successful_refresh_upgrades_a_first_fallback_everywhere changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23' to '<deleted>'; restored it.
    next(it)

tests/ace/tui/command_line/test_completion_fixes.py::test_cursor_move_during_a_fetch_drops_the_result
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/src/sase/legacy_xprompt_syntax.py:94: RuntimeWarning: coroutine '_record_history_async.<locals>._record' was never awaited
    result = binding(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_notification_modal_tab_order.py::test_on_mount_highlights_first_visible_row_when_initial_is_hidden
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/src/sase/ace/tui/modals/notification_modal_snooze_status.py:136: RuntimeWarning: coroutine 'Timer._run_timer' was never awaited
    self._snooze_status_timer = None
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/ace/tui/command_line/test_panel_shell_pilot.py::test_grammar_ready_refreshes_open_empty_panel_without_a_keystroke
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/src/sase/config/loading.py:93: RuntimeWarning: coroutine '_recheck_grammar_key' was never awaited
    payload = binding(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/ace/tui/command_line/test_panel_shell_pilot.py::test_submit_happy_path_settles_on_exit_completion
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/json/decoder.py:361: RuntimeWarning: coroutine '_record_history_async.<locals>._record' was never awaited
    obj, end = self.scan_once(s, idx)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_agent_auto_restart_readopt_e2e.py::test_a_torn_monitor_handoff_starts_again_by_itself[0-settled_ok-False]
tests/test_agent_auto_restart_readopt_e2e.py::test_a_torn_monitor_handoff_starts_again_by_itself[0-settled_ok-True]
tests/test_agent_auto_restart_readopt_e2e.py::test_a_torn_monitor_handoff_starts_again_by_itself[7-settled_failed-False]
tests/test_agent_auto_restart_readopt_e2e.py::test_a_torn_monitor_handoff_starts_again_by_itself[7-settled_failed-True]
tests/test_axe_chop_bead_task_triage_admission_resume.py::test_kill_during_lease_preparation_ends_with_one_proc[job]
tests/test_axe_chop_bead_task_triage_admission_resume.py::test_kill_during_lease_preparation_ends_with_one_proc[triage]
tests/test_axe_chop_bead_task_triage_admission_resume.py::test_kill_just_after_the_marker_never_submits_again
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/multiprocessing/popen_fork.py:76: DeprecationWarning: This process (pid=1628375) is multi-threaded, use of fork() may lead to deadlocks in the child.
    self.pid = os.fork()

tests/ace/tui/command_line/test_panel_shell_submit.py::test_tail_polling_never_touches_message_pump
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/tests/ace/tui/command_line/test_panel_shell_submit.py:175: DeprecationWarning: 'asyncio.iscoroutinefunction' is deprecated and slated for removal in Python 3.16; use inspect.iscoroutinefunction() instead
    assert asyncio.iscoroutinefunction(CommandLineTranscript._tail_loop)

tests/ace/tui/command_line/test_run_policies.py::test_foreground_submit_runs_in_terminal_and_records
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/json/decoder.py:361: RuntimeWarning: coroutine 'CommandLineScreenSubmissionMixin._record_local_history.<locals>._record' was never awaited
    obj, end = self.scan_once(s, idx)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/ace/tui/command_line/test_transcript_blocks_actions.py::test_v_opens_pager_for_selected_block
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/.venv/lib/python3.14/site-packages/_pytest/unraisableexception.py:67: PytestUnraisableExceptionWarning: Exception ignored while finalizing coroutine <coroutine object CommandLineScreenSubmissionMixin._submit_worker at 0x7f0b817cb3d0>: None
  
  Traceback (most recent call last):
    File "<string>", line 1, in <lambda>
  KeyError: '__import__'
  
  
    warnings.warn(pytest.PytestUnraisableExceptionWarning(msg))

tests/test_staged_reconcile_crashes.py::test_gate_publication_survives_process_death_before_outer_receipt
tests/test_staged_reconcile_crashes.py::test_monitor_submit_survives_process_death_and_scheduler_reuses_proc
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/multiprocessing/popen_fork.py:76: DeprecationWarning: This process (pid=1628538) is multi-threaded, use of fork() may lead to deadlocks in the child.
    self.pid = os.fork()

tests/ace/tui/command_line/test_transcript_blocks_actions.py::test_p_opens_procs_with_focus_target
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/json/decoder.py:361: RuntimeWarning: coroutine 'CommandLineScreen._load_tail_worker' was never awaited
    obj, end = self.scan_once(s, idx)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/axe/test_axe_chop_batch_store.py::test_stale_and_live_ownership
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/tests/axe/test_axe_chop_batch_store.py:220: DeprecationWarning: This process (pid=1628235) is multi-threaded, use of fork() may lead to deadlocks in the child.
    pid = os.fork()

tests/ace/tui/command_line/test_transcript_scroll.py::test_panel_opens_anchored_at_bottom
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/src/sase/main/parser_gettext.py:54: RuntimeWarning: coroutine 'CommandLineScreenSubmissionMixin._submit_worker' was never awaited
    tuple(os.environ.get(key) for key in _GETTEXT_ENV_KEYS)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/axe/test_run_agent_exec_attempts_integration.py::test_retry_branch_snapshots_failed_attempt
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/axe/test_run_agent_exec_attempts_integration.py::test_retry_branch_snapshots_failed_attempt changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23' to '<deleted>'; restored it.
    next(it)

tests/axe/test_run_agent_exec_attempts_integration.py::test_retry_branch_releases_attempt_continuation_pointers
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/axe/test_run_agent_exec_attempts_integration.py::test_retry_branch_releases_attempt_continuation_pointers changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23' to '<deleted>'; restored it.
    next(it)

tests/axe/test_run_agent_exec_attempts_integration.py::test_fallback_branch_releases_attempt_continuation_pointers
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/axe/test_run_agent_exec_attempts_integration.py::test_fallback_branch_releases_attempt_continuation_pointers changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23' to '<deleted>'; restored it.
    next(it)

tests/axe/test_run_agent_exec_attempts_integration.py::test_fallback_branch_snapshots_with_primary_model_marker
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/axe/test_run_agent_exec_attempts_integration.py::test_fallback_branch_snapshots_with_primary_model_marker changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23' to '<deleted>'; restored it.
    next(it)

tests/completion/test_zsh_smoke.py: 19 warnings
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/pty.py:66: DeprecationWarning: This process (pid=1628235) is multi-threaded, use of forkpty() may lead to deadlocks in the child.
    pid, fd = os.forkpty()

tests/test_procs_supervisor.py::test_starter_exit_does_not_kill_a_released_proc
  <frozen os>:898: DeprecationWarning: This process (pid=1628546) is multi-threaded, use of fork() may lead to deadlocks in the child.

tests/test_axe_run_agent_exec_retry.py::TestHandleWorkflowErrorContinuation::test_prepends_nudge_on_retry
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_exec_retry.py::TestHandleWorkflowErrorContinuation::test_prepends_nudge_on_retry changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_exec_retry.py::TestHandleWorkflowErrorContinuation::test_does_not_double_prepend_on_repeated_retries
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_exec_retry.py::TestHandleWorkflowErrorContinuation::test_does_not_double_prepend_on_repeated_retries changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_exec_retry.py::TestHandleWorkflowErrorContinuation::test_prepends_nudge_on_zero_wait_retry
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_exec_retry.py::TestHandleWorkflowErrorContinuation::test_prepends_nudge_on_zero_wait_retry changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_exec_retry.py::TestHandleWorkflowErrorNoNudge::test_no_nudge_leaves_prompt_untouched
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_exec_retry.py::TestHandleWorkflowErrorNoNudge::test_no_nudge_leaves_prompt_untouched changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_exec_retry.py::TestHandleWorkflowErrorCodexDefaults::test_codex_transient_default_retries_with_preserved_workspace
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_exec_retry.py::TestHandleWorkflowErrorCodexDefaults::test_codex_transient_default_retries_with_preserved_workspace changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_exec_retry.py::TestHandleWorkflowErrorHostFinalizer::test_genuine_provider_500_still_retries
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_exec_retry.py::TestHandleWorkflowErrorHostFinalizer::test_genuine_provider_500_still_retries changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_exec_retry.py::TestHandleWorkflowErrorPostPhaseTransition::test_retry_fires_for_coder_after_plan_approval
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_exec_retry.py::TestHandleWorkflowErrorPostPhaseTransition::test_retry_fires_for_coder_after_plan_approval changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_exec_retry_usage_limits.py::TestHandleWorkflowErrorUsageLimitPrecedence::test_transient_429_not_a_usage_limit_match_still_retries
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_exec_retry_usage_limits.py::TestHandleWorkflowErrorUsageLimitPrecedence::test_transient_429_not_a_usage_limit_match_still_retries changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_exec_retry_usage_limits.py::TestHandleWorkflowErrorUsageLimitPrecedence::test_fallback_allowed_to_different_non_disabled_provider
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_exec_retry_usage_limits.py::TestHandleWorkflowErrorUsageLimitPrecedence::test_fallback_allowed_to_different_non_disabled_provider changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_exec_retry_usage_limits.py::TestHandleWorkflowErrorUsageLimitPrecedence::test_fallback_allowed_when_fallback_provider_carries_soft_disable
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_exec_retry_usage_limits.py::TestHandleWorkflowErrorUsageLimitPrecedence::test_fallback_allowed_when_fallback_provider_carries_soft_disable changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_exec_retry_usage_limits.py::TestHandleWorkflowErrorUsageLimitPrecedence::test_known_codex_attempt_does_not_scan_quoted_claude_limit_prose
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_exec_retry_usage_limits.py::TestHandleWorkflowErrorUsageLimitPrecedence::test_known_codex_attempt_does_not_scan_quoted_claude_limit_prose changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_exec_retry_workspace.py::TestHandleWorkflowErrorPreserveWorkspace::test_preserve_workspace_skips_prepare_on_retry
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_exec_retry_workspace.py::TestHandleWorkflowErrorPreserveWorkspace::test_preserve_workspace_skips_prepare_on_retry changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_exec_retry_workspace.py::TestHandleWorkflowErrorPreserveWorkspace::test_preserve_workspace_skips_prepare_on_fallback
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_exec_retry_workspace.py::TestHandleWorkflowErrorPreserveWorkspace::test_preserve_workspace_skips_prepare_on_fallback changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_exec_retry_workspace.py::TestHandleWorkflowErrorPreserveWorkspace::test_default_preserve_workspace_false_still_calls_prepare
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_exec_retry_workspace.py::TestHandleWorkflowErrorPreserveWorkspace::test_default_preserve_workspace_false_still_calls_prepare changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_exec_retry_workspace.py::TestHandleWorkflowErrorGrokRetryDeadline::test_real_grok_defaults_retry_once_per_invocation_then_exhaust
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_exec_retry_workspace.py::TestHandleWorkflowErrorGrokRetryDeadline::test_real_grok_defaults_retry_once_per_invocation_then_exhaust changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_failed_fork_admission.py::TestFailedForkParentAdmission::test_runner_admits_and_claims_real_workspace_for_failed_fork_parent
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_failed_fork_admission.py::TestFailedForkParentAdmission::test_runner_admits_and_claims_real_workspace_for_failed_fork_parent changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_deferred_workspace_flow.py::TestDeferredWorkspaceFlow::test_runner_slot_only_deferred_wait_gates_then_claims_workspace[wait_info0-0-None]
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_runner_deferred_workspace_flow.py::TestDeferredWorkspaceFlow::test_runner_slot_only_deferred_wait_gates_then_claims_workspace[wait_info0-0-None] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_deferred_workspace_flow.py::TestDeferredWorkspaceFlow::test_runner_slot_only_deferred_wait_gates_then_claims_workspace[wait_info1-None-20]
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_runner_deferred_workspace_flow.py::TestDeferredWorkspaceFlow::test_runner_slot_only_deferred_wait_gates_then_claims_workspace[wait_info1-None-20] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_deferred_workspace_flow.py::TestDeferredWorkspaceFlow::test_deferred_wait_gates_before_claim_and_prepares_claimed_workspace[None]
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_runner_deferred_workspace_flow.py::TestDeferredWorkspaceFlow::test_deferred_wait_gates_before_claim_and_prepares_claimed_workspace[None] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_deferred_workspace_flow.py::TestDeferredWorkspaceFlow::test_deferred_wait_gates_before_claim_and_prepares_claimed_workspace[hostile ambient value]
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_runner_deferred_workspace_flow.py::TestDeferredWorkspaceFlow::test_deferred_wait_gates_before_claim_and_prepares_claimed_workspace[hostile ambient value] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_deferred_workspace_flow.py::TestDeferredWorkspaceFlow::test_incomplete_clan_fork_expands_after_wait_before_slot_and_claim
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_runner_deferred_workspace_flow.py::TestDeferredWorkspaceFlow::test_incomplete_clan_fork_expands_after_wait_before_slot_and_claim changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_deferred_workspace_flow.py::TestDeferredWorkspaceFlow::test_combined_wait_runs_dependencies_then_gate_then_claim
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_runner_deferred_workspace_flow.py::TestDeferredWorkspaceFlow::test_combined_wait_runs_dependencies_then_gate_then_claim changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_deferred_workspace_flow.py::TestDeferredWorkspaceFlow::test_home_mode_deferred_wait_keeps_directory_workspace
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_runner_deferred_workspace_flow.py::TestDeferredWorkspaceFlow::test_home_mode_deferred_wait_keeps_directory_workspace changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_deferred_workspace_outcomes.py::TestDeferredWorkspaceOutcomes::test_repeat_stop_exits_before_workspace_claim_and_run_loop
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_runner_deferred_workspace_outcomes.py::TestDeferredWorkspaceOutcomes::test_repeat_stop_exits_before_workspace_claim_and_run_loop changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_deferred_workspace_outcomes.py::TestDeferredWorkspaceOutcomes::test_deferred_workspace_without_extracted_wait_still_claims_real_workspace
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_runner_deferred_workspace_outcomes.py::TestDeferredWorkspaceOutcomes::test_deferred_workspace_without_extracted_wait_still_claims_real_workspace changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_deferred_workspace_outcomes.py::TestDeferredWorkspaceOutcomes::test_bead_claim_failure_writes_error_and_skips_model_execution
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_runner_deferred_workspace_outcomes.py::TestDeferredWorkspaceOutcomes::test_bead_claim_failure_writes_error_and_skips_model_execution changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_deferred_workspace_outcomes.py::TestDeferredWorkspaceOutcomes::test_bead_environment_mismatch_writes_error_and_skips_model_execution
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_runner_deferred_workspace_outcomes.py::TestDeferredWorkspaceOutcomes::test_bead_environment_mismatch_writes_error_and_skips_model_execution changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_deferred_workspace_outcomes.py::TestDeferredWorkspaceOutcomes::test_launch_without_bead_never_invokes_claim_helper
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_runner_deferred_workspace_outcomes.py::TestDeferredWorkspaceOutcomes::test_launch_without_bead_never_invokes_claim_helper changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_retry_loop.py::TestRetryLoop::test_no_retry_when_config_is_none
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_runner_retry_loop.py::TestRetryLoop::test_no_retry_when_config_is_none changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_retry_loop.py::TestRetryLoop::test_non_retryable_error_raises_immediately
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_runner_retry_loop.py::TestRetryLoop::test_non_retryable_error_raises_immediately changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_retry_loop.py::TestRetryLoop::test_retry_on_retryable_error
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_runner_retry_loop.py::TestRetryLoop::test_retry_on_retryable_error changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_retry_loop.py::TestRetryLoop::test_retry_state_written_during_wait
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_runner_retry_loop.py::TestRetryLoop::test_retry_state_written_during_wait changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_retry_loop.py::TestRetryLoop::test_retry_state_deleted_on_completion
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_runner_retry_loop.py::TestRetryLoop::test_retry_state_deleted_on_completion changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_retry_loop.py::TestRetryLoop::test_fallback_model_tried_after_max_retries
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_runner_retry_loop.py::TestRetryLoop::test_fallback_model_tried_after_max_retries changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_retry_loop.py::TestRetryLoop::test_was_killed_during_wait_aborts_retry
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_runner_retry_loop.py::TestRetryLoop::test_was_killed_during_wait_aborts_retry changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_retry_loop.py::TestRetryLoop::test_done_json_includes_retry_metadata
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_runner_retry_loop.py::TestRetryLoop::test_done_json_includes_retry_metadata changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_retry_loop.py::TestRetryLoop::test_no_retry_metadata_when_no_retries
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_runner_retry_loop.py::TestRetryLoop::test_no_retry_metadata_when_no_retries changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_retry_loop.py::TestRetryLoop::test_cross_provider_retry_uses_fallback_config
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_runner_retry_loop.py::TestRetryLoop::test_cross_provider_retry_uses_fallback_config changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_agent_is_admitted_before_workspace_preparation
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_agent_is_admitted_before_workspace_preparation changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_admitted_root_is_counted_when_workspace_preparation_fails
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_admitted_root_is_counted_when_workspace_preparation_fails changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_no_wait_runner_records_run_started_at_before_execution
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_no_wait_runner_records_run_started_at_before_execution changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_runner_persists_sdd_base_sha_before_execution
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_runner_persists_sdd_base_sha_before_execution changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_runner_populates_multi_agent_prompt_file_from_env
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_runner_populates_multi_agent_prompt_file_from_env changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_error_after_slot_admission_records_run_started_at
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_error_after_slot_admission_records_run_started_at changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_linked_repo_prep_failure_stops_before_execution
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_linked_repo_prep_failure_stops_before_execution changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_killed_while_waiting_does_not_record_run_started_at
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_killed_while_waiting_does_not_record_run_started_at changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_runner_passes_recorded_run_started_at_to_runtime_formatter
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_runner_passes_recorded_run_started_at_to_runtime_formatter changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_system_exit_from_execution_writes_failure_marker_and_notifies
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_system_exit_from_execution_writes_failure_marker_and_notifies changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_home_mode_running_marker_cleanup_updates_artifact_index
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_home_mode_running_marker_cleanup_updates_artifact_index changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23' to '<deleted>'; restored it.
    next(it)

tests/test_axe_runner_workspace_reclone.py::TestRecreateEndToEnd::test_forced_verify_failure_recreates_then_launch_prep_succeeds
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_runner_workspace_reclone.py::TestRecreateEndToEnd::test_forced_verify_failure_recreates_then_launch_prep_succeeds changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23' to '<deleted>'; restored it.
    next(it)

tests/test_macro_processor_workflow_execute.py::test_execute_workflow_flatten_preserves_caller_named_args
tests/test_macro_processor_workflow_execute.py::test_execute_workflow_flatten_explicit_named_args_override_caller
tests/test_macro_processor_workflow_execute.py::test_execute_workflow_flatten_preserves_wrapper_model_override
tests/test_macro_processor_workflow_execute.py::test_execute_workflow_passes_inherited_vcs_tag_without_context_leak
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/src/sase/macro/workflow_runner_execute.py:254: UserWarning: Standalone workflow '#split' is deprecated; use '#!split' instead.
    flattened = flatten_anonymous_workflow(workflow, project=project)

tests/test_macro_processor_workflow_flatten.py::test_flatten_anonymous_workflow_returns_workflow_for_pure_multistep
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/tests/test_macro_processor_workflow_flatten.py:114: UserWarning: Standalone workflow '#split' is deprecated; use '#!split' instead.
    result = flatten_anonymous_workflow(workflow)

tests/test_macro_processor_workflow_flatten.py::test_flatten_anonymous_workflow_slow_path_with_macro_and_workflow
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/src/sase/macro/workflow_runner_flatten.py:297: UserWarning: Standalone workflow '#batch_split' is deprecated; use '#!batch_split' instead.
    standalone = _find_standalone_workflow_ref(prompt_text, prompts)

tests/test_macro_processor_workflow_flatten.py::test_flatten_anonymous_workflow_slow_path_with_args
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/src/sase/macro/workflow_runner_flatten.py:297: UserWarning: Standalone workflow '#deploy' is deprecated; use '#!deploy' instead.
    standalone = _find_standalone_workflow_ref(prompt_text, prompts)

tests/test_macro_processor_workflow_flatten.py::test_flatten_anonymous_workflow_preserves_wrapper_model_directive
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/tests/test_macro_processor_workflow_flatten.py:421: UserWarning: Standalone workflow '#split' is deprecated; use '#!split' instead.
    result = flatten_anonymous_workflow(workflow)

tests/test_bead_cancel_boot.py::test_a_cancel_after_the_dispatch_stops_the_runner_at_boot
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_bead_cancel_boot.py::test_a_cancel_after_the_dispatch_stops_the_runner_at_boot changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23' to '<deleted>'; restored it.
    next(it)

tests/test_bead_cancel_boot.py::test_a_person_may_launch_on_a_canceled_bead_again
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_bead_cancel_boot.py::test_a_person_may_launch_on_a_canceled_bead_again changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23' to '<deleted>'; restored it.
    next(it)

tests/test_bead_cancel_boot.py::test_a_cancel_during_an_automatic_recovery_stops_it_at_boot
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_bead_cancel_boot.py::test_a_cancel_during_an_automatic_recovery_stops_it_at_boot changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23' to '<deleted>'; restored it.
    next(it)

tests/test_bead_cancel_boot.py::test_a_recovery_that_a_person_asks_for_runs_after_the_cancel
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_bead_cancel_boot.py::test_a_recovery_that_a_person_asks_for_runs_after_the_cancel changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23' to '<deleted>'; restored it.
    next(it)

tests/test_reboot_helper.py::test_fork_and_exec_workers_lose_the_writer
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/tests/test_reboot_helper.py:235: DeprecationWarning: This process (pid=1628546) is multi-threaded, use of fork() may lead to deadlocks in the child.
    worker = os.fork()

tests/test_bead_cancel_runner.py::test_canceling_an_epic_wakes_none_of_its_waiting_agents
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_bead_cancel_runner.py::test_canceling_an_epic_wakes_none_of_its_waiting_agents changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23' to '<deleted>'; restored it.
    next(it)

tests/test_bead_cancel_runner.py::test_a_cancel_in_the_runner_queue_stops_the_start
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_bead_cancel_runner.py::test_a_cancel_in_the_runner_queue_stops_the_start changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23' to '<deleted>'; restored it.
    next(it)

tests/test_bead_cancel_runner.py::test_a_waiter_on_another_bead_still_starts
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_bead_cancel_runner.py::test_a_waiter_on_another_bead_still_starts changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23' to '<deleted>'; restored it.
    next(it)

tests/test_bead_cancel_runner.py::test_a_provider_error_is_not_retried[before the wait]
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_bead_cancel_runner.py::test_a_provider_error_is_not_retried[before the wait] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23' to '<deleted>'; restored it.
    next(it)

tests/test_bead_cancel_runner.py::test_a_provider_error_is_not_retried[during the wait]
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_bead_cancel_runner.py::test_a_provider_error_is_not_retried[during the wait] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23' to '<deleted>'; restored it.
    next(it)

tests/test_bead_cancel_runner.py::test_a_provider_error_is_not_retried[fallback]
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_bead_cancel_runner.py::test_a_provider_error_is_not_retried[fallback] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23' to '<deleted>'; restored it.
    next(it)

tests/test_bead_stop_finish.py::test_a_killed_runner_says_whether_the_cancel_stopped_it[at work-True]
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_bead_stop_finish.py::test_a_killed_runner_says_whether_the_cancel_stopped_it[at work-True] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23' to '<deleted>'; restored it.
    next(it)

tests/test_bead_stop_finish.py::test_a_killed_runner_says_whether_the_cancel_stopped_it[at work-False]
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_bead_stop_finish.py::test_a_killed_runner_says_whether_the_cancel_stopped_it[at work-False] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23' to '<deleted>'; restored it.
    next(it)

tests/test_bead_stop_finish.py::test_a_killed_runner_says_whether_the_cancel_stopped_it[waiting to retry-True]
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_bead_stop_finish.py::test_a_killed_runner_says_whether_the_cancel_stopped_it[waiting to retry-True] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23' to '<deleted>'; restored it.
    next(it)

tests/test_bead_stop_finish.py::test_a_killed_runner_says_whether_the_cancel_stopped_it[waiting to retry-False]
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_bead_stop_finish.py::test_a_killed_runner_says_whether_the_cancel_stopped_it[waiting to retry-False] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23' to '<deleted>'; restored it.
    next(it)

tests/ace/tui/test_agent_archive_column_actions_interaction.py::test_J_and_K_switch_pulse_and_list_focus_without_moving_the_inbox
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/tests/ace/tui/_agent_archive_column_helpers.py:78: RuntimeWarning: coroutine 'AgentMetadataPagerMixin._open_agent_metadata_pager' was never awaited
    by_container.setdefault(row["container_key"], []).append(row)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/ace/tui/test_agent_archive_column_actions_interaction.py::test_selected_run_in_a_folded_banner_moves_to_the_banner
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/src/sase/ace/tui/models/agent_archive_list.py:144: RuntimeWarning: coroutine 'open_archive_chooser.<locals>._hydrate_and_present' was never awaited
    if all(isinstance(part, str) and part for part in (user, machine, run_id)):
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/ace/tui/test_agent_archive_controller_lookup.py::test_lookup_miss_clears_pending_and_publishes_missing
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/.venv/lib/python3.14/site-packages/_pytest/nodes.py:286: RuntimeWarning: coroutine '_run_archive_request' was never awaited
    def iter_parents(self) -> Iterator[Node]:
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/ace/tui/test_agent_archive_controller_prewarm.py::test_complete_idle_prewarms_once_and_idle_tick_skips_compile
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/_weakrefset.py:46: RuntimeWarning: coroutine '_run_archive_request' was never awaited
    self.data.add(ref(item, self._remove))
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/ace/tui/test_dismissed_index_startup_sync.py::test_start_post_mount_background_loads_schedules_dismissed_sync_once
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/src/sase/ace/tui/actions/_launchable_mru.py:308: RuntimeWarning: coroutine 'Timer._run_timer' was never awaited
    log.debug("Launchable MRU tick not armed", exc_info=True)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/ace/tui/test_launchable_mru.py::test_launch_marks_pending_synchronously
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/src/sase/ace/tui/actions/agent_workflow/_launch_submit_helpers.py:161: RuntimeWarning: coroutine 'schedule_submit_time_vcs_replay.<locals>.record_off_thread' was never awaited
    task = spawn_pump_free_task(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/sdd/test_artifact_link_event_acceptance_process_death.py::test_real_killed_publisher_process_leaves_no_corrupt_object_and_recovers
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/tests/sdd/test_artifact_link_event_acceptance_process_death.py:57: DeprecationWarning: This process (pid=1628257) is multi-threaded, use of fork() may lead to deadlocks in the child.
    child = os.fork()

tests/history/test_continuation_replay_hydration_retry.py::test_retry_then_fork_replay_end_to_end
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/history/test_continuation_replay_hydration_retry.py::test_retry_then_fork_replay_end_to_end changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23' to '<deleted>'; restored it.
    next(it)

tests/footprint/test_tui.py::test_bump_resets_cached_state_after_fork
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/tests/footprint/test_tui.py:110: DeprecationWarning: This process (pid=1628257) is multi-threaded, use of fork() may lead to deadlocks in the child.
    child = os.fork()

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
============================= slowest 20 durations =============================
117.71s call     tests/fakey/test_reboot_e2e.py::test_everybody_comes_back_in_their_place[shutdown]
79.47s call     tests/test_contract_manifest.py::test_contract_manifest_matches_marker_selection
74.81s call     tests/fakey/test_bead_change_e2e.py::test_a_change_during_a_prepared_completion_goes_to_an_agent_first
64.49s call     tests/fakey/test_reboot_trouble_e2e.py::test_an_epic_from_an_older_sase_is_relaunched_once
63.14s call     tests/test_launch_request_staging.py::test_typed_plan_and_continuation_survive_adoption
53.76s call     tests/fakey/test_reboot_trouble_e2e.py::test_a_job_that_dies_anywhere_starts_nobody_twice[next-tick]
48.36s call     tests/fakey/test_reboot_e2e.py::test_everybody_comes_back_in_their_place[power-cut]
47.49s call     tests/fakey/test_bead_change_e2e.py::test_an_agent_that_ignores_everything_gets_one_more_turn[None]
45.40s call     tests/continuation/test_launch_local_capture_chain.py::test_twenty_launch_agent_monitor_cycles_keep_only_local_authored_text
43.96s call     tests/fakey/test_reboot_trouble_e2e.py::test_only_restarts_that_the_host_saw_count
43.45s call     tests/fakey/test_reboot_trouble_e2e.py::test_a_job_that_dies_anywhere_starts_nobody_twice[next-boot]
43.30s call     tests/test_agent_artifact_directory_operation_audit.py::test_artifact_directory_operation_sites_are_reviewed
43.30s call     tests/fakey/test_reboot_trouble_e2e.py::test_nobody_comes_back_while_it_is_switched_off
41.64s call     tests/fakey/test_bead_change_e2e.py::test_an_agent_that_ignores_everything_gets_one_more_turn[enforce]
38.16s call     tests/history/test_continuation_replay_hydration_basic.py::test_hundred_handoff_from_final_monitor_result_grows_linearly
35.78s call     tests/fakey/test_bead_change_e2e.py::test_an_interrupt_starts_one_follow_up_however_the_command_ends[never]
35.54s call     tests/fakey/test_bead_change_e2e.py::test_a_note_reaches_the_agent_and_its_own_changes_do_not
34.40s call     tests/fakey/test_bead_change_e2e.py::test_a_change_during_a_monitor_leads_the_follow_up
33.04s call     tests/monitor/test_monitor_start_stage_adopt.py::test_session_member_staged_join_reserves_env_starter_identity
32.53s call     tests/fakey/test_reboot_pause_e2e.py::test_two_crashes_and_a_second_boot_do_not_replay_work
=========================== short test summary info ============================
FAILED tests/project_onboarding/test_configured.py::test_layers_and_repo_provenance
FAILED tests/project_onboarding/test_configured.py::test_missing_catalog_cli_and_refresh
FAILED tests/project_onboarding/test_configured.py::test_conflict_invalid_and_skipped_aliases
FAILED tests/project_onboarding/test_configured.py::test_bare_git_remains_explicit_and_fields_override
FAILED tests/project_onboarding/test_configured.py::test_project_config_cannot_redirect_parse_probe_or_checkout
FAILED tests/fakey/test_reboot_e2e.py::test_a_cut_off_command_is_handed_over_once[shutdown]
==== 6 failed, 72962 passed, 27 skipped, 173 warnings in 1875.56s (0:31:15) ====
error: recipe `test-scoped` failed on line 775 with exit code 1
error: recipe `check` failed on line 1063 with exit code 1
failed  exit=1  duration=2370721ms
unattrib  1m 41s
triage test (scoped): 6 NEW stopped
NEW test (scoped): FAILED tests/project_onboarding/test_configured.py::test_layers_and_repo_provenance — recorded evidence; no owner
NEW test (scoped): FAILED tests/project_onboarding/test_configured.py::test_bare_git_remains_explicit_and_fields_override — recorded evidence; no owner
NEW test (scoped): FAILED tests/fakey/test_reboot_e2e.py::test_a_cut_off_command_is_handed_over_once[shutdown] — recorded evidence; no owner
NEW test (scoped): FAILED tests/project_onboarding/test_configured.py::test_missing_catalog_cli_and_refresh — recorded evidence; no owner
NEW test (scoped): FAILED tests/project_onboarding/test_configured.py::test_project_config_cannot_redirect_parse_probe_or_checkout — recorded evidence; no owner
NEW test (scoped): FAILED tests/project_onboarding/test_configured.py::test_conflict_invalid_and_skipped_aliases — recorded evidence; no owner
verdict: new_failures — 6 NEW; exit 1

