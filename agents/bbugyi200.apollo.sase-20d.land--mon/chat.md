# Chat History - ace-run (sase-20d.land--mon)

- **TIMESTAMP:** 2026-12-19 16:22:38 EST
- **MODEL:** agy/gemini-4-neon-xhigh
- **AGENT:** sase-20d.land--mon

## Prompt

sase monitor start --command 'just check' --reason 'Verify sase-20d landing edits before host completion'

## Response

sase tool run 9676eb9a19d83429f38285060845c9e0
[setup] fast-forwarded /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/sase/repos/linked/sase-core to origin/master
[validate_sase_core_rs_version] sase-core checkout is ahead of sase's compatibility window: source version 0.46.13 from /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/sase/repos/linked/sase-core/Cargo.toml does not satisfy `sase`'s `sase-core-rs==0.44.2` dependency in pyproject.toml. No action is needed: editable installs build from the checkout regardless, and `tools/ratchet_core_pin` moves the published pin on the release branch at release time.
[validate_sase_core_rs] installed sase-core-rs distribution version 0.46.12 disagrees with the /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/sase/repos/linked/sase-core/Cargo.toml checkout version 0.46.13; the checkout moved and the extension was not rebuilt. Run `just install-venv`.
[core-source] linked sase-core source changed since the extension was built; flagging an extension rebuild.
[setup] Note: the sase-core checkout is ahead of the published sase-core-rs pin in pyproject.toml; dev installs build from /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/sase/repos/linked/sase-core regardless. This is normal — the release-branch reconciler ratchets the published pin at release time, so no action is needed here.
[setup] Rebuilding sase_core_rs: linked sase-core source changed since the extension was built.
# Refuse a checkout whose HEAD lacks sase-core-revision.txt (the CI pin);
# the published-pin check below guards a different, older floor.
[validate_sase_core_rs_version] sase-core checkout is ahead of sase's compatibility window: source version 0.46.13 from /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/sase/repos/linked/sase-core/Cargo.toml does not satisfy `sase`'s `sase-core-rs==0.44.2` dependency in pyproject.toml. No action is needed: editable installs build from the checkout regardless, and `tools/ratchet_core_pin` moves the published pin on the release branch at release time.
[rust-install] Note: the sase-core checkout is ahead of the published sase-core-rs pin in pyproject.toml; dev builds from /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/sase/repos/linked/sase-core ignore it. This is normal — the release-branch reconciler ratchets the published pin at release time, so no action is needed here.
# Harden cargo crate downloads against transient crates.io flakiness.
# CI has hit `curl ... [16] Error in the HTTP2 framing layer` while
# maturin's `cargo metadata` fetches deps; disabling HTTP/2 multiplexing
# and raising the retry count makes the download resilient. Both are
# overridable from the environment.
# Capture the source identity after the checkout refresh above and before
# the build below. It is written to the venv only after a successful
# install (wheel-cache hit or source build alike), so an edit made
# during the build still reads as stale on the next check.
[sase-core-wheel-cache] miss: no exact cached wheel
🍹 Building a mixed python/rust project
🐍 Found CPython 3.12 at /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/bin/python
🔗 Found pyo3 bindings with abi3-py3.12 support
📡 Using build options features from pyproject.toml
   Compiling sase_core v0.46.13 (/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/sase/repos/linked/sase-core/crates/sase_core)
   Compiling sase_gateway v0.46.13 (/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/sase/repos/linked/sase-core/crates/sase_gateway)
apollo-rustc-wrapper: waiting for compile slot crate=sase_gateway elapsed=0s
apollo-rustc-wrapper: waiting for compile slot crate=sase_gateway elapsed=60s
apollo-rustc-wrapper: waiting for compile slot crate=sase_gateway elapsed=120s
apollo-rustc-wrapper: waiting for compile slot crate=sase_gateway elapsed=180s
apollo-rustc-wrapper: waiting for compile slot crate=sase_gateway elapsed=240s
apollo-rustc-wrapper: waiting for compile slot crate=sase_gateway elapsed=300s
apollo-rustc-wrapper: waiting for compile slot crate=sase_gateway elapsed=360s
apollo-rustc-wrapper: waiting for compile slot crate=sase_gateway elapsed=420s
apollo-rustc-wrapper: waiting for compile slot crate=sase_gateway elapsed=480s
   Compiling sase_core_py v0.46.13 (/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/sase/repos/linked/sase-core/crates/sase_core_py)
    Finished `release` profile [optimized] target(s) in 30m 39s
