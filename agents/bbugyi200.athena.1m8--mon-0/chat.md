# Chat History - ace-run (1m8--mon-0)

- **TIMESTAMP:** 2026-12-13 08:29:14 EST
- **MODEL:** grok/grok-4.6
- **AGENT:** 1m8--mon-0

## Prompt

sase monitor start --command 'just check' --reason 'Verify chop recovery notice lint fix before host completion'

## Response

sase tool run 605a2aee3e9568b53119b4da544ec6e4
[validate_sase_core_rs_version] sase-core checkout is ahead of sase's compatibility window: source version 0.46.5 from /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/sase/repos/linked/sase-core/Cargo.toml does not satisfy `sase`'s `sase-core-rs==0.44.2` dependency in pyproject.toml. No action is needed: editable installs build from the checkout regardless, and `tools/ratchet_core_pin` moves the published pin on the release branch at release time.
[setup] Note: the sase-core checkout is ahead of the published sase-core-rs pin in pyproject.toml; dev installs build from /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/sase/repos/linked/sase-core regardless. This is normal — the release-branch reconciler ratchets the published pin at release time, so no action is needed here.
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
[core-floor-probe] stale_actionable: sase-core-rs==0.44.2 is missing 73 capability(s) that exist in a published sase-core release.
[core-floor-probe] agent_artifact_list_wire_schema_version: first appears in sase-core 8cedd45 (feat: add compact agent-list wire contracts and PyO3 bindings); release v0.45.0 contains it.
[core-floor-probe] agent_hijack_decide: first appears in sase-core 9940715 (feat(agent-hijack): add eligibility v2 wire, occupant selection, stop_blocked ledger); release v0.45.0 contains it.
[core-floor-probe] agent_hijack_eligibility_wire_schema_version: first appears in sase-core 9940715 (feat(agent-hijack): add eligibility v2 wire, occupant selection, stop_blocked ledger); release v0.45.0 contains it.
[core-floor-probe] agent_hijack_latch_observe: first appears in sase-core e9b1cf0 (feat(agent-hijack): add latch ledger policy and bindings); release v0.45.0 contains it.
[core-floor-probe] agent_hijack_latch_wire_schema_version: first appears in sase-core e9b1cf0 (feat(agent-hijack): add latch ledger policy and bindings); release v0.45.0 contains it.
[core-floor-probe] agent_hijack_select_occupant: first appears in sase-core 9940715 (feat(agent-hijack): add eligibility v2 wire, occupant selection, stop_blocked ledger); release v0.45.0 contains it.
[core-floor-probe] append_notification_counts_with_options: first appears in sase-core 6524f37 (feat(notifications): store oversized payloads in sidecars); release v0.45.0 contains it.
[core-floor-probe] append_notification_with_options: first appears in sase-core 6524f37 (feat(notifications): store oversized payloads in sidecars); release v0.45.0 contains it.
[core-floor-probe] apply_chop_batch_transition: first appears in sase-core 6cd9a0c (feat(axe-chop): versioned crash-safe chop batch contract); release v0.45.0 contains it.
[core-floor-probe] apply_escalation_incident_transition: first appears in sase-core fae916f (feat(escalation-incident): add incident transitions and strand eligibility); release v0.46.5 contains it.
[core-floor-probe] artifact_file_association_query: first appears in sase-core 19b89ac (feat(artifact-file): add targeted association query over JSONL index); release v0.45.0 contains it.
[core-floor-probe] artifact_file_association_query_wire_schema_version: first appears in sase-core 19b89ac (feat(artifact-file): add targeted association query over JSONL index); release v0.45.0 contains it.
[core-floor-probe] artifact_read_audit_query: first appears in sase-core 3992fce (feat(audit-query): query artifact-read audit logs); release v0.45.0 contains it.
[core-floor-probe] artifact_read_audit_query_wire_schema_version: first appears in sase-core 3992fce (feat(audit-query): query artifact-read audit logs); release v0.45.0 contains it.
[core-floor-probe] axe_error_wire_schema_version: first appears in sase-core 3a32a23 (feat(axe-error): add volatile-token normalizer and signature grouping); release v0.45.0 contains it.
[core-floor-probe] bead_touch_member_query: first appears in sase-core 9f9341e (feat(bead): add member-targeted touch index query with streaming views fold); release v0.45.0 contains it.
[core-floor-probe] bead_touch_member_query_wire_schema_version: first appears in sase-core 9f9341e (feat(bead): add member-targeted touch index query with streaming views fold); release v0.45.0 contains it.
[core-floor-probe] bead_triage_owner_candidates: first appears in sase-core cb76eb2 (feat(bead): project triage owner candidates from the read model); release v0.45.0 contains it.
[core-floor-probe] bead_view_member_query: first appears in sase-core 9f9341e (feat(bead): add member-targeted touch index query with streaming views fold); release v0.45.0 contains it.
[core-floor-probe] capability_rank: first appears in sase-core 605d28a (feat(capability-rung): shared rung policy with typed floor decisions (fixes sase-1x3)); release v0.46.5 contains it.
[core-floor-probe] capability_rung_wire_schema_version: first appears in sase-core 605d28a (feat(capability-rung): shared rung policy with typed floor decisions (fixes sase-1x3)); release v0.46.5 contains it.
[core-floor-probe] chop_batch_generation_matches: first appears in sase-core b1a0363 (feat(axe-chop): add clan-scoped generation match and cancelled settlement); release v0.45.0 contains it.
[core-floor-probe] compact_notification_store: first appears in sase-core 6524f37 (feat(notifications): store oversized payloads in sidecars); release v0.45.0 contains it.
[core-floor-probe] decide_axe_error_digest_standing: first appears in sase-core bee95f8 (feat(axe-error): add pure decide_axe_error_digest_standing decider); release v0.46.0 contains it.
[core-floor-probe] decide_local_command_trust: first appears in sase-core e7647bf (feat(config): add digest-pinned local-command trust contract and bindings); release v0.45.0 contains it.
[core-floor-probe] decide_publication_standing: first appears in sase-core 3c3263f (feat(publication): add standing-alert decider with capped backoff); release v0.45.0 contains it.
[core-floor-probe] detect_question_copy_candidates: first appears in sase-core 8cb07c3 (feat(question-copy): add conservative text candidate detector); release v0.45.0 contains it.
[core-floor-probe] digest_local_commands: first appears in sase-core e7647bf (feat(config): add digest-pinned local-command trust contract and bindings); release v0.45.0 contains it.
[core-floor-probe] display_question_copy: first appears in sase-core 76638b5 (feat(questions): add question copy contracts); release v0.45.0 contains it.
[core-floor-probe] escalation_decision: first appears in sase-core 605d28a (feat(capability-rung): shared rung policy with typed floor decisions (fixes sase-1x3)); release v0.46.5 contains it.
[core-floor-probe] escalation_episode_budget: first appears in sase-core fae916f (feat(escalation-incident): add incident transitions and strand eligibility); release v0.46.5 contains it.
[core-floor-probe] escalation_episode_key: first appears in sase-core fae916f (feat(escalation-incident): add incident transitions and strand eligibility); release v0.46.5 contains it.
[core-floor-probe] escalation_incident_wire_schema_version: first appears in sase-core fae916f (feat(escalation-incident): add incident transitions and strand eligibility); release v0.46.5 contains it.
[core-floor-probe] evaluate_inactive_staged_handoff: first appears in sase-core 34461b7 (fix(staged-handoff): ignore inactive failed-origin ownership); release v0.45.1 contains it.
[core-floor-probe] filter_trusted_local_layer: first appears in sase-core e7647bf (feat(config): add digest-pinned local-command trust contract and bindings); release v0.45.0 contains it.
[core-floor-probe] finalizer_provenance_id: first appears in sase-core 3172167 (feat(finalizer): add a bounded provenance id for config layers); release v0.46.5 contains it.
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
[core-floor-probe] prompt_capture_audience_decision: first appears in sase-core eb22ee7 (feat(note-attachment): decide whether prompt captures may be published); release v0.46.5 contains it.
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
[core-floor-probe] strand_escalation_eligible: first appears in sase-core fae916f (feat(escalation-incident): add incident transitions and strand eligibility); release v0.46.5 contains it.
[core-floor-probe] suggest_unscanned_repair: first appears in sase-core 7ac2081 (feat(finalizer): add shared unscanned-writes coverage and repair policy); release v0.45.0 contains it.
[core-floor-probe] summarize_chop_batch: first appears in sase-core 6cd9a0c (feat(axe-chop): versioned crash-safe chop batch contract); release v0.45.0 contains it.
[core-floor-probe] unscanned_wire_schema_version: first appears in sase-core 7ac2081 (feat(finalizer): add shared unscanned-writes coverage and repair policy); release v0.45.0 contains it.
[core-floor-probe] upsert_notification_with_options: first appears in sase-core 6524f37 (feat(notifications): store oversized payloads in sidecars); release v0.45.0 contains it.
[core-floor-probe] validate_chop_batch_manifest: first appears in sase-core 6cd9a0c (feat(axe-chop): versioned crash-safe chop batch contract); release v0.45.0 contains it.
{"cache_hit": true, "capabilities": [{"commit": "8cedd45", "name": "agent_artifact_list_wire_schema_version", "release": "v0.45.0", "subject": "feat: add compact agent-list wire contracts and PyO3 bindings"}, {"commit": "9940715", "name": "agent_hijack_decide", "release": "v0.45.0", "subject": "feat(agent-hijack): add eligibility v2 wire, occupant selection, stop_blocked ledger"}, {"commit": "9940715", "name": "agent_hijack_eligibility_wire_schema_version", "release": "v0.45.0", "subject": "feat(agent-hijack): add eligibility v2 wire, occupant selection, stop_blocked ledger"}, {"commit": "e9b1cf0", "name": "agent_hijack_latch_observe", "release": "v0.45.0", "subject": "feat(agent-hijack): add latch ledger policy and bindings"}, {"commit": "e9b1cf0", "name": "agent_hijack_latch_wire_schema_version", "release": "v0.45.0", "subject": "feat(agent-hijack): add latch ledger policy and bindings"}, {"commit": "9940715", "name": "agent_hijack_select_occupant", "release": "v0.45.0", "subject": "feat(agent-hijack): add eligibility v2 wire, occupant selection, stop_blocked ledger"}, {"commit": "6524f37", "name": "append_notification_counts_with_options", "release": "v0.45.0", "subject": "feat(notifications): store oversized payloads in sidecars"}, {"commit": "6524f37", "name": "append_notification_with_options", "release": "v0.45.0", "subject": "feat(notifications): store oversized payloads in sidecars"}, {"commit": "6cd9a0c", "name": "apply_chop_batch_transition", "release": "v0.45.0", "subject": "feat(axe-chop): versioned crash-safe chop batch contract"}, {"commit": "fae916f", "name": "apply_escalation_incident_transition", "release": "v0.46.5", "subject": "feat(escalation-incident): add incident transitions and strand eligibility"}, {"commit": "19b89ac", "name": "artifact_file_association_query", "release": "v0.45.0", "subject": "feat(artifact-file): add targeted association query over JSONL index"}, {"commit": "19b89ac", "name": "artifact_file_association_query_wire_schema_version", "release": "v0.45.0", "subject": "feat(artifact-file): add targeted association query over JSONL index"}, {"commit": "3992fce", "name": "artifact_read_audit_query", "release": "v0.45.0", "subject": "feat(audit-query): query artifact-read audit logs"}, {"commit": "3992fce", "name": "artifact_read_audit_query_wire_schema_version", "release": "v0.45.0", "subject": "feat(audit-query): query artifact-read audit logs"}, {"commit": "3a32a23", "name": "axe_error_wire_schema_version", "release": "v0.45.0", "subject": "feat(axe-error): add volatile-token normalizer and signature grouping"}, {"commit": "9f9341e", "name": "bead_touch_member_query", "release": "v0.45.0", "subject": "feat(bead): add member-targeted touch index query with streaming views fold"}, {"commit": "9f9341e", "name": "bead_touch_member_query_wire_schema_version", "release": "v0.45.0", "subject": "feat(bead): add member-targeted touch index query with streaming views fold"}, {"commit": "cb76eb2", "name": "bead_triage_owner_candidates", "release": "v0.45.0", "subject": "feat(bead): project triage owner candidates from the read model"}, {"commit": "9f9341e", "name": "bead_view_member_query", "release": "v0.45.0", "subject": "feat(bead): add member-targeted touch index query with streaming views fold"}, {"commit": "605d28a", "name": "capability_rank", "release": "v0.46.5", "subject": "feat(capability-rung): shared rung policy with typed floor decisions (fixes sase-1x3)"}, {"commit": "605d28a", "name": "capability_rung_wire_schema_version", "release": "v0.46.5", "subject": "feat(capability-rung): shared rung policy with typed floor decisions (fixes sase-1x3)"}, {"commit": "b1a0363", "name": "chop_batch_generation_matches", "release": "v0.45.0", "subject": "feat(axe-chop): add clan-scoped generation match and cancelled settlement"}, {"commit": "6524f37", "name": "compact_notification_store", "release": "v0.45.0", "subject": "feat(notifications): store oversized payloads in sidecars"}, {"commit": "bee95f8", "name": "decide_axe_error_digest_standing", "release": "v0.46.0", "subject": "feat(axe-error): add pure decide_axe_error_digest_standing decider"}, {"commit": "e7647bf", "name": "decide_local_command_trust", "release": "v0.45.0", "subject": "feat(config): add digest-pinned local-command trust contract and bindings"}, {"commit": "3c3263f", "name": "decide_publication_standing", "release": "v0.45.0", "subject": "feat(publication): add standing-alert decider with capped backoff"}, {"commit": "8cb07c3", "name": "detect_question_copy_candidates", "release": "v0.45.0", "subject": "feat(question-copy): add conservative text candidate detector"}, {"commit": "e7647bf", "name": "digest_local_commands", "release": "v0.45.0", "subject": "feat(config): add digest-pinned local-command trust contract and bindings"}, {"commit": "76638b5", "name": "display_question_copy", "release": "v0.45.0", "subject": "feat(questions): add question copy contracts"}, {"commit": "605d28a", "name": "escalation_decision", "release": "v0.46.5", "subject": "feat(capability-rung): shared rung policy with typed floor decisions (fixes sase-1x3)"}, {"commit": "fae916f", "name": "escalation_episode_budget", "release": "v0.46.5", "subject": "feat(escalation-incident): add incident transitions and strand eligibility"}, {"commit": "fae916f", "name": "escalation_episode_key", "release": "v0.46.5", "subject": "feat(escalation-incident): add incident transitions and strand eligibility"}, {"commit": "fae916f", "name": "escalation_incident_wire_schema_version", "release": "v0.46.5", "subject": "feat(escalation-incident): add incident transitions and strand eligibility"}, {"commit": "34461b7", "name": "evaluate_inactive_staged_handoff", "release": "v0.45.1", "subject": "fix(staged-handoff): ignore inactive failed-origin ownership"}, {"commit": "e7647bf", "name": "filter_trusted_local_layer", "release": "v0.45.0", "subject": "feat(config): add digest-pinned local-command trust contract and bindings"}, {"commit": "3172167", "name": "finalizer_provenance_id", "release": "v0.46.5", "subject": "feat(finalizer): add a bounded provenance id for config layers"}, {"commit": "8d21883", "name": "fleet_decide_attention_inbox_activity", "release": "v0.46.0", "subject": "feat(inbox): decide remote bead-gate inbox policy in core"}, {"commit": "8d21883", "name": "fleet_decide_attention_inbox_policies", "release": "v0.46.0", "subject": "feat(inbox): decide remote bead-gate inbox policy in core"}, {"commit": "f0034a7", "name": "gate_failure_resurface_decision", "release": "v0.45.0", "subject": "feat(agent-scan,notifications): project gate failure and dismissal timestamps with shared resurface policy"}, {"commit": "3a32a23", "name": "group_axe_errors", "release": "v0.45.0", "subject": "feat(axe-error): add volatile-token normalizer and signature grouping"}, {"commit": "e9b1cf0", "name": "hijack_latch_force_eligibility", "release": "v0.45.0", "subject": "feat(agent-hijack): add latch ledger policy and bindings"}, {"commit": "e9b1cf0", "name": "hijack_latch_reconcile", "release": "v0.45.0", "subject": "feat(agent-hijack): add latch ledger policy and bindings"}, {"commit": "233cb41", "name": "local_command_trust_store_allow", "release": "v0.45.0", "subject": "feat(config): persist digest-pinned local command trust"}, {"commit": "233cb41", "name": "local_command_trust_store_get", "release": "v0.45.0", "subject": "feat(config): persist digest-pinned local command trust"}, {"commit": "233cb41", "name": "local_command_trust_store_revoke", "release": "v0.45.0", "subject": "feat(config): persist digest-pinned local command trust"}, {"commit": "e7647bf", "name": "local_command_trust_wire_schema_version", "release": "v0.45.0", "subject": "feat(config): add digest-pinned local-command trust contract and bindings"}, {"commit": "a4b1c84", "name": "lookup_agent_artifacts", "release": "v0.45.0", "subject": "feat(agent-scan): add read-only indexed artifact identity lookups"}, {"commit": "d201086", "name": "lookup_named_dismissed_bundle", "release": "v0.45.0", "subject": "feat(agent-scan): add bounded named lookup selection"}, {"commit": "c5e60d7", "name": "memory_audit_query", "release": "v0.45.0", "subject": "feat(audit-query): add targeted memory audit query over JSONL"}, {"commit": "c5e60d7", "name": "memory_audit_query_wire_schema_version", "release": "v0.45.0", "subject": "feat(audit-query): add targeted memory audit query over JSONL"}, {"commit": "3a32a23", "name": "normalize_error_signature", "release": "v0.45.0", "subject": "feat(axe-error): add volatile-token normalizer and signature grouping"}, {"commit": "76638b5", "name": "normalize_question_copy", "release": "v0.45.0", "subject": "feat(questions): add question copy contracts"}, {"commit": "1191f9a", "name": "plan_prompt_command_substitution", "release": "v0.45.0", "subject": "feat: add prompt command-substitution source policy"}, {"commit": "e7647bf", "name": "project_local_commands", "release": "v0.45.0", "subject": "feat(config): add digest-pinned local-command trust contract and bindings"}, {"commit": "1fb9701", "name": "project_monitor_turn_state", "release": "v0.45.0", "subject": "feat(staged-handoff): project held staged monitors as first-class state"}, {"commit": "eb22ee7", "name": "prompt_capture_audience_decision", "release": "v0.46.5", "subject": "feat(note-attachment): decide whether prompt captures may be published"}, {"commit": "1191f9a", "name": "prompt_command_substitution_wire_schema_version", "release": "v0.45.0", "subject": "feat: add prompt command-substitution source policy"}, {"commit": "8cedd45", "name": "query_agent_artifact_index_list", "release": "v0.45.0", "subject": "feat: add compact agent-list wire contracts and PyO3 bindings"}, {"commit": "575d430", "name": "query_agent_artifact_index_reusable", "release": "v0.45.0", "subject": "fix(agent-scan): validate reusable full index payloads"}, {"commit": "6cd9a0c", "name": "reconcile_chop_batch", "release": "v0.45.0", "subject": "feat(axe-chop): versioned crash-safe chop batch contract"}, {"commit": "6524f37", "name": "reconcile_notification_rows_with_options", "release": "v0.45.0", "subject": "feat(notifications): store oversized payloads in sidecars"}, {"commit": "6524f37", "name": "resolve_notification_payloads", "release": "v0.45.0", "subject": "feat(notifications): store oversized payloads in sidecars"}, {"commit": "8cedd45", "name": "scan_agent_artifact_dirs_list", "release": "v0.45.0", "subject": "feat: add compact agent-list wire contracts and PyO3 bindings"}, {"commit": "8cedd45", "name": "scan_agent_artifacts_list", "release": "v0.45.0", "subject": "feat: add compact agent-list wire contracts and PyO3 bindings"}, {"commit": "b9f33b0", "name": "select_agent_artifact_group", "release": "v0.45.0", "subject": "feat(agent-scan): select indexed session and clan generations"}, {"commit": "d201086", "name": "select_named_agent", "release": "v0.45.0", "subject": "feat(agent-scan): add bounded named lookup selection"}, {"commit": "7ac2081", "name": "select_unscanned_coverage", "release": "v0.45.0", "subject": "feat(finalizer): add shared unscanned-writes coverage and repair policy"}, {"commit": "fae916f", "name": "strand_escalation_eligible", "release": "v0.46.5", "subject": "feat(escalation-incident): add incident transitions and strand eligibility"}, {"commit": "7ac2081", "name": "suggest_unscanned_repair", "release": "v0.45.0", "subject": "feat(finalizer): add shared unscanned-writes coverage and repair policy"}, {"commit": "6cd9a0c", "name": "summarize_chop_batch", "release": "v0.45.0", "subject": "feat(axe-chop): versioned crash-safe chop batch contract"}, {"commit": "7ac2081", "name": "unscanned_wire_schema_version", "release": "v0.45.0", "subject": "feat(finalizer): add shared unscanned-writes coverage and repair policy"}, {"commit": "6524f37", "name": "upsert_notification_with_options", "release": "v0.45.0", "subject": "feat(notifications): store oversized payloads in sidecars"}, {"commit": "6cd9a0c", "name": "validate_chop_batch_manifest", "release": "v0.45.0", "subject": "feat(axe-chop): versioned crash-safe chop batch contract"}], "declared_floor": "0.44.2", "exit_code": 3, "message": "sase-core-rs==0.44.2 is missing 73 capability(s) that exist in a published sase-core release.", "status": "stale_actionable"}
✓ committed plans
[check] Skipping docs build; no docs inputs changed.
✗ test (scoped)
[validate_sase_core_rs_version] sase-core checkout is ahead of sase's compatibility window: source version 0.46.5 from /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/sase/repos/linked/sase-core/Cargo.toml does not satisfy `sase`'s `sase-core-rs==0.44.2` dependency in pyproject.toml. No action is needed: editable installs build from the checkout regardless, and `tools/ratchet_core_pin` moves the published pin on the release branch at release time.
[setup] Note: the sase-core checkout is ahead of the published sase-core-rs pin in pyproject.toml; dev installs build from /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/sase/repos/linked/sase-core regardless. This is normal — the release-branch reconciler ratchets the published pin at release time, so no action is needed here.
.venv/bin/python tools/setup_required_plugins
[setup] Installing required plugin sase-github>=0.2.5.
[setup] Installing required plugin sase-research-artifacts>=0.2.0.

