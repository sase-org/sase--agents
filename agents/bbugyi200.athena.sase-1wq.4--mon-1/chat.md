# Chat History - ace-run (sase-1wq.4--mon-1)

- **TIMESTAMP:** 2026-12-06 18:16:51 EST
- **MODEL:** grok/grok-4.6
- **AGENT:** sase-1wq.4--mon-1

## Prompt

sase monitor start --command 'just check' --reason 'Verify unpushed-backstop before host completion'

## Response

sase tool run ab88c65e451232150b632f684119c9f2
[validate_sase_core_rs_version] sase-core checkout is ahead of sase's compatibility window: source version 0.46.3 from /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/sase/repos/linked/sase-core/Cargo.toml does not satisfy `sase`'s `sase-core-rs==0.44.2` dependency in pyproject.toml. No action is needed: editable installs build from the checkout regardless, and `tools/ratchet_core_pin` moves the published pin on the release branch at release time.
[setup] Note: the sase-core checkout is ahead of the published sase-core-rs pin in pyproject.toml; dev installs build from /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/sase/repos/linked/sase-core regardless. This is normal — the release-branch reconciler ratchets the published pin at release time, so no action is needed here.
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
✓ lint (eager annotations)
✓ lint (changelog)
✓ lint (patch/stitch terminology)
✓ lint (symvision)
✓ lint (docs contract)
✓ SASE validation
[core-floor-probe] stale_actionable: sase-core-rs==0.44.2 is missing 63 capability(s) that exist in a published sase-core release.
[core-floor-probe] agent_artifact_list_wire_schema_version: first appears in sase-core 8cedd45 (feat: add compact agent-list wire contracts and PyO3 bindings); release v0.45.0 contains it.
[core-floor-probe] agent_hijack_decide: first appears in sase-core 9940715 (feat(agent-hijack): add eligibility v2 wire, occupant selection, stop_blocked ledger); release v0.45.0 contains it.
[core-floor-probe] agent_hijack_eligibility_wire_schema_version: first appears in sase-core 9940715 (feat(agent-hijack): add eligibility v2 wire, occupant selection, stop_blocked ledger); release v0.45.0 contains it.
[core-floor-probe] agent_hijack_latch_observe: first appears in sase-core e9b1cf0 (feat(agent-hijack): add latch ledger policy and bindings); release v0.45.0 contains it.
[core-floor-probe] agent_hijack_latch_wire_schema_version: first appears in sase-core e9b1cf0 (feat(agent-hijack): add latch ledger policy and bindings); release v0.45.0 contains it.
[core-floor-probe] agent_hijack_select_occupant: first appears in sase-core 9940715 (feat(agent-hijack): add eligibility v2 wire, occupant selection, stop_blocked ledger); release v0.45.0 contains it.
[core-floor-probe] append_notification_counts_with_options: first appears in sase-core 6524f37 (feat(notifications): store oversized payloads in sidecars); release v0.45.0 contains it.
[core-floor-probe] append_notification_with_options: first appears in sase-core 6524f37 (feat(notifications): store oversized payloads in sidecars); release v0.45.0 contains it.
[core-floor-probe] apply_chop_batch_transition: first appears in sase-core 6cd9a0c (feat(axe-chop): versioned crash-safe chop batch contract); release v0.45.0 contains it.
[core-floor-probe] artifact_file_association_query: first appears in sase-core 19b89ac (feat(artifact-file): add targeted association query over JSONL index); release v0.45.0 contains it.
[core-floor-probe] artifact_file_association_query_wire_schema_version: first appears in sase-core 19b89ac (feat(artifact-file): add targeted association query over JSONL index); release v0.45.0 contains it.
[core-floor-probe] artifact_read_audit_query: first appears in sase-core 3992fce (feat(audit-query): query artifact-read audit logs); release v0.45.0 contains it.
[core-floor-probe] artifact_read_audit_query_wire_schema_version: first appears in sase-core 3992fce (feat(audit-query): query artifact-read audit logs); release v0.45.0 contains it.
[core-floor-probe] axe_error_wire_schema_version: first appears in sase-core 3a32a23 (feat(axe-error): add volatile-token normalizer and signature grouping); release v0.45.0 contains it.
[core-floor-probe] bead_touch_member_query: first appears in sase-core 9f9341e (feat(bead): add member-targeted touch index query with streaming views fold); release v0.45.0 contains it.
[core-floor-probe] bead_touch_member_query_wire_schema_version: first appears in sase-core 9f9341e (feat(bead): add member-targeted touch index query with streaming views fold); release v0.45.0 contains it.
[core-floor-probe] bead_triage_owner_candidates: first appears in sase-core cb76eb2 (feat(bead): project triage owner candidates from the read model); release v0.45.0 contains it.
[core-floor-probe] bead_view_member_query: first appears in sase-core 9f9341e (feat(bead): add member-targeted touch index query with streaming views fold); release v0.45.0 contains it.
[core-floor-probe] chop_batch_generation_matches: first appears in sase-core b1a0363 (feat(axe-chop): add clan-scoped generation match and cancelled settlement); release v0.45.0 contains it.
[core-floor-probe] compact_notification_store: first appears in sase-core 6524f37 (feat(notifications): store oversized payloads in sidecars); release v0.45.0 contains it.
[core-floor-probe] decide_axe_error_digest_standing: first appears in sase-core bee95f8 (feat(axe-error): add pure decide_axe_error_digest_standing decider); release v0.46.0 contains it.
[core-floor-probe] decide_local_command_trust: first appears in sase-core e7647bf (feat(config): add digest-pinned local-command trust contract and bindings); release v0.45.0 contains it.
[core-floor-probe] decide_publication_standing: first appears in sase-core 3c3263f (feat(publication): add standing-alert decider with capped backoff); release v0.45.0 contains it.
[core-floor-probe] detect_question_copy_candidates: first appears in sase-core 8cb07c3 (feat(question-copy): add conservative text candidate detector); release v0.45.0 contains it.
[core-floor-probe] digest_local_commands: first appears in sase-core e7647bf (feat(config): add digest-pinned local-command trust contract and bindings); release v0.45.0 contains it.
[core-floor-probe] display_question_copy: first appears in sase-core 76638b5 (feat(questions): add question copy contracts); release v0.45.0 contains it.
[core-floor-probe] evaluate_inactive_staged_handoff: first appears in sase-core 34461b7 (fix(staged-handoff): ignore inactive failed-origin ownership); release v0.45.1 contains it.
[core-floor-probe] filter_trusted_local_layer: first appears in sase-core e7647bf (feat(config): add digest-pinned local-command trust contract and bindings); release v0.45.0 contains it.
[core-floor-probe] fleet_decide_attention_inbox_activity: first appears in sase-core 8d21883 (feat(inbox): decide remote bead-gate inbox policy in core); release v0.46.0 contains it.
[core-floor-probe] fleet_decide_attention_inbox_policies: first appears in sase-core 8d21883 (feat(inbox): decide remote bead-gate inbox policy in core); release v0.46.0 contains it.
[core-floor-probe] gate_failure_resurface_decision: first appears in sase-core f0034a7 (feat(agent-scan,notifications): project gate failure and dismissal timestamps with shared resurface policy); release v0.45.0 contains it.
[core-floor-probe] group_axe_errors: first appears in sase-core 3a32a23 (feat(axe-error): add volatile-token normalizer and signature grouping); release v0.45.0 contains it.
[core-floor-probe] hijack_latch_force_eligibility: first appears in sase-core e9b1cf0 (feat(agent-hijack): add latch ledger policy and bindings); release v0.45.0 contains it.
[core-floor-probe] hijack_latch_reconcile: first appears in sase-core e9b1cf0 (feat(agent-hijack): add latch ledger policy and bindings); release v0.45.0 contains it.
[core-floor-probe] local_command_trust_store_allow: first appears in sase-core 233cb41 (feat(config): persist digest-pinned local command trust); release v0.45.0 contains it.
[core-floor-probe] local_command_trust_store_get: first appears in sase-core 233cb41 (feat(config): persist digest-pinned local command trust); release v0.45.0 contains it.
[core-floor-probe] local_command_trust_store_revoke: first appears in sase-core 233cb41 (feat(config): persist digest-pinned local command trust); release v0.45.0 contains it.
[core-floor-probe] local_command_trust_wire_schema_version: first appears in sase-core e7647bf (feat(config): add digest-pinned local-command trust contract and bindings); release v0.45.0 contains it.
[core-floor-probe] lookup_agent_artifacts: first appears in sase-core a4b1c84 (feat(agent-scan): add read-only indexed artifact identity lookups); release v0.45.0 contains it.
[core-floor-probe] lookup_named_dismissed_bundle: first appears in sase-core d201086 (feat(agent-scan): add bounded named lookup selection); release v0.45.0 contains it.
[core-floor-probe] memory_audit_query: first appears in sase-core c5e60d7 (feat(audit-query): add targeted memory audit query over JSONL); release v0.45.0 contains it.
[core-floor-probe] memory_audit_query_wire_schema_version: first appears in sase-core c5e60d7 (feat(audit-query): add targeted memory audit query over JSONL); release v0.45.0 contains it.
[core-floor-probe] normalize_error_signature: first appears in sase-core 3a32a23 (feat(axe-error): add volatile-token normalizer and signature grouping); release v0.45.0 contains it.
[core-floor-probe] normalize_question_copy: first appears in sase-core 76638b5 (feat(questions): add question copy contracts); release v0.45.0 contains it.
[core-floor-probe] plan_prompt_command_substitution: first appears in sase-core 1191f9a (feat: add prompt command-substitution source policy); release v0.45.0 contains it.
[core-floor-probe] project_local_commands: first appears in sase-core e7647bf (feat(config): add digest-pinned local-command trust contract and bindings); release v0.45.0 contains it.
[core-floor-probe] project_monitor_turn_state: first appears in sase-core 1fb9701 (feat(staged-handoff): project held staged monitors as first-class state); release v0.45.0 contains it.
[core-floor-probe] prompt_command_substitution_wire_schema_version: first appears in sase-core 1191f9a (feat: add prompt command-substitution source policy); release v0.45.0 contains it.
[core-floor-probe] query_agent_artifact_index_list: first appears in sase-core 8cedd45 (feat: add compact agent-list wire contracts and PyO3 bindings); release v0.45.0 contains it.
[core-floor-probe] query_agent_artifact_index_reusable: first appears in sase-core 575d430 (fix(agent-scan): validate reusable full index payloads); release v0.45.0 contains it.
[core-floor-probe] reconcile_chop_batch: first appears in sase-core 6cd9a0c (feat(axe-chop): versioned crash-safe chop batch contract); release v0.45.0 contains it.
[core-floor-probe] reconcile_notification_rows_with_options: first appears in sase-core 6524f37 (feat(notifications): store oversized payloads in sidecars); release v0.45.0 contains it.
[core-floor-probe] resolve_notification_payloads: first appears in sase-core 6524f37 (feat(notifications): store oversized payloads in sidecars); release v0.45.0 contains it.
[core-floor-probe] scan_agent_artifact_dirs_list: first appears in sase-core 8cedd45 (feat: add compact agent-list wire contracts and PyO3 bindings); release v0.45.0 contains it.
[core-floor-probe] scan_agent_artifacts_list: first appears in sase-core 8cedd45 (feat: add compact agent-list wire contracts and PyO3 bindings); release v0.45.0 contains it.
[core-floor-probe] select_agent_artifact_group: first appears in sase-core b9f33b0 (feat(agent-scan): select indexed session and clan generations); release v0.45.0 contains it.
[core-floor-probe] select_named_agent: first appears in sase-core d201086 (feat(agent-scan): add bounded named lookup selection); release v0.45.0 contains it.
[core-floor-probe] select_unscanned_coverage: first appears in sase-core 7ac2081 (feat(finalizer): add shared unscanned-writes coverage and repair policy); release v0.45.0 contains it.
[core-floor-probe] suggest_unscanned_repair: first appears in sase-core 7ac2081 (feat(finalizer): add shared unscanned-writes coverage and repair policy); release v0.45.0 contains it.
[core-floor-probe] summarize_chop_batch: first appears in sase-core 6cd9a0c (feat(axe-chop): versioned crash-safe chop batch contract); release v0.45.0 contains it.
[core-floor-probe] unscanned_wire_schema_version: first appears in sase-core 7ac2081 (feat(finalizer): add shared unscanned-writes coverage and repair policy); release v0.45.0 contains it.
[core-floor-probe] upsert_notification_with_options: first appears in sase-core 6524f37 (feat(notifications): store oversized payloads in sidecars); release v0.45.0 contains it.
[core-floor-probe] validate_chop_batch_manifest: first appears in sase-core 6cd9a0c (feat(axe-chop): versioned crash-safe chop batch contract); release v0.45.0 contains it.
{"cache_hit": true, "capabilities": [{"commit": "8cedd45", "name": "agent_artifact_list_wire_schema_version", "release": "v0.45.0", "subject": "feat: add compact agent-list wire contracts and PyO3 bindings"}, {"commit": "9940715", "name": "agent_hijack_decide", "release": "v0.45.0", "subject": "feat(agent-hijack): add eligibility v2 wire, occupant selection, stop_blocked ledger"}, {"commit": "9940715", "name": "agent_hijack_eligibility_wire_schema_version", "release": "v0.45.0", "subject": "feat(agent-hijack): add eligibility v2 wire, occupant selection, stop_blocked ledger"}, {"commit": "e9b1cf0", "name": "agent_hijack_latch_observe", "release": "v0.45.0", "subject": "feat(agent-hijack): add latch ledger policy and bindings"}, {"commit": "e9b1cf0", "name": "agent_hijack_latch_wire_schema_version", "release": "v0.45.0", "subject": "feat(agent-hijack): add latch ledger policy and bindings"}, {"commit": "9940715", "name": "agent_hijack_select_occupant", "release": "v0.45.0", "subject": "feat(agent-hijack): add eligibility v2 wire, occupant selection, stop_blocked ledger"}, {"commit": "6524f37", "name": "append_notification_counts_with_options", "release": "v0.45.0", "subject": "feat(notifications): store oversized payloads in sidecars"}, {"commit": "6524f37", "name": "append_notification_with_options", "release": "v0.45.0", "subject": "feat(notifications): store oversized payloads in sidecars"}, {"commit": "6cd9a0c", "name": "apply_chop_batch_transition", "release": "v0.45.0", "subject": "feat(axe-chop): versioned crash-safe chop batch contract"}, {"commit": "19b89ac", "name": "artifact_file_association_query", "release": "v0.45.0", "subject": "feat(artifact-file): add targeted association query over JSONL index"}, {"commit": "19b89ac", "name": "artifact_file_association_query_wire_schema_version", "release": "v0.45.0", "subject": "feat(artifact-file): add targeted association query over JSONL index"}, {"commit": "3992fce", "name": "artifact_read_audit_query", "release": "v0.45.0", "subject": "feat(audit-query): query artifact-read audit logs"}, {"commit": "3992fce", "name": "artifact_read_audit_query_wire_schema_version", "release": "v0.45.0", "subject": "feat(audit-query): query artifact-read audit logs"}, {"commit": "3a32a23", "name": "axe_error_wire_schema_version", "release": "v0.45.0", "subject": "feat(axe-error): add volatile-token normalizer and signature grouping"}, {"commit": "9f9341e", "name": "bead_touch_member_query", "release": "v0.45.0", "subject": "feat(bead): add member-targeted touch index query with streaming views fold"}, {"commit": "9f9341e", "name": "bead_touch_member_query_wire_schema_version", "release": "v0.45.0", "subject": "feat(bead): add member-targeted touch index query with streaming views fold"}, {"commit": "cb76eb2", "name": "bead_triage_owner_candidates", "release": "v0.45.0", "subject": "feat(bead): project triage owner candidates from the read model"}, {"commit": "9f9341e", "name": "bead_view_member_query", "release": "v0.45.0", "subject": "feat(bead): add member-targeted touch index query with streaming views fold"}, {"commit": "b1a0363", "name": "chop_batch_generation_matches", "release": "v0.45.0", "subject": "feat(axe-chop): add clan-scoped generation match and cancelled settlement"}, {"commit": "6524f37", "name": "compact_notification_store", "release": "v0.45.0", "subject": "feat(notifications): store oversized payloads in sidecars"}, {"commit": "bee95f8", "name": "decide_axe_error_digest_standing", "release": "v0.46.0", "subject": "feat(axe-error): add pure decide_axe_error_digest_standing decider"}, {"commit": "e7647bf", "name": "decide_local_command_trust", "release": "v0.45.0", "subject": "feat(config): add digest-pinned local-command trust contract and bindings"}, {"commit": "3c3263f", "name": "decide_publication_standing", "release": "v0.45.0", "subject": "feat(publication): add standing-alert decider with capped backoff"}, {"commit": "8cb07c3", "name": "detect_question_copy_candidates", "release": "v0.45.0", "subject": "feat(question-copy): add conservative text candidate detector"}, {"commit": "e7647bf", "name": "digest_local_commands", "release": "v0.45.0", "subject": "feat(config): add digest-pinned local-command trust contract and bindings"}, {"commit": "76638b5", "name": "display_question_copy", "release": "v0.45.0", "subject": "feat(questions): add question copy contracts"}, {"commit": "34461b7", "name": "evaluate_inactive_staged_handoff", "release": "v0.45.1", "subject": "fix(staged-handoff): ignore inactive failed-origin ownership"}, {"commit": "e7647bf", "name": "filter_trusted_local_layer", "release": "v0.45.0", "subject": "feat(config): add digest-pinned local-command trust contract and bindings"}, {"commit": "8d21883", "name": "fleet_decide_attention_inbox_activity", "release": "v0.46.0", "subject": "feat(inbox): decide remote bead-gate inbox policy in core"}, {"commit": "8d21883", "name": "fleet_decide_attention_inbox_policies", "release": "v0.46.0", "subject": "feat(inbox): decide remote bead-gate inbox policy in core"}, {"commit": "f0034a7", "name": "gate_failure_resurface_decision", "release": "v0.45.0", "subject": "feat(agent-scan,notifications): project gate failure and dismissal timestamps with shared resurface policy"}, {"commit": "3a32a23", "name": "group_axe_errors", "release": "v0.45.0", "subject": "feat(axe-error): add volatile-token normalizer and signature grouping"}, {"commit": "e9b1cf0", "name": "hijack_latch_force_eligibility", "release": "v0.45.0", "subject": "feat(agent-hijack): add latch ledger policy and bindings"}, {"commit": "e9b1cf0", "name": "hijack_latch_reconcile", "release": "v0.45.0", "subject": "feat(agent-hijack): add latch ledger policy and bindings"}, {"commit": "233cb41", "name": "local_command_trust_store_allow", "release": "v0.45.0", "subject": "feat(config): persist digest-pinned local command trust"}, {"commit": "233cb41", "name": "local_command_trust_store_get", "release": "v0.45.0", "subject": "feat(config): persist digest-pinned local command trust"}, {"commit": "233cb41", "name": "local_command_trust_store_revoke", "release": "v0.45.0", "subject": "feat(config): persist digest-pinned local command trust"}, {"commit": "e7647bf", "name": "local_command_trust_wire_schema_version", "release": "v0.45.0", "subject": "feat(config): add digest-pinned local-command trust contract and bindings"}, {"commit": "a4b1c84", "name": "lookup_agent_artifacts", "release": "v0.45.0", "subject": "feat(agent-scan): add read-only indexed artifact identity lookups"}, {"commit": "d201086", "name": "lookup_named_dismissed_bundle", "release": "v0.45.0", "subject": "feat(agent-scan): add bounded named lookup selection"}, {"commit": "c5e60d7", "name": "memory_audit_query", "release": "v0.45.0", "subject": "feat(audit-query): add targeted memory audit query over JSONL"}, {"commit": "c5e60d7", "name": "memory_audit_query_wire_schema_version", "release": "v0.45.0", "subject": "feat(audit-query): add targeted memory audit query over JSONL"}, {"commit": "3a32a23", "name": "normalize_error_signature", "release": "v0.45.0", "subject": "feat(axe-error): add volatile-token normalizer and signature grouping"}, {"commit": "76638b5", "name": "normalize_question_copy", "release": "v0.45.0", "subject": "feat(questions): add question copy contracts"}, {"commit": "1191f9a", "name": "plan_prompt_command_substitution", "release": "v0.45.0", "subject": "feat: add prompt command-substitution source policy"}, {"commit": "e7647bf", "name": "project_local_commands", "release": "v0.45.0", "subject": "feat(config): add digest-pinned local-command trust contract and bindings"}, {"commit": "1fb9701", "name": "project_monitor_turn_state", "release": "v0.45.0", "subject": "feat(staged-handoff): project held staged monitors as first-class state"}, {"commit": "1191f9a", "name": "prompt_command_substitution_wire_schema_version", "release": "v0.45.0", "subject": "feat: add prompt command-substitution source policy"}, {"commit": "8cedd45", "name": "query_agent_artifact_index_list", "release": "v0.45.0", "subject": "feat: add compact agent-list wire contracts and PyO3 bindings"}, {"commit": "575d430", "name": "query_agent_artifact_index_reusable", "release": "v0.45.0", "subject": "fix(agent-scan): validate reusable full index payloads"}, {"commit": "6cd9a0c", "name": "reconcile_chop_batch", "release": "v0.45.0", "subject": "feat(axe-chop): versioned crash-safe chop batch contract"}, {"commit": "6524f37", "name": "reconcile_notification_rows_with_options", "release": "v0.45.0", "subject": "feat(notifications): store oversized payloads in sidecars"}, {"commit": "6524f37", "name": "resolve_notification_payloads", "release": "v0.45.0", "subject": "feat(notifications): store oversized payloads in sidecars"}, {"commit": "8cedd45", "name": "scan_agent_artifact_dirs_list", "release": "v0.45.0", "subject": "feat: add compact agent-list wire contracts and PyO3 bindings"}, {"commit": "8cedd45", "name": "scan_agent_artifacts_list", "release": "v0.45.0", "subject": "feat: add compact agent-list wire contracts and PyO3 bindings"}, {"commit": "b9f33b0", "name": "select_agent_artifact_group", "release": "v0.45.0", "subject": "feat(agent-scan): select indexed session and clan generations"}, {"commit": "d201086", "name": "select_named_agent", "release": "v0.45.0", "subject": "feat(agent-scan): add bounded named lookup selection"}, {"commit": "7ac2081", "name": "select_unscanned_coverage", "release": "v0.45.0", "subject": "feat(finalizer): add shared unscanned-writes coverage and repair policy"}, {"commit": "7ac2081", "name": "suggest_unscanned_repair", "release": "v0.45.0", "subject": "feat(finalizer): add shared unscanned-writes coverage and repair policy"}, {"commit": "6cd9a0c", "name": "summarize_chop_batch", "release": "v0.45.0", "subject": "feat(axe-chop): versioned crash-safe chop batch contract"}, {"commit": "7ac2081", "name": "unscanned_wire_schema_version", "release": "v0.45.0", "subject": "feat(finalizer): add shared unscanned-writes coverage and repair policy"}, {"commit": "6524f37", "name": "upsert_notification_with_options", "release": "v0.45.0", "subject": "feat(notifications): store oversized payloads in sidecars"}, {"commit": "6cd9a0c", "name": "validate_chop_batch_manifest", "release": "v0.45.0", "subject": "feat(axe-chop): versioned crash-safe chop batch contract"}], "declared_floor": "0.44.2", "exit_code": 3, "message": "sase-core-rs==0.44.2 is missing 63 capability(s) that exist in a published sase-core release.", "status": "stale_actionable"}
✓ committed plans
[check] Skipping docs build; no docs inputs changed.
✗ test (scoped)
[validate_sase_core_rs_version] sase-core checkout is ahead of sase's compatibility window: source version 0.46.3 from /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/sase/repos/linked/sase-core/Cargo.toml does not satisfy `sase`'s `sase-core-rs==0.44.2` dependency in pyproject.toml. No action is needed: editable installs build from the checkout regardless, and `tools/ratchet_core_pin` moves the published pin on the release branch at release time.
[setup] Note: the sase-core checkout is ahead of the published sase-core-rs pin in pyproject.toml; dev installs build from /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/sase/repos/linked/sase-core regardless. This is normal — the release-branch reconciler ratchets the published pin at release time, so no action is needed here.
.venv/bin/python tools/setup_required_plugins
[setup] Installing required plugin sase-github>=0.2.5.
[setup] Installing required plugin sase-research-artifacts>=0.2.0.

