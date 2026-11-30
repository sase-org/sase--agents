# Chat History - ace-run (sase-1w1.6.1.3--mon-1)

- **TIMESTAMP:** 2026-11-29 20:30:53 EST
- **MODEL:** grok/grok-4.6
- **AGENT:** sase-1w1.6.1.3--mon-1

## Prompt

sase monitor start --command 'just check' --reason 'Verify inbox policy phase before host completion'

## Response

sase tool run ff5eea6089bb42245d6ce549ebed23c7
[validate_sase_core_rs_version] sase-core checkout is ahead of sase's compatibility window: source version 0.45.1 from /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/sase/repos/linked/sase-core/Cargo.toml does not satisfy `sase`'s `sase-core-rs==0.44.2` dependency in pyproject.toml. No action is needed: editable installs build from the checkout regardless, and `tools/ratchet_core_pin` moves the published pin on the release branch at release time.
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
[core-floor-probe] blocked_unpublished: sase-core-rs==0.44.2 is missing 62 capability(s), and at least one has no containing sase-core release tag yet.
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
[core-floor-probe] decide_axe_error_digest_standing: first appears in sase-core bee95f8 (feat(axe-error): add pure decide_axe_error_digest_standing decider); no release tag contains it yet.
[core-floor-probe] decide_local_command_trust: first appears in sase-core e7647bf (feat(config): add digest-pinned local-command trust contract and bindings); release v0.45.0 contains it.
[core-floor-probe] decide_publication_standing: first appears in sase-core 3c3263f (feat(publication): add standing-alert decider with capped backoff); release v0.45.0 contains it.
[core-floor-probe] detect_question_copy_candidates: first appears in sase-core 8cb07c3 (feat(question-copy): add conservative text candidate detector); release v0.45.0 contains it.
[core-floor-probe] digest_local_commands: first appears in sase-core e7647bf (feat(config): add digest-pinned local-command trust contract and bindings); release v0.45.0 contains it.
[core-floor-probe] display_question_copy: first appears in sase-core 76638b5 (feat(questions): add question copy contracts); release v0.45.0 contains it.
[core-floor-probe] evaluate_inactive_staged_handoff: first appears in sase-core 34461b7 (fix(staged-handoff): ignore inactive failed-origin ownership); release v0.45.1 contains it.
[core-floor-probe] filter_trusted_local_layer: first appears in sase-core e7647bf (feat(config): add digest-pinned local-command trust contract and bindings); release v0.45.0 contains it.
[core-floor-probe] fleet_decide_attention_inbox_policies: no introducing commit found in sase-core.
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
{"cache_hit": true, "capabilities": [{"commit": "8cedd45", "name": "agent_artifact_list_wire_schema_version", "release": "v0.45.0", "subject": "feat: add compact agent-list wire contracts and PyO3 bindings"}, {"commit": "9940715", "name": "agent_hijack_decide", "release": "v0.45.0", "subject": "feat(agent-hijack): add eligibility v2 wire, occupant selection, stop_blocked ledger"}, {"commit": "9940715", "name": "agent_hijack_eligibility_wire_schema_version", "release": "v0.45.0", "subject": "feat(agent-hijack): add eligibility v2 wire, occupant selection, stop_blocked ledger"}, {"commit": "e9b1cf0", "name": "agent_hijack_latch_observe", "release": "v0.45.0", "subject": "feat(agent-hijack): add latch ledger policy and bindings"}, {"commit": "e9b1cf0", "name": "agent_hijack_latch_wire_schema_version", "release": "v0.45.0", "subject": "feat(agent-hijack): add latch ledger policy and bindings"}, {"commit": "9940715", "name": "agent_hijack_select_occupant", "release": "v0.45.0", "subject": "feat(agent-hijack): add eligibility v2 wire, occupant selection, stop_blocked ledger"}, {"commit": "6524f37", "name": "append_notification_counts_with_options", "release": "v0.45.0", "subject": "feat(notifications): store oversized payloads in sidecars"}, {"commit": "6524f37", "name": "append_notification_with_options", "release": "v0.45.0", "subject": "feat(notifications): store oversized payloads in sidecars"}, {"commit": "6cd9a0c", "name": "apply_chop_batch_transition", "release": "v0.45.0", "subject": "feat(axe-chop): versioned crash-safe chop batch contract"}, {"commit": "19b89ac", "name": "artifact_file_association_query", "release": "v0.45.0", "subject": "feat(artifact-file): add targeted association query over JSONL index"}, {"commit": "19b89ac", "name": "artifact_file_association_query_wire_schema_version", "release": "v0.45.0", "subject": "feat(artifact-file): add targeted association query over JSONL index"}, {"commit": "3992fce", "name": "artifact_read_audit_query", "release": "v0.45.0", "subject": "feat(audit-query): query artifact-read audit logs"}, {"commit": "3992fce", "name": "artifact_read_audit_query_wire_schema_version", "release": "v0.45.0", "subject": "feat(audit-query): query artifact-read audit logs"}, {"commit": "3a32a23", "name": "axe_error_wire_schema_version", "release": "v0.45.0", "subject": "feat(axe-error): add volatile-token normalizer and signature grouping"}, {"commit": "9f9341e", "name": "bead_touch_member_query", "release": "v0.45.0", "subject": "feat(bead): add member-targeted touch index query with streaming views fold"}, {"commit": "9f9341e", "name": "bead_touch_member_query_wire_schema_version", "release": "v0.45.0", "subject": "feat(bead): add member-targeted touch index query with streaming views fold"}, {"commit": "cb76eb2", "name": "bead_triage_owner_candidates", "release": "v0.45.0", "subject": "feat(bead): project triage owner candidates from the read model"}, {"commit": "9f9341e", "name": "bead_view_member_query", "release": "v0.45.0", "subject": "feat(bead): add member-targeted touch index query with streaming views fold"}, {"commit": "b1a0363", "name": "chop_batch_generation_matches", "release": "v0.45.0", "subject": "feat(axe-chop): add clan-scoped generation match and cancelled settlement"}, {"commit": "6524f37", "name": "compact_notification_store", "release": "v0.45.0", "subject": "feat(notifications): store oversized payloads in sidecars"}, {"commit": "bee95f8", "name": "decide_axe_error_digest_standing", "release": null, "subject": "feat(axe-error): add pure decide_axe_error_digest_standing decider"}, {"commit": "e7647bf", "name": "decide_local_command_trust", "release": "v0.45.0", "subject": "feat(config): add digest-pinned local-command trust contract and bindings"}, {"commit": "3c3263f", "name": "decide_publication_standing", "release": "v0.45.0", "subject": "feat(publication): add standing-alert decider with capped backoff"}, {"commit": "8cb07c3", "name": "detect_question_copy_candidates", "release": "v0.45.0", "subject": "feat(question-copy): add conservative text candidate detector"}, {"commit": "e7647bf", "name": "digest_local_commands", "release": "v0.45.0", "subject": "feat(config): add digest-pinned local-command trust contract and bindings"}, {"commit": "76638b5", "name": "display_question_copy", "release": "v0.45.0", "subject": "feat(questions): add question copy contracts"}, {"commit": "34461b7", "name": "evaluate_inactive_staged_handoff", "release": "v0.45.1", "subject": "fix(staged-handoff): ignore inactive failed-origin ownership"}, {"commit": "e7647bf", "name": "filter_trusted_local_layer", "release": "v0.45.0", "subject": "feat(config): add digest-pinned local-command trust contract and bindings"}, {"commit": null, "name": "fleet_decide_attention_inbox_policies", "release": null, "subject": null}, {"commit": "f0034a7", "name": "gate_failure_resurface_decision", "release": "v0.45.0", "subject": "feat(agent-scan,notifications): project gate failure and dismissal timestamps with shared resurface policy"}, {"commit": "3a32a23", "name": "group_axe_errors", "release": "v0.45.0", "subject": "feat(axe-error): add volatile-token normalizer and signature grouping"}, {"commit": "e9b1cf0", "name": "hijack_latch_force_eligibility", "release": "v0.45.0", "subject": "feat(agent-hijack): add latch ledger policy and bindings"}, {"commit": "e9b1cf0", "name": "hijack_latch_reconcile", "release": "v0.45.0", "subject": "feat(agent-hijack): add latch ledger policy and bindings"}, {"commit": "233cb41", "name": "local_command_trust_store_allow", "release": "v0.45.0", "subject": "feat(config): persist digest-pinned local command trust"}, {"commit": "233cb41", "name": "local_command_trust_store_get", "release": "v0.45.0", "subject": "feat(config): persist digest-pinned local command trust"}, {"commit": "233cb41", "name": "local_command_trust_store_revoke", "release": "v0.45.0", "subject": "feat(config): persist digest-pinned local command trust"}, {"commit": "e7647bf", "name": "local_command_trust_wire_schema_version", "release": "v0.45.0", "subject": "feat(config): add digest-pinned local-command trust contract and bindings"}, {"commit": "a4b1c84", "name": "lookup_agent_artifacts", "release": "v0.45.0", "subject": "feat(agent-scan): add read-only indexed artifact identity lookups"}, {"commit": "d201086", "name": "lookup_named_dismissed_bundle", "release": "v0.45.0", "subject": "feat(agent-scan): add bounded named lookup selection"}, {"commit": "c5e60d7", "name": "memory_audit_query", "release": "v0.45.0", "subject": "feat(audit-query): add targeted memory audit query over JSONL"}, {"commit": "c5e60d7", "name": "memory_audit_query_wire_schema_version", "release": "v0.45.0", "subject": "feat(audit-query): add targeted memory audit query over JSONL"}, {"commit": "3a32a23", "name": "normalize_error_signature", "release": "v0.45.0", "subject": "feat(axe-error): add volatile-token normalizer and signature grouping"}, {"commit": "76638b5", "name": "normalize_question_copy", "release": "v0.45.0", "subject": "feat(questions): add question copy contracts"}, {"commit": "1191f9a", "name": "plan_prompt_command_substitution", "release": "v0.45.0", "subject": "feat: add prompt command-substitution source policy"}, {"commit": "e7647bf", "name": "project_local_commands", "release": "v0.45.0", "subject": "feat(config): add digest-pinned local-command trust contract and bindings"}, {"commit": "1fb9701", "name": "project_monitor_turn_state", "release": "v0.45.0", "subject": "feat(staged-handoff): project held staged monitors as first-class state"}, {"commit": "1191f9a", "name": "prompt_command_substitution_wire_schema_version", "release": "v0.45.0", "subject": "feat: add prompt command-substitution source policy"}, {"commit": "8cedd45", "name": "query_agent_artifact_index_list", "release": "v0.45.0", "subject": "feat: add compact agent-list wire contracts and PyO3 bindings"}, {"commit": "575d430", "name": "query_agent_artifact_index_reusable", "release": "v0.45.0", "subject": "fix(agent-scan): validate reusable full index payloads"}, {"commit": "6cd9a0c", "name": "reconcile_chop_batch", "release": "v0.45.0", "subject": "feat(axe-chop): versioned crash-safe chop batch contract"}, {"commit": "6524f37", "name": "reconcile_notification_rows_with_options", "release": "v0.45.0", "subject": "feat(notifications): store oversized payloads in sidecars"}, {"commit": "6524f37", "name": "resolve_notification_payloads", "release": "v0.45.0", "subject": "feat(notifications): store oversized payloads in sidecars"}, {"commit": "8cedd45", "name": "scan_agent_artifact_dirs_list", "release": "v0.45.0", "subject": "feat: add compact agent-list wire contracts and PyO3 bindings"}, {"commit": "8cedd45", "name": "scan_agent_artifacts_list", "release": "v0.45.0", "subject": "feat: add compact agent-list wire contracts and PyO3 bindings"}, {"commit": "b9f33b0", "name": "select_agent_artifact_group", "release": "v0.45.0", "subject": "feat(agent-scan): select indexed session and clan generations"}, {"commit": "d201086", "name": "select_named_agent", "release": "v0.45.0", "subject": "feat(agent-scan): add bounded named lookup selection"}, {"commit": "7ac2081", "name": "select_unscanned_coverage", "release": "v0.45.0", "subject": "feat(finalizer): add shared unscanned-writes coverage and repair policy"}, {"commit": "7ac2081", "name": "suggest_unscanned_repair", "release": "v0.45.0", "subject": "feat(finalizer): add shared unscanned-writes coverage and repair policy"}, {"commit": "6cd9a0c", "name": "summarize_chop_batch", "release": "v0.45.0", "subject": "feat(axe-chop): versioned crash-safe chop batch contract"}, {"commit": "7ac2081", "name": "unscanned_wire_schema_version", "release": "v0.45.0", "subject": "feat(finalizer): add shared unscanned-writes coverage and repair policy"}, {"commit": "6524f37", "name": "upsert_notification_with_options", "release": "v0.45.0", "subject": "feat(notifications): store oversized payloads in sidecars"}, {"commit": "6cd9a0c", "name": "validate_chop_batch_manifest", "release": "v0.45.0", "subject": "feat(axe-chop): versioned crash-safe chop batch contract"}], "declared_floor": "0.44.2", "exit_code": 4, "message": "sase-core-rs==0.44.2 is missing 62 capability(s), and at least one has no containing sase-core release tag yet.", "status": "blocked_unpublished"}
✓ committed plans
[check] Skipping docs build; no docs inputs changed.
✗ test (scoped)
[validate_sase_core_rs_version] sase-core checkout is ahead of sase's compatibility window: source version 0.45.1 from /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/sase/repos/linked/sase-core/Cargo.toml does not satisfy `sase`'s `sase-core-rs==0.44.2` dependency in pyproject.toml. No action is needed: editable installs build from the checkout regardless, and `tools/ratchet_core_pin` moves the published pin on the release branch at release time.
[setup] Note: the sase-core checkout is ahead of the published sase-core-rs pin in pyproject.toml; dev installs build from /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/sase/repos/linked/sase-core regardless. This is normal — the release-branch reconciler ratchets the published pin at release time, so no action is needed here.
.venv/bin/python tools/setup_required_plugins
[setup] Installing required plugin sase-github>=0.2.5.
[setup] Installing required plugin sase-research-artifacts>=0.2.0.

┌───────────────────────────────────────────────────────┐
│                RUNNING: just test-scoped              │
└───────────────────────────────────────────────────────┘

---------- Running diff-scoped pytest selection... ----------
test selection escalated to the full suite (rules: justfile); 6013 test files in scope
coverage contexts: not consulted — the run escalates to the full suite, so ground truth had nothing to add
escalating to the governed full test lane (rules: justfile)
============================= test session starts ==============================
platform linux -- Python 3.14.7, pytest-9.0.2, pluggy-1.6.0
rootdir: /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10
configfile: pyproject.toml
testpaths: tests
plugins: cov-7.0.0, asyncio-1.3.0, hypothesis-6.151.9, xdist-3.8.0, inline-snapshot-0.32.5, mock-3.15.1
asyncio: mode=Mode.AUTO, debug=False, asyncio_default_fixture_loop_scope=None, asyncio_default_test_loop_scope=function
created: 14/14 workers
14 workers [64041 items]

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
.........................................s.............................. [  4%]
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
.....................s.................................................. [ 11%]
........................................................................ [ 11%]
...................s.................................................... [ 11%]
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
................................s....................................... [ 15%]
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
.........................................F.............................. [ 24%]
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
........................................................................ [ 36%]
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
.......................................................s................ [ 42%]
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
....................................................s................... [ 50%]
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
..........................s............................................. [ 51%]
........................................................................ [ 51%]
............................s....s...................................... [ 51%]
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
....................s................................................... [ 69%]
........................................................................ [ 69%]
........................................................................ [ 69%]
........................................................................ [ 69%]
........................................................................ [ 69%]
........................................................................ [ 69%]
........................................ssss............................ [ 69%]
........................................................................ [ 69%]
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
........................................................................ [ 76%]
........................................................................ [ 76%]
........................................................................ [ 76%]
........................................................................ [ 76%]
........................................................................ [ 76%]
........................................................................ [ 76%]
..................F.F......F.........F.F.F..F....F...F.................. [ 76%]
........................................................................ [ 76%]
........................................................................ [ 76%]
........................................................................ [ 77%]
..................................F..................................... [ 77%]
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
........................................................................ [ 79%]
........................................................................ [ 80%]
........................................................................ [ 80%]
........................................................................ [ 80%]
........................................................................ [ 80%]
........................................................................ [ 80%]
........................................................................ [ 80%]
..s..................................................................... [ 80%]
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
.........................s.............................................. [ 91%]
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
........................................................................ [ 99%]
.................................                                        [100%]/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.14/site-packages/_pytest/unraisableexception.py:67: PytestUnraisableExceptionWarning: Exception ignored while calling GC callback <function gc_cumulative_time.<locals>.gc_callback at 0x7f4313768880>: None

Traceback (most recent call last):
  File "/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.14/site-packages/hypothesis/internal/conjecture/junkdrawer.py", line 468, in gc_callback
    now = _perf_counter()
KeyboardInterrupt


  warnings.warn(pytest.PytestUnraisableExceptionWarning(msg))
/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.14/site-packages/_pytest/unraisableexception.py:67: PytestUnraisableExceptionWarning: Exception ignored while calling GC callback <function gc_cumulative_time.<locals>.gc_callback at 0x7fbabb46bc10>: None

Traceback (most recent call last):
  File "/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.14/site-packages/hypothesis/internal/conjecture/junkdrawer.py", line 468, in gc_callback
    now = _perf_counter()
KeyboardInterrupt


  warnings.warn(pytest.PytestUnraisableExceptionWarning(msg))


═══════════════════════════════ inline-snapshot ════════════════════════════════
INFO: inline-snapshot was disabled because you used xdist. This means that tests
with snapshots will continue to run, but snapshot(x) will only return x and 
inline-snapshot will not be able to fix snapshots or generate reports.