┌───────────────────────────────────────────────────────┐
│                RUNNING: just test-scoped              │
└───────────────────────────────────────────────────────┘

---------- Running diff-scoped pytest selection... ----------
selected 370 of 6112 test files (rules: context-baseline-stale, contract-set-always, no-baseline-depth-boost)
coverage contexts: baseline 96183d71b3ef (stale, 5690 commits behind HEAD) matched 0 changed file(s) and contributed 0 test file(s)
============================= test session starts ==============================
platform linux -- Python 3.14.7, pytest-9.1.1, pluggy-1.6.0
rootdir: /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11
configfile: pyproject.toml
plugins: platformdirs-4.14.9, cov-7.1.0, hypothesis-6.167.1, asyncio-1.4.0, inline-snapshot-0.35.4, xdist-3.8.0, mock-3.15.1
asyncio: mode=Mode.AUTO, debug=False, asyncio_default_fixture_loop_scope=None, asyncio_default_test_loop_scope=function
collected 3795 items

tests/ace/tui/actions/test_agent_loader_phase5_wiring.py .........       [  0%]
tests/ace/tui/actions/test_live_watch_coverage.py .....                  [  0%]
tests/ace/tui/modals/test_holds_pane.py .....                            [  0%]
tests/ace/tui/test_agent_capacity_accounting.py .......                  [  0%]
tests/ace/tui/test_agent_cleanup_panel_clan_sticky_e2e.py ...            [  0%]
tests/ace/tui/test_agent_hijack_action_ingress.py ...........            [  1%]
tests/ace/tui/test_agent_project_label_freshness.py ......               [  1%]
tests/ace/tui/test_agent_session_status_convergence_repro.py ...         [  1%]
tests/ace/tui/test_agent_wait_resume_queue.py ...                        [  1%]
tests/ace/tui/test_agents_panel_focus_follows_selection.py ............. [  1%]
                                                                         [  1%]