┌───────────────────────────────────────────────────────┐
│                RUNNING: just test-scoped              │
└───────────────────────────────────────────────────────┘

---------- Running diff-scoped pytest selection... ----------
test selection escalated to the full suite (rules: core-identity-changed); 6048 test files in scope
coverage contexts: not consulted — the run escalates to the full suite, so ground truth had nothing to add
escalating to the governed full test lane (rules: core-identity-changed)
============================= test session starts ==============================
platform linux -- Python 3.14.7, pytest-9.0.2, pluggy-1.6.0
rootdir: /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10
configfile: pyproject.toml
testpaths: tests
plugins: cov-7.0.0, asyncio-1.3.0, hypothesis-6.151.9, xdist-3.8.0, inline-snapshot-0.32.5, mock-3.15.1
asyncio: mode=Mode.AUTO, debug=False, asyncio_default_fixture_loop_scope=None, asyncio_default_test_loop_scope=function
created: 14/14 workers
14 workers [64437 items]

........................................................................ [  0%]
........................................................................ [  0%]
........................................................................ [  0%]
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
........................................................................ [  2%]
........................................................................ [  2%]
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
........................................................................ [  4%]
........................................................................ [  4%]
........................................................................ [  4%]
........................................................................ [  4%]
........................................................................ [  4%]
........................................................................ [  4%]
........................................................................ [  4%]
........................................................s............... [  4%]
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
........................................................................ [  8%]
........................................................................ [  8%]
........................................................................ [  8%]
........................................................................ [  8%]
........................................................................ [  8%]
........................................................................ [  8%]
........................................................................ [  8%]
........................................................................ [  8%]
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
.......................s................................................ [ 11%]
........................................................................ [ 11%]
........................................................................ [ 11%]
........................................................................ [ 11%]
........................................................................ [ 11%]
........................................................................ [ 11%]
..................s..................................................... [ 11%]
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
........................................................................ [ 15%]
........................................................................ [ 15%]
........................................................................ [ 15%]
........................................................................ [ 15%]
........................................................................ [ 15%]
........................................................................ [ 15%]
........................................................................ [ 15%]
........................................................................ [ 15%]
........................................................................ [ 15%]
........................................................................ [ 16%]
........................................................................ [ 16%]
........................................................................ [ 16%]
............................s........................................... [ 16%]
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
........................................................................ [ 36%]
........................................................................ [ 36%]
........................................................................ [ 36%]
........................................................................ [ 36%]
..........................F............................................. [ 36%]
........................................................................ [ 36%]
........................................................................ [ 36%]
........................................................................ [ 36%]
........................................................................ [ 36%]
........................................................................ [ 37%]
........................................................................ [ 37%]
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
........................................................................ [ 39%]
........................................................................ [ 39%]
........................................................................ [ 39%]
........................................................................ [ 39%]
........................................................................ [ 39%]
........................................................................ [ 39%]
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
....................................s................................... [ 42%]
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
........................................................................ [ 49%]
........................................................................ [ 49%]
........................................................................ [ 49%]
........................................................................ [ 49%]
........................................................................ [ 49%]
s....................................................................... [ 49%]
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
........................................................................ [ 51%]
........................................................................ [ 51%]
........................................................................ [ 51%]
........................................................................ [ 51%]
........................................................................ [ 51%]
........................................................................ [ 51%]
...............................................s........................ [ 51%]
......................................................................ss [ 51%]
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
........................................................................ [ 57%]
........................................................................ [ 57%]
........................................................................ [ 57%]
........................................................................ [ 57%]
........................................................................ [ 57%]
........................................................................ [ 57%]
........................................................................ [ 57%]
........................................................................ [ 57%]
........................................................................ [ 57%]
........................................................................ [ 58%]
........................................................................ [ 58%]
........................................................................ [ 58%]
........................................................................ [ 58%]
........................................................................ [ 58%]
........................................................................ [ 58%]
........................................................................ [ 58%]
........................................................................ [ 58%]
.............................F....F....F..F...........................F. [ 58%]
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
......ssss.............................................................. [ 60%]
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
........................................................................ [ 62%]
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
................................F........FF............................. [ 65%]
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
........................................................................ [ 70%]
........................................................................ [ 70%]
........................................................................ [ 70%]
........................................................................ [ 70%]
........................................................................ [ 70%]
........................................................................ [ 70%]
..............s......................................................... [ 70%]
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
..........................s............................................. [ 83%]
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
........................................................................ [ 85%]
........................................................................ [ 85%]
........................................................................ [ 85%]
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
...........................s............................................ [ 91%]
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
........................................................................ [ 95%]
........................................................................ [ 95%]
........................................................................ [ 95%]
........................................................................ [ 95%]
........................................................................ [ 95%]
........................................................................ [ 95%]
........................................................................ [ 95%]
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
........................................................................ [ 97%]
........................................................................ [ 97%]
........................................................................ [ 97%]
........................................................................ [ 97%]
........................................................................ [ 97%]
........................................................................ [ 97%]
........................................................................ [ 97%]
........................................................................ [ 97%]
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
........................................................................ [ 99%]
........................................................................ [ 99%]
........................................................................ [ 99%]
........................................................................ [ 99%]
........................................................................ [ 99%]
........................................................................ [ 99%]
........................................................................ [ 99%]
........................................................................ [ 99%]
.....................................................................    [100%]/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.14/site-packages/_pytest/unraisableexception.py:67: PytestUnraisableExceptionWarning: Exception ignored while calling GC callback <function gc_cumulative_time.<locals>.gc_callback at 0x7feb19d6c460>: None