📦 Built wheel for abi3 Python ≥ 3.12 to /home/bryan/.sase/cache/sase-core-artifacts/.build-3p1su63i/sase_core_rs-0.46.13-cp312-abi3-manylinux_2_39_x86_64.whl
[rust-install] Installing cached sase_core_rs wheel from /home/bryan/.sase/cache/sase-core-artifacts/e4d29f07e32d2bb37a8a73f12c0536a968cca32a0550f2ff53a9963f850cb9c1/sase_core_rs-0.46.13-cp312-abi3-manylinux_2_39_x86_64.whl.
Resolved 1 package in 1ms
Prepared 1 package in 261ms
Uninstalled 1 package in 4ms
Installed 1 package in 6ms
 - sase-core-rs==0.46.12 (from file:///home/bryan/.sase/cache/sase-core-artifacts/3235f1e2446e330128be7c0e875a68ee51a34acdc1d2316661c40b7bcf64ef5a/sase_core_rs-0.46.12-cp312-abi3-manylinux_2_39_x86_64.whl)
 + sase-core-rs==0.46.13 (from file:///home/bryan/.sase/cache/sase-core-artifacts/e4d29f07e32d2bb37a8a73f12c0536a968cca32a0550f2ff53a9963f850cb9c1/sase_core_rs-0.46.13-cp312-abi3-manylinux_2_39_x86_64.whl)
# Keep the LSP server in lockstep with the extension: both are built
# from the same sase-core checkout, and the ACE/LSP parity tests
# compare their directive contracts.
[sase-core-wheel-cache] miss: no exact cached wheel
   Compiling libc v0.2.186
   Compiling proc-macro2 v1.0.106
   Compiling unicode-ident v1.0.24
   Compiling quote v1.0.45
   Compiling zerocopy v0.8.48
   Compiling cfg-if v1.0.4
   Compiling memchr v2.8.0
   Compiling serde_core v1.0.228
   Compiling crossbeam-utils v0.8.21
   Compiling shlex v1.3.0
   Compiling find-msvc-tools v0.1.9
   Compiling regex-syntax v0.8.10
   Compiling serde v1.0.228
   Compiling autocfg v1.5.0
   Compiling zmij v1.0.21
   Compiling siphasher v1.0.4
   Compiling version_check v0.9.5
   Compiling cc v1.2.61
   Compiling phf_shared v0.11.3
   Compiling crossbeam-epoch v0.9.21
   Compiling once_cell v1.21.4
   Compiling serde_json v1.0.149
   Compiling crossbeam-deque v0.8.8
   Compiling typenum v1.20.0
   Compiling num-traits v0.2.19
   Compiling phf v0.11.3
   Compiling smallvec v1.15.1
   Compiling aho-corasick v1.1.4
   Compiling log v0.4.29
   Compiling syn v2.0.117
   Compiling syn v3.0.9
   Compiling equivalent v1.0.2
   Compiling pin-project-lite v0.2.17
   Compiling hashbrown v0.17.0
   Compiling ucd-trie v0.1.7
   Compiling getrandom v0.2.17
   Compiling iana-time-zone v0.1.65
   Compiling rand_core v0.6.4
   Compiling regex-automata v0.4.14
   Compiling psm v0.1.24
   Compiling stacker v0.1.25
   Compiling chrono v0.4.44
   Compiling indexmap v2.14.0
   Compiling ahash v0.8.12
   Compiling itoa v1.0.18
   Compiling pest v2.9.4
   Compiling bitflags v2.11.1
   Compiling bstr v1.13.1
   Compiling generic-array v0.14.7
   Compiling futures-sink v0.3.32
   Compiling same-file v1.0.6
   Compiling libm v0.2.16
   Compiling anstyle v1.0.14
   Compiling futures-core v0.3.32
   Compiling walkdir v2.5.0
   Compiling errno v0.3.14
   Compiling tracing-core v0.1.36
   Compiling parking_lot_core v0.9.12
   Compiling signal-hook-registry v1.4.8
   Compiling futures-channel v0.3.32
   Compiling pest_meta v2.9.4
   Compiling mio v1.2.0
   Compiling socket2 v0.6.3
   Compiling hybrid-array v0.4.16
   Compiling encoding_rs v0.8.35
   Compiling ppv-lite86 v0.2.21
   Compiling futures-io v0.3.32
   Compiling rand_chacha v0.3.1
   Compiling scopeguard v1.2.0
   Compiling lazy_static v1.5.0
   Compiling futures-task v0.3.32
   Compiling deunicode v1.6.2
   Compiling slab v0.4.12
   Compiling pest_generator v2.9.4
   Compiling hashbrown v0.14.5
   Compiling bytes v1.11.1
   Compiling slug v0.1.6
   Compiling lock_api v0.4.14
   Compiling rand v0.8.6
   Compiling encoding_rs_io v0.1.8
   Compiling humansize v2.1.3
   Compiling regex v1.12.3
   Compiling globset v0.4.19
   Compiling parse-zoneinfo v0.3.1
   Compiling ignore v0.4.32
   Compiling pest_derive v2.9.4
   Compiling thiserror v1.0.69
   Compiling phf_generator v0.11.3
   Compiling unicode-segmentation v1.13.3
   Compiling cpufeatures v0.3.2
   Compiling phf_codegen v0.11.3
   Compiling clap_lex v1.1.1
   Compiling rayon-core v1.13.0
   Compiling heck v0.5.0
   Compiling getrandom v0.4.2
   Compiling chrono-tz-build v0.3.0
   Compiling rustix v1.1.4
   Compiling either v1.19.0
   Compiling ref-cast v1.0.27
   Compiling vcpkg v0.2.15
   Compiling pkg-config v0.3.33
   Compiling percent-encoding v2.3.2
   Compiling globwalk v0.9.1
   Compiling clap_derive v4.6.7
   Compiling clap_builder v4.6.7
   Compiling ref-cast-impl v1.0.27
   Compiling block-buffer v0.12.3
   Compiling crypto-common v0.2.2
   Compiling crypto-common v0.1.7
   Compiling libsqlite3-sys v0.30.1
   Compiling block-buffer v0.10.4
   Compiling serde_derive_internals v0.30.0
   Compiling serde_derive v1.0.228
   Compiling futures-macro v0.3.32
   Compiling tokio-macros v2.7.0
   Compiling tracing-attributes v0.1.31
   Compiling thiserror-impl v1.0.69
   Compiling linux-raw-sys v0.12.1
   Compiling chrono-tz v0.9.0
   Compiling const-oid v0.10.3
   Compiling tokio v1.52.2
   Compiling tower-service v0.3.3
   Compiling futures-util v0.3.32
   Compiling thiserror v2.0.18
   Compiling winnow v1.0.4
   Compiling sync_wrapper v1.0.2
   Compiling unicode-width v0.2.2
   Compiling tower-layer v0.3.3
   Compiling schemars_derive v1.2.3
   Compiling toml_parser v1.1.5+spec-1.1.0
   Compiling annotate-snippets v0.12.18
   Compiling tracing v0.1.44
   Compiling clap v4.6.7
   Compiling digest v0.11.3
   Compiling digest v0.10.7
   Compiling thiserror-impl v2.0.18
   Compiling itertools v0.11.0
   Compiling derive_arbitrary v1.5.0
   Compiling colored v2.2.0
   Compiling toml_datetime v0.7.5+spec-1.1.0
   Compiling serde_spanned v1.1.2
   Compiling dashmap v6.1.0
   Compiling memmap2 v0.9.11
   Compiling granit-parser v3.1.1
   Compiling grep-matcher v0.1.9
   Compiling httparse v1.10.1
   Compiling home v0.5.12
   Compiling winnow v0.7.15
   Compiling nohash-hasher v0.2.0
   Compiling json5 v0.4.1
   Compiling tera v1.20.1
   Compiling sase_workspace_hack v0.1.0 (/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/sase/repos/linked/sase-core/crates/sase_workspace_hack)
   Compiling fastrand v2.4.1
   Compiling cpufeatures v0.2.17
   Compiling base64 v0.21.7
   Compiling toml_writer v1.1.3+spec-1.1.0
   Compiling bitflags v1.3.2
   Compiling dyn-clone v1.0.20
   Compiling fluent-uri v0.1.4
   Compiling schemars v1.2.3
   Compiling grep-searcher v0.1.17
   Compiling etcetera v0.8.0
   Compiling tempfile v3.27.0
   Compiling table_formatter v0.6.1
   Compiling arbitrary v1.5.0
   Compiling serde-saphyr v3.1.0
   Compiling rayon v1.12.0
   Compiling tower v0.5.3
   Compiling tokio-util v0.7.18
   Compiling sha2 v0.11.3
   Compiling clap-cargo v0.18.3
   Compiling toml v0.9.12+spec-1.1.0
   Compiling serde_repr v0.1.20
   Compiling hashlink v0.9.1
   Compiling parking_lot v0.12.5
   Compiling term_size v0.3.2
   Compiling crossbeam-channel v0.5.17
   Compiling ryu v1.0.23
   Compiling fallible-iterator v0.3.0
   Compiling unsafe-libyaml v0.2.11
   Compiling fallible-streaming-iterator v0.1.9
   Compiling hex v0.4.3
   Compiling similar v3.3.0
   Compiling tinyvec v1.13.3
   Compiling lsp-types v0.97.0
   Compiling serde_yaml v0.9.34+deprecated
   Compiling sha2 v0.10.9
   Compiling unicode-normalization v0.1.25
   Compiling sha1 v0.10.7
   Compiling futures v0.3.32
   Compiling matchers v0.2.0
   Compiling sharded-slab v0.1.7
   Compiling tracing-log v0.2.0
   Compiling fs2 v0.4.3
   Compiling thread_local v1.1.9
   Compiling tokei v15.0.0
   Compiling unicode-casefold v0.2.0
   Compiling snipstop-core v0.1.0 (https://github.com/bbugyi200/snipstop?rev=021c9fccb5f1d30163c4a0cae42efc8ddd72d4c5#021c9fcc)
   Compiling nu-ansi-term v0.50.3
   Compiling semver v1.0.28
   Compiling tracing-subscriber v0.3.23
   Compiling tower-lsp-server v0.21.1
   Compiling rusqlite v0.32.1
   Compiling sase_core v0.46.13 (/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/sase/repos/linked/sase-core/crates/sase_core)
   Compiling sase_macro_lsp v0.46.13 (/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/sase/repos/linked/sase-core/crates/sase_macro_lsp)
    Finished `dev-update` profile [optimized] target(s) in 6m 12s
[rust-lsp-install] Installing cached LSP binary from /home/bryan/.sase/cache/sase-core-artifacts/7fa45c5864e27f21312254ab351a52ff3a69d325fbae90a433e8a5c11cd53684/sase-macro-lsp.
[rust-lsp-install] installed /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/bin/sase-macro-lsp
.venv/bin/python tools/setup_required_plugins
[setup] Installing required plugin sase-github>=0.2.5.
[setup] Installing required plugin sase-research-artifacts from /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/sase/repos/linked/sase-research-artifacts.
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
[core-floor-probe] stale_actionable: sase-core-rs==0.44.2 is missing 115 capability(s) that exist in a published sase-core release.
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
[core-floor-probe] apply_snipstop_delete: first appears in sase-core 1a74b02 (feat(snippets): embed pinned snipstop-core engine); release v0.46.10 contains it.
[core-floor-probe] apply_snipstop_move: first appears in sase-core 1a74b02 (feat(snippets): embed pinned snipstop-core engine); release v0.46.10 contains it.
[core-floor-probe] apply_snipstop_upsert: first appears in sase-core 1a74b02 (feat(snippets): embed pinned snipstop-core engine); release v0.46.10 contains it.
[core-floor-probe] approved_launch_evaluate_admission: first appears in sase-core 920041f (feat(bead): add approved-launch journal and evaluator); release v0.46.8 contains it.
[core-floor-probe] approved_launch_grant: first appears in sase-core 920041f (feat(bead): add approved-launch journal and evaluator); release v0.46.8 contains it.
[core-floor-probe] approved_launch_mark_launched: first appears in sase-core 920041f (feat(bead): add approved-launch journal and evaluator); release v0.46.8 contains it.
[core-floor-probe] approved_launch_mark_submitted: first appears in sase-core 920041f (feat(bead): add approved-launch journal and evaluator); release v0.46.8 contains it.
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
[core-floor-probe] bead_create_supports_initial_attachments: first appears in sase-core 2e0a4fa (feat(beads): support initial note attachments and trusted task-image imports); release v0.46.13 contains it.
[core-floor-probe] bead_create_wire_schema_version: first appears in sase-core 2e0a4fa (feat(beads): support initial note attachments and trusted task-image imports); release v0.46.13 contains it.
[core-floor-probe] bead_record_return: first appears in sase-core 6b72724 (feat(beads): add bead return record and close.require_evidence); release v0.46.8 contains it.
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
[core-floor-probe] host_completion_verdict: first appears in sase-core 45f8d41 (feat(agent-scan): add host completion verdict API); release v0.46.8 contains it.
[core-floor-probe] load_snipstop_catalog: first appears in sase-core 1a74b02 (feat(snippets): embed pinned snipstop-core engine); release v0.46.10 contains it.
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
[core-floor-probe] provider_usage_history_prune: first appears in sase-core e9aa65e (feat(provider_usage): add read-only usage stats reducer, provider run filter, and PyO3 bindings); release v0.46.10 contains it.
[core-floor-probe] provider_usage_stats_query: first appears in sase-core e9aa65e (feat(provider_usage): add read-only usage stats reducer, provider run filter, and PyO3 bindings); release v0.46.10 contains it.
[core-floor-probe] provider_usage_stats_wire_schema_version: first appears in sase-core e9aa65e (feat(provider_usage): add read-only usage stats reducer, provider run filter, and PyO3 bindings); release v0.46.10 contains it.
[core-floor-probe] query_agent_artifact_index_list: first appears in sase-core 8cedd45 (feat: add compact agent-list wire contracts and PyO3 bindings); release v0.45.0 contains it.
[core-floor-probe] query_agent_artifact_index_reusable: first appears in sase-core 575d430 (fix(agent-scan): validate reusable full index payloads); release v0.45.0 contains it.
[core-floor-probe] reconcile_chop_batch: first appears in sase-core 6cd9a0c (feat(axe-chop): versioned crash-safe chop batch contract); release v0.45.0 contains it.
[core-floor-probe] reconcile_notification_rows_with_options: first appears in sase-core 6524f37 (feat(notifications): store oversized payloads in sidecars); release v0.45.0 contains it.
[core-floor-probe] render_snipstop_entry_yaml: first appears in sase-core 1a74b02 (feat(snippets): embed pinned snipstop-core engine); release v0.46.10 contains it.
[core-floor-probe] resolve_notification_payloads: first appears in sase-core 6524f37 (feat(notifications): store oversized payloads in sidecars); release v0.45.0 contains it.
[core-floor-probe] resolve_snipstop_config_path: first appears in sase-core 1a74b02 (feat(snippets): embed pinned snipstop-core engine); release v0.46.10 contains it.
[core-floor-probe] resolve_snipstop_write_target: first appears in sase-core 1a74b02 (feat(snippets): embed pinned snipstop-core engine); release v0.46.10 contains it.
[core-floor-probe] retry_snipstop_chezmoi_apply: first appears in sase-core 1a74b02 (feat(snippets): embed pinned snipstop-core engine); release v0.46.10 contains it.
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
[core-floor-probe] task_image_import_audience_decision: first appears in sase-core 2e0a4fa (feat(beads): support initial note attachments and trusted task-image imports); release v0.46.13 contains it.
[core-floor-probe] unscanned_wire_schema_version: first appears in sase-core 7ac2081 (feat(finalizer): add shared unscanned-writes coverage and repair policy); release v0.45.0 contains it.
[core-floor-probe] upsert_notification_with_options: first appears in sase-core 6524f37 (feat(notifications): store oversized payloads in sidecars); release v0.45.0 contains it.
[core-floor-probe] validate_chop_batch_manifest: first appears in sase-core 6cd9a0c (feat(axe-chop): versioned crash-safe chop batch contract); release v0.45.0 contains it.
[core-floor-probe] validate_snippet_trigger_for_mode: first appears in sase-core 1a74b02 (feat(snippets): embed pinned snipstop-core engine); release v0.46.10 contains it.
{"cache_hit": false, "capabilities": [{"commit": "8cedd45", "name": "agent_artifact_list_wire_schema_version", "release": "v0.45.0", "subject": "feat: add compact agent-list wire contracts and PyO3 bindings"}, {"commit": "9940715", "name": "agent_hijack_decide", "release": "v0.45.0", "subject": "feat(agent-hijack): add eligibility v2 wire, occupant selection, stop_blocked ledger"}, {"commit": "9940715", "name": "agent_hijack_eligibility_wire_schema_version", "release": "v0.45.0", "subject": "feat(agent-hijack): add eligibility v2 wire, occupant selection, stop_blocked ledger"}, {"commit": "e9b1cf0", "name": "agent_hijack_latch_observe", "release": "v0.45.0", "subject": "feat(agent-hijack): add latch ledger policy and bindings"}, {"commit": "e9b1cf0", "name": "agent_hijack_latch_wire_schema_version", "release": "v0.45.0", "subject": "feat(agent-hijack): add latch ledger policy and bindings"}, {"commit": "9940715", "name": "agent_hijack_select_occupant", "release": "v0.45.0", "subject": "feat(agent-hijack): add eligibility v2 wire, occupant selection, stop_blocked ledger"}, {"commit": "6524f37", "name": "append_notification_counts_with_options", "release": "v0.45.0", "subject": "feat(notifications): store oversized payloads in sidecars"}, {"commit": "6524f37", "name": "append_notification_with_options", "release": "v0.45.0", "subject": "feat(notifications): store oversized payloads in sidecars"}, {"commit": "6cd9a0c", "name": "apply_chop_batch_transition", "release": "v0.45.0", "subject": "feat(axe-chop): versioned crash-safe chop batch contract"}, {"commit": "fae916f", "name": "apply_escalation_incident_transition", "release": "v0.46.5", "subject": "feat(escalation-incident): add incident transitions and strand eligibility"}, {"commit": "1a74b02", "name": "apply_snipstop_delete", "release": "v0.46.10", "subject": "feat(snippets): embed pinned snipstop-core engine"}, {"commit": "1a74b02", "name": "apply_snipstop_move", "release": "v0.46.10", "subject": "feat(snippets): embed pinned snipstop-core engine"}, {"commit": "1a74b02", "name": "apply_snipstop_upsert", "release": "v0.46.10", "subject": "feat(snippets): embed pinned snipstop-core engine"}, {"commit": "920041f", "name": "approved_launch_evaluate_admission", "release": "v0.46.8", "subject": "feat(bead): add approved-launch journal and evaluator"}, {"commit": "920041f", "name": "approved_launch_grant", "release": "v0.46.8", "subject": "feat(bead): add approved-launch journal and evaluator"}, {"commit": "920041f", "name": "approved_launch_mark_launched", "release": "v0.46.8", "subject": "feat(bead): add approved-launch journal and evaluator"}, {"commit": "920041f", "name": "approved_launch_mark_submitted", "release": "v0.46.8", "subject": "feat(bead): add approved-launch journal and evaluator"}, {"commit": "920041f", "name": "approved_launch_pause", "release": "v0.46.8", "subject": "feat(bead): add approved-launch journal and evaluator"}, {"commit": "920041f", "name": "approved_launch_release", "release": "v0.46.8", "subject": "feat(bead): add approved-launch journal and evaluator"}, {"commit": "920041f", "name": "approved_launch_report_source", "release": "v0.46.8", "subject": "feat(bead): add approved-launch journal and evaluator"}, {"commit": "920041f", "name": "approved_launch_reserve", "release": "v0.46.8", "subject": "feat(bead): add approved-launch journal and evaluator"}, {"commit": "920041f", "name": "approved_launch_resume", "release": "v0.46.8", "subject": "feat(bead): add approved-launch journal and evaluator"}, {"commit": "920041f", "name": "approved_launch_retire", "release": "v0.46.8", "subject": "feat(bead): add approved-launch journal and evaluator"}, {"commit": "920041f", "name": "approved_launch_revoke", "release": "v0.46.8", "subject": "feat(bead): add approved-launch journal and evaluator"}, {"commit": "920041f", "name": "approved_launch_status", "release": "v0.46.8", "subject": "feat(bead): add approved-launch journal and evaluator"}, {"commit": "19b89ac", "name": "artifact_file_association_query", "release": "v0.45.0", "subject": "feat(artifact-file): add targeted association query over JSONL index"}, {"commit": "19b89ac", "name": "artifact_file_association_query_wire_schema_version", "release": "v0.45.0", "subject": "feat(artifact-file): add targeted association query over JSONL index"}, {"commit": "3992fce", "name": "artifact_read_audit_query", "release": "v0.45.0", "subject": "feat(audit-query): query artifact-read audit logs"}, {"commit": "3992fce", "name": "artifact_read_audit_query_wire_schema_version", "release": "v0.45.0", "subject": "feat(audit-query): query artifact-read audit logs"}, {"commit": "3a32a23", "name": "axe_error_wire_schema_version", "release": "v0.45.0", "subject": "feat(axe-error): add volatile-token normalizer and signature grouping"}, {"commit": "3fb4d4f", "name": "bead_active_blocker_ids", "release": "v0.46.8", "subject": "feat(bead): expose active_blocker_ids through PyO3"}, {"commit": "2e0a4fa", "name": "bead_create_supports_initial_attachments", "release": "v0.46.13", "subject": "feat(beads): support initial note attachments and trusted task-image imports"}, {"commit": "2e0a4fa", "name": "bead_create_wire_schema_version", "release": "v0.46.13", "subject": "feat(beads): support initial note attachments and trusted task-image imports"}, {"commit": "6b72724", "name": "bead_record_return", "release": "v0.46.8", "subject": "feat(beads): add bead return record and close.require_evidence"}, {"commit": "9f9341e", "name": "bead_touch_member_query", "release": "v0.45.0", "subject": "feat(bead): add member-targeted touch index query with streaming views fold"}, {"commit": "9f9341e", "name": "bead_touch_member_query_wire_schema_version", "release": "v0.45.0", "subject": "feat(bead): add member-targeted touch index query with streaming views fold"}, {"commit": "cb76eb2", "name": "bead_triage_owner_candidates", "release": "v0.45.0", "subject": "feat(bead): project triage owner candidates from the read model"}, {"commit": "9f9341e", "name": "bead_view_member_query", "release": "v0.45.0", "subject": "feat(bead): add member-targeted touch index query with streaming views fold"}, {"commit": "605d28a", "name": "capability_rank", "release": "v0.46.5", "subject": "feat(capability-rung): shared rung policy with typed floor decisions (fixes sase-1x3)"}, {"commit": "605d28a", "name": "capability_rung_wire_schema_version", "release": "v0.46.5", "subject": "feat(capability-rung): shared rung policy with typed floor decisions (fixes sase-1x3)"}, {"commit": "b1a0363", "name": "chop_batch_generation_matches", "release": "v0.45.0", "subject": "feat(axe-chop): add clan-scoped generation match and cancelled settlement"}, {"commit": "6524f37", "name": "compact_notification_store", "release": "v0.45.0", "subject": "feat(notifications): store oversized payloads in sidecars"}, {"commit": "bee95f8", "name": "decide_axe_error_digest_standing", "release": "v0.46.0", "subject": "feat(axe-error): add pure decide_axe_error_digest_standing decider"}, {"commit": "e7647bf", "name": "decide_local_command_trust", "release": "v0.45.0", "subject": "feat(config): add digest-pinned local-command trust contract and bindings"}, {"commit": "3c3263f", "name": "decide_publication_standing", "release": "v0.45.0", "subject": "feat(publication): add standing-alert decider with capped backoff"}, {"commit": "8cb07c3", "name": "detect_question_copy_candidates", "release": "v0.45.0", "subject": "feat(question-copy): add conservative text candidate detector"}, {"commit": "e7647bf", "name": "digest_local_commands", "release": "v0.45.0", "subject": "feat(config): add digest-pinned local-command trust contract and bindings"}, {"commit": "76638b5", "name": "display_question_copy", "release": "v0.45.0", "subject": "feat(questions): add question copy contracts"}, {"commit": "605d28a", "name": "escalation_decision", "release": "v0.46.5", "subject": "feat(capability-rung): shared rung policy with typed floor decisions (fixes sase-1x3)"}, {"commit": "fae916f", "name": "escalation_episode_budget", "release": "v0.46.5", "subject": "feat(escalation-incident): add incident transitions and strand eligibility"}, {"commit": "fae916f", "name": "escalation_episode_key", "release": "v0.46.5", "subject": "feat(escalation-incident): add incident transitions and strand eligibility"}, {"commit": "fae916f", "name": "escalation_incident_wire_schema_version", "release": "v0.46.5", "subject": "feat(escalation-incident): add incident transitions and strand eligibility"}, {"commit": "34461b7", "name": "evaluate_inactive_staged_handoff", "release": "v0.45.1", "subject": "fix(staged-handoff): ignore inactive failed-origin ownership"}, {"commit": "e7647bf", "name": "filter_trusted_local_layer", "release": "v0.45.0", "subject": "feat(config): add digest-pinned local-command trust contract and bindings"}, {"commit": "3172167", "name": "finalizer_provenance_id", "release": "v0.46.5", "subject": "feat(finalizer): add a bounded provenance id for config layers"}, {"commit": "8d21883", "name": "fleet_decide_attention_inbox_activity", "release": "v0.46.0", "subject": "feat(inbox): decide remote bead-gate inbox policy in core"}, {"commit": "8d21883", "name": "fleet_decide_attention_inbox_policies", "release": "v0.46.0", "subject": "feat(inbox): decide remote bead-gate inbox policy in core"}, {"commit": "f0034a7", "name": "gate_failure_resurface_decision", "release": "v0.45.0", "subject": "feat(agent-scan,notifications): project gate failure and dismissal timestamps with shared resurface policy"}, {"commit": "3a32a23", "name": "group_axe_errors", "release": "v0.45.0", "subject": "feat(axe-error): add volatile-token normalizer and signature grouping"}, {"commit": "e9b1cf0", "name": "hijack_latch_force_eligibility", "release": "v0.45.0", "subject": "feat(agent-hijack): add latch ledger policy and bindings"}, {"commit": "e9b1cf0", "name": "hijack_latch_reconcile", "release": "v0.45.0", "subject": "feat(agent-hijack): add latch ledger policy and bindings"}, {"commit": "45f8d41", "name": "host_completion_verdict", "release": "v0.46.8", "subject": "feat(agent-scan): add host completion verdict API"}, {"commit": "1a74b02", "name": "load_snipstop_catalog", "release": "v0.46.10", "subject": "feat(snippets): embed pinned snipstop-core engine"}, {"commit": "233cb41", "name": "local_command_trust_store_allow", "release": "v0.45.0", "subject": "feat(config): persist digest-pinned local command trust"}, {"commit": "233cb41", "name": "local_command_trust_store_get", "release": "v0.45.0", "subject": "feat(config): persist digest-pinned local command trust"}, {"commit": "233cb41", "name": "local_command_trust_store_revoke", "release": "v0.45.0", "subject": "feat(config): persist digest-pinned local command trust"}, {"commit": "e7647bf", "name": "local_command_trust_wire_schema_version", "release": "v0.45.0", "subject": "feat(config): add digest-pinned local-command trust contract and bindings"}, {"commit": "a4b1c84", "name": "lookup_agent_artifacts", "release": "v0.45.0", "subject": "feat(agent-scan): add read-only indexed artifact identity lookups"}, {"commit": "d201086", "name": "lookup_named_dismissed_bundle", "release": "v0.45.0", "subject": "feat(agent-scan): add bounded named lookup selection"}, {"commit": "c5e60d7", "name": "memory_audit_query", "release": "v0.45.0", "subject": "feat(audit-query): add targeted memory audit query over JSONL"}, {"commit": "c5e60d7", "name": "memory_audit_query_wire_schema_version", "release": "v0.45.0", "subject": "feat(audit-query): add targeted memory audit query over JSONL"}, {"commit": "3a32a23", "name": "normalize_error_signature", "release": "v0.45.0", "subject": "feat(axe-error): add volatile-token normalizer and signature grouping"}, {"commit": "76638b5", "name": "normalize_question_copy", "release": "v0.45.0", "subject": "feat(questions): add question copy contracts"}, {"commit": "f224c95", "name": "parse_no_commit_reason", "release": "v0.46.7", "subject": "feat(finalizer): add commit-expectation projection and bindings"}, {"commit": "1191f9a", "name": "plan_prompt_command_substitution", "release": "v0.45.0", "subject": "feat: add prompt command-substitution source policy"}, {"commit": "1a74b02", "name": "plan_snipstop_delete", "release": "v0.46.10", "subject": "feat(snippets): embed pinned snipstop-core engine"}, {"commit": "1a74b02", "name": "plan_snipstop_move", "release": "v0.46.10", "subject": "feat(snippets): embed pinned snipstop-core engine"}, {"commit": "1a74b02", "name": "plan_snipstop_upsert", "release": "v0.46.10", "subject": "feat(snippets): embed pinned snipstop-core engine"}, {"commit": "e7647bf", "name": "project_local_commands", "release": "v0.45.0", "subject": "feat(config): add digest-pinned local-command trust contract and bindings"}, {"commit": "1fb9701", "name": "project_monitor_turn_state", "release": "v0.45.0", "subject": "feat(staged-handoff): project held staged monitors as first-class state"}, {"commit": "f224c95", "name": "project_session_commit_status", "release": "v0.46.7", "subject": "feat(finalizer): add commit-expectation projection and bindings"}, {"commit": "e3f4506", "name": "project_tag_clusters", "release": "v0.46.6", "subject": "feat(project-tag): find and rewrite side-by-side project tag clusters"}, {"commit": "e3f4506", "name": "project_tag_errors", "release": "v0.46.6", "subject": "feat(project-tag): find and rewrite side-by-side project tag clusters"}, {"commit": "e3f4506", "name": "project_tag_rewrite_clusters", "release": "v0.46.6", "subject": "feat(project-tag): find and rewrite side-by-side project tag clusters"}, {"commit": "eb22ee7", "name": "prompt_capture_audience_decision", "release": "v0.46.5", "subject": "feat(note-attachment): decide whether prompt captures may be published"}, {"commit": "1191f9a", "name": "prompt_command_substitution_wire_schema_version", "release": "v0.45.0", "subject": "feat: add prompt command-substitution source policy"}, {"commit": "e9aa65e", "name": "provider_usage_history_prune", "release": "v0.46.10", "subject": "feat(provider_usage): add read-only usage stats reducer, provider run filter, and PyO3 bindings"}, {"commit": "e9aa65e", "name": "provider_usage_stats_query", "release": "v0.46.10", "subject": "feat(provider_usage): add read-only usage stats reducer, provider run filter, and PyO3 bindings"}, {"commit": "e9aa65e", "name": "provider_usage_stats_wire_schema_version", "release": "v0.46.10", "subject": "feat(provider_usage): add read-only usage stats reducer, provider run filter, and PyO3 bindings"}, {"commit": "8cedd45", "name": "query_agent_artifact_index_list", "release": "v0.45.0", "subject": "feat: add compact agent-list wire contracts and PyO3 bindings"}, {"commit": "575d430", "name": "query_agent_artifact_index_reusable", "release": "v0.45.0", "subject": "fix(agent-scan): validate reusable full index payloads"}, {"commit": "6cd9a0c", "name": "reconcile_chop_batch", "release": "v0.45.0", "subject": "feat(axe-chop): versioned crash-safe chop batch contract"}, {"commit": "6524f37", "name": "reconcile_notification_rows_with_options", "release": "v0.45.0", "subject": "feat(notifications): store oversized payloads in sidecars"}, {"commit": "1a74b02", "name": "render_snipstop_entry_yaml", "release": "v0.46.10", "subject": "feat(snippets): embed pinned snipstop-core engine"}, {"commit": "6524f37", "name": "resolve_notification_payloads", "release": "v0.45.0", "subject": "feat(notifications): store oversized payloads in sidecars"}, {"commit": "1a74b02", "name": "resolve_snipstop_config_path", "release": "v0.46.10", "subject": "feat(snippets): embed pinned snipstop-core engine"}, {"commit": "1a74b02", "name": "resolve_snipstop_write_target", "release": "v0.46.10", "subject": "feat(snippets): embed pinned snipstop-core engine"}, {"commit": "1a74b02", "name": "retry_snipstop_chezmoi_apply", "release": "v0.46.10", "subject": "feat(snippets): embed pinned snipstop-core engine"}, {"commit": "8cedd45", "name": "scan_agent_artifact_dirs_list", "release": "v0.45.0", "subject": "feat: add compact agent-list wire contracts and PyO3 bindings"}, {"commit": "8cedd45", "name": "scan_agent_artifacts_list", "release": "v0.45.0", "subject": "feat: add compact agent-list wire contracts and PyO3 bindings"}, {"commit": "b9f33b0", "name": "select_agent_artifact_group", "release": "v0.45.0", "subject": "feat(agent-scan): select indexed session and clan generations"}, {"commit": "d201086", "name": "select_named_agent", "release": "v0.45.0", "subject": "feat(agent-scan): add bounded named lookup selection"}, {"commit": "7ac2081", "name": "select_unscanned_coverage", "release": "v0.45.0", "subject": "feat(finalizer): add shared unscanned-writes coverage and repair policy"}, {"commit": "1a74b02", "name": "snipstop_content_digest", "release": "v0.46.10", "subject": "feat(snippets): embed pinned snipstop-core engine"}, {"commit": "1a74b02", "name": "snipstop_lookup_trigger", "release": "v0.46.10", "subject": "feat(snippets): embed pinned snipstop-core engine"}, {"commit": "1a74b02", "name": "snipstop_wire_schema_version", "release": "v0.46.10", "subject": "feat(snippets): embed pinned snipstop-core engine"}, {"commit": "45f8d41", "name": "staged_finalizer_settlement_refusal", "release": "v0.46.8", "subject": "feat(agent-scan): add host completion verdict API"}, {"commit": "fae916f", "name": "strand_escalation_eligible", "release": "v0.46.5", "subject": "feat(escalation-incident): add incident transitions and strand eligibility"}, {"commit": "7ac2081", "name": "suggest_unscanned_repair", "release": "v0.45.0", "subject": "feat(finalizer): add shared unscanned-writes coverage and repair policy"}, {"commit": "6cd9a0c", "name": "summarize_chop_batch", "release": "v0.45.0", "subject": "feat(axe-chop): versioned crash-safe chop batch contract"}, {"commit": "2e0a4fa", "name": "task_image_import_audience_decision", "release": "v0.46.13", "subject": "feat(beads): support initial note attachments and trusted task-image imports"}, {"commit": "7ac2081", "name": "unscanned_wire_schema_version", "release": "v0.45.0", "subject": "feat(finalizer): add shared unscanned-writes coverage and repair policy"}, {"commit": "6524f37", "name": "upsert_notification_with_options", "release": "v0.45.0", "subject": "feat(notifications): store oversized payloads in sidecars"}, {"commit": "6cd9a0c", "name": "validate_chop_batch_manifest", "release": "v0.45.0", "subject": "feat(axe-chop): versioned crash-safe chop batch contract"}, {"commit": "1a74b02", "name": "validate_snippet_trigger_for_mode", "release": "v0.46.10", "subject": "feat(snippets): embed pinned snipstop-core engine"}], "declared_floor": "0.44.2", "exit_code": 3, "message": "sase-core-rs==0.44.2 is missing 115 capability(s) that exist in a published sase-core release.", "status": "stale_actionable"}
✓ committed plans
[check] Skipping docs build; no docs inputs changed.
✗ test (scoped)
[validate_sase_core_rs_version] sase-core checkout is ahead of sase's compatibility window: source version 0.46.13 from /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/sase/repos/linked/sase-core/Cargo.toml does not satisfy `sase`'s `sase-core-rs==0.44.2` dependency in pyproject.toml. No action is needed: editable installs build from the checkout regardless, and `tools/ratchet_core_pin` moves the published pin on the release branch at release time.
[setup] Note: the sase-core checkout is ahead of the published sase-core-rs pin in pyproject.toml; dev installs build from /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/sase/repos/linked/sase-core regardless. This is normal — the release-branch reconciler ratchets the published pin at release time, so no action is needed here.
.venv/bin/python tools/setup_required_plugins
[setup] Installing required plugin sase-github>=0.2.5.
[setup] Installing required plugin sase-research-artifacts from /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/sase/repos/linked/sase-research-artifacts.

┌───────────────────────────────────────────────────────┐
│                RUNNING: just test-scoped              │
└───────────────────────────────────────────────────────┘

---------- Running diff-scoped pytest selection... ----------
test selection escalated to the full suite (rules: core-identity-changed); 6239 test files in scope
coverage contexts: not consulted — the run escalates to the full suite, so ground truth had nothing to add
escalating to the governed full test lane (rules: core-identity-changed)
============================= test session starts ==============================
platform linux -- Python 3.12.3, pytest-9.1.1, pluggy-1.6.0
rootdir: /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10
configfile: pyproject.toml
testpaths: tests
plugins: inline-snapshot-0.36.0, cov-7.1.0, anyio-4.15.1, xdist-3.8.0, mock-3.16.0, asyncio-1.4.0, platformdirs-4.13.6, hypothesis-6.168.3
asyncio: mode=Mode.AUTO, debug=False, asyncio_default_fixture_loop_scope=None, asyncio_default_test_loop_scope=function
created: 7/7 workers
7 workers [67913 items]

........................................................................ [  0%]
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
......................s................................................. [  2%]
........................................................................ [  2%]
........................................................................ [  2%]
........................................................................ [  2%]
........................................................................ [  2%]
........................................................................ [  2%]
........................................................................ [  2%]
...........................s............................................ [  2%]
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
.............................s.......................................... [  4%]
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
............ss.s.ss..................................................... [ 12%]
........................................................................ [ 13%]
........................................................................ [ 13%]
....s................................................................... [ 13%]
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
........................................................................ [ 20%]
........................................................................ [ 21%]
........................................................................ [ 21%]
........................................................................ [ 21%]
........................................................................ [ 21%]
..............................s......................................... [ 21%]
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
.....................................F.......F.......................... [ 27%]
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
.....................s.................................................. [ 39%]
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
...................................................sssss................ [ 41%]
........................................................................ [ 41%]
........................................................................ [ 41%]
...................................ss................................... [ 41%]
........................................................................ [ 41%]
........................................................................ [ 41%]
........................................................................ [ 41%]
........................................................................ [ 41%]
........................................................................ [ 41%]
........................................................................ [ 41%]
........................................................................ [ 42%]
.........s.............................................................. [ 42%]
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
..................................................s..................... [ 54%]
........................................................................ [ 54%]
........................................................................ [ 54%]
........................................................................ [ 54%]
........................................................................ [ 54%]
........................................................................ [ 54%]
........................................................................ [ 55%]
........................................................................ [ 55%]
........................................................................ [ 55%]
......s................................................................. [ 55%]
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
........................................................................ [ 60%]
........................................................................ [ 61%]
........................................................................ [ 61%]
........................................................................ [ 61%]
........................................................................ [ 61%]
........................................................................ [ 61%]
........................................................................ [ 61%]
......................................ssss.............................. [ 61%]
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
..............................F......................................... [ 74%]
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
.........................................................s........ss.... [ 76%]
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
........................................................................ [ 78%]
........................................................................ [ 79%]
........................................................................ [ 79%]
........................................................................ [ 79%]
.......s................................................................ [ 79%]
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
.......................................................s................ [ 87%]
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
........................................................................ [ 99%]
.................                                                        [100%]

═══════════════════════════════ inline-snapshot ════════════════════════════════
INFO: inline-snapshot was disabled because you used xdist. This means that tests
with snapshots will continue to run, but snapshot(x) will only return x and 
inline-snapshot will not be able to fix snapshots or generate reports.


=================================== FAILURES ===================================
_______________________ test_lean_waiter_import_firewall _______________________
[gw4] linux -- Python 3.12.3 /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/bin/python

    def test_lean_waiter_import_firewall() -> None:
        loaded, stdlib = _loaded_modules("sase.axe.run_agent_lean_wait")
    
>       assert _non_stdlib_modules(loaded, stdlib) == _WAITER_SASE_ALLOWLIST
E       AssertionError: assert {'sase', 'sas...ntracts', ...} == {'sase', 'sas...nv_contracts'}
E         
E         Extra items in the left set:
E         'sitecustomize'
E         Use -v to get more diff

tests/test_run_agent_lean_wait_contract.py:197: AssertionError
____________________ test_ready_marker_leaf_is_stdlib_only _____________________
[gw4] linux -- Python 3.12.3 /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/bin/python

    def test_ready_marker_leaf_is_stdlib_only() -> None:
        loaded, stdlib = _loaded_modules("sase.axe.run_agent_wait_ready")
    
>       assert _non_stdlib_modules(loaded, stdlib) == {
            "sase",
            "sase._lazy_exports",
            "sase.axe",
            "sase.axe.run_agent_wait_ready",
        }
E       AssertionError: assert {'sase', 'sas...itecustomize'} == {'sase', 'sas...t_wait_ready'}
E         
E         Extra items in the left set:
E         'sitecustomize'
E         Use -v to get more diff

tests/test_run_agent_lean_wait_contract.py:212: AssertionError
________ test_bump_microbench_uses_thread_cpu_time_under_a_busy_sibling ________
[gw2] linux -- Python 3.12.3 /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/bin/python

footprint_home = PosixPath('/var/tmp/sase-02a72d87/pytest-of-bryan/pytest-3/popen-gw2/test_bump_microbench_uses_thre0')

    @pytest.mark.skipif(
        not hasattr(os, "sched_setaffinity"),
        reason="requires sched_setaffinity to pin the hog onto the bumping CPU",
    )
    def test_bump_microbench_uses_thread_cpu_time_under_a_busy_sibling(
        footprint_home: Path,
    ) -> None:
        """Scheduler delay inflates wall time; the 2 µs contract is thread CPU."""
        child_env = _bump_microbench_child_env()
        child_env["SASE_FOOTPRINT_MICROBENCH_HOG"] = "1"
        payload = _run_bump_microbench_child(child_env)
>       assert payload["best_cpu"] <= 2e-6, (
            f"best bump cost {payload['best_cpu'] * 1e6:.3f} µs "
            f"(wall {payload['best_wall'] * 1e6:.3f} µs)"
        )
E       AssertionError: best bump cost 2.054 µs (wall 3.620 µs)
E       assert 2.0538085999999983e-06 <= 2e-06

tests/footprint/test_tui.py:250: AssertionError
=============================== warnings summary ===============================
.venv/lib/python3.12/site-packages/_pytest/config/__init__.py:885
.venv/lib/python3.12/site-packages/_pytest/config/__init__.py:885
.venv/lib/python3.12/site-packages/_pytest/config/__init__.py:885
.venv/lib/python3.12/site-packages/_pytest/config/__init__.py:885
.venv/lib/python3.12/site-packages/_pytest/config/__init__.py:885
.venv/lib/python3.12/site-packages/_pytest/config/__init__.py:885
.venv/lib/python3.12/site-packages/_pytest/config/__init__.py:885
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.12/site-packages/_pytest/config/__init__.py:885: PytestAssertRewriteWarning: Module already imported so cannot be rewritten; tests.ace.tui.command_line._completion_sources_shared
    self.import_plugin(import_spec)

.venv/lib/python3.12/site-packages/_pytest/config/__init__.py:885
.venv/lib/python3.12/site-packages/_pytest/config/__init__.py:885
.venv/lib/python3.12/site-packages/_pytest/config/__init__.py:885
.venv/lib/python3.12/site-packages/_pytest/config/__init__.py:885
.venv/lib/python3.12/site-packages/_pytest/config/__init__.py:885
.venv/lib/python3.12/site-packages/_pytest/config/__init__.py:885
.venv/lib/python3.12/site-packages/_pytest/config/__init__.py:885
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.12/site-packages/_pytest/config/__init__.py:885: PytestAssertRewriteWarning: Module already imported so cannot be rewritten; tests.ace.tui._bench_tui_jk_helpers
    self.import_plugin(import_spec)

.venv/lib/python3.12/site-packages/_pytest/config/__init__.py:885
.venv/lib/python3.12/site-packages/_pytest/config/__init__.py:885
.venv/lib/python3.12/site-packages/_pytest/config/__init__.py:885
.venv/lib/python3.12/site-packages/_pytest/config/__init__.py:885
.venv/lib/python3.12/site-packages/_pytest/config/__init__.py:885
.venv/lib/python3.12/site-packages/_pytest/config/__init__.py:885
.venv/lib/python3.12/site-packages/_pytest/config/__init__.py:885
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.12/site-packages/_pytest/config/__init__.py:885: PytestAssertRewriteWarning: Module already imported so cannot be rewritten; tests.monitor._no_new_receipt
    self.import_plugin(import_spec)

.venv/lib/python3.12/site-packages/_pytest/config/__init__.py:885
.venv/lib/python3.12/site-packages/_pytest/config/__init__.py:885
.venv/lib/python3.12/site-packages/_pytest/config/__init__.py:885
.venv/lib/python3.12/site-packages/_pytest/config/__init__.py:885
.venv/lib/python3.12/site-packages/_pytest/config/__init__.py:885
.venv/lib/python3.12/site-packages/_pytest/config/__init__.py:885
.venv/lib/python3.12/site-packages/_pytest/config/__init__.py:885
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.12/site-packages/_pytest/config/__init__.py:885: PytestAssertRewriteWarning: Module already imported so cannot be rewritten; tests._axe_lumberjack_fixtures
    self.import_plugin(import_spec)

tests/test_procs_supervisor.py::test_starter_exit_does_not_kill_a_released_proc
  <frozen os>:860: DeprecationWarning: This process (pid=2311917) is multi-threaded, use of fork() may lead to deadlocks in the child.

tests/test_axe_run_agent_exec_retry.py::TestHandleWorkflowErrorContinuation::test_prepends_nudge_on_retry
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.12/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_exec_retry.py::TestHandleWorkflowErrorContinuation::test_prepends_nudge_on_retry changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_exec_retry.py::TestHandleWorkflowErrorContinuation::test_does_not_double_prepend_on_repeated_retries
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.12/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_exec_retry.py::TestHandleWorkflowErrorContinuation::test_does_not_double_prepend_on_repeated_retries changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_exec_retry.py::TestHandleWorkflowErrorContinuation::test_prepends_nudge_on_zero_wait_retry
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.12/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_exec_retry.py::TestHandleWorkflowErrorContinuation::test_prepends_nudge_on_zero_wait_retry changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_exec_retry.py::TestHandleWorkflowErrorNoNudge::test_no_nudge_leaves_prompt_untouched
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.12/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_exec_retry.py::TestHandleWorkflowErrorNoNudge::test_no_nudge_leaves_prompt_untouched changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_exec_retry.py::TestHandleWorkflowErrorCodexDefaults::test_codex_transient_default_retries_with_preserved_workspace
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.12/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_exec_retry.py::TestHandleWorkflowErrorCodexDefaults::test_codex_transient_default_retries_with_preserved_workspace changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_exec_retry.py::TestHandleWorkflowErrorHostFinalizer::test_genuine_provider_500_still_retries
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.12/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_exec_retry.py::TestHandleWorkflowErrorHostFinalizer::test_genuine_provider_500_still_retries changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_exec_retry.py::TestHandleWorkflowErrorPostPhaseTransition::test_retry_fires_for_coder_after_plan_approval
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.12/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_exec_retry.py::TestHandleWorkflowErrorPostPhaseTransition::test_retry_fires_for_coder_after_plan_approval changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_exec_retry_usage_limits.py::TestHandleWorkflowErrorUsageLimitPrecedence::test_transient_429_not_a_usage_limit_match_still_retries
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.12/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_exec_retry_usage_limits.py::TestHandleWorkflowErrorUsageLimitPrecedence::test_transient_429_not_a_usage_limit_match_still_retries changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_exec_retry_usage_limits.py::TestHandleWorkflowErrorUsageLimitPrecedence::test_fallback_allowed_to_different_non_disabled_provider
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.12/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_exec_retry_usage_limits.py::TestHandleWorkflowErrorUsageLimitPrecedence::test_fallback_allowed_to_different_non_disabled_provider changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_exec_retry_usage_limits.py::TestHandleWorkflowErrorUsageLimitPrecedence::test_fallback_allowed_when_fallback_provider_carries_soft_disable
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.12/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_exec_retry_usage_limits.py::TestHandleWorkflowErrorUsageLimitPrecedence::test_fallback_allowed_when_fallback_provider_carries_soft_disable changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_exec_retry_usage_limits.py::TestHandleWorkflowErrorUsageLimitPrecedence::test_known_codex_attempt_does_not_scan_quoted_claude_limit_prose
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.12/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_exec_retry_usage_limits.py::TestHandleWorkflowErrorUsageLimitPrecedence::test_known_codex_attempt_does_not_scan_quoted_claude_limit_prose changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_exec_retry_workspace.py::TestHandleWorkflowErrorPreserveWorkspace::test_preserve_workspace_skips_prepare_on_retry
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.12/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_exec_retry_workspace.py::TestHandleWorkflowErrorPreserveWorkspace::test_preserve_workspace_skips_prepare_on_retry changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_exec_retry_workspace.py::TestHandleWorkflowErrorPreserveWorkspace::test_preserve_workspace_skips_prepare_on_fallback
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.12/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_exec_retry_workspace.py::TestHandleWorkflowErrorPreserveWorkspace::test_preserve_workspace_skips_prepare_on_fallback changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_exec_retry_workspace.py::TestHandleWorkflowErrorPreserveWorkspace::test_default_preserve_workspace_false_still_calls_prepare
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.12/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_exec_retry_workspace.py::TestHandleWorkflowErrorPreserveWorkspace::test_default_preserve_workspace_false_still_calls_prepare changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_exec_retry_workspace.py::TestHandleWorkflowErrorGrokRetryDeadline::test_real_grok_defaults_retry_once_per_invocation_then_exhaust
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.12/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_exec_retry_workspace.py::TestHandleWorkflowErrorGrokRetryDeadline::test_real_grok_defaults_retry_once_per_invocation_then_exhaust changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_failed_fork_admission.py::TestFailedForkParentAdmission::test_runner_admits_and_claims_real_workspace_for_failed_fork_parent
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.12/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_failed_fork_admission.py::TestFailedForkParentAdmission::test_runner_admits_and_claims_real_workspace_for_failed_fork_parent changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_deferred_workspace_flow.py::TestDeferredWorkspaceFlow::test_runner_slot_only_deferred_wait_gates_then_claims_workspace[wait_info0-0-None]
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.12/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_runner_deferred_workspace_flow.py::TestDeferredWorkspaceFlow::test_runner_slot_only_deferred_wait_gates_then_claims_workspace[wait_info0-0-None] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_deferred_workspace_flow.py::TestDeferredWorkspaceFlow::test_runner_slot_only_deferred_wait_gates_then_claims_workspace[wait_info1-None-20]
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.12/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_runner_deferred_workspace_flow.py::TestDeferredWorkspaceFlow::test_runner_slot_only_deferred_wait_gates_then_claims_workspace[wait_info1-None-20] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_deferred_workspace_flow.py::TestDeferredWorkspaceFlow::test_deferred_wait_gates_before_claim_and_prepares_claimed_workspace[None]
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.12/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_runner_deferred_workspace_flow.py::TestDeferredWorkspaceFlow::test_deferred_wait_gates_before_claim_and_prepares_claimed_workspace[None] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_deferred_workspace_flow.py::TestDeferredWorkspaceFlow::test_deferred_wait_gates_before_claim_and_prepares_claimed_workspace[hostile ambient value]
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.12/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_runner_deferred_workspace_flow.py::TestDeferredWorkspaceFlow::test_deferred_wait_gates_before_claim_and_prepares_claimed_workspace[hostile ambient value] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_deferred_workspace_flow.py::TestDeferredWorkspaceFlow::test_incomplete_clan_fork_expands_after_wait_before_slot_and_claim
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.12/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_runner_deferred_workspace_flow.py::TestDeferredWorkspaceFlow::test_incomplete_clan_fork_expands_after_wait_before_slot_and_claim changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_deferred_workspace_flow.py::TestDeferredWorkspaceFlow::test_combined_wait_runs_dependencies_then_gate_then_claim
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.12/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_runner_deferred_workspace_flow.py::TestDeferredWorkspaceFlow::test_combined_wait_runs_dependencies_then_gate_then_claim changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_deferred_workspace_flow.py::TestDeferredWorkspaceFlow::test_home_mode_deferred_wait_keeps_directory_workspace
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.12/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_runner_deferred_workspace_flow.py::TestDeferredWorkspaceFlow::test_home_mode_deferred_wait_keeps_directory_workspace changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_deferred_workspace_outcomes.py::TestDeferredWorkspaceOutcomes::test_repeat_stop_exits_before_workspace_claim_and_run_loop
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.12/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_runner_deferred_workspace_outcomes.py::TestDeferredWorkspaceOutcomes::test_repeat_stop_exits_before_workspace_claim_and_run_loop changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_deferred_workspace_outcomes.py::TestDeferredWorkspaceOutcomes::test_deferred_workspace_without_extracted_wait_still_claims_real_workspace
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.12/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_runner_deferred_workspace_outcomes.py::TestDeferredWorkspaceOutcomes::test_deferred_workspace_without_extracted_wait_still_claims_real_workspace changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_deferred_workspace_outcomes.py::TestDeferredWorkspaceOutcomes::test_bead_claim_failure_writes_error_and_skips_model_execution
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.12/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_runner_deferred_workspace_outcomes.py::TestDeferredWorkspaceOutcomes::test_bead_claim_failure_writes_error_and_skips_model_execution changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_deferred_workspace_outcomes.py::TestDeferredWorkspaceOutcomes::test_bead_environment_mismatch_writes_error_and_skips_model_execution
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.12/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_runner_deferred_workspace_outcomes.py::TestDeferredWorkspaceOutcomes::test_bead_environment_mismatch_writes_error_and_skips_model_execution changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_deferred_workspace_outcomes.py::TestDeferredWorkspaceOutcomes::test_launch_without_bead_never_invokes_claim_helper
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.12/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_runner_deferred_workspace_outcomes.py::TestDeferredWorkspaceOutcomes::test_launch_without_bead_never_invokes_claim_helper changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_retry_loop.py::TestRetryLoop::test_no_retry_when_config_is_none
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.12/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_runner_retry_loop.py::TestRetryLoop::test_no_retry_when_config_is_none changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_retry_loop.py::TestRetryLoop::test_non_retryable_error_raises_immediately
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.12/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_runner_retry_loop.py::TestRetryLoop::test_non_retryable_error_raises_immediately changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_retry_loop.py::TestRetryLoop::test_retry_on_retryable_error
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.12/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_runner_retry_loop.py::TestRetryLoop::test_retry_on_retryable_error changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_retry_loop.py::TestRetryLoop::test_retry_state_written_during_wait
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.12/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_runner_retry_loop.py::TestRetryLoop::test_retry_state_written_during_wait changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_retry_loop.py::TestRetryLoop::test_retry_state_deleted_on_completion
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.12/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_runner_retry_loop.py::TestRetryLoop::test_retry_state_deleted_on_completion changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_retry_loop.py::TestRetryLoop::test_fallback_model_tried_after_max_retries
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.12/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_runner_retry_loop.py::TestRetryLoop::test_fallback_model_tried_after_max_retries changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_retry_loop.py::TestRetryLoop::test_was_killed_during_wait_aborts_retry
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.12/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_runner_retry_loop.py::TestRetryLoop::test_was_killed_during_wait_aborts_retry changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_retry_loop.py::TestRetryLoop::test_done_json_includes_retry_metadata
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.12/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_runner_retry_loop.py::TestRetryLoop::test_done_json_includes_retry_metadata changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_retry_loop.py::TestRetryLoop::test_no_retry_metadata_when_no_retries
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.12/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_runner_retry_loop.py::TestRetryLoop::test_no_retry_metadata_when_no_retries changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_retry_loop.py::TestRetryLoop::test_cross_provider_retry_uses_fallback_config
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.12/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_runner_retry_loop.py::TestRetryLoop::test_cross_provider_retry_uses_fallback_config changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_agent_is_admitted_before_workspace_preparation
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.12/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_agent_is_admitted_before_workspace_preparation changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_admitted_root_is_counted_when_workspace_preparation_fails
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.12/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_admitted_root_is_counted_when_workspace_preparation_fails changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_no_wait_runner_records_run_started_at_before_execution
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.12/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_no_wait_runner_records_run_started_at_before_execution changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_runner_persists_sdd_base_sha_before_execution
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.12/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_runner_persists_sdd_base_sha_before_execution changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_runner_populates_multi_agent_prompt_file_from_env
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.12/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_runner_populates_multi_agent_prompt_file_from_env changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_error_after_slot_admission_records_run_started_at
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.12/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_error_after_slot_admission_records_run_started_at changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/ace/tui/command_line/test_completion_fixes.py::test_finishing_a_command_invalidates_the_provider_cache
  /usr/lib/python3.12/pathlib.py:175: RuntimeWarning: coroutine '_record_history_async.<locals>._record' was never awaited
    def _select_from(self, parent_path, scandir):
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_linked_repo_prep_failure_stops_before_execution
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.12/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_linked_repo_prep_failure_stops_before_execution changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_killed_while_waiting_does_not_record_run_started_at
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.12/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_killed_while_waiting_does_not_record_run_started_at changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_runner_passes_recorded_run_started_at_to_runtime_formatter
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.12/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_runner_passes_recorded_run_started_at_to_runtime_formatter changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_system_exit_from_execution_writes_failure_marker_and_notifies
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.12/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_system_exit_from_execution_writes_failure_marker_and_notifies changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_home_mode_running_marker_cleanup_updates_artifact_index
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.12/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_home_mode_running_marker_cleanup_updates_artifact_index changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_axe_runner_workspace_reclone.py::TestRecreateEndToEnd::test_forced_verify_failure_recreates_then_launch_prep_succeeds
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.12/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_runner_workspace_reclone.py::TestRecreateEndToEnd::test_forced_verify_failure_recreates_then_launch_prep_succeeds changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/ace/tui/command_line/test_panel_shell_pilot.py::test_real_input_history_filters_prefix_and_resets_new_walk
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/src/sase/config/loading.py:92: RuntimeWarning: coroutine '_record_history_async.<locals>._record' was never awaited
    payload = binding(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/ace/tui/command_line/test_panel_shell_pilot.py::test_real_input_history_filters_prefix_and_resets_new_walk
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.12/site-packages/textual/css/stylesheet.py:557: RuntimeWarning: coroutine '_recheck_grammar_key' was never awaited
    rule_attributes[key].append((rule_specificity, value))
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/ace/tui/command_line/test_run_policies.py::test_foreground_submit_runs_in_terminal_and_records
  /usr/lib/python3.12/pathlib.py:369: RuntimeWarning: coroutine 'CommandLineScreenSubmissionMixin._record_local_history.<locals>._record' was never awaited
    path = os.fspath(arg)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/ace/tui/command_line/test_run_policies.py::test_proc_submit_captures_confirm_flags
  /usr/lib/python3.12/pathlib.py:490: RuntimeWarning: coroutine 'CommandLineScreenSubmissionMixin._submit_worker' was never awaited
    if _is_case_sensitive(self._flavour):
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/ace/tui/command_line/test_transcript_blocks_actions.py::test_p_opens_procs_with_focus_target
  /usr/lib/python3.12/pathlib.py:551: RuntimeWarning: coroutine 'CommandLineScreen._load_tail_worker' was never awaited
    @property
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/ace/tui/command_line/test_transcript_blocks_keys.py::test_r_reruns_and_R_is_limited_to_declined_blocks
  /usr/lib/python3.12/json/decoder.py:353: RuntimeWarning: coroutine 'CommandLineScreenSubmissionMixin._submit_worker' was never awaited
    obj, end = self.scan_once(s, idx)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/agents_sync/test_publication_job.py::test_sigkilled_publisher_leaves_request_active_and_releases_locks
  /usr/lib/python3.12/multiprocessing/popen_fork.py:66: DeprecationWarning: This process (pid=2311910) is multi-threaded, use of fork() may lead to deadlocks in the child.
    self.pid = os.fork()

tests/test_run_agent_runner_bootstrap_errors.py::test_preprocessing_failure_records_failed_done_and_finalizes
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.12/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_run_agent_runner_bootstrap_errors.py::test_preprocessing_failure_records_failed_done_and_finalizes changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_run_agent_runner_bootstrap_errors.py::test_refreshed_bootstrap_preserves_phase_launch_metadata
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.12/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_run_agent_runner_bootstrap_errors.py::test_refreshed_bootstrap_preserves_phase_launch_metadata changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_run_agent_runner_bootstrap_errors.py::test_user_kill_during_bootstrap_preserves_exit_and_skips_error_recording
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.12/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_run_agent_runner_bootstrap_errors.py::test_user_kill_during_bootstrap_preserves_exit_and_skips_error_recording changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_run_agent_runner_clan_summary_refresh.py::test_successful_post_preparation_summary_survives_later_metadata_write
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.12/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_run_agent_runner_clan_summary_refresh.py::test_successful_post_preparation_summary_survives_later_metadata_write changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_run_agent_runner_clan_summary_refresh.py::test_unsuccessful_post_preparation_summary_keeps_earlier_success
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.12/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_run_agent_runner_clan_summary_refresh.py::test_unsuccessful_post_preparation_summary_keeps_earlier_success changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/test_staged_reconcile_crashes.py::test_gate_publication_survives_process_death_before_outer_receipt
tests/test_staged_reconcile_crashes.py::test_monitor_submit_survives_process_death_and_scheduler_reuses_proc
  /usr/lib/python3.12/multiprocessing/popen_fork.py:66: DeprecationWarning: This process (pid=2311917) is multi-threaded, use of fork() may lead to deadlocks in the child.
    self.pid = os.fork()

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

tests/axe/test_axe_chop_batch_store.py::test_stale_and_live_ownership
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/tests/axe/test_axe_chop_batch_store.py:220: DeprecationWarning: This process (pid=2311910) is multi-threaded, use of fork() may lead to deadlocks in the child.
    pid = os.fork()

tests/axe/test_run_agent_exec_attempts_integration.py::test_retry_branch_snapshots_failed_attempt
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.12/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/axe/test_run_agent_exec_attempts_integration.py::test_retry_branch_snapshots_failed_attempt changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/axe/test_run_agent_exec_attempts_integration.py::test_retry_branch_releases_attempt_continuation_pointers
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.12/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/axe/test_run_agent_exec_attempts_integration.py::test_retry_branch_releases_attempt_continuation_pointers changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/axe/test_run_agent_exec_attempts_integration.py::test_fallback_branch_releases_attempt_continuation_pointers
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.12/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/axe/test_run_agent_exec_attempts_integration.py::test_fallback_branch_releases_attempt_continuation_pointers changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/axe/test_run_agent_exec_attempts_integration.py::test_fallback_branch_snapshots_with_primary_model_marker
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.12/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/axe/test_run_agent_exec_attempts_integration.py::test_fallback_branch_snapshots_with_primary_model_marker changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/completion/test_zsh_smoke.py: 19 warnings
  /usr/lib/python3.12/pty.py:95: DeprecationWarning: This process (pid=2311910) is multi-threaded, use of forkpty() may lead to deadlocks in the child.
    pid, fd = os.forkpty()

tests/test_notification_modal_tab_order.py::test_on_mount_highlights_first_visible_row_when_initial_is_hidden
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/src/sase/ace/tui/modals/notification_modal_snooze_status.py:136: RuntimeWarning: coroutine 'Timer._run_timer' was never awaited
    self._snooze_status_timer = None
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/sdd/test_artifact_link_event_acceptance_process_death.py::test_real_killed_publisher_process_leaves_no_corrupt_object_and_recovers
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/tests/sdd/test_artifact_link_event_acceptance_process_death.py:57: DeprecationWarning: This process (pid=2311914) is multi-threaded, use of fork() may lead to deadlocks in the child.
    child = os.fork()

tests/ace/tui/test_agent_archive_column_actions_interaction.py::test_J_and_K_switch_pulse_and_list_focus_without_moving_the_inbox
  /usr/lib/python3.12/typing.py:2154: RuntimeWarning: coroutine 'AgentMetadataPagerMixin._open_agent_metadata_pager' was never awaited
    def cast(typ, val):
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/ace/tui/test_agent_archive_column_actions_interaction.py::test_cursor_survives_a_rebuild_and_falls_to_a_neighbor_when_row_vanishes
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/tests/ace/tui/_agent_archive_column_actions_helpers.py:17: RuntimeWarning: coroutine 'open_archive_chooser.<locals>._hydrate_and_present' was never awaited
    rows.append(light_row(f"{tag}{index:02d}", day=day, hour=23 - (index % 20)))
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/ace/tui/test_agent_archive_controller_prewarm.py::test_early_open_paints_loading_and_queues_until_gate
  <string>:2: RuntimeWarning: coroutine '_run_archive_request' was never awaited
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/ace/tui/test_agent_archive_controller_prewarm.py::test_prewarm_waits_for_idle_ui
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.12/site-packages/pluggy/_callers.py:160: RuntimeWarning: coroutine '_run_archive_request' was never awaited
    continue
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/footprint/test_tui.py::test_bump_resets_cached_state_after_fork
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/tests/footprint/test_tui.py:110: DeprecationWarning: This process (pid=2311910) is multi-threaded, use of fork() may lead to deadlocks in the child.
    child = os.fork()

tests/history/test_continuation_replay_hydration_retry.py::test_retry_then_fork_replay_end_to_end
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.12/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/history/test_continuation_replay_hydration_retry.py::test_retry_then_fork_replay_end_to_end changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/ace/tui/test_launchable_mru.py::test_launch_marks_pending_synchronously
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/src/sase/ace/tui/actions/agent_workflow/_launch_submit_helpers.py:161: RuntimeWarning: coroutine 'schedule_submit_time_vcs_replay.<locals>.record_off_thread' was never awaited
    task = spawn_pump_free_task(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/ace/tui/test_dismissed_index_startup_sync.py::test_start_post_mount_background_loads_schedules_dismissed_sync_once
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/src/sase/ace/tui/actions/_launchable_mru.py:308: RuntimeWarning: coroutine 'Timer._run_timer' was never awaited
    log.debug("Launchable MRU tick not armed", exc_info=True)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
============================= slowest 20 durations =============================
143.11s call     tests/test_contract_manifest.py::test_contract_manifest_matches_marker_selection
97.59s call     tests/test_agent_artifact_directory_operation_audit.py::test_artifact_directory_operation_sites_are_reviewed
89.65s call     tests/continuation/test_launch_local_capture_chain.py::test_twenty_launch_agent_monitor_cycles_keep_only_local_authored_text
63.01s call     tests/test_launch_request_staging.py::test_typed_plan_and_continuation_survive_adoption
61.33s call     tests/test_check_feature_flags_tool_run.py::test_main_static_on_repo_exits_zero
56.88s call     tests/test_project_display_presentation_audit.py::test_project_display_name_fallback_lives_only_in_chokepoint
56.02s call     tests/test_project_display_presentation_audit.py::test_display_fallback_exemptions_name_existing_sites_and_rationales
55.12s call     tests/test_check_feature_flags_tool_run.py::test_static_main_ignores_exploding_bd_command
50.18s call     tests/ace/tui/test_refresh_warmup_gc.py::test_auto_refresh_merge_live_hints_and_warmup_release_obsolete_payloads
45.32s call     tests/ace/tui/modals/test_deck_picker_modal.py::test_deck_picker_lowercase_picks_this_panel_capital_picks_other
44.98s call     tests/history/test_continuation_replay_hydration_basic.py::test_hundred_handoff_from_final_monitor_result_grows_linearly
42.47s call     tests/ace/tui/test_deleted_proc_queue_imports.py::test_tests_do_not_import_deleted_proc_queue_module
40.80s call     tests/workspace_provider/test_primary_writable_store_import_boundary.py::test_writable_store_resolution_importers_match_the_audited_allowlist
40.60s call     tests/tool/test_nested_stage_recording.py::test_child_pytest_of_a_stageless_run_records_no_stage_rows
39.93s call     tests/fakey/test_agent_hijack_canary.py::test_monitor_hijack_rerun_same_workspace
39.53s call     tests/test_markdown_print_width.py::test_source_modules_preserve_markdown_width_policy
39.42s call     tests/fakey/test_agent_hijack_canary.py::test_monitor_hijack_continue_same_workspace
35.92s setup    tests/instructions/test_invoke_boundary.py::test_only_boundary_calls_provider_invoke
34.05s call     tests/test_launcher_origin.py::test_every_launcher_call_passes_origin_explicitly
33.57s call     tests/monitor/test_monitor_start_ack.py::test_startup_sigterm_settles_stopped_without_running_command
=========================== short test summary info ============================
FAILED tests/test_run_agent_lean_wait_contract.py::test_lean_waiter_import_firewall
FAILED tests/test_run_agent_lean_wait_contract.py::test_ready_marker_leaf_is_stdlib_only
FAILED tests/footprint/test_tui.py::test_bump_microbench_uses_thread_cpu_time_under_a_busy_sibling
==== 3 failed, 67880 passed, 31 skipped, 136 warnings in 2936.95s (0:48:56) ====
error: Recipe `test-scoped` failed on line 772 with exit code 1
scoped: escalated to the full suite (rules: core-identity-changed); contexts baseline not consulted
✗ 1 stage(s) failed; continued past them (first exit 1)
error: Recipe `check` failed on line 1056 with exit code 1
failed  exit=1  duration=5883014ms
unattrib  38m 53s
triage test (scoped): 3 KNOWN continued
KNOWN test (scoped): FAILED tests/footprint/test_tui.py::test_bump_microbench_uses_thread_cpu_time_under_a_busy_sibling — witness 7c4e48a4ec9228427f3407c4a5041623; possible owner sase-21l
KNOWN test (scoped): FAILED tests/test_run_agent_lean_wait_contract.py::test_ready_marker_leaf_is_stdlib_only — witness 7c4e48a4ec9228427f3407c4a5041623; possible owner sase-21k
KNOWN test (scoped): FAILED tests/test_run_agent_lean_wait_contract.py::test_lean_waiter_import_firewall — witness 7c4e48a4ec9228427f3407c4a5041623; possible owner sase-21k
verdict: no_new_failures — 3 KNOWN; exit 1