tests/ace/tui/test_apply_path_index_maintenance_offthread.py .....       [  1%]
tests/ace/tui/test_axe_chop_output_edit.py .......                       [  2%]
tests/ace/tui/test_axe_run_chop.py ...................                   [  2%]
tests/ace/tui/test_launch_failure_logging.py ......                      [  2%]
tests/ace/tui/test_named_proc_selection_survives_refresh.py ..........   [  2%]
tests/ace/tui/test_notification_gate_pane.py ................            [  3%]
tests/ace/tui/test_notification_plan_gate.py .................           [  3%]
tests/ace/tui/test_panel_scoped_bulk.py ................                 [  4%]
tests/ace/tui/test_registered_error_toasts.py .....                      [  4%]
tests/ace/tui/test_visual_fixture_host_paths.py .                        [  4%]
tests/ace/tui/widgets/test_queue_capacity_multiplier_display.py ........ [  4%]
............                                                             [  4%]
tests/agent/test_launch_cwd_guard.py ........                            [  5%]
tests/agent/test_launch_hold_preview.py ........                         [  5%]
tests/agent/test_recovery_bootstrap_gather.py ..........                 [  5%]
tests/agent/test_recovery_successor.py ................................. [  6%]
.................                                                        [  6%]
tests/agent/test_staged_handoff.py ................                      [  7%]
tests/autonomy_contract/test_autonomy_cli_surfaces.py ......             [  7%]
tests/axe/test_axe_chop_batch_process_recovery.py .................      [  7%]
tests/axe/test_axe_chop_batch_recovery_cancel.py ................        [  8%]
tests/axe/test_axe_chop_batch_recovery_notice_progress.py ........       [  8%]
tests/axe/test_axe_chop_batch_recovery_notices.py .......                [  8%]
tests/axe/test_axe_chop_batch_recovery_observations.py .........         [  9%]
tests/axe/test_axe_chop_batch_replay.py ....                             [  9%]
tests/axe/test_run_agent_runner_swap_start.py .........                  [  9%]
tests/continuation/test_launch_local_capture_chain.py .                  [  9%]
tests/dev_update/test_swap_repro_chops.py ..........                     [  9%]
tests/dev_update/test_swap_repro_imports.py .........                    [  9%]
tests/dev_update/test_swap_repro_native.py ............F.                [ 10%]
tests/doctor/test_checks_agent_holds.py .......                          [ 10%]
tests/fakey/test_agent_hijack_canary.py ......                           [ 10%]
tests/fakey/test_agent_hijack_e2e.py ...                                 [ 10%]
tests/fakey/test_autonomy_lifecycle_e2e.py ..                            [ 10%]
tests/fakey/test_monitor_capacity_e2e.py ......                          [ 10%]
tests/fakey/test_monitor_capacity_zero_weight_wait_e2e.py .              [ 10%]
tests/fakey/test_pipe_e2e.py ....                                        [ 11%]
tests/feature_flags/test_boundaries.py ...                               [ 11%]
tests/gate_turn/test_log.py ............                                 [ 11%]
tests/gate_turn/test_publication_replay.py .................             [ 11%]
tests/gate_turn/test_settlement_followup_claims.py .....                 [ 11%]
tests/instructions/test_sase_bundle_size_gate.py .                       [ 12%]
tests/llm_provider/test_commit_finalizer_remote_baseline.py ........     [ 12%]
tests/main/test_agents_hold_handler.py .................                 [ 12%]
tests/main/test_launch_hold_confirm.py .......                           [ 12%]
tests/main/test_parser_launch.py ....                                    [ 12%]
tests/main/test_print_command.py ..............................          [ 13%]
tests/main/test_sase_run_history_ingress.py ...................          [ 14%]
tests/monitor/test_continuation_delivery_adoption.py ...........         [ 14%]
tests/monitor/test_continuation_delivery_dispatch.py ......              [ 14%]
tests/monitor/test_continuation_delivery_prefix.py ............          [ 15%]
tests/monitor/test_monitor_followup.py .........                         [ 15%]
tests/monitor/test_monitor_followup_rollout.py ....                      [ 15%]
tests/monitor/test_monitor_followup_workspace.py .......                 [ 15%]
tests/monitor/test_monitor_hijack_custody.py .....                       [ 15%]
tests/monitor/test_monitor_outcome_policy.py .....                       [ 15%]
tests/monitor/test_monitor_proc_facade.py ..........                     [ 16%]
tests/monitor/test_monitor_proc_interrupted_launch.py ....               [ 16%]
tests/monitor/test_monitor_proc_settlement.py ...................        [ 16%]
tests/monitor/test_monitor_proc_settlement_followup_prompt.py .          [ 16%]
tests/monitor/test_monitor_resume.py ......                              [ 16%]
tests/monitor/test_monitor_resume_delivery.py ...                        [ 16%]
tests/monitor/test_monitor_resume_manual.py .........                    [ 17%]
tests/monitor/test_monitor_resume_receipts.py .........                  [ 17%]
tests/monitor/test_monitor_retention_lifecycle_resume.py .......         [ 17%]
tests/monitor/test_monitor_retention_settlement.py ...................   [ 18%]
tests/monitor/test_monitor_settlement_recovery.py ...................... [ 18%]
........................                                                 [ 19%]
tests/monitor/test_monitor_settlement_recovery_cases.py ................ [ 19%]
.......                                                                  [ 19%]
tests/monitor/test_monitor_settlement_starter_race.py ....               [ 20%]
tests/monitor/test_monitor_start.py .........                            [ 20%]
tests/monitor/test_monitor_supervise_followup.py .....                   [ 20%]
tests/monitor/test_no_new_receipt_prepare.py ...                         [ 20%]
tests/perf/test_agents_display_rebuild_guard.py ..........               [ 20%]
tests/plan_chain_golden/test_plan_approval_response_golden.py .......... [ 21%]
.....                                                                    [ 21%]
tests/test_agent_affected_closure_ownership.py .................         [ 21%]
tests/test_agent_auto_restart_incident_replay.py .                       [ 21%]
tests/test_agent_clan.py ....................................            [ 22%]
tests/test_agent_hijack_chaos.py ...........                             [ 22%]
tests/test_agent_hijack_core_escalation.py ...........                   [ 23%]
tests/test_agent_hijack_latch_reconcile.py ....                          [ 23%]
tests/test_agent_hijack_lock_order.py ......                             [ 23%]
tests/test_agent_hijack_monitor_followup.py ...............              [ 23%]
tests/test_agent_hijack_monitor_rerun.py .................               [ 24%]
tests/test_agent_hijack_preview.py .....................                 [ 24%]
tests/test_agent_hijack_recover_inheritance.py ...                       [ 24%]
tests/test_agent_hijack_recover_launch.py ......                         [ 25%]
tests/test_agent_hijack_recover_launch_failures.py ..................    [ 25%]
tests/test_agent_hijack_recover_preparation.py .....                     [ 25%]
tests/test_agent_hijack_recover_reconcile_resolver.py ...........        [ 25%]
tests/test_agent_hijack_recover_reconcile_settlement.py ...............  [ 26%]
tests/test_agent_hijack_recover_reconcile_vacated.py ...............     [ 26%]
tests/test_agent_hijack_recover_refusals.py ........                     [ 26%]
tests/test_agent_hijack_recover_release_cli.py ......                    [ 27%]
tests/test_agent_hijack_recover_release_kill_restart.py ....             [ 27%]
tests/test_agent_hijack_recover_release_snapshot.py .....                [ 27%]
tests/test_agent_hijack_recover_release_transactions.py ................ [ 27%]
..........                                                               [ 28%]
tests/test_agent_hijack_recover_settle.py ........                       [ 28%]
tests/test_agent_hijack_recover_soft_disable.py .......                  [ 28%]
tests/test_agent_hijack_recovery_ack_wait.py ...........                 [ 28%]
tests/test_agent_hijack_recovery_admission.py ..                         [ 28%]
tests/test_agent_hijack_recovery_transaction_launch.py .....             [ 28%]
tests/test_agent_hijack_recovery_transaction_resilience.py ........      [ 29%]
tests/test_agent_hijack_referral.py ...                                  [ 29%]
tests/test_agent_hijack_runner_boundaries.py ....                        [ 29%]
tests/test_agent_hijack_spawn_guards.py ..............                   [ 29%]
tests/test_agent_hijack_stop_txn.py ........                             [ 29%]
tests/test_agent_hold_service_capture.py ........                        [ 30%]
tests/test_agent_hold_service_lifecycle.py .........................     [ 30%]
tests/test_agent_hold_service_wire.py ...........                        [ 31%]
tests/test_agent_list_entries.py ............                            [ 31%]
tests/test_agent_list_entry_projection.py .............                  [ 31%]
tests/test_agent_list_holder_parity.py ..                                [ 31%]
tests/test_agent_list_runner_slots.py .........                          [ 31%]
tests/test_agent_loader_dedup_cross_project_collision.py .......         [ 32%]
tests/test_agent_scope_sweep_plan.py ....................                [ 32%]
tests/test_agent_scope_sweep_runner.py .......                           [ 32%]
tests/test_agent_session_terminology.py ...                              [ 32%]
tests/test_agent_session_wire_mirrors.py ................                [ 33%]
tests/test_agent_stop_hook_config.py .                                   [ 33%]
tests/test_agent_tribe_terminology.py ..                                 [ 33%]
tests/test_agents_tab_apply_bounded.py .........                         [ 33%]
tests/test_agents_tab_apply_capacity.py ........                         [ 33%]
tests/test_agents_tab_apply_compute.py ...                               [ 33%]
tests/test_agents_tab_artifact_delta_merge.py .......                    [ 34%]
tests/test_agents_tab_delta_copy_fast_path_preparation.py .....          [ 34%]
tests/test_agents_tab_delta_copy_fast_path_sharing.py .................. [ 34%]
                                                                         [ 34%]