==================================== ERRORS ====================================
__________ ERROR collecting tests/agents_sync/test_publication_job.py __________
ImportError while importing test module '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/tests/agents_sync/test_publication_job.py'.
Hint: make sure your test modules/packages have valid Python names.
Traceback:
tests/agents_sync/test_publication_job.py:42: in <module>
    from tests.agents_sync._publication_job_targets import (
E   ImportError: cannot import name 'test_skipped_target_with_queued_row_counts_one_error_and_stays_visible' from 'tests.agents_sync._publication_job_targets' (/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/tests/agents_sync/_publication_job_targets.py)
=================================== FAILURES ===================================
______ test_artifact_run_prune_real_store_protection_warning_deduplicates ______
[gw7] linux -- Python 3.14.7 /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/bin/python

monkeypatch = <_pytest.monkeypatch.MonkeyPatch object at 0x7ff2b7931320>
capsys = <_pytest.capture.CaptureFixture object at 0x7ff2b78d9c50>
tmp_path = PosixPath('/var/tmp/sase-02a72d87/pytest-of-bryan/pytest-3/popen-gw7/test_artifact_run_prune_real_s0')
tz_divergence = None

    def test_artifact_run_prune_real_store_protection_warning_deduplicates(
        monkeypatch: pytest.MonkeyPatch,
        capsys: pytest.CaptureFixture[str],
        tmp_path: Path,
        tz_divergence: None,
    ) -> None:
        plan = retention_plan(sources_unavailable=("beads: unreadable",))
        _stub_retention_plan(monkeypatch, plan)
    
        first_result = _run_artifact_prune(tmp_path)
        second_result = _run_artifact_prune(tmp_path)
    
        err = capsys.readouterr().err
        assert "protection source unavailable" in err
>       assert first_result["status"] == "check_error"
E       AssertionError: assert 'no_op' == 'check_error'
E         
E         - check_error
E         + no_op

tests/test_axe_chop_output_contract_retention_prune_real_store.py:214: AssertionError
_______ test_twenty_ticks_of_one_failure_report_once_with_true_attempts ________
[gw5] linux -- Python 3.14.7 /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/bin/python

tmp_path = PosixPath('/var/tmp/sase-02a72d87/pytest-of-bryan/pytest-3/popen-gw5/test_twenty_ticks_of_one_failu0')
monkeypatch = <_pytest.monkeypatch.MonkeyPatch object at 0x7f7e8318de10>

    def test_twenty_ticks_of_one_failure_report_once_with_true_attempts(
        tmp_path: Path, monkeypatch: pytest.MonkeyPatch
    ) -> None:
        redirect_sase_home(monkeypatch, tmp_path / ".sase")
        clock = _freeze_clock(monkeypatch)
        item = publication_item("alice.athena.worker", "a" * 40, created_at=1)
        bells: list[str] = []
        monkeypatch.setattr(
            job_run,
            "ring_publication_doorbell",
            lambda key, _hint=None: bells.append(key),
        )
        drains = {"calls": 0}
    
        def timeout_drain(_key, _selected, **_kwargs):
            drains["calls"] += 1
            return CommitPublicationOutcome(
                error="agent-hood publication did not complete within 120s",
                failure_scope="repository",
            )
    
        _run_one_project(monkeypatch, tmp_path, queue_items=(item,), drain=timeout_drain)
    
        diagnostics_total = 0
        for tick in range(20):
            clock[0] += 1.0
            summary = publication_job.run_publication_job(work_budget_seconds=10)
            diagnostics_total += len(summary.diagnostics)
            if tick == 2:
                assert summary.errors == 0
>               assert summary.standing_report == ["proj:opened:drain_timeout:attempt3"]
E               AssertionError: assert [] == ['proj:opened...out:attempt3']
E                 
E                 Right contains one more item: 'proj:opened:drain_timeout:attempt3'
E                 Use -v to get more diff

tests/agents_sync/test_publication_standing.py:98: AssertionError
_______________ test_backoff_skips_drain_and_doorbell_until_due ________________
[gw5] linux -- Python 3.14.7 /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/bin/python

tmp_path = PosixPath('/var/tmp/sase-02a72d87/pytest-of-bryan/pytest-3/popen-gw5/test_backoff_skips_drain_and_d0')
monkeypatch = <_pytest.monkeypatch.MonkeyPatch object at 0x7f7e8318f380>

    def test_backoff_skips_drain_and_doorbell_until_due(
        tmp_path: Path, monkeypatch: pytest.MonkeyPatch
    ) -> None:
        redirect_sase_home(monkeypatch, tmp_path / ".sase")
        clock = _freeze_clock(monkeypatch)
        item = publication_item("alice.athena.worker", "a" * 40, created_at=1)
        bells: list[str] = []
        monkeypatch.setattr(
            job_run,
            "ring_publication_doorbell",
            lambda key, _hint=None: bells.append(key),
        )
        drains = {"calls": 0}
    
        def failing_drain(_key, _selected, **_kwargs):
            drains["calls"] += 1
            return CommitPublicationOutcome(
                error="git push failed: boom", failure_scope="repository"
            )
    
        _run_one_project(monkeypatch, tmp_path, queue_items=(item,), drain=failing_drain)
    
        first = publication_job.run_publication_job(work_budget_seconds=10)
        assert first.errors == 0
        assert drains["calls"] == 1
    
        clock[0] += 10.0
        second = publication_job.run_publication_job(work_budget_seconds=10)
        assert second.errors == 0
        assert drains["calls"] == 1
        assert second.project_stats["proj"]["last_outcome"] == "standing_backoff"
        alerts = publication_standing.load_standing_alerts()
        assert len(alerts) == 1
        [blocked] = alerts.values()
>       assert blocked.attempts == 2
E       AssertionError: assert 1 == 2
E        +  where 1 = _StoredStandingAlert(project='proj', signature='git push failed: boom', failure_kind='drain_error', error_class='other... last_seen=1000000.0, last_reported=0.0, escalated=False, next_attempt_at=1000060.0, project_scoped=True, opened=False).attempts

tests/agents_sync/test_publication_standing.py:156: AssertionError
_______________ test_clean_pass_clears_without_a_new_unread_row ________________
[gw5] linux -- Python 3.14.7 /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/bin/python

tmp_path = PosixPath('/var/tmp/sase-02a72d87/pytest-of-bryan/pytest-3/popen-gw5/test_clean_pass_clears_without0')
monkeypatch = <_pytest.monkeypatch.MonkeyPatch object at 0x7f7e8318cfa0>

    def test_clean_pass_clears_without_a_new_unread_row(
        tmp_path: Path, monkeypatch: pytest.MonkeyPatch
    ) -> None:
        redirect_sase_home(monkeypatch, tmp_path / ".sase")
        clock = _freeze_clock(monkeypatch)
        item = publication_item("alice.athena.worker", "a" * 40, created_at=1)
        calls = {"drain": 0, "fail": True}
    
        def sometimes_failing_drain(_key, selected, **_kwargs):
            calls["drain"] += 1
            if calls["fail"]:
                return CommitPublicationOutcome(
                    error="git push failed: boom", failure_scope="repository"
                )
            return CommitPublicationOutcome(drained=len(selected), published=True)
    
        queue = [item]
        _run_one_project(
            monkeypatch, tmp_path, queue_items=tuple(queue), drain=sometimes_failing_drain
        )
        # Drain removes the item on success so the next pass is clean.
        original = sometimes_failing_drain
    
        def draining_drain(key, selected, **kwargs):
            outcome = original(key, selected, **kwargs)
            if not calls["fail"]:
                queue.clear()
            return outcome
    
        monkeypatch.setattr(
            publication_queue, "drain_selected_agent_publications", draining_drain
        )
        monkeypatch.setattr(
            job_shared, "active_agent_publications", lambda _key: tuple(queue)
        )
    
        summaries = []
        for _ in range(3):
            summaries.append(publication_job.run_publication_job(work_budget_seconds=10))
            clock[0] += 1.0
        assert summaries[-1].errors == 0
>       assert summaries[-1].standing_report == ["proj:opened:drain_error:attempt3"]
E       AssertionError: assert [] == ['proj:opened...ror:attempt3']
E         
E         Right contains one more item: 'proj:opened:drain_error:attempt3'
E         Use -v to get more diff

tests/agents_sync/test_publication_standing.py:279: AssertionError
_ test_each_failure_kind_opens_its_own_standing_alert[selection_error-selection_error-idle] _
[gw5] linux -- Python 3.14.7 /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/bin/python

tmp_path = PosixPath('/var/tmp/sase-02a72d87/pytest-of-bryan/pytest-3/popen-gw5/test_each_failure_kind_opens_i0')
monkeypatch = <_pytest.monkeypatch.MonkeyPatch object at 0x7f7e8318d6a0>
scenario = 'selection_error', expected_kind = 'selection_error'
expected_outcome = 'idle'

    @pytest.mark.parametrize(
        ("scenario", "expected_kind", "expected_outcome"),
        [
            ("selection_error", "selection_error", "idle"),
            ("target_unavailable", "target_unavailable", "target_unavailable"),
            ("drain_timeout", "drain_timeout", "repository_error"),
            ("drain_error", "drain_error", "error"),
            ("charged_item", "charged_item_error", "hood_error"),
            ("artifact_link", "artifact_link_error", "link_error"),
            ("referenced_by", "referenced_by_error", "referenced_by_error"),
            ("heartbeat_write", "heartbeat_write", "idle"),
        ],
    )
    def test_each_failure_kind_opens_its_own_standing_alert(
        tmp_path: Path,
        monkeypatch: pytest.MonkeyPatch,
        scenario: str,
        expected_kind: str,
        expected_outcome: str,
    ) -> None:
        redirect_sase_home(monkeypatch, tmp_path / ".sase")
        clock = _freeze_clock(monkeypatch)
        monkeypatch.setattr(
            job_run,
            "ring_publication_doorbell",
            lambda key, _hint=None: None,
        )
    
        if scenario == "selection_error":
            _selection_job(
                monkeypatch, SyncOutcome("proj", "Project", error="selection boom")
            )
        elif scenario == "target_unavailable":
            monkeypatch.setattr(
                job_run,
                "list_project_records",
                lambda *_a, **_k: [
                    SimpleNamespace(
                        project_name="proj", workspace_dir="/tmp/proj", is_project=True
                    )
                ],
            )
            monkeypatch.setattr(
                job_run,
                "resolve_sync_targets",
                lambda _keys: SimpleNamespace(
                    targets=(),
                    outcomes=(
                        SyncOutcome(
                            "proj",
                            "Project",
                            skip_reason="agents sidecar is disabled",
                        ),
                    ),
                ),
            )
            item = publication_item("alice.athena.worker", "a" * 40, created_at=1)
            monkeypatch.setattr(job_shared, "active_agent_publications", lambda _k: (item,))
            monkeypatch.setattr(
                job_shared, "list_referenced_by_requests", lambda *_a, **_k: ()
            )
        elif scenario == "heartbeat_write":
            target = publication_target(tmp_path)
            configure_single_project_job(monkeypatch, target)
            monkeypatch.setattr(job_shared, "active_agent_publications", lambda _k: ())
            monkeypatch.setattr(
                job_shared, "list_referenced_by_requests", lambda *_a, **_k: ()
            )
            monkeypatch.setattr(
                job_run,
                "write_publication_heartbeat",
                lambda _stats: (_ for _ in ()).throw(RuntimeError("disk full")),
            )
        else:
            item = publication_item("alice.athena.worker", "a" * 40, created_at=1)
            target = publication_target(tmp_path)
            configure_single_project_job(monkeypatch, target)
            monkeypatch.setattr(job_shared, "active_agent_publications", lambda _k: (item,))
            monkeypatch.setattr(
                job_shared, "list_referenced_by_requests", lambda *_a, **_k: ()
            )
            if scenario == "drain_timeout":
    
                def drain(_key, _selected, **_kwargs):
                    return CommitPublicationOutcome(
                        error="agent-hood publication did not complete within 120s",
                        failure_scope="repository",
                    )
    
                monkeypatch.setattr(
                    publication_queue, "drain_selected_agent_publications", drain
                )
            elif scenario == "drain_error":
    
                def drain(_key, _selected, **_kwargs):
                    raise RuntimeError("git push failed: boom")
    
                monkeypatch.setattr(
                    publication_queue, "drain_selected_agent_publications", drain
                )
            elif scenario == "charged_item":
    
                def drain(_key, _selected, **_kwargs):
                    return CommitPublicationOutcome(error="withheld row failed")
    
                monkeypatch.setattr(
                    publication_queue, "drain_selected_agent_publications", drain
                )
            elif scenario == "artifact_link":
                monkeypatch.setattr(job_shared, "active_agent_publications", lambda _k: ())
                hint = {
                    "local_agent": "worker",
                    "global_agent": "alice.athena.worker",
                    "primary_revision": "a" * 40,
                    "run_id": "run-1",
                    "link_outbox_agent_name": "alice.athena.worker",
                }
                publication_doorbell.ring_publication_doorbell("proj", hint)
                monkeypatch.setattr(
                    job_drain,
                    "resolve_machine_artifact_link_store",
                    lambda *_a, **_k: object(),
                )
    
                def drain_links(**_kwargs):
                    raise RuntimeError("link store unavailable")
    
                monkeypatch.setattr(job_drain, "drain_artifact_link_outbox", drain_links)
            elif scenario == "referenced_by":
                monkeypatch.setattr(job_shared, "active_agent_publications", lambda _k: ())
    
                def refby_items(_key, **_kwargs):
                    return [object()]
    
                monkeypatch.setattr(job_shared, "list_referenced_by_requests", refby_items)
                import sase.agents_sync.referenced_by_publication as refby_pub
    
                def drain_refby(_target, **_kwargs):
                    raise RuntimeError("boom")
    
                monkeypatch.setattr(refby_pub, "drain_referenced_by_requests", drain_refby)
    
        summaries = []
        for _ in range(3):
            clock[0] += 1.0
            summaries.append(publication_job.run_publication_job(work_budget_seconds=10))
        first_summary, _, summary = summaries
    
        assert summary.errors == 0
>       assert len(summary.standing_report) == 1
E       AssertionError: assert 0 == 1
E        +  where 0 = len([])
E        +    where [] = PublicationJobSummary(projects=1, hood_drained=0, link_drained=0, referenced_by_drained=0, active_remaining=0, parked=...t_outcome': 'standing_backoff', 'standing_open': 0, 'standing_signatures': [], 'standing_next_attempt_at': 1000061.0}}).standing_report

tests/agents_sync/test_publication_standing.py:509: AssertionError
_ test_each_failure_kind_opens_its_own_standing_alert[target_unavailable-target_unavailable-target_unavailable] _
[gw5] linux -- Python 3.14.7 /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/bin/python

tmp_path = PosixPath('/var/tmp/sase-02a72d87/pytest-of-bryan/pytest-3/popen-gw5/test_each_failure_kind_opens_i1')
monkeypatch = <_pytest.monkeypatch.MonkeyPatch object at 0x7f7e8318cc90>
scenario = 'target_unavailable', expected_kind = 'target_unavailable'
expected_outcome = 'target_unavailable'

    @pytest.mark.parametrize(
        ("scenario", "expected_kind", "expected_outcome"),
        [
            ("selection_error", "selection_error", "idle"),
            ("target_unavailable", "target_unavailable", "target_unavailable"),
            ("drain_timeout", "drain_timeout", "repository_error"),
            ("drain_error", "drain_error", "error"),
            ("charged_item", "charged_item_error", "hood_error"),
            ("artifact_link", "artifact_link_error", "link_error"),
            ("referenced_by", "referenced_by_error", "referenced_by_error"),
            ("heartbeat_write", "heartbeat_write", "idle"),
        ],
    )
    def test_each_failure_kind_opens_its_own_standing_alert(
        tmp_path: Path,
        monkeypatch: pytest.MonkeyPatch,
        scenario: str,
        expected_kind: str,
        expected_outcome: str,
    ) -> None:
        redirect_sase_home(monkeypatch, tmp_path / ".sase")
        clock = _freeze_clock(monkeypatch)
        monkeypatch.setattr(
            job_run,
            "ring_publication_doorbell",
            lambda key, _hint=None: None,
        )
    
        if scenario == "selection_error":
            _selection_job(
                monkeypatch, SyncOutcome("proj", "Project", error="selection boom")
            )
        elif scenario == "target_unavailable":
            monkeypatch.setattr(
                job_run,
                "list_project_records",
                lambda *_a, **_k: [
                    SimpleNamespace(
                        project_name="proj", workspace_dir="/tmp/proj", is_project=True
                    )
                ],
            )
            monkeypatch.setattr(
                job_run,
                "resolve_sync_targets",
                lambda _keys: SimpleNamespace(
                    targets=(),
                    outcomes=(
                        SyncOutcome(
                            "proj",
                            "Project",
                            skip_reason="agents sidecar is disabled",
                        ),
                    ),
                ),
            )
            item = publication_item("alice.athena.worker", "a" * 40, created_at=1)
            monkeypatch.setattr(job_shared, "active_agent_publications", lambda _k: (item,))
            monkeypatch.setattr(
                job_shared, "list_referenced_by_requests", lambda *_a, **_k: ()
            )
        elif scenario == "heartbeat_write":
            target = publication_target(tmp_path)
            configure_single_project_job(monkeypatch, target)
            monkeypatch.setattr(job_shared, "active_agent_publications", lambda _k: ())
            monkeypatch.setattr(
                job_shared, "list_referenced_by_requests", lambda *_a, **_k: ()
            )
            monkeypatch.setattr(
                job_run,
                "write_publication_heartbeat",
                lambda _stats: (_ for _ in ()).throw(RuntimeError("disk full")),
            )
        else:
            item = publication_item("alice.athena.worker", "a" * 40, created_at=1)
            target = publication_target(tmp_path)
            configure_single_project_job(monkeypatch, target)
            monkeypatch.setattr(job_shared, "active_agent_publications", lambda _k: (item,))
            monkeypatch.setattr(
                job_shared, "list_referenced_by_requests", lambda *_a, **_k: ()
            )
            if scenario == "drain_timeout":
    
                def drain(_key, _selected, **_kwargs):
                    return CommitPublicationOutcome(
                        error="agent-hood publication did not complete within 120s",
                        failure_scope="repository",
                    )
    
                monkeypatch.setattr(
                    publication_queue, "drain_selected_agent_publications", drain
                )
            elif scenario == "drain_error":
    
                def drain(_key, _selected, **_kwargs):
                    raise RuntimeError("git push failed: boom")
    
                monkeypatch.setattr(
                    publication_queue, "drain_selected_agent_publications", drain
                )
            elif scenario == "charged_item":
    
                def drain(_key, _selected, **_kwargs):
                    return CommitPublicationOutcome(error="withheld row failed")
    
                monkeypatch.setattr(
                    publication_queue, "drain_selected_agent_publications", drain
                )
            elif scenario == "artifact_link":
                monkeypatch.setattr(job_shared, "active_agent_publications", lambda _k: ())
                hint = {
                    "local_agent": "worker",
                    "global_agent": "alice.athena.worker",
                    "primary_revision": "a" * 40,
                    "run_id": "run-1",
                    "link_outbox_agent_name": "alice.athena.worker",
                }
                publication_doorbell.ring_publication_doorbell("proj", hint)
                monkeypatch.setattr(
                    job_drain,
                    "resolve_machine_artifact_link_store",
                    lambda *_a, **_k: object(),
                )
    
                def drain_links(**_kwargs):
                    raise RuntimeError("link store unavailable")
    
                monkeypatch.setattr(job_drain, "drain_artifact_link_outbox", drain_links)
            elif scenario == "referenced_by":
                monkeypatch.setattr(job_shared, "active_agent_publications", lambda _k: ())
    
                def refby_items(_key, **_kwargs):
                    return [object()]
    
                monkeypatch.setattr(job_shared, "list_referenced_by_requests", refby_items)
                import sase.agents_sync.referenced_by_publication as refby_pub
    
                def drain_refby(_target, **_kwargs):
                    raise RuntimeError("boom")
    
                monkeypatch.setattr(refby_pub, "drain_referenced_by_requests", drain_refby)
    
        summaries = []
        for _ in range(3):
            clock[0] += 1.0
            summaries.append(publication_job.run_publication_job(work_budget_seconds=10))
        first_summary, _, summary = summaries
    
        assert summary.errors == 0
>       assert len(summary.standing_report) == 1
E       AssertionError: assert 0 == 1
E        +  where 0 = len([])
E        +    where [] = PublicationJobSummary(projects=1, hood_drained=0, link_drained=0, referenced_by_drained=0, active_remaining=1, parked=...t_outcome': 'standing_backoff', 'standing_open': 0, 'standing_signatures': [], 'standing_next_attempt_at': 1000061.0}}).standing_report

tests/agents_sync/test_publication_standing.py:509: AssertionError
_ test_each_failure_kind_opens_its_own_standing_alert[drain_timeout-drain_timeout-repository_error] _
[gw5] linux -- Python 3.14.7 /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/bin/python

tmp_path = PosixPath('/var/tmp/sase-02a72d87/pytest-of-bryan/pytest-3/popen-gw5/test_each_failure_kind_opens_i2')
monkeypatch = <_pytest.monkeypatch.MonkeyPatch object at 0x7f7e8318eac0>
scenario = 'drain_timeout', expected_kind = 'drain_timeout'
expected_outcome = 'repository_error'

    @pytest.mark.parametrize(
        ("scenario", "expected_kind", "expected_outcome"),
        [
            ("selection_error", "selection_error", "idle"),
            ("target_unavailable", "target_unavailable", "target_unavailable"),
            ("drain_timeout", "drain_timeout", "repository_error"),
            ("drain_error", "drain_error", "error"),
            ("charged_item", "charged_item_error", "hood_error"),
            ("artifact_link", "artifact_link_error", "link_error"),
            ("referenced_by", "referenced_by_error", "referenced_by_error"),
            ("heartbeat_write", "heartbeat_write", "idle"),
        ],
    )
    def test_each_failure_kind_opens_its_own_standing_alert(
        tmp_path: Path,
        monkeypatch: pytest.MonkeyPatch,
        scenario: str,
        expected_kind: str,
        expected_outcome: str,
    ) -> None:
        redirect_sase_home(monkeypatch, tmp_path / ".sase")
        clock = _freeze_clock(monkeypatch)
        monkeypatch.setattr(
            job_run,
            "ring_publication_doorbell",
            lambda key, _hint=None: None,
        )
    
        if scenario == "selection_error":
            _selection_job(
                monkeypatch, SyncOutcome("proj", "Project", error="selection boom")
            )
        elif scenario == "target_unavailable":
            monkeypatch.setattr(
                job_run,
                "list_project_records",
                lambda *_a, **_k: [
                    SimpleNamespace(
                        project_name="proj", workspace_dir="/tmp/proj", is_project=True
                    )
                ],
            )
            monkeypatch.setattr(
                job_run,
                "resolve_sync_targets",
                lambda _keys: SimpleNamespace(
                    targets=(),
                    outcomes=(
                        SyncOutcome(
                            "proj",
                            "Project",
                            skip_reason="agents sidecar is disabled",
                        ),
                    ),
                ),
            )
            item = publication_item("alice.athena.worker", "a" * 40, created_at=1)
            monkeypatch.setattr(job_shared, "active_agent_publications", lambda _k: (item,))
            monkeypatch.setattr(
                job_shared, "list_referenced_by_requests", lambda *_a, **_k: ()
            )
        elif scenario == "heartbeat_write":
            target = publication_target(tmp_path)
            configure_single_project_job(monkeypatch, target)
            monkeypatch.setattr(job_shared, "active_agent_publications", lambda _k: ())
            monkeypatch.setattr(
                job_shared, "list_referenced_by_requests", lambda *_a, **_k: ()
            )
            monkeypatch.setattr(
                job_run,
                "write_publication_heartbeat",
                lambda _stats: (_ for _ in ()).throw(RuntimeError("disk full")),
            )
        else:
            item = publication_item("alice.athena.worker", "a" * 40, created_at=1)
            target = publication_target(tmp_path)
            configure_single_project_job(monkeypatch, target)
            monkeypatch.setattr(job_shared, "active_agent_publications", lambda _k: (item,))
            monkeypatch.setattr(
                job_shared, "list_referenced_by_requests", lambda *_a, **_k: ()
            )
            if scenario == "drain_timeout":
    
                def drain(_key, _selected, **_kwargs):
                    return CommitPublicationOutcome(
                        error="agent-hood publication did not complete within 120s",
                        failure_scope="repository",
                    )
    
                monkeypatch.setattr(
                    publication_queue, "drain_selected_agent_publications", drain
                )
            elif scenario == "drain_error":
    
                def drain(_key, _selected, **_kwargs):
                    raise RuntimeError("git push failed: boom")
    
                monkeypatch.setattr(
                    publication_queue, "drain_selected_agent_publications", drain
                )
            elif scenario == "charged_item":
    
                def drain(_key, _selected, **_kwargs):
                    return CommitPublicationOutcome(error="withheld row failed")
    
                monkeypatch.setattr(
                    publication_queue, "drain_selected_agent_publications", drain
                )
            elif scenario == "artifact_link":
                monkeypatch.setattr(job_shared, "active_agent_publications", lambda _k: ())
                hint = {
                    "local_agent": "worker",
                    "global_agent": "alice.athena.worker",
                    "primary_revision": "a" * 40,
                    "run_id": "run-1",
                    "link_outbox_agent_name": "alice.athena.worker",
                }
                publication_doorbell.ring_publication_doorbell("proj", hint)
                monkeypatch.setattr(
                    job_drain,
                    "resolve_machine_artifact_link_store",
                    lambda *_a, **_k: object(),
                )
    
                def drain_links(**_kwargs):
                    raise RuntimeError("link store unavailable")
    
                monkeypatch.setattr(job_drain, "drain_artifact_link_outbox", drain_links)
            elif scenario == "referenced_by":
                monkeypatch.setattr(job_shared, "active_agent_publications", lambda _k: ())
    
                def refby_items(_key, **_kwargs):
                    return [object()]
    
                monkeypatch.setattr(job_shared, "list_referenced_by_requests", refby_items)
                import sase.agents_sync.referenced_by_publication as refby_pub
    
                def drain_refby(_target, **_kwargs):
                    raise RuntimeError("boom")
    
                monkeypatch.setattr(refby_pub, "drain_referenced_by_requests", drain_refby)
    
        summaries = []
        for _ in range(3):
            clock[0] += 1.0
            summaries.append(publication_job.run_publication_job(work_budget_seconds=10))
        first_summary, _, summary = summaries
    
        assert summary.errors == 0
>       assert len(summary.standing_report) == 1
E       AssertionError: assert 0 == 1
E        +  where 0 = len([])
E        +    where [] = PublicationJobSummary(projects=1, hood_drained=0, link_drained=0, referenced_by_drained=0, active_remaining=1, parked=...t_outcome': 'standing_backoff', 'standing_open': 0, 'standing_signatures': [], 'standing_next_attempt_at': 1000061.0}}).standing_report

tests/agents_sync/test_publication_standing.py:509: AssertionError
_ test_each_failure_kind_opens_its_own_standing_alert[drain_error-drain_error-error] _
[gw5] linux -- Python 3.14.7 /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/bin/python

tmp_path = PosixPath('/var/tmp/sase-02a72d87/pytest-of-bryan/pytest-3/popen-gw5/test_each_failure_kind_opens_i3')
monkeypatch = <_pytest.monkeypatch.MonkeyPatch object at 0x7f7e8318c440>
scenario = 'drain_error', expected_kind = 'drain_error'
expected_outcome = 'error'

    @pytest.mark.parametrize(
        ("scenario", "expected_kind", "expected_outcome"),
        [
            ("selection_error", "selection_error", "idle"),
            ("target_unavailable", "target_unavailable", "target_unavailable"),
            ("drain_timeout", "drain_timeout", "repository_error"),
            ("drain_error", "drain_error", "error"),
            ("charged_item", "charged_item_error", "hood_error"),
            ("artifact_link", "artifact_link_error", "link_error"),
            ("referenced_by", "referenced_by_error", "referenced_by_error"),
            ("heartbeat_write", "heartbeat_write", "idle"),
        ],
    )
    def test_each_failure_kind_opens_its_own_standing_alert(
        tmp_path: Path,
        monkeypatch: pytest.MonkeyPatch,
        scenario: str,
        expected_kind: str,
        expected_outcome: str,
    ) -> None:
        redirect_sase_home(monkeypatch, tmp_path / ".sase")
        clock = _freeze_clock(monkeypatch)
        monkeypatch.setattr(
            job_run,
            "ring_publication_doorbell",
            lambda key, _hint=None: None,
        )
    
        if scenario == "selection_error":
            _selection_job(
                monkeypatch, SyncOutcome("proj", "Project", error="selection boom")
            )
        elif scenario == "target_unavailable":
            monkeypatch.setattr(
                job_run,
                "list_project_records",
                lambda *_a, **_k: [
                    SimpleNamespace(
                        project_name="proj", workspace_dir="/tmp/proj", is_project=True
                    )
                ],
            )
            monkeypatch.setattr(
                job_run,
                "resolve_sync_targets",
                lambda _keys: SimpleNamespace(
                    targets=(),
                    outcomes=(
                        SyncOutcome(
                            "proj",
                            "Project",
                            skip_reason="agents sidecar is disabled",
                        ),
                    ),
                ),
            )
            item = publication_item("alice.athena.worker", "a" * 40, created_at=1)
            monkeypatch.setattr(job_shared, "active_agent_publications", lambda _k: (item,))
            monkeypatch.setattr(
                job_shared, "list_referenced_by_requests", lambda *_a, **_k: ()
            )
        elif scenario == "heartbeat_write":
            target = publication_target(tmp_path)
            configure_single_project_job(monkeypatch, target)
            monkeypatch.setattr(job_shared, "active_agent_publications", lambda _k: ())
            monkeypatch.setattr(
                job_shared, "list_referenced_by_requests", lambda *_a, **_k: ()
            )
            monkeypatch.setattr(
                job_run,
                "write_publication_heartbeat",
                lambda _stats: (_ for _ in ()).throw(RuntimeError("disk full")),
            )
        else:
            item = publication_item("alice.athena.worker", "a" * 40, created_at=1)
            target = publication_target(tmp_path)
            configure_single_project_job(monkeypatch, target)
            monkeypatch.setattr(job_shared, "active_agent_publications", lambda _k: (item,))
            monkeypatch.setattr(
                job_shared, "list_referenced_by_requests", lambda *_a, **_k: ()
            )
            if scenario == "drain_timeout":
    
                def drain(_key, _selected, **_kwargs):
                    return CommitPublicationOutcome(
                        error="agent-hood publication did not complete within 120s",
                        failure_scope="repository",
                    )
    
                monkeypatch.setattr(
                    publication_queue, "drain_selected_agent_publications", drain
                )
            elif scenario == "drain_error":
    
                def drain(_key, _selected, **_kwargs):
                    raise RuntimeError("git push failed: boom")
    
                monkeypatch.setattr(
                    publication_queue, "drain_selected_agent_publications", drain
                )
            elif scenario == "charged_item":
    
                def drain(_key, _selected, **_kwargs):
                    return CommitPublicationOutcome(error="withheld row failed")
    
                monkeypatch.setattr(
                    publication_queue, "drain_selected_agent_publications", drain
                )
            elif scenario == "artifact_link":
                monkeypatch.setattr(job_shared, "active_agent_publications", lambda _k: ())
                hint = {
                    "local_agent": "worker",
                    "global_agent": "alice.athena.worker",
                    "primary_revision": "a" * 40,
                    "run_id": "run-1",
                    "link_outbox_agent_name": "alice.athena.worker",
                }
                publication_doorbell.ring_publication_doorbell("proj", hint)
                monkeypatch.setattr(
                    job_drain,
                    "resolve_machine_artifact_link_store",
                    lambda *_a, **_k: object(),
                )
    
                def drain_links(**_kwargs):
                    raise RuntimeError("link store unavailable")
    
                monkeypatch.setattr(job_drain, "drain_artifact_link_outbox", drain_links)
            elif scenario == "referenced_by":
                monkeypatch.setattr(job_shared, "active_agent_publications", lambda _k: ())
    
                def refby_items(_key, **_kwargs):
                    return [object()]
    
                monkeypatch.setattr(job_shared, "list_referenced_by_requests", refby_items)
                import sase.agents_sync.referenced_by_publication as refby_pub
    
                def drain_refby(_target, **_kwargs):
                    raise RuntimeError("boom")
    
                monkeypatch.setattr(refby_pub, "drain_referenced_by_requests", drain_refby)
    
        summaries = []
        for _ in range(3):
            clock[0] += 1.0
            summaries.append(publication_job.run_publication_job(work_budget_seconds=10))
        first_summary, _, summary = summaries
    
        assert summary.errors == 0
>       assert len(summary.standing_report) == 1
E       AssertionError: assert 0 == 1
E        +  where 0 = len([])
E        +    where [] = PublicationJobSummary(projects=1, hood_drained=0, link_drained=0, referenced_by_drained=0, active_remaining=1, parked=...t_outcome': 'standing_backoff', 'standing_open': 0, 'standing_signatures': [], 'standing_next_attempt_at': 1000061.0}}).standing_report

tests/agents_sync/test_publication_standing.py:509: AssertionError
_ test_each_failure_kind_opens_its_own_standing_alert[artifact_link-artifact_link_error-link_error] _
[gw5] linux -- Python 3.14.7 /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/bin/python

tmp_path = PosixPath('/var/tmp/sase-02a72d87/pytest-of-bryan/pytest-3/popen-gw5/test_each_failure_kind_opens_i4')
monkeypatch = <_pytest.monkeypatch.MonkeyPatch object at 0x7f7e8318d630>
scenario = 'artifact_link', expected_kind = 'artifact_link_error'
expected_outcome = 'link_error'

    @pytest.mark.parametrize(
        ("scenario", "expected_kind", "expected_outcome"),
        [
            ("selection_error", "selection_error", "idle"),
            ("target_unavailable", "target_unavailable", "target_unavailable"),
            ("drain_timeout", "drain_timeout", "repository_error"),
            ("drain_error", "drain_error", "error"),
            ("charged_item", "charged_item_error", "hood_error"),
            ("artifact_link", "artifact_link_error", "link_error"),
            ("referenced_by", "referenced_by_error", "referenced_by_error"),
            ("heartbeat_write", "heartbeat_write", "idle"),
        ],
    )
    def test_each_failure_kind_opens_its_own_standing_alert(
        tmp_path: Path,
        monkeypatch: pytest.MonkeyPatch,
        scenario: str,
        expected_kind: str,
        expected_outcome: str,
    ) -> None:
        redirect_sase_home(monkeypatch, tmp_path / ".sase")
        clock = _freeze_clock(monkeypatch)
        monkeypatch.setattr(
            job_run,
            "ring_publication_doorbell",
            lambda key, _hint=None: None,
        )
    
        if scenario == "selection_error":
            _selection_job(
                monkeypatch, SyncOutcome("proj", "Project", error="selection boom")
            )
        elif scenario == "target_unavailable":
            monkeypatch.setattr(
                job_run,
                "list_project_records",
                lambda *_a, **_k: [
                    SimpleNamespace(
                        project_name="proj", workspace_dir="/tmp/proj", is_project=True
                    )
                ],
            )
            monkeypatch.setattr(
                job_run,
                "resolve_sync_targets",
                lambda _keys: SimpleNamespace(
                    targets=(),
                    outcomes=(
                        SyncOutcome(
                            "proj",
                            "Project",
                            skip_reason="agents sidecar is disabled",
                        ),
                    ),
                ),
            )
            item = publication_item("alice.athena.worker", "a" * 40, created_at=1)
            monkeypatch.setattr(job_shared, "active_agent_publications", lambda _k: (item,))
            monkeypatch.setattr(
                job_shared, "list_referenced_by_requests", lambda *_a, **_k: ()
            )
        elif scenario == "heartbeat_write":
            target = publication_target(tmp_path)
            configure_single_project_job(monkeypatch, target)
            monkeypatch.setattr(job_shared, "active_agent_publications", lambda _k: ())
            monkeypatch.setattr(
                job_shared, "list_referenced_by_requests", lambda *_a, **_k: ()
            )
            monkeypatch.setattr(
                job_run,
                "write_publication_heartbeat",
                lambda _stats: (_ for _ in ()).throw(RuntimeError("disk full")),
            )
        else:
            item = publication_item("alice.athena.worker", "a" * 40, created_at=1)
            target = publication_target(tmp_path)
            configure_single_project_job(monkeypatch, target)
            monkeypatch.setattr(job_shared, "active_agent_publications", lambda _k: (item,))
            monkeypatch.setattr(
                job_shared, "list_referenced_by_requests", lambda *_a, **_k: ()
            )
            if scenario == "drain_timeout":
    
                def drain(_key, _selected, **_kwargs):
                    return CommitPublicationOutcome(
                        error="agent-hood publication did not complete within 120s",
                        failure_scope="repository",
                    )
    
                monkeypatch.setattr(
                    publication_queue, "drain_selected_agent_publications", drain
                )
            elif scenario == "drain_error":
    
                def drain(_key, _selected, **_kwargs):
                    raise RuntimeError("git push failed: boom")
    
                monkeypatch.setattr(
                    publication_queue, "drain_selected_agent_publications", drain
                )
            elif scenario == "charged_item":
    
                def drain(_key, _selected, **_kwargs):
                    return CommitPublicationOutcome(error="withheld row failed")
    
                monkeypatch.setattr(
                    publication_queue, "drain_selected_agent_publications", drain
                )
            elif scenario == "artifact_link":
                monkeypatch.setattr(job_shared, "active_agent_publications", lambda _k: ())
                hint = {
                    "local_agent": "worker",
                    "global_agent": "alice.athena.worker",
                    "primary_revision": "a" * 40,
                    "run_id": "run-1",
                    "link_outbox_agent_name": "alice.athena.worker",
                }
                publication_doorbell.ring_publication_doorbell("proj", hint)
                monkeypatch.setattr(
                    job_drain,
                    "resolve_machine_artifact_link_store",
                    lambda *_a, **_k: object(),
                )
    
                def drain_links(**_kwargs):
                    raise RuntimeError("link store unavailable")
    
                monkeypatch.setattr(job_drain, "drain_artifact_link_outbox", drain_links)
            elif scenario == "referenced_by":
                monkeypatch.setattr(job_shared, "active_agent_publications", lambda _k: ())
    
                def refby_items(_key, **_kwargs):
                    return [object()]
    
                monkeypatch.setattr(job_shared, "list_referenced_by_requests", refby_items)
                import sase.agents_sync.referenced_by_publication as refby_pub
    
                def drain_refby(_target, **_kwargs):
                    raise RuntimeError("boom")
    
                monkeypatch.setattr(refby_pub, "drain_referenced_by_requests", drain_refby)
    
        summaries = []
        for _ in range(3):
            clock[0] += 1.0
            summaries.append(publication_job.run_publication_job(work_budget_seconds=10))
        first_summary, _, summary = summaries
    
        assert summary.errors == 0
>       assert len(summary.standing_report) == 1
E       AssertionError: assert 0 == 1
E        +  where 0 = len([])
E        +    where [] = PublicationJobSummary(projects=1, hood_drained=0, link_drained=0, referenced_by_drained=0, active_remaining=0, parked=...t_outcome': 'standing_backoff', 'standing_open': 0, 'standing_signatures': [], 'standing_next_attempt_at': 1000061.0}}).standing_report

tests/agents_sync/test_publication_standing.py:509: AssertionError
_ test_each_failure_kind_opens_its_own_standing_alert[referenced_by-referenced_by_error-referenced_by_error] _
[gw5] linux -- Python 3.14.7 /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/bin/python

tmp_path = PosixPath('/var/tmp/sase-02a72d87/pytest-of-bryan/pytest-3/popen-gw5/test_each_failure_kind_opens_i5')
monkeypatch = <_pytest.monkeypatch.MonkeyPatch object at 0x7f7e8318f460>
scenario = 'referenced_by', expected_kind = 'referenced_by_error'
expected_outcome = 'referenced_by_error'

    @pytest.mark.parametrize(
        ("scenario", "expected_kind", "expected_outcome"),
        [
            ("selection_error", "selection_error", "idle"),
            ("target_unavailable", "target_unavailable", "target_unavailable"),
            ("drain_timeout", "drain_timeout", "repository_error"),
            ("drain_error", "drain_error", "error"),
            ("charged_item", "charged_item_error", "hood_error"),
            ("artifact_link", "artifact_link_error", "link_error"),
            ("referenced_by", "referenced_by_error", "referenced_by_error"),
            ("heartbeat_write", "heartbeat_write", "idle"),
        ],
    )
    def test_each_failure_kind_opens_its_own_standing_alert(
        tmp_path: Path,
        monkeypatch: pytest.MonkeyPatch,
        scenario: str,
        expected_kind: str,
        expected_outcome: str,
    ) -> None:
        redirect_sase_home(monkeypatch, tmp_path / ".sase")
        clock = _freeze_clock(monkeypatch)
        monkeypatch.setattr(
            job_run,
            "ring_publication_doorbell",
            lambda key, _hint=None: None,
        )
    
        if scenario == "selection_error":
            _selection_job(
                monkeypatch, SyncOutcome("proj", "Project", error="selection boom")
            )
        elif scenario == "target_unavailable":
            monkeypatch.setattr(
                job_run,
                "list_project_records",
                lambda *_a, **_k: [
                    SimpleNamespace(
                        project_name="proj", workspace_dir="/tmp/proj", is_project=True
                    )
                ],
            )
            monkeypatch.setattr(
                job_run,
                "resolve_sync_targets",
                lambda _keys: SimpleNamespace(
                    targets=(),
                    outcomes=(
                        SyncOutcome(
                            "proj",
                            "Project",
                            skip_reason="agents sidecar is disabled",
                        ),
                    ),
                ),
            )
            item = publication_item("alice.athena.worker", "a" * 40, created_at=1)
            monkeypatch.setattr(job_shared, "active_agent_publications", lambda _k: (item,))
            monkeypatch.setattr(
                job_shared, "list_referenced_by_requests", lambda *_a, **_k: ()
            )
        elif scenario == "heartbeat_write":
            target = publication_target(tmp_path)
            configure_single_project_job(monkeypatch, target)
            monkeypatch.setattr(job_shared, "active_agent_publications", lambda _k: ())
            monkeypatch.setattr(
                job_shared, "list_referenced_by_requests", lambda *_a, **_k: ()
            )
            monkeypatch.setattr(
                job_run,
                "write_publication_heartbeat",
                lambda _stats: (_ for _ in ()).throw(RuntimeError("disk full")),
            )
        else:
            item = publication_item("alice.athena.worker", "a" * 40, created_at=1)
            target = publication_target(tmp_path)
            configure_single_project_job(monkeypatch, target)
            monkeypatch.setattr(job_shared, "active_agent_publications", lambda _k: (item,))
            monkeypatch.setattr(
                job_shared, "list_referenced_by_requests", lambda *_a, **_k: ()
            )
            if scenario == "drain_timeout":
    
                def drain(_key, _selected, **_kwargs):
                    return CommitPublicationOutcome(
                        error="agent-hood publication did not complete within 120s",
                        failure_scope="repository",
                    )
    
                monkeypatch.setattr(
                    publication_queue, "drain_selected_agent_publications", drain
                )
            elif scenario == "drain_error":
    
                def drain(_key, _selected, **_kwargs):
                    raise RuntimeError("git push failed: boom")
    
                monkeypatch.setattr(
                    publication_queue, "drain_selected_agent_publications", drain
                )
            elif scenario == "charged_item":
    
                def drain(_key, _selected, **_kwargs):
                    return CommitPublicationOutcome(error="withheld row failed")
    
                monkeypatch.setattr(
                    publication_queue, "drain_selected_agent_publications", drain
                )
            elif scenario == "artifact_link":
                monkeypatch.setattr(job_shared, "active_agent_publications", lambda _k: ())
                hint = {
                    "local_agent": "worker",
                    "global_agent": "alice.athena.worker",
                    "primary_revision": "a" * 40,
                    "run_id": "run-1",
                    "link_outbox_agent_name": "alice.athena.worker",
                }
                publication_doorbell.ring_publication_doorbell("proj", hint)
                monkeypatch.setattr(
                    job_drain,
                    "resolve_machine_artifact_link_store",
                    lambda *_a, **_k: object(),
                )
    
                def drain_links(**_kwargs):
                    raise RuntimeError("link store unavailable")
    
                monkeypatch.setattr(job_drain, "drain_artifact_link_outbox", drain_links)
            elif scenario == "referenced_by":
                monkeypatch.setattr(job_shared, "active_agent_publications", lambda _k: ())
    
                def refby_items(_key, **_kwargs):
                    return [object()]
    
                monkeypatch.setattr(job_shared, "list_referenced_by_requests", refby_items)
                import sase.agents_sync.referenced_by_publication as refby_pub
    
                def drain_refby(_target, **_kwargs):
                    raise RuntimeError("boom")
    
                monkeypatch.setattr(refby_pub, "drain_referenced_by_requests", drain_refby)
    
        summaries = []
        for _ in range(3):
            clock[0] += 1.0
            summaries.append(publication_job.run_publication_job(work_budget_seconds=10))
        first_summary, _, summary = summaries
    
        assert summary.errors == 0
>       assert len(summary.standing_report) == 1
E       AssertionError: assert 0 == 1
E        +  where 0 = len([])
E        +    where [] = PublicationJobSummary(projects=1, hood_drained=0, link_drained=0, referenced_by_drained=0, active_remaining=0, parked=...t_outcome': 'standing_backoff', 'standing_open': 0, 'standing_signatures': [], 'standing_next_attempt_at': 1000061.0}}).standing_report

tests/agents_sync/test_publication_standing.py:509: AssertionError
_______________ test_contract_manifest_matches_marker_selection ________________
[gw9] linux -- Python 3.14.7 /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/bin/python

    def test_contract_manifest_matches_marker_selection() -> None:
        tool = _load_refresh_tool()
    
>       current = tool.collect_contract_files()
                  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

tests/test_contract_manifest.py:469: 
_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ 

python = '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/bin/python'

    def collect_contract_files(python: str = sys.executable) -> list[str]:
        """Return the sorted, deduplicated test files ``-m contract`` selects."""
        proc = subprocess.run(
            [python, "-m", "pytest", "-m", "contract", "--collect-only", "-q"],
            cwd=REPO_ROOT,
            capture_output=True,
            text=True,
            env=_nested_pytest_env(),
            check=False,
        )
        if proc.returncode not in (0, _NO_TESTS_COLLECTED_EXIT_CODE):
            sys.stderr.write(proc.stdout)
            sys.stderr.write(proc.stderr)
>           raise RuntimeError(
                f"pytest -m contract --collect-only failed (exit {proc.returncode})"
            )
E           RuntimeError: pytest -m contract --collect-only failed (exit 2)

tools/refresh_contract_manifest:48: RuntimeError
----------------------------- Captured stderr call -----------------------------
tests/ace/tui/test_visual_fixture_host_paths.py::test_visual_fixtures_embed_no_host_home_paths
tests/instructions/test_sase_bundle_size_gate.py::test_sase_root_bundle_fits_every_capped_provider_without_compaction
tests/test_agent_session_terminology.py::test_current_source_avoids_agent_family_identifiers
tests/test_agent_session_terminology.py::test_current_docs_skills_and_memory_avoid_stale_family_phrases
tests/test_agent_stop_hook_config.py::test_repo_local_agent_config_does_not_reference_sase_stop_hooks
tests/test_agent_tribe_terminology.py::test_current_source_avoids_agent_tag_identifiers
tests/test_agent_tribe_terminology.py::test_current_documentation_avoids_stale_agent_tribe_phrases
tests/test_check_sase_core_rs_bindings_tool.py::test_scan_resolves_every_call_site_statically
tests/test_check_sase_core_rs_bindings_tool.py::test_scan_finds_direct_and_forwarded_binding_names
tests/test_check_sase_core_rs_bindings_tool.py::test_scan_finds_artifact_context_query_bindings
tests/test_check_sase_core_rs_bindings_tool.py::test_required_bindings_include_pre_facade_contracts
tests/test_check_sase_core_rs_bindings_tool.py::test_list_includes_required_feature_flag_state_bindings
tests/test_check_sase_core_rs_bindings_tool.py::test_dev_extension_exposes_every_collected_name
tests/test_check_sase_core_rs_bindings_tool.py::test_scan_flags_unresolvable_binding_names
tests/test_check_sase_core_rs_bindings_tool.py::test_missing_binding_prints_the_remedy_when_given_one
tests/test_check_sase_core_rs_bindings_tool.py::test_missing_binding_omits_remedy_line_when_not_given
tests/test_check_sase_core_rs_bindings_tool.py::test_scan_resolves_one_level_forwarders
tests/test_ci_bootstrap_sidecars_tool.py::test_repo_project_config_drives_the_plan
tests/test_ci_bootstrap_sidecars_tool.py::test_hidden_disabled_and_unknown_sidecars_are_skipped
tests/test_ci_bootstrap_sidecars_tool.py::test_explicit_repo_overrides_the_derived_slug
tests/test_ci_bootstrap_sidecars_tool.py::test_missing_repos_section_yields_no_sidecars
tests/test_ci_bootstrap_sidecars_tool.py::test_repo_slug_requires_owner_and_name
tests/test_ci_bootstrap_sidecars_tool.py::test_store_record_shape_is_locked
tests/test_ci_bootstrap_sidecars_tool.py::test_store_record_without_beads_stays_on_schema_version_2
tests/test_ci_bootstrap_sidecars_tool.py::test_store_record_is_accepted_by_sase
tests/test_ci_bootstrap_sidecars_tool.py::test_store_record_requires_plans_and_research
tests/test_ci_bootstrap_sidecars_tool.py::test_write_store_record_creates_the_dot_sase_directory
tests/test_ci_bootstrap_sidecars_tool.py::test_clone_retries_then_strips_the_token_from_the_remote
tests/test_ci_bootstrap_sidecars_tool.py::test_clone_failure_names_the_repository
tests/test_ci_bootstrap_sidecars_tool.py::test_clone_reuses_an_existing_checkout
tests/test_ci_bootstrap_sidecars_tool.py::test_resolve_token_prefers_the_release_token
tests/test_ci_bootstrap_sidecars_tool.py::test_dry_run_prints_the_record_without_cloning
tests/test_ci_bootstrap_sidecars_tool.py::test_main_reports_a_missing_config
tests/test_ci_bootstrap_sidecars_tool.py::test_bucketed_sidecar_config_drives_the_plan
tests/test_ci_bootstrap_sidecars_tool.py::test_non_mapping_sidecar_buckets_yield_no_sidecars
tests/test_commit_type_tag_contract.py::test_every_commit_creating_call_site_is_tagged_or_allowlisted
tests/test_commit_type_tag_contract.py::test_allowlist_entries_are_all_still_present
tests/test_config_schema.py::test_bundled_config_has_no_duplicate_keys[src/sase/config/sase.schema.json]
tests/test_config_schema.py::test_bundled_config_has_no_duplicate_keys[src/sase/default_config.yml]
tests/test_config_schema.py::test_config_schema_resolves_inside_sase_package
tests/test_config_schema.py::test_default_config_matches_public_schema
tests/test_config_schema.py::test_config_schema_accepts_pager_syntax_auto_and_never
tests/test_config_schema.py::test_config_schema_rejects_unknown_pager_syntax
tests/test_config_schema.py::test_config_schema_allows_base_config_without_identity
tests/test_config_schema.py::test_config_schema_accepts_dispatch_federation_contract
tests/test_config_schema.py::test_config_schema_validates_nested_owner_and_legacy_machine_name
tests/test_config_schema.py::test_config_schema_rejects_retired_memory_glossary
tests/test_config_schema.py::test_config_schema_accepts_both_finalizer_refusal_policies
tests/test_config_schema.py::test_config_schema_validates_dispatch_machine_records
tests/test_config_schema.py::test_config_schema_accepts_usage_limit_honor_usage_windows
tests/test_config_schema.py::test_config_schema_rejects_non_boolean_honor_usage_windows
tests/test_config_schema.py::test_config_schema_accepts_service_procs_and_ace_procs_default_query
tests/test_config_schema.py::test_config_schema_rejects_service_proc_oneshot_mode_and_unknown_fields
tests/test_config_schema_ace.py::test_prompt_completion_history_word_count_default_contract
tests/test_config_schema_ace.py::test_prompt_completion_artifact_menu_default_contract
tests/test_config_schema_ace.py::test_prompt_completion_jinja_menu_default_contract
tests/test_config_schema_ace.py::test_prompt_completion_placeholder_ranking_schema_contract
tests/test_config_schema_ace.py::test_prompt_completion_word_min_length_schema_contract
tests/test_config_schema_ace.py::test_config_schema_validates_ace_prompt_spellcheck_settings
tests/test_config_schema_ace.py::test_config_schema_validates_ace_prompt_submission_settings
tests/test_config_schema_ace.py::test_config_schema_validates_ace_current_project_settings
tests/test_config_schema_ace.py::test_config_schema_validates_ace_artifacts_relations_expanded
tests/test_config_schema_ace.py::test_config_schema_accepts_ace_page_size
tests/test_config_schema_ace.py::test_config_schema_rejects_invalid_ace_page_size[0]
tests/test_config_schema_ace.py::test_config_schema_rejects_invalid_ace_page_size[-1]
tests/test_config_schema_ace.py::test_config_schema_rejects_invalid_ace_page_size[True]
tests/test_config_schema_ace.py::test_config_schema_rejects_invalid_ace_page_size[3.5]
tests/test_config_schema_ace.py::test_config_schema_rejects_invalid_ace_page_size[100]
tests/test_config_schema_ace.py::test_bundled_default_ace_page_size_is_100
tests/test_config_schema_ace.py::test_config_schema_accepts_ace_prompt_stash_trash_limit
tests/test_config_schema_ace.py::test_config_schema_rejects_invalid_ace_prompt_stash_trash_limit[-1]
tests/test_config_schema_ace.py::test_config_schema_rejects_invalid_ace_prompt_stash_trash_limit[True]
tests/test_config_schema_ace.py::test_config_schema_rejects_invalid_ace_prompt_stash_trash_limit[3.5]
tests/test_config_schema_ace.py::test_config_schema_rejects_invalid_ace_prompt_stash_trash_limit[20]
tests/test_config_schema_ace.py::test_bundled_default_ace_prompt_stash_trash_limit_is_100
tests/test_config_schema_ace.py::test_prompt_completion_next_word_default_contract
tests/test_config_schema_beads.py::test_config_schema_accepts_positive_big_epic_phase_threshold
tests/test_config_schema_beads.py::test_config_schema_rejects_invalid_big_epic_phase_threshold[0]
tests/test_config_schema_beads.py::test_config_schema_rejects_invalid_big_epic_phase_threshold[-1]
tests/test_config_schema_beads.py::test_config_schema_rejects_invalid_big_epic_phase_threshold[True]
tests/test_config_schema_beads.py::test_config_schema_rejects_invalid_big_epic_phase_threshold[5]
tests/test_config_schema_beads.py::test_config_schema_accepts_task_triage_field_at_its_floor_and_above[min_plus_ones-0]
tests/test_config_schema_beads.py::test_config_schema_accepts_task_triage_field_at_its_floor_and_above[stale_after_days-1]
tests/test_config_schema_beads.py::test_config_schema_accepts_task_triage_field_at_its_floor_and_above[stale_cleanup_min_beads-1]
tests/test_config_schema_beads.py::test_config_schema_rejects_invalid_task_triage_field[below_floor-min_plus_ones-0]
tests/test_config_schema_beads.py::test_config_schema_rejects_invalid_task_triage_field[below_floor-stale_after_days-1]
tests/test_config_schema_beads.py::test_config_schema_rejects_invalid_task_triage_field[below_floor-stale_cleanup_min_beads-1]
tests/test_config_schema_beads.py::test_config_schema_rejects_invalid_task_triage_field[bool-min_plus_ones-0]
tests/test_config_schema_beads.py::test_config_schema_rejects_invalid_task_triage_field[bool-stale_after_days-1]
tests/test_config_schema_beads.py::test_config_schema_rejects_invalid_task_triage_field[bool-stale_cleanup_min_beads-1]
tests/test_config_schema_beads.py::test_config_schema_rejects_invalid_task_triage_field[string-min_plus_ones-0]
tests/test_config_schema_beads.py::test_config_schema_rejects_invalid_task_triage_field[string-stale_after_days-1]
tests/test_config_schema_beads.py::test_config_schema_rejects_invalid_task_triage_field[string-stale_cleanup_min_beads-1]
tests/test_config_schema_beads.py::test_config_schema_rejects_unknown_task_triage_key
tests/test_config_schema_beads.py::test_task_triage_schema_defaults_match_default_config_and_constants
tests/test_config_schema_extensions.py::test_config_schema_validates_artifact_refs_file_roots
tests/test_config_schema_extensions.py::test_config_schema_accepts_ace_artifacts_pane_descriptions
tests/test_config_schema_extensions.py::test_config_schema_rejects_invalid_ace_artifacts_pane_descriptions[artifacts0]
tests/test_config_schema_extensions.py::test_config_schema_rejects_invalid_ace_artifacts_pane_descriptions[artifacts1]
tests/test_config_schema_extensions.py::test_config_schema_rejects_invalid_ace_artifacts_pane_descriptions[artifacts2]
tests/test_config_schema_extensions.py::test_config_schema_rejects_invalid_ace_artifacts_pane_descriptions[artifacts3]
tests/test_config_schema_extensions.py::test_config_schema_accepts_sidecar_ref_pane_declaration
tests/test_config_schema_extensions.py::test_config_schema_rejects_invalid_sidecar_ref_pane_declaration
tests/test_config_schema_extensions.py::test_config_schema_accepts_file_hooks
tests/test_config_schema_extensions.py::test_config_schema_rejects_invalid_file_hooks[hook0]
tests/test_config_schema_extensions.py::test_config_schema_rejects_invalid_file_hooks[hook1]
tests/test_config_schema_extensions.py::test_config_schema_rejects_invalid_file_hooks[hook2]
tests/test_config_schema_extensions.py::test_config_schema_rejects_invalid_file_hooks[hook3]
tests/test_config_schema_extensions.py::test_config_schema_rejects_invalid_file_hooks[hook4]
tests/test_config_schema_extensions.py::test_config_schema_rejects_invalid_file_hooks[hook5]
tests/test_config_schema_extensions.py::test_config_schema_rejects_invalid_file_hooks[hook6]
tests/test_config_schema_extensions.py::test_config_schema_rejects_invalid_file_hooks[hook7]
tests/test_config_schema_extensions.py::test_config_schema_rejects_invalid_file_hooks[hook8]
tests/test_config_schema_extensions.py::test_config_schema_rejects_invalid_file_hooks[hook9]
tests/test_config_schema_extensions.py::test_config_schema_rejects_invalid_file_hooks[hook10]
tests/test_config_schema_extensions.py::test_config_schema_rejects_invalid_file_hooks[hook11]
tests/test_config_schema_extensions.py::test_config_schema_rejects_invalid_file_hooks[hook12]
tests/test_config_schema_extensions.py::test_config_schema_rejects_invalid_file_hooks[hook13]
tests/test_config_schema_extensions.py::test_config_schema_rejects_invalid_file_hooks[hook14]
tests/test_config_schema_extensions.py::test_config_schema_rejects_invalid_file_hooks[hook15]
tests/test_config_schema_extensions.py::test_config_schema_rejects_invalid_file_hooks[hook16]
tests/test_config_schema_extensions.py::test_config_schema_rejects_invalid_file_hooks[hook17]
tests/test_config_schema_extensions.py::test_config_schema_rejects_invalid_file_hooks[hook18]
tests/test_config_schema_extensions.py::test_config_schema_rejects_invalid_file_hooks[hook19]
tests/test_config_schema_extensions.py::test_config_schema_rejects_invalid_file_hooks[hook20]
tests/test_config_schema_extensions.py::test_config_schema_accepts_plugins_required
tests/test_config_schema_extensions.py::test_config_schema_rejects_invalid_plugins_required[payload0]
tests/test_config_schema_extensions.py::test_config_schema_rejects_invalid_plugins_required[payload1]
tests/test_config_schema_extensions.py::test_config_schema_rejects_invalid_plugins_required[payload2]
tests/test_config_schema_extensions.py::test_config_schema_rejects_invalid_plugins_required[payload3]
tests/test_config_schema_extensions.py::test_config_schema_rejects_invalid_plugins_required[payload4]
tests/test_config_schema_extensions.py::test_config_schema_accepts_disk_pressure_thresholds
tests/test_config_schema_extensions.py::test_config_schema_accepts_proc_runtime_retention_settings
tests/test_config_schema_extensions.py::test_config_schema_rejects_invalid_proc_runtime_retention[payload0]
tests/test_config_schema_extensions.py::test_config_schema_rejects_invalid_proc_runtime_retention[payload1]
tests/test_config_schema_extensions.py::test_config_schema_rejects_invalid_proc_runtime_retention[payload2]
tests/test_config_schema_extensions.py::test_config_schema_rejects_invalid_disk_pressure[payload0]
tests/test_config_schema_extensions.py::test_config_schema_rejects_invalid_disk_pressure[payload1]
tests/test_config_schema_extensions.py::test_config_schema_rejects_invalid_disk_pressure[payload2]
tests/test_config_schema_extensions.py::test_config_schema_rejects_invalid_disk_pressure[payload3]
tests/test_config_schema_extensions.py::test_config_schema_rejects_invalid_disk_pressure[payload4]
tests/test_config_schema_gate_turn.py::test_config_schema_accepts_gate_turn_reclaim_grace_seconds
tests/test_config_schema_gate_turn.py::test_config_schema_rejects_invalid_gate_turn_reclaim_grace_seconds[-1]
tests/test_config_schema_gate_turn.py::test_config_schema_rejects_invalid_gate_turn_reclaim_grace_seconds[True]
tests/test_config_schema_gate_turn.py::test_config_schema_rejects_invalid_gate_turn_reclaim_grace_seconds[3600]
tests/test_config_schema_gate_turn.py::test_gate_turn_schema_default_matches_default_config_and_constant
tests/test_config_schema_keymaps.py::test_config_schema_accepts_scoped_statistics_keymaps
tests/test_config_schema_keymaps.py::test_config_schema_rejects_invalid_scoped_statistics_keymaps[statistics0]
tests/test_config_schema_keymaps.py::test_config_schema_rejects_invalid_scoped_statistics_keymaps[statistics1]
tests/test_config_schema_keymaps.py::test_config_schema_accepts_scoped_gate_keymaps
tests/test_config_schema_keymaps.py::test_config_schema_accepts_deprecated_activate_control_alias
tests/test_config_schema_keymaps.py::test_config_schema_rejects_invalid_scoped_gate_keymaps[gate0]
tests/test_config_schema_keymaps.py::test_config_schema_rejects_invalid_scoped_gate_keymaps[gate1]
tests/test_config_schema_keymaps.py::test_config_schema_accepts_legacy_glossary_keymaps
tests/test_config_schema_keymaps.py::test_config_schema_accepts_scoped_memory_keymaps
tests/test_config_schema_keymaps.py::test_config_schema_rejects_invalid_scoped_memory_keymaps[memory0]
tests/test_config_schema_keymaps.py::test_config_schema_rejects_invalid_scoped_memory_keymaps[memory1]
tests/test_config_schema_keymaps.py::test_config_schema_accepts_scoped_snippets_keymaps
tests/test_config_schema_keymaps.py::test_config_schema_rejects_invalid_scoped_snippets_keymaps[snippets0]
tests/test_config_schema_keymaps.py::test_config_schema_rejects_invalid_scoped_snippets_keymaps[snippets1]
tests/test_config_schema_keymaps.py::test_config_schema_accepts_scoped_machines_keymaps
tests/test_config_schema_keymaps.py::test_config_schema_rejects_invalid_scoped_machines_keymaps[machines0]
tests/test_config_schema_keymaps.py::test_config_schema_rejects_invalid_scoped_machines_keymaps[machines1]
tests/test_config_schema_runtime_limits.py::test_config_schema_accepts_max_running_agents
tests/test_config_schema_runtime_limits.py::test_config_schema_rejects_max_running_agents_below_minimum
tests/test_config_schema_runtime_limits.py::test_configured_max_running_agents_reads_merged_config
tests/test_config_schema_runtime_limits.py::test_configured_max_running_agents_falls_back_to_package_default[None]
tests/test_config_schema_runtime_limits.py::test_configured_max_running_agents_falls_back_to_package_default[0]
tests/test_config_schema_runtime_limits.py::test_configured_max_running_agents_falls_back_to_package_default[-1]
tests/test_config_schema_runtime_limits.py::test_configured_max_running_agents_falls_back_to_package_default[True]
tests/test_config_schema_runtime_limits.py::test_configured_max_running_agents_falls_back_to_package_default[7]
tests/test_config_schema_runtime_limits.py::test_config_schema_accepts_max_agent_pipe_chain
tests/test_config_schema_runtime_limits.py::test_config_schema_rejects_max_agent_pipe_chain_below_minimum
tests/test_config_schema_runtime_limits.py::test_max_agent_pipe_chain_reads_merged_config
tests/test_config_schema_runtime_limits.py::test_max_agent_pipe_chain_falls_back_to_package_default[None]
tests/test_config_schema_runtime_limits.py::test_max_agent_pipe_chain_falls_back_to_package_default[0]
tests/test_config_schema_runtime_limits.py::test_max_agent_pipe_chain_falls_back_to_package_default[-1]
tests/test_config_schema_runtime_limits.py::test_max_agent_pipe_chain_falls_back_to_package_default[True]
tests/test_config_schema_runtime_limits.py::test_max_agent_pipe_chain_falls_back_to_package_default[8]
tests/test_config_schema_runtime_limits.py::test_config_schema_validates_runner_slot_deference
tests/test_config_schema_runtime_limits.py::test_runner_slot_deference_accessors_read_merged_config
tests/test_config_schema_runtime_limits.py::test_runner_slot_deference_accessors_fall_back_for_invalid_values[config0-3-60]
tests/test_config_schema_runtime_limits.py::test_runner_slot_deference_accessors_fall_back_for_invalid_values[config1-3-60]
tests/test_config_schema_runtime_limits.py::test_runner_slot_deference_accessors_fall_back_for_invalid_values[config2-3-60]
tests/test_config_schema_runtime_limits.py::test_runner_slot_deference_accessors_fall_back_for_invalid_values[config3-3-60]
tests/test_config_schema_runtime_limits.py::test_runner_slot_deference_accessors_fall_back_for_invalid_values[config4-3-60]
tests/test_config_schema_runtime_limits.py::test_runner_slot_deference_accessors_fall_back_for_invalid_values[config5-3-60]
tests/test_config_schema_runtime_limits.py::test_runner_slot_deference_accessors_do_not_propagate_config_errors
tests/test_core_finalizer_facade.py::test_finalizer_facade_resolves_plan_and_validates_submission
tests/test_core_finalizer_facade.py::test_finalizer_facade_aggregates_instance_outcomes
tests/test_core_finalizer_facade.py::test_finalizer_facade_validates_assigned_bead_binding
tests/test_core_finalizer_facade.py::test_finalizer_facade_round_trips_deferred_instance_result
tests/test_core_finalizer_facade.py::test_finalizer_facade_all_skipped_and_all_failed_aggregation
tests/test_core_finalizer_facade.py::test_assigned_bead_wire_round_trips_and_is_omitted_when_absent
tests/test_core_finalizer_facade.py::test_finalizer_facade_selects_remaining_commit_obligations
tests/test_core_finalizer_facade.py::test_finalizer_facade_rejects_repair_handoff_identity_mismatch
tests/test_core_finalizer_facade.py::test_finalizer_facade_assesses_repository_landing_proof
tests/test_demo_media_postprocessor.py::test_loads_valid_absolute_cues
tests/test_demo_media_postprocessor.py::test_rejects_invalid_cues[  - at: 2.0s\n    until: 4.0s\n    text: First\n  - at: 3.5s\n    until: 5.0s\n    text: Overlap\n-previous cue ends]
tests/test_demo_media_postprocessor.py::test_rejects_invalid_cues[  - at: 2.0s\n    until: 17.0s\n    text: Too late\n-exceeds media duration]
tests/test_demo_media_postprocessor.py::test_rejects_invalid_cues[  - at: 2.0s\n    until: 4.0s\n    text: "  "\n-text must be non-empty]
tests/test_demo_media_postprocessor.py::test_rejects_invalid_cues[  - at: 4.0s\n    until: 4.0s\n    text: No duration\n-until must be later]
tests/test_demo_media_postprocessor.py::test_rejects_unknown_schema_version
tests/test_demo_media_postprocessor.py::test_rejects_non_finite_timestamp
tests/test_demo_media_postprocessor.py::test_renders_ass_styles_fades_and_escaped_text
tests/test_demo_media_postprocessor.py::test_probe_uses_measured_average_fps
tests/test_demo_media_postprocessor.py::test_probe_falls_back_to_rendered_fps
tests/test_demo_media_postprocessor.py::test_gif_filter_uses_measured_fps_and_optimized_settings
tests/test_demo_media_postprocessor.py::test_font_check_rejects_fontconfig_substitution
tests/test_exercise_release.py::test_full_wheel_leg_is_green
tests/test_exercise_release.py::test_sdist_leg_skips_upgrade
tests/test_exercise_release.py::test_first_failure_stops_the_leg
tests/test_exercise_release.py::test_core_pin_mismatch_is_red
tests/test_exercise_release.py::test_probe_deletes_the_module_on_macos_only
tests/test_exercise_release.py::test_await_done_times_out_when_missing
tests/test_exercise_release.py::test_session_env_is_scrubbed
tests/test_exercise_release.py::test_owner_identity_is_seeded
tests/test_exercise_release.py::test_merge_all_green
tests/test_exercise_release.py::test_merge_probe_case_reports_exercise_red_macos
tests/test_exercise_release.py::test_merge_missing_leg_is_red
tests/test_exercise_release.py::test_merge_linux_failure_names_linux
tests/test_exercise_release.py::test_merge_unreadable_leg_is_red
tests/test_exercise_release.py::test_previous_candidates_newest_first_at_or_below
tests/test_exercise_release.py::test_previous_version_picks_first_resolving_candidate
tests/test_exercise_release.py::test_previous_version_skips_unresolvable_candidate
tests/test_exercise_release.py::test_previous_version_stops_on_non_resolution_errors[error: The interpreter is externally-managed-environment]
tests/test_exercise_release.py::test_previous_version_stops_on_non_resolution_errors[error: No interpreter found for Python 3.12]
tests/test_exercise_release.py::test_previous_version_stops_on_non_resolution_errors[error: Failed to fetch sase: Network is unreachable]
tests/test_exercise_release.py::test_previous_version_stops_when_venv_fails
tests/test_exercise_release.py::test_previous_version_reports_when_nothing_resolves
tests/test_exercise_release.py::test_previous_version_main_writes_github_output_line
tests/test_exercise_release.py::test_previous_version_main_fails_loudly
tests/test_gemini_active_surface_guard.py::test_gemini_cli_provider_is_not_registered
tests/test_gemini_active_surface_guard.py::test_no_gemini_cli_provider_surface_in_active_tree
tests/test_github_actions_build_core.py::test_published_core_inputs_are_all_optional_with_source_defaults
tests/test_github_actions_build_core.py::test_published_builds_run_while_source_keeps_the_release_please_exclusion
tests/test_github_actions_build_core.py::test_sase_checkout_follows_the_explicit_ref_input
tests/test_github_actions_build_core.py::test_resolve_core_fails_closed_on_bad_inputs
tests/test_github_actions_build_core.py::test_resolve_core_exposes_version_and_probe_outputs
tests/test_github_actions_build_core.py::test_source_steps_are_gated_while_published_skips_maturin
tests/test_github_actions_build_core.py::test_published_mode_downloads_the_sealed_manifest
tests/test_github_actions_build_core.py::test_published_mode_verifies_the_wheel_before_advertising_it
tests/test_github_actions_build_core.py::test_lsp_builds_in_both_modes_without_other_cargo_builds
tests/test_github_actions_build_core.py::test_provenance_records_the_pin_or_the_tag_commit
tests/test_github_actions_build_core.py::test_setup_uv_runs_after_the_sase_core_checkouts_it_caches
tests/test_github_actions_build_core.py::test_setup_uv_runs_before_the_first_uv_use_in_each_mode
tests/test_github_actions_build_core.py::test_artifact_shape_still_matches_what_setup_sase_consumes
tests/test_github_actions_ci_master_gate.py::test_build_core_workflow_is_reusable_only
tests/test_github_actions_ci_master_gate.py::test_build_core_workflow_is_the_only_consumer_of_its_own_artifact_name
tests/test_github_actions_ci_master_gate.py::test_full_ci_triggers_and_calls_the_reusable_ci_workflow
tests/test_github_actions_ci_master_gate.py::test_heavy_lane_jobs_are_defined_once_in_the_reusable_workflow
tests/test_github_actions_ci_master_gate.py::test_named_reusable_calls_cover_callee_scopes
tests/test_github_actions_ci_master_gate.py::test_old_full_yml_fails_the_reusable_permission_contract
tests/test_github_actions_ci_master_gate.py::test_readme_explains_the_three_ci_badges
tests/test_github_actions_ci_master_gate.py::test_reusable_workflow_callers_grant_callee_permissions
tests/test_github_actions_ci_master_gate.py::test_telemetry_lane_jobs_run_just_recipes_against_the_shared_core_artifact
tests/test_github_actions_ci_master_gate.py::test_telemetry_workflow_builds_core_through_the_shared_reusable_workflow
tests/test_github_actions_ci_master_gate.py::test_telemetry_cost_recording_is_uploaded_even_when_the_job_fails
tests/test_github_actions_ci_master_gate.py::test_telemetry_workflow_publishes_contexts_on_master_only_with_headroom
tests/test_github_actions_ci_master_gate.py::test_telemetry_workflow_runs_cost_attribution_with_realistic_timeout
tests/test_github_actions_ci_master_gate.py::test_telemetry_workflow_runs_one_contention_repeat_within_the_same_ceiling
tests/test_github_actions_ci_master_gate.py::test_telemetry_workflow_triggers_on_a_schedule_offset_from_full_ci
tests/test_github_actions_ci_master_gate.py::test_write_permission_covers_read_and_missing_explicit_map_fails
tests/test_github_actions_ci_master_gate.py::test_master_gate_builds_docs_without_core_wheel_dependency
tests/test_github_actions_ci_master_gate.py::test_master_gate_core_wheel_job_resolves_and_caches_by_sha
tests/test_github_actions_ci_master_gate.py::test_master_gate_has_read_only_contents_permission
tests/test_github_actions_ci_master_gate.py::test_master_gate_jobs_stay_within_the_twenty_minute_ceiling
tests/test_github_actions_ci_master_gate.py::test_master_gate_lint_job_matches_ci_lint_steps_byte_for_byte
tests/test_github_actions_ci_master_gate.py::test_master_gate_never_cancels_a_running_sha
tests/test_github_actions_ci_master_gate.py::test_master_gate_never_runs_screenshot_maintenance
tests/test_github_actions_ci_master_gate.py::test_master_gate_shard_matrix_matches_the_declared_shard_count
tests/test_github_actions_ci_master_gate.py::test_master_gate_test_job_runs_only_the_sharded_fast_lane
tests/test_github_actions_ci_master_gate.py::test_master_gate_triggers_on_master_pushes_and_manual_dispatch_only
tests/test_github_actions_ci_master_gate.py::test_core_pin_ratchet_apply_tolerates_exit_two
tests/test_github_actions_ci_master_gate.py::test_core_pin_ratchet_runs_on_schedule_not_push
tests/test_github_actions_ci_master_gate.py::test_core_pin_ratchet_step_apply_failure_aborts_before_push
tests/test_github_actions_ci_master_gate.py::test_core_pin_ratchet_step_check_failure_aborts_before_apply
tests/test_github_actions_ci_master_gate.py::test_core_pin_ratchet_step_pending_bump_pushes_and_opens_pr
tests/test_github_actions_ci_master_gate.py::test_core_pin_ratchet_step_pending_bump_updates_existing_pr
tests/test_github_actions_ci_master_gate.py::test_core_pin_ratchet_step_up_to_date_makes_no_push_or_pr
tests/test_github_actions_ci_master_gate.py::test_core_pin_ratchet_uses_the_shared_tool_and_names_the_pin_file
tests/test_github_actions_ci_master_gate.py::test_shard_timings_ratchet_consumes_the_full_ci_artifact
tests/test_github_actions_ci_master_gate.py::test_shard_timings_ratchet_runs_on_schedule_not_push
tests/test_github_actions_ci_workflow.py::test_ci_workflow_is_pull_request_and_reusable_only
tests/test_github_actions_ci_workflow.py::test_lint_job_initializes_sase_home_before_lint
tests/test_github_actions_ci_workflow.py::test_lint_job_never_regenerates_committed_project_files
tests/test_github_actions_ci_workflow.py::test_lint_job_uses_single_lint_command
tests/test_github_actions_ci_workflow.py::test_lint_job_checks_pinned_core_bindings_before_sidecars
tests/test_github_actions_ci_workflow.py::test_ci_build_core_job_delegates_to_the_reusable_build_core_workflow
tests/test_github_actions_ci_workflow.py::test_rust_core_is_built_once_and_shared_with_source_based_jobs
tests/test_github_actions_ci_workflow.py::test_build_core_resolves_pinned_revision_before_checking_out_sase_core
tests/test_github_actions_ci_workflow.py::test_redundant_lanes_are_consolidated_without_dropping_commands
tests/test_github_actions_ci_workflow.py::test_test_job_timeout_allows_slow_3_12_leg
tests/test_github_actions_ci_workflow.py::test_test_job_only_collects_coverage_on_3_12_leg
tests/test_github_actions_ci_workflow.py::test_test_job_publishes_shard_timings_from_the_master_fast_leg
tests/test_github_actions_ci_workflow.py::test_contexts_job_publishes_the_per_test_database_on_master_only
tests/test_github_actions_ci_workflow.py::test_contexts_job_does_not_slow_the_per_pr_coverage_leg
tests/test_github_actions_ci_workflow.py::test_contexts_databases_are_portable_between_machines
tests/test_github_actions_ci_workflow.py::test_release_branch_core_floor_lane_uses_published_floor
tests/test_github_actions_ci_workflow.py::test_ci_does_not_invoke_plugin_release_dependency_floor
tests/test_github_actions_ci_workflow.py::test_ci_and_publish_never_invoke_the_testpypi_drill
tests/test_github_actions_ci_workflow.py::test_ci_and_master_gate_never_run_the_diff_scoped_test_lane
tests/test_github_actions_ci_workflow.py::test_visual_suite_runs_only_in_dedicated_job
tests/test_github_actions_ci_workflow.py::test_ace_page_group_isolation_job_runs_dedicated_lane
tests/test_github_actions_ci_workflow.py::test_perf_floors_job_runs_slow_lane
tests/test_github_actions_ci_workflow.py::test_docs_build_once_per_event_and_deploys_are_serialized
tests/test_github_actions_ci_workflow.py::test_ci_workflow_no_longer_contains_the_telemetry_lanes
tests/test_github_actions_ci_workflow.py::test_core_artifact_consumer_jobs_run_just_recipes_after_setup
tests/test_github_actions_ci_workflow.py::test_prepare_job_rejects_invalid_source_version_manifest_combinations
tests/test_github_actions_ci_workflow.py::test_sase_checkouts_thread_the_explicit_ref_input
tests/test_github_actions_ci_workflow.py::test_setup_sase_asserts_expected_core_version_in_published_mode
tests/test_github_actions_ci_workflow.py::test_blocking_jobs_report_qualification_evidence_unconditionally
tests/test_github_actions_ci_workflow.py::test_test_commands_and_plugin_activation_stay_reporting_only
tests/test_github_actions_ci_workflow.py::test_advisory_jobs_still_run_for_qualification
tests/test_github_actions_install_smoke.py::test_canary_runs_on_both_oses_without_fail_fast
tests/test_github_actions_install_smoke.py::test_canary_installs_are_isolated_and_cache_free
tests/test_github_actions_install_smoke.py::test_canary_job_env_uses_no_runner_context
tests/test_github_actions_install_smoke.py::test_canary_keeps_the_single_sourced_documented_commands
tests/test_github_actions_install_smoke.py::test_canary_asserts_newest_and_exact_with_the_helper
tests/test_github_actions_install_smoke.py::test_canary_runs_health_first_commands_and_plugin_proof
tests/test_github_actions_install_smoke.py::test_each_leg_uploads_one_result_artifact
tests/test_github_actions_install_smoke.py::test_probe_input_forces_the_red_path
tests/test_github_actions_install_smoke.py::test_alert_job_holds_the_only_issues_write
tests/test_github_actions_install_smoke.py::test_alert_opens_comments_and_closes_one_labeled_issue
tests/test_github_actions_install_smoke.py::test_alert_counts_a_missing_artifact_as_red
tests/test_github_actions_install_smoke.py::test_probe_runs_stay_quiet_without_the_alert_input
tests/test_github_actions_install_smoke.py::test_canary_keeps_its_schedule_and_dispatch_triggers
tests/test_github_actions_install_smoke.py::test_alert_step_sets_gh_repo
tests/test_github_actions_install_smoke.py::test_alert_reads_install_smoke_result
tests/test_github_actions_install_smoke.py::test_alert_expected_artifacts_match_the_os_matrix
tests/test_github_actions_install_smoke.py::test_no_run_block_expands_inputs_directly
tests/test_github_actions_install_smoke.py::test_every_pre_merge_step_has_an_id_walked_by_merge
tests/test_github_actions_install_smoke.py::test_merge_fallback_fills_identity_from_the_environment
tests/test_github_actions_publish.py::test_publish_keeps_only_release_and_metadata_jobs
tests/test_github_actions_publish.py::test_publish_sync_release_metadata_regenerates_release_announce
tests/test_github_actions_publish.py::test_publish_triggers_are_schedule_or_bare_dispatch
tests/test_github_actions_publish.py::test_publish_release_please_retries_have_no_publish_inputs
tests/test_github_actions_publish.py::test_publish_sync_release_metadata_applies_ratchet_before_lock_refresh
tests/test_github_actions_release.py::test_release_dispatch_modes_and_no_push_or_schedule
tests/test_github_actions_release.py::test_release_concurrency_never_cancels
tests/test_github_actions_release.py::test_release_job_graph_and_mode_gates
tests/test_github_actions_release.py::test_release_resume_never_rebuilds_or_requalifies
tests/test_github_actions_release.py::test_release_identity_asserts_source_and_version_match
tests/test_github_actions_release.py::test_release_build_checks_dist_set_and_seals
tests/test_github_actions_release.py::test_release_stash_refuses_without_draft_or_rebuild
tests/test_github_actions_release.py::test_release_publish_runs_the_promotion_predicate
tests/test_github_actions_release.py::test_release_exercise_matrix_covers_os_and_artifact
tests/test_github_actions_release.py::test_release_exercise_refuses_probes_outside_rehearse
tests/test_github_actions_release.py::test_release_exercise_verifies_digests_before_install
tests/test_github_actions_release.py::test_release_exercise_isolates_the_leg_environment
tests/test_github_actions_release.py::test_release_exercise_resolver_uses_the_subcommand
tests/test_github_actions_release.py::test_release_exercise_upgrades_from_previous_on_wheel_legs
tests/test_github_actions_release.py::test_release_exercise_leg_uploads_evidence
tests/test_github_actions_release.py::test_release_exercise_summary_merges_legs_into_one_observation
tests/test_github_actions_release.py::test_release_qualify_prepare_binds_the_sealed_manifest
tests/test_github_actions_release.py::test_release_qualify_ci_calls_published_core
tests/test_github_actions_release.py::test_release_qualify_fetches_scoped_attempt_aware_facts
tests/test_github_actions_release.py::test_release_qualify_treats_fetch_failures_as_typed_red
tests/test_github_actions_release.py::test_release_qualify_persists_red_observations_before_failing
tests/test_github_actions_release.py::test_release_qualify_uploads_the_canonical_asset_filename
tests/test_github_actions_release.py::test_release_qualify_probe_never_qualifies
tests/test_github_actions_release.py::test_release_qualify_exposes_verdict_and_locator
tests/test_github_actions_release.py::test_release_qualify_permissions_scope_the_draft_attach
tests/test_github_actions_release.py::test_release_qualify_mounts_the_sealed_candidate
tests/test_github_actions_release.py::test_release_publish_serializes_resumes_and_plans_uploads
tests/test_github_actions_release.py::test_release_confirm_matrix_proves_the_exact_install
tests/test_github_actions_release.py::test_release_confirm_never_undrafts_before_every_check
tests/test_github_actions_release.py::test_release_every_uv_job_installs_uv_first
tests/test_github_actions_release_steward.py::test_schedule_is_live_and_manual_live_defaults_false
tests/test_github_actions_release_steward.py::test_once_daily_metrics_block_is_informational_only
tests/test_github_actions_release_steward.py::test_concurrency_never_cancels
tests/test_github_actions_release_steward.py::test_checks_out_master
tests/test_github_actions_release_steward.py::test_builds_exact_core_pin_with_established_maturin
tests/test_github_actions_release_steward.py::test_wheel_cache_key_is_sha_platform_abi_and_contract
tests/test_github_actions_release_steward.py::test_credential_routing_uses_release_token
tests/test_github_actions_release_steward.py::test_step_summary_is_required_for_the_tick
tests/test_github_actions_release_steward.py::test_merge_authority_defaults_to_the_unset_repository_variable
tests/test_github_actions_release_steward.py::test_isolated_env_installs_core_wheel_and_packaging_only
tests/test_github_actions_setup_sase.py::test_setup_sase_action_installs_downloaded_core_artifacts
tests/test_github_actions_setup_sase.py::test_setup_sase_action_exports_wheel_for_the_whole_job
tests/test_github_actions_setup_sase.py::test_setup_sase_install_script_records_the_wheel_in_github_env
tests/test_github_actions_setup_sase.py::test_setup_sase_action_declares_an_optional_expected_core_version
tests/test_github_actions_setup_sase.py::test_setup_sase_verify_step_runs_only_when_an_expected_version_is_set
tests/test_github_actions_setup_sase.py::test_setup_sase_verify_script_accepts_the_expected_core_version
tests/test_github_actions_setup_sase.py::test_setup_sase_verify_script_refuses_a_version_drift
tests/test_github_actions_setup_sase.py::test_setup_sase_install_script_installs_macro_lsp_under_its_own_name
tests/test_github_actions_setup_sase.py::test_setup_sase_install_script_rejects_missing_or_duplicate_lsp_artifacts[0-error: expected exactly one LSP binary (sase-macro-lsp), found 0]
tests/test_github_actions_setup_sase.py::test_setup_sase_install_script_rejects_missing_or_duplicate_lsp_artifacts[2-error: expected exactly one LSP binary (sase-macro-lsp), found 2]
tests/test_github_actions_setup_sase.py::test_setup_sase_install_script_rejects_missing_or_duplicate_provenance[0-error: expected exactly one sase-core-sha.txt provenance file, found 0]
tests/test_github_actions_setup_sase.py::test_setup_sase_install_script_rejects_missing_or_duplicate_provenance[2-error: expected exactly one sase-core-sha.txt provenance file, found 2]
tests/test_github_actions_testpypi_drill.py::test_drill_is_manual_only
tests/test_github_actions_testpypi_drill.py::test_drill_runs_are_serialized
tests/test_github_actions_testpypi_drill.py::test_publish_uses_the_testpypi_publisher_and_no_secret
tests/test_github_actions_testpypi_drill.py::test_publish_never_touches_real_pypi
tests/test_github_actions_testpypi_drill.py::test_publish_builds_a_throwaway_package_with_a_broken_middle
tests/test_github_actions_testpypi_drill.py::test_verify_asserts_the_registry_state_with_the_tool
tests/test_github_actions_testpypi_drill.py::test_verify_proves_unpinned_skips_the_yank_and_pins_survive
tests/test_github_actions_testpypi_drill.py::test_verify_needs_publish_but_survives_a_skip
tests/test_github_actions_testpypi_drill.py::test_drill_jobs_carry_timeouts
tests/test_justfile_lint_check.py::test_check_and_check_full_recipes_exist
tests/test_justfile_lint_check.py::test_check_docs_stage_runs_when_docs_changed
tests/test_justfile_lint_check.py::test_check_docs_stage_skips_when_docs_unchanged
tests/test_justfile_lint_check.py::test_check_ends_in_the_scoped_test_lane
tests/test_justfile_lint_check.py::test_epic_symbol_preflight_runs_before_check_stages_and_symvision
tests/test_justfile_lint_check.py::test_check_full_ends_in_the_full_test_lane
tests/test_justfile_lint_check.py::test_check_prints_the_scoped_summary_after_run_silent_returns
tests/test_justfile_lint_check.py::test_check_full_does_not_print_a_scoped_summary
tests/test_justfile_lint_check.py::test_check_full_runs_the_flake_baseline_gate_after_the_full_lane
tests/test_justfile_lint_check.py::test_check_lint_and_fix_do_not_run_screenshot_maintenance
tests/test_justfile_lint_check.py::test_check_and_check_full_share_an_identical_gate_list
tests/test_justfile_lint_check.py::test_test_scoped_runs_the_scoped_runner_mode
tests/test_justfile_lint_check.py::test_test_skips_the_visual_dependency_install
tests/test_justfile_lint_check.py::test_test_scoped_skips_the_visual_dependency_install
tests/test_justfile_lint_check.py::test_selection_health_recipe_runs_the_reporting_tool
tests/test_justfile_lint_check.py::test_retired_test_wait_lint_recipe_runs_the_tool
tests/test_justfile_lint_check.py::test_lint_includes_feature_flags_stage
tests/test_justfile_lint_check.py::test_check_mirrors_feature_flags_stage
tests/test_justfile_lint_check.py::test_feature_flags_lint_recipe_uses_bead_handshake
tests/test_justfile_lint_check.py::test_validate_runs_static_feature_flag_checks
tests/test_justfile_lint_check.py::test_mypy_lint_recipe_runs_extensionless_tool_helper
tests/test_justfile_lint_check.py::test_selection_backtest_recipe_runs_the_backtest_tool
tests/test_justfile_lint_check.py::test_selection_backtest_is_not_a_check_gate
tests/test_justfile_lint_check.py::test_refresh_contexts_baseline_recipe_runs_the_fetch_tool
tests/test_justfile_lint_check.py::test_test_contexts_recipe_caches_the_recorded_baseline
tests/test_justfile_lint_check.py::test_legacy_pyvision_wiring_is_absent
tests/test_justfile_lint_check.py::test_ci_telemetry_runs_scheduled_measurement_lanes_off_full_ci
tests/test_justfile_lint_lint.py::test_lint_includes_toobig_stage
tests/test_justfile_lint_lint.py::test_lint_includes_completion_spec_stage
tests/test_justfile_lint_lint.py::test_lint_includes_symvision_stage
tests/test_justfile_lint_lint.py::test_lint_includes_retired_test_wait_stage
tests/test_justfile_lint_lint.py::test_lint_includes_eager_annotation_stage
tests/test_justfile_lint_lint.py::test_check_and_check_full_skip_toobig_stage
tests/test_justfile_lint_lint.py::test_check_mirrors_lint_symvision_stage
tests/test_justfile_lint_lint.py::test_check_mirrors_retired_test_wait_stage
tests/test_justfile_lint_lint.py::test_check_mirrors_eager_annotation_stage
tests/test_justfile_lint_lint.py::test_lint_does_not_run_sase_validation
tests/test_justfile_lint_lint.py::test_fix_routes_generated_docs_to_their_declared_venvs
tests/test_justfile_lint_lint.py::test_formatter_recipes_honor_custom_format_venv_dir
tests/test_justfile_lint_lint.py::test_check_retains_sase_validation_stage
tests/test_justfile_lint_lint.py::test_ci_lint_job_retains_sase_validation_stage
tests/test_justfile_lint_lint.py::test_ci_lint_job_derives_sdd_sidecars_from_config
tests/test_justfile_lint_lint.py::test_public_toobig_target_uses_private_lint_stage
tests/test_justfile_lint_lint.py::test_public_symvision_target_uses_private_lint_stage
tests/test_justfile_lint_lint.py::test_private_symvision_stage_uses_published_cli
tests/test_justfile_lint_setup.py::test_sase_backed_fix_recipes_probe_then_delegate_to_setup[docs-gen]
tests/test_justfile_lint_setup.py::test_sase_backed_fix_recipes_probe_then_delegate_to_setup[docs-gen-check]
tests/test_justfile_lint_setup.py::test_sase_backed_fix_recipes_probe_then_delegate_to_setup[sync-footprint-catalog]
tests/test_justfile_lint_setup.py::test_sase_backed_fix_recipes_probe_then_delegate_to_setup[sync-footprint-catalog-check]
tests/test_justfile_lint_setup.py::test_sase_backed_fix_recipes_probe_then_delegate_to_setup[sync-completion-spec]
tests/test_justfile_lint_setup.py::test_sase_backed_fix_recipes_probe_then_delegate_to_setup[sync-completion-spec-check]
tests/test_justfile_lint_setup.py::test_setup_app_import_delegates_to_setup_only_when_probe_fails[False]
tests/test_justfile_lint_setup.py::test_setup_app_import_delegates_to_setup_only_when_probe_fails[True]
tests/test_justfile_lint_setup.py::test_setup_is_fatal_on_the_core_version_behind_bit
tests/test_justfile_lint_setup.py::test_setup_notes_the_core_version_ahead_bit_as_normal
tests/test_justfile_lint_setup.py::test_format_tool_setup_reinstalls_a_stale_ruff_version
tests/test_justfile_lint_setup.py::test_setup_propagates_the_post_rebuild_bindings_check_exit_status
tests/test_justfile_lint_setup.py::test_refresh_sase_core_checkout_skips_fetch_when_stale_core_is_allowed
tests/test_justfile_lint_setup.py::test_refresh_sase_core_checkout_fetches_when_stale_core_is_not_allowed
tests/test_justfile_lint_setup.py::test_rust_install_recipes_skip_refresh_helper_when_stale_core_is_allowed[rust-install]
tests/test_justfile_lint_setup.py::test_rust_install_recipes_skip_refresh_helper_when_stale_core_is_allowed[rust-dev-install]
tests/test_justfile_lint_setup.py::test_rust_dev_install_disables_cargo_incremental_cache
tests/test_justfile_lint_setup.py::test_rust_dev_install_isolates_cargo_build_dir_with_target
tests/test_justfile_lint_setup.py::test_rust_lsp_install_isolates_cargo_build_dir_with_target
tests/test_justfile_lint_setup.py::test_rust_install_also_refreshes_the_macro_lsp_binary
tests/test_justfile_lint_setup.py::test_rust_install_consults_sase_core_wheel_cache
tests/test_justfile_lint_setup.py::test_rust_lsp_install_consults_sase_core_artifact_cache
tests/test_justfile_lint_setup.py::test_rust_install_is_fatal_on_a_behind_status
tests/test_justfile_lint_setup.py::test_rust_install_notes_other_nonzero_status_as_normal
tests/test_justfile_lint_setup.py::test_rust_dev_install_writes_the_core_source_stamp
tests/test_justfile_lint_setup.py::test_rust_uv_tool_recipes_fail_when_prerequisites_are_missing[rust-install-uv-tool]
tests/test_justfile_lint_setup.py::test_rust_uv_tool_recipes_fail_when_prerequisites_are_missing[rust-dev-install-uv-tool]
tests/test_justfile_lint_setup.py::test_rust_uv_tool_recipes_fail_when_prerequisites_are_missing[rust-lsp-install-uv-tool]
tests/test_justfile_lint_setup.py::test_rust_recipes_are_grouped_and_documented
tests/test_justfile_sase_core_dir.py::test_justfile_sase_core_dir_prefers_explicit_override
tests/test_justfile_sase_core_dir.py::test_justfile_sase_core_dir_accepts_current_workspace_env[SASE_LINKED_REPO_SASE_CORE_DIR]
tests/test_justfile_sase_core_dir.py::test_justfile_sase_core_dir_accepts_current_workspace_env[SASE_SIBLING_REPO_SASE_CORE_DIR]
tests/test_justfile_sase_core_dir.py::test_justfile_sase_core_dir_accepts_current_workspace_env[SASE_SIBLING_REPO_CORE_DIR]
tests/test_justfile_sase_core_dir.py::test_justfile_sase_core_dir_uses_primary_for_stale_agent_workspace_env
tests/test_justfile_sase_core_dir.py::test_selection_manifest_core_dir_mirrors_stale_env_resolution
tests/test_justfile_sase_core_dir.py::test_justfile_sase_core_dir_ignores_stale_env_without_primary
tests/test_justfile_sase_core_dir.py::test_justfile_prefers_workspace_local_sase_core
tests/test_justfile_sase_core_dir.py::test_justfile_preserves_sibling_sase_core_fallback
tests/test_justfile_sase_core_dir.py::test_justfile_preserves_absolute_venv_dir_override
tests/test_justfile_sase_core_dir.py::test_just_test_rust_install_targets_active_venv
tests/test_justfile_sase_core_dir.py::test_core_overrides_are_enabled_for_prebuilt_wheel
tests/test_justfile_sase_core_dir.py::test_core_overrides_arg_writes_wheel_override_into_set_venv_dir
tests/test_justfile_sase_core_dir.py::test_core_overrides_arg_emits_for_set_sase_core_dir
tests/test_justfile_sase_core_dir.py::test_core_overrides_arg_emits_for_sase_core_dir_env
tests/test_justfile_sase_core_dir.py::test_core_overrides_arg_is_empty_without_local_core_or_wheel
tests/test_justfile_sase_core_dir.py::test_editable_reinstall_forwards_core_override_settings[install-venv-/tmp/sase-custom-venv--e ".[dev]"]
tests/test_justfile_sase_core_dir.py::test_editable_reinstall_forwards_core_override_settings[_setup-/tmp/sase-custom-venv---reinstall-package mypy -e ".[dev]"]
tests/test_justfile_sase_core_dir.py::test_editable_reinstall_forwards_core_override_settings[_setup-visual-/tmp/sase-custom-venv--e ".[dev,visual]"]
tests/test_justfile_sase_core_dir.py::test_editable_reinstall_forwards_core_override_settings[_setup-terminal-smoke-/tmp/sase-custom-venv--e ".[dev,terminal-smoke]"]
tests/test_justfile_sase_core_dir.py::test_editable_reinstall_forwards_core_override_settings[_setup-demos-.venv-demos--e .]
tests/test_justfile_sase_core_dir.py::test_every_nested_core_overrides_just_forwards_settings
tests/test_justfile_sase_core_dir.py::test_prebuilt_wheel_install_path_is_present[install-venv]
tests/test_justfile_sase_core_dir.py::test_prebuilt_wheel_install_path_is_present[install-venv-visual]
tests/test_justfile_sase_core_dir.py::test_prebuilt_wheel_install_path_is_present[install-venv-terminal-smoke]
tests/test_justfile_sase_core_dir.py::test_prebuilt_wheel_install_path_is_present[_setup]
tests/test_justfile_sase_core_dir.py::test_install_group_lists_venv_recipes_with_docs
tests/test_justfile_sase_core_dir.py::test_install_recipe_refuses_inside_agents
tests/test_justfile_sase_core_dir.py::test_install_dev_recipe_refuses_inside_agents
tests/test_justfile_sase_core_dir.py::test_install_dev_recipe_help_lists_dev_options
tests/test_justfile_sase_core_dir.py::test_install_recipe_help_lists_pypi_options
tests/test_macro_terminology.py::test_macro_docs_allowlist_is_classified
tests/test_macro_terminology.py::test_macro_docs_and_memory_avoid_xprompt_terms
tests/test_macro_terminology.py::test_macro_docs_paths_avoid_xprompt_components
tests/test_macro_terminology.py::test_macro_imports_avoid_xprompt_modules
tests/test_macro_terminology.py::test_macro_paths_avoid_xprompt_components
tests/test_macro_terminology.py::test_macro_source_avoids_xprompt_identifiers
tests/test_macro_terminology.py::test_macro_comments_avoid_xprompt_terms
tests/test_macro_terminology.py::test_macro_resources_avoid_xprompt_terms
tests/test_macro_terminology.py::test_macro_string_allowlist_is_classified
tests/test_macro_terminology.py::test_macro_string_literals_avoid_xprompt_terms
tests/test_patch_stitch_terminology_audit.py::test_just_gate_missing_repo_policy
tests/test_patch_stitch_terminology_audit.py::test_classifier_rejects_ordinary_source_regression
tests/test_patch_stitch_terminology_audit.py::test_classifier_accepts_explicit_compatibility_comment
tests/test_patch_stitch_terminology_audit.py::test_classifier_accepts_config_schema_legacy_chop_provider_enum
tests/test_patch_stitch_terminology_audit.py::test_classifier_accepts_legacy_wire_key
tests/test_patch_stitch_terminology_audit.py::test_classifier_accepts_sase_core_stable_mobile_wire_name
tests/test_patch_stitch_terminology_audit.py::test_classifier_accepts_sase_core_patch_record_migration_headers
tests/test_patch_stitch_terminology_audit.py::test_classifier_accepts_sase_core_bead_note_corpus
tests/test_patch_stitch_terminology_audit.py::test_classifier_rejects_other_sase_core_fixture
tests/test_patch_stitch_terminology_audit.py::test_classifier_accepts_core_lazy_facade_legacy_public_export
tests/test_patch_stitch_terminology_audit.py::test_classifier_accepts_chezmoi_generated_completion_copy
tests/test_patch_stitch_terminology_audit.py::test_classifier_accepts_stable_public_path
tests/test_patch_stitch_terminology_audit.py::test_classifier_accepts_test_tree_declared_legacy_alias
tests/test_patch_stitch_terminology_audit.py::test_classifier_rejects_test_tree_current_concept_prose
tests/test_patch_stitch_terminology_audit.py::test_default_discovery_reports_missing_expected_linked_repos
tests/test_patch_stitch_terminology_audit.py::test_cli_fails_for_missing_expected_linked_repos_unless_allowed
tests/test_patch_stitch_terminology_audit.py::test_real_repositories_keep_required_retained_categories
tests/test_patch_stitch_terminology_audit.py::test_audit_scans_existing_worktree_text_files
tests/test_probe_core_floor_tool.py::test_declared_floor_tracks_inclusive_minimum
tests/test_probe_core_floor_tool.py::test_advisory_forces_non_ok_exit_to_zero
tests/test_probe_core_floor_tool.py::test_cli_advisory_preserves_directional_json_exit_code
tests/test_probe_core_floor_tool.py::test_extract_capabilities_from_both_probe_outputs
tests/test_probe_core_floor_tool.py::test_extract_capabilities_from_axe_chop_guard_probe_line
tests/test_probe_core_floor_tool.py::test_blocked_unpublished_verdict_uses_cached_probe_and_core_history
tests/test_probe_core_floor_tool.py::test_stale_actionable_verdict_names_release
tests/test_probe_core_floor_tool.py::test_diagnose_capability_finds_bindings_in_domain_submodules
tests/test_project_display_presentation_audit.py::test_audited_human_sinks_do_not_render_canonical_identity_directly
tests/test_project_display_presentation_audit.py::test_canonical_exemptions_name_existing_sites_and_rationales
tests/test_project_display_presentation_audit.py::test_patch_completion_catalog_projects_display_fields
tests/test_project_display_presentation_audit.py::test_display_fallback_exemptions_name_existing_sites_and_rationales
tests/test_project_display_presentation_audit.py::test_project_display_name_fallback_lives_only_in_chokepoint
tests/test_project_display_presentation_audit.py::test_audited_tui_render_helpers_are_free_of_io_and_subprocess_calls
tests/test_project_display_presentation_audit.py::test_project_metadata_loaders_stay_at_reviewed_tui_worker_boundaries
tests/test_project_display_presentation_audit.py::test_path_label_exemptions_name_existing_sites_and_rationales
tests/test_project_display_presentation_audit.py::test_project_labels_never_derive_from_paths
tests/test_prompt_prediction_replay_sources.py::test_sources_history_only
tests/test_prompt_prediction_replay_sources.py::test_sources_history_and_archive
tests/test_prompt_prediction_replay_sources.py::test_sources_rejects_unknown_and_archive_only
tests/test_prompt_prediction_replay_sources.py::test_score_every_defaults_to_every_row
tests/test_prompt_prediction_replay_sources.py::test_percentile_indexes_sorted_samples
tests/test_prompt_prediction_replay_sources.py::test_bench_prints_aggregates_only
tests/test_ratchet_core_pin_source_normalization.py::test_reconciliation_mode_allows_canonical_pypi_registry_spellings[source = { registry = "https://pypi.org/simple/" }-source = { registry = "https://pypi.org/simple" }]
tests/test_ratchet_core_pin_source_normalization.py::test_reconciliation_mode_allows_canonical_pypi_registry_spellings[source = { registry = "https://pypi.org/simple" }-source = { registry = "https://pypi.org/simple/" }]
tests/test_ratchet_core_pin_source_normalization.py::test_reconciliation_mode_rejects_ambiguous_transitive_sources[source = { path = "vendor/asttokens" }-source={path='vendor/asttokens'}-]
tests/test_ratchet_core_pin_source_normalization.py::test_reconciliation_mode_rejects_ambiguous_transitive_sources[source = { git = "https://git.example/asttokens.git" }-source={git='https://git.example/asttokens.git'}-]
tests/test_ratchet_core_pin_source_normalization.py::test_reconciliation_mode_rejects_ambiguous_transitive_sources[source = { registry = "https://example.com/simple/" }-source={registry='https://example.com/simple/'}-]
tests/test_ratchet_core_pin_source_normalization.py::test_reconciliation_mode_rejects_ambiguous_transitive_sources[source = { registry = "https://user:secret@pypi.org/simple/" }-source={registry='https://<credentials>@pypi.org/simple/'}-secret]
tests/test_ratchet_core_pin_source_normalization.py::test_reconciliation_mode_rejects_ambiguous_transitive_sources[source = { registry = "https://pypi.org/simple/?mirror=1" }-source={registry='https://pypi.org/simple/?mirror=1'}-]
tests/test_ratchet_core_pin_source_normalization.py::test_reconciliation_mode_rejects_ambiguous_transitive_sources[source = { registry = "https://pypi.org/simple/#refresh" }-source={registry='https://pypi.org/simple/#refresh'}-]
tests/test_ratchet_core_pin_source_normalization.py::test_reconciliation_mode_rejects_ambiguous_transitive_sources[source = "https://pypi.org/simple/"-source='https://pypi.org/simple/'-]
tests/test_ratchet_core_pin_source_normalization.py::test_reconciliation_mode_rejects_ambiguous_transitive_sources[source = { registry = "https://pypi.org/simple/", extra = "field" }-source={extra='field', registry='https://pypi.org/simple/'}-]
tests/test_ratchet_core_pin_tool_core.py::test_dependency_specifier_is_exact_pin
tests/test_ratchet_core_pin_tool_guardrails.py::test_unrelated_package_movement_restores_files
tests/test_ratchet_core_pin_tool_guardrails.py::test_reconciliation_mode_rejects_package_set_changes
tests/test_ratchet_core_pin_tool_guardrails.py::test_reconciliation_mode_rejects_direct_dependency_package_refresh
tests/test_ratchet_core_pin_tool_guardrails.py::test_reconciliation_mode_rejects_direct_dependency_diff_restores_files
tests/test_ratchet_core_pin_tool_guardrails.py::test_lock_revision_bump_is_accepted
tests/test_ratchet_core_pin_tool_guardrails.py::test_lock_requires_python_change_is_still_refused
tests/test_ratchet_core_pin_tool_guardrails.py::test_core_package_still_refuses_extra_lock_format_fields
tests/test_ratchet_core_pin_tool_modes.py::test_report_only_prints_exact_diff_without_writing
tests/test_ratchet_core_pin_tool_modes.py::test_check_reports_pending_without_running_uv_lock
tests/test_ratchet_core_pin_tool_modes.py::test_default_mode_applies_pyproject_and_guarded_lock_update
tests/test_ratchet_core_pin_tool_modes.py::test_default_mode_accepts_expanded_core_artifact_set
tests/test_ratchet_core_pin_tool_modes.py::test_idempotent_when_declared_floor_is_newest
tests/test_ratchet_core_pin_tool_modes.py::test_downgrade_is_refused_without_writing
tests/test_ratchet_core_pin_tool_modes.py::test_network_failure_is_distinguishable_and_non_destructive
tests/test_ratchet_core_pin_tool_modes.py::test_core_lag_changes_nothing
tests/test_ratchet_core_pin_tool_reconciliation.py::test_default_mode_rejects_transitive_lock_refresh_and_restores_files
tests/test_ratchet_core_pin_tool_reconciliation.py::test_reconciliation_mode_allows_transitive_lock_refresh
tests/test_ratchet_core_pin_tool_reconciliation.py::test_default_mode_rejects_asttokens_lock_format_field_refresh
tests/test_ratchet_core_pin_tool_reconciliation.py::test_reconciliation_mode_allows_asttokens_lock_format_field_refresh
tests/test_ratchet_core_pin_tool_reconciliation.py::test_reconciliation_mode_allows_project_lock_version_to_follow_pyproject
tests/test_ratchet_core_pin_tool_reconciliation.py::test_reconciliation_mode_rejects_non_pypi_source_rewrite
tests/test_ratchet_core_pin_tool_reconciliation.py::test_reconciliation_mode_rejects_unexpected_transitive_metadata_field
tests/test_ratchet_core_pin_tool_ref.py::test_check_ref_published_pin_exits_ok
tests/test_ratchet_core_pin_tool_ref.py::test_check_ref_unpublished_pin_is_core_lag
tests/test_ratchet_core_pin_tool_ref.py::test_ref_without_check_or_report_only_is_refused
tests/test_ratchet_core_pin_tool_ref.py::test_fetch_failure_exits_could_not_determine
tests/test_ratchet_core_revision_tool.py::test_read_pinned_revision_strips_whitespace
tests/test_ratchet_core_revision_tool.py::test_read_pinned_revision_rejects_non_sha_content
tests/test_ratchet_core_revision_tool.py::test_read_pinned_revision_requires_the_file_to_exist
tests/test_ratchet_core_revision_tool.py::test_idempotent_when_pin_matches_remote_head
tests/test_ratchet_core_revision_tool.py::test_check_reports_pending_without_writing
tests/test_ratchet_core_revision_tool.py::test_report_only_prints_diff_without_writing
tests/test_ratchet_core_revision_tool.py::test_default_mode_applies_the_new_pin
tests/test_ratchet_core_revision_tool.py::test_fetch_remote_head_rejects_malformed_ls_remote_output
tests/test_ratchet_core_revision_tool.py::test_main_check_and_report_only_are_mutually_exclusive
tests/test_ratchet_core_revision_tool.py::test_main_wires_check_mode_through
tests/test_ratchet_core_revision_tool.py::test_main_surfaces_ratchet_errors_as_could_not_determine
tests/test_release_candidate_inventory.py::test_n1_inventory_is_single_versioned_classification
tests/test_release_candidate_inventory.py::test_qualification_evaluator_loads_its_focused_helpers
tests/test_release_candidate_inventory.py::test_inventory_invalid_contracts_fail_closed[<lambda>-unknown qualification inventory schema]
tests/test_release_candidate_inventory.py::test_inventory_invalid_contracts_fail_closed[<lambda>-no release checks]
tests/test_release_candidate_inventory.py::test_inventory_invalid_contracts_fail_closed[<lambda>-empty blocking release inventory]
tests/test_release_candidate_inventory.py::test_inventory_invalid_contracts_fail_closed[<lambda>-unmapped required evidence]
tests/test_release_candidate_inventory.py::test_inventory_invalid_contracts_fail_closed[<lambda>-duplicate inventory check id]
tests/test_release_candidate_inventory.py::test_inventory_invalid_contracts_fail_closed[<lambda>-duplicate or conflicting workflow/job mapping]
tests/test_release_candidate_inventory.py::test_inventory_duplicate_json_keys_fail_closed
tests/test_release_candidate_inventory.py::test_invalid_merge_gate_fails_closed[None]
tests/test_release_candidate_inventory.py::test_invalid_merge_gate_fails_closed[merge_gate1]
tests/test_release_candidate_inventory.py::test_invalid_merge_gate_fails_closed[merge_gate2]
tests/test_release_candidate_inventory.py::test_invalid_merge_gate_fails_closed[merge_gate3]
tests/test_release_candidate_inventory.py::test_invalid_merge_gate_fails_closed[merge_gate4]
tests/test_release_candidate_inventory.py::test_invalid_merge_gate_fails_closed[merge_gate5]
tests/test_release_candidate_inventory.py::test_invalid_merge_gate_fails_closed[merge_gate6]
tests/test_release_candidate_inventory.py::test_invalid_merge_gate_fails_closed[merge_gate7]
tests/test_release_candidate_inventory.py::test_qualification_pass_archives_bound_evidence_and_advisories
tests/test_release_candidate_inventory.py::test_required_job_red_classes_are_typed[tests-tests]
tests/test_release_candidate_inventory.py::test_required_job_red_classes_are_typed[collection-collection]
tests/test_release_candidate_inventory.py::test_required_job_red_classes_are_typed[zero-zero]
tests/test_release_candidate_inventory.py::test_required_job_red_classes_are_typed[binding-harness]
tests/test_release_candidate_inventory.py::test_required_job_red_classes_are_typed[bad-counts-harness]
tests/test_release_candidate_inventory.py::test_required_job_red_classes_are_typed[missing-evidence-missing]
tests/test_release_candidate_inventory.py::test_required_job_red_classes_are_typed[skipped-missing]
tests/test_release_candidate_inventory.py::test_required_job_red_classes_are_typed[in-progress-missing]
tests/test_release_candidate_inventory.py::test_missing_matrix_entry_and_duplicate_job_mapping_are_red
tests/test_release_candidate_inventory.py::test_failed_reporting_step_cannot_accept_a_partial_pytest_report
tests/test_release_candidate_inventory.py::test_job_bundle_identity_mismatches_are_red[sha-0000000000000000000000000000000000000000]
tests/test_release_candidate_inventory.py::test_job_bundle_identity_mismatches_are_red[candidate_id-candidate-other]
tests/test_release_candidate_inventory.py::test_job_bundle_identity_mismatches_are_red[generation-9]
tests/test_release_candidate_inventory.py::test_job_bundle_identity_mismatches_are_red[expected_core_version-0.99.0]
tests/test_release_candidate_inventory.py::test_job_bundle_identity_mismatches_are_red[inventory_digest-0000000000000000000000000000000000000000000000000000000000000000]
tests/test_release_candidate_inventory.py::test_evidence_binding_mismatches_are_red[candidate_id-candidate-stale]
tests/test_release_candidate_inventory.py::test_evidence_binding_mismatches_are_red[generation-2]
tests/test_release_candidate_inventory.py::test_evidence_binding_mismatches_are_red[checked_out_sha-0000000000000000000000000000000000000000]
tests/test_release_candidate_inventory.py::test_evidence_binding_mismatches_are_red[expected_core_version-0.99.0]
tests/test_release_candidate_inventory.py::test_evidence_binding_mismatches_are_red[installed_core_version-0.99.0]
tests/test_release_candidate_inventory.py::test_evidence_binding_mismatches_are_red[inventory_digest-0000000000000000000000000000000000000000000000000000000000000000]
tests/test_release_candidate_inventory.py::test_evidence_binding_mismatches_are_red[workflow_run_id-999]
tests/test_release_candidate_inventory.py::test_evidence_binding_mismatches_are_red[job_name-test (other)]
tests/test_release_candidate_inventory.py::test_evidence_binding_mismatches_are_red[attempt-2]
tests/test_release_candidate_inventory.py::test_lint_binding_diagnostics_keep_missing_names
tests/test_release_candidate_publish.py::test_publish_plan_uploads_missing_and_skips_identical
tests/test_release_candidate_publish.py::test_publish_plan_resume_after_one_upload
tests/test_release_candidate_publish.py::test_publish_plan_refuses_different_hash
tests/test_release_candidate_publish.py::test_publish_plan_refuses_extra_pypi_file
tests/test_release_candidate_publish.py::test_publish_plan_refuses_missing_staged_asset
tests/test_release_candidate_publish.py::test_publish_plan_accepts_both_pypi_shapes
tests/test_release_candidate_publish.py::test_confirm_requires_every_file_and_refuses_extra
tests/test_release_candidate_publish.py::test_dist_helpers_still_cover_publish_fixtures
tests/test_release_candidate_published_core.py::test_published_core_downloads_and_verifies_the_sealed_wheel
tests/test_release_candidate_published_core.py::test_published_core_counts_compressed_macos_tag_orders_complete
tests/test_release_candidate_published_core.py::test_published_core_refuses_when_expect_version_differs
tests/test_release_candidate_published_core.py::test_published_core_refuses_a_red_manifest
tests/test_release_candidate_published_core.py::test_published_core_refuses_a_missing_platform_wheel
tests/test_release_candidate_published_core.py::test_published_core_refuses_duplicate_live_wheels
tests/test_release_candidate_published_core.py::test_published_core_refuses_a_yanked_fresh_wheel
tests/test_release_candidate_published_core.py::test_published_core_refuses_a_yanked_sealed_record
tests/test_release_candidate_published_core.py::test_published_core_refuses_a_sealed_digest_mismatch
tests/test_release_candidate_published_core.py::test_published_core_refuses_a_sealed_size_mismatch
tests/test_release_candidate_published_core.py::test_published_core_refuses_an_incomplete_fresh_file_set
tests/test_release_candidate_published_core.py::test_published_core_refuses_a_corrupt_download
tests/test_release_candidate_published_core.py::test_published_core_refuses_a_short_download
tests/test_release_candidate_published_core.py::test_published_core_refuses_an_unreachable_wheel
tests/test_release_candidate_published_core.py::test_published_core_probe_records_an_older_core_without_touching_the_manifest
tests/test_release_candidate_published_core.py::test_published_core_probe_refuses_same_or_newer_versions
tests/test_release_candidate_published_core.py::test_published_core_selects_the_requested_platform
tests/test_release_candidate_published_core.py::test_published_core_cli_writes_the_verified_wheel
tests/test_release_candidate_published_core.py::test_published_core_cli_refuses_an_expect_mismatch
tests/test_release_candidate_published_core.py::test_fetch_pypi_core_files_now_carries_sizes
tests/test_release_candidate_qualify_red.py::test_fact_fetch_failure_keeps_identity_and_revalidates_typed_red
tests/test_release_candidate_qualify_red.py::test_contradictory_history_still_refuses_despite_expected_identity
tests/test_release_candidate_qualify_red.py::test_command_evidence_keeps_scan_names_beside_binding_mismatch
tests/test_release_candidate_rerun.py::test_duplicate_or_unreadable_evidence_file_fails_closed
tests/test_release_candidate_rerun.py::test_unreadable_and_stale_inputs_are_red_with_diagnostics
tests/test_release_candidate_rerun.py::test_first_test_only_red_is_rerun_eligible_and_retry_preserves_history
tests/test_release_candidate_rerun.py::test_second_red_is_not_rerun_eligible
tests/test_release_candidate_rerun.py::test_attempt_two_cannot_hide_first_attempt_harness_failure
tests/test_release_candidate_rerun.py::test_changed_carried_forward_success_is_ambiguous_and_red
tests/test_release_candidate_rerun.py::test_successful_job_cannot_be_rerun_on_a_failed_only_attempt
tests/test_release_candidate_rerun.py::test_old_pass_never_wins_over_a_newer_red
tests/test_release_candidate_rerun.py::test_old_generation_evidence_cannot_qualify_new_candidate
tests/test_release_candidate_rerun.py::test_bare_pass_observation_is_not_qualification_evidence
tests/test_release_candidate_rerun.py::test_qualify_cli_persists_red_observation_before_refusal
tests/test_release_candidate_seal.py::test_candidate_id_stable_across_observations
tests/test_release_candidate_seal.py::test_candidate_id_changes_with_generation
tests/test_release_candidate_seal.py::test_each_identity_mismatch_refuses
tests/test_release_candidate_seal.py::test_extra_or_missing_dist_refuses
tests/test_release_candidate_seal.py::test_incomplete_core_file_set_refuses_to_seal
tests/test_release_candidate_seal.py::test_seal_accepts_live_compressed_macos_tag_orders
tests/test_release_candidate_seal.py::test_seal_refuses_arm64_only_macos_when_universal2_is_required
tests/test_release_candidate_seal.py::test_seal_refuses_yanked_compressed_macos_wheel
tests/test_release_candidate_seal.py::test_yanked_only_core_file_set_refuses_to_seal
tests/test_release_candidate_seal.py::test_seal_refuses_non_source_commit_pin
tests/test_release_candidate_seal.py::test_seal_refuses_non_containing_compare_status
tests/test_release_candidate_seal.py::test_seal_refuses_pin_version_mismatch_in_record
tests/test_release_candidate_seal.py::test_verify_catches_a_tampered_containment_record
tests/test_release_candidate_seal.py::test_evaluate_requires_and_names_the_containment_record
tests/test_release_candidate_seal.py::test_second_stash_generation_must_requalify
tests/test_release_candidate_seal.py::test_evaluate_reports_missing_evidence_red
tests/test_release_candidate_seal.py::test_evaluate_veto_blocks
tests/test_release_candidate_seal.py::test_observe_reappend_is_idempotent
tests/test_release_candidate_seal.py::test_observe_refuses_to_replace_a_conflicting_asset
tests/test_release_candidate_seal.py::test_unknown_observation_kind_refuses
tests/test_release_candidate_seal.py::test_unsupported_locator_fails_closed
tests/test_release_candidate_seal.py::test_missing_file_locator_fails_closed
tests/test_release_candidate_seal.py::test_parse_expected_suffixes_reads_block_form
tests/test_release_candidate_seal.py::test_parse_expected_suffixes_refuses_missing_block
tests/test_release_candidate_seal.py::test_parse_expected_suffixes_refuses_empty_block
tests/test_release_candidate_seal.py::test_parse_expected_suffixes_refuses_duplicate_suffix
tests/test_release_candidate_seal.py::test_cross_check_lock_hashes_catches_mismatch
tests/test_release_core.py::test_candidate_attempt_gap_is_not_promoted_from_stale_evidence
tests/test_release_core.py::test_candidate_cli_preserves_identity_clauses_and_missing_evidence_refusal
tests/test_release_core.py::test_candidate_evaluator_malformed_output_is_an_error
tests/test_release_core.py::test_empty_paginated_read_is_distinct_from_failed_read
tests/test_release_core.py::test_github_transport_does_not_retry_non_server_errors
tests/test_release_core.py::test_github_transport_retries_timeout_and_reports_exhaustion
tests/test_release_core.py::test_github_transport_retries_transient_server_error_with_bounded_backoff
tests/test_release_core.py::test_github_transport_uses_pagination_timeout_and_plain_environment
tests/test_release_core.py::test_pypi_inventory_keeps_yanks_and_digest_identity
tests/test_release_core.py::test_release_wire_emits_exact_asset_shape
tests/test_release_core.py::test_tag_sha_and_observation_generation_mismatches_fail_closed
tests/test_release_core.py::test_train_reader_matches_and_rejects_conflicting_pypi_digests
tests/test_release_core.py::test_master_records_local_inventory_without_branch_protection
tests/test_release_core.py::test_missing_or_malformed_inventory_is_unreadable[None]
tests/test_release_core.py::test_missing_or_malformed_inventory_is_unreadable[{]
tests/test_release_core.py::test_missing_or_malformed_inventory_is_unreadable[{}]
tests/test_release_core.py::test_parse_expected_suffixes_reads_workflow_and_nested_blocks
tests/test_release_core.py::test_parse_expected_suffixes_refuses_missing_empty_and_duplicate
tests/test_release_core.py::test_pypi_fetch_retries_transient_failures
tests/test_release_core.py::test_ensure_core_picks_newest_complete_version_containing_pin
tests/test_release_core.py::test_ensure_core_skips_incomplete_newest_version
tests/test_release_core.py::test_ensure_core_treats_yanked_file_as_incomplete
tests/test_release_core.py::test_ensure_core_skips_tags_without_suffix_block
tests/test_release_core.py::test_ensure_core_returns_core_lag_when_no_containing_version
tests/test_release_core.py::test_ensure_core_raises_on_unreadable_compare
tests/test_release_core.py::test_ensure_core_raises_on_unreadable_workflow
tests/test_release_core.py::test_ensure_core_raises_on_unknown_compare_status
tests/test_release_core.py::test_ensure_core_raises_on_unreadable_source_pin
tests/test_release_core.py::test_ensure_core_falls_back_to_local_git
tests/test_release_core.py::test_read_source_pin_rejects_empty_file
tests/test_release_core.py::test_matches_suffix_accepts_live_compressed_macos_tag_orders
tests/test_release_core.py::test_matches_suffix_rejects_arm64_only_wrong_version_and_project
tests/test_release_core.py::test_matches_suffix_requires_exact_sdist_name
tests/test_release_core.py::test_complete_files_for_version_accepts_both_macos_tag_orders
tests/test_release_core.py::test_complete_files_for_version_rejects_arm64_only_and_yanked_compressed_macos
tests/test_release_core.py::test_parse_json_object_strips_ansi_color
tests/test_release_core.py::test_prove_containment_writes_ahead_and_identical_records
tests/test_release_core.py::test_prove_containment_non_containing_status_is_core_lag
tests/test_release_core.py::test_prove_containment_unreadable_compare_raises
tests/test_release_core.py::test_prove_containment_falls_back_to_local_git
tests/test_release_core.py::test_parse_containment_record_and_proof
tests/test_require_tool_run.py::test_guard_script_is_executable_sh
tests/test_require_tool_run.py::test_guard_never_starts_sase
tests/test_require_tool_run.py::test_human_ci_and_finalizer_envs_run_raw
tests/test_require_tool_run.py::test_monitor_and_proc_supervisor_envs_run_raw
tests/test_require_tool_run.py::test_agent_raw_invocation_is_refused_with_three_lines
tests/test_require_tool_run.py::test_agent_wrapped_as_this_tool_for_this_root_is_allowed
tests/test_require_tool_run.py::test_agent_wrapped_as_a_different_tool_is_refused
tests/test_require_tool_run.py::test_agent_wrapped_for_a_different_project_root_is_refused
tests/test_require_tool_run.py::test_recording_failure_stays_wrapped
tests/test_require_tool_run.py::test_ad_hoc_run_never_matches_a_guarded_recipe
tests/test_require_tool_run.py::test_bypass_with_a_reason_is_allowed_with_one_line
tests/test_require_tool_run.py::test_empty_bypass_does_not_bypass
tests/test_require_tool_run.py::test_missing_sase_on_path_fails_open_with_one_line
tests/test_require_tool_run.py::test_missing_tool_name_is_a_usage_error
tests/test_require_tool_run.py::test_guarded_recipe_runs_the_guard_first[check]
tests/test_require_tool_run.py::test_guarded_recipe_runs_the_guard_first[check-full]
tests/test_require_tool_run.py::test_require_tool_run_helper_recipe_exists
tests/test_ruff_config.py::test_ruff_selects_tc004
tests/test_run_pytest_command.py::test_normalizes_invocation_relative_file_selector
tests/test_run_pytest_command.py::test_normalizes_invocation_relative_node_selector
tests/test_run_pytest_command.py::test_preserves_repo_relative_selector
tests/test_run_pytest_command.py::test_strips_just_separator_and_preserves_keyword_expression
tests/test_run_pytest_command.py::test_visual_mode_selects_visual_marker
tests/test_run_pytest_command.py::test_fast_mode_selects_not_slow_and_not_visual_marker
tests/test_run_pytest_command.py::test_cost_mode_selects_the_fast_suite_marker
tests/test_run_pytest_command.py::test_global_state_leak_detector_args_are_cost_lane_only
tests/test_run_pytest_command.py::test_ace_page_group_isolation_mode_selects_the_fast_suite_marker
tests/test_run_pytest_command.py::test_ace_page_group_isolation_mode_does_not_record_health_timings_or_cost
tests/test_run_pytest_command.py::test_ace_page_group_isolation_manifest_accepts_only_files
tests/test_run_pytest_command.py::test_ace_page_group_isolation_manifest_rejects_node_ids
tests/test_run_pytest_command.py::test_command_uses_granted_worker_count_and_worksteal_default
tests/test_run_pytest_command.py::test_loadfile_distribution_environment_fallback
tests/test_run_pytest_command.py::test_distribution_override_rejects_unsupported_modes[]
tests/test_run_pytest_command.py::test_distribution_override_rejects_unsupported_modes[load]
tests/test_run_pytest_command.py::test_distribution_override_rejects_unsupported_modes[work-steal]
tests/test_run_pytest_command.py::test_distribution_override_rejects_unsupported_modes[each]
tests/test_run_pytest_command.py::test_rejects_xdist_count_that_could_bypass_grant
tests/test_run_pytest_command.py::test_inline_snapshot_fix_disables_default_xdist
tests/test_run_pytest_command.py::test_inline_snapshot_separate_value_disables_default_xdist
tests/test_run_pytest_command.py::test_inline_snapshot_disable_preserves_default_xdist
tests/test_run_pytest_command.py::test_inline_snapshot_fix_shortcut_disables_default_xdist
tests/test_run_pytest_command.py::test_slow_mode_selects_slow_marker
tests/test_run_pytest_command.py::test_terminal_smoke_mode_selects_marker_and_stays_serial
tests/test_run_pytest_command.py::test_cov_mode_excludes_visual_tests_matching_dedicated_visual_test_job
tests/test_run_pytest_command.py::test_contexts_mode_records_which_test_ran_each_line
tests/test_run_pytest_command.py::test_contexts_mode_stays_off_the_branch_coverage_config
tests/test_run_pytest_command.py::test_contexts_mode_pins_the_faithful_coverage_core
tests/test_run_pytest_command.py::test_other_modes_leave_the_coverage_core_alone
tests/test_run_pytest_command.py::test_an_explicit_coverage_core_is_respected
tests/test_run_pytest_command.py::test_visual_flag_selects_visual_mode
tests/test_run_pytest_contention.py::test_contention_mode_runs_the_default_lane_selection
tests/test_run_pytest_contention.py::test_contention_stays_out_of_the_recorded_and_full_lane_modes
tests/test_run_pytest_contention.py::test_contention_is_unreachable_from_the_verification_recipes[check]
tests/test_run_pytest_contention.py::test_contention_is_unreachable_from_the_verification_recipes[check-full]
tests/test_run_pytest_contention.py::test_repeat_runs_neither_lease_the_gate_nor_record_health
tests/test_run_pytest_contention.py::test_repeats_run_hypothesis_with_the_profile_hosted_ci_uses
tests/test_run_pytest_contention.py::test_repeat_count_and_selector_subset_are_honoured
tests/test_run_pytest_contention.py::test_a_whole_suite_soak_gives_each_worker_its_own_shard_of_the_files
tests/test_run_pytest_contention.py::test_a_caller_chosen_scope_keeps_whole_collection_on_every_worker[explicit-path]
tests/test_run_pytest_contention.py::test_a_caller_chosen_scope_keeps_whole_collection_on_every_worker[explicit-distribution]
tests/test_run_pytest_contention.py::test_red_soak_returns_the_first_repeat_exit_status
tests/test_run_pytest_contention.py::test_stale_records_from_a_longer_soak_are_cleared
tests/test_run_pytest_contention.py::test_invalid_repeat_count_is_a_usage_error[0]
tests/test_run_pytest_contention.py::test_invalid_repeat_count_is_a_usage_error[-2]
tests/test_run_pytest_contention.py::test_invalid_repeat_count_is_a_usage_error[many]
tests/test_run_pytest_contention.py::test_numprocesses_is_rejected_with_the_lane_specific_remedy
tests/test_run_pytest_contention.py::test_worker_width_falls_back_to_the_general_knob_then_the_default
tests/test_run_pytest_contention.py::test_empty_tally_reports_the_clean_soak_as_a_result
tests/test_run_pytest_contention.py::test_recorded_failures_round_trip_deduplicated
tests/test_run_pytest_contention.py::test_recorder_writes_test_failures_and_collection_errors
tests/test_run_pytest_contention.py::test_failure_reports_are_durable_before_session_finish_and_bounded
tests/test_run_pytest_contention.py::test_failure_record_write_errors_do_not_escape_into_pytest
tests/test_run_pytest_contention.py::test_only_the_controller_registers_the_recorder
tests/test_run_pytest_contention.py::test_each_repeat_gets_its_own_progress_record_and_one_sampler_watches_all
tests/test_run_pytest_contention.py::test_an_unavailable_sampler_changes_neither_the_run_nor_its_exit_status
tests/test_run_pytest_contention.py::test_a_signalled_repeat_is_named_and_keeps_its_exit_status
tests/test_run_pytest_contention.py::test_interrupted_failure_reports_stay_separate_from_completed_tally
tests/test_run_pytest_contention.py::test_nested_contention_does_not_clear_a_parent_soak_record
tests/test_run_pytest_contention.py::test_missing_record_after_zero_exit_is_not_a_clean_repeat
tests/test_run_pytest_contention.py::test_an_interrupted_soak_still_stops_its_sampler
tests/test_run_pytest_contention.py::test_invalid_sample_interval_is_a_usage_error[0]
tests/test_run_pytest_contention.py::test_invalid_sample_interval_is_a_usage_error[soon]
tests/test_run_pytest_contention.py::test_tally_orders_frequent_nodes_first_and_keeps_repeat_indices
tests/test_run_pytest_contention.py::test_unreadable_or_foreign_records_contribute_no_nodes
tests/test_run_pytest_health.py::test_scoped_run_lands_in_the_durable_health_store
tests/test_run_pytest_health.py::test_escalated_scoped_run_is_recorded_before_the_handoff
tests/test_run_pytest_health.py::test_full_lane_arms_the_failure_recorder
tests/test_run_pytest_health.py::test_cost_lane_records_failures_but_not_probe_taxed_durations
tests/test_run_pytest_health.py::test_health_recording_can_be_switched_off
tests/test_run_pytest_main.py::test_pinned_env_vars_cover_every_key_main_sanitizes
tests/test_run_pytest_main.py::test_pinned_env_vars_cover_every_request_main_writes_for_its_plugins
tests/test_run_pytest_main.py::test_pinned_env_vars_cover_every_lane_switch_main_writes
tests/test_run_pytest_main.py::test_ambient_mode_env_vars_name_the_switch_the_contention_harness_exports
tests/test_run_pytest_main.py::test_sanitizes_commit_workflow_environment
tests/test_run_pytest_main.py::test_main_prepares_governed_environment_and_descriptors_before_exec
tests/test_run_pytest_main.py::test_main_serial_snapshot_mode_never_acquires
tests/test_run_pytest_main.py::test_main_terminal_smoke_mode_redirects_and_never_acquires
tests/test_run_pytest_main.py::test_main_rejects_invalid_distribution_before_worker_acquisition
tests/test_run_pytest_main.py::test_main_cost_mode_arms_cost_and_health_recorders
tests/test_run_pytest_main.py::test_main_cost_mode_loads_global_state_detector_without_selector
tests/test_run_pytest_main.py::test_main_ace_page_group_isolation_uses_manifest_without_recorders
tests/test_run_pytest_main.py::test_main_ace_page_group_isolation_rejects_extra_pytest_args
tests/test_run_pytest_scoped.py::test_scoped_mode_selects_fast_markers_without_xdist
tests/test_run_pytest_scoped.py::test_scoped_mode_runs_the_selection_serially_and_never_acquires
tests/test_run_pytest_scoped.py::test_scoped_mode_reports_a_failing_selection_in_the_manifest
tests/test_run_pytest_scoped.py::test_scoped_escalation_runs_the_governed_fast_lane
tests/test_run_pytest_scoped.py::test_scoped_over_budget_selection_runs_at_the_granted_width
tests/test_run_pytest_scoped.py::test_scoped_over_budget_selection_escalates_when_the_gear_is_refused
tests/test_run_pytest_scoped.py::test_scoped_change_set_escalation_is_never_offered_to_the_gear
tests/test_run_pytest_scoped.py::test_scoped_empty_selection_exits_zero_without_running_pytest
tests/test_run_pytest_scoped.py::test_scoped_mode_rejects_explicit_xdist_count
tests/test_run_pytest_scoped.py::test_scoped_mode_rejects_exact_worker_override
tests/test_run_pytest_scoped.py::test_scoped_selection_failure_is_a_usage_error
tests/test_run_pytest_scoped.py::test_scoped_gear_grant_is_recorded
tests/test_run_pytest_scoped.py::test_scoped_serial_run_records_a_single_worker_grant
tests/test_run_pytest_scoped.py::test_scoped_escalation_attributes_the_full_lane_grant
tests/test_run_pytest_tmpdir.py::test_configured_pytest_tmpdir_defaults_to_disk_backed_workspace_root
tests/test_run_pytest_tmpdir.py::test_prepare_pytest_tmpdir_honors_override
tests/test_run_pytest_tmpdir.py::test_configured_pytest_tmpdir_resolves_relative_override_from_repo
tests/test_run_pytest_tmpdir.py::test_configured_pytest_tmpdir_rejects_empty_override
tests/test_run_pytest_tmpdir.py::test_configured_pytest_tmpdir_rejects_broad_cleanup_targets[unsafe_root0]
tests/test_run_pytest_tmpdir.py::test_configured_pytest_tmpdir_rejects_broad_cleanup_targets[unsafe_root1]
tests/test_run_pytest_tmpdir.py::test_configured_pytest_tmpdir_rejects_broad_cleanup_targets[unsafe_root2]
tests/test_run_pytest_tmpdir.py::test_configured_pytest_tmpdir_rejects_broad_cleanup_targets[unsafe_root3]
tests/test_run_pytest_tmpdir.py::test_configured_pytest_tmpdir_rejects_broad_cleanup_targets[unsafe_root4]
tests/test_run_pytest_tmpdir.py::test_reaper_removes_only_stale_pytest_run_directories
tests/test_run_pytest_tmpdir.py::test_reaper_removes_stale_top_level_scratch_entries
tests/test_run_pytest_tmpdir.py::test_reaper_preserves_run_with_fresh_lock
tests/test_run_pytest_tmpdir.py::test_reaper_ignores_cleanup_races
tests/test_run_pytest_tmpdir.py::test_sibling_reaper_removes_stale_runs
tests/test_run_pytest_tmpdir.py::test_sibling_reaper_preserves_fresh_and_locked_runs
tests/test_run_pytest_tmpdir.py::test_sibling_reaper_preserves_non_matching_names_and_symlinks
tests/test_run_pytest_tmpdir.py::test_prepare_pytest_tmpdir_override_disables_sibling_reaping
tests/test_run_pytest_tmpdir.py::test_sibling_reaper_removes_empty_stale_root
tests/test_run_pytest_tmpdir.py::test_sibling_reaper_keeps_empty_fresh_root
tests/test_run_pytest_workers.py::test_parallel_grant_uses_actual_lease_grant
tests/test_run_pytest_workers.py::test_exact_worker_override_requests_exact_governed_capacity
tests/test_run_pytest_workers.py::test_worker_override_must_be_positive[]
tests/test_run_pytest_workers.py::test_worker_override_must_be_positive[0]
tests/test_run_pytest_workers.py::test_worker_override_must_be_positive[-1]
tests/test_run_pytest_workers.py::test_worker_override_must_be_positive[many]
tests/test_run_pytest_workers.py::test_disabled_gate_skips_acquisition
tests/test_run_pytest_workers.py::test_uncorroborated_bypass_cannot_outgrow_the_host_budget
tests/test_run_pytest_workers.py::test_automatic_bypass_clamps_to_the_host_budget
tests/test_run_pytest_workers.py::test_explicit_slots_are_the_supported_route_for_a_wide_run
tests/test_run_pytest_workers.py::test_corroborated_exemption_grants_the_full_width_untouched[SASE_TEST_GATE_GOVERNED]
tests/test_run_pytest_workers.py::test_corroborated_exemption_grants_the_full_width_untouched[PYTEST_XDIST_WORKER]
tests/test_run_pytest_workers.py::test_corroborated_automatic_exemption_takes_the_range_ceiling
tests/test_run_pytest_workers.py::test_lease_grant_is_recorded_to_the_demand_channel
tests/test_run_pytest_workers.py::test_acquire_timeout_records_a_refusal_and_reraises
tests/test_run_pytest_workers.py::test_acquire_capacity_mismatch_records_no_grant
tests/test_run_pytest_workers.py::test_bypass_grant_is_recorded
tests/test_run_pytest_workers.py::test_descendant_exemption_records_nothing
tests/test_run_pytest_workers.py::test_sanitize_pops_the_demand_channel
tests/test_rust_install_cleanup.py::test_purge_sase_core_rs_extensions_removes_shadowing_native_artifacts
tests/test_rust_install_cleanup.py::test_purge_sase_core_rs_extensions_keeps_artifacts_newer_than_marker
tests/test_sase_bead_tool.py::test_symvision_status_show_retries_transient_failure
tests/test_sase_bead_tool.py::test_symvision_status_show_preserves_persistent_failure
tests/test_sase_bead_tool.py::test_symvision_status_show_truncates_to_primary_status_line
tests/test_sase_bead_tool.py::test_non_status_show_invocations_delegate_without_retry
tests/test_sase_core_rs_at_reference_file_gate_smoke_tool.py::test_installed_core_at_reference_file_gate
tests/test_sase_core_rs_at_reference_file_gate_smoke_tool.py::test_at_reference_file_gate_smoke_requires_complete_binding_family
tests/test_sase_core_rs_bead_resolution_smoke_tool.py::test_installed_core_typed_resolution_round_trip
tests/test_sase_core_rs_feature_flag_state_smoke_tool.py::test_installed_core_feature_flag_state_round_trip
tests/test_sase_core_rs_feature_flag_state_smoke_tool.py::test_feature_flag_state_smoke_requires_complete_binding_family
tests/test_sase_core_rs_glossary_line_break_smoke_tool.py::test_installed_core_glossary_line_break_matching
tests/test_sase_core_rs_glossary_line_break_smoke_tool.py::test_glossary_line_break_smoke_requires_compile_binding
tests/test_sase_core_rs_plan_header_smoke_tool.py::test_installed_core_plan_header_round_trip
tests/test_sase_core_rs_plan_header_smoke_tool.py::test_plan_header_smoke_requires_complete_binding_family
tests/test_sase_core_rs_telemetry_smoke_tool.py::test_declared_minimum_tracks_pyproject_dependency
tests/test_sase_core_rs_telemetry_smoke_tool.py::test_declared_minimum_parses_exact_pin
tests/test_sase_core_rs_telemetry_smoke_tool.py::test_declared_minimum_parses_inclusive_floor
tests/test_sase_core_rs_telemetry_smoke_tool.py::test_declared_minimum_requires_inclusive_floor
tests/test_sase_core_rs_telemetry_smoke_tool.py::test_installed_core_telemetry_round_trip
tests/test_sase_core_wheel_cache_tool.py::test_key_changes_when_committed_crate_inputs_change
tests/test_sase_core_wheel_cache_tool.py::test_dirty_checkout_is_not_cacheable[wheel-release]
tests/test_sase_core_wheel_cache_tool.py::test_dirty_checkout_is_not_cacheable[lsp-dev-update]
tests/test_sase_core_wheel_cache_tool.py::test_untracked_target_directory_is_ignored
tests/test_sase_core_wheel_cache_tool.py::test_store_and_lookup_round_trip_cached_wheel
tests/test_sase_core_wheel_cache_tool.py::test_prune_keeps_cache_bounded
tests/test_sase_core_wheel_cache_tool.py::test_lsp_store_lookup_and_eviction
tests/test_sase_core_wheel_cache_tool.py::test_lsp_store_builds_macro_crate_when_present
tests/test_sase_core_wheel_cache_tool.py::test_lsp_key_separates_profile_and_toolchain
tests/test_sase_core_wheel_cache_tool.py::test_lsp_store_rechecks_after_waiting_for_identity_lock
tests/test_sase_core_wheel_cache_tool.py::test_lsp_store_builds_after_lock_timeout
tests/test_sase_migrate_statuses.py::test_migrate_statuses_updates_canonical_sase_files
tests/test_sase_migrate_statuses.py::test_migrate_statuses_still_updates_legacy_gp_files
tests/test_sase_migrate_statuses.py::test_migrate_statuses_dry_run_does_not_modify_sase_file
tests/test_sase_turn_terminology.py::test_current_source_avoids_shell_concept_identifiers
tests/test_sase_turn_terminology.py::test_current_source_avoids_stale_shell_concept_phrases
tests/test_sase_turn_terminology.py::test_current_docs_skills_and_memory_avoid_stale_shell_phrases
tests/test_sdd_canonical_layout.py::test_active_sources_and_docs_use_only_canonical_plan_paths
tests/test_sdd_canonical_layout.py::test_operational_tests_use_only_canonical_plan_paths
tests/test_setup_required_plugins_tool.py::test_tool_script_is_executable
tests/test_setup_required_plugins_tool.py::test_env_name_mirrors_linked_repo_env_convention
tests/test_setup_required_plugins_tool.py::test_import_module_name_normalizes_separators
tests/test_setup_required_plugins_tool.py::test_linked_checkout_dir_prefers_env_var_override
tests/test_setup_required_plugins_tool.py::test_linked_checkout_dir_falls_back_to_workspace_path
tests/test_setup_required_plugins_tool.py::test_linked_checkout_dir_returns_none_when_dangling
tests/test_setup_required_plugins_tool.py::test_linked_repo_names_reads_repos_linked_entries
tests/test_setup_required_plugins_tool.py::test_build_plan_splits_name_from_version_specifier
tests/test_setup_required_plugins_tool.py::test_install_requirement_prefers_editable_checkout
tests/test_setup_required_plugins_tool.py::test_install_requirement_uses_pypi_with_the_declared_specifier
tests/test_setup_required_plugins_tool.py::test_install_requirement_does_not_fall_back_to_git_when_pypi_misses
tests/test_setup_required_plugins_tool.py::test_install_requirement_does_not_mask_a_real_resolution_conflict
tests/test_setup_required_plugins_tool.py::test_verify_import_uses_a_fresh_subprocess_not_in_process_import
tests/test_setup_required_plugins_tool.py::test_verify_import_reports_the_failure_tail
tests/test_setup_required_plugins_tool.py::test_ensure_requirement_repairs_a_dangling_install_on_verify_failure
tests/test_setup_required_plugins_tool.py::test_ensure_requirement_fails_when_still_broken_after_reinstall
tests/test_setup_required_plugins_tool.py::test_failure_message_suggests_repo_open_for_a_linked_plugin
tests/test_setup_required_plugins_tool.py::test_failure_message_suggests_uv_install_for_an_unlinked_plugin
tests/test_setup_required_plugins_tool.py::test_main_returns_zero_without_installing_when_nothing_is_required
tests/test_suite_gate.py::test_configure_acquires_exact_numeric_controller_request
tests/test_suite_gate.py::test_configure_resolves_automatic_xdist_requests[auto]
tests/test_suite_gate.py::test_configure_resolves_automatic_xdist_requests[logical]
tests/test_suite_gate.py::test_configure_exemptions[environment0-2]
tests/test_suite_gate.py::test_configure_exemptions[environment1-2]
tests/test_suite_gate.py::test_configure_exemptions[environment2-2]
tests/test_suite_gate.py::test_configure_exemptions[environment3-None]
tests/test_suite_gate.py::test_configure_exemptions[environment4-0]
tests/test_suite_gate.py::test_configure_exemptions[environment5-1]
tests/test_suite_gate.py::test_configure_exemptions[environment6-0]
tests/test_suite_gate.py::test_configure_exemptions[environment7-1]
tests/test_suite_gate.py::test_descendant_exemption_requires_a_real_ancestor_lease[environment0-False]
tests/test_suite_gate.py::test_descendant_exemption_requires_a_real_ancestor_lease[environment1-True]
tests/test_suite_gate.py::test_descendant_exemption_requires_a_real_ancestor_lease[environment2-True]
tests/test_suite_gate.py::test_descendant_exemption_requires_a_real_ancestor_lease[environment3-True]
tests/test_suite_gate.py::test_descendant_exemption_requires_a_real_ancestor_lease[environment4-False]
tests/test_suite_gate.py::test_configure_uses_effective_tx_count_and_maxprocesses
tests/test_suite_gate_budget.py::test_default_budget_arithmetic[64-64-32]
tests/test_suite_gate_budget.py::test_default_budget_arithmetic[8-64-7]
tests/test_suite_gate_budget.py::test_default_budget_arithmetic[64-10-2]
tests/test_suite_gate_budget.py::test_default_budget_arithmetic[2-64-1]
tests/test_suite_gate_budget.py::test_default_budget_arithmetic[None-64-1]
tests/test_suite_gate_budget.py::test_default_budget_arithmetic[64-None-4]
tests/test_suite_gate_budget.py::test_default_budget_arithmetic[4-14-3]
tests/test_suite_gate_budget.py::test_meminfo_missing_or_malformed_is_unavailable[MemTotal: 123 kB\n]
tests/test_suite_gate_budget.py::test_meminfo_missing_or_malformed_is_unavailable[MemAvailable:\n]
tests/test_suite_gate_budget.py::test_meminfo_missing_or_malformed_is_unavailable[MemAvailable: nope kB\n]
tests/test_suite_gate_budget.py::test_meminfo_missing_or_malformed_is_unavailable[MemAvailable: 100 MB\n]
tests/test_suite_gate_budget.py::test_meminfo_missing_or_malformed_is_unavailable[MemAvailable: -1 kB\n]
tests/test_suite_gate_budget.py::test_meminfo_reads_available_kib
tests/test_suite_gate_budget.py::test_explicit_budget_override_and_invalid_values
tests/test_suite_gate_budget.py::test_automatic_range_clamps_defaults_and_validates_overrides
tests/test_suite_gate_lease.py::test_floor_acquisition_grows_greedily_and_records_metadata
tests/test_suite_gate_lease.py::test_release_restores_inherited_environment
tests/test_suite_gate_lease.py::test_scaled_leases_share_capacity_without_exceeding_pool
tests/test_suite_gate_lease.py::test_default_automatic_range_keeps_room_for_a_peer_full_run
tests/test_suite_gate_lease.py::test_simultaneous_leases_never_exceed_pool
tests/test_suite_gate_lease.py::test_conflicting_explicit_capacity_fails_while_pool_is_active
tests/test_suite_gate_lease.py::test_partial_attempt_rolls_back_instead_of_hoarding
tests/test_suite_gate_lease.py::test_exact_request_larger_than_pool_fails_actionably
tests/test_suite_gate_lease.py::test_wait_and_timeout_deduplicate_holder_metadata
tests/test_suite_gate_lease.py::test_waiter_is_admitted_promptly_after_release
tests/test_suite_gate_lease.py::test_fifo_ticket_reserves_floor_and_bounds_backfill
tests/test_suite_gate_lease.py::test_tokens_are_reacquirable_after_exec_holder_is_sigkilled
tests/test_suite_gate_reclaim.py::test_holder_reclaim_reason_bounds[0.0-0.0-10.0-30.0-100.0-None]
tests/test_suite_gate_reclaim.py::test_holder_reclaim_reason_bounds[0.0-0.0-30.0-30.0-100.0-stale-heartbeat]
tests/test_suite_gate_reclaim.py::test_holder_reclaim_reason_bounds[0.0-29.0-30.0-30.0-100.0-None]
tests/test_suite_gate_reclaim.py::test_holder_reclaim_reason_bounds[0.0-29.0-100.0-30.0-90.0-max-hold]
tests/test_suite_gate_reclaim.py::test_holder_reclaim_reason_bounds[0.0-0.0-30.0-0.0-100.0-None]
tests/test_suite_gate_reclaim.py::test_holder_reclaim_reason_bounds[0.0-0.0-100.0-30.0-0.0-stale-heartbeat]
tests/test_suite_gate_reclaim.py::test_holder_reclaim_reason_bounds[0.0-0.0-100.0-0.0-0.0-None]
tests/test_suite_gate_reclaim.py::test_holder_reclaim_reason_uses_started_when_heartbeat_missing
tests/test_suite_gate_reclaim.py::test_progress_updates_sidecar_and_token_heartbeat
tests/test_suite_gate_reclaim.py::test_timeout_message_flags_a_stale_holder
tests/test_suite_gate_reclaim.py::test_waiter_reclaims_stale_live_holder
tests/test_suite_gate_reclaim.py::test_dead_waiter_ticket_is_reclaimed
tests/test_suite_gate_reclaim.py::test_waiter_ticket_uses_process_identity_to_detect_pid_reuse
tests/test_suite_gate_reclaim.py::test_watchdog_releases_a_stale_grant
tests/test_suite_gate_reclaim.py::test_fresh_heartbeat_is_not_reclaimed
tests/test_suite_gate_reclaim.py::test_max_hold_reclaims_even_with_fresh_heartbeat
tests/test_timezone_display_guard.py::test_no_system_clock_display_sites
tests/test_tool_adoption_report_tool.py::test_classify[just check-raw]
tests/test_tool_adoption_report_tool.py::test_classify[just check 2>&1 | tail -150-raw]
tests/test_tool_adoption_report_tool.py::test_classify[sase tool run check-full-wrapped]
tests/test_tool_adoption_report_tool.py::test_classify[sase tool run -q -T 5 check-wrapped]
tests/test_tool_adoption_report_tool.py::test_classify[command4-raw]
tests/test_tool_adoption_report_tool.py::test_classify[bash -lc 'sase tool run check'-wrapped]
tests/test_tool_adoption_report_tool.py::test_classify[just check && echo done-ambiguous]
tests/test_tool_adoption_report_tool.py::test_classify[just check | grep FAIL-ambiguous]
tests/test_tool_adoption_report_tool.py::test_classify[just lint-other]
tests/test_tool_adoption_report_tool.py::test_classify[SASE_TOOL_BYPASS='stale install' just check-bypassed]
tests/test_tool_adoption_report_tool.py::test_classify[SASE_TOOL_BYPASS=x just check-full-bypassed]
tests/test_tool_adoption_report_tool.py::test_classify[SASE_TOOL_BYPASS=x just check 2>&1 | tail -20-bypassed]
tests/test_tool_adoption_report_tool.py::test_classify[bash -lc 'SASE_TOOL_BYPASS=x just check'-bypassed]
tests/test_tool_adoption_report_tool.py::test_classify[SASE_TOOL_BYPASS=x sase tool run check-wrapped]
tests/test_tool_adoption_report_tool.py::test_classify[SASE_TOOL_BYPASS= just check-other]
tests/test_tool_adoption_report_tool.py::test_classify[FOO=1 just check-other]
tests/test_tool_adoption_report_tool.py::test_classify[SASE_TOOL_BYPASS=x just check && echo done-ambiguous]
tests/test_tool_adoption_report_tool.py::test_report_pairs_per_file_and_computes_shares
tests/test_tool_adoption_report_tool.py::test_zero_denominator_is_none
tests/test_tool_adoption_report_tool.py::test_refusal_followed_by_wrapped_call_counts
tests/test_tool_adoption_report_tool.py::test_refusal_without_followup_wrapped_call_does_not_count
tests/test_tool_adoption_report_tool.py::test_non_guard_exit_2_is_not_a_refusal
tests/test_tool_adoption_report_tool.py::test_bypassed_heavy_calls_are_reported
tests/test_tool_adoption_report_tool.py::test_window_filters_by_each_call_timestamp_not_file_mtime
tests/test_tool_adoption_report_tool.py::test_undated_calls_are_counted_not_guessed
tests/test_validate_changelog_tool.py::test_repo_changelog_passes
tests/test_validate_changelog_tool.py::test_unreleased_heading_fails
tests/test_validate_changelog_tool.py::test_stray_second_level_heading_fails
tests/test_validate_changelog_tool.py::test_malformed_version_heading_fails
tests/test_validate_changelog_tool.py::test_generated_changelog_passes
tests/test_validate_changelog_tool.py::test_heading_inside_fenced_code_block_passes
tests/test_validate_dependency_group_tool.py::test_dependency_group_validation_passes_for_installed_dev_group
tests/test_validate_dependency_group_tool.py::test_dependency_group_validation_fails_for_unknown_group
tests/test_validate_dependency_group_tool.py::test_dependency_group_validation_fails_for_missing_dependency
tests/test_validate_sase_core_rs_contracts_fleet_tool.py::test_validate_sase_core_rs_requires_stats_v8_commit_and_truncation_fields
tests/test_validate_sase_core_rs_contracts_fleet_tool.py::test_validate_sase_core_rs_requires_runner_capacity_candidate_decision
tests/test_validate_sase_core_rs_contracts_fleet_tool.py::test_validate_sase_core_rs_requires_capacity_only_claim_owner_key
tests/test_validate_sase_core_rs_contracts_fleet_tool.py::test_validate_sase_core_rs_requires_weighted_fleet_summary_fields
tests/test_validate_sase_core_rs_contracts_provider_tool.py::test_validate_sase_core_rs_requires_provider_disable_first_writer
tests/test_validate_sase_core_rs_contracts_provider_tool.py::test_validate_sase_core_rs_requires_provider_usage_store
tests/test_validate_sase_core_rs_contracts_provider_tool.py::test_validate_sase_core_rs_requires_provider_priority_routing
tests/test_validate_sase_core_rs_contracts_tool.py::test_validate_proc_lifecycle_contract_passes_for_schema_v3_transitions
tests/test_validate_sase_core_rs_contracts_tool.py::test_validate_proc_lifecycle_contract_fails_on_stale_reserve_schema
tests/test_validate_sase_core_rs_contracts_tool.py::test_validate_sase_core_rs_requires_current_artifact_ref_contract
tests/test_validate_sase_core_rs_contracts_tool.py::test_validate_sase_core_rs_requires_vcs_log_wire_schema_four
tests/test_validate_sase_core_rs_contracts_tool.py::test_validate_sase_core_rs_requires_editor_snippet_catalog_schema_two
tests/test_validate_sase_core_rs_contracts_tool.py::test_validate_sase_core_rs_requires_expected_finalizer_schema
tests/test_validate_sase_core_rs_contracts_tool.py::test_validate_sase_core_rs_requires_singular_skill_contract
tests/test_validate_sase_core_rs_contracts_tool.py::test_validate_macro_choice_contracts_passes_when_bindings_missing
tests/test_validate_sase_core_rs_contracts_tool.py::test_validate_macro_choice_contracts_passes_for_contract_behavior
tests/test_validate_sase_core_rs_contracts_tool.py::test_validate_macro_choice_contracts_fails_on_stale_order
tests/test_validate_sase_core_rs_environment_tool.py::test_validate_installed_version_fails_when_below_the_pyproject_floor
tests/test_validate_sase_core_rs_environment_tool.py::test_validate_installed_version_fails_when_it_disagrees_with_the_checkout
tests/test_validate_sase_core_rs_environment_tool.py::test_validate_installed_version_passes_in_range_and_in_agreement
tests/test_validate_sase_core_rs_environment_tool.py::test_validate_installed_version_only_enforces_the_floor_not_the_ceiling
tests/test_validate_sase_core_rs_environment_tool.py::test_validate_axe_chop_guard_providers_passes_when_core_accepts_every_provider
tests/test_validate_sase_core_rs_environment_tool.py::test_validate_axe_chop_guard_providers_fails_when_core_rejects_agent_runners
tests/test_validate_sase_core_rs_environment_tool.py::test_validate_axe_chop_guard_providers_fails_on_schema_drift
tests/test_validate_sase_core_rs_environment_tool.py::test_validate_axe_chop_guard_providers_degrades_gracefully_without_raising
tests/test_validate_sase_core_rs_prompt_tool.py::test_validate_sase_core_rs_requires_prompt_stash_lifecycle_bindings
tests/test_validate_sase_core_rs_prompt_tool.py::test_validate_sase_core_rs_requires_prompt_stash_lifecycle_wire_schema
tests/test_validate_sase_core_rs_prompt_tool.py::test_validate_sase_core_rs_probes_prompt_stash_lifecycle_contract
tests/test_validate_sase_core_rs_prompt_tool.py::test_validate_sase_core_rs_requires_prompt_prediction_bindings
tests/test_validate_sase_core_rs_prompt_tool.py::test_validate_sase_core_rs_probes_prompt_prediction_contract
tests/test_validate_sase_core_rs_runtime_tool.py::test_validate_sase_core_rs_requires_footprint_bindings
tests/test_validate_sase_core_rs_runtime_tool.py::test_validate_sase_core_rs_requires_footprint_wire_schema
tests/test_validate_sase_core_rs_runtime_tool.py::test_validate_sase_core_rs_requires_telemetry_bindings
tests/test_validate_sase_core_rs_runtime_tool.py::test_validate_sase_core_rs_requires_disk_inventory_bindings
tests/test_validate_sase_core_rs_runtime_tool.py::test_validate_sase_core_rs_requires_disk_inventory_wire_schema
tests/test_validate_sase_core_rs_runtime_tool.py::test_validate_sase_core_rs_requires_gate_decision_lifecycle_contract
tests/test_validate_sase_core_rs_runtime_tool.py::test_validate_sase_core_rs_requires_question_round_contract
tests/test_validate_sase_core_rs_runtime_tool.py::test_validate_sase_core_rs_requires_proc_store_bindings
tests/test_validate_sase_core_rs_runtime_tool.py::test_validate_sase_core_rs_requires_proc_lifecycle_bindings
tests/test_validate_sase_core_rs_runtime_tool.py::test_validate_sase_core_rs_requires_output_variable_history_bindings
tests/test_validate_sase_core_rs_runtime_tool.py::test_validate_sase_core_rs_requires_agent_stats_work_bindings
tests/test_validate_sase_core_rs_runtime_tool.py::test_validate_sase_core_rs_requires_cleanup_wire_version_binding
tests/test_validate_sase_core_rs_runtime_tool.py::test_validate_sase_core_rs_requires_git_lock_bindings
tests/test_validate_sase_core_rs_runtime_tool.py::test_validate_sase_core_rs_requires_vcs_log_bindings
tests/test_validate_sase_core_rs_runtime_tool.py::test_validate_sase_core_rs_requires_snippet_session_binding
tests/test_validate_sase_core_rs_runtime_tool.py::test_validate_sase_core_rs_requires_finalizer_bindings
tests/test_validate_sase_core_rs_runtime_tool.py::test_validate_sase_core_rs_requires_tool_run_handoff_bindings
tests/test_validate_sase_core_rs_runtime_tool.py::test_validate_sase_core_rs_probes_tool_run_handoff_contract
tests/test_validate_sase_core_rs_tool.py::test_validate_sase_core_rs_requires_artifact_read_query_contract
tests/test_validate_sase_core_rs_tool.py::test_validate_sase_core_rs_requires_plan_validation_bindings
tests/test_validate_sase_core_rs_tool.py::test_validate_sase_core_rs_requires_artifact_link_bindings
tests/test_validate_sase_core_rs_tool.py::test_validate_sase_core_rs_requires_link_location_bindings
tests/test_validate_sase_core_rs_tool.py::test_validate_sase_core_rs_requires_continuation_resume_retention_bindings
tests/test_validate_sase_core_rs_tool.py::test_validate_sase_core_rs_requires_bead_action_bindings
tests/test_validate_sase_core_rs_tool.py::test_validate_sase_core_rs_probes_artifact_link_event_contract
tests/test_validate_sase_core_rs_tool.py::test_validate_sase_core_rs_requires_bead_link_projection_batch_binding
tests/test_validate_sase_core_rs_tool.py::test_validate_sase_core_rs_requires_machine_setup_bindings
tests/test_validate_sase_core_rs_tool.py::test_validate_sase_core_rs_requires_pending_commit_checkpoint_bindings
tests/test_validate_sase_core_rs_tool.py::test_validate_sase_core_rs_requires_artifact_context_query_bindings
tests/test_validate_sase_core_rs_tool.py::test_validate_sase_core_rs_requires_bead_link_mutation_bindings
tests/test_validate_sase_core_rs_tool.py::test_validate_sase_core_rs_requires_feature_flag_state_bindings
tests/test_validate_sase_core_rs_tool.py::test_validate_sase_core_rs_requires_fleet_contract_bindings
tests/test_validate_sase_core_rs_tool.py::test_validate_sase_core_rs_requires_project_onboarding_bindings
tests/test_validate_sase_core_rs_tool.py::test_validate_sase_core_rs_requires_inline_code_binding
tests/test_validate_sase_core_rs_tool.py::test_validate_sase_core_rs_requires_fenced_code_bindings
tests/test_validate_sase_core_rs_tool.py::test_validate_sase_core_rs_requires_prompt_archive_bindings
tests/test_validate_sase_core_rs_tool.py::test_validate_sase_core_rs_requires_run_trash_bindings
tests/test_validate_sase_core_rs_tool.py::test_validate_sase_core_rs_run_trash_wire_schema
tests/test_validate_sase_core_rs_version_tool.py::test_sase_core_rs_version_validation_passes_when_source_is_in_range
tests/test_validate_sase_core_rs_version_tool.py::test_sase_core_rs_version_validation_fails_when_source_is_behind
tests/test_validate_sase_core_rs_version_tool.py::test_sase_core_rs_version_validation_fails_when_source_hits_upper_bound
tests/test_validate_sase_core_rs_version_tool.py::test_exact_pin_classifies_behind
tests/test_validate_sase_core_rs_version_tool.py::test_exact_pin_classifies_ahead
tests/test_validate_sase_core_rs_version_tool.py::test_exact_pin_passes_when_source_matches
tests/test_validate_sase_core_rs_version_tool.py::test_sase_core_rs_version_validation_reports_missing_cargo_toml
tests/test_validate_sase_core_rs_version_tool.py::test_sase_core_rs_version_validation_reports_missing_dependency
tests/test_validate_sase_core_rs_version_tool.py::test_sase_core_rs_version_validation_reports_malformed_specifier
tests/test_validate_sase_core_rs_version_tool.py::test_sase_core_rs_version_validation_reports_malformed_source_version
tests/test_validate_sase_core_rs_version_tool.py::test_published_minimum_validation_checks_exact_pypi_version
tests/test_validate_sase_core_rs_version_tool.py::test_published_minimum_cli_does_not_require_core_checkout
tests/test_validate_sase_core_rs_version_tool.py::test_published_minimum_validation_rejects_unpublished_version
tests/test_validate_sase_core_rs_version_tool.py::test_published_minimum_validation_requires_inclusive_floor
tests/test_validate_test_environment_tool.py::test_cached_verdict_skips_validator_until_lockfile_changes
tests/test_validate_test_environment_tool.py::test_venv_metadata_change_and_force_env_revalidate
tests/test_validate_test_environment_tool.py::test_fingerprint_inputs_covers_every_escalating_bucket
tests/test_validate_test_environment_tool.py::test_fingerprint_inputs_are_independent_per_bucket
tests/test_validate_test_environment_tool.py::test_input_fingerprint_composite_still_reflects_every_bucket
tests/test_validate_test_environment_tool.py::test_extension_fingerprint_finds_the_nested_extension
tests/test_validate_test_environment_tool.py::test_extension_fingerprint_follows_editable_pth_target
tests/test_validate_test_environment_tool.py::test_extension_fingerprint_is_content_based_not_stat_based
tests/test_validate_test_environment_tool.py::test_core_version_behind_verdict_sets_bit_16_not_bit_1
tests/test_validate_test_environment_tool.py::test_core_version_ahead_verdict_sets_bit_1_not_bit_16
tests/test_validate_test_environment_tool.py::test_editable_extension_rebuild_invalidates_cached_core_binding_failure
tests/test_validate_test_environment_tool.py::test_matching_stamp_sets_no_core_source_bit
tests/test_validate_test_environment_tool.py::test_new_commit_sets_core_source_stale_bit
tests/test_validate_test_environment_tool.py::test_dirty_edit_under_crates_sets_core_source_stale_bit
tests/test_validate_test_environment_tool.py::test_dirty_edit_under_sase_core_crate_sets_core_source_stale_bit
tests/test_validate_test_environment_tool.py::test_untracked_file_under_sase_core_crate_sets_core_source_stale_bit
tests/test_validate_test_environment_tool.py::test_missing_stamp_sets_core_source_stale_bit
tests/test_validate_test_environment_tool.py::test_prebuilt_wheel_skips_core_source_check
tests/test_validate_test_environment_tool.py::test_core_source_bucket_is_recorded_but_not_escalating
tests/test_validate_test_environment_tool.py::test_cache_written_at_old_schema_version_is_rejected


═══════════════════════════════ inline-snapshot ════════════════════════════════
INFO: inline-snapshot was disabled because you used xdist. This means that tests
with snapshots will continue to run, but snapshot(x) will only return x and 
inline-snapshot will not be able to fix snapshots or generate reports.


==================================== ERRORS ====================================
__________ ERROR collecting tests/agents_sync/test_publication_job.py __________
ImportError while importing test module '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/tests/agents_sync/test_publication_job.py'.
Hint: make sure your test modules/packages have valid Python names.
Traceback:
tests/agents_sync/test_publication_job.py:42: in <module>
    from tests.agents_sync._publication_job_targets import (
E   ImportError: cannot import name 'test_skipped_target_with_queued_row_counts_one_error_and_stays_visible' from 'tests.agents_sync._publication_job_targets' (/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/tests/agents_sync/_publication_job_targets.py)
=============================== warnings summary ===============================
.venv/lib/python3.14/site-packages/_pytest/config/__init__.py:852
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.14/site-packages/_pytest/config/__init__.py:852: PytestAssertRewriteWarning: Module already imported so cannot be rewritten; tests.ace.tui.command_line._completion_sources_shared
    self.import_plugin(import_spec)

.venv/lib/python3.14/site-packages/_pytest/config/__init__.py:852
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.14/site-packages/_pytest/config/__init__.py:852: PytestAssertRewriteWarning: Module already imported so cannot be rewritten; tests.ace.tui._bench_tui_jk_helpers
    self.import_plugin(import_spec)

.venv/lib/python3.14/site-packages/_pytest/config/__init__.py:852
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.14/site-packages/_pytest/config/__init__.py:852: PytestAssertRewriteWarning: Module already imported so cannot be rewritten; tests.monitor._no_new_receipt
    self.import_plugin(import_spec)

.venv/lib/python3.14/site-packages/_pytest/config/__init__.py:852
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.14/site-packages/_pytest/config/__init__.py:852: PytestAssertRewriteWarning: Module already imported so cannot be rewritten; tests._axe_lumberjack_fixtures
    self.import_plugin(import_spec)

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
=========================== short test summary info ============================
ERROR tests/agents_sync/test_publication_job.py
!!!!!!!!!!!!!!!!!!!! Interrupted: 1 error during collection !!!!!!!!!!!!!!!!!!!!
1165/65478 tests collected (64313 deselected), 1 error in 52.68s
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

tests/ace/tui/test_agent_archive_controller_lookup.py::test_queued_explicit_open_drains_on_idle_tick
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/selectors.py:336: RuntimeWarning: coroutine '_run_archive_request' was never awaited
    def __init__(self):
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/ace/tui/test_agent_archive_detail_ownership.py::test_incremental_defer_skips_inbox_work_while_archive_owns_panel
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/src/sase/config/loading.py:92: RuntimeWarning: coroutine '_run_archive_request' was never awaited
    payload = binding(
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
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/tests/sdd/test_artifact_link_event_acceptance_process_death.py:57: DeprecationWarning: This process (pid=57375) is multi-threaded, use of fork() may lead to deadlocks in the child.
    child = os.fork()

tests/test_procs_supervisor.py::test_starter_exit_does_not_kill_a_released_proc
  <frozen os>:898: DeprecationWarning: This process (pid=57389) is multi-threaded, use of fork() may lead to deadlocks in the child.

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

tests/test_axe_run_agent_runner_deferred_workspace_flow.py::TestDeferredWorkspaceFlow::test_combined_wait_runs_dependencies_then_gate_then_claim
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:924: RuntimeWarning: tests/test_axe_run_agent_runner_deferred_workspace_flow.py::TestDeferredWorkspaceFlow::test_combined_wait_runs_dependencies_then_gate_then_claim changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/ace/tui/command_line/test_panel_shell_pilot.py::test_grammar_ready_refreshes_open_empty_panel_without_a_keystroke
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/src/sase/config/loading.py:92: RuntimeWarning: coroutine '_recheck_grammar_key' was never awaited
    payload = binding(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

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

tests/ace/tui/command_line/test_panel_shell_pilot.py::test_real_input_history_filters_prefix_and_resets_new_walk
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.14/site-packages/_pytest/unraisableexception.py:67: PytestUnraisableExceptionWarning: Exception ignored while finalizing coroutine <coroutine object _record_history_async.<locals>._record at 0x7f870eb67a70>: None
  
  Traceback (most recent call last):
    File "<string>", line 1, in <lambda>
  KeyError: '__import__'
  
  
    warnings.warn(pytest.PytestUnraisableExceptionWarning(msg))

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

tests/ace/tui/command_line/test_panel_shell_submit.py::test_tail_polling_never_touches_message_pump
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/tests/ace/tui/command_line/test_panel_shell_submit.py:175: DeprecationWarning: 'asyncio.iscoroutinefunction' is deprecated and slated for removal in Python 3.16; use inspect.iscoroutinefunction() instead
    assert asyncio.iscoroutinefunction(CommandLineTranscript._tail_loop)

tests/test_axe_runner_workspace_reclone.py::TestRecreateEndToEnd::test_forced_verify_failure_recreates_then_launch_prep_succeeds
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:924: RuntimeWarning: tests/test_axe_runner_workspace_reclone.py::TestRecreateEndToEnd::test_forced_verify_failure_recreates_then_launch_prep_succeeds changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/footprint/test_tui.py::test_bump_resets_cached_state_after_fork
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/tests/footprint/test_tui.py:110: DeprecationWarning: This process (pid=57363) is multi-threaded, use of fork() may lead to deadlocks in the child.
    child = os.fork()

tests/ace/tui/command_line/test_run_policies.py::test_foreground_submit_runs_in_terminal_and_records
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/json/decoder.py:361: RuntimeWarning: coroutine 'CommandLineScreenSubmissionMixin._record_local_history.<locals>._record' was never awaited
    obj, end = self.scan_once(s, idx)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/ace/tui/command_line/test_transcript_blocks_actions.py::test_v_opens_pager_for_selected_block
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.14/site-packages/_pytest/unraisableexception.py:67: PytestUnraisableExceptionWarning: Exception ignored while finalizing coroutine <coroutine object CommandLineScreenSubmissionMixin._submit_worker at 0x7f873d7901d0>: None
  
  Traceback (most recent call last):
    File "<string>", line 1, in <lambda>
  KeyError: '__import__'
  
  
    warnings.warn(pytest.PytestUnraisableExceptionWarning(msg))

tests/ace/tui/command_line/test_transcript_blocks_actions.py::test_p_opens_procs_with_focus_target
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/json/decoder.py:361: RuntimeWarning: coroutine 'CommandLineScreen._load_tail_worker' was never awaited
    obj, end = self.scan_once(s, idx)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/ace/tui/command_line/test_transcript_scroll.py::test_panel_opens_anchored_at_bottom
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/src/sase/main/parser_gettext.py:54: RuntimeWarning: coroutine 'CommandLineScreenSubmissionMixin._submit_worker' was never awaited
    tuple(os.environ.get(key) for key in _GETTEXT_ENV_KEYS)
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

tests/history/test_continuation_replay_hydration_retry.py::test_retry_then_fork_replay_end_to_end
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:924: RuntimeWarning: tests/history/test_continuation_replay_hydration_retry.py::test_retry_then_fork_replay_end_to_end changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/ace/tui/test_agent_archive_column_actions_interaction.py::test_J_and_K_switch_pulse_and_list_focus_without_moving_the_inbox
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/src/sase/ace/tui/actions/agents/_archive_controller_build_query.py:84: RuntimeWarning: coroutine 'AgentMetadataPagerMixin._open_agent_metadata_pager' was never awaited
    dict(row) for row in payload.get("rows", ()) if isinstance(row, Mapping)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/ace/tui/test_agent_archive_column_actions_interaction.py::test_cursor_survives_a_rebuild_and_falls_to_a_neighbor_when_row_vanishes
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/tests/ace/tui/_agent_archive_column_helpers.py:309: RuntimeWarning: coroutine 'open_archive_chooser.<locals>._hydrate_and_present' was never awaited
    def __init__(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_staged_reconcile_crashes.py::test_gate_publication_survives_process_death_before_outer_receipt
tests/test_staged_reconcile_crashes.py::test_monitor_submit_survives_process_death_and_scheduler_reuses_proc
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/multiprocessing/popen_fork.py:76: DeprecationWarning: This process (pid=57389) is multi-threaded, use of fork() may lead to deadlocks in the child.
    self.pid = os.fork()

tests/completion/test_zsh_smoke.py: 19 warnings
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/pty.py:66: DeprecationWarning: This process (pid=57378) is multi-threaded, use of forkpty() may lead to deadlocks in the child.
    pid, fd = os.forkpty()

tests/ace/tui/test_dismissed_index_startup_sync.py::test_start_post_mount_background_loads_schedules_dismissed_sync_once
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/src/sase/ace/tui/actions/_launchable_mru.py:308: RuntimeWarning: coroutine 'Timer._run_timer' was never awaited
    log.debug("Launchable MRU tick not armed", exc_info=True)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/axe/test_axe_chop_batch_store.py::test_stale_and_live_ownership
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/tests/axe/test_axe_chop_batch_store.py:220: DeprecationWarning: This process (pid=57366) is multi-threaded, use of fork() may lead to deadlocks in the child.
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
82.23s call     tests/tool/test_nested_stage_recording.py::test_child_pytest_of_a_stageless_run_records_no_stage_rows
70.47s call     tests/test_contract_manifest.py::test_contract_manifest_matches_marker_selection
63.43s call     tests/test_launch_request_staging.py::test_typed_plan_and_continuation_survive_adoption
44.27s call     tests/continuation/test_launch_local_capture_chain.py::test_twenty_launch_agent_monitor_cycles_keep_only_local_authored_text
41.75s call     tests/history/test_continuation_replay_hydration_basic.py::test_hundred_handoff_from_final_monitor_result_grows_linearly
33.54s call     tests/monitor/test_monitor_start_ack.py::test_startup_sigterm_settles_stopped_without_running_command
32.84s call     tests/monitor/test_monitor_start_stage_adopt.py::test_session_member_staged_join_reserves_env_starter_identity
30.69s call     tests/test_agent_artifact_directory_operation_audit.py::test_artifact_directory_operation_sites_are_reviewed
26.98s call     tests/pager/test_rendered_link_contract.py::test_kitchen_follow_copy_edit_and_media_for_each_supported_action
25.43s call     tests/ace/tui/modals/test_deck_picker_modal.py::test_deck_picker_lowercase_picks_this_panel_capital_picks_other
25.39s call     tests/test_project_display_presentation_audit.py::test_display_fallback_exemptions_name_existing_sites_and_rationales
23.18s call     tests/ace/tui/test_refresh_warmup_gc.py::test_auto_refresh_merge_live_hints_and_warmup_release_obsolete_payloads
21.28s call     tests/test_ace_testing.py::test_ace_page_real_startup_preserves_caller_update_status_fake
21.11s call     tests/test_ace_testing.py::test_ace_page_real_startup_update_status_is_hermetic
20.63s call     tests/test_check_feature_flags_tool_run.py::test_static_main_ignores_exploding_bd_command
20.57s call     tests/test_check_feature_flags_tool_run.py::test_main_static_on_repo_exits_zero
20.47s call     tests/test_project_display_presentation_audit.py::test_project_display_name_fallback_lives_only_in_chokepoint
20.05s call     tests/fakey/test_agent_hijack_canary.py::test_monitor_hijack_continue_same_workspace
19.44s call     tests/test_axe_error_groups.py::test_loud_signature_cannot_evict_rare_ones
18.43s call     tests/ace/tui/test_deleted_proc_queue_imports.py::test_tests_do_not_import_deleted_proc_queue_module
=========================== short test summary info ============================
FAILED tests/test_axe_chop_output_contract_retention_prune_real_store.py::test_artifact_run_prune_real_store_protection_warning_deduplicates
FAILED tests/agents_sync/test_publication_standing.py::test_twenty_ticks_of_one_failure_report_once_with_true_attempts
FAILED tests/agents_sync/test_publication_standing.py::test_backoff_skips_drain_and_doorbell_until_due
FAILED tests/agents_sync/test_publication_standing.py::test_clean_pass_clears_without_a_new_unread_row
FAILED tests/agents_sync/test_publication_standing.py::test_each_failure_kind_opens_its_own_standing_alert[selection_error-selection_error-idle]
FAILED tests/agents_sync/test_publication_standing.py::test_each_failure_kind_opens_its_own_standing_alert[target_unavailable-target_unavailable-target_unavailable]
FAILED tests/agents_sync/test_publication_standing.py::test_each_failure_kind_opens_its_own_standing_alert[drain_timeout-drain_timeout-repository_error]
FAILED tests/agents_sync/test_publication_standing.py::test_each_failure_kind_opens_its_own_standing_alert[drain_error-drain_error-error]
FAILED tests/agents_sync/test_publication_standing.py::test_each_failure_kind_opens_its_own_standing_alert[artifact_link-artifact_link_error-link_error]
FAILED tests/agents_sync/test_publication_standing.py::test_each_failure_kind_opens_its_own_standing_alert[referenced_by-referenced_by_error-referenced_by_error]
FAILED tests/test_contract_manifest.py::test_contract_manifest_matches_marker_selection
ERROR tests/agents_sync/test_publication_job.py - ImportError while importing...
= 11 failed, 64014 passed, 17 skipped, 163 warnings, 1 error in 845.21s (0:14:05) =
error: recipe `test-scoped` failed on line 727 with exit code 1
scoped: escalated to the full suite (rules: justfile); contexts baseline not consulted
✗ 1 stage(s) failed; continued past them (first exit 1)
error: recipe `check` failed on line 1010 with exit code 1
failed  exit=1  duration=1104716ms
unattrib  34.5s
triage test (scoped): 1 FLAKY 6 KNOWN continued
KNOWN test (scoped): ERROR tests/agents_sync/test_publication_job.py — witness 48451e2c638b102440354010aa85fc55; no owner
KNOWN test (scoped): FAILED tests/agents_sync/test_publication_standing.py::test_clean_pass_clears_without_a_new_unread_row — witness 48451e2c638b102440354010aa85fc55; no owner
KNOWN test (scoped): FAILED tests/agents_sync/test_publication_standing.py::test_twenty_ticks_of_one_failure_report_once_with_true_attempts — witness 48451e2c638b102440354010aa85fc55; no owner
FLAKY test (scoped): FAILED tests/agents_sync/test_publication_standing.py::test_each_failure_kind_opens_its_own_standing_alert[selection_error-selection_error-idle] — recorded evidence; no owner
REPEAT of 0c0ae1750ad20a353cd0f5fc1a5f37ce
verdict: no_new_failures — 6 KNOWN, 1 FLAKY; exit 1