Traceback (most recent call last):
  File "/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.14/site-packages/hypothesis/internal/conjecture/junkdrawer.py", line 468, in gc_callback
    now = _perf_counter()
KeyboardInterrupt


  warnings.warn(pytest.PytestUnraisableExceptionWarning(msg))
/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.14/site-packages/_pytest/unraisableexception.py:67: PytestUnraisableExceptionWarning: Exception ignored while calling GC callback <function gc_cumulative_time.<locals>.gc_callback at 0x7f9e1b1e10c0>: None

Traceback (most recent call last):
  File "/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.14/site-packages/hypothesis/internal/conjecture/junkdrawer.py", line 468, in gc_callback
    now = _perf_counter()
KeyboardInterrupt


  warnings.warn(pytest.PytestUnraisableExceptionWarning(msg))
/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.14/site-packages/_pytest/unraisableexception.py:67: PytestUnraisableExceptionWarning: Exception ignored while calling GC callback <function gc_cumulative_time.<locals>.gc_callback at 0x7f09d32149e0>: None

Traceback (most recent call last):
  File "/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.14/site-packages/hypothesis/internal/conjecture/junkdrawer.py", line 468, in gc_callback
    now = _perf_counter()
KeyboardInterrupt


  warnings.warn(pytest.PytestUnraisableExceptionWarning(msg))
/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.14/site-packages/_pytest/unraisableexception.py:67: PytestUnraisableExceptionWarning: Exception ignored while calling GC callback <function gc_cumulative_time.<locals>.gc_callback at 0x7f61a5bb4040>: None

Traceback (most recent call last):
  File "/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.14/site-packages/hypothesis/internal/conjecture/junkdrawer.py", line 468, in gc_callback
    now = _perf_counter()
KeyboardInterrupt


  warnings.warn(pytest.PytestUnraisableExceptionWarning(msg))


═══════════════════════════════ inline-snapshot ════════════════════════════════
INFO: inline-snapshot was disabled because you used xdist. This means that tests
with snapshots will continue to run, but snapshot(x) will only return x and 
inline-snapshot will not be able to fix snapshots or generate reports.


=================================== FAILURES ===================================
___________ test_resumed_sidecar_row_is_matched_by_exact_cwd[False] ____________
[gw10] linux -- Python 3.14.7 /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/bin/python