tests/test_agents_tab_delta_integration.py ................              [ 35%]
tests/test_agents_tab_finalize_plan.py ...................               [ 35%]
tests/test_agents_tab_finalize_plan_fleet.py ..............              [ 36%]
tests/test_agents_tab_graph_isolation.py ................                [ 36%]
tests/test_agents_tab_incomplete_merge.py ............                   [ 36%]
tests/test_agents_tab_incomplete_merge_claim_placeholders.py .........   [ 37%]
tests/test_agents_tab_removal_tombstones.py ........                     [ 37%]
tests/test_axe_chop_checkpoint_policy.py .....                           [ 37%]
tests/test_axe_chop_clan_launch.py .......                               [ 37%]
tests/test_axe_chop_doctor.py .....................                      [ 38%]
tests/test_axe_chop_lifecycle.py ........                                [ 38%]
tests/test_axe_chop_lifecycle_matching.py ....                           [ 38%]
tests/test_axe_chop_lifecycle_once_per.py ....                           [ 38%]
tests/test_axe_chop_lifecycle_typed_admission.py ....                    [ 38%]
tests/test_axe_chop_name_collisions.py ....                              [ 38%]
tests/test_axe_chop_once_per_policy.py .....                             [ 38%]
tests/test_axe_chop_preflight_policy.py ............                     [ 39%]
tests/test_axe_chop_proposal_launch_clan_dispatch.py .......             [ 39%]
tests/test_axe_chop_proposal_launch_clan_dispatch_e2e.py ..              [ 39%]
tests/test_axe_chop_proposal_launch_clan_dispatch_wait.py ....           [ 39%]
tests/test_axe_chop_proposal_launch_runner.py ....                       [ 39%]
tests/test_axe_chop_proposal_launch_typed_admission.py ...               [ 39%]
tests/test_axe_chop_proposal_launch_typed_dispatch.py ...                [ 39%]
tests/test_axe_chop_result_protocol.py .........                         [ 40%]
tests/test_axe_chop_runner_active.py ........                            [ 40%]
tests/test_axe_chop_runner_find.py ......                                [ 40%]
tests/test_axe_chop_runner_script.py ...................                 [ 40%]
tests/test_axe_chop_subprocess_diagnostics.py ........                   [ 41%]
tests/test_axe_chop_swap_guard.py ..............                         [ 41%]
tests/test_axe_chop_wait_checks_index_scan.py ........                   [ 41%]
tests/test_axe_chop_wait_runners.py ........                             [ 41%]
tests/test_axe_cli_chop_list.py .                                        [ 41%]
tests/test_axe_cli_chop_run.py ........                                  [ 42%]
tests/test_axe_cli_chop_run_contract.py .                                [ 42%]
tests/test_axe_cli_chop_run_contract_repairs.py ......                   [ 42%]
tests/test_axe_cli_lumberjack.py .........                               [ 42%]
tests/test_axe_default_chop_triggers.py ................................ [ 43%]
...................                                                      [ 43%]
tests/test_axe_lumberjack_tick.py .................                      [ 44%]
tests/test_axe_review_runner_finalization.py ..                          [ 44%]
tests/test_axe_routine_origin.py ..............                          [ 44%]
tests/test_axe_routine_restart_burst.py ................................ [ 45%]
..                                                                       [ 45%]
tests/test_axe_routine_tick_metrics.py ..........                        [ 45%]
tests/test_axe_run_agent_exec_plan_followup_metadata.py ................ [ 46%]
                                                                         [ 46%]
