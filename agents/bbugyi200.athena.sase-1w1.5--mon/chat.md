# Chat History - ace-run (sase-1w1.5--mon)

- **TIMESTAMP:** 2026-11-29 16:16:22 EST
- **MODEL:** muse/muse-spark-1.3-contributor
- **AGENT:** sase-1w1.5--mon

## Prompt

sase monitor start --command 'just check' --reason 'Verify before host completion'

## Response

sase tool run 6e61efbab35c366d3a6bc5216f0d556f
[setup] fast-forwarded /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_20/sase/repos/linked/sase-core to origin/master
[validate_sase_core_rs_version] sase-core checkout is ahead of sase's compatibility window: source version 0.45.1 from /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_20/sase/repos/linked/sase-core/Cargo.toml does not satisfy `sase`'s `sase-core-rs==0.44.2` dependency in pyproject.toml. No action is needed: editable installs build from the checkout regardless, and `tools/ratchet_core_pin` moves the published pin on the release branch at release time.
[core-source] linked sase-core source changed since the extension was built; flagging an extension rebuild.
[setup] Note: the sase-core checkout is ahead of the published sase-core-rs pin in pyproject.toml; dev installs build from /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_20/sase/repos/linked/sase-core regardless. This is normal — the release-branch reconciler ratchets the published pin at release time, so no action is needed here.
[setup] Rebuilding sase_core_rs: linked sase-core source changed since the extension was built.
[validate_sase_core_rs_version] sase-core checkout is ahead of sase's compatibility window: source version 0.45.1 from /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_20/sase/repos/linked/sase-core/Cargo.toml does not satisfy `sase`'s `sase-core-rs==0.44.2` dependency in pyproject.toml. No action is needed: editable installs build from the checkout regardless, and `tools/ratchet_core_pin` moves the published pin on the release branch at release time.
[rust-install] Note: the sase-core checkout is ahead of the published sase-core-rs pin in pyproject.toml; dev builds from /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_20/sase/repos/linked/sase-core ignore it. This is normal — the release-branch reconciler ratchets the published pin at release time, so no action is needed here.
# Harden cargo crate downloads against transient crates.io flakiness.
# CI has hit `curl ... [16] Error in the HTTP2 framing layer` while
# maturin's `cargo metadata` fetches deps; disabling HTTP/2 multiplexing
# and raising the retry count makes the download resilient. Both are
# overridable from the environment.
# Capture the source identity after the checkout refresh above and before
# the build below. It is written to the venv only after a successful
# install (wheel-cache hit or `maturin develop` alike), so an edit made
# during the build still reads as stale on the next check.
[sase-core-wheel-cache] miss: no exact cached wheel
[sase-core-wheel-cache] Waiting for the shared build lock for 0e7e0575252a (up to 900s).
[rust-install] Installing cached sase_core_rs wheel from /home/bryan/.sase/cache/sase-core-artifacts/0e7e0575252a9e27418ce6b090ad4518e0024694038a1b7ede1538da2612c7d6/sase_core_rs-0.45.1-cp312-abi3-manylinux_2_39_x86_64.whl.
Resolved 1 package in 15ms
Prepared 1 package in 163ms
Uninstalled 1 package in 2ms
Installed 1 package in 7ms
 - sase-core-rs==0.45.1 (from file:///home/bryan/.sase/cache/sase-core-artifacts/1db46661408e70c4cf8933f635feb85584c5be9fc67beb729314efad91a1445d/sase_core_rs-0.45.1-cp312-abi3-manylinux_2_39_x86_64.whl)
 + sase-core-rs==0.45.1 (from file:///home/bryan/.sase/cache/sase-core-artifacts/0e7e0575252a9e27418ce6b090ad4518e0024694038a1b7ede1538da2612c7d6/sase_core_rs-0.45.1-cp312-abi3-manylinux_2_39_x86_64.whl)
# Keep the LSP server in lockstep with the extension: both are built
# from the same sase-core checkout, and the ACE/LSP parity tests
# compare their directive contracts.
[sase-core-wheel-cache] miss: no exact cached wheel
   Compiling libc v0.2.186
   Compiling proc-macro2 v1.0.106
   Compiling unicode-ident v1.0.24
   Compiling quote v1.0.45
   Compiling zerocopy v0.8.48
   Compiling memchr v2.8.0
   Compiling cfg-if v1.0.4
   Compiling serde_core v1.0.228
   Compiling crossbeam-utils v0.8.21
   Compiling shlex v1.3.0
   Compiling find-msvc-tools v0.1.9
   Compiling regex-syntax v0.8.10
   Compiling siphasher v1.0.4
   Compiling version_check v0.9.5
   Compiling autocfg v1.5.0
   Compiling serde v1.0.228
   Compiling crossbeam-epoch v0.9.21
   Compiling zmij v1.0.21
   Compiling once_cell v1.21.4
   Compiling crossbeam-deque v0.8.8
   Compiling serde_json v1.0.149
   Compiling cc v1.2.61
   Compiling phf_shared v0.11.3
   Compiling num-traits v0.2.19
   Compiling log v0.4.29
   Compiling aho-corasick v1.1.4
   Compiling hashbrown v0.17.0
   Compiling getrandom v0.2.17
   Compiling pin-project-lite v0.2.17
   Compiling ucd-trie v0.1.7
   Compiling phf v0.11.3
   Compiling iana-time-zone v0.1.65
   Compiling equivalent v1.0.2
   Compiling psm v0.1.24
   Compiling stacker v0.1.25
   Compiling rand_core v0.6.4
   Compiling ahash v0.8.12
   Compiling regex-automata v0.4.14
   Compiling itoa v1.0.18
   Compiling bitflags v2.11.1
   Compiling smallvec v1.15.1
   Compiling chrono v0.4.44
   Compiling indexmap v2.14.0
   Compiling bstr v1.13.1
   Compiling generic-array v0.14.7
   Compiling ppv-lite86 v0.2.21
   Compiling futures-sink v0.3.32
   Compiling same-file v1.0.6
   Compiling futures-core v0.3.32
   Compiling libm v0.2.16
   Compiling errno v0.3.14
   Compiling walkdir v2.5.0
   Compiling tracing-core v0.1.36
   Compiling syn v2.0.117
   Compiling syn v3.0.9
   Compiling pest v2.9.4
   Compiling typenum v1.20.0
   Compiling rand_chacha v0.3.1
   Compiling regex v1.12.3
   Compiling globset v0.4.19
   Compiling parking_lot_core v0.9.12
   Compiling signal-hook-registry v1.4.8
   Compiling futures-channel v0.3.32
   Compiling hashbrown v0.14.5
   Compiling rand v0.8.6
   Compiling socket2 v0.6.3
   Compiling parse-zoneinfo v0.3.1
   Compiling mio v1.2.0
   Compiling deunicode v1.6.2
   Compiling scopeguard v1.2.0
   Compiling ignore v0.4.32
   Compiling phf_generator v0.11.3
   Compiling futures-task v0.3.32
   Compiling lazy_static v1.5.0
   Compiling pest_meta v2.9.4
   Compiling slab v0.4.12
   Compiling futures-io v0.3.32
   Compiling bytes v1.11.1
   Compiling humansize v2.1.3
   Compiling slug v0.1.6
   Compiling lock_api v0.4.14
   Compiling serde_derive v1.0.228
   Compiling futures-macro v0.3.32
   Compiling tokio-macros v2.7.0
   Compiling tracing-attributes v0.1.31
   Compiling globwalk v0.9.1
   Compiling unicode-segmentation v1.13.3
   Compiling anstyle v1.0.14
   Compiling phf_codegen v0.11.3
   Compiling futures-util v0.3.32
   Compiling clap_lex v1.1.1
   Compiling tracing v0.1.44
   Compiling pkg-config v0.3.33
   Compiling tokio v1.52.2
   Compiling heck v0.5.0
   Compiling pest_generator v2.9.4
   Compiling thiserror v1.0.69
   Compiling either v1.19.0
   Compiling vcpkg v0.2.15
   Compiling rayon-core v1.13.0
   Compiling percent-encoding v2.3.2
   Compiling clap_builder v4.6.7
   Compiling chrono-tz-build v0.3.0
   Compiling clap_derive v4.6.7
   Compiling pest_derive v2.9.4
   Compiling block-buffer v0.10.4
   Compiling crypto-common v0.1.7
   Compiling thiserror-impl v1.0.69
   Compiling encoding_rs v0.8.35
   Compiling json5 v0.4.1
   Compiling libsqlite3-sys v0.30.1
   Compiling tower-layer v0.3.3
   Compiling tower-service v0.3.3
   Compiling sync_wrapper v1.0.2
   Compiling winnow v1.0.4
   Compiling getrandom v0.4.2
   Compiling chrono-tz v0.9.0
   Compiling rustix v1.1.4
   Compiling digest v0.10.7
   Compiling clap v4.6.7
   Compiling toml_parser v1.1.5+spec-1.1.0
   Compiling dashmap v6.1.0
   Compiling itertools v0.11.0
   Compiling tower v0.5.3
   Compiling tokio-util v0.7.18
   Compiling encoding_rs_io v0.1.8
   Compiling colored v2.2.0
   Compiling derive_arbitrary v1.5.0
   Compiling toml_datetime v0.7.5+spec-1.1.0
   Compiling serde_spanned v1.1.2
   Compiling memmap2 v0.9.11
   Compiling grep-matcher v0.1.9
   Compiling bitflags v1.3.2
   Compiling httparse v1.10.1
   Compiling tera v1.20.1
   Compiling sase_workspace_hack v0.1.0 (/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_20/sase/repos/linked/sase-core/crates/sase_workspace_hack)
   Compiling home v0.5.12
   Compiling linux-raw-sys v0.12.1
   Compiling cpufeatures v0.2.17
   Compiling toml_writer v1.1.3+spec-1.1.0
   Compiling winnow v0.7.15
   Compiling rayon v1.12.0
   Compiling arbitrary v1.5.0
   Compiling clap-cargo v0.18.3
   Compiling table_formatter v0.6.1
   Compiling fluent-uri v0.1.4
   Compiling grep-searcher v0.1.17
   Compiling etcetera v0.8.0
   Compiling parking_lot v0.12.5
   Compiling serde_repr v0.1.20
   Compiling hashlink v0.9.1
   Compiling crossbeam-channel v0.5.17
   Compiling tokei v15.0.0
   Compiling term_size v0.3.2
   Compiling fallible-iterator v0.3.0
   Compiling fallible-streaming-iterator v0.1.9
   Compiling unsafe-libyaml v0.2.11
   Compiling toml v0.9.12+spec-1.1.0
   Compiling tinyvec v1.13.3
   Compiling ryu v1.0.23
   Compiling fastrand v2.4.1
   Compiling lsp-types v0.97.0
   Compiling sha2 v0.10.9
   Compiling sha1 v0.10.7
   Compiling futures v0.3.32
   Compiling sharded-slab v0.1.7
   Compiling matchers v0.2.0
   Compiling tracing-log v0.2.0
   Compiling fs2 v0.4.3
   Compiling serde_yaml v0.9.34+deprecated
   Compiling thread_local v1.1.9
   Compiling tempfile v3.27.0
   Compiling semver v1.0.28
   Compiling hex v0.4.3
   Compiling unicode-normalization v0.1.25
   Compiling unicode-casefold v0.2.0
   Compiling nu-ansi-term v0.50.3
   Compiling unicode-width v0.2.2
   Compiling tracing-subscriber v0.3.23
   Compiling tower-lsp-server v0.21.1
   Compiling rusqlite v0.32.1
   Compiling sase_core v0.45.1 (/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_20/sase/repos/linked/sase-core/crates/sase_core)
   Compiling sase_macro_lsp v0.45.1 (/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_20/sase/repos/linked/sase-core/crates/sase_macro_lsp)
    Finished `dev-update` profile [optimized] target(s) in 5m 49s
[rust-lsp-install] Installing cached LSP binary from /home/bryan/.sase/cache/sase-core-artifacts/df59baa301c25e13ae8eac45d9f324b0e94bd89ac53431388aec8583045b471c/sase-macro-lsp.
[rust-lsp-install] installed /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_20/.venv/bin/sase-macro-lsp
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
[core-floor-probe] stale_actionable: sase-core-rs==0.44.2 is missing 60 capability(s) that exist in a published sase-core release.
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
[core-floor-probe] decide_local_command_trust: first appears in sase-core e7647bf (feat(config): add digest-pinned local-command trust contract and bindings); release v0.45.0 contains it.
[core-floor-probe] decide_publication_standing: first appears in sase-core 3c3263f (feat(publication): add standing-alert decider with capped backoff); release v0.45.0 contains it.
[core-floor-probe] detect_question_copy_candidates: first appears in sase-core 8cb07c3 (feat(question-copy): add conservative text candidate detector); release v0.45.0 contains it.
[core-floor-probe] digest_local_commands: first appears in sase-core e7647bf (feat(config): add digest-pinned local-command trust contract and bindings); release v0.45.0 contains it.
[core-floor-probe] display_question_copy: first appears in sase-core 76638b5 (feat(questions): add question copy contracts); release v0.45.0 contains it.
[core-floor-probe] evaluate_inactive_staged_handoff: first appears in sase-core 34461b7 (fix(staged-handoff): ignore inactive failed-origin ownership); release v0.45.1 contains it.
[core-floor-probe] filter_trusted_local_layer: first appears in sase-core e7647bf (feat(config): add digest-pinned local-command trust contract and bindings); release v0.45.0 contains it.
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
{"cache_hit": true, "capabilities": [{"commit": "8cedd45", "name": "agent_artifact_list_wire_schema_version", "release": "v0.45.0", "subject": "feat: add compact agent-list wire contracts and PyO3 bindings"}, {"commit": "9940715", "name": "agent_hijack_decide", "release": "v0.45.0", "subject": "feat(agent-hijack): add eligibility v2 wire, occupant selection, stop_blocked ledger"}, {"commit": "9940715", "name": "agent_hijack_eligibility_wire_schema_version", "release": "v0.45.0", "subject": "feat(agent-hijack): add eligibility v2 wire, occupant selection, stop_blocked ledger"}, {"commit": "e9b1cf0", "name": "agent_hijack_latch_observe", "release": "v0.45.0", "subject": "feat(agent-hijack): add latch ledger policy and bindings"}, {"commit": "e9b1cf0", "name": "agent_hijack_latch_wire_schema_version", "release": "v0.45.0", "subject": "feat(agent-hijack): add latch ledger policy and bindings"}, {"commit": "9940715", "name": "agent_hijack_select_occupant", "release": "v0.45.0", "subject": "feat(agent-hijack): add eligibility v2 wire, occupant selection, stop_blocked ledger"}, {"commit": "6524f37", "name": "append_notification_counts_with_options", "release": "v0.45.0", "subject": "feat(notifications): store oversized payloads in sidecars"}, {"commit": "6524f37", "name": "append_notification_with_options", "release": "v0.45.0", "subject": "feat(notifications): store oversized payloads in sidecars"}, {"commit": "6cd9a0c", "name": "apply_chop_batch_transition", "release": "v0.45.0", "subject": "feat(axe-chop): versioned crash-safe chop batch contract"}, {"commit": "19b89ac", "name": "artifact_file_association_query", "release": "v0.45.0", "subject": "feat(artifact-file): add targeted association query over JSONL index"}, {"commit": "19b89ac", "name": "artifact_file_association_query_wire_schema_version", "release": "v0.45.0", "subject": "feat(artifact-file): add targeted association query over JSONL index"}, {"commit": "3992fce", "name": "artifact_read_audit_query", "release": "v0.45.0", "subject": "feat(audit-query): query artifact-read audit logs"}, {"commit": "3992fce", "name": "artifact_read_audit_query_wire_schema_version", "release": "v0.45.0", "subject": "feat(audit-query): query artifact-read audit logs"}, {"commit": "3a32a23", "name": "axe_error_wire_schema_version", "release": "v0.45.0", "subject": "feat(axe-error): add volatile-token normalizer and signature grouping"}, {"commit": "9f9341e", "name": "bead_touch_member_query", "release": "v0.45.0", "subject": "feat(bead): add member-targeted touch index query with streaming views fold"}, {"commit": "9f9341e", "name": "bead_touch_member_query_wire_schema_version", "release": "v0.45.0", "subject": "feat(bead): add member-targeted touch index query with streaming views fold"}, {"commit": "cb76eb2", "name": "bead_triage_owner_candidates", "release": "v0.45.0", "subject": "feat(bead): project triage owner candidates from the read model"}, {"commit": "9f9341e", "name": "bead_view_member_query", "release": "v0.45.0", "subject": "feat(bead): add member-targeted touch index query with streaming views fold"}, {"commit": "b1a0363", "name": "chop_batch_generation_matches", "release": "v0.45.0", "subject": "feat(axe-chop): add clan-scoped generation match and cancelled settlement"}, {"commit": "6524f37", "name": "compact_notification_store", "release": "v0.45.0", "subject": "feat(notifications): store oversized payloads in sidecars"}, {"commit": "e7647bf", "name": "decide_local_command_trust", "release": "v0.45.0", "subject": "feat(config): add digest-pinned local-command trust contract and bindings"}, {"commit": "3c3263f", "name": "decide_publication_standing", "release": "v0.45.0", "subject": "feat(publication): add standing-alert decider with capped backoff"}, {"commit": "8cb07c3", "name": "detect_question_copy_candidates", "release": "v0.45.0", "subject": "feat(question-copy): add conservative text candidate detector"}, {"commit": "e7647bf", "name": "digest_local_commands", "release": "v0.45.0", "subject": "feat(config): add digest-pinned local-command trust contract and bindings"}, {"commit": "76638b5", "name": "display_question_copy", "release": "v0.45.0", "subject": "feat(questions): add question copy contracts"}, {"commit": "34461b7", "name": "evaluate_inactive_staged_handoff", "release": "v0.45.1", "subject": "fix(staged-handoff): ignore inactive failed-origin ownership"}, {"commit": "e7647bf", "name": "filter_trusted_local_layer", "release": "v0.45.0", "subject": "feat(config): add digest-pinned local-command trust contract and bindings"}, {"commit": "f0034a7", "name": "gate_failure_resurface_decision", "release": "v0.45.0", "subject": "feat(agent-scan,notifications): project gate failure and dismissal timestamps with shared resurface policy"}, {"commit": "3a32a23", "name": "group_axe_errors", "release": "v0.45.0", "subject": "feat(axe-error): add volatile-token normalizer and signature grouping"}, {"commit": "e9b1cf0", "name": "hijack_latch_force_eligibility", "release": "v0.45.0", "subject": "feat(agent-hijack): add latch ledger policy and bindings"}, {"commit": "e9b1cf0", "name": "hijack_latch_reconcile", "release": "v0.45.0", "subject": "feat(agent-hijack): add latch ledger policy and bindings"}, {"commit": "233cb41", "name": "local_command_trust_store_allow", "release": "v0.45.0", "subject": "feat(config): persist digest-pinned local command trust"}, {"commit": "233cb41", "name": "local_command_trust_store_get", "release": "v0.45.0", "subject": "feat(config): persist digest-pinned local command trust"}, {"commit": "233cb41", "name": "local_command_trust_store_revoke", "release": "v0.45.0", "subject": "feat(config): persist digest-pinned local command trust"}, {"commit": "e7647bf", "name": "local_command_trust_wire_schema_version", "release": "v0.45.0", "subject": "feat(config): add digest-pinned local-command trust contract and bindings"}, {"commit": "a4b1c84", "name": "lookup_agent_artifacts", "release": "v0.45.0", "subject": "feat(agent-scan): add read-only indexed artifact identity lookups"}, {"commit": "d201086", "name": "lookup_named_dismissed_bundle", "release": "v0.45.0", "subject": "feat(agent-scan): add bounded named lookup selection"}, {"commit": "c5e60d7", "name": "memory_audit_query", "release": "v0.45.0", "subject": "feat(audit-query): add targeted memory audit query over JSONL"}, {"commit": "c5e60d7", "name": "memory_audit_query_wire_schema_version", "release": "v0.45.0", "subject": "feat(audit-query): add targeted memory audit query over JSONL"}, {"commit": "3a32a23", "name": "normalize_error_signature", "release": "v0.45.0", "subject": "feat(axe-error): add volatile-token normalizer and signature grouping"}, {"commit": "76638b5", "name": "normalize_question_copy", "release": "v0.45.0", "subject": "feat(questions): add question copy contracts"}, {"commit": "1191f9a", "name": "plan_prompt_command_substitution", "release": "v0.45.0", "subject": "feat: add prompt command-substitution source policy"}, {"commit": "e7647bf", "name": "project_local_commands", "release": "v0.45.0", "subject": "feat(config): add digest-pinned local-command trust contract and bindings"}, {"commit": "1fb9701", "name": "project_monitor_turn_state", "release": "v0.45.0", "subject": "feat(staged-handoff): project held staged monitors as first-class state"}, {"commit": "1191f9a", "name": "prompt_command_substitution_wire_schema_version", "release": "v0.45.0", "subject": "feat: add prompt command-substitution source policy"}, {"commit": "8cedd45", "name": "query_agent_artifact_index_list", "release": "v0.45.0", "subject": "feat: add compact agent-list wire contracts and PyO3 bindings"}, {"commit": "575d430", "name": "query_agent_artifact_index_reusable", "release": "v0.45.0", "subject": "fix(agent-scan): validate reusable full index payloads"}, {"commit": "6cd9a0c", "name": "reconcile_chop_batch", "release": "v0.45.0", "subject": "feat(axe-chop): versioned crash-safe chop batch contract"}, {"commit": "6524f37", "name": "reconcile_notification_rows_with_options", "release": "v0.45.0", "subject": "feat(notifications): store oversized payloads in sidecars"}, {"commit": "6524f37", "name": "resolve_notification_payloads", "release": "v0.45.0", "subject": "feat(notifications): store oversized payloads in sidecars"}, {"commit": "8cedd45", "name": "scan_agent_artifact_dirs_list", "release": "v0.45.0", "subject": "feat: add compact agent-list wire contracts and PyO3 bindings"}, {"commit": "8cedd45", "name": "scan_agent_artifacts_list", "release": "v0.45.0", "subject": "feat: add compact agent-list wire contracts and PyO3 bindings"}, {"commit": "b9f33b0", "name": "select_agent_artifact_group", "release": "v0.45.0", "subject": "feat(agent-scan): select indexed session and clan generations"}, {"commit": "d201086", "name": "select_named_agent", "release": "v0.45.0", "subject": "feat(agent-scan): add bounded named lookup selection"}, {"commit": "7ac2081", "name": "select_unscanned_coverage", "release": "v0.45.0", "subject": "feat(finalizer): add shared unscanned-writes coverage and repair policy"}, {"commit": "7ac2081", "name": "suggest_unscanned_repair", "release": "v0.45.0", "subject": "feat(finalizer): add shared unscanned-writes coverage and repair policy"}, {"commit": "6cd9a0c", "name": "summarize_chop_batch", "release": "v0.45.0", "subject": "feat(axe-chop): versioned crash-safe chop batch contract"}, {"commit": "7ac2081", "name": "unscanned_wire_schema_version", "release": "v0.45.0", "subject": "feat(finalizer): add shared unscanned-writes coverage and repair policy"}, {"commit": "6524f37", "name": "upsert_notification_with_options", "release": "v0.45.0", "subject": "feat(notifications): store oversized payloads in sidecars"}, {"commit": "6cd9a0c", "name": "validate_chop_batch_manifest", "release": "v0.45.0", "subject": "feat(axe-chop): versioned crash-safe chop batch contract"}], "declared_floor": "0.44.2", "exit_code": 3, "message": "sase-core-rs==0.44.2 is missing 60 capability(s) that exist in a published sase-core release.", "status": "stale_actionable"}
✓ committed plans
✓ docs (build + links)