repo = DirtyRepo(name='plans', path='/var/tmp/sase-02a72d87/pytest-of-bryan/pytest-0/popen-gw10/test_resumed_sidecar_row_is_ma0/plans', changed_files=('src/app.py',), kind='sibling')
context = FinalizerExecutionContext(artifacts_dir='/var/tmp/sase-02a72d87/pytest-of-bryan/pytest-0/popen-gw10/test_resumed_sidec...al object at 0x7f09e8129610>, tracker=<sase.finalizers.status_summary.FinalizerStatusTracker object at 0x7f09e85ced50>)

    def _verify_settled_or_raise(
        repo: DirtyRepo,
        context: FinalizerExecutionContext,
        *,
        provider: Any,
        invoke_result: InvokeResult,
        attempts: list[FinalizerAttemptWire],
        evidence: list[FinalizerOutcomeEvidenceWire],
        instance_id: str,
        git_changed_files_fn: _GitChangedFiles,
        git_head_commit_id_fn: _GitHeadCommitId,
        git_unpushed_records_fn: _GitUnpushedRecords,
    ) -> ConflictRepairResult:
        if _repo_is_settled_after_repair(
            repo,
            provider=provider,
            git_changed_files_fn=git_changed_files_fn,
            git_unpushed_records_fn=git_unpushed_records_fn,
        ):
            evidence.append(
                FinalizerOutcomeEvidenceWire(
                    kind="conflict_repair", value="resolved_without_commit"
                )
            )
            evidence.append(
                FinalizerOutcomeEvidenceWire(
                    kind="head_sha", value=git_head_commit_id_fn(repo.path)
                )
            )
            return ConflictRepairResult(
                invoke_result=invoke_result,
                resolved_without_commit=True,
            )
        try:
>           unpushed = _safe_unpushed_records(repo.path, git_unpushed_records_fn)
                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

src/sase/finalizers/commit_repair_conflict.py:352: 
_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ 
src/sase/finalizers/commit_repair_conflict.py:259: in _safe_unpushed_records
    records = git_unpushed_records_fn(repo_path)
              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ 

repo_path = '/var/tmp/sase-02a72d87/pytest-of-bryan/pytest-0/popen-gw10/test_resumed_sidecar_row_is_ma0/plans'

    def _default_unpushed_records(repo_path: str) -> tuple[tuple[str, str, str], ...]:
        try:
            scan = scan_unpushed_commits(repo_path, fetch=True)
        except Exception:
            return ()
        if scan.remote_missing:
>           raise RemoteBaselineMissing(repo_path)
E           sase.llm_provider.commit_finalizer_remote_baseline.RemoteBaselineMissing: remote baseline missing for /var/tmp/sase-02a72d87/pytest-of-bryan/pytest-0/popen-gw10/test_resumed_sidecar_row_is_ma0/plans

src/sase/finalizers/commit_repair_conflict.py:66: RemoteBaselineMissing

The above exception was the direct cause of the following exception:

instance = ConfiguredFinalizerInstance(instance_id='commit', provider_ref='builtin@commit', after=(), max_attempts=2, refusal='de...l': FinalizerFieldProvenance(layer='default', path=None), 'use': FinalizerFieldProvenance(layer='default', path=None)})
context = FinalizerExecutionContext(artifacts_dir='/var/tmp/sase-02a72d87/pytest-of-bryan/pytest-0/popen-gw10/test_resumed_sidec...al object at 0x7f09e8129610>, tracker=<sase.finalizers.status_summary.FinalizerStatusTracker object at 0x7f09e85ced50>)
ledger = InstanceLedger(instance_id='commit', max_attempts=2, consumed=1, next_attempt=2, attempts=[FinalizerAttemptWire(attemp...s_ma0/plans', severity='error', instance_id='commit', attempt=1)], refusal_reason=None, deferral=None, status='failed')

    def _run_budgeted_commit(
        instance: Any,
        context: FinalizerExecutionContext,
        ledger: InstanceLedger,
        *,
        journal: ProgressJournal | None = None,
        provider: Any,
        invoke_result: Any,
        model_tier: ModelTier,
        suppress_output: bool,
        model_override: str | None,
        options: Any,
        artifacts_dir: str | None,
        original_prompt: str | None = None,
        no_model: bool = False,
    ) -> BuiltinCommitExecution:
        current_result = invoke_result
        ledger_before_run = load_commit_results(artifact_root(context.artifacts_dir))
        while True:
            consumed_before = ledger.consumed
            try:
>               execution = execute_commit_finalizer(
                    instance,
                    context,
                    provider=provider,
                    invoke_result=current_result,
                    model_tier=model_tier,
                    suppress_output=suppress_output,
                    model_override=model_override,
                    options=options,
                    ledger=ledger,
                    ledger_before_already_clean=ledger_before_run,
                )

src/sase/finalizers/controller_cycle.py:224: 
_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ 
src/sase/finalizers/commit_execution.py:438: in execute_commit_finalizer
    dispatched = dispatch_commit_decisions(
src/sase/finalizers/commit_dispatch.py:434: in dispatch_commit_decisions
    repair_result = resolve_commit_conflict(
src/sase/finalizers/commit_repair.py:113: in resolve_commit_conflict
    return _conflict_repair.resolve_commit_conflict(
src/sase/finalizers/commit_repair_conflict.py:240: in resolve_commit_conflict
    return _verify_settled_or_raise(
_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ 

repo = DirtyRepo(name='plans', path='/var/tmp/sase-02a72d87/pytest-of-bryan/pytest-0/popen-gw10/test_resumed_sidecar_row_is_ma0/plans', changed_files=('src/app.py',), kind='sibling')
context = FinalizerExecutionContext(artifacts_dir='/var/tmp/sase-02a72d87/pytest-of-bryan/pytest-0/popen-gw10/test_resumed_sidec...al object at 0x7f09e8129610>, tracker=<sase.finalizers.status_summary.FinalizerStatusTracker object at 0x7f09e85ced50>)

    def _verify_settled_or_raise(
        repo: DirtyRepo,
        context: FinalizerExecutionContext,
        *,
        provider: Any,
        invoke_result: InvokeResult,
        attempts: list[FinalizerAttemptWire],
        evidence: list[FinalizerOutcomeEvidenceWire],
        instance_id: str,
        git_changed_files_fn: _GitChangedFiles,
        git_head_commit_id_fn: _GitHeadCommitId,
        git_unpushed_records_fn: _GitUnpushedRecords,
    ) -> ConflictRepairResult:
        if _repo_is_settled_after_repair(
            repo,
            provider=provider,
            git_changed_files_fn=git_changed_files_fn,
            git_unpushed_records_fn=git_unpushed_records_fn,
        ):
            evidence.append(
                FinalizerOutcomeEvidenceWire(
                    kind="conflict_repair", value="resolved_without_commit"
                )
            )
            evidence.append(
                FinalizerOutcomeEvidenceWire(
                    kind="head_sha", value=git_head_commit_id_fn(repo.path)
                )
            )
            return ConflictRepairResult(
                invoke_result=invoke_result,
                resolved_without_commit=True,
            )
        try:
            unpushed = _safe_unpushed_records(repo.path, git_unpushed_records_fn)
        except RemoteBaselineMissing as exc:
            message_text = f"remote baseline missing for managed checkout {exc.repo_path}"
>           raise BuiltinCommitFinalizerError(
                message_text,
                result=failed_result(
                    instance_id,
                    "remote_baseline_missing",
                    message_text,
                    attempts=attempts,
                    evidence=evidence,
                ),
                invoke_result=invoke_result,
            ) from exc
E           sase.finalizers.commit_types.BuiltinCommitFinalizerError: remote baseline missing for managed checkout /var/tmp/sase-02a72d87/pytest-of-bryan/pytest-0/popen-gw10/test_resumed_sidecar_row_is_ma0/plans

src/sase/finalizers/commit_repair_conflict.py:355: BuiltinCommitFinalizerError

The above exception was the direct cause of the following exception:

tmp_path = PosixPath('/var/tmp/sase-02a72d87/pytest-of-bryan/pytest-0/popen-gw10/test_resumed_sidecar_row_is_ma0')
monkeypatch = <_pytest.monkeypatch.MonkeyPatch object at 0x7f0a1e76e6d0>
marker_matches_sidecar = False

    @pytest.mark.parametrize("marker_matches_sidecar", [True, False])
    def test_resumed_sidecar_row_is_matched_by_exact_cwd(
        tmp_path: Path,
        monkeypatch: pytest.MonkeyPatch,
        marker_matches_sidecar: bool,
    ) -> None:
        """A resumed sidecar row counts only when its cwd is that sidecar."""
        repo = tmp_path / "repo"
        repo.mkdir()
        sidecar = tmp_path / "plans"
        sidecar.mkdir()
        artifacts = tmp_path / "artifacts"
        prepare_agent_env(monkeypatch, artifacts, repo)
        dirty = {"repos": (dirty_repo(sidecar, name="plans", kind="sibling"),)}
        patch_dirty(monkeypatch, repo, dirty)
        calls: list[str] = []
    
        def run_stitch(
            repo_arg: DirtyRepo,
            _message: str,
            _excludes: tuple[str, ...],
            _context: object,
        ) -> StitchCommandResult:
            calls.append("create")
            return StitchCommandResult(returncode=EXIT_CODE_CONFLICT, stderr="conflict\n")
    
        def resume(
            repo_arg: DirtyRepo,
            _context: object,
        ) -> StitchCommandResult:
            calls.append("resume")
            dirty["repos"] = ()
            marker_cwd = str(sidecar) if marker_matches_sidecar else str(repo)
            (artifacts / "commit_results.json").write_text(
                json.dumps(
                    [
                        {
                            "cwd": marker_cwd,
                            "result": "ok",
                            "commit_sha": "a" * 40,
                            "commit_tree": "b" * 40,
                        }
                    ]
                ),
                encoding="utf-8",
            )
            return StitchCommandResult(returncode=0, stdout="resumed\n")
    
        monkeypatch.setattr(
            "sase.finalizers.commit_execution.run_stitch_create", run_stitch
        )
        monkeypatch.setattr("sase.finalizers.commit_execution.run_stitch_resume", resume)
        provider = MagicMock()
        provider.invoke.return_value = InvokeResult(content="resolved")
    
        submit_commit(artifacts)
        if marker_matches_sidecar:
            result = run_controller(artifacts, provider)
            assert calls == ["create", "resume"]
            assert "resolved" in result.content
            payload = json.loads((artifacts / "finalizer_result.json").read_text())
            assert payload["status"] == "success"
        else:
            with pytest.raises(
                BuiltinCommitFinalizerError,
                match="no commit_results.json entry was recorded",
            ):
>               run_controller(artifacts, provider)

tests/test_finalizers_protocol_harness_controller.py:174: 
_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ 
tests/finalizers_protocol_harness_test_helpers.py:118: in run_controller
    return run_finalizers(
src/sase/finalizers/controller_run.py:176: in run_finalizers
    return _run_finalizers(
src/sase/finalizers/controller_run.py:336: in _run_finalizers
    current_result = execute_pending_entry(
src/sase/finalizers/controller_cycle.py:103: in execute_pending_entry
    execution = _run_budgeted_commit(
_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ 

instance = ConfiguredFinalizerInstance(instance_id='commit', provider_ref='builtin@commit', after=(), max_attempts=2, refusal='de...l': FinalizerFieldProvenance(layer='default', path=None), 'use': FinalizerFieldProvenance(layer='default', path=None)})
context = FinalizerExecutionContext(artifacts_dir='/var/tmp/sase-02a72d87/pytest-of-bryan/pytest-0/popen-gw10/test_resumed_sidec...al object at 0x7f09e8129610>, tracker=<sase.finalizers.status_summary.FinalizerStatusTracker object at 0x7f09e85ced50>)
ledger = InstanceLedger(instance_id='commit', max_attempts=2, consumed=1, next_attempt=2, attempts=[FinalizerAttemptWire(attemp...s_ma0/plans', severity='error', instance_id='commit', attempt=1)], refusal_reason=None, deferral=None, status='failed')

    def _run_budgeted_commit(
        instance: Any,
        context: FinalizerExecutionContext,
        ledger: InstanceLedger,
        *,
        journal: ProgressJournal | None = None,
        provider: Any,
        invoke_result: Any,
        model_tier: ModelTier,
        suppress_output: bool,
        model_override: str | None,
        options: Any,
        artifacts_dir: str | None,
        original_prompt: str | None = None,
        no_model: bool = False,
    ) -> BuiltinCommitExecution:
        current_result = invoke_result
        ledger_before_run = load_commit_results(artifact_root(context.artifacts_dir))
        while True:
            consumed_before = ledger.consumed
            try:
                execution = execute_commit_finalizer(
                    instance,
                    context,
                    provider=provider,
                    invoke_result=current_result,
                    model_tier=model_tier,
                    suppress_output=suppress_output,
                    model_override=model_override,
                    options=options,
                    ledger=ledger,
                    ledger_before_already_clean=ledger_before_run,
                )
            except BuiltinCommitFinalizerError as exc:
                if (
                    exc.code == "stale_commit_declaration"
                    and not no_model
                    and not declaration_recovery_spent(artifacts_dir)
                    and ledger.consumed == consumed_before
                ):
                    if journal is not None:
                        current_result = ensure_declaration_with_events(
                            journal,
                            provider=provider,
                            invoke_result=exc.invoke_result or current_result,
                            model_tier=model_tier,
                            suppress_output=suppress_output,
                            model_override=model_override,
                            artifacts_dir=artifacts_dir,
                            options=options,
                            original_prompt=original_prompt,
                        )
                    else:
                        current_result = ensure_current_declaration(
                            provider=provider,
                            invoke_result=exc.invoke_result or current_result,
                            model_tier=model_tier,
                            suppress_output=suppress_output,
                            model_override=model_override,
                            artifacts_dir=artifacts_dir,
                            options=options,
                            original_prompt=original_prompt,
                        )
                    execution = execute_commit_finalizer(
                        instance,
                        context,
                        provider=provider,
                        invoke_result=current_result,
                        model_tier=model_tier,
                        suppress_output=suppress_output,
                        model_override=model_override,
                        options=options,
                        ledger=ledger,
                        ledger_before_already_clean=ledger_before_run,
                    )
                    return BuiltinCommitExecution(
                        invoke_result=execution.invoke_result,
                        result=ledger.record(execution.result),
                    )
                merged = ledger.record(exc.result)
                if (
                    ledger.consumed > consumed_before
                    and is_retryable_result(exc.result)
                    and ledger.remaining() > 0
                ):
                    if exc.invoke_result is not None:
                        current_result = exc.invoke_result
                    continue
>               raise BuiltinCommitFinalizerError(
                    result_failure_message(merged),
                    result=merged,
                    invoke_result=exc.invoke_result,
                ) from exc
E               sase.finalizers.commit_types.BuiltinCommitFinalizerError: remote baseline missing for managed checkout /var/tmp/sase-02a72d87/pytest-of-bryan/pytest-0/popen-gw10/test_resumed_sidecar_row_is_ma0/plans

src/sase/finalizers/controller_cycle.py:291: BuiltinCommitFinalizerError

During handling of the above exception, another exception occurred:

tmp_path = PosixPath('/var/tmp/sase-02a72d87/pytest-of-bryan/pytest-0/popen-gw10/test_resumed_sidecar_row_is_ma0')
monkeypatch = <_pytest.monkeypatch.MonkeyPatch object at 0x7f0a1e76e6d0>
marker_matches_sidecar = False

    @pytest.mark.parametrize("marker_matches_sidecar", [True, False])
    def test_resumed_sidecar_row_is_matched_by_exact_cwd(
        tmp_path: Path,
        monkeypatch: pytest.MonkeyPatch,
        marker_matches_sidecar: bool,
    ) -> None:
        """A resumed sidecar row counts only when its cwd is that sidecar."""
        repo = tmp_path / "repo"
        repo.mkdir()
        sidecar = tmp_path / "plans"
        sidecar.mkdir()
        artifacts = tmp_path / "artifacts"
        prepare_agent_env(monkeypatch, artifacts, repo)
        dirty = {"repos": (dirty_repo(sidecar, name="plans", kind="sibling"),)}
        patch_dirty(monkeypatch, repo, dirty)
        calls: list[str] = []
    
        def run_stitch(
            repo_arg: DirtyRepo,
            _message: str,
            _excludes: tuple[str, ...],
            _context: object,
        ) -> StitchCommandResult:
            calls.append("create")
            return StitchCommandResult(returncode=EXIT_CODE_CONFLICT, stderr="conflict\n")
    
        def resume(
            repo_arg: DirtyRepo,
            _context: object,
        ) -> StitchCommandResult:
            calls.append("resume")
            dirty["repos"] = ()
            marker_cwd = str(sidecar) if marker_matches_sidecar else str(repo)
            (artifacts / "commit_results.json").write_text(
                json.dumps(
                    [
                        {
                            "cwd": marker_cwd,
                            "result": "ok",
                            "commit_sha": "a" * 40,
                            "commit_tree": "b" * 40,
                        }
                    ]
                ),
                encoding="utf-8",
            )
            return StitchCommandResult(returncode=0, stdout="resumed\n")
    
        monkeypatch.setattr(
            "sase.finalizers.commit_execution.run_stitch_create", run_stitch
        )
        monkeypatch.setattr("sase.finalizers.commit_execution.run_stitch_resume", resume)
        provider = MagicMock()
        provider.invoke.return_value = InvokeResult(content="resolved")
    
        submit_commit(artifacts)
        if marker_matches_sidecar:
            result = run_controller(artifacts, provider)
            assert calls == ["create", "resume"]
            assert "resolved" in result.content
            payload = json.loads((artifacts / "finalizer_result.json").read_text())
            assert payload["status"] == "success"
        else:
>           with pytest.raises(
                BuiltinCommitFinalizerError,
                match="no commit_results.json entry was recorded",
            ):
E           AssertionError: Regex pattern did not match.
E             Expected regex: 'no commit_results.json entry was recorded'
E             Actual message: 'remote baseline missing for managed checkout /var/tmp/sase-02a72d87/pytest-of-bryan/pytest-0/popen-gw10/test_resumed_sidecar_row_is_ma0/plans'

tests/test_finalizers_protocol_harness_controller.py:170: AssertionError
------------------------------ Captured log call -------------------------------
WARNING  sase.llm_provider._instruction_boundary:_instruction_boundary.py:591 instruction delivery render failed: invalid fact provider='unknown'; valid values: agy, claude, codex, fakey, grok, muse, opencode, qwen
____ test_conflict_repair_resume_without_marker_succeeds_when_repo_settled _____
[gw9] linux -- Python 3.14.7 /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/bin/python

repo = DirtyRepo(name='main', path='/var/tmp/sase-02a72d87/pytest-of-bryan/pytest-0/popen-gw9/test_conflict_repair_resume_wi0/repo', changed_files=('src/app.py',), kind='main')
context = FinalizerExecutionContext(artifacts_dir='/var/tmp/sase-02a72d87/pytest-of-bryan/pytest-0/popen-gw9/test_conflict_repai...}, obligations=(), attempt=None, assigned_bead_id=None, assigned_bead_primary_repo_id=None, journal=None, tracker=None)

    def _verify_settled_or_raise(
        repo: DirtyRepo,
        context: FinalizerExecutionContext,
        *,
        provider: Any,
        invoke_result: InvokeResult,
        attempts: list[FinalizerAttemptWire],
        evidence: list[FinalizerOutcomeEvidenceWire],
        instance_id: str,
        git_changed_files_fn: _GitChangedFiles,
        git_head_commit_id_fn: _GitHeadCommitId,
        git_unpushed_records_fn: _GitUnpushedRecords,
    ) -> ConflictRepairResult:
        if _repo_is_settled_after_repair(
            repo,
            provider=provider,
            git_changed_files_fn=git_changed_files_fn,
            git_unpushed_records_fn=git_unpushed_records_fn,
        ):
            evidence.append(
                FinalizerOutcomeEvidenceWire(
                    kind="conflict_repair", value="resolved_without_commit"
                )
            )
            evidence.append(
                FinalizerOutcomeEvidenceWire(
                    kind="head_sha", value=git_head_commit_id_fn(repo.path)
                )
            )
            return ConflictRepairResult(
                invoke_result=invoke_result,
                resolved_without_commit=True,
            )
        try:
>           unpushed = _safe_unpushed_records(repo.path, git_unpushed_records_fn)
                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

src/sase/finalizers/commit_repair_conflict.py:352: 
_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ 
src/sase/finalizers/commit_repair_conflict.py:259: in _safe_unpushed_records
    records = git_unpushed_records_fn(repo_path)
              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ 

repo_path = '/var/tmp/sase-02a72d87/pytest-of-bryan/pytest-0/popen-gw9/test_conflict_repair_resume_wi0/repo'

    def _default_unpushed_records(repo_path: str) -> tuple[tuple[str, str, str], ...]:
        try:
            scan = scan_unpushed_commits(repo_path, fetch=True)
        except Exception:
            return ()
        if scan.remote_missing:
>           raise RemoteBaselineMissing(repo_path)
E           sase.llm_provider.commit_finalizer_remote_baseline.RemoteBaselineMissing: remote baseline missing for /var/tmp/sase-02a72d87/pytest-of-bryan/pytest-0/popen-gw9/test_conflict_repair_resume_wi0/repo

src/sase/finalizers/commit_repair_conflict.py:66: RemoteBaselineMissing

The above exception was the direct cause of the following exception:

tmp_path = PosixPath('/var/tmp/sase-02a72d87/pytest-of-bryan/pytest-0/popen-gw9/test_conflict_repair_resume_wi0')
monkeypatch = <_pytest.monkeypatch.MonkeyPatch object at 0x7f24e24351d0>

    def test_conflict_repair_resume_without_marker_succeeds_when_repo_settled(
        tmp_path: Path,
        monkeypatch: pytest.MonkeyPatch,
    ) -> None:
        repo_path = tmp_path / "repo"
        repo_path.mkdir()
        artifacts = tmp_path / "artifacts"
        artifacts.mkdir()
        dirty = _repo(repo_path, changed_files=("src/app.py",))
        changed_files: list[str] = []
        provider = MagicMock()
        provider.invoke.return_value = InvokeResult(content="resolved")
        provider.is_sync_in_progress.return_value = False
        provider.get_conflicted_files.return_value = []
        monkeypatch.setattr(
            "sase.finalizers.commit_repair.git_changed_files",
            lambda _path: list(changed_files),
        )
        monkeypatch.setattr(
            "sase.finalizers.commit_repair.git_head_commit_id",
            lambda _path: "h" * 40,
        )
    
        def stitch_runner(
            _repo_arg: DirtyRepo,
            _message: str,
            _excludes: Sequence[str],
            _context_arg: FinalizerExecutionContext,
        ) -> StitchCommandResult:
            return StitchCommandResult(returncode=EXIT_CODE_CONFLICT)
    
        def resume_runner(
            _repo_arg: DirtyRepo,
            _context_arg: FinalizerExecutionContext,
        ) -> StitchCommandResult:
            return StitchCommandResult(returncode=0, stdout="nothing to finish\n")
    
>       result = _dispatch(
            repo=dirty,
            artifacts=artifacts,
            changed_files=changed_files,
            stitch_runner=stitch_runner,
            resume_runner=resume_runner,
            provider=provider,
        )

tests/test_commit_dispatch_conflict_repair_resume.py:73: 
_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ 
tests/_commit_dispatch_conflict_repair_helpers.py:110: in _dispatch
    return dispatch_commit_decisions(
src/sase/finalizers/commit_dispatch.py:434: in dispatch_commit_decisions
    repair_result = resolve_commit_conflict(
src/sase/finalizers/commit_repair.py:113: in resolve_commit_conflict
    return _conflict_repair.resolve_commit_conflict(
src/sase/finalizers/commit_repair_conflict.py:240: in resolve_commit_conflict
    return _verify_settled_or_raise(
_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ 

repo = DirtyRepo(name='main', path='/var/tmp/sase-02a72d87/pytest-of-bryan/pytest-0/popen-gw9/test_conflict_repair_resume_wi0/repo', changed_files=('src/app.py',), kind='main')
context = FinalizerExecutionContext(artifacts_dir='/var/tmp/sase-02a72d87/pytest-of-bryan/pytest-0/popen-gw9/test_conflict_repai...}, obligations=(), attempt=None, assigned_bead_id=None, assigned_bead_primary_repo_id=None, journal=None, tracker=None)

    def _verify_settled_or_raise(
        repo: DirtyRepo,
        context: FinalizerExecutionContext,
        *,
        provider: Any,
        invoke_result: InvokeResult,
        attempts: list[FinalizerAttemptWire],
        evidence: list[FinalizerOutcomeEvidenceWire],
        instance_id: str,
        git_changed_files_fn: _GitChangedFiles,
        git_head_commit_id_fn: _GitHeadCommitId,
        git_unpushed_records_fn: _GitUnpushedRecords,
    ) -> ConflictRepairResult:
        if _repo_is_settled_after_repair(
            repo,
            provider=provider,
            git_changed_files_fn=git_changed_files_fn,
            git_unpushed_records_fn=git_unpushed_records_fn,
        ):
            evidence.append(
                FinalizerOutcomeEvidenceWire(
                    kind="conflict_repair", value="resolved_without_commit"
                )
            )
            evidence.append(
                FinalizerOutcomeEvidenceWire(
                    kind="head_sha", value=git_head_commit_id_fn(repo.path)
                )
            )
            return ConflictRepairResult(
                invoke_result=invoke_result,
                resolved_without_commit=True,
            )
        try:
            unpushed = _safe_unpushed_records(repo.path, git_unpushed_records_fn)
        except RemoteBaselineMissing as exc:
            message_text = f"remote baseline missing for managed checkout {exc.repo_path}"
>           raise BuiltinCommitFinalizerError(
                message_text,
                result=failed_result(
                    instance_id,
                    "remote_baseline_missing",
                    message_text,
                    attempts=attempts,
                    evidence=evidence,
                ),
                invoke_result=invoke_result,
            ) from exc
E           sase.finalizers.commit_types.BuiltinCommitFinalizerError: remote baseline missing for managed checkout /var/tmp/sase-02a72d87/pytest-of-bryan/pytest-0/popen-gw9/test_conflict_repair_resume_wi0/repo

src/sase/finalizers/commit_repair_conflict.py:355: BuiltinCommitFinalizerError
------------------------------ Captured log call -------------------------------
WARNING  sase.llm_provider._instruction_boundary:_instruction_boundary.py:591 instruction delivery render failed: invalid fact provider='unknown'; valid values: agy, claude, codex, fakey, grok, muse, opencode, qwen
_ test_conflict_repair_resume_without_marker_fails_when_repo_unsettled[True-conflicted_files0-changed_files0] _
[gw9] linux -- Python 3.14.7 /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/bin/python

tmp_path = PosixPath('/var/tmp/sase-02a72d87/pytest-of-bryan/pytest-0/popen-gw9/test_conflict_repair_resume_wi1')
monkeypatch = <_pytest.monkeypatch.MonkeyPatch object at 0x7f24e0b4d390>
sync_in_progress = True, conflicted_files = [], changed_files = []

    @pytest.mark.parametrize(
        ("sync_in_progress", "conflicted_files", "changed_files"),
        [
            (True, [], []),
            (False, ["src/app.py"], []),
            (False, [], ["src/app.py"]),
        ],
    )
    def test_conflict_repair_resume_without_marker_fails_when_repo_unsettled(
        tmp_path: Path,
        monkeypatch: pytest.MonkeyPatch,
        sync_in_progress: bool,
        conflicted_files: list[str],
        changed_files: list[str],
    ) -> None:
        repo_path = tmp_path / "repo"
        repo_path.mkdir()
        artifacts = tmp_path / "artifacts"
        artifacts.mkdir()
        dirty = _repo(repo_path, changed_files=("src/app.py",))
        provider = MagicMock()
        provider.invoke.return_value = InvokeResult(content="resolved")
        provider.is_sync_in_progress.return_value = sync_in_progress
        provider.get_conflicted_files.return_value = conflicted_files
        monkeypatch.setattr(
            "sase.finalizers.commit_repair.git_changed_files",
            lambda _path: list(changed_files),
        )
    
        def stitch_runner(
            _repo_arg: DirtyRepo,
            _message: str,
            _excludes: Sequence[str],
            _context_arg: FinalizerExecutionContext,
        ) -> StitchCommandResult:
            return StitchCommandResult(returncode=EXIT_CODE_CONFLICT)
    
        def resume_runner(
            _repo_arg: DirtyRepo,
            _context_arg: FinalizerExecutionContext,
        ) -> StitchCommandResult:
            return StitchCommandResult(returncode=0, stdout="nothing to finish\n")
    
        with pytest.raises(BuiltinCommitFinalizerError) as exc_info:
            _dispatch(
                repo=dirty,
                artifacts=artifacts,
                changed_files=changed_files,
                stitch_runner=stitch_runner,
                resume_runner=resume_runner,
                provider=provider,
            )
    
>       assert exc_info.value.code == "missing_commit_result"
E       AssertionError: assert 'remote_baseline_missing' == 'missing_commit_result'
E         
E         - missing_commit_result
E         + remote_baseline_missing

tests/test_commit_dispatch_conflict_repair_resume.py:145: AssertionError
------------------------------ Captured log call -------------------------------
WARNING  sase.llm_provider._instruction_boundary:_instruction_boundary.py:591 instruction delivery render failed: invalid fact provider='unknown'; valid values: agy, claude, codex, fakey, grok, muse, opencode, qwen
_ test_conflict_repair_resume_without_marker_fails_when_repo_unsettled[False-conflicted_files1-changed_files1] _
[gw9] linux -- Python 3.14.7 /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/bin/python

tmp_path = PosixPath('/var/tmp/sase-02a72d87/pytest-of-bryan/pytest-0/popen-gw9/test_conflict_repair_resume_wi2')
monkeypatch = <_pytest.monkeypatch.MonkeyPatch object at 0x7f24e24499b0>
sync_in_progress = False, conflicted_files = ['src/app.py'], changed_files = []

    @pytest.mark.parametrize(
        ("sync_in_progress", "conflicted_files", "changed_files"),
        [
            (True, [], []),
            (False, ["src/app.py"], []),
            (False, [], ["src/app.py"]),
        ],
    )
    def test_conflict_repair_resume_without_marker_fails_when_repo_unsettled(
        tmp_path: Path,
        monkeypatch: pytest.MonkeyPatch,
        sync_in_progress: bool,
        conflicted_files: list[str],
        changed_files: list[str],
    ) -> None:
        repo_path = tmp_path / "repo"
        repo_path.mkdir()
        artifacts = tmp_path / "artifacts"
        artifacts.mkdir()
        dirty = _repo(repo_path, changed_files=("src/app.py",))
        provider = MagicMock()
        provider.invoke.return_value = InvokeResult(content="resolved")
        provider.is_sync_in_progress.return_value = sync_in_progress
        provider.get_conflicted_files.return_value = conflicted_files
        monkeypatch.setattr(
            "sase.finalizers.commit_repair.git_changed_files",
            lambda _path: list(changed_files),
        )
    
        def stitch_runner(
            _repo_arg: DirtyRepo,
            _message: str,
            _excludes: Sequence[str],
            _context_arg: FinalizerExecutionContext,
        ) -> StitchCommandResult:
            return StitchCommandResult(returncode=EXIT_CODE_CONFLICT)
    
        def resume_runner(
            _repo_arg: DirtyRepo,
            _context_arg: FinalizerExecutionContext,
        ) -> StitchCommandResult:
            return StitchCommandResult(returncode=0, stdout="nothing to finish\n")
    
        with pytest.raises(BuiltinCommitFinalizerError) as exc_info:
            _dispatch(
                repo=dirty,
                artifacts=artifacts,
                changed_files=changed_files,
                stitch_runner=stitch_runner,
                resume_runner=resume_runner,
                provider=provider,
            )
    
>       assert exc_info.value.code == "missing_commit_result"
E       AssertionError: assert 'remote_baseline_missing' == 'missing_commit_result'
E         
E         - missing_commit_result
E         + remote_baseline_missing

tests/test_commit_dispatch_conflict_repair_resume.py:145: AssertionError
------------------------------ Captured log call -------------------------------
WARNING  sase.llm_provider._instruction_boundary:_instruction_boundary.py:591 instruction delivery render failed: invalid fact provider='unknown'; valid values: agy, claude, codex, fakey, grok, muse, opencode, qwen
_ test_conflict_repair_resume_without_marker_fails_when_repo_unsettled[False-conflicted_files2-changed_files2] _
[gw9] linux -- Python 3.14.7 /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/bin/python

tmp_path = PosixPath('/var/tmp/sase-02a72d87/pytest-of-bryan/pytest-0/popen-gw9/test_conflict_repair_resume_wi3')
monkeypatch = <_pytest.monkeypatch.MonkeyPatch object at 0x7f24e0435160>
sync_in_progress = False, conflicted_files = [], changed_files = ['src/app.py']

    @pytest.mark.parametrize(
        ("sync_in_progress", "conflicted_files", "changed_files"),
        [
            (True, [], []),
            (False, ["src/app.py"], []),
            (False, [], ["src/app.py"]),
        ],
    )
    def test_conflict_repair_resume_without_marker_fails_when_repo_unsettled(
        tmp_path: Path,
        monkeypatch: pytest.MonkeyPatch,
        sync_in_progress: bool,
        conflicted_files: list[str],
        changed_files: list[str],
    ) -> None:
        repo_path = tmp_path / "repo"
        repo_path.mkdir()
        artifacts = tmp_path / "artifacts"
        artifacts.mkdir()
        dirty = _repo(repo_path, changed_files=("src/app.py",))
        provider = MagicMock()
        provider.invoke.return_value = InvokeResult(content="resolved")
        provider.is_sync_in_progress.return_value = sync_in_progress
        provider.get_conflicted_files.return_value = conflicted_files
        monkeypatch.setattr(
            "sase.finalizers.commit_repair.git_changed_files",
            lambda _path: list(changed_files),
        )
    
        def stitch_runner(
            _repo_arg: DirtyRepo,
            _message: str,
            _excludes: Sequence[str],
            _context_arg: FinalizerExecutionContext,
        ) -> StitchCommandResult:
            return StitchCommandResult(returncode=EXIT_CODE_CONFLICT)
    
        def resume_runner(
            _repo_arg: DirtyRepo,
            _context_arg: FinalizerExecutionContext,
        ) -> StitchCommandResult:
            return StitchCommandResult(returncode=0, stdout="nothing to finish\n")
    
        with pytest.raises(BuiltinCommitFinalizerError) as exc_info:
            _dispatch(
                repo=dirty,
                artifacts=artifacts,
                changed_files=changed_files,
                stitch_runner=stitch_runner,
                resume_runner=resume_runner,
                provider=provider,
            )
    
>       assert exc_info.value.code == "missing_commit_result"
E       AssertionError: assert 'remote_baseline_missing' == 'missing_commit_result'
E         
E         - missing_commit_result
E         + remote_baseline_missing

tests/test_commit_dispatch_conflict_repair_resume.py:145: AssertionError
------------------------------ Captured log call -------------------------------
WARNING  sase.llm_provider._instruction_boundary:_instruction_boundary.py:591 instruction delivery render failed: invalid fact provider='unknown'; valid values: agy, claude, codex, fakey, grok, muse, opencode, qwen
________ test_conflict_repair_resume_without_marker_hands_off_new_repo _________
[gw9] linux -- Python 3.14.7 /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/bin/python

repo = DirtyRepo(name='main', path='/var/tmp/sase-02a72d87/pytest-of-bryan/pytest-0/popen-gw9/test_conflict_repair_resume_wi4/repo', changed_files=('src/app.py',), kind='main')
context = FinalizerExecutionContext(artifacts_dir='/var/tmp/sase-02a72d87/pytest-of-bryan/pytest-0/popen-gw9/test_conflict_repai...}, obligations=(), attempt=None, assigned_bead_id=None, assigned_bead_primary_repo_id=None, journal=None, tracker=None)

    def _verify_settled_or_raise(
        repo: DirtyRepo,
        context: FinalizerExecutionContext,
        *,
        provider: Any,
        invoke_result: InvokeResult,
        attempts: list[FinalizerAttemptWire],
        evidence: list[FinalizerOutcomeEvidenceWire],
        instance_id: str,
        git_changed_files_fn: _GitChangedFiles,
        git_head_commit_id_fn: _GitHeadCommitId,
        git_unpushed_records_fn: _GitUnpushedRecords,
    ) -> ConflictRepairResult:
        if _repo_is_settled_after_repair(
            repo,
            provider=provider,
            git_changed_files_fn=git_changed_files_fn,
            git_unpushed_records_fn=git_unpushed_records_fn,
        ):
            evidence.append(
                FinalizerOutcomeEvidenceWire(
                    kind="conflict_repair", value="resolved_without_commit"
                )
            )
            evidence.append(
                FinalizerOutcomeEvidenceWire(
                    kind="head_sha", value=git_head_commit_id_fn(repo.path)
                )
            )
            return ConflictRepairResult(
                invoke_result=invoke_result,
                resolved_without_commit=True,
            )
        try:
>           unpushed = _safe_unpushed_records(repo.path, git_unpushed_records_fn)
                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

src/sase/finalizers/commit_repair_conflict.py:352: 
_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ 
src/sase/finalizers/commit_repair_conflict.py:259: in _safe_unpushed_records
    records = git_unpushed_records_fn(repo_path)
              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ 

repo_path = '/var/tmp/sase-02a72d87/pytest-of-bryan/pytest-0/popen-gw9/test_conflict_repair_resume_wi4/repo'

    def _default_unpushed_records(repo_path: str) -> tuple[tuple[str, str, str], ...]:
        try:
            scan = scan_unpushed_commits(repo_path, fetch=True)
        except Exception:
            return ()
        if scan.remote_missing:
>           raise RemoteBaselineMissing(repo_path)
E           sase.llm_provider.commit_finalizer_remote_baseline.RemoteBaselineMissing: remote baseline missing for /var/tmp/sase-02a72d87/pytest-of-bryan/pytest-0/popen-gw9/test_conflict_repair_resume_wi4/repo

src/sase/finalizers/commit_repair_conflict.py:66: RemoteBaselineMissing

The above exception was the direct cause of the following exception:

tmp_path = PosixPath('/var/tmp/sase-02a72d87/pytest-of-bryan/pytest-0/popen-gw9/test_conflict_repair_resume_wi4')
monkeypatch = <_pytest.monkeypatch.MonkeyPatch object at 0x7f24f5611080>

    def test_conflict_repair_resume_without_marker_hands_off_new_repo(
        tmp_path: Path,
        monkeypatch: pytest.MonkeyPatch,
    ) -> None:
        repo_path = tmp_path / "repo"
        repo_path.mkdir()
        linked_path = tmp_path / "linked"
        linked_path.mkdir()
        artifacts = tmp_path / "artifacts"
        artifacts.mkdir()
        main = DirtyRepo(
            name="main", path=str(repo_path), changed_files=("src/app.py",), kind="main"
        )
        linked = DirtyRepo(
            name="sase-core",
            path=str(linked_path),
            changed_files=("src/app.py",),
            kind="sibling",
        )
        live_repos: dict[str, tuple[DirtyRepo, ...]] = {"value": (main,)}
        linked_id = repository_decision_id(linked)
        provider = MagicMock()
        provider.invoke.return_value = InvokeResult(content="resolved")
        provider.is_sync_in_progress.return_value = False
        provider.get_conflicted_files.return_value = []
        monkeypatch.setattr(
            "sase.finalizers.commit_repair.git_changed_files",
            lambda path: (
                ["src/app.py"]
                if any(item.path == path for item in live_repos["value"])
                else []
            ),
        )
        monkeypatch.setattr(
            "sase.finalizers.commit_repair.git_head_commit_id",
            lambda _path: "h" * 40,
        )
        envelope = {
            "payloads": [
                {
                    "instance_id": "commit",
                    "payload": {
                        "repositories": [
                            {
                                "repo_id": linked_id,
                                "action": "commit",
                                "message": "fix: linked after settle",
                                "bead_action": "keep",
                            }
                        ]
                    },
                }
            ]
        }
        accepted_context = FinalizerContextWire(
            schema_version=FINALIZER_WIRE_SCHEMA_VERSION,
            run_id="run-1",
            agent_id="agent-1",
            turn_nonce="nonce-1",
            plan_digest="0" * 64,
            obligations=[
                FinalizerObligationWire(
                    obligation_id=linked_id,
                    kind="repository",
                    display_name="sibling:sase-core",
                    paths=["src/app.py"],
                )
            ],
        )
        host_records = (
            HostRepositoryRecord(
                obligation_id=linked_id,
                kind="sibling",
                name="sase-core",
                path=str(linked_path),
            ),
        )
        monkeypatch.setattr(
            commit_dispatch,
            "load_accepted_commit_declaration",
            lambda _artifacts_dir: (envelope, accepted_context, host_records, ()),
        )
        stitch_names: list[str] = []
    
        def stitch_runner(
            repo_arg: DirtyRepo,
            message: str,
            _excludes: Sequence[str],
            _context_arg: FinalizerExecutionContext,
            bead_action: str | None = None,
        ) -> StitchCommandResult:
            stitch_names.append(repo_arg.name)
            if repo_arg.name == "main":
                return StitchCommandResult(returncode=EXIT_CODE_CONFLICT)
            live_repos["value"] = ()
            _append_marker(artifacts, repo_arg, sha="c" * 40, tree="d" * 40)
            assert message == "fix: linked after settle"
            assert bead_action == "keep"
            return StitchCommandResult(returncode=0, stdout="linked\n")
    
        def resume_runner(
            _repo_arg: DirtyRepo,
            _context_arg: FinalizerExecutionContext,
        ) -> StitchCommandResult:
            live_repos["value"] = (linked,)
            return StitchCommandResult(returncode=0, stdout="nothing to finish\n")
    
        def prepare_dirty_state(
            _project_dir: str, _artifacts: Path | None
        ) -> PreparedCommitDirtyState:
            repos = live_repos["value"]
            return PreparedCommitDirtyState(
                dirty_state=DirtyState(
                    project_dir=str(repo_path),
                    repos=repos,
                    details="dirty" if repos else "",
                )
            )
    
>       result = dispatch_commit_decisions(
            (main,),
            {repository_decision_id(main): {"action": "commit", "message": "feat: x"}},
            state=PreparedCommitDirtyState(
                dirty_state=DirtyState(
                    project_dir=str(repo_path), repos=(main,), details="dirty"
                )
            ),
            context=FinalizerExecutionContext(
                artifacts_dir=str(artifacts),
                plan_digest="0" * 64,
                run_id="run-1",
                agent_id="agent-1",
                turn_nonce="nonce-1",
            ),
            instance_id="commit",
            artifacts=artifacts,
            project_dir=str(repo_path),
            provider=provider,
            invoke_result=InvokeResult(content=""),
            model_tier="large",
            suppress_output=True,
            model_override=None,
            options=None,
            stitch_runner=stitch_runner,
            resume_runner=resume_runner,
            ledger=None,
            prepare_dirty_state=prepare_dirty_state,
            protected_path_resolver=lambda _artifacts, _path: (),
            unexpected_path_resolver=lambda path, _protected: (
                ["src/app.py"]
                if any(item.path == path for item in live_repos["value"])
                else []
            ),
            baseline_record_resolver=lambda _artifacts, _path: None,
        )

tests/test_commit_dispatch_conflict_repair_resume.py:267: 
_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ 
src/sase/finalizers/commit_dispatch.py:434: in dispatch_commit_decisions
    repair_result = resolve_commit_conflict(
src/sase/finalizers/commit_repair.py:113: in resolve_commit_conflict
    return _conflict_repair.resolve_commit_conflict(
src/sase/finalizers/commit_repair_conflict.py:240: in resolve_commit_conflict
    return _verify_settled_or_raise(
_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ 

repo = DirtyRepo(name='main', path='/var/tmp/sase-02a72d87/pytest-of-bryan/pytest-0/popen-gw9/test_conflict_repair_resume_wi4/repo', changed_files=('src/app.py',), kind='main')
context = FinalizerExecutionContext(artifacts_dir='/var/tmp/sase-02a72d87/pytest-of-bryan/pytest-0/popen-gw9/test_conflict_repai...}, obligations=(), attempt=None, assigned_bead_id=None, assigned_bead_primary_repo_id=None, journal=None, tracker=None)

    def _verify_settled_or_raise(
        repo: DirtyRepo,
        context: FinalizerExecutionContext,
        *,
        provider: Any,
        invoke_result: InvokeResult,
        attempts: list[FinalizerAttemptWire],
        evidence: list[FinalizerOutcomeEvidenceWire],
        instance_id: str,
        git_changed_files_fn: _GitChangedFiles,
        git_head_commit_id_fn: _GitHeadCommitId,
        git_unpushed_records_fn: _GitUnpushedRecords,
    ) -> ConflictRepairResult:
        if _repo_is_settled_after_repair(
            repo,
            provider=provider,
            git_changed_files_fn=git_changed_files_fn,
            git_unpushed_records_fn=git_unpushed_records_fn,
        ):
            evidence.append(
                FinalizerOutcomeEvidenceWire(
                    kind="conflict_repair", value="resolved_without_commit"
                )
            )
            evidence.append(
                FinalizerOutcomeEvidenceWire(
                    kind="head_sha", value=git_head_commit_id_fn(repo.path)
                )
            )
            return ConflictRepairResult(
                invoke_result=invoke_result,
                resolved_without_commit=True,
            )
        try:
            unpushed = _safe_unpushed_records(repo.path, git_unpushed_records_fn)
        except RemoteBaselineMissing as exc:
            message_text = f"remote baseline missing for managed checkout {exc.repo_path}"
>           raise BuiltinCommitFinalizerError(
                message_text,
                result=failed_result(
                    instance_id,
                    "remote_baseline_missing",
                    message_text,
                    attempts=attempts,
                    evidence=evidence,
                ),
                invoke_result=invoke_result,
            ) from exc
E           sase.finalizers.commit_types.BuiltinCommitFinalizerError: remote baseline missing for managed checkout /var/tmp/sase-02a72d87/pytest-of-bryan/pytest-0/popen-gw9/test_conflict_repair_resume_wi4/repo

src/sase/finalizers/commit_repair_conflict.py:355: BuiltinCommitFinalizerError
------------------------------ Captured log call -------------------------------
WARNING  sase.llm_provider._instruction_boundary:_instruction_boundary.py:591 instruction delivery render failed: invalid fact provider='unknown'; valid values: agy, claude, codex, fakey, grok, muse, opencode, qwen
____ test_resume_no_commit_dispatched_clean_repo_finishes_without_tracking _____
[gw9] linux -- Python 3.14.7 /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/bin/python

mock_get = <MagicMock name='get_vcs_provider' id='139795993226144'>
artifacts_dir = PosixPath('/var/tmp/sase-02a72d87/pytest-of-bryan/pytest-0/popen-gw9/test_resume_no_commit_dispatch0')
tmp_path = PosixPath('/var/tmp/sase-02a72d87/pytest-of-bryan/pytest-0/popen-gw9/test_resume_no_commit_dispatch0')

    @patch(PROVIDER_TARGET)
    def test_resume_no_commit_dispatched_clean_repo_finishes_without_tracking(
        mock_get: MagicMock, artifacts_dir: Path, tmp_path: Path
    ) -> None:
        provider = make_resume_provider(head_subject="feat: unrelated")
        mock_get.return_value = provider
    
        save_resume_checkpoint(
            cwd=str(tmp_path),
            payload={"message": "fix: original"},
            no_commit_dispatched=True,
        )
    
        with (
            patch(
                "sase.workflows.commit.workflow_resume.git_changed_files",
                return_value=[],
            ),
            patch(
                "sase.workflows.commit._workflow_tracking.write_result_marker"
            ) as mock_marker,
            patch(
                "sase.workflows.commit._workflow_tracking.append_commits_entry"
            ) as mock_append,
            patch("sase.workflows.commit.workflow.run_after_commit_hook") as mock_after,
        ):
>           assert CommitWorkflow.resume() == RunResult.OK
E           assert <RunResult.FAILED: 1> == <RunResult.OK: 0>
E            +  where <RunResult.FAILED: 1> = resume()
E            +    where resume = CommitWorkflow.resume
E            +  and   <RunResult.OK: 0> = RunResult.OK

tests/test_commit_workflow_resume.py:127: AssertionError
----------------------------- Captured stdout call -----------------------------
❌ Cannot resume commit: no remote baseline for 
/var/tmp/sase-02a72d87/pytest-of-bryan/pytest-0/popen-gw9/test_resume_no_commit_
dispatch0
___ test_resume_legacy_subject_mismatch_clean_repo_finishes_without_tracking ___
[gw9] linux -- Python 3.14.7 /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/bin/python

mock_get = <MagicMock name='get_vcs_provider' id='139795974574432'>
artifacts_dir = PosixPath('/var/tmp/sase-02a72d87/pytest-of-bryan/pytest-0/popen-gw9/test_resume_legacy_subject_mis0')
tmp_path = PosixPath('/var/tmp/sase-02a72d87/pytest-of-bryan/pytest-0/popen-gw9/test_resume_legacy_subject_mis0')

    @patch(PROVIDER_TARGET)
    def test_resume_legacy_subject_mismatch_clean_repo_finishes_without_tracking(
        mock_get: MagicMock, artifacts_dir: Path, tmp_path: Path
    ) -> None:
        provider = make_resume_provider(head_subject="feat: already upstream")
        mock_get.return_value = provider
    
        save_resume_checkpoint(
            cwd=str(tmp_path),
            payload={"message": "fix: original"},
        )
    
        with (
            patch(
                "sase.workflows.commit.workflow_resume.git_changed_files",
                return_value=[],
            ),
            patch(
                "sase.workflows.commit._workflow_tracking.write_result_marker"
            ) as mock_marker,
        ):
>           assert CommitWorkflow.resume() == RunResult.OK
E           assert <RunResult.FAILED: 1> == <RunResult.OK: 0>
E            +  where <RunResult.FAILED: 1> = resume()
E            +    where resume = CommitWorkflow.resume
E            +  and   <RunResult.OK: 0> = RunResult.OK

tests/test_commit_workflow_resume.py:157: AssertionError
----------------------------- Captured stdout call -----------------------------
❌ Cannot resume commit: no remote baseline for 
/var/tmp/sase-02a72d87/pytest-of-bryan/pytest-0/popen-gw9/test_resume_legacy_sub
ject_mis0
___ test_resume_no_commit_dispatched_dirty_repo_fails_and_deletes_checkpoint ___
[gw9] linux -- Python 3.14.7 /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/bin/python

mock_get = <MagicMock name='get_vcs_provider' id='139795993226816'>
artifacts_dir = PosixPath('/var/tmp/sase-02a72d87/pytest-of-bryan/pytest-0/popen-gw9/test_resume_no_commit_dispatch1')
tmp_path = PosixPath('/var/tmp/sase-02a72d87/pytest-of-bryan/pytest-0/popen-gw9/test_resume_no_commit_dispatch1')
capsys = <_pytest.capture.CaptureFixture object at 0x7f24f2f804d0>

    @patch(PROVIDER_TARGET)
    def test_resume_no_commit_dispatched_dirty_repo_fails_and_deletes_checkpoint(
        mock_get: MagicMock,
        artifacts_dir: Path,
        tmp_path: Path,
        capsys: pytest.CaptureFixture[str],
    ) -> None:
        provider = make_resume_provider(head_subject="feat: unrelated")
        mock_get.return_value = provider
    
        save_resume_checkpoint(
            cwd=str(tmp_path),
            payload={"message": "fix: original"},
            no_commit_dispatched=True,
        )
    
        with patch(
            "sase.workflows.commit.workflow_resume.git_changed_files",
            return_value=["src/app.py"],
        ):
            assert CommitWorkflow.resume() == RunResult.FAILED
    
        provider.finalize_commit.assert_not_called()
>       assert "Re-run `sase stitch create` from scratch" in capsys.readouterr().out
E       AssertionError: assert 'Re-run `sase stitch create` from scratch' in '❌ Cannot resume commit: no remote baseline for \n/var/tmp/sase-02a72d87/pytest-of-bryan/pytest-0/popen-gw9/test_resume_no_commit_\ndispatch1\n'
E        +  where '❌ Cannot resume commit: no remote baseline for \n/var/tmp/sase-02a72d87/pytest-of-bryan/pytest-0/popen-gw9/test_resume_no_commit_\ndispatch1\n' = CaptureResult(out='❌ Cannot resume commit: no remote baseline for \n/var/tmp/sase-02a72d87/pytest-of-bryan/pytest-0/popen-gw9/test_resume_no_commit_\ndispatch1\n', err='').out
E        +    where CaptureResult(out='❌ Cannot resume commit: no remote baseline for \n/var/tmp/sase-02a72d87/pytest-of-bryan/pytest-0/popen-gw9/test_resume_no_commit_\ndispatch1\n', err='') = readouterr()
E        +      where readouterr = <_pytest.capture.CaptureFixture object at 0x7f24f2f804d0>.readouterr

tests/test_commit_workflow_resume.py:187: AssertionError
=============================== warnings summary ===============================
.venv/lib/python3.14/site-packages/_pytest/config/__init__.py:852: 14 warnings
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.14/site-packages/_pytest/config/__init__.py:852: PytestAssertRewriteWarning: Module already imported so cannot be rewritten; tests.ace.tui.command_line._completion_sources_shared
    self.import_plugin(import_spec)

.venv/lib/python3.14/site-packages/_pytest/config/__init__.py:852: 14 warnings
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.14/site-packages/_pytest/config/__init__.py:852: PytestAssertRewriteWarning: Module already imported so cannot be rewritten; tests.ace.tui._bench_tui_jk_helpers
    self.import_plugin(import_spec)

.venv/lib/python3.14/site-packages/_pytest/config/__init__.py:852: 14 warnings
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.14/site-packages/_pytest/config/__init__.py:852: PytestAssertRewriteWarning: Module already imported so cannot be rewritten; tests.monitor._no_new_receipt
    self.import_plugin(import_spec)

.venv/lib/python3.14/site-packages/_pytest/config/__init__.py:852: 14 warnings
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.14/site-packages/_pytest/config/__init__.py:852: PytestAssertRewriteWarning: Module already imported so cannot be rewritten; tests._axe_lumberjack_fixtures
    self.import_plugin(import_spec)

tests/ace/tui/test_agent_archive_controller_lookup.py::test_lookup_miss_clears_pending_and_publishes_missing
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/src/sase/ace/tui/util/pump_tasks.py:88: RuntimeWarning: coroutine '_run_archive_request' was never awaited
    registry = set()
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/ace/tui/test_agent_archive_controller_prewarm.py::test_prewarm_waits_for_idle_ui
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.14/site-packages/pluggy/_manager.py:516: RuntimeWarning: coroutine '_run_archive_request' was never awaited
    plugins_to_remove = {plug for plug in remove_plugins if hasattr(plug, name)}
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_macro_processor_workflow_execute.py::test_execute_workflow_flatten_preserves_caller_named_args
tests/test_macro_processor_workflow_execute.py::test_execute_workflow_flatten_explicit_named_args_override_caller
tests/test_macro_processor_workflow_execute.py::test_execute_workflow_flatten_preserves_wrapper_model_override
tests/test_macro_processor_workflow_execute.py::test_execute_workflow_passes_inherited_vcs_tag_without_context_leak
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/src/sase/macro/workflow_runner_execute.py:254: UserWarning: Standalone workflow '#split' is deprecated; use '#!split' instead.
    flattened = flatten_anonymous_workflow(workflow, project=project)

tests/test_macro_processor_workflow_flatten.py::test_flatten_anonymous_workflow_returns_workflow_for_pure_multistep
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/tests/test_macro_processor_workflow_flatten.py:114: UserWarning: Standalone workflow '#split' is deprecated; use '#!split' instead.
    result = flatten_anonymous_workflow(workflow)

tests/test_macro_processor_workflow_flatten.py::test_flatten_anonymous_workflow_slow_path_with_macro_and_workflow
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/src/sase/macro/workflow_runner_flatten.py:297: UserWarning: Standalone workflow '#batch_split' is deprecated; use '#!batch_split' instead.
    standalone = _find_standalone_workflow_ref(prompt_text, prompts)

tests/test_macro_processor_workflow_flatten.py::test_flatten_anonymous_workflow_slow_path_with_args
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/src/sase/macro/workflow_runner_flatten.py:297: UserWarning: Standalone workflow '#deploy' is deprecated; use '#!deploy' instead.
    standalone = _find_standalone_workflow_ref(prompt_text, prompts)

tests/test_macro_processor_workflow_flatten.py::test_flatten_anonymous_workflow_preserves_wrapper_model_directive
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/tests/test_macro_processor_workflow_flatten.py:421: UserWarning: Standalone workflow '#split' is deprecated; use '#!split' instead.
    result = flatten_anonymous_workflow(workflow)

tests/ace/tui/test_launchable_mru.py::test_launch_marks_pending_synchronously
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/src/sase/ace/tui/actions/agent_workflow/_launch_submit_helpers.py:132: RuntimeWarning: coroutine 'schedule_submit_time_vcs_replay.<locals>.record_off_thread' was never awaited
    task = spawn_pump_free_task(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/sdd/test_artifact_link_event_acceptance_process_death.py::test_real_killed_publisher_process_leaves_no_corrupt_object_and_recovers
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/tests/sdd/test_artifact_link_event_acceptance_process_death.py:57: DeprecationWarning: This process (pid=1367871) is multi-threaded, use of fork() may lead to deadlocks in the child.
    child = os.fork()

tests/test_procs_supervisor.py::test_starter_exit_does_not_kill_a_released_proc
  <frozen os>:898: DeprecationWarning: This process (pid=1367908) is multi-threaded, use of fork() may lead to deadlocks in the child.

tests/ace/tui/command_line/test_completion_fixes.py::test_cursor_move_during_a_fetch_drops_the_result
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/src/sase/config/loading.py:92: RuntimeWarning: coroutine '_record_history_async.<locals>._record' was never awaited
    payload = binding(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_notification_modal_tab_order.py::test_on_mount_highlights_first_visible_row_when_initial_is_hidden
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/src/sase/ace/tui/modals/notification_modal_snooze_status.py:136: RuntimeWarning: coroutine 'Timer._run_timer' was never awaited
    self._snooze_status_timer = None
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_axe_run_agent_exec_retry.py::TestHandleWorkflowErrorContinuation::test_prepends_nudge_on_retry
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:924: RuntimeWarning: tests/test_axe_run_agent_exec_retry.py::TestHandleWorkflowErrorContinuation::test_prepends_nudge_on_retry changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_exec_retry.py::TestHandleWorkflowErrorContinuation::test_does_not_double_prepend_on_repeated_retries
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:924: RuntimeWarning: tests/test_axe_run_agent_exec_retry.py::TestHandleWorkflowErrorContinuation::test_does_not_double_prepend_on_repeated_retries changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_exec_retry.py::TestHandleWorkflowErrorContinuation::test_prepends_nudge_on_zero_wait_retry
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:924: RuntimeWarning: tests/test_axe_run_agent_exec_retry.py::TestHandleWorkflowErrorContinuation::test_prepends_nudge_on_zero_wait_retry changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_exec_retry.py::TestHandleWorkflowErrorNoNudge::test_no_nudge_leaves_prompt_untouched
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:924: RuntimeWarning: tests/test_axe_run_agent_exec_retry.py::TestHandleWorkflowErrorNoNudge::test_no_nudge_leaves_prompt_untouched changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_exec_retry.py::TestHandleWorkflowErrorCodexDefaults::test_codex_transient_default_retries_with_preserved_workspace
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:924: RuntimeWarning: tests/test_axe_run_agent_exec_retry.py::TestHandleWorkflowErrorCodexDefaults::test_codex_transient_default_retries_with_preserved_workspace changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_exec_retry.py::TestHandleWorkflowErrorHostFinalizer::test_genuine_provider_500_still_retries
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:924: RuntimeWarning: tests/test_axe_run_agent_exec_retry.py::TestHandleWorkflowErrorHostFinalizer::test_genuine_provider_500_still_retries changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_exec_retry.py::TestHandleWorkflowErrorPostPhaseTransition::test_retry_fires_for_coder_after_plan_approval
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:924: RuntimeWarning: tests/test_axe_run_agent_exec_retry.py::TestHandleWorkflowErrorPostPhaseTransition::test_retry_fires_for_coder_after_plan_approval changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_exec_retry_usage_limits.py::TestHandleWorkflowErrorUsageLimitPrecedence::test_transient_429_not_a_usage_limit_match_still_retries
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:924: RuntimeWarning: tests/test_axe_run_agent_exec_retry_usage_limits.py::TestHandleWorkflowErrorUsageLimitPrecedence::test_transient_429_not_a_usage_limit_match_still_retries changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_exec_retry_usage_limits.py::TestHandleWorkflowErrorUsageLimitPrecedence::test_fallback_allowed_to_different_non_disabled_provider
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:924: RuntimeWarning: tests/test_axe_run_agent_exec_retry_usage_limits.py::TestHandleWorkflowErrorUsageLimitPrecedence::test_fallback_allowed_to_different_non_disabled_provider changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_exec_retry_usage_limits.py::TestHandleWorkflowErrorUsageLimitPrecedence::test_fallback_allowed_when_fallback_provider_carries_soft_disable
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:924: RuntimeWarning: tests/test_axe_run_agent_exec_retry_usage_limits.py::TestHandleWorkflowErrorUsageLimitPrecedence::test_fallback_allowed_when_fallback_provider_carries_soft_disable changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_exec_retry_usage_limits.py::TestHandleWorkflowErrorUsageLimitPrecedence::test_known_codex_attempt_does_not_scan_quoted_claude_limit_prose
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:924: RuntimeWarning: tests/test_axe_run_agent_exec_retry_usage_limits.py::TestHandleWorkflowErrorUsageLimitPrecedence::test_known_codex_attempt_does_not_scan_quoted_claude_limit_prose changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_exec_retry_workspace.py::TestHandleWorkflowErrorPreserveWorkspace::test_preserve_workspace_skips_prepare_on_retry
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:924: RuntimeWarning: tests/test_axe_run_agent_exec_retry_workspace.py::TestHandleWorkflowErrorPreserveWorkspace::test_preserve_workspace_skips_prepare_on_retry changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_exec_retry_workspace.py::TestHandleWorkflowErrorPreserveWorkspace::test_preserve_workspace_skips_prepare_on_fallback
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:924: RuntimeWarning: tests/test_axe_run_agent_exec_retry_workspace.py::TestHandleWorkflowErrorPreserveWorkspace::test_preserve_workspace_skips_prepare_on_fallback changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/ace/tui/command_line/test_panel_shell_pilot.py::test_grammar_ready_refreshes_open_empty_panel_without_a_keystroke
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.14/site-packages/_pytest/unraisableexception.py:67: PytestUnraisableExceptionWarning: Exception ignored while finalizing coroutine <coroutine object _recheck_grammar_key at 0x7fb586d008c0>: None
  
  Traceback (most recent call last):
    File "<string>", line 1, in <lambda>
  KeyError: '__import__'
  
  
    warnings.warn(pytest.PytestUnraisableExceptionWarning(msg))

tests/test_axe_run_agent_exec_retry_workspace.py::TestHandleWorkflowErrorPreserveWorkspace::test_default_preserve_workspace_false_still_calls_prepare
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:924: RuntimeWarning: tests/test_axe_run_agent_exec_retry_workspace.py::TestHandleWorkflowErrorPreserveWorkspace::test_default_preserve_workspace_false_still_calls_prepare changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_failed_fork_admission.py::TestFailedForkParentAdmission::test_runner_admits_and_claims_real_workspace_for_failed_fork_parent
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:924: RuntimeWarning: tests/test_axe_run_agent_failed_fork_admission.py::TestFailedForkParentAdmission::test_runner_admits_and_claims_real_workspace_for_failed_fork_parent changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_deferred_workspace_flow.py::TestDeferredWorkspaceFlow::test_runner_slot_only_deferred_wait_gates_then_claims_workspace[wait_info0-0-None]
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:924: RuntimeWarning: tests/test_axe_run_agent_runner_deferred_workspace_flow.py::TestDeferredWorkspaceFlow::test_runner_slot_only_deferred_wait_gates_then_claims_workspace[wait_info0-0-None] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_deferred_workspace_flow.py::TestDeferredWorkspaceFlow::test_runner_slot_only_deferred_wait_gates_then_claims_workspace[wait_info1-None-20]
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:924: RuntimeWarning: tests/test_axe_run_agent_runner_deferred_workspace_flow.py::TestDeferredWorkspaceFlow::test_runner_slot_only_deferred_wait_gates_then_claims_workspace[wait_info1-None-20] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_deferred_workspace_flow.py::TestDeferredWorkspaceFlow::test_deferred_wait_gates_before_claim_and_prepares_claimed_workspace[None]
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:924: RuntimeWarning: tests/test_axe_run_agent_runner_deferred_workspace_flow.py::TestDeferredWorkspaceFlow::test_deferred_wait_gates_before_claim_and_prepares_claimed_workspace[None] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_deferred_workspace_flow.py::TestDeferredWorkspaceFlow::test_deferred_wait_gates_before_claim_and_prepares_claimed_workspace[hostile ambient value]
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:924: RuntimeWarning: tests/test_axe_run_agent_runner_deferred_workspace_flow.py::TestDeferredWorkspaceFlow::test_deferred_wait_gates_before_claim_and_prepares_claimed_workspace[hostile ambient value] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_deferred_workspace_flow.py::TestDeferredWorkspaceFlow::test_incomplete_clan_fork_expands_after_wait_before_slot_and_claim
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:924: RuntimeWarning: tests/test_axe_run_agent_runner_deferred_workspace_flow.py::TestDeferredWorkspaceFlow::test_incomplete_clan_fork_expands_after_wait_before_slot_and_claim changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/ace/tui/command_line/test_panel_shell_pilot.py::test_real_input_history_filters_prefix_and_resets_new_walk
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.14/site-packages/_pytest/unraisableexception.py:67: PytestUnraisableExceptionWarning: Exception ignored while finalizing coroutine <coroutine object _record_history_async.<locals>._record at 0x7fb584627810>: None
  
  Traceback (most recent call last):
    File "<string>", line 1, in <lambda>
  KeyError: '__import__'
  
  
    warnings.warn(pytest.PytestUnraisableExceptionWarning(msg))

tests/test_axe_run_agent_runner_deferred_workspace_flow.py::TestDeferredWorkspaceFlow::test_combined_wait_runs_dependencies_then_gate_then_claim
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:924: RuntimeWarning: tests/test_axe_run_agent_runner_deferred_workspace_flow.py::TestDeferredWorkspaceFlow::test_combined_wait_runs_dependencies_then_gate_then_claim changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_deferred_workspace_flow.py::TestDeferredWorkspaceFlow::test_home_mode_deferred_wait_keeps_directory_workspace
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:924: RuntimeWarning: tests/test_axe_run_agent_runner_deferred_workspace_flow.py::TestDeferredWorkspaceFlow::test_home_mode_deferred_wait_keeps_directory_workspace changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_deferred_workspace_outcomes.py::TestDeferredWorkspaceOutcomes::test_repeat_stop_exits_before_workspace_claim_and_run_loop
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:924: RuntimeWarning: tests/test_axe_run_agent_runner_deferred_workspace_outcomes.py::TestDeferredWorkspaceOutcomes::test_repeat_stop_exits_before_workspace_claim_and_run_loop changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_deferred_workspace_outcomes.py::TestDeferredWorkspaceOutcomes::test_deferred_workspace_without_extracted_wait_still_claims_real_workspace
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:924: RuntimeWarning: tests/test_axe_run_agent_runner_deferred_workspace_outcomes.py::TestDeferredWorkspaceOutcomes::test_deferred_workspace_without_extracted_wait_still_claims_real_workspace changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_deferred_workspace_outcomes.py::TestDeferredWorkspaceOutcomes::test_bead_claim_failure_writes_error_and_skips_model_execution
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:924: RuntimeWarning: tests/test_axe_run_agent_runner_deferred_workspace_outcomes.py::TestDeferredWorkspaceOutcomes::test_bead_claim_failure_writes_error_and_skips_model_execution changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_deferred_workspace_outcomes.py::TestDeferredWorkspaceOutcomes::test_bead_environment_mismatch_writes_error_and_skips_model_execution
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:924: RuntimeWarning: tests/test_axe_run_agent_runner_deferred_workspace_outcomes.py::TestDeferredWorkspaceOutcomes::test_bead_environment_mismatch_writes_error_and_skips_model_execution changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_deferred_workspace_outcomes.py::TestDeferredWorkspaceOutcomes::test_launch_without_bead_never_invokes_claim_helper
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:924: RuntimeWarning: tests/test_axe_run_agent_runner_deferred_workspace_outcomes.py::TestDeferredWorkspaceOutcomes::test_launch_without_bead_never_invokes_claim_helper changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_retry_loop.py::TestRetryLoop::test_no_retry_when_config_is_none
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:924: RuntimeWarning: tests/test_axe_run_agent_runner_retry_loop.py::TestRetryLoop::test_no_retry_when_config_is_none changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_retry_loop.py::TestRetryLoop::test_non_retryable_error_raises_immediately
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:924: RuntimeWarning: tests/test_axe_run_agent_runner_retry_loop.py::TestRetryLoop::test_non_retryable_error_raises_immediately changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_retry_loop.py::TestRetryLoop::test_retry_on_retryable_error
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:924: RuntimeWarning: tests/test_axe_run_agent_runner_retry_loop.py::TestRetryLoop::test_retry_on_retryable_error changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_retry_loop.py::TestRetryLoop::test_retry_state_written_during_wait
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:924: RuntimeWarning: tests/test_axe_run_agent_runner_retry_loop.py::TestRetryLoop::test_retry_state_written_during_wait changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/ace/tui/command_line/test_panel_shell_submit.py::test_tail_polling_never_touches_message_pump
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/tests/ace/tui/command_line/test_panel_shell_submit.py:175: DeprecationWarning: 'asyncio.iscoroutinefunction' is deprecated and slated for removal in Python 3.16; use inspect.iscoroutinefunction() instead
    assert asyncio.iscoroutinefunction(CommandLineTranscript._tail_loop)

tests/test_axe_run_agent_runner_retry_loop.py::TestRetryLoop::test_retry_state_deleted_on_completion
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:924: RuntimeWarning: tests/test_axe_run_agent_runner_retry_loop.py::TestRetryLoop::test_retry_state_deleted_on_completion changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_retry_loop.py::TestRetryLoop::test_fallback_model_tried_after_max_retries
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:924: RuntimeWarning: tests/test_axe_run_agent_runner_retry_loop.py::TestRetryLoop::test_fallback_model_tried_after_max_retries changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_retry_loop.py::TestRetryLoop::test_was_killed_during_wait_aborts_retry
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:924: RuntimeWarning: tests/test_axe_run_agent_runner_retry_loop.py::TestRetryLoop::test_was_killed_during_wait_aborts_retry changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_retry_loop.py::TestRetryLoop::test_done_json_includes_retry_metadata
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:924: RuntimeWarning: tests/test_axe_run_agent_runner_retry_loop.py::TestRetryLoop::test_done_json_includes_retry_metadata changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_retry_loop.py::TestRetryLoop::test_no_retry_metadata_when_no_retries
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:924: RuntimeWarning: tests/test_axe_run_agent_runner_retry_loop.py::TestRetryLoop::test_no_retry_metadata_when_no_retries changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_retry_loop.py::TestRetryLoop::test_cross_provider_retry_uses_fallback_config
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:924: RuntimeWarning: tests/test_axe_run_agent_runner_retry_loop.py::TestRetryLoop::test_cross_provider_retry_uses_fallback_config changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_agent_is_admitted_before_workspace_preparation
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:924: RuntimeWarning: tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_agent_is_admitted_before_workspace_preparation changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_admitted_root_is_counted_when_workspace_preparation_fails
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:924: RuntimeWarning: tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_admitted_root_is_counted_when_workspace_preparation_fails changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_no_wait_runner_records_run_started_at_before_execution
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:924: RuntimeWarning: tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_no_wait_runner_records_run_started_at_before_execution changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_runner_persists_sdd_base_sha_before_execution
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:924: RuntimeWarning: tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_runner_persists_sdd_base_sha_before_execution changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_runner_populates_multi_agent_prompt_file_from_env
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:924: RuntimeWarning: tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_runner_populates_multi_agent_prompt_file_from_env changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_error_after_slot_admission_records_run_started_at
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:924: RuntimeWarning: tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_error_after_slot_admission_records_run_started_at changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_linked_repo_prep_failure_stops_before_execution
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:924: RuntimeWarning: tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_linked_repo_prep_failure_stops_before_execution changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_killed_while_waiting_does_not_record_run_started_at
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:924: RuntimeWarning: tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_killed_while_waiting_does_not_record_run_started_at changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_runner_passes_recorded_run_started_at_to_runtime_formatter
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:924: RuntimeWarning: tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_runner_passes_recorded_run_started_at_to_runtime_formatter changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_system_exit_from_execution_writes_failure_marker_and_notifies
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:924: RuntimeWarning: tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_system_exit_from_execution_writes_failure_marker_and_notifies changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_home_mode_running_marker_cleanup_updates_artifact_index
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:924: RuntimeWarning: tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_home_mode_running_marker_cleanup_updates_artifact_index changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_axe_runner_workspace_reclone.py::TestRecreateEndToEnd::test_forced_verify_failure_recreates_then_launch_prep_succeeds
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:924: RuntimeWarning: tests/test_axe_runner_workspace_reclone.py::TestRecreateEndToEnd::test_forced_verify_failure_recreates_then_launch_prep_succeeds changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/ace/tui/command_line/test_run_policies.py::test_foreground_submit_runs_in_terminal_and_records
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/json/decoder.py:361: RuntimeWarning: coroutine 'CommandLineScreenSubmissionMixin._record_local_history.<locals>._record' was never awaited
    obj, end = self.scan_once(s, idx)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/footprint/test_tui.py::test_bump_resets_cached_state_after_fork
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/tests/footprint/test_tui.py:110: DeprecationWarning: This process (pid=1367866) is multi-threaded, use of fork() may lead to deadlocks in the child.
    child = os.fork()

tests/ace/tui/command_line/test_transcript_blocks_actions.py::test_v_opens_pager_for_selected_block
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.14/site-packages/_pytest/unraisableexception.py:67: PytestUnraisableExceptionWarning: Exception ignored while finalizing coroutine <coroutine object CommandLineScreenSubmissionMixin._submit_worker at 0x7fb57499fa10>: None
  
  Traceback (most recent call last):
    File "<string>", line 1, in <lambda>
  KeyError: '__import__'
  
  
    warnings.warn(pytest.PytestUnraisableExceptionWarning(msg))

tests/ace/tui/command_line/test_transcript_blocks_actions.py::test_p_opens_procs_with_focus_target
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/json/decoder.py:361: RuntimeWarning: coroutine 'CommandLineScreen._load_tail_worker' was never awaited
    obj, end = self.scan_once(s, idx)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/ace/tui/command_line/test_transcript_scroll.py::test_scroll_noop_without_overflow_still_follows_later
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.14/site-packages/textual/cache.py:226: RuntimeWarning: coroutine 'CommandLineScreenSubmissionMixin._submit_worker' was never awaited
    def __init__(self, maxsize: int) -> None:
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_run_agent_runner_bootstrap_errors.py::test_preprocessing_failure_records_failed_done_and_finalizes
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:924: RuntimeWarning: tests/test_run_agent_runner_bootstrap_errors.py::test_preprocessing_failure_records_failed_done_and_finalizes changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_run_agent_runner_bootstrap_errors.py::test_refreshed_bootstrap_preserves_phase_launch_metadata
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:924: RuntimeWarning: tests/test_run_agent_runner_bootstrap_errors.py::test_refreshed_bootstrap_preserves_phase_launch_metadata changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_run_agent_runner_bootstrap_errors.py::test_user_kill_during_bootstrap_preserves_exit_and_skips_error_recording
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:924: RuntimeWarning: tests/test_run_agent_runner_bootstrap_errors.py::test_user_kill_during_bootstrap_preserves_exit_and_skips_error_recording changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_run_agent_runner_clan_summary_refresh.py::test_successful_post_preparation_summary_survives_later_metadata_write
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:924: RuntimeWarning: tests/test_run_agent_runner_clan_summary_refresh.py::test_successful_post_preparation_summary_survives_later_metadata_write changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_run_agent_runner_clan_summary_refresh.py::test_unsuccessful_post_preparation_summary_keeps_earlier_success
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:924: RuntimeWarning: tests/test_run_agent_runner_clan_summary_refresh.py::test_unsuccessful_post_preparation_summary_keeps_earlier_success changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/agents_sync/test_publication_job.py::test_sigkilled_publisher_leaves_request_active_and_releases_locks
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/multiprocessing/popen_fork.py:76: DeprecationWarning: This process (pid=1367860) is multi-threaded, use of fork() may lead to deadlocks in the child.
    self.pid = os.fork()

tests/history/test_continuation_replay_hydration_retry.py::test_retry_then_fork_replay_end_to_end
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:924: RuntimeWarning: tests/history/test_continuation_replay_hydration_retry.py::test_retry_then_fork_replay_end_to_end changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/ace/tui/test_agent_archive_column_actions_interaction.py::test_J_and_K_switch_pulse_and_list_focus_without_moving_the_inbox
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/src/sase/ace/tui/actions/agents/_archive_controller_build_query.py:84: RuntimeWarning: coroutine 'AgentMetadataPagerMixin._open_agent_metadata_pager' was never awaited
    dict(row) for row in payload.get("rows", ()) if isinstance(row, Mapping)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/ace/tui/test_agent_archive_column_actions_interaction.py::test_cursor_survives_a_rebuild_and_falls_to_a_neighbor_when_row_vanishes
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/tests/ace/tui/_agent_archive_column_helpers.py:55: RuntimeWarning: coroutine 'open_archive_chooser.<locals>._hydrate_and_present' was never awaited
    row.update(extra)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_staged_reconcile_crashes.py::test_gate_publication_survives_process_death_before_outer_receipt
tests/test_staged_reconcile_crashes.py::test_monitor_submit_survives_process_death_and_scheduler_reuses_proc
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/multiprocessing/popen_fork.py:76: DeprecationWarning: This process (pid=1367908) is multi-threaded, use of fork() may lead to deadlocks in the child.
    self.pid = os.fork()

tests/completion/test_zsh_smoke.py: 19 warnings
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/pty.py:66: DeprecationWarning: This process (pid=1367897) is multi-threaded, use of forkpty() may lead to deadlocks in the child.
    pid, fd = os.forkpty()

tests/ace/tui/test_dismissed_index_startup_sync.py::test_start_post_mount_background_loads_schedules_dismissed_sync_once
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/src/sase/ace/tui/actions/_launchable_mru.py:308: RuntimeWarning: coroutine 'Timer._run_timer' was never awaited
    log.debug("Launchable MRU tick not armed", exc_info=True)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/axe/test_axe_chop_batch_store.py::test_stale_and_live_ownership
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/tests/axe/test_axe_chop_batch_store.py:220: DeprecationWarning: This process (pid=1367860) is multi-threaded, use of fork() may lead to deadlocks in the child.
    pid = os.fork()

tests/axe/test_run_agent_exec_attempts_integration.py::test_retry_branch_snapshots_failed_attempt
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:924: RuntimeWarning: tests/axe/test_run_agent_exec_attempts_integration.py::test_retry_branch_snapshots_failed_attempt changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/axe/test_run_agent_exec_attempts_integration.py::test_retry_branch_releases_attempt_continuation_pointers
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:924: RuntimeWarning: tests/axe/test_run_agent_exec_attempts_integration.py::test_retry_branch_releases_attempt_continuation_pointers changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/axe/test_run_agent_exec_attempts_integration.py::test_fallback_branch_releases_attempt_continuation_pointers
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:924: RuntimeWarning: tests/axe/test_run_agent_exec_attempts_integration.py::test_fallback_branch_releases_attempt_continuation_pointers changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/axe/test_run_agent_exec_attempts_integration.py::test_fallback_branch_snapshots_with_primary_model_marker
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:924: RuntimeWarning: tests/axe/test_run_agent_exec_attempts_integration.py::test_fallback_branch_snapshots_with_primary_model_marker changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
============================= slowest 20 durations =============================
62.98s call     tests/test_launch_request_staging.py::test_typed_plan_and_continuation_survive_adoption
59.36s call     tests/test_contract_manifest.py::test_contract_manifest_matches_marker_selection
51.10s call     tests/history/test_continuation_replay_hydration_basic.py::test_hundred_handoff_from_final_monitor_result_grows_linearly
41.90s call     tests/continuation/test_launch_local_capture_chain.py::test_twenty_launch_agent_monitor_cycles_keep_only_local_authored_text
34.14s call     tests/ace/tui/test_refresh_warmup_gc.py::test_auto_refresh_merge_live_hints_and_warmup_release_obsolete_payloads
33.84s call     tests/monitor/test_monitor_start_ack.py::test_startup_sigterm_settles_stopped_without_running_command
32.48s call     tests/monitor/test_monitor_start_stage_adopt.py::test_session_member_staged_join_reserves_env_starter_identity
29.57s call     tests/test_agent_artifact_directory_operation_audit.py::test_artifact_directory_operation_sites_are_reviewed
28.27s call     tests/test_project_display_presentation_audit.py::test_display_fallback_exemptions_name_existing_sites_and_rationales
27.08s call     tests/pager/test_rendered_link_contract.py::test_kitchen_follow_copy_edit_and_media_for_each_supported_action
23.25s call     tests/test_ace_testing.py::test_ace_page_real_startup_update_status_is_hermetic
22.29s call     tests/ace/tui/modals/test_deck_picker_modal.py::test_deck_picker_lowercase_picks_this_panel_capital_picks_other
21.17s call     tests/test_ace_testing.py::test_ace_page_real_startup_preserves_caller_update_status_fake
21.12s call     tests/test_check_feature_flags_tool_run.py::test_main_static_on_repo_exits_zero
20.14s call     tests/test_check_feature_flags_tool_run.py::test_static_main_ignores_exploding_bd_command
20.02s call     tests/fakey/test_agent_hijack_canary.py::test_monitor_hijack_continue_same_workspace
19.70s call     tests/test_markdown_print_width.py::test_source_modules_preserve_markdown_width_policy
19.64s call     tests/test_project_display_presentation_audit.py::test_project_display_name_fallback_lives_only_in_chokepoint
19.59s call     tests/test_proc_submission_static_invariants.py::test_production_proc_writers_do_not_emit_legacy_kinds
19.59s call     tests/test_axe_error_groups.py::test_loud_signature_cannot_evict_rare_ones
=========================== short test summary info ============================
FAILED tests/test_finalizers_protocol_harness_controller.py::test_resumed_sidecar_row_is_matched_by_exact_cwd[False]
FAILED tests/test_commit_dispatch_conflict_repair_resume.py::test_conflict_repair_resume_without_marker_succeeds_when_repo_settled
FAILED tests/test_commit_dispatch_conflict_repair_resume.py::test_conflict_repair_resume_without_marker_fails_when_repo_unsettled[True-conflicted_files0-changed_files0]
FAILED tests/test_commit_dispatch_conflict_repair_resume.py::test_conflict_repair_resume_without_marker_fails_when_repo_unsettled[False-conflicted_files1-changed_files1]
FAILED tests/test_commit_dispatch_conflict_repair_resume.py::test_conflict_repair_resume_without_marker_fails_when_repo_unsettled[False-conflicted_files2-changed_files2]
FAILED tests/test_commit_dispatch_conflict_repair_resume.py::test_conflict_repair_resume_without_marker_hands_off_new_repo
FAILED tests/test_commit_workflow_resume.py::test_resume_no_commit_dispatched_clean_repo_finishes_without_tracking
FAILED tests/test_commit_workflow_resume.py::test_resume_legacy_subject_mismatch_clean_repo_finishes_without_tracking
FAILED tests/test_commit_workflow_resume.py::test_resume_no_commit_dispatched_dirty_repo_fails_and_deletes_checkpoint
==== 9 failed, 64412 passed, 17 skipped, 164 warnings in 831.79s (0:13:51) =====
error: recipe `test-scoped` failed on line 732 with exit code 1
error: recipe `check` failed on line 1013 with exit code 1
failed  exit=1  duration=1141863ms
unattrib  35.8s
triage test (scoped): 7 NEW stopped
NEW test (scoped): FAILED tests/test_commit_dispatch_conflict_repair_resume.py::test_conflict_repair_resume_without_marker_succeeds_when_repo_settled — recorded evidence; no owner
NEW test (scoped): FAILED tests/test_commit_workflow_resume.py::test_resume_no_commit_dispatched_dirty_repo_fails_and_deletes_checkpoint — recorded evidence; no owner
NEW test (scoped): FAILED tests/test_commit_workflow_resume.py::test_resume_no_commit_dispatched_clean_repo_finishes_without_tracking — recorded evidence; no owner
NEW test (scoped): FAILED tests/test_commit_workflow_resume.py::test_resume_legacy_subject_mismatch_clean_repo_finishes_without_tracking — recorded evidence; no owner
NEW test (scoped): FAILED tests/test_finalizers_protocol_harness_controller.py::test_resumed_sidecar_row_is_matched_by_exact_cwd[False] — recorded evidence; no owner
NEW test (scoped): FAILED tests/test_commit_dispatch_conflict_repair_resume.py::test_conflict_repair_resume_without_marker_hands_off_new_repo — recorded evidence; no owner
NEW test (scoped): FAILED tests/test_commit_dispatch_conflict_repair_resume.py::test_conflict_repair_resume_without_marker_fails_when_repo_unsettled[True-conflicted_files0-changed_files0] — recorded evidence; no owner
verdict: new_failures — 7 NEW; exit 1