tests/test_capacity_gate_to_admission.py ..                              [ 46%]
tests/test_capacity_snapshot_parity.py .........                         [ 46%]
tests/test_check_sase_core_rs_bindings_tool.py ..........                [ 46%]
tests/test_ci_bootstrap_sidecars_tool.py ..................              [ 47%]
tests/test_commit_type_tag_contract.py ..                                [ 47%]
tests/test_config_schema.py ................                             [ 47%]
tests/test_config_schema_ace.py .......................                  [ 48%]
tests/test_config_schema_beads.py ...................                    [ 48%]
tests/test_config_schema_extensions.py ................................. [ 49%]
.............                                                            [ 50%]
tests/test_config_schema_gate_turn.py .....                              [ 50%]
tests/test_config_schema_keymaps.py .................                    [ 50%]
tests/test_config_schema_runtime_limits.py .........................     [ 51%]
tests/test_continuation_finalizer_responsibility.py ..........           [ 51%]
tests/test_core_finalizer_facade.py .........                            [ 51%]
tests/test_demo_media_postprocessor.py ............                      [ 52%]
tests/test_direct_typed_launch.py .................                      [ 52%]
tests/test_escalation_facts.py ...                                       [ 52%]
tests/test_exercise_release.py .......................                   [ 53%]
tests/test_final_defer_handler.py .....                                  [ 53%]
tests/test_final_prepare.py ................                             [ 53%]
tests/test_final_submit_after_turn_note.py ..                            [ 53%]
tests/test_final_submit_fallback_guard.py .......                        [ 54%]
tests/test_finalizer_declaration_bead_close_status.py ...........        [ 54%]
tests/test_finalizer_declaration_channel_carry.py ....                   [ 54%]
tests/test_finalizer_declaration_channel_context.py ..........           [ 54%]
tests/test_finalizer_declaration_channel_deferrals.py ..............     [ 55%]
tests/test_finalizer_declaration_channel_lock.py ...                     [ 55%]
tests/test_finalizer_declaration_channel_providers.py ...                [ 55%]
tests/test_finalizer_declaration_channel_recovery.py .........           [ 55%]
tests/test_finalizer_declaration_channel_staged_handoff.py ............. [ 55%]
...                                                                      [ 55%]
tests/test_finalizer_declaration_channel_staleness.py .....              [ 56%]
tests/test_finalizers_empty_submit_noop.py .........                     [ 56%]
tests/test_finalizers_historical_refusal_corpus.py .........             [ 56%]
tests/test_finalizers_prepared_bridge_lifecycle.py ...                   [ 56%]
tests/test_finalizers_project_identity.py ....                           [ 56%]
tests/test_fold_filtering.py .....................                       [ 57%]
tests/test_followup_prompt_helpers.py ................                   [ 57%]
tests/test_force_reuse_launch_seam_consume.py .......                    [ 57%]
tests/test_force_reuse_launch_seam_registry.py ...                       [ 58%]
tests/test_force_reuse_launch_seam_rejection.py ..                       [ 58%]
tests/test_force_reuse_launch_seam_submission.py ...                     [ 58%]
tests/test_gate_feedback_input.py ........                               [ 58%]
tests/test_gemini_active_surface_guard.py ...                            [ 58%]
tests/test_github_actions_build_core.py .............                    [ 58%]
tests/test_github_actions_ci_master_gate.py ............................ [ 59%]
........                                                                 [ 59%]
tests/test_github_actions_ci_workflow.py ............................... [ 60%]
                                                                         [ 60%]
tests/test_github_actions_install_smoke.py ...................           [ 61%]
tests/test_github_actions_publish.py .....                               [ 61%]
tests/test_github_actions_release.py ..............................      [ 61%]
tests/test_github_actions_release_steward.py ..........                  [ 62%]
tests/test_github_actions_setup_sase.py ............                     [ 62%]
tests/test_github_actions_testpypi_drill.py .........                    [ 62%]
tests/test_hijack_wait_cancellation.py ...                               [ 62%]
tests/test_hold_admission_ordering.py ...........                        [ 63%]
tests/test_hold_selector_parity.py .....                                 [ 63%]
tests/test_justfile_lint_check.py ...........................            [ 64%]
tests/test_justfile_lint_lint.py ..................                      [ 64%]
tests/test_justfile_lint_setup.py ...............................        [ 65%]
tests/test_justfile_sase_core_dir.py ...............................     [ 66%]
tests/test_launch_admission_coordinator.py ......                        [ 66%]
tests/test_launch_admission_dispatch_core.py .......                     [ 66%]
tests/test_launch_admission_dispatch_hold_lifecycle.py ................. [ 66%]
.                                                                        [ 66%]
tests/test_launch_admission_dispatch_proc_holds.py ..........            [ 67%]
tests/test_launch_admission_failures.py ....                             [ 67%]
tests/test_launch_admission_mixed_matrix.py .....                        [ 67%]
tests/test_launch_admission_notifications.py ......                      [ 67%]
tests/test_launch_admission_remote_targets.py ...........                [ 67%]
tests/test_launch_admission_settlement.py ....................           [ 68%]
tests/test_launch_admission_stop.py ...                                  [ 68%]
tests/test_launch_admission_waits.py ..                                  [ 68%]
tests/test_launch_approval.py ..........                                 [ 68%]
tests/test_launch_approval_queue_capacity.py .                           [ 68%]
tests/test_launch_approval_tui.py .......                                [ 69%]
tests/test_launch_condition_runtime.py ..........                        [ 69%]
tests/test_launch_condition_workspace_admission_failures.py ......       [ 69%]
tests/test_launch_condition_workspace_admission_flow.py .....            [ 69%]
tests/test_launch_hold.py ....................                           [ 70%]
tests/test_launch_plan_wire_preview.py ...                               [ 70%]
tests/test_launch_preview.py ..............                              [ 70%]
tests/test_launch_proc_runtime.py .............                          [ 70%]
tests/test_launch_query_code_swap.py ....                                [ 70%]
tests/test_launch_query_feedback.py ................                     [ 71%]
tests/test_launch_request_staging.py .........                           [ 71%]
tests/test_launch_request_typed_plan.py .....                            [ 71%]
tests/test_lumberjack_traceback.py ......                                [ 71%]
tests/test_machine_capacity_report.py .............                      [ 72%]
tests/test_macro_tab_inheritance.py ...........................          [ 72%]
tests/test_macro_terminology.py ..........                               [ 73%]
tests/test_monitor_continuation_finalizer_obligations.py .               [ 73%]
tests/test_multi_prompt_e2e.py .........                                 [ 73%]
tests/test_partial_launch_cleanup.py ....                                [ 73%]
tests/test_patch_stitch_terminology_audit.py ..................          [ 74%]
tests/test_plan_gate_decision_repairs.py ...........                     [ 74%]
tests/test_plan_rejection_response.py ........                           [ 74%]
tests/test_probe_core_floor_tool.py ........                             [ 74%]
tests/test_proc_settlement_hold_ordering.py .                            [ 74%]
tests/test_procs_supervisor.py ........                                  [ 75%]
tests/test_procs_supervisor_storage.py ....................              [ 75%]
tests/test_project_display_presentation_audit.py .........               [ 75%]
tests/test_project_tag_launch.py ................                        [ 76%]
tests/test_prompt_inputs.py ............................                 [ 76%]
tests/test_prompt_prediction_replay_sources.py ......                    [ 77%]
tests/test_ratchet_core_pin_source_normalization.py ..........           [ 77%]
tests/test_ratchet_core_pin_tool_core.py .                               [ 77%]
tests/test_ratchet_core_pin_tool_guardrails.py .......                   [ 77%]
tests/test_ratchet_core_pin_tool_modes.py ........                       [ 77%]
tests/test_ratchet_core_pin_tool_reconciliation.py .......               [ 77%]
tests/test_ratchet_core_pin_tool_ref.py ....                             [ 78%]
tests/test_ratchet_core_revision_tool.py ...........                     [ 78%]
tests/test_release_candidate_inventory.py .............................. [ 79%]
.............                                                            [ 79%]
tests/test_release_candidate_publish.py ........                         [ 79%]
tests/test_release_candidate_published_core.py ....................      [ 80%]
tests/test_release_candidate_qualify_red.py ...                          [ 80%]
tests/test_release_candidate_rerun.py ...........                        [ 80%]
tests/test_release_candidate_seal.py ...........................         [ 81%]
tests/test_release_core.py .........................................     [ 82%]
tests/test_require_tool_run.py .................                         [ 82%]
tests/test_ruff_config.py .                                              [ 82%]
tests/test_run_agent_artifact_index_updates.py .....                     [ 83%]
tests/test_run_agent_runner_bootstrap_baseline.py ...........            [ 83%]
tests/test_run_agent_runner_bootstrap_errors.py .........                [ 83%]
tests/test_run_agent_runner_bootstrap_workspace_cwd.py ...               [ 83%]
tests/test_run_agent_runner_launch.py .....                              [ 83%]
tests/test_run_agent_runner_lean_wait.py .............                   [ 84%]
tests/test_run_agent_runner_refresh_reconcile.py ......                  [ 84%]
tests/test_run_agent_runner_slot_capacity_agent_session.py .....         [ 84%]
tests/test_run_agent_runner_slot_capacity_holds.py ....                  [ 84%]
tests/test_run_agent_runner_slot_capacity_liveness.py ......             [ 84%]
tests/test_run_agent_runner_slot_capacity_parking.py .....               [ 84%]
tests/test_run_agent_runner_slot_capacity_weights.py .....               [ 84%]
tests/test_run_agent_runner_slot_lineage.py ........                     [ 85%]
tests/test_run_agent_runner_slot_markers.py ....                         [ 85%]
tests/test_run_agent_runner_slot_poll.py .................               [ 85%]
tests/test_run_agent_runner_slot_priority.py .........                   [ 85%]
tests/test_run_agent_runner_slot_scan_capacity.py ....                   [ 86%]
tests/test_run_agent_runner_slot_weight_invalid.py .........             [ 86%]
tests/test_run_agent_runner_slots.py ....                                [ 86%]
tests/test_run_agent_runner_wait_queue.py ....                           [ 86%]
tests/test_run_agent_wait_lean_handoff.py ......                         [ 86%]
tests/test_run_agent_wait_name_refresh_recovery.py ....                  [ 86%]
tests/test_run_agent_wait_slot_hold_deadlock.py ..............           [ 87%]
tests/test_run_agent_workspace_identity.py ..........                    [ 87%]
tests/test_run_pytest_command.py ................................        [ 88%]
tests/test_run_pytest_contention.py ..................................   [ 89%]
tests/test_run_pytest_health.py .....                                    [ 89%]
tests/test_run_pytest_main.py .............                              [ 89%]
tests/test_run_pytest_scoped.py ..............                           [ 89%]
tests/test_run_pytest_tmpdir.py ...................                      [ 90%]
tests/test_run_pytest_workers.py ...................                     [ 90%]
tests/test_runner_boot_meta.py ....                                      [ 91%]
tests/test_runner_idle_memory.py ...........                             [ 91%]
tests/test_runner_launch_scratch_key_meta.py ........                    [ 91%]
tests/test_rust_install_cleanup.py ....                                  [ 91%]
tests/test_sase_bead_tool.py ....                                        [ 91%]
tests/test_sase_core_rs_at_reference_file_gate_smoke_tool.py ..          [ 91%]
tests/test_sase_core_rs_bead_resolution_smoke_tool.py .                  [ 91%]
tests/test_sase_core_rs_feature_flag_state_smoke_tool.py ..              [ 91%]
tests/test_sase_core_rs_glossary_line_break_smoke_tool.py ..             [ 91%]
tests/test_sase_core_rs_plan_header_smoke_tool.py ..                     [ 92%]
tests/test_sase_core_rs_telemetry_smoke_tool.py .....                    [ 92%]
tests/test_sase_core_wheel_cache_tool.py ...........                     [ 92%]
tests/test_sase_migrate_statuses.py ...                                  [ 92%]
tests/test_sase_turn_terminology.py ....                                 [ 92%]
tests/test_sdd_canonical_layout.py ..                                    [ 92%]
tests/test_setup_required_plugins_tool.py ...................            [ 93%]
tests/test_special_cases.py ...........                                  [ 93%]
tests/test_suite_gate.py .................                               [ 93%]
tests/test_suite_gate_budget.py ...............                          [ 94%]
tests/test_suite_gate_lease.py ............                              [ 94%]
tests/test_suite_gate_reclaim.py ................                        [ 95%]
tests/test_timezone_display_guard.py .                                   [ 95%]
tests/test_tool_adoption_report_tool.py .........................        [ 95%]
tests/test_tui_plan_approval_archive.py ....                             [ 95%]
tests/test_tui_plan_epic_approval.py ....                                [ 95%]
tests/test_typed_admission_wait_target.py .                              [ 95%]
tests/test_user_question_response.py ..........                          [ 96%]
tests/test_validate_changelog_tool.py ......                             [ 96%]
tests/test_validate_dependency_group_tool.py ...                         [ 96%]
tests/test_validate_sase_core_rs_contracts_fleet_tool.py ....            [ 96%]
tests/test_validate_sase_core_rs_contracts_provider_tool.py ...          [ 96%]
tests/test_validate_sase_core_rs_contracts_tool.py ..........            [ 96%]
tests/test_validate_sase_core_rs_environment_tool.py ........            [ 97%]
tests/test_validate_sase_core_rs_prompt_tool.py .....                    [ 97%]
tests/test_validate_sase_core_rs_runtime_tool.py ..................      [ 97%]
tests/test_validate_sase_core_rs_tool.py ....................            [ 98%]
tests/test_validate_sase_core_rs_version_tool.py ..............          [ 98%]
tests/test_validate_test_environment_tool.py ....................        [ 99%]
tests/test_wait_dependency_slot_queued_session_members.py ........       [ 99%]
tests/turns/test_followup_latch_guard.py .....                           [ 99%]
tests/turns/test_followup_vcs_preallocation.py ............              [ 99%]
tests/workspace_provider/test_workspace_lease_submit.py .......          [100%]

=================================== FAILURES ===================================
_________ test_dev_install_over_a_regular_wheel_never_hides_the_module _________

rust_install = RustInstallSandbox(root=PosixPath('/var/tmp/sase-75285096/pytest-of-bryan/pytest-1/test_dev_install_over_a_regula0'), ...E_DIR': '/var/tmp/sase-75285096/pytest-of-bryan/pytest-1/test_dev_install_over_a_regula0/uv-cache', 'UV_OFFLINE': '1'})

    def test_dev_install_over_a_regular_wheel_never_hides_the_module(
        rust_install: RustInstallSandbox,
    ) -> None:
        """``rust-install`` can leave a cached wheel that the dev build replaces."""
        rust_install.set_build("wheel")
        rust_install.install_wheel()
        shadow = rust_install.site_packages / "sase_core_rs"
        assert (shadow / "sase_core_rs.abi3.so").is_file()
    
        with rust_install.importers() as imports:
            rust_install.set_build("v1")
            rust_install.install()
    
>       assert imports.failures == set()
E       assert {(1, "Attribu...e 'PAYLOAD'")} == set()
E         
E         Extra items in the left set:
E         (1, "AttributeError: module 'sase_core_rs' has no attribute 'PAYLOAD'")
E         Use -v to get more diff

tests/dev_update/test_swap_repro_native.py:293: AssertionError
=============================== warnings summary ===============================
.venv/lib/python3.14/site-packages/_pytest/config/__init__.py:885
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/config/__init__.py:885: PytestAssertRewriteWarning: Module already imported so cannot be rewritten; tests._axe_lumberjack_fixtures
    self.import_plugin(import_spec)

tests/test_procs_supervisor.py::test_starter_exit_does_not_kill_a_released_proc
  <frozen os>:898: DeprecationWarning: This process (pid=1511590) is multi-threaded, use of fork() may lead to deadlocks in the child.

tests/test_run_agent_runner_bootstrap_errors.py::test_preprocessing_failure_records_failed_done_and_finalizes
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_run_agent_runner_bootstrap_errors.py::test_preprocessing_failure_records_failed_done_and_finalizes changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_run_agent_runner_bootstrap_errors.py::test_refreshed_bootstrap_preserves_phase_launch_metadata
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_run_agent_runner_bootstrap_errors.py::test_refreshed_bootstrap_preserves_phase_launch_metadata changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_run_agent_runner_bootstrap_errors.py::test_user_kill_during_bootstrap_preserves_exit_and_skips_error_recording
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_run_agent_runner_bootstrap_errors.py::test_user_kill_during_bootstrap_preserves_exit_and_skips_error_recording changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
============================= slowest 20 durations =============================
61.58s call     tests/test_launch_request_staging.py::test_typed_plan_and_continuation_survive_adoption
29.54s call     tests/continuation/test_launch_local_capture_chain.py::test_twenty_launch_agent_monitor_cycles_keep_only_local_authored_text
19.93s call     tests/test_project_display_presentation_audit.py::test_display_fallback_exemptions_name_existing_sites_and_rationales
19.45s call     tests/test_project_display_presentation_audit.py::test_project_display_name_fallback_lives_only_in_chokepoint
14.00s call     tests/fakey/test_agent_hijack_canary.py::test_monitor_hijack_continue_same_workspace
12.48s call     tests/fakey/test_agent_hijack_canary.py::test_monitor_hijack_rerun_same_workspace
10.34s call     tests/fakey/test_agent_hijack_canary.py::test_anonymous_tmp_workflow_hijack_continue_same_workspace
9.46s call     tests/fakey/test_agent_hijack_canary.py::test_finalizing_latch_suppresses_staged_pipe_then_continues_same_workspace
9.44s call     tests/fakey/test_agent_hijack_canary.py::test_session_hijack_chooses_running_member_one
9.15s call     tests/test_timezone_display_guard.py::test_no_system_clock_display_sites
9.08s call     tests/test_procs_supervisor.py::test_starter_exit_does_not_kill_a_released_proc
7.14s call     tests/test_project_display_presentation_audit.py::test_project_labels_never_derive_from_paths
7.09s call     tests/test_project_display_presentation_audit.py::test_path_label_exemptions_name_existing_sites_and_rationales
6.89s call     tests/test_patch_stitch_terminology_audit.py::test_real_repositories_keep_required_retained_categories
6.28s call     tests/monitor/test_monitor_proc_facade.py::test_background_grandchild_and_resistant_group_are_stopped
6.21s call     tests/fakey/test_pipe_e2e.py::test_two_link_chain_then_bound_leaves_the_agent_running
5.56s call     tests/test_procs_supervisor.py::test_process_group_kill_reaps_grandchildren_and_resistant_children
4.99s call     tests/fakey/test_pipe_e2e.py::test_default_pipe_creates_agent_session_member_with_fork_and_shared_workspace
4.88s call     tests/fakey/test_agent_hijack_canary.py::test_finalizing_latch_without_handoff_moots_and_keeps_real_outcome
4.46s call     tests/test_gemini_active_surface_guard.py::test_no_gemini_cli_provider_surface_in_active_tree
=========================== short test summary info ============================
FAILED tests/dev_update/test_swap_repro_native.py::test_dev_install_over_a_regular_wheel_never_hides_the_module
============ 1 failed, 3794 passed, 5 warnings in 738.25s (0:12:18) ============
error: recipe `test-scoped` failed on line 735 with exit code 1
error: recipe `check` failed on line 1016 with exit code 1
failed  exit=1  duration=1056736ms
unattrib  40.3s
triage test (scoped): 1 NEW stopped
NEW test (scoped): FAILED tests/dev_update/test_swap_repro_native.py::test_dev_install_over_a_regular_wheel_never_hides_the_module — recorded evidence; no owner
verdict: new_failures — 1 NEW; exit 1

