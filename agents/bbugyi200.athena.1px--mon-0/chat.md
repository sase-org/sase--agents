# Chat History - ace-run (1px--mon-0)

- **TIMESTAMP:** 2027-01-01 00:57:44 EST
- **MODEL:** codex/gpt-6.3-astra
- **AGENT:** 1px--mon-0

## Prompt

sase monitor start --command 'just check' --reason 'Verify the yesterday range changes for sase-2a8 after restoring the missing linked sase-bob checkout and passing Symvision with the default settings'

## Response

sase tool run 3534ddd17c92a1d0813a380565b2206d
sase: waiting for a check slot (limit 2: 2 running, 1 ahead)
sase: waiting for a check slot (limit 2: 2 running, 0 ahead)
sase: check slot granted after 31m 4s
[setup] fast-forwarded /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/sase/repos/linked/sase-core to origin/master
[validate_sase_core_rs_version] sase-core checkout is ahead of sase's compatibility window: source version 0.49.0 from /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/sase/repos/linked/sase-core/Cargo.toml does not satisfy `sase`'s `sase-core-rs==0.47.4` dependency in pyproject.toml. No action is needed: editable installs build from the checkout regardless, and `tools/ratchet_core_pin` moves the published pin on the release branch at release time.
[core-source] linked sase-core source changed since the extension was built; flagging an extension rebuild.
[setup] Note: the sase-core checkout is ahead of the published sase-core-rs pin in pyproject.toml; dev installs build from /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/sase/repos/linked/sase-core regardless. This is normal — the release-branch reconciler ratchets the published pin at release time, so no action is needed here.
[setup] Rebuilding sase_core_rs: linked sase-core source changed since the extension was built.
# Refuse a checkout whose HEAD lacks sase-core-revision.txt (the CI pin);
# the published-pin check below guards a different, older floor.
[validate_sase_core_rs_version] sase-core checkout is ahead of sase's compatibility window: source version 0.49.0 from /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/sase/repos/linked/sase-core/Cargo.toml does not satisfy `sase`'s `sase-core-rs==0.47.4` dependency in pyproject.toml. No action is needed: editable installs build from the checkout regardless, and `tools/ratchet_core_pin` moves the published pin on the release branch at release time.
[rust-install] Note: the sase-core checkout is ahead of the published sase-core-rs pin in pyproject.toml; dev builds from /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/sase/repos/linked/sase-core ignore it. This is normal — the release-branch reconciler ratchets the published pin at release time, so no action is needed here.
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
🐍 Found CPython 3.14 at /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/bin/python
🔗 Found pyo3 bindings with abi3-py3.12 support
📡 Using build options features from pyproject.toml
   Compiling proc-macro2 v1.0.106
   Compiling quote v1.0.45
   Compiling unicode-ident v1.0.24
   Compiling libc v0.2.186
   Compiling cfg-if v1.0.4
   Compiling shlex v1.3.0
   Compiling find-msvc-tools v0.1.9
   Compiling zerocopy v0.8.48
   Compiling serde_core v1.0.228
   Compiling memchr v2.8.0
   Compiling autocfg v1.5.0
   Compiling itoa v1.0.18
   Compiling once_cell v1.21.4
   Compiling crossbeam-utils v0.8.21
   Compiling pin-project-lite v0.2.17
   Compiling serde v1.0.228
   Compiling bytes v1.11.1
   Compiling regex-syntax v0.8.10
   Compiling zmij v1.0.21
   Compiling num-traits v0.2.19
   Compiling smallvec v1.15.1
   Compiling log v0.4.29
   Compiling siphasher v1.0.4
   Compiling version_check v0.9.5
   Compiling serde_json v1.0.149
   Compiling aho-corasick v1.1.4
   Compiling futures-core v0.3.32
   Compiling crossbeam-epoch v0.9.21
   Compiling cc v1.2.61
   Compiling crossbeam-deque v0.8.8
   Compiling equivalent v1.0.2
   Compiling hashbrown v0.17.0
   Compiling target-lexicon v0.12.16
   Compiling futures-sink v0.3.32
   Compiling errno v0.3.14
   Compiling stable_deref_trait v1.2.1
   Compiling getrandom v0.2.17
   Compiling socket2 v0.6.3
   Compiling phf_shared v0.11.3
   Compiling mio v1.2.0
   Compiling tracing-core v0.1.36
   Compiling psm v0.1.24
   Compiling typenum v1.20.0
   Compiling indexmap v2.14.0
   Compiling signal-hook-registry v1.4.8
   Compiling regex-automata v0.4.14
   Compiling rand_core v0.6.4
   Compiling futures-channel v0.3.32
   Compiling stacker v0.1.25
   Compiling ppv-lite86 v0.2.21
   Compiling phf v0.11.3
   Compiling regex v1.12.3
   Compiling ring v0.17.14
   Compiling slab v0.4.12
   Compiling rand_chacha v0.3.1
   Compiling futures-task v0.3.32
   Compiling pyo3-build-config v0.22.6
   Compiling parse-zoneinfo v0.3.1
   Compiling iana-time-zone v0.1.65
   Compiling futures-io v0.3.32
   Compiling ucd-trie v0.1.7
   Compiling tower-service v0.3.3
   Compiling rand v0.8.6
   Compiling bitflags v2.11.1
   Compiling pest v2.9.4
   Compiling chrono v0.4.44
   Compiling generic-array v0.14.7
   Compiling ahash v0.8.12
   Compiling phf_generator v0.11.3
   Compiling bstr v1.13.1
   Compiling writeable v0.6.3
   Compiling untrusted v0.9.0
   Compiling libm v0.2.16
   Compiling syn v2.0.117
   Compiling syn v3.0.9
   Compiling httparse v1.10.1
   Compiling anstyle v1.0.14
   Compiling heck v0.5.0
   Compiling pest_meta v2.9.4
   Compiling same-file v1.0.6
   Compiling litemap v0.8.2
   Compiling phf_codegen v0.11.3
   Compiling http v1.4.0
   Compiling globset v0.4.19
   Compiling encoding_rs v0.8.35
   Compiling icu_normalizer_data v2.2.0
   Compiling serde_derive v1.0.228
   Compiling synstructure v0.13.2
   Compiling tokio-macros v2.7.0
   Compiling zerovec-derive v0.11.3
   Compiling tracing-attributes v0.1.31
   Compiling chrono-tz-build v0.3.0
   Compiling displaydoc v0.2.5
   Compiling futures-macro v0.3.32
   Compiling tokio v1.52.2
   Compiling pest_generator v2.9.4
   Compiling walkdir v2.5.0
   Compiling utf8_iter v1.0.4
   Compiling tracing v0.1.44
   Compiling futures-util v0.3.32
   Compiling icu_properties_data v2.2.0
   Compiling http-body v1.0.1
   Compiling zerofrom-derive v0.1.7
   Compiling yoke-derive v0.8.2
   Compiling zerofrom v0.1.7
   Compiling chrono-tz v0.9.0
   Compiling pest_derive v2.9.4
   Compiling hybrid-array v0.4.16
   Compiling fnv v1.0.7
   Compiling thiserror v2.0.18
   Compiling ignore v0.4.32
   Compiling parking_lot_core v0.9.12
   Compiling lazy_static v1.5.0
   Compiling deunicode v1.6.2
   Compiling httpdate v1.0.3
   Compiling tower-layer v0.3.3
   Compiling yoke v0.8.2
   Compiling humansize v2.1.3
   Compiling tokio-util v0.7.18
   Compiling hashbrown v0.14.5
   Compiling http v0.2.12
   Compiling encoding_rs_io v0.1.8
   Compiling thiserror-impl v2.0.18
   Compiling slug v0.1.6
   Compiling globwalk v0.9.1
   Compiling clap_lex v1.1.1
   Compiling sync_wrapper v1.0.2
   Compiling thiserror v1.0.69
   Compiling zerovec v0.11.6
   Compiling zerotrie v0.2.4
   Compiling pkg-config v0.3.33
   Compiling percent-encoding v2.3.2
   Compiling ryu v1.0.23
   Compiling cpufeatures v0.3.2
   Compiling scopeguard v1.2.0
   Compiling unicode-segmentation v1.13.3
   Compiling ref-cast v1.0.27
   Compiling rustls v0.21.12
   Compiling getrandom v0.4.2
   Compiling rustix v1.1.4
   Compiling either v1.19.0
   Compiling base64 v0.21.7
   Compiling vcpkg v0.2.15
   Compiling rayon-core v1.13.0
   Compiling tinystr v0.8.3
   Compiling potential_utf v0.1.5
   Compiling clap_builder v4.6.7
   Compiling form_urlencoded v1.2.2
   Compiling json5 v0.4.1
   Compiling crypto-common v0.2.2
   Compiling block-buffer v0.12.3
   Compiling lock_api v0.4.14
   Compiling crypto-common v0.1.7
   Compiling block-buffer v0.10.4
   Compiling icu_locale_core v2.2.0
   Compiling libsqlite3-sys v0.30.1
   Compiling rustls-webpki v0.101.7
   Compiling icu_collections v2.2.0
   Compiling sct v0.7.1
   Compiling clap_derive v4.6.7
   Compiling ref-cast-impl v1.0.27
   Compiling serde_derive_internals v0.30.0
   Compiling thiserror-impl v1.0.69
   Compiling unicode-width v0.2.2
   Compiling powerfmt v0.2.0
   Compiling num-conv v0.2.1
   Compiling try-lock v0.2.5
   Compiling linux-raw-sys v0.12.1
   Compiling const-oid v0.10.3
   Compiling rustversion v1.0.22
   Compiling icu_provider v2.2.0
   Compiling time-core v0.1.8
   Compiling winnow v1.0.4
   Compiling annotate-snippets v0.12.18
   Compiling schemars_derive v1.2.3
   Compiling digest v0.10.7
   Compiling want v0.3.1
   Compiling clap v4.6.7
   Compiling deranged v0.5.8
   Compiling digest v0.11.3
   Compiling icu_properties v2.2.0
   Compiling icu_normalizer v2.2.0
   Compiling time-macros v0.2.27
   Compiling tera v1.20.1
   Compiling sase_workspace_hack v0.1.0 (/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/sase/repos/linked/sase-core/crates/sase_workspace_hack)
   Compiling toml_parser v1.1.5+spec-1.1.0
   Compiling itertools v0.11.0
   Compiling tower v0.5.3
   Compiling h2 v0.3.27
   Compiling http-body v0.4.6
   Compiling colored v2.2.0
   Compiling idna_adapter v1.2.2
   Compiling http-body-util v0.1.3
   Compiling derive_arbitrary v1.5.0
   Compiling pyo3-macros-backend v0.22.6
   Compiling pyo3-ffi v0.22.6
   Compiling serde_spanned v1.1.2
   Compiling toml_datetime v0.7.5+spec-1.1.0
   Compiling num-integer v0.1.46
   Compiling granit-parser v3.1.1
   Compiling memmap2 v0.9.11
   Compiling socket2 v0.5.10
   Compiling grep-matcher v0.1.9
   Compiling fastrand v2.4.1
   Compiling toml_writer v1.1.3+spec-1.1.0
   Compiling winnow v0.7.15
   Compiling nohash-hasher v0.2.0
   Compiling dyn-clone v1.0.20
   Compiling atomic-waker v1.1.2
   Compiling mime v0.3.17
   Compiling cpufeatures v0.2.17
   Compiling home v0.5.12
   Compiling grep-searcher v0.1.17
   Compiling hyper v0.14.32
   Compiling num-bigint v0.4.6
   Compiling tempfile v3.27.0
   Compiling sha2 v0.11.3
   Compiling time v0.3.47
   Compiling toml v0.9.12+spec-1.1.0
   Compiling serde-saphyr v3.1.0
   Compiling idna v1.1.0
   Compiling hyper v1.9.0
   Compiling schemars v1.2.3
   Compiling table_formatter v0.6.1
   Compiling etcetera v0.8.0
   Compiling arbitrary v1.5.0
   Compiling rayon v1.12.0
   Compiling tokei v15.0.0
   Compiling tokio-rustls v0.24.1
   Compiling clap-cargo v0.18.3
   Compiling dashmap v6.1.0
   Compiling parking_lot v0.12.5
   Compiling serde_urlencoded v0.7.1
   Compiling hashlink v0.9.1
   Compiling async-trait v0.1.89
   Compiling crossbeam-channel v0.5.17
   Compiling term_size v0.3.2
   Compiling memoffset v0.9.1
   Compiling tinyvec v1.13.3
   Compiling base64 v0.22.1
   Compiling unsafe-libyaml v0.2.11
   Compiling hex v0.4.3
   Compiling similar v3.3.0
   Compiling fallible-iterator v0.3.0
   Compiling fallible-streaming-iterator v0.1.9
   Compiling hyper-rustls v0.24.2
   Compiling axum-core v0.4.5
   Compiling unicode-normalization v0.1.25
   Compiling pem v3.0.6
   Compiling hyper-util v0.1.20
   Compiling url v2.5.8
   Compiling simple_asn1 v0.6.4
   Compiling serde_yaml v0.9.34+deprecated
   Compiling sha1 v0.10.7
   Compiling sha2 v0.10.9
   Compiling rustls-pemfile v1.0.4
   Compiling sharded-slab v0.1.7
   Compiling matchers v0.2.0
   Compiling async-stream-impl v0.3.6
   Compiling pyo3 v0.22.6
   Compiling serde_path_to_error v0.1.20
   Compiling tracing-log v0.2.0
   Compiling fs2 v0.4.3
   Compiling thread_local v1.1.9
   Compiling matchit v0.7.3
   Compiling webpki-roots v0.25.4
   Compiling ipnet v2.12.0
   Compiling sync_wrapper v0.1.2
   Compiling semver v1.0.28
   Compiling unicode-casefold v0.2.0
   Compiling nu-ansi-term v0.50.3
   Compiling jsonwebtoken v9.3.1
   Compiling async-stream v0.3.6
   Compiling tower-http v0.5.2
   Compiling indoc v2.0.7
   Compiling reqwest v0.11.27
   Compiling axum v0.7.9
   Compiling unindent v0.2.4
   Compiling tracing-subscriber v0.3.23
   Compiling pyo3-macros v0.22.6
   Compiling snipstop-core v0.1.0 (https://github.com/bbugyi200/snipstop?rev=021c9fccb5f1d30163c4a0cae42efc8ddd72d4c5#021c9fcc)
   Compiling rusqlite v0.32.1
   Compiling sase_core v0.49.0 (/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/sase/repos/linked/sase-core/crates/sase_core)
athena-rustc-queue: waiting for compile slot crate=sase_core elapsed=0s prio=normal reason=earlier
athena-rustc-queue: admitted crate=sase_core prio=normal waited=36.0s mem=45GiB overlap=yes
   Compiling sase_gateway v0.49.0 (/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/sase/repos/linked/sase-core/crates/sase_gateway)
athena-rustc-queue: admitted crate=sase_gateway prio=normal waited=0.0s mem=36GiB overlap=yes
   Compiling sase_core_py v0.49.0 (/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/sase/repos/linked/sase-core/crates/sase_core_py)
athena-rustc-queue: admitted crate=sase_core_rs prio=normal waited=0.0s mem=44GiB overlap=no
    Finished `release` profile [optimized] target(s) in 16m 29s
📦 Built wheel for abi3 Python ≥ 3.12 to /home/bryan/.sase/cache/sase-core-artifacts/.build-k2o1omwc/sase_core_rs-0.49.0-cp312-abi3-manylinux_2_39_x86_64.whl
[rust-install] Installing cached sase_core_rs wheel from /home/bryan/.sase/cache/sase-core-artifacts/713042c0f0db0e1dee8cf14095262bcdea01117c552baf30c837f80524d3f57b/sase_core_rs-0.49.0-cp312-abi3-manylinux_2_39_x86_64.whl.
Resolved 1 package in 2ms
Prepared 1 package in 204ms
Uninstalled 1 package in 2ms
Installed 1 package in 3ms
 - sase-core-rs==0.49.0 (from file:///home/bryan/.sase/cache/sase-core-artifacts/cfb390ab9605135c6c07ef230f27c56b63ce571f32235b8262123146bc93715e/sase_core_rs-0.49.0-cp312-abi3-manylinux_2_39_x86_64.whl)
 + sase-core-rs==0.49.0 (from file:///home/bryan/.sase/cache/sase-core-artifacts/713042c0f0db0e1dee8cf14095262bcdea01117c552baf30c837f80524d3f57b/sase_core_rs-0.49.0-cp312-abi3-manylinux_2_39_x86_64.whl)
# Keep the LSP server in lockstep with the extension: both are built
# from the same sase-core checkout, and the ACE/LSP parity tests
# compare their directive contracts.
[sase-core-wheel-cache] miss: no exact cached wheel
[sase-core-wheel-cache] Waiting for the shared build lock for 660f7cbee393 (up to 900s).
[rust-lsp-install] Installing cached LSP binary from /home/bryan/.sase/cache/sase-core-artifacts/660f7cbee39385b30c32aae8a083cd46515d47b0c7bf7f1fd0cfb1b03b4fff68/sase-macro-lsp.
[rust-lsp-install] installed /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/bin/sase-macro-lsp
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
[core-floor-probe] blocked_unpublished: sase-core-rs==0.47.4 is missing 35 capability(s), and at least one has no containing sase-core release tag yet.
[core-floor-probe] agent_hijack_provenance: first appears in sase-core d1ec1d4 (feat(agent-hijack): record whether a person or a restart holds a turn); release v0.48.0 contains it.
[core-floor-probe] agent_hijack_reboot_expiry: first appears in sase-core 1b483da (feat(machine-restart)!: bind continuation to a verified reboot hold); release v0.48.0 contains it.
[core-floor-probe] agent_hijack_reboot_pause: first appears in sase-core 1b483da (feat(machine-restart)!: bind continuation to a verified reboot hold); release v0.48.0 contains it.
[core-floor-probe] agent_name_sources_signature: first appears in sase-core b486a81 (feat(agent-names): cache parsed artifact and dismissed bundle fields); release v0.49.0 contains it.
[core-floor-probe] analyze_swarm_shape: first appears in sase-core 75afad7 (feat(sase-block): resolve swarm ownership and opt in to multi-agent analysis); release v0.49.0 contains it.
[core-floor-probe] artifact_link_project_identity_accepted_keys: first appears in sase-core a08d086 (feat(artifact-link): add the project identity record for renamed projects); release v0.48.0 contains it.
[core-floor-probe] artifact_link_project_identity_adopt: first appears in sase-core a08d086 (feat(artifact-link): add the project identity record for renamed projects); release v0.48.0 contains it.
[core-floor-probe] artifact_link_project_identity_parse: first appears in sase-core a08d086 (feat(artifact-link): add the project identity record for renamed projects); release v0.48.0 contains it.
[core-floor-probe] artifact_link_project_identity_wire_schema_version: first appears in sase-core a08d086 (feat(artifact-link): add the project identity record for renamed projects); release v0.48.0 contains it.
[core-floor-probe] bead_delivered_by: first appears in sase-core 37a8d4d (feat(bead): close the bead a run works on together with the run); release v0.48.0 contains it.
[core-floor-probe] bead_record_contribution: first appears in sase-core c8457d3 (feat(beads): add the contribution event and read it everywhere); release v0.49.0 contains it.
[core-floor-probe] bead_runs: first appears in sase-core 0e5a669 (feat(bead): enforce standing task and run lifecycles); release v0.48.0 contains it.
[core-floor-probe] bead_standing_hold: first appears in sase-core 0e5a669 (feat(bead): enforce standing task and run lifecycles); release v0.48.0 contains it.
[core-floor-probe] bead_standing_pause: first appears in sase-core 0e5a669 (feat(bead): enforce standing task and run lifecycles); release v0.48.0 contains it.
[core-floor-probe] bead_standing_resume: first appears in sase-core 0e5a669 (feat(bead): enforce standing task and run lifecycles); release v0.48.0 contains it.
[core-floor-probe] bead_standing_settle: first appears in sase-core 0e5a669 (feat(bead): enforce standing task and run lifecycles); release v0.48.0 contains it.
[core-floor-probe] bead_standing_start: first appears in sase-core 0e5a669 (feat(bead): enforce standing task and run lifecycles); release v0.48.0 contains it.
[core-floor-probe] bead_takeover_evaluate: first appears in sase-core 6d3e483 (feat(bead-takeover): add pure bead takeover rule and Python binding); release v0.48.0 contains it.
[core-floor-probe] check_automatic_project_add: first appears in sase-core 1803e80 (feat(project-onboarding): match configured projects and guard automatic adds); release v0.48.0 contains it.
[core-floor-probe] decide_claim_growth: first appears in sase-core 642ff75 (feat(runner-capacity): decide whether a running claim may grow); no release tag contains it yet.
[core-floor-probe] decide_standing_start: first appears in sase-core 6304777 (feat(axe-chop): validate standing job findings and decide run starts and verdicts); release v0.48.0 contains it.
[core-floor-probe] decide_standing_verdict: first appears in sase-core 6304777 (feat(axe-chop): validate standing job findings and decide run starts and verdicts); release v0.48.0 contains it.
[core-floor-probe] machine_restart_hold: first appears in sase-core 1b483da (feat(machine-restart)!: bind continuation to a verified reboot hold); release v0.48.0 contains it.
[core-floor-probe] machine_restart_next: first appears in sase-core b93cd57 (feat(reboot): verify unsaved holds and decide when a planned restart can proceed); release v0.48.0 contains it.
[core-floor-probe] match_configured_projects: first appears in sase-core 1803e80 (feat(project-onboarding): match configured projects and guard automatic adds); release v0.48.0 contains it.
[core-floor-probe] match_project_onboarding_record: first appears in sase-core 1803e80 (feat(project-onboarding): match configured projects and guard automatic adds); release v0.48.0 contains it.
[core-floor-probe] memory_read_owner: first appears in sase-core df733e6 (feat(memory-reads): summarize target reads and return outgoing ones); release v0.48.0 contains it.
[core-floor-probe] memory_target_reads_query: first appears in sase-core 542a5e4 (feat(memory-reads): carry and query the target of a memory read); release v0.48.0 contains it.
[core-floor-probe] merge_agent_role: first appears in sase-core 7e0e25e (feat(directives): parse %role and carry it through typed launch units); no release tag contains it yet.
[core-floor-probe] provider_disable_clear_if_matches: first appears in sase-core defa23f (feat(provider): clear a disable only if it matches the reviewed record); release v0.48.0 contains it.
[core-floor-probe] provider_usage_project_pacing: first appears in sase-core d8e891b (feat(provider-usage): pace size alias choices against weekly allowances); release v0.48.0 contains it.
[core-floor-probe] provider_usage_validate_pacing_config: first appears in sase-core d8e891b (feat(provider-usage): pace size alias choices against weekly allowances); release v0.48.0 contains it.
[core-floor-probe] resolve_turn_queue_weight: first appears in sase-core 5307ec6 (feat(runner-capacity): lift small launch budgets to weight and add role weight resolver); release v0.48.0 contains it.
[core-floor-probe] scan_agent_name_sources: first appears in sase-core b486a81 (feat(agent-names): cache parsed artifact and dismissed bundle fields); release v0.49.0 contains it.
[core-floor-probe] update_agent_artifact_index_dismissals: first appears in sase-core 29f37b4 (feat(agent-scan): reconcile affected dismissals and guard full syncs against stale writes); release v0.49.0 contains it.
{"cache_hit": true, "capabilities": [{"commit": "d1ec1d4", "name": "agent_hijack_provenance", "release": "v0.48.0", "subject": "feat(agent-hijack): record whether a person or a restart holds a turn"}, {"commit": "1b483da", "name": "agent_hijack_reboot_expiry", "release": "v0.48.0", "subject": "feat(machine-restart)!: bind continuation to a verified reboot hold"}, {"commit": "1b483da", "name": "agent_hijack_reboot_pause", "release": "v0.48.0", "subject": "feat(machine-restart)!: bind continuation to a verified reboot hold"}, {"commit": "b486a81", "name": "agent_name_sources_signature", "release": "v0.49.0", "subject": "feat(agent-names): cache parsed artifact and dismissed bundle fields"}, {"commit": "75afad7", "name": "analyze_swarm_shape", "release": "v0.49.0", "subject": "feat(sase-block): resolve swarm ownership and opt in to multi-agent analysis"}, {"commit": "a08d086", "name": "artifact_link_project_identity_accepted_keys", "release": "v0.48.0", "subject": "feat(artifact-link): add the project identity record for renamed projects"}, {"commit": "a08d086", "name": "artifact_link_project_identity_adopt", "release": "v0.48.0", "subject": "feat(artifact-link): add the project identity record for renamed projects"}, {"commit": "a08d086", "name": "artifact_link_project_identity_parse", "release": "v0.48.0", "subject": "feat(artifact-link): add the project identity record for renamed projects"}, {"commit": "a08d086", "name": "artifact_link_project_identity_wire_schema_version", "release": "v0.48.0", "subject": "feat(artifact-link): add the project identity record for renamed projects"}, {"commit": "37a8d4d", "name": "bead_delivered_by", "release": "v0.48.0", "subject": "feat(bead): close the bead a run works on together with the run"}, {"commit": "c8457d3", "name": "bead_record_contribution", "release": "v0.49.0", "subject": "feat(beads): add the contribution event and read it everywhere"}, {"commit": "0e5a669", "name": "bead_runs", "release": "v0.48.0", "subject": "feat(bead): enforce standing task and run lifecycles"}, {"commit": "0e5a669", "name": "bead_standing_hold", "release": "v0.48.0", "subject": "feat(bead): enforce standing task and run lifecycles"}, {"commit": "0e5a669", "name": "bead_standing_pause", "release": "v0.48.0", "subject": "feat(bead): enforce standing task and run lifecycles"}, {"commit": "0e5a669", "name": "bead_standing_resume", "release": "v0.48.0", "subject": "feat(bead): enforce standing task and run lifecycles"}, {"commit": "0e5a669", "name": "bead_standing_settle", "release": "v0.48.0", "subject": "feat(bead): enforce standing task and run lifecycles"}, {"commit": "0e5a669", "name": "bead_standing_start", "release": "v0.48.0", "subject": "feat(bead): enforce standing task and run lifecycles"}, {"commit": "6d3e483", "name": "bead_takeover_evaluate", "release": "v0.48.0", "subject": "feat(bead-takeover): add pure bead takeover rule and Python binding"}, {"commit": "1803e80", "name": "check_automatic_project_add", "release": "v0.48.0", "subject": "feat(project-onboarding): match configured projects and guard automatic adds"}, {"commit": "642ff75", "name": "decide_claim_growth", "release": null, "subject": "feat(runner-capacity): decide whether a running claim may grow"}, {"commit": "6304777", "name": "decide_standing_start", "release": "v0.48.0", "subject": "feat(axe-chop): validate standing job findings and decide run starts and verdicts"}, {"commit": "6304777", "name": "decide_standing_verdict", "release": "v0.48.0", "subject": "feat(axe-chop): validate standing job findings and decide run starts and verdicts"}, {"commit": "1b483da", "name": "machine_restart_hold", "release": "v0.48.0", "subject": "feat(machine-restart)!: bind continuation to a verified reboot hold"}, {"commit": "b93cd57", "name": "machine_restart_next", "release": "v0.48.0", "subject": "feat(reboot): verify unsaved holds and decide when a planned restart can proceed"}, {"commit": "1803e80", "name": "match_configured_projects", "release": "v0.48.0", "subject": "feat(project-onboarding): match configured projects and guard automatic adds"}, {"commit": "1803e80", "name": "match_project_onboarding_record", "release": "v0.48.0", "subject": "feat(project-onboarding): match configured projects and guard automatic adds"}, {"commit": "df733e6", "name": "memory_read_owner", "release": "v0.48.0", "subject": "feat(memory-reads): summarize target reads and return outgoing ones"}, {"commit": "542a5e4", "name": "memory_target_reads_query", "release": "v0.48.0", "subject": "feat(memory-reads): carry and query the target of a memory read"}, {"commit": "7e0e25e", "name": "merge_agent_role", "release": null, "subject": "feat(directives): parse %role and carry it through typed launch units"}, {"commit": "defa23f", "name": "provider_disable_clear_if_matches", "release": "v0.48.0", "subject": "feat(provider): clear a disable only if it matches the reviewed record"}, {"commit": "d8e891b", "name": "provider_usage_project_pacing", "release": "v0.48.0", "subject": "feat(provider-usage): pace size alias choices against weekly allowances"}, {"commit": "d8e891b", "name": "provider_usage_validate_pacing_config", "release": "v0.48.0", "subject": "feat(provider-usage): pace size alias choices against weekly allowances"}, {"commit": "5307ec6", "name": "resolve_turn_queue_weight", "release": "v0.48.0", "subject": "feat(runner-capacity): lift small launch budgets to weight and add role weight resolver"}, {"commit": "b486a81", "name": "scan_agent_name_sources", "release": "v0.49.0", "subject": "feat(agent-names): cache parsed artifact and dismissed bundle fields"}, {"commit": "29f37b4", "name": "update_agent_artifact_index_dismissals", "release": "v0.49.0", "subject": "feat(agent-scan): reconcile affected dismissals and guard full syncs against stale writes"}], "declared_floor": "0.47.4", "exit_code": 4, "message": "sase-core-rs==0.47.4 is missing 35 capability(s), and at least one has no containing sase-core release tag yet.", "status": "blocked_unpublished"}
✓ committed plans
✓ docs (build + links)
✗ test (scoped)
[validate_sase_core_rs_version] sase-core checkout is ahead of sase's compatibility window: source version 0.49.0 from /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/sase/repos/linked/sase-core/Cargo.toml does not satisfy `sase`'s `sase-core-rs==0.47.4` dependency in pyproject.toml. No action is needed: editable installs build from the checkout regardless, and `tools/ratchet_core_pin` moves the published pin on the release branch at release time.
[setup] Note: the sase-core checkout is ahead of the published sase-core-rs pin in pyproject.toml; dev installs build from /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/sase/repos/linked/sase-core regardless. This is normal — the release-branch reconciler ratchets the published pin at release time, so no action is needed here.
.venv/bin/python tools/setup_required_plugins
[setup] Installing required plugin sase-github>=0.2.24.
[setup] Installing required plugin sase-research-artifacts>=0.2.0.

┌───────────────────────────────────────────────────────┐
│                RUNNING: just test-scoped              │
└───────────────────────────────────────────────────────┘

---------- Running diff-scoped pytest selection... ----------
test selection escalated to the full suite (rules: core-identity-changed); 6718 test files in scope
coverage contexts: not consulted — the run escalates to the full suite, so ground truth had nothing to add
escalating to the governed full test lane (rules: core-identity-changed)
============================= test session starts ==============================
platform linux -- Python 3.14.7, pytest-9.1.1, pluggy-1.6.0
rootdir: /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11
configfile: pyproject.toml
testpaths: tests
plugins: platformdirs-4.14.9, cov-7.1.0, hypothesis-6.167.1, asyncio-1.4.0, inline-snapshot-0.35.4, xdist-3.8.0, mock-3.15.1
asyncio: mode=Mode.AUTO, debug=False, asyncio_default_fixture_loop_scope=None, asyncio_default_test_loop_scope=function
created: 12/12 workers
12 workers [75822 items]

........................................................................ [  0%]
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
........................................................................ [  2%]
........................................................................ [  3%]
........................................................................ [  3%]
........................................................................ [  3%]
...........F............................................................ [  3%]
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
.............................FF......................................... [  7%]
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
........................................................................ [ 22%]
........................................................................ [ 22%]
........................................................................ [ 22%]
........................................................................ [ 22%]
...................................................sssss................ [ 22%]
........................................................................ [ 22%]
........................................................................ [ 22%]
........................................................................ [ 22%]
........................................................................ [ 22%]
........................................................................ [ 22%]
........................................................................ [ 22%]
........................................................................ [ 23%]
......................................................s................. [ 23%]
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
........................................................................ [ 24%]
........................................................................ [ 25%]
........................................................................ [ 25%]
........................................................................ [ 25%]
........................................................................ [ 25%]
........................................................................ [ 25%]
........................................................................ [ 25%]
.......s................................................................ [ 25%]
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
........................................................................ [ 33%]
........................................................................ [ 34%]
........................................................................ [ 34%]
........................................................................ [ 34%]
........................................................................ [ 34%]
........................................................................ [ 34%]
........................................................................ [ 34%]
........................................................................ [ 34%]
......s................................................................. [ 34%]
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
........................................................................ [ 35%]
..................................s..................................... [ 36%]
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
........................................................................ [ 37%]
........................................................................ [ 38%]
........................................................................ [ 38%]
.......................F....F.FF....F.FF........F.F..F.F................ [ 38%]
.....................................F....F.F..FFF...................... [ 38%]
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
............................................F........................... [ 41%]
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
...s.................................................................... [ 44%]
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
........................................................................ [ 45%]
........................................................................ [ 46%]
........................................................................ [ 46%]
........................................................................ [ 46%]
........................................................................ [ 46%]
.........................................F..F....F..F................... [ 46%]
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
................................................F....................... [ 50%]
....................FFF.F..F.F.......................................... [ 50%]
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
.........................................ssss........................... [ 56%]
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
...............................................................F........ [ 58%]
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
.............................................................F.....F.... [ 62%]
.F.......F....F........F.......................................FFF.F.... [ 62%]
................F..F.................................................... [ 62%]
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
....................................F................................... [ 64%]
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
........................................................................ [ 69%]
..........................s............................................. [ 70%]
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
................................s....................................... [ 75%]
..........................................FF..F......................... [ 76%]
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
...........s..........s..s...s.....s.................................... [ 77%]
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
..........................s............................................. [ 94%]
.............................ss......................................... [ 94%]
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
......................................................................F. [ 95%]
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
........................................................................ [ 99%]
...............................................s........................ [ 99%]
......                                                                   [100%]

═══════════════════════════════ inline-snapshot ════════════════════════════════
INFO: inline-snapshot was disabled because you used xdist. This means that tests
with snapshots will continue to run, but snapshot(x) will only return x and 
inline-snapshot will not be able to fix snapshots or generate reports.


=================================== FAILURES ===================================
____________ test_a_queue_edited_while_parked_comes_back_as_it_was _____________
[gw11] linux -- Python 3.14.7 /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/bin/python

tmp_path = PosixPath('/var/tmp/sase-75285096/pytest-of-bryan/pytest-1/popen-gw11/test_a_queue_edited_while_park0')

    def test_a_queue_edited_while_parked_comes_back_as_it_was(tmp_path: Path) -> None:
        running = artifact(tmp_path, "20270115070000", 100)
        waiter = artifact(
            tmp_path, TIMESTAMP, 101, wait_completed_at="2027-01-15T08:00:00+00:00"
        )
    
        def poll() -> tuple[str | None, bool]:
            """Ask for a slot with what the prompt said when the agent launched."""
            return run_agent_wait_slots._try_claim_runner_slot(
                artifacts_dir=str(waiter),
                cl_name="work",
                timestamp=TIMESTAMP,
                directive_threshold=1,
                directive_priority=2,
                directive_queue_weight=1.0,
                claim=lambda: "unexpected",
            )
    
        with (
            patch.object(
                run_agent_wait_slots,
                "_scan_runner_slot_records",
                side_effect=lambda: [record(running, started=True), record(waiter)],
            ),
            patch.object(run_agent_wait_slots, "is_process_alive", return_value=True),
            patch.object(run_agent_wait_slots, "get_max_running_agents", return_value=1),
            patch.object(
                run_agent_wait_markers, "update_agent_artifact_index_for_marker_mutation"
            ),
            patch("sase.axe.run_agent_wait.mark_lifecycle_phase"),
            patch.dict("os.environ", {"SASE_HOME": str(tmp_path / ".sase")}),
        ):
            assert poll() == (None, True)
            parked = json.loads((waiter / "waiting.json").read_text())
            persist_agent_directive_update(
                AgentDirectivePersistenceSpec(
                    artifacts_dir=waiter,
                    waiting_marker=WaitingMarkerPatch(
                        update_wait_runners=True,
                        queue_capacity_multiplier=1.5,
                        update_wait_priority=True,
                        wait_priority=7,
                        update_queue_weight=True,
                        queue_weight=0.75,
                        queue_weight_explicit=True,
                    ),
                )
            )
            assert not wait_for_dependencies(
                ["dep"], str(waiter), "work", TIMESTAMP, {"pid": 102}, duration=300
            )
>           assert poll() == (None, False)
E           AssertionError: assert ('unexpected', False) == (None, False)
E             
E             At index 0 diff: 'unexpected' != None
E             Use -v to get more diff

tests/test_run_agent_wait_resume.py:595: AssertionError
----------------------------- Captured stdout call -----------------------------
Dependency wait already completed, proceeding without waiting
___________ test_multiplier_waiter_projects_resolved_admission_limit ___________
[gw11] linux -- Python 3.14.7 /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/bin/python

    def test_multiplier_waiter_projects_resolved_admission_limit() -> None:
        """A multiplier survives the scan projection into the live waiter view."""
        record = _record(
            "/multiplier",
            requested_at="2026-09-25T12:00:00Z",
            queue_weight=0.25,
            queue_weight_explicit=True,
        )
        assert record.waiting is not None
        record = replace(
            record,
            waiting=replace(record.waiting, queue_capacity_multiplier=1.5),
        )
    
        snapshot = runner_capacity_snapshot([record], _always_live, effective_limit=5.0)
        (waiter,) = live_runner_slot_waiters([record], _always_live, effective_limit=5.0)
    
        assert snapshot["waiters"][0]["queue_capacity_multiplier"] == 1.5
>       assert snapshot["waiters"][0]["admission_limit"] == 7.5
E       assert 8.0 == 7.5

tests/test_runner_slots.py:97: AssertionError
_____ test_fraction_waiter_tracks_live_limit_without_rewriting_the_budget ______
[gw11] linux -- Python 3.14.7 /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/bin/python

    def test_fraction_waiter_tracks_live_limit_without_rewriting_the_budget() -> None:
        busy = _record(
            "/busy", run_started=True, queue_weight=12.0, queue_weight_explicit=True
        )
        waiter = _record("/scaled", requested_at="2026-12-30T12:00:00Z")
        assert waiter.waiting is not None
        marker = replace(waiter.waiting, queue_capacity_multiplier=0.625)
        records = [busy, replace(waiter, waiting=marker)]
        for limit, budget, eligible in [(20, 12.5, False), (32, 20.0, True)]:
            snapshot = runner_capacity_snapshot(
                records, _always_live, effective_limit=limit
            )
            (scaled,) = snapshot["waiters"]
            assert snapshot["occupied_capacity"] == 12.0
            assert (
                scaled["queue_capacity_multiplier"]
                == marker.queue_capacity_multiplier
                == 0.625
            )
>           assert scaled["admission_limit"] == budget
E           assert 13.0 == 12.5

tests/test_runner_slots.py:122: AssertionError
___________________ test_agent_row_renders_multiplier_badge ____________________
[gw3] linux -- Python 3.14.7 /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/bin/python

    def test_agent_row_renders_multiplier_badge() -> None:
        text = Text()
        assert append_agent_queue_badges(text, _multiplier_agent()) is True
>       assert "c7.5*" in text.plain
E       AssertionError: assert 'c7.5*' in ' c8*'
E        +  where ' c8*' = <text ' c8*' [Span(1, 2, 'dim'), Span(2, 4, '#FFD700')] ''>.plain

tests/ace/tui/widgets/test_queue_capacity_multiplier_display.py:97: AssertionError
___________________ test_queued_row_renders_multiplier_badge ___________________
[gw3] linux -- Python 3.14.7 /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/bin/python

    def test_queued_row_renders_multiplier_badge() -> None:
        left, _, _ = format_agent_option(
            _multiplier_agent(
                runner_slot_queue_position=2,
                runner_slot_queue_size=3,
            ),
            0,
            is_selected=False,
        )
    
>       assert "c7.5* (QUEUED #2/3)" in left.plain
E       AssertionError: assert 'c7.5* (QUEUED #2/3)' in '[agent] test_cl c8* (QUEUED #2/3) alpha'
E        +  where '[agent] test_cl c8* (QUEUED #2/3) alpha' = <text '[agent] test_cl c8* (QUEUED #2/3) alpha' [Span(0, 8, 'bold #87AFFF'), Span(8, 15, '#00D7AF'), Span(16, 17, 'dim...9, 21, 'dim'), Span(21, 27, 'bold #5F87FF'), Span(27, 32, '#5F87FF'), Span(32, 33, 'dim'), Span(34, 39, '#FFD700')] ''>.plain

tests/ace/tui/widgets/test_queue_capacity_multiplier_display.py:137: AssertionError
________ test_detail_header_shows_multiplier_budget_and_resolved_units _________
[gw3] linux -- Python 3.14.7 /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/bin/python

    def test_detail_header_shows_multiplier_budget_and_resolved_units() -> None:
        header, _ = build_header_text(_multiplier_agent(), cheap=True)
    
>       assert "own limit 7.5* = 1.5x of the machine limit 5\n" in header.plain
E       AssertionError: assert 'own limit 7.5* = 1.5x of the machine limit 5\n' in 'AGENT TURN\nName: alpha\nQueue: in line, place not known yet · 159d16h28m in queue\n       own limit 8* = 1.5x of the...t 5\nPatch: test_cl\nTimestamps: WAIT  | 2024-01-01 14:23:45\n\n──────────────────────────────────────────────────\n\n'
E        +  where 'AGENT TURN\nName: alpha\nQueue: in line, place not known yet · 159d16h28m in queue\n       own limit 8* = 1.5x of the...t 5\nPatch: test_cl\nTimestamps: WAIT  | 2024-01-01 14:23:45\n\n──────────────────────────────────────────────────\n\n' = <sase.ace.tui.widgets.prompt_panel._agent_display_header_renderable.AgentHeaderRenderable object at 0x7fa9f0bf8180>.plain

tests/ace/tui/widgets/test_queue_capacity_multiplier_display.py:143: AssertionError
__________________ test_queue_ladder_entry_badges_multiplier ___________________
[gw3] linux -- Python 3.14.7 /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/bin/python

    def test_queue_ladder_entry_badges_multiplier() -> None:
        entry = RunnerQueueEntry(
            identity=(AgentType.RUNNING, "alpha", "alpha"),
            presented_name="alpha",
            threshold=None,
            wait_runners_explicit=True,
            capacity_multiplier=1.5,
            priority=10,
            slot_requested_at="2026-07-25T12:00:00Z",
            status="QUEUED",
        )
    
>       assert _queue_entry_capacity_badge_width(entry, 5.0) == len("c7.5*")
E       AssertionError: assert 3 == 5
E        +  where 3 = _queue_entry_capacity_badge_width(RunnerQueueEntry(identity=(<AgentType.RUNNING: 'run'>, 'alpha', 'alpha'), presented_name='alpha', threshold=None, wait...None, eligible=False, blockers=(), parked=False, capacity_multiplier=1.5, capacity_shortfall=None, queue_position=None), 5.0)
E        +  and   5 = len('c7.5*')

tests/ace/tui/widgets/test_queue_capacity_multiplier_display.py:158: AssertionError
_______________ test_loaded_multiplier_renders_badge_and_header ________________
[gw3] linux -- Python 3.14.7 /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/bin/python

    def test_loaded_multiplier_renders_badge_and_header() -> None:
        agent = _loaded_multiplier_agent()
    
        text = Text()
        assert append_agent_queue_badges(text, agent) is True
>       assert "c7.5*" in text.plain
E       AssertionError: assert 'c7.5*' in ' c8*'
E        +  where ' c8*' = <text ' c8*' [Span(1, 2, 'dim'), Span(2, 4, '#FFD700')] ''>.plain

tests/ace/tui/widgets/test_queue_capacity_multiplier_display.py:298: AssertionError
______________ test_queue_ladder_entry_badges_implicit_multiplier ______________
[gw3] linux -- Python 3.14.7 /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/bin/python

    def test_queue_ladder_entry_badges_implicit_multiplier() -> None:
        entry = RunnerQueueEntry(
            identity=(AgentType.RUNNING, "alpha", "alpha"),
            presented_name="alpha",
            threshold=None,
            wait_runners_explicit=False,
            capacity_multiplier=1.5,
            priority=10,
            slot_requested_at="2026-07-25T12:00:00Z",
            status="QUEUED",
        )
    
>       assert _queue_entry_capacity_badge_width(entry, 5.0) == len("c7.5*")
E       AssertionError: assert 3 == 5
E        +  where 3 = _queue_entry_capacity_badge_width(RunnerQueueEntry(identity=(<AgentType.RUNNING: 'run'>, 'alpha', 'alpha'), presented_name='alpha', threshold=None, wait...None, eligible=False, blockers=(), parked=False, capacity_multiplier=1.5, capacity_shortfall=None, queue_position=None), 5.0)
E        +  and   5 = len('c7.5*')

tests/ace/tui/widgets/test_queue_capacity_multiplier_display.py:324: AssertionError
_________________ test_waiting_digests_show_loaded_multiplier __________________
[gw3] linux -- Python 3.14.7 /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/bin/python

    def test_waiting_digests_show_loaded_multiplier() -> None:
        from sase.ace.tui.models._agent_clan_sections import build_agent_member_digest
        from sase.ace.tui.widgets.prompt_panel._member_roster_digest import (
            agent_roster_digest,
        )
    
        agent = _loaded_multiplier_agent()
        clan_digest = build_agent_member_digest(
            agent, label=".alpha", agent_session_depth=0
        )
>       assert "c7.5*" in clan_digest.waiting
E       AssertionError: assert 'c7.5*' in ('c8*',)
E        +  where ('c8*',) = ClanMemberDigest(identity=(<AgentType.RUNNING: 'run'>, 'test_cl', None), label='.alpha', status='QUEUED', model=None, ...e_num=None, start_time=datetime.datetime(2024, 1, 1, 14, 23, 45), run_start_time=None, stop_time=None, attempt_count=0).waiting

tests/ace/tui/widgets/test_queue_capacity_multiplier_display.py:349: AssertionError
_ test_badge_stars_the_units_in_the_colour_of_the_number[0.6-32.0-c19.2*-#87AFD7] _
[gw3] linux -- Python 3.14.7 /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/bin/python

multiplier = 0.6, limit = 32.0, plain = 'c19.2*', number_style = '#87AFD7'

    @pytest.mark.parametrize(
        ("multiplier", "limit", "plain", "number_style"),
        [
            (0.75, 32.0, "c24*", QUEUE_CAPACITY_BADGE_NUMBER_STYLE),
            (0.6, 32.0, "c19.2*", QUEUE_CAPACITY_BADGE_NUMBER_STYLE),
            (0.625, 32.0, "c20*", QUEUE_CAPACITY_BADGE_NUMBER_STYLE),
            # Rust rounds to hundredths, and the row adds no rounding of its own.
            (1 / 3, 32.0, "c10.67*", QUEUE_CAPACITY_BADGE_NUMBER_STYLE),
            (0.1, 32.0, "c3.2*", QUEUE_CAPACITY_BADGE_NUMBER_STYLE),
            (33 / 32, 32.0, "c33*", _OVER_LIMIT),
            (1.15, 3.0, "c3.45*", _OVER_LIMIT),
            (1.5, 32.0, "c48*", _OVER_LIMIT),
        ],
    )
    def test_badge_stars_the_units_in_the_colour_of_the_number(
        multiplier: float, limit: float, plain: str, number_style: str
    ) -> None:
        badge = agent_queue_budget_badge(
            _multiplier_agent(
                queue_capacity_multiplier=multiplier, runner_effective_limit=limit
            )
        )
        assert badge is not None
>       assert badge.plain == plain
E       AssertionError: assert 'c20*' == 'c19.2*'
E         
E         - c19.2*
E         + c20*

tests/ace/tui/widgets/test_queue_capacity_multiplier_display.py:457: AssertionError
_ test_badge_stars_the_units_in_the_colour_of_the_number[0.3333333333333333-32.0-c10.67*-#87AFD7] _
[gw3] linux -- Python 3.14.7 /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/bin/python

multiplier = 0.3333333333333333, limit = 32.0, plain = 'c10.67*'
number_style = '#87AFD7'

    @pytest.mark.parametrize(
        ("multiplier", "limit", "plain", "number_style"),
        [
            (0.75, 32.0, "c24*", QUEUE_CAPACITY_BADGE_NUMBER_STYLE),
            (0.6, 32.0, "c19.2*", QUEUE_CAPACITY_BADGE_NUMBER_STYLE),
            (0.625, 32.0, "c20*", QUEUE_CAPACITY_BADGE_NUMBER_STYLE),
            # Rust rounds to hundredths, and the row adds no rounding of its own.
            (1 / 3, 32.0, "c10.67*", QUEUE_CAPACITY_BADGE_NUMBER_STYLE),
            (0.1, 32.0, "c3.2*", QUEUE_CAPACITY_BADGE_NUMBER_STYLE),
            (33 / 32, 32.0, "c33*", _OVER_LIMIT),
            (1.15, 3.0, "c3.45*", _OVER_LIMIT),
            (1.5, 32.0, "c48*", _OVER_LIMIT),
        ],
    )
    def test_badge_stars_the_units_in_the_colour_of_the_number(
        multiplier: float, limit: float, plain: str, number_style: str
    ) -> None:
        badge = agent_queue_budget_badge(
            _multiplier_agent(
                queue_capacity_multiplier=multiplier, runner_effective_limit=limit
            )
        )
        assert badge is not None
>       assert badge.plain == plain
E       AssertionError: assert 'c11*' == 'c10.67*'
E         
E         - c10.67*
E         + c11*

tests/ace/tui/widgets/test_queue_capacity_multiplier_display.py:457: AssertionError
_ test_badge_stars_the_units_in_the_colour_of_the_number[0.1-32.0-c3.2*-#87AFD7] _
[gw3] linux -- Python 3.14.7 /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/bin/python

multiplier = 0.1, limit = 32.0, plain = 'c3.2*', number_style = '#87AFD7'

    @pytest.mark.parametrize(
        ("multiplier", "limit", "plain", "number_style"),
        [
            (0.75, 32.0, "c24*", QUEUE_CAPACITY_BADGE_NUMBER_STYLE),
            (0.6, 32.0, "c19.2*", QUEUE_CAPACITY_BADGE_NUMBER_STYLE),
            (0.625, 32.0, "c20*", QUEUE_CAPACITY_BADGE_NUMBER_STYLE),
            # Rust rounds to hundredths, and the row adds no rounding of its own.
            (1 / 3, 32.0, "c10.67*", QUEUE_CAPACITY_BADGE_NUMBER_STYLE),
            (0.1, 32.0, "c3.2*", QUEUE_CAPACITY_BADGE_NUMBER_STYLE),
            (33 / 32, 32.0, "c33*", _OVER_LIMIT),
            (1.15, 3.0, "c3.45*", _OVER_LIMIT),
            (1.5, 32.0, "c48*", _OVER_LIMIT),
        ],
    )
    def test_badge_stars_the_units_in_the_colour_of_the_number(
        multiplier: float, limit: float, plain: str, number_style: str
    ) -> None:
        badge = agent_queue_budget_badge(
            _multiplier_agent(
                queue_capacity_multiplier=multiplier, runner_effective_limit=limit
            )
        )
        assert badge is not None
>       assert badge.plain == plain
E       AssertionError: assert 'c4*' == 'c3.2*'
E         
E         - c3.2*
E         + c4*

tests/ace/tui/widgets/test_queue_capacity_multiplier_display.py:457: AssertionError
_ test_badge_stars_the_units_in_the_colour_of_the_number[1.15-3.0-c3.45*-#FFD700] _
[gw3] linux -- Python 3.14.7 /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/bin/python

multiplier = 1.15, limit = 3.0, plain = 'c3.45*', number_style = '#FFD700'

    @pytest.mark.parametrize(
        ("multiplier", "limit", "plain", "number_style"),
        [
            (0.75, 32.0, "c24*", QUEUE_CAPACITY_BADGE_NUMBER_STYLE),
            (0.6, 32.0, "c19.2*", QUEUE_CAPACITY_BADGE_NUMBER_STYLE),
            (0.625, 32.0, "c20*", QUEUE_CAPACITY_BADGE_NUMBER_STYLE),
            # Rust rounds to hundredths, and the row adds no rounding of its own.
            (1 / 3, 32.0, "c10.67*", QUEUE_CAPACITY_BADGE_NUMBER_STYLE),
            (0.1, 32.0, "c3.2*", QUEUE_CAPACITY_BADGE_NUMBER_STYLE),
            (33 / 32, 32.0, "c33*", _OVER_LIMIT),
            (1.15, 3.0, "c3.45*", _OVER_LIMIT),
            (1.5, 32.0, "c48*", _OVER_LIMIT),
        ],
    )
    def test_badge_stars_the_units_in_the_colour_of_the_number(
        multiplier: float, limit: float, plain: str, number_style: str
    ) -> None:
        badge = agent_queue_budget_badge(
            _multiplier_agent(
                queue_capacity_multiplier=multiplier, runner_effective_limit=limit
            )
        )
        assert badge is not None
>       assert badge.plain == plain
E       AssertionError: assert 'c4*' == 'c3.45*'
E         
E         - c3.45*
E         + c4*

tests/ace/tui/widgets/test_queue_capacity_multiplier_display.py:457: AssertionError
_ test_header_converts_and_joins_multiplier_waiters[32.0-specs2-3 queued (1 c20, 2 c19)-3 queued (3 c*)] _
[gw3] linux -- Python 3.14.7 /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/bin/python

limit = 32.0
specs = ({'queue_capacity': 20, 'queue_capacity_explicit': True}, {'queue_capacity_multiplier': 0.6, 'queue_capacity_explicit': True}, {'queue_capacity': 19, 'queue_capacity_explicit': True})
full = '3 queued (1 c20, 2 c19)', folded = '3 queued (3 c*)'

    @pytest.mark.parametrize(
        ("limit", "specs", "full", "folded"),
        [
            (32.0, ({}, {}, _mul_waiter(1.0)), "3 queued (3 c32)", "3 queued (3 c32)"),
            (
                32.0,
                (_mul_waiter(0.5), _int_waiter(16)),
                "2 queued (2 c16)",
                "2 queued (2 c16)",
            ),
            (
                32.0,
                (_int_waiter(20), _mul_waiter(0.6), _int_waiter(19)),
                "3 queued (1 c20, 2 c19)",
                "3 queued (3 c*)",
            ),
            (
                20.0,
                (_mul_waiter(0.6), _mul_waiter(0.6), _int_waiter(3)),
                "3 queued (2 c12, 1 c3)",
                "3 queued (3 c*)",
            ),
            (
                8.0,
                ({}, _mul_waiter(1.5), _int_waiter(12)),
                "3 queued (1 c8, 2 c12)",
                "3 queued (1 c8, 2 c12)",
            ),
            (8.0, (_mul_waiter(0.1), _int_waiter(1)), "2 queued (2 c1)", "2 queued (2 c1)"),
            (
                8.0,
                (
                    _int_waiter(6),
                    _int_waiter(5),
                    _mul_waiter(0.6),
                    _mul_waiter(0.5),
                    _int_waiter(3),
                ),
                "5 queued (1 c6, 1 c5, 2 c4, 1 c3)",
                "5 queued (5 c*)",
            ),
            (
                0.0,
                (_mul_waiter(0.6), _int_waiter(3)),
                "2 queued (1 c3, 1 c?)",
                "2 queued (2 c*)",
            ),
            (
                32.0,
                (
                    {},
                    {},
                    _mul_waiter(1.0),
                    _mul_waiter(0.6),
                    _mul_waiter(0.5),
                    _int_waiter(16),
                ),
                "6 queued (3 c32, 1 c19, 2 c16)",
                "6 queued (3 c32, 3 c*)",
            ),
        ],
    )
    def test_header_converts_and_joins_multiplier_waiters(
        limit: float,
        specs: tuple[dict[str, Any], ...],
        full: str,
        folded: str,
    ) -> None:
        waiters = _snapshot_waiters(*specs, limit=limit)
        lanes = capacity_queue_lanes(waiters, effective_limit=limit)
        panel = _panel(len(waiters), *lanes)
        full_text = collect_rich_text(panel)
>       assert full_text.plain.startswith(f"5 [2 running · {full}]")
E       AssertionError: assert False
E        +  where False = <built-in method startswith of str object at 0x7fa9bbc536c0>('5 [2 running · 3 queued (1 c20, 2 c19)]')
E        +    where <built-in method startswith of str object at 0x7fa9bbc536c0> = '5 [2 running · 3 queued (2 c20, 1 c19)] · group: by project (o) · refresh: 5s (r)'.startswith
E        +      where '5 [2 running · 3 queued (2 c20, 1 c19)] · group: by project (o) · refresh: 5s (r)' = <text '5 [2 running · 3 queued (2 c20, 1 c19)] · group: by project (o) · refresh: 5s (r)' [Span(0, 1, 'bold #FFFFFF'),..., Span(59, 63, 'dim'), Span(63, 66, 'dim'), Span(66, 75, 'dim'), Span(75, 77, 'bold #FFD700'), Span(77, 81, 'dim')] ''>.plain

tests/ace/tui/widgets/test_queue_lanes.py:415: AssertionError
_ test_header_converts_and_joins_multiplier_waiters[8.0-specs6-5 queued (1 c6, 1 c5, 2 c4, 1 c3)-5 queued (5 c*)] _
[gw3] linux -- Python 3.14.7 /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/bin/python

limit = 8.0
specs = ({'queue_capacity': 6, 'queue_capacity_explicit': True}, {'queue_capacity': 5, 'queue_capacity_explicit': True}, {'que...ue_capacity_multiplier': 0.5, 'queue_capacity_explicit': True}, {'queue_capacity': 3, 'queue_capacity_explicit': True})
full = '5 queued (1 c6, 1 c5, 2 c4, 1 c3)', folded = '5 queued (5 c*)'

    @pytest.mark.parametrize(
        ("limit", "specs", "full", "folded"),
        [
            (32.0, ({}, {}, _mul_waiter(1.0)), "3 queued (3 c32)", "3 queued (3 c32)"),
            (
                32.0,
                (_mul_waiter(0.5), _int_waiter(16)),
                "2 queued (2 c16)",
                "2 queued (2 c16)",
            ),
            (
                32.0,
                (_int_waiter(20), _mul_waiter(0.6), _int_waiter(19)),
                "3 queued (1 c20, 2 c19)",
                "3 queued (3 c*)",
            ),
            (
                20.0,
                (_mul_waiter(0.6), _mul_waiter(0.6), _int_waiter(3)),
                "3 queued (2 c12, 1 c3)",
                "3 queued (3 c*)",
            ),
            (
                8.0,
                ({}, _mul_waiter(1.5), _int_waiter(12)),
                "3 queued (1 c8, 2 c12)",
                "3 queued (1 c8, 2 c12)",
            ),
            (8.0, (_mul_waiter(0.1), _int_waiter(1)), "2 queued (2 c1)", "2 queued (2 c1)"),
            (
                8.0,
                (
                    _int_waiter(6),
                    _int_waiter(5),
                    _mul_waiter(0.6),
                    _mul_waiter(0.5),
                    _int_waiter(3),
                ),
                "5 queued (1 c6, 1 c5, 2 c4, 1 c3)",
                "5 queued (5 c*)",
            ),
            (
                0.0,
                (_mul_waiter(0.6), _int_waiter(3)),
                "2 queued (1 c3, 1 c?)",
                "2 queued (2 c*)",
            ),
            (
                32.0,
                (
                    {},
                    {},
                    _mul_waiter(1.0),
                    _mul_waiter(0.6),
                    _mul_waiter(0.5),
                    _int_waiter(16),
                ),
                "6 queued (3 c32, 1 c19, 2 c16)",
                "6 queued (3 c32, 3 c*)",
            ),
        ],
    )
    def test_header_converts_and_joins_multiplier_waiters(
        limit: float,
        specs: tuple[dict[str, Any], ...],
        full: str,
        folded: str,
    ) -> None:
        waiters = _snapshot_waiters(*specs, limit=limit)
        lanes = capacity_queue_lanes(waiters, effective_limit=limit)
        panel = _panel(len(waiters), *lanes)
        full_text = collect_rich_text(panel)
>       assert full_text.plain.startswith(f"5 [2 running · {full}]")
E       AssertionError: assert False
E        +  where False = <built-in method startswith of str object at 0x7fa997a7ccb0>('5 [2 running · 5 queued (1 c6, 1 c5, 2 c4, 1 c3)]')
E        +    where <built-in method startswith of str object at 0x7fa997a7ccb0> = '5 [2 running · 5 queued (1 c6, 2 c5, 1 c4, 1 c3)] · group: by project (o) · refresh: 5s (r)'.startswith
E        +      where '5 [2 running · 5 queued (1 c6, 2 c5, 1 c4, 1 c3)] · group: by project (o) · refresh: 5s (r)' = <text '5 [2 running · 5 queued (1 c6, 2 c5, 1 c4, 1 c3)] · group: by project (o) · refresh: 5s (r)' [Span(0, 1, 'bold ..., Span(69, 73, 'dim'), Span(73, 76, 'dim'), Span(76, 85, 'dim'), Span(85, 87, 'bold #FFD700'), Span(87, 91, 'dim')] ''>.plain

tests/ace/tui/widgets/test_queue_lanes.py:415: AssertionError
_ test_header_converts_and_joins_multiplier_waiters[32.0-specs8-6 queued (3 c32, 1 c19, 2 c16)-6 queued (3 c32, 3 c*)] _
[gw3] linux -- Python 3.14.7 /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/bin/python

limit = 32.0
specs = ({}, {}, {'queue_capacity_multiplier': 1.0, 'queue_capacity_explicit': True}, {'queue_capacity_multiplier': 0.6, 'queu...e_capacity_multiplier': 0.5, 'queue_capacity_explicit': True}, {'queue_capacity': 16, 'queue_capacity_explicit': True})
full = '6 queued (3 c32, 1 c19, 2 c16)', folded = '6 queued (3 c32, 3 c*)'

    @pytest.mark.parametrize(
        ("limit", "specs", "full", "folded"),
        [
            (32.0, ({}, {}, _mul_waiter(1.0)), "3 queued (3 c32)", "3 queued (3 c32)"),
            (
                32.0,
                (_mul_waiter(0.5), _int_waiter(16)),
                "2 queued (2 c16)",
                "2 queued (2 c16)",
            ),
            (
                32.0,
                (_int_waiter(20), _mul_waiter(0.6), _int_waiter(19)),
                "3 queued (1 c20, 2 c19)",
                "3 queued (3 c*)",
            ),
            (
                20.0,
                (_mul_waiter(0.6), _mul_waiter(0.6), _int_waiter(3)),
                "3 queued (2 c12, 1 c3)",
                "3 queued (3 c*)",
            ),
            (
                8.0,
                ({}, _mul_waiter(1.5), _int_waiter(12)),
                "3 queued (1 c8, 2 c12)",
                "3 queued (1 c8, 2 c12)",
            ),
            (8.0, (_mul_waiter(0.1), _int_waiter(1)), "2 queued (2 c1)", "2 queued (2 c1)"),
            (
                8.0,
                (
                    _int_waiter(6),
                    _int_waiter(5),
                    _mul_waiter(0.6),
                    _mul_waiter(0.5),
                    _int_waiter(3),
                ),
                "5 queued (1 c6, 1 c5, 2 c4, 1 c3)",
                "5 queued (5 c*)",
            ),
            (
                0.0,
                (_mul_waiter(0.6), _int_waiter(3)),
                "2 queued (1 c3, 1 c?)",
                "2 queued (2 c*)",
            ),
            (
                32.0,
                (
                    {},
                    {},
                    _mul_waiter(1.0),
                    _mul_waiter(0.6),
                    _mul_waiter(0.5),
                    _int_waiter(16),
                ),
                "6 queued (3 c32, 1 c19, 2 c16)",
                "6 queued (3 c32, 3 c*)",
            ),
        ],
    )
    def test_header_converts_and_joins_multiplier_waiters(
        limit: float,
        specs: tuple[dict[str, Any], ...],
        full: str,
        folded: str,
    ) -> None:
        waiters = _snapshot_waiters(*specs, limit=limit)
        lanes = capacity_queue_lanes(waiters, effective_limit=limit)
        panel = _panel(len(waiters), *lanes)
        full_text = collect_rich_text(panel)
>       assert full_text.plain.startswith(f"5 [2 running · {full}]")
E       AssertionError: assert False
E        +  where False = <built-in method startswith of str object at 0x7fa997a7d4d0>('5 [2 running · 6 queued (3 c32, 1 c19, 2 c16)]')
E        +    where <built-in method startswith of str object at 0x7fa997a7d4d0> = '5 [2 running · 6 queued (3 c32, 1 c20, 2 c16)] · group: by project (o) · refresh: 5s (r)'.startswith
E        +      where '5 [2 running · 6 queued (3 c32, 1 c20, 2 c16)] · group: by project (o) · refresh: 5s (r)' = <text '5 [2 running · 6 queued (3 c32, 1 c20, 2 c16)] · group: by project (o) · refresh: 5s (r)' [Span(0, 1, 'bold #FF..., Span(66, 70, 'dim'), Span(70, 73, 'dim'), Span(73, 82, 'dim'), Span(82, 84, 'bold #FFD700'), Span(84, 88, 'dim')] ''>.plain

tests/ace/tui/widgets/test_queue_lanes.py:415: AssertionError
____________ test_header_gold_follows_displayed_whole_units[False] _____________
[gw3] linux -- Python 3.14.7 /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/bin/python

with_default = False

    @pytest.mark.parametrize("with_default", [False, True])
    def test_header_gold_follows_displayed_whole_units(with_default: bool) -> None:
        base = ({},) if with_default else ()
        over_waiters = _snapshot_waiters(*base, _mul_waiter(1.5), limit=8.0)
        over_lanes = capacity_queue_lanes(over_waiters, effective_limit=8.0)
        over_text = collect_rich_text(_panel(len(over_waiters), *over_lanes))
        assert _header_pair_style(over_text, "c12") == QUEUE_CAPACITY_BADGE_OVER_LIMIT_STYLE
        if with_default:
            assert _header_pair_style(over_text, "c8") == QUEUE_CAPACITY_BADGE_NUMBER_STYLE
    
        floored_waiters = _snapshot_waiters(*base, _mul_waiter(1.05), limit=8.0)
        floored_lanes = capacity_queue_lanes(floored_waiters, effective_limit=8.0)
        floored_text = collect_rich_text(_panel(len(floored_waiters), *floored_lanes))
        expected_count = 2 if with_default else 1
>       assert floored_text.plain.startswith(
            f"5 [2 running · {expected_count} queued ({expected_count} c8)]"
        )
E       AssertionError: assert False
E        +  where False = <built-in method startswith of str object at 0x7fa997abc4b0>('5 [2 running · 1 queued (1 c8)]')
E        +    where <built-in method startswith of str object at 0x7fa997abc4b0> = '5 [2 running · 1 queued (1 c9)] · group: by project (o) · refresh: 5s (r)'.startswith
E        +      where '5 [2 running · 1 queued (1 c9)] · group: by project (o) · refresh: 5s (r)' = <text '5 [2 running · 1 queued (1 c9)] · group: by project (o) · refresh: 5s (r)' [Span(0, 1, 'bold #FFFFFF'), Span(1,..., Span(51, 55, 'dim'), Span(55, 58, 'dim'), Span(58, 67, 'dim'), Span(67, 69, 'bold #FFD700'), Span(69, 73, 'dim')] ''>.plain

tests/ace/tui/widgets/test_queue_lanes.py:462: AssertionError
_____________ test_header_gold_follows_displayed_whole_units[True] _____________
[gw3] linux -- Python 3.14.7 /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/bin/python

with_default = True

    @pytest.mark.parametrize("with_default", [False, True])
    def test_header_gold_follows_displayed_whole_units(with_default: bool) -> None:
        base = ({},) if with_default else ()
        over_waiters = _snapshot_waiters(*base, _mul_waiter(1.5), limit=8.0)
        over_lanes = capacity_queue_lanes(over_waiters, effective_limit=8.0)
        over_text = collect_rich_text(_panel(len(over_waiters), *over_lanes))
        assert _header_pair_style(over_text, "c12") == QUEUE_CAPACITY_BADGE_OVER_LIMIT_STYLE
        if with_default:
            assert _header_pair_style(over_text, "c8") == QUEUE_CAPACITY_BADGE_NUMBER_STYLE
    
        floored_waiters = _snapshot_waiters(*base, _mul_waiter(1.05), limit=8.0)
        floored_lanes = capacity_queue_lanes(floored_waiters, effective_limit=8.0)
        floored_text = collect_rich_text(_panel(len(floored_waiters), *floored_lanes))
        expected_count = 2 if with_default else 1
>       assert floored_text.plain.startswith(
            f"5 [2 running · {expected_count} queued ({expected_count} c8)]"
        )
E       AssertionError: assert False
E        +  where False = <built-in method startswith of str object at 0x7fa997abc660>('5 [2 running · 2 queued (2 c8)]')
E        +    where <built-in method startswith of str object at 0x7fa997abc660> = '5 [2 running · 2 queued (1 c8, 1 c9)] · group: by project (o) · refresh: 5s (r)'.startswith
E        +      where '5 [2 running · 2 queued (1 c8, 1 c9)] · group: by project (o) · refresh: 5s (r)' = <text '5 [2 running · 2 queued (1 c8, 1 c9)] · group: by project (o) · refresh: 5s (r)' [Span(0, 1, 'bold #FFFFFF'), S..., Span(57, 61, 'dim'), Span(61, 64, 'dim'), Span(64, 73, 'dim'), Span(73, 75, 'bold #FFD700'), Span(75, 79, 'dim')] ''>.plain

tests/ace/tui/widgets/test_queue_lanes.py:462: AssertionError
_ test_folded_star_turns_blue_when_floored_multiplier_no_longer_exceeds_limit __
[gw3] linux -- Python 3.14.7 /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/bin/python

    def test_folded_star_turns_blue_when_floored_multiplier_no_longer_exceeds_limit() -> (
        None
    ):
        waiters = _snapshot_waiters(_mul_waiter(1.05), _int_waiter(7), limit=8.0)
        lanes = capacity_queue_lanes(waiters, effective_limit=8.0)
        assert lanes[0].over_limit is True
        panel = _panel(len(waiters), *lanes)
        full_text = collect_rich_text(panel)
>       assert full_text.plain.startswith("5 [2 running · 2 queued (1 c8, 1 c7)]")
E       AssertionError: assert False
E        +  where False = <built-in method startswith of str object at 0x7fa99ed249c0>('5 [2 running · 2 queued (1 c8, 1 c7)]')
E        +    where <built-in method startswith of str object at 0x7fa99ed249c0> = '5 [2 running · 2 queued (1 c9, 1 c7)] · group: by project (o) · refresh: 5s (r)'.startswith
E        +      where '5 [2 running · 2 queued (1 c9, 1 c7)] · group: by project (o) · refresh: 5s (r)' = <text '5 [2 running · 2 queued (1 c9, 1 c7)] · group: by project (o) · refresh: 5s (r)' [Span(0, 1, 'bold #FFFFFF'), S..., Span(57, 61, 'dim'), Span(61, 64, 'dim'), Span(64, 73, 'dim'), Span(73, 75, 'bold #FFD700'), Span(75, 79, 'dim')] ''>.plain

tests/ace/tui/widgets/test_queue_lanes.py:476: AssertionError
________________ test_tui_app_import_stays_under_startup_budget ________________
[gw1] linux -- Python 3.14.7 /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/bin/python

request = <FixtureRequest for <Function test_tui_app_import_stays_under_startup_budget>>

    def test_tui_app_import_stays_under_startup_budget(
        request: pytest.FixtureRequest,
    ) -> None:
        """Importing the app should not pull known heavy deferred profile edges."""
    
        cache = _footprint_cache(request.config)
        last_elapsed = 0.0
        last_footprint = 0
        last_count = 0
        for _ in range(2):
>           measurement = _measure_tui_app_import(cache)
                          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

tests/ace/tui/test_app_import_budget.py:491: 
_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ 
tests/ace/tui/test_app_import_budget.py:315: in _measure_tui_app_import
    _assert_footprint_budget(measurement)
_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ 

measurement = ImportMeasurement(elapsed_seconds=2.244015817, module_count=3335, first_party_modules=('sase', 'sase._git_remote', 'sa...'sase.workspace_provider.registry': 5274, 'sase.workspace_provider.store': 8858, 'sase.workspace_provider.utils': 46}))
cap = 11366949

    def _assert_footprint_budget(
        measurement: footprint.ImportMeasurement,
        *,
        cap: int = _MAX_SASE_SOURCE_FOOTPRINT_BYTES,
    ) -> None:
>       assert measurement.footprint_bytes < cap, (
            f"TUI app import loads {measurement.footprint_bytes:,} normalized source "
            f"bytes from {measurement.first_party_count} sase.* modules against the "
            f"{cap:,} cap; attribute the growth with `tools/tui_import_closure --diff "
            f"$(git merge-base HEAD origin/master)` and defer the new edges"
        )
E       AssertionError: TUI app import loads 11,367,562 normalized source bytes from 2672 sase.* modules against the 11,366,949 cap; attribute the growth with `tools/tui_import_closure --diff $(git merge-base HEAD origin/master)` and defer the new edges
E       assert 11367562 < 11366949
E        +  where 11367562 = ImportMeasurement(elapsed_seconds=2.244015817, module_count=3335, first_party_modules=('sase', 'sase._git_remote', 'sa...'sase.workspace_provider.registry': 5274, 'sase.workspace_provider.store': 8858, 'sase.workspace_provider.utils': 46})).footprint_bytes

tests/ace/tui/test_app_import_budget.py:265: AssertionError
_ test_c_key_sets_and_submits_capacity[.6x-capacity1-0.6x (19.2 units now)-approve] _
[gw6] linux -- Python 3.14.7 /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/bin/python

choice = 'approve', text = '.6x', capacity = QueueCapacityMultiplier(value=0.6)
label = '0.6x (19.2 units now)'
monkeypatch = <_pytest.monkeypatch.MonkeyPatch object at 0x7f17254b81a0>

    @pytest.mark.parametrize("choice", ["approve", "tale", "epic", "legend"])
    @pytest.mark.parametrize(
        ("text", "capacity", "label"),
        [("3", 3, "3"), (".6x", QueueCapacityMultiplier(0.6), "0.6x (19.2 units now)")],
    )
    async def test_c_key_sets_and_submits_capacity(
        choice: Literal["approve", "tale", "epic", "legend"],
        text: str,
        capacity: QueueCapacity,
        label: str,
        monkeypatch: pytest.MonkeyPatch,
    ) -> None:
        monkeypatch.setattr("sase.config.core.get_max_running_agents", lambda: 32)
        results: list[ApproveOptionsResult | ApproveOptionsEditPrompt | None] = []
        async with ApproveOptionsApp().run_test() as pilot:
            modal = ApproveOptionsModal(choice=choice)
            await pilot.app.push_screen(modal, callback=results.append)
            await pilot.app.workers.wait_for_complete()
    
            await pilot.press("c")
            await pilot.pause()
            capacity_modal = pilot.app.screen
            assert isinstance(capacity_modal, _CapacityInputModal)
            input_widget = capacity_modal.query_one(
                "#approve-capacity-input",
                SingleLineVimTextArea,
            )
            input_widget.text = text
            input_widget.cursor_location = input_widget.document.end
    
            await pilot.press("enter")
            await pilot.pause()
    
            display = modal.query_one("#approval-capacity-display", Static)
>           assert str(display.render()) == label
E           AssertionError: assert '0.6x (20 units now)' == '0.6x (19.2 units now)'
E             
E             - 0.6x (19.2 units now)
E             ?       ---
E             + 0.6x (20 units now)
E             ?        +

tests/test_approve_options_modal_state.py:399: AssertionError
_ test_c_key_sets_and_submits_capacity[.6x-capacity1-0.6x (19.2 units now)-tale] _
[gw6] linux -- Python 3.14.7 /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/bin/python

choice = 'tale', text = '.6x', capacity = QueueCapacityMultiplier(value=0.6)
label = '0.6x (19.2 units now)'
monkeypatch = <_pytest.monkeypatch.MonkeyPatch object at 0x7f171b654360>

    @pytest.mark.parametrize("choice", ["approve", "tale", "epic", "legend"])
    @pytest.mark.parametrize(
        ("text", "capacity", "label"),
        [("3", 3, "3"), (".6x", QueueCapacityMultiplier(0.6), "0.6x (19.2 units now)")],
    )
    async def test_c_key_sets_and_submits_capacity(
        choice: Literal["approve", "tale", "epic", "legend"],
        text: str,
        capacity: QueueCapacity,
        label: str,
        monkeypatch: pytest.MonkeyPatch,
    ) -> None:
        monkeypatch.setattr("sase.config.core.get_max_running_agents", lambda: 32)
        results: list[ApproveOptionsResult | ApproveOptionsEditPrompt | None] = []
        async with ApproveOptionsApp().run_test() as pilot:
            modal = ApproveOptionsModal(choice=choice)
            await pilot.app.push_screen(modal, callback=results.append)
            await pilot.app.workers.wait_for_complete()
    
            await pilot.press("c")
            await pilot.pause()
            capacity_modal = pilot.app.screen
            assert isinstance(capacity_modal, _CapacityInputModal)
            input_widget = capacity_modal.query_one(
                "#approve-capacity-input",
                SingleLineVimTextArea,
            )
            input_widget.text = text
            input_widget.cursor_location = input_widget.document.end
    
            await pilot.press("enter")
            await pilot.pause()
    
            display = modal.query_one("#approval-capacity-display", Static)
>           assert str(display.render()) == label
E           AssertionError: assert '0.6x (20 units now)' == '0.6x (19.2 units now)'
E             
E             - 0.6x (19.2 units now)
E             ?       ---
E             + 0.6x (20 units now)
E             ?        +

tests/test_approve_options_modal_state.py:399: AssertionError
_ test_c_key_sets_and_submits_capacity[.6x-capacity1-0.6x (19.2 units now)-epic] _
[gw6] linux -- Python 3.14.7 /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/bin/python

choice = 'epic', text = '.6x', capacity = QueueCapacityMultiplier(value=0.6)
label = '0.6x (19.2 units now)'
monkeypatch = <_pytest.monkeypatch.MonkeyPatch object at 0x7f1769ac66d0>

    @pytest.mark.parametrize("choice", ["approve", "tale", "epic", "legend"])
    @pytest.mark.parametrize(
        ("text", "capacity", "label"),
        [("3", 3, "3"), (".6x", QueueCapacityMultiplier(0.6), "0.6x (19.2 units now)")],
    )
    async def test_c_key_sets_and_submits_capacity(
        choice: Literal["approve", "tale", "epic", "legend"],
        text: str,
        capacity: QueueCapacity,
        label: str,
        monkeypatch: pytest.MonkeyPatch,
    ) -> None:
        monkeypatch.setattr("sase.config.core.get_max_running_agents", lambda: 32)
        results: list[ApproveOptionsResult | ApproveOptionsEditPrompt | None] = []
        async with ApproveOptionsApp().run_test() as pilot:
            modal = ApproveOptionsModal(choice=choice)
            await pilot.app.push_screen(modal, callback=results.append)
            await pilot.app.workers.wait_for_complete()
    
            await pilot.press("c")
            await pilot.pause()
            capacity_modal = pilot.app.screen
            assert isinstance(capacity_modal, _CapacityInputModal)
            input_widget = capacity_modal.query_one(
                "#approve-capacity-input",
                SingleLineVimTextArea,
            )
            input_widget.text = text
            input_widget.cursor_location = input_widget.document.end
    
            await pilot.press("enter")
            await pilot.pause()
    
            display = modal.query_one("#approval-capacity-display", Static)
>           assert str(display.render()) == label
E           AssertionError: assert '0.6x (20 units now)' == '0.6x (19.2 units now)'
E             
E             - 0.6x (19.2 units now)
E             ?       ---
E             + 0.6x (20 units now)
E             ?        +

tests/test_approve_options_modal_state.py:399: AssertionError
_ test_c_key_sets_and_submits_capacity[.6x-capacity1-0.6x (19.2 units now)-legend] _
[gw6] linux -- Python 3.14.7 /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/bin/python

choice = 'legend', text = '.6x', capacity = QueueCapacityMultiplier(value=0.6)
label = '0.6x (19.2 units now)'
monkeypatch = <_pytest.monkeypatch.MonkeyPatch object at 0x7f1744f6c910>

    @pytest.mark.parametrize("choice", ["approve", "tale", "epic", "legend"])
    @pytest.mark.parametrize(
        ("text", "capacity", "label"),
        [("3", 3, "3"), (".6x", QueueCapacityMultiplier(0.6), "0.6x (19.2 units now)")],
    )
    async def test_c_key_sets_and_submits_capacity(
        choice: Literal["approve", "tale", "epic", "legend"],
        text: str,
        capacity: QueueCapacity,
        label: str,
        monkeypatch: pytest.MonkeyPatch,
    ) -> None:
        monkeypatch.setattr("sase.config.core.get_max_running_agents", lambda: 32)
        results: list[ApproveOptionsResult | ApproveOptionsEditPrompt | None] = []
        async with ApproveOptionsApp().run_test() as pilot:
            modal = ApproveOptionsModal(choice=choice)
            await pilot.app.push_screen(modal, callback=results.append)
            await pilot.app.workers.wait_for_complete()
    
            await pilot.press("c")
            await pilot.pause()
            capacity_modal = pilot.app.screen
            assert isinstance(capacity_modal, _CapacityInputModal)
            input_widget = capacity_modal.query_one(
                "#approve-capacity-input",
                SingleLineVimTextArea,
            )
            input_widget.text = text
            input_widget.cursor_location = input_widget.document.end
    
            await pilot.press("enter")
            await pilot.pause()
    
            display = modal.query_one("#approval-capacity-display", Static)
>           assert str(display.render()) == label
E           AssertionError: assert '0.6x (20 units now)' == '0.6x (19.2 units now)'
E             
E             - 0.6x (19.2 units now)
E             ?       ---
E             + 0.6x (20 units now)
E             ?        +

tests/test_approve_options_modal_state.py:399: AssertionError
_ test_the_admission_limit_resolves_and_lifts_an_authored_budget[None-1.5-1.0-5.0-7.5] _
[gw10] linux -- Python 3.14.7 /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/bin/python

capacity = None, multiplier = 1.5, weight = 1.0, limit = 5.0, expected = 7.5

    @pytest.mark.parametrize(
        ("capacity", "multiplier", "weight", "limit", "expected"),
        [
            (None, 1.5, 1.0, 5.0, 7.5),
            (None, 0.5, 4.0, 4.0, 4.0),
            (None, 1.5, 1.0, None, None),
            (1, None, 1.25, None, 1.25),
            (6, None, 4.0, 5.0, 6.0),
        ],
    )
    def test_the_admission_limit_resolves_and_lifts_an_authored_budget(
        capacity: int | None,
        multiplier: float | None,
        weight: float,
        limit: float | None,
        expected: float | None,
    ) -> None:
>       assert (
            queue_admission_limit(
                capacity=capacity,
                explicit=capacity is not None,
                multiplier=multiplier,
                weight=weight,
                effective_limit=limit,
            )
            == expected
        )
E       assert 8.0 == 7.5
E        +  where 8.0 = queue_admission_limit(capacity=None, explicit=None is not None, multiplier=1.5, weight=1.0, effective_limit=5.0)

tests/test_queue_directive.py:342: AssertionError
____ test_multiplier_units_are_the_rounded_product_or_unknown[0.6-32-19.2] _____
[gw10] linux -- Python 3.14.7 /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/bin/python

multiplier = 0.6, limit = 32, units = 19.2

    @pytest.mark.parametrize(
        ("multiplier", "limit", "units"),
        [
            (0.6, 20, 12.0),
            (0.6, 32, 19.2),
            (0.1, 32, 3.2),
            (1.15, 3.0, 3.45),
            (1.5, 5.0, 7.5),
            (1.0001, 32, None),
            (1.125, 32, 36.0),
            (1 / 3, 32, 10.67),
            (41 / 800, 20, 1.03),
            (0.6, 0, None),
            (0.6, -4.0, None),
            (0.6, None, None),
            (0.6, True, None),
            (0.6, math.inf, None),
            (0.6, math.nan, None),
            (None, 20, None),
            (True, 20, None),
            (0, 20, None),
            (-1.5, 20, None),
            (math.nan, 20, None),
            ("many", 20, None),
        ],
    )
    def test_multiplier_units_are_the_rounded_product_or_unknown(
        multiplier: object, limit: object, units: float | None
    ) -> None:
>       assert queue_multiplier_units(multiplier, limit) == units
E       assert 20.0 == 19.2
E        +  where 20.0 = queue_multiplier_units(0.6, 32)

tests/test_queue_directive.py:456: AssertionError
_____ test_multiplier_units_are_the_rounded_product_or_unknown[0.1-32-3.2] _____
[gw10] linux -- Python 3.14.7 /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/bin/python

multiplier = 0.1, limit = 32, units = 3.2

    @pytest.mark.parametrize(
        ("multiplier", "limit", "units"),
        [
            (0.6, 20, 12.0),
            (0.6, 32, 19.2),
            (0.1, 32, 3.2),
            (1.15, 3.0, 3.45),
            (1.5, 5.0, 7.5),
            (1.0001, 32, None),
            (1.125, 32, 36.0),
            (1 / 3, 32, 10.67),
            (41 / 800, 20, 1.03),
            (0.6, 0, None),
            (0.6, -4.0, None),
            (0.6, None, None),
            (0.6, True, None),
            (0.6, math.inf, None),
            (0.6, math.nan, None),
            (None, 20, None),
            (True, 20, None),
            (0, 20, None),
            (-1.5, 20, None),
            (math.nan, 20, None),
            ("many", 20, None),
        ],
    )
    def test_multiplier_units_are_the_rounded_product_or_unknown(
        multiplier: object, limit: object, units: float | None
    ) -> None:
>       assert queue_multiplier_units(multiplier, limit) == units
E       assert 4.0 == 3.2
E        +  where 4.0 = queue_multiplier_units(0.1, 32)

tests/test_queue_directive.py:456: AssertionError
___ test_multiplier_units_are_the_rounded_product_or_unknown[1.15-3.0-3.45] ____
[gw10] linux -- Python 3.14.7 /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/bin/python

multiplier = 1.15, limit = 3.0, units = 3.45

    @pytest.mark.parametrize(
        ("multiplier", "limit", "units"),
        [
            (0.6, 20, 12.0),
            (0.6, 32, 19.2),
            (0.1, 32, 3.2),
            (1.15, 3.0, 3.45),
            (1.5, 5.0, 7.5),
            (1.0001, 32, None),
            (1.125, 32, 36.0),
            (1 / 3, 32, 10.67),
            (41 / 800, 20, 1.03),
            (0.6, 0, None),
            (0.6, -4.0, None),
            (0.6, None, None),
            (0.6, True, None),
            (0.6, math.inf, None),
            (0.6, math.nan, None),
            (None, 20, None),
            (True, 20, None),
            (0, 20, None),
            (-1.5, 20, None),
            (math.nan, 20, None),
            ("many", 20, None),
        ],
    )
    def test_multiplier_units_are_the_rounded_product_or_unknown(
        multiplier: object, limit: object, units: float | None
    ) -> None:
>       assert queue_multiplier_units(multiplier, limit) == units
E       assert 4.0 == 3.45
E        +  where 4.0 = queue_multiplier_units(1.15, 3.0)

tests/test_queue_directive.py:456: AssertionError
____ test_multiplier_units_are_the_rounded_product_or_unknown[1.5-5.0-7.5] _____
[gw10] linux -- Python 3.14.7 /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/bin/python

multiplier = 1.5, limit = 5.0, units = 7.5

    @pytest.mark.parametrize(
        ("multiplier", "limit", "units"),
        [
            (0.6, 20, 12.0),
            (0.6, 32, 19.2),
            (0.1, 32, 3.2),
            (1.15, 3.0, 3.45),
            (1.5, 5.0, 7.5),
            (1.0001, 32, None),
            (1.125, 32, 36.0),
            (1 / 3, 32, 10.67),
            (41 / 800, 20, 1.03),
            (0.6, 0, None),
            (0.6, -4.0, None),
            (0.6, None, None),
            (0.6, True, None),
            (0.6, math.inf, None),
            (0.6, math.nan, None),
            (None, 20, None),
            (True, 20, None),
            (0, 20, None),
            (-1.5, 20, None),
            (math.nan, 20, None),
            ("many", 20, None),
        ],
    )
    def test_multiplier_units_are_the_rounded_product_or_unknown(
        multiplier: object, limit: object, units: float | None
    ) -> None:
>       assert queue_multiplier_units(multiplier, limit) == units
E       assert 8.0 == 7.5
E        +  where 8.0 = queue_multiplier_units(1.5, 5.0)

tests/test_queue_directive.py:456: AssertionError
_ test_multiplier_units_are_the_rounded_product_or_unknown[0.3333333333333333-32-10.67] _
[gw10] linux -- Python 3.14.7 /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/bin/python

multiplier = 0.3333333333333333, limit = 32, units = 10.67

    @pytest.mark.parametrize(
        ("multiplier", "limit", "units"),
        [
            (0.6, 20, 12.0),
            (0.6, 32, 19.2),
            (0.1, 32, 3.2),
            (1.15, 3.0, 3.45),
            (1.5, 5.0, 7.5),
            (1.0001, 32, None),
            (1.125, 32, 36.0),
            (1 / 3, 32, 10.67),
            (41 / 800, 20, 1.03),
            (0.6, 0, None),
            (0.6, -4.0, None),
            (0.6, None, None),
            (0.6, True, None),
            (0.6, math.inf, None),
            (0.6, math.nan, None),
            (None, 20, None),
            (True, 20, None),
            (0, 20, None),
            (-1.5, 20, None),
            (math.nan, 20, None),
            ("many", 20, None),
        ],
    )
    def test_multiplier_units_are_the_rounded_product_or_unknown(
        multiplier: object, limit: object, units: float | None
    ) -> None:
>       assert queue_multiplier_units(multiplier, limit) == units
E       assert 11.0 == 10.67
E        +  where 11.0 = queue_multiplier_units(0.3333333333333333, 32)

tests/test_queue_directive.py:456: AssertionError
__ test_multiplier_units_are_the_rounded_product_or_unknown[0.05125-20-1.03] ___
[gw10] linux -- Python 3.14.7 /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/bin/python

multiplier = 0.05125, limit = 20, units = 1.03

    @pytest.mark.parametrize(
        ("multiplier", "limit", "units"),
        [
            (0.6, 20, 12.0),
            (0.6, 32, 19.2),
            (0.1, 32, 3.2),
            (1.15, 3.0, 3.45),
            (1.5, 5.0, 7.5),
            (1.0001, 32, None),
            (1.125, 32, 36.0),
            (1 / 3, 32, 10.67),
            (41 / 800, 20, 1.03),
            (0.6, 0, None),
            (0.6, -4.0, None),
            (0.6, None, None),
            (0.6, True, None),
            (0.6, math.inf, None),
            (0.6, math.nan, None),
            (None, 20, None),
            (True, 20, None),
            (0, 20, None),
            (-1.5, 20, None),
            (math.nan, 20, None),
            ("many", 20, None),
        ],
    )
    def test_multiplier_units_are_the_rounded_product_or_unknown(
        multiplier: object, limit: object, units: float | None
    ) -> None:
>       assert queue_multiplier_units(multiplier, limit) == units
E       assert 2.0 == 1.03
E        +  where 2.0 = queue_multiplier_units(0.05125, 20)

tests/test_queue_directive.py:456: AssertionError
___ test_a_share_that_rounds_the_same_still_replaces_the_cached_explanation ____
[gw2] linux -- Python 3.14.7 /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/bin/python

    def test_a_share_that_rounds_the_same_still_replaces_the_cached_explanation() -> None:
        agent = make_agent(
            agent_name="demo",
            status="WAITING",
            queue_capacity_multiplier=1 / 999,
            runner_effective_limit=32.0,
        )
        panel = FakePromptPanel()
        panel.app = fold_app(FoldLevel.EXPANDED)
        cache_detail_header_summary(panel, agent, DetailHeaderSummary())
        panel.update_display_with_hints(agent)
>       assert "0.03* = 1/999 of" in plain_of(panel.captured[-1])
E       AssertionError: assert '0.03* = 1/999 of' in 'AGENT TURN\nName: demo\nQueue: own limit 1* = 1/999 of the machine limit 32\nPatch: test_cl\nTimestamps: WAIT  | 2024-01-01 14:23:45\n\n──────────────────────────────────────────────────\n\nAGENT PROMPT\nNo prompt file found.\n'
E        +  where 'AGENT TURN\nName: demo\nQueue: own limit 1* = 1/999 of the machine limit 32\nPatch: test_cl\nTimestamps: WAIT  | 2024-01-01 14:23:45\n\n──────────────────────────────────────────────────\n\nAGENT PROMPT\nNo prompt file found.\n' = plain_of(<rich.console.Group object at 0x7f2f4b173410>)

tests/ace/tui/widgets/test_agent_display_hint_cache.py:259: AssertionError
_ test_the_field_explains_the_number_on_the_row[True-0.6-19.2-c19.2*-19.2* = 0.6x of the machine limit 32] _
[gw2] linux -- Python 3.14.7 /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/bin/python

multiplier = 0.6, admission = 19.2, badge = 'c19.2*'
explanation = '19.2* = 0.6x of the machine limit 32', reported = True

    @pytest.mark.parametrize(
        ("multiplier", "admission", "badge", "explanation"),
        [
            (0.625, 20.0, "c20*", "20* = 5/8 of the machine limit 32"),
            (0.6, 19.2, "c19.2*", "19.2* = 0.6x of the machine limit 32"),
            (1 / 3, 10.67, "c10.67*", "10.67* = 1/3 of the machine limit 32"),
            (1.5, 48.0, "c48*", "48* = 1.5x of the machine limit 32"),
            (
                0.1,
                4.0,
                "c3.2*",
                "3.2* = 0.1x of the machine limit 32 · raised to 4 to fit its weight",
            ),
        ],
    )
    @pytest.mark.parametrize("reported", [True, False])
    def test_the_field_explains_the_number_on_the_row(
        multiplier: float, admission: float, badge: str, explanation: str, reported: bool
    ) -> None:
        agent = _scaled(multiplier, runner_admission_limit=admission if reported else None)
        lines = _field(agent).splitlines()
>       assert _badge(agent) == badge
E       AssertionError: assert 'c20*' == 'c19.2*'
E         
E         - c19.2*
E         + c20*

tests/ace/tui/widgets/test_agent_queue_field.py:288: AssertionError
_ test_the_field_explains_the_number_on_the_row[True-0.3333333333333333-10.67-c10.67*-10.67* = 1/3 of the machine limit 32] _
[gw2] linux -- Python 3.14.7 /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/bin/python

multiplier = 0.3333333333333333, admission = 10.67, badge = 'c10.67*'
explanation = '10.67* = 1/3 of the machine limit 32', reported = True

    @pytest.mark.parametrize(
        ("multiplier", "admission", "badge", "explanation"),
        [
            (0.625, 20.0, "c20*", "20* = 5/8 of the machine limit 32"),
            (0.6, 19.2, "c19.2*", "19.2* = 0.6x of the machine limit 32"),
            (1 / 3, 10.67, "c10.67*", "10.67* = 1/3 of the machine limit 32"),
            (1.5, 48.0, "c48*", "48* = 1.5x of the machine limit 32"),
            (
                0.1,
                4.0,
                "c3.2*",
                "3.2* = 0.1x of the machine limit 32 · raised to 4 to fit its weight",
            ),
        ],
    )
    @pytest.mark.parametrize("reported", [True, False])
    def test_the_field_explains_the_number_on_the_row(
        multiplier: float, admission: float, badge: str, explanation: str, reported: bool
    ) -> None:
        agent = _scaled(multiplier, runner_admission_limit=admission if reported else None)
        lines = _field(agent).splitlines()
>       assert _badge(agent) == badge
E       AssertionError: assert 'c11*' == 'c10.67*'
E         
E         - c10.67*
E         + c11*

tests/ace/tui/widgets/test_agent_queue_field.py:288: AssertionError
_ test_the_field_explains_the_number_on_the_row[True-0.1-4.0-c3.2*-3.2* = 0.1x of the machine limit 32 \xb7 raised to 4 to fit its weight] _
[gw2] linux -- Python 3.14.7 /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/bin/python

multiplier = 0.1, admission = 4.0, badge = 'c3.2*'
explanation = '3.2* = 0.1x of the machine limit 32 · raised to 4 to fit its weight'
reported = True

    @pytest.mark.parametrize(
        ("multiplier", "admission", "badge", "explanation"),
        [
            (0.625, 20.0, "c20*", "20* = 5/8 of the machine limit 32"),
            (0.6, 19.2, "c19.2*", "19.2* = 0.6x of the machine limit 32"),
            (1 / 3, 10.67, "c10.67*", "10.67* = 1/3 of the machine limit 32"),
            (1.5, 48.0, "c48*", "48* = 1.5x of the machine limit 32"),
            (
                0.1,
                4.0,
                "c3.2*",
                "3.2* = 0.1x of the machine limit 32 · raised to 4 to fit its weight",
            ),
        ],
    )
    @pytest.mark.parametrize("reported", [True, False])
    def test_the_field_explains_the_number_on_the_row(
        multiplier: float, admission: float, badge: str, explanation: str, reported: bool
    ) -> None:
        agent = _scaled(multiplier, runner_admission_limit=admission if reported else None)
        lines = _field(agent).splitlines()
>       assert _badge(agent) == badge
E       AssertionError: assert 'c4*' == 'c3.2*'
E         
E         - c3.2*
E         + c4*

tests/ace/tui/widgets/test_agent_queue_field.py:288: AssertionError
_ test_the_field_explains_the_number_on_the_row[False-0.6-19.2-c19.2*-19.2* = 0.6x of the machine limit 32] _
[gw2] linux -- Python 3.14.7 /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/bin/python

multiplier = 0.6, admission = 19.2, badge = 'c19.2*'
explanation = '19.2* = 0.6x of the machine limit 32', reported = False

    @pytest.mark.parametrize(
        ("multiplier", "admission", "badge", "explanation"),
        [
            (0.625, 20.0, "c20*", "20* = 5/8 of the machine limit 32"),
            (0.6, 19.2, "c19.2*", "19.2* = 0.6x of the machine limit 32"),
            (1 / 3, 10.67, "c10.67*", "10.67* = 1/3 of the machine limit 32"),
            (1.5, 48.0, "c48*", "48* = 1.5x of the machine limit 32"),
            (
                0.1,
                4.0,
                "c3.2*",
                "3.2* = 0.1x of the machine limit 32 · raised to 4 to fit its weight",
            ),
        ],
    )
    @pytest.mark.parametrize("reported", [True, False])
    def test_the_field_explains_the_number_on_the_row(
        multiplier: float, admission: float, badge: str, explanation: str, reported: bool
    ) -> None:
        agent = _scaled(multiplier, runner_admission_limit=admission if reported else None)
        lines = _field(agent).splitlines()
>       assert _badge(agent) == badge
E       AssertionError: assert 'c20*' == 'c19.2*'
E         
E         - c19.2*
E         + c20*

tests/ace/tui/widgets/test_agent_queue_field.py:288: AssertionError
_ test_the_field_explains_the_number_on_the_row[False-0.3333333333333333-10.67-c10.67*-10.67* = 1/3 of the machine limit 32] _
[gw2] linux -- Python 3.14.7 /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/bin/python

multiplier = 0.3333333333333333, admission = 10.67, badge = 'c10.67*'
explanation = '10.67* = 1/3 of the machine limit 32', reported = False

    @pytest.mark.parametrize(
        ("multiplier", "admission", "badge", "explanation"),
        [
            (0.625, 20.0, "c20*", "20* = 5/8 of the machine limit 32"),
            (0.6, 19.2, "c19.2*", "19.2* = 0.6x of the machine limit 32"),
            (1 / 3, 10.67, "c10.67*", "10.67* = 1/3 of the machine limit 32"),
            (1.5, 48.0, "c48*", "48* = 1.5x of the machine limit 32"),
            (
                0.1,
                4.0,
                "c3.2*",
                "3.2* = 0.1x of the machine limit 32 · raised to 4 to fit its weight",
            ),
        ],
    )
    @pytest.mark.parametrize("reported", [True, False])
    def test_the_field_explains_the_number_on_the_row(
        multiplier: float, admission: float, badge: str, explanation: str, reported: bool
    ) -> None:
        agent = _scaled(multiplier, runner_admission_limit=admission if reported else None)
        lines = _field(agent).splitlines()
>       assert _badge(agent) == badge
E       AssertionError: assert 'c11*' == 'c10.67*'
E         
E         - c10.67*
E         + c11*

tests/ace/tui/widgets/test_agent_queue_field.py:288: AssertionError
_ test_the_field_explains_the_number_on_the_row[False-0.1-4.0-c3.2*-3.2* = 0.1x of the machine limit 32 \xb7 raised to 4 to fit its weight] _
[gw2] linux -- Python 3.14.7 /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/bin/python

multiplier = 0.1, admission = 4.0, badge = 'c3.2*'
explanation = '3.2* = 0.1x of the machine limit 32 · raised to 4 to fit its weight'
reported = False

    @pytest.mark.parametrize(
        ("multiplier", "admission", "badge", "explanation"),
        [
            (0.625, 20.0, "c20*", "20* = 5/8 of the machine limit 32"),
            (0.6, 19.2, "c19.2*", "19.2* = 0.6x of the machine limit 32"),
            (1 / 3, 10.67, "c10.67*", "10.67* = 1/3 of the machine limit 32"),
            (1.5, 48.0, "c48*", "48* = 1.5x of the machine limit 32"),
            (
                0.1,
                4.0,
                "c3.2*",
                "3.2* = 0.1x of the machine limit 32 · raised to 4 to fit its weight",
            ),
        ],
    )
    @pytest.mark.parametrize("reported", [True, False])
    def test_the_field_explains_the_number_on_the_row(
        multiplier: float, admission: float, badge: str, explanation: str, reported: bool
    ) -> None:
        agent = _scaled(multiplier, runner_admission_limit=admission if reported else None)
        lines = _field(agent).splitlines()
>       assert _badge(agent) == badge
E       AssertionError: assert 'c4*' == 'c3.2*'
E         
E         - c3.2*
E         + c4*

tests/ace/tui/widgets/test_agent_queue_field.py:288: AssertionError
________ test_a_finished_row_shows_only_what_it_was_launched_with[DONE] ________
[gw2] linux -- Python 3.14.7 /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/bin/python

status = 'DONE'

    @pytest.mark.parametrize("status", ["DONE", "FAILED"])
    def test_a_finished_row_shows_only_what_it_was_launched_with(status: str) -> None:
        stale = _charged("holding", capacity_charged=4.0, status=status, **_SET)
        assert _field(stale) == "needed 4 units · own limit 16"
        plain = _charged("unknown", capacity_reason="no_entry", status=status)
        assert _field(plain) == ""
        header, _ = build_header_text(plain, cheap=True)
        assert "Queue:" not in header.plain
        raised = _charged(None, status=status, **{**_SET, "queue_capacity": 2})
        assert _field(raised) == "needed 4 units · own limit 2"
        scaled = _charged(None, status=status, queue_capacity_multiplier=0.6)
>       assert _field(scaled) == (
            "own limit 0.6x of the machine limit (19.2* at the current limit of 32)"
        )
E       AssertionError: assert 'own limit 0.... limit of 32)' == 'own limit 0.... limit of 32)'
E         
E         - own limit 0.6x of the machine limit (19.2* at the current limit of 32)
E         ?                                      ---
E         + own limit 0.6x of the machine limit (20* at the current limit of 32)
E         ?                                       +

tests/ace/tui/widgets/test_agent_queue_field.py:664: AssertionError
_______ test_a_finished_row_shows_only_what_it_was_launched_with[FAILED] _______
[gw2] linux -- Python 3.14.7 /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/bin/python

status = 'FAILED'

    @pytest.mark.parametrize("status", ["DONE", "FAILED"])
    def test_a_finished_row_shows_only_what_it_was_launched_with(status: str) -> None:
        stale = _charged("holding", capacity_charged=4.0, status=status, **_SET)
        assert _field(stale) == "needed 4 units · own limit 16"
        plain = _charged("unknown", capacity_reason="no_entry", status=status)
        assert _field(plain) == ""
        header, _ = build_header_text(plain, cheap=True)
        assert "Queue:" not in header.plain
        raised = _charged(None, status=status, **{**_SET, "queue_capacity": 2})
        assert _field(raised) == "needed 4 units · own limit 2"
        scaled = _charged(None, status=status, queue_capacity_multiplier=0.6)
>       assert _field(scaled) == (
            "own limit 0.6x of the machine limit (19.2* at the current limit of 32)"
        )
E       AssertionError: assert 'own limit 0.... limit of 32)' == 'own limit 0.... limit of 32)'
E         
E         - own limit 0.6x of the machine limit (19.2* at the current limit of 32)
E         ?                                      ---
E         + own limit 0.6x of the machine limit (20* at the current limit of 32)
E         ?                                       +

tests/ace/tui/widgets/test_agent_queue_field.py:664: AssertionError
_ test_waiting_rows_show_only_settings_that_were_set[overrides0-own limit 19.2* = 0.6x of the machine limit 32] _
[gw2] linux -- Python 3.14.7 /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/bin/python

overrides = {'queue_capacity_multiplier': 0.6}
text = 'own limit 19.2* = 0.6x of the machine limit 32'

    @pytest.mark.parametrize(
        ("overrides", "text"),
        [
            (
                {"queue_capacity_multiplier": 0.6},
                "own limit 19.2* = 0.6x of the machine limit 32",
            ),
            (
                {"queue_capacity_multiplier": 0.6, "runner_effective_limit": None},
                "own limit 0.6x of the machine limit",
            ),
            (
                {"queue_capacity_multiplier": 0.1, "queue_weight": 4.0},
                "needs 4 units · own limit 4, raised from 3.2* to fit its weight"
                " · 3.2* = 0.1x of the machine limit 32",
            ),
            (
                {
                    "queue_capacity": 2,
                    "queue_capacity_explicit": True,
                    "queue_weight": 4.0,
                },
                "needs 4 units · own limit 4, raised from 2 to fit its weight",
            ),
            (
                {"queue_capacity": 0, "queue_capacity_explicit": True},
                "own limit 0, so it starts only when nothing is in use",
            ),
            ({"queue_capacity": 0}, ""),
            ({"queue_weight": 1.0, "queue_weight_explicit": True}, ""),
            ({"wait_priority": 5, "wait_priority_explicit": True}, "priority 5"),
        ],
    )
    def test_waiting_rows_show_only_settings_that_were_set(
        overrides: dict[str, object], text: str
    ) -> None:
        values = {"status": "WAITING", "runner_effective_limit": 32.0, **overrides}
>       assert _field(make_agent(**values)) == text
E       AssertionError: assert 'own limit 20...hine limit 32' == 'own limit 19...hine limit 32'
E         
E         - own limit 19.2* = 0.6x of the machine limit 32
E         ?           ---
E         + own limit 20* = 0.6x of the machine limit 32
E         ?            +

tests/ace/tui/widgets/test_agent_queue_field.py:706: AssertionError
_ test_waiting_rows_show_only_settings_that_were_set[overrides2-needs 4 units \xb7 own limit 4, raised from 3.2* to fit its weight \xb7 3.2* = 0.1x of the machine limit 32] _
[gw2] linux -- Python 3.14.7 /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/bin/python

overrides = {'queue_capacity_multiplier': 0.1, 'queue_weight': 4.0}
text = 'needs 4 units · own limit 4, raised from 3.2* to fit its weight · 3.2* = 0.1x of the machine limit 32'

    @pytest.mark.parametrize(
        ("overrides", "text"),
        [
            (
                {"queue_capacity_multiplier": 0.6},
                "own limit 19.2* = 0.6x of the machine limit 32",
            ),
            (
                {"queue_capacity_multiplier": 0.6, "runner_effective_limit": None},
                "own limit 0.6x of the machine limit",
            ),
            (
                {"queue_capacity_multiplier": 0.1, "queue_weight": 4.0},
                "needs 4 units · own limit 4, raised from 3.2* to fit its weight"
                " · 3.2* = 0.1x of the machine limit 32",
            ),
            (
                {
                    "queue_capacity": 2,
                    "queue_capacity_explicit": True,
                    "queue_weight": 4.0,
                },
                "needs 4 units · own limit 4, raised from 2 to fit its weight",
            ),
            (
                {"queue_capacity": 0, "queue_capacity_explicit": True},
                "own limit 0, so it starts only when nothing is in use",
            ),
            ({"queue_capacity": 0}, ""),
            ({"queue_weight": 1.0, "queue_weight_explicit": True}, ""),
            ({"wait_priority": 5, "wait_priority_explicit": True}, "priority 5"),
        ],
    )
    def test_waiting_rows_show_only_settings_that_were_set(
        overrides: dict[str, object], text: str
    ) -> None:
        values = {"status": "WAITING", "runner_effective_limit": 32.0, **overrides}
>       assert _field(make_agent(**values)) == text
E       AssertionError: assert 'needs 4 unit...hine limit 32' == 'needs 4 unit...hine limit 32'
E         
E         - needs 4 units · own limit 4, raised from 3.2* to fit its weight · 3.2* = 0.1x of the machine limit 32
E         + needs 4 units · own limit 4* = 0.1x of the machine limit 32

tests/ace/tui/widgets/test_agent_queue_field.py:706: AssertionError
_________ test_long_text_wraps_under_the_value_column[share-False-56] __________
[gw2] linux -- Python 3.14.7 /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/bin/python

width = 56, detached = False, kind = 'share'

    @pytest.mark.parametrize("width", [56, 110])
    @pytest.mark.parametrize("detached", [False, True])
    @pytest.mark.parametrize("kind", ["agent", "share", "clan"])
    def test_long_text_wraps_under_the_value_column(
        width: int, detached: bool, kind: str
    ) -> None:
        if kind != "clan":
            header, _ = build_header_text(
                _waiter() if kind == "agent" else _scaled(0.1, runner_admission_limit=4.0),
                cheap=True,
                detach_identity=detached,
            )
        else:
            members = [
                _member(
                    str(index),
                    queue_capacity=index + 1 if index < 14 else None,
                    queue_capacity_explicit=index < 14,
                )
                for index in range(16)
            ]
            header = build_clan_detail_text(
                _clan(*members), now=_NOW, detach_identity=detached
            )
        assert isinstance(header, AgentHeaderRenderable)
        shown: object = header
        if detached:
            assert header.identity_header is not None
            shown = header.identity_header.expanded
        lines = _rendered(shown, width)
        start = next(i for i, line in enumerate(lines) if line.startswith("Queue: "))
        block = [lines[start]]
        for line in lines[start + 1 :]:
            if not line.startswith("       "):
                break
            block.append(line)
        assert all(cell_len(line) <= width for line in block)
        rows = (5, 3) if kind == "share" else (3, 2)
>       assert len(block) == rows[0 if width == 56 else 1]
E       AssertionError: assert 4 == 5
E        +  where 4 = len(['Queue: #5 of 5 · 5m in queue', '       waiting for 9 units to free up (needs 4, 29 in', '       use, own limit 4*)', '       4* = 0.1x of the machine limit 32'])

tests/ace/tui/widgets/test_agent_queue_field.py:964: AssertionError
__________ test_long_text_wraps_under_the_value_column[share-True-56] __________
[gw2] linux -- Python 3.14.7 /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/bin/python

width = 56, detached = True, kind = 'share'

    @pytest.mark.parametrize("width", [56, 110])
    @pytest.mark.parametrize("detached", [False, True])
    @pytest.mark.parametrize("kind", ["agent", "share", "clan"])
    def test_long_text_wraps_under_the_value_column(
        width: int, detached: bool, kind: str
    ) -> None:
        if kind != "clan":
            header, _ = build_header_text(
                _waiter() if kind == "agent" else _scaled(0.1, runner_admission_limit=4.0),
                cheap=True,
                detach_identity=detached,
            )
        else:
            members = [
                _member(
                    str(index),
                    queue_capacity=index + 1 if index < 14 else None,
                    queue_capacity_explicit=index < 14,
                )
                for index in range(16)
            ]
            header = build_clan_detail_text(
                _clan(*members), now=_NOW, detach_identity=detached
            )
        assert isinstance(header, AgentHeaderRenderable)
        shown: object = header
        if detached:
            assert header.identity_header is not None
            shown = header.identity_header.expanded
        lines = _rendered(shown, width)
        start = next(i for i, line in enumerate(lines) if line.startswith("Queue: "))
        block = [lines[start]]
        for line in lines[start + 1 :]:
            if not line.startswith("       "):
                break
            block.append(line)
        assert all(cell_len(line) <= width for line in block)
        rows = (5, 3) if kind == "share" else (3, 2)
>       assert len(block) == rows[0 if width == 56 else 1]
E       AssertionError: assert 4 == 5
E        +  where 4 = len(['Queue: #5 of 5 · 5m in queue', '       waiting for 9 units to free up (needs 4, 29 in', '       use, own limit 4*)', '       4* = 0.1x of the machine limit 32'])

tests/ace/tui/widgets/test_agent_queue_field.py:964: AssertionError
_ test_the_card_explains_each_known_share_in_the_order_of_the_counts[budgets4-lines4] _
[gw2] linux -- Python 3.14.7 /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/bin/python

budgets = ((0.001001001001001001, 32), (0.001, 32))
lines = ['Queue: own limits vary: 0.03* ×1 · 0.03* ×1', '       0.03* = 1/1000 · 0.03* = 1/999 of the machine limit 32']

    @pytest.mark.parametrize(
        ("budgets", "lines"),
        [
            (
                ((0.6, 20), (0.6, 20), (0.25, 20), (None, 20)),
                [
                    "Queue: own limits vary: 12* ×2 · 5* ×1 · 3 ×1",
                    "       12* = 0.6x · 5* = 0.25x of the machine limit 20",
                ],
            ),
            (
                ((0.6, 20), (0.6, 20), (0.25, 32)),
                [
                    "Queue: own limits vary: 12* ×2 · 8* ×1",
                    "       12* = 0.6x of the machine limit 20"
                    " · 8* = 0.25x of the machine limit 32",
                ],
            ),
            (
                ((0.6, None), (0.6, None), (None, 20)),
                ["Queue: own limits vary: 0.6x of the machine limit ×2 · 3 ×1"],
            ),
            # Two machine limits can round to one product, which still explains nothing.
            (
                ((0.001, 32), (0.001, 33)),
                ["Queue: own limit 1/1000 of the machine limit per member"],
            ),
            (
                ((1 / 999, 32), (1 / 1000, 32)),
                [
                    "Queue: own limits vary: 0.03* ×1 · 0.03* ×1",
                    "       0.03* = 1/1000 · 0.03* = 1/999 of the machine limit 32",
                ],
            ),
        ],
    )
    def test_the_card_explains_each_known_share_in_the_order_of_the_counts(
        budgets: tuple[tuple[float | None, float | None], ...], lines: list[str]
    ) -> None:
        card = build_clan_detail_text(_shares(*budgets)).plain.splitlines()
        start = next(i for i, line in enumerate(card) if line.startswith("Queue:"))
>       assert card[start : start + len(lines)] == lines
E       AssertionError: assert ['Queue: own ...ine limit 32'] == ['Queue: own ...ine limit 32']
E         
E         At index 0 diff: 'Queue: own limits vary: 1* ×1 · 1* ×1' != 'Queue: own limits vary: 0.03* ×1 · 0.03* ×1'
E         Use -v to get more diff

tests/ace/tui/widgets/test_clan_queue_budget.py:316: AssertionError
_____________ test_a_multiplier_above_every_weight_raises_nothing ______________
[gw9] linux -- Python 3.14.7 /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/bin/python

monkeypatch = <_pytest.monkeypatch.MonkeyPatch object at 0x7f1fc114cf30>

    def test_a_multiplier_above_every_weight_raises_nothing(
        monkeypatch: pytest.MonkeyPatch,
    ) -> None:
        _patch_limit(monkeypatch, 32)
        capacity = QueueCapacityMultiplier(0.6)
    
        result = _resolve(capacity)
    
        assert dict(result.segment_capacity) == {
            "sase-zp.1": capacity,
            "sase-zp.land": capacity,
        }
        assert result.raised == ()
>       assert format_multiplier_capacity_line(capacity, result.machine_limit) == (
            "  Capacity: 0.6x of this machine's limit (32) = 19.2 units now"
        )
E       AssertionError: assert '  Capacity: ... 20 units now' == '  Capacity: ...9.2 units now'
E         
E         Skipping 38 identical leading characters in diff, use -v to show
E         - it (32) = 19.2 units now
E         ?           ---
E         + it (32) = 20 units now
E         ?            +

tests/test_bead/test_work_queue_capacity.py:266: AssertionError
__________ test_a_multiplier_reports_a_raise_without_writing_it[role] __________
[gw9] linux -- Python 3.14.7 /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/bin/python

source = 'role'
monkeypatch = <_pytest.monkeypatch.MonkeyPatch object at 0x7f1fdac81390>

    @pytest.mark.parametrize("source", ["role", "macro"])
    def test_a_multiplier_reports_a_raise_without_writing_it(
        source: str, monkeypatch: pytest.MonkeyPatch
    ) -> None:
        _patch_limit(monkeypatch, 32)
        extras = None
        if source == "role":
            agent = "sase-zp.1"
            extras = _land_macro("%q(w=1)\nLand the epic.")
            monkeypatch.setattr(
                "sase.core.runner_slots._queue_weight._role_config",
                lambda project: {"worker": {"weight": 4.0}},
            )
        else:
            agent = "sase-zp.land"
            extras = _land_macro("%q(w=4)\nLand the epic.")
        capacity = QueueCapacityMultiplier(0.1)
    
        result = _resolve(capacity, extra_macros=extras)
    
        assert set(result.segment_capacity.values()) == {capacity}
>       assert [format_raised_capacity_line(entry) for entry in result.raised] == [
            f"  Capacity: requested 0.1x · {agent} raised to 4 (queue weight 4.0)"
        ]
E       AssertionError: assert [] == ['  Capacity:... weight 4.0)']
E         
E         Right contains one more item: '  Capacity: requested 0.1x · sase-zp.1 raised to 4 (queue weight 4.0)'
E         Use -v to get more diff

tests/test_bead/test_work_queue_capacity.py:292: AssertionError
_________ test_a_multiplier_reports_a_raise_without_writing_it[macro] __________
[gw9] linux -- Python 3.14.7 /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/bin/python

source = 'macro'
monkeypatch = <_pytest.monkeypatch.MonkeyPatch object at 0x7f1fdcea8d70>

    @pytest.mark.parametrize("source", ["role", "macro"])
    def test_a_multiplier_reports_a_raise_without_writing_it(
        source: str, monkeypatch: pytest.MonkeyPatch
    ) -> None:
        _patch_limit(monkeypatch, 32)
        extras = None
        if source == "role":
            agent = "sase-zp.1"
            extras = _land_macro("%q(w=1)\nLand the epic.")
            monkeypatch.setattr(
                "sase.core.runner_slots._queue_weight._role_config",
                lambda project: {"worker": {"weight": 4.0}},
            )
        else:
            agent = "sase-zp.land"
            extras = _land_macro("%q(w=4)\nLand the epic.")
        capacity = QueueCapacityMultiplier(0.1)
    
        result = _resolve(capacity, extra_macros=extras)
    
        assert set(result.segment_capacity.values()) == {capacity}
>       assert [format_raised_capacity_line(entry) for entry in result.raised] == [
            f"  Capacity: requested 0.1x · {agent} raised to 4 (queue weight 4.0)"
        ]
E       AssertionError: assert [] == ['  Capacity:... weight 4.0)']
E         
E         Right contains one more item: '  Capacity: requested 0.1x · sase-zp.land raised to 4 (queue weight 4.0)'
E         Use -v to get more diff

tests/test_bead/test_work_queue_capacity.py:292: AssertionError
______________ test_work_dry_run_summarizes_a_multiplier_capacity ______________
[gw10] linux -- Python 3.14.7 /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/bin/python

project_dir = PosixPath('/var/tmp/sase-75285096/pytest-of-bryan/pytest-1/popen-gw10/test_work_dry_run_summarizes_a0')
monkeypatch = <_pytest.monkeypatch.MonkeyPatch object at 0x7f4a7936c280>
capsys = <_pytest.capture.CaptureFixture object at 0x7f4a78666d50>

    def test_work_dry_run_summarizes_a_multiplier_capacity(
        project_dir: Path,
        monkeypatch: pytest.MonkeyPatch,
        capsys: pytest.CaptureFixture[str],
    ) -> None:
        epic_id, phase_ids = seed_diamond(project_dir)
        monkeypatch.setattr(
            "sase.bead.work_queue_capacity.get_max_running_agents", lambda: 32
        )
    
        bead_cli.handle_bead_work(
            make_args(epic_id, dry_run=True, yes=True, capacity="0.1x", weight=4)
        )
    
        summary, dry_query = capsys.readouterr().out.split(
            "--- Multi-prompt (dry run) ---\n", 1
        )
>       units = summary.index(
            "  Capacity: 0.1x of this machine's limit (32) = 3.2 units now\n"
        )
E       ValueError: substring not found

/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/tests/test_bead/test_cli_work_epic_dry_run.py:157: ValueError
=============================== warnings summary ===============================
.venv/lib/python3.14/site-packages/_pytest/config/__init__.py:885: 12 warnings
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/config/__init__.py:885: PytestAssertRewriteWarning: Module already imported so cannot be rewritten; tests.ace.tui.command_line._completion_sources_shared
    self.import_plugin(import_spec)

.venv/lib/python3.14/site-packages/_pytest/config/__init__.py:885: 12 warnings
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/config/__init__.py:885: PytestAssertRewriteWarning: Module already imported so cannot be rewritten; tests.ace.tui._bench_tui_jk_helpers
    self.import_plugin(import_spec)

.venv/lib/python3.14/site-packages/_pytest/config/__init__.py:885: 12 warnings
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/config/__init__.py:885: PytestAssertRewriteWarning: Module already imported so cannot be rewritten; tests.monitor._no_new_receipt
    self.import_plugin(import_spec)

tests/test_axe_runner_workspace_reclone.py::TestRecreateEndToEnd::test_forced_verify_failure_recreates_then_launch_prep_succeeds
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_runner_workspace_reclone.py::TestRecreateEndToEnd::test_forced_verify_failure_recreates_then_launch_prep_succeeds changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/ace/tui/command_line/test_completion_fixes.py::test_cursor_move_during_a_fetch_drops_the_result
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/src/sase/legacy_xprompt_syntax.py:94: RuntimeWarning: coroutine '_record_history_async.<locals>._record' was never awaited
    result = binding(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_staged_reconcile_crashes.py::test_gate_publication_survives_process_death_before_outer_receipt
tests/test_staged_reconcile_crashes.py::test_monitor_submit_survives_process_death_and_scheduler_reuses_proc
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/multiprocessing/popen_fork.py:76: DeprecationWarning: This process (pid=3281192) is multi-threaded, use of fork() may lead to deadlocks in the child.
    self.pid = os.fork()

tests/test_strand_recovery_stand_down.py::test_a_closed_bead_ends_its_recovery[attached-during_wait]
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_strand_recovery_stand_down.py::test_a_closed_bead_ends_its_recovery[attached-during_wait] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_strand_recovery_stand_down.py::test_a_closed_bead_ends_its_recovery[attached-in_queue]
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_strand_recovery_stand_down.py::test_a_closed_bead_ends_its_recovery[attached-in_queue] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_strand_recovery_stand_down.py::test_a_closed_bead_ends_its_recovery[standalone-during_wait]
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_strand_recovery_stand_down.py::test_a_closed_bead_ends_its_recovery[standalone-during_wait] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_strand_recovery_stand_down.py::test_a_closed_bead_ends_its_recovery[standalone-in_queue]
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_strand_recovery_stand_down.py::test_a_closed_bead_ends_its_recovery[standalone-in_queue] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_strand_recovery_stand_down.py::test_another_queued_member_keeps_the_bead[attached-during_wait]
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_strand_recovery_stand_down.py::test_another_queued_member_keeps_the_bead[attached-during_wait] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_strand_recovery_stand_down.py::test_another_queued_member_keeps_the_bead[attached-in_queue]
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_strand_recovery_stand_down.py::test_another_queued_member_keeps_the_bead[attached-in_queue] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_strand_recovery_stand_down.py::test_another_queued_member_keeps_the_bead[standalone-during_wait]
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_strand_recovery_stand_down.py::test_another_queued_member_keeps_the_bead[standalone-during_wait] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_strand_recovery_stand_down.py::test_another_queued_member_keeps_the_bead[standalone-in_queue]
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_strand_recovery_stand_down.py::test_another_queued_member_keeps_the_bead[standalone-in_queue] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_strand_recovery_stand_down.py::test_a_launched_child_epic_ends_the_recovery[during_wait]
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_strand_recovery_stand_down.py::test_a_launched_child_epic_ends_the_recovery[during_wait] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_strand_recovery_stand_down.py::test_a_launched_child_epic_ends_the_recovery[in_queue]
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_strand_recovery_stand_down.py::test_a_launched_child_epic_ends_the_recovery[in_queue] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_strand_recovery_stand_down.py::test_a_failed_incident_still_matches[attached]
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_strand_recovery_stand_down.py::test_a_failed_incident_still_matches[attached] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_strand_recovery_stand_down.py::test_a_failed_incident_still_matches[standalone]
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_strand_recovery_stand_down.py::test_a_failed_incident_still_matches[standalone] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_strand_recovery_stand_down.py::test_a_real_strand_starts[attached]
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_strand_recovery_stand_down.py::test_a_real_strand_starts[attached] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_agent_auto_restart_readopt_e2e.py::test_a_torn_monitor_handoff_starts_again_by_itself[0-settled_ok-False]
tests/test_agent_auto_restart_readopt_e2e.py::test_a_torn_monitor_handoff_starts_again_by_itself[0-settled_ok-True]
tests/test_agent_auto_restart_readopt_e2e.py::test_a_torn_monitor_handoff_starts_again_by_itself[7-settled_failed-False]
tests/test_agent_auto_restart_readopt_e2e.py::test_a_torn_monitor_handoff_starts_again_by_itself[7-settled_failed-True]
tests/test_axe_chop_bead_task_triage_admission_resume.py::test_kill_during_lease_preparation_ends_with_one_proc[job]
tests/test_axe_chop_bead_task_triage_admission_resume.py::test_kill_during_lease_preparation_ends_with_one_proc[triage]
tests/test_axe_chop_bead_task_triage_admission_resume.py::test_kill_just_after_the_marker_never_submits_again
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/multiprocessing/popen_fork.py:76: DeprecationWarning: This process (pid=3280740) is multi-threaded, use of fork() may lead to deadlocks in the child.
    self.pid = os.fork()

tests/test_strand_recovery_stand_down.py::test_a_real_strand_starts[standalone]
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_strand_recovery_stand_down.py::test_a_real_strand_starts[standalone] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_strand_recovery_stand_down.py::test_an_unreadable_store_starts_the_recovery[attached]
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_strand_recovery_stand_down.py::test_an_unreadable_store_starts_the_recovery[attached] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_strand_recovery_stand_down.py::test_an_unreadable_store_starts_the_recovery[standalone]
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_strand_recovery_stand_down.py::test_an_unreadable_store_starts_the_recovery[standalone] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_strand_recovery_stand_down.py::test_a_persons_cancel_wins[attached]
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_strand_recovery_stand_down.py::test_a_persons_cancel_wins[attached] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_strand_recovery_stand_down.py::test_a_persons_cancel_wins[standalone]
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_strand_recovery_stand_down.py::test_a_persons_cancel_wins[standalone] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_strand_recovery_stand_down.py::test_a_followup_with_the_same_lineage_starts[attached]
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_strand_recovery_stand_down.py::test_a_followup_with_the_same_lineage_starts[attached] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_strand_recovery_stand_down.py::test_a_followup_with_the_same_lineage_starts[standalone]
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_strand_recovery_stand_down.py::test_a_followup_with_the_same_lineage_starts[standalone] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_strand_recovery_stand_down.py::test_an_agent_without_lineage_starts[attached]
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_strand_recovery_stand_down.py::test_an_agent_without_lineage_starts[attached] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_strand_recovery_stand_down.py::test_an_agent_without_lineage_starts[standalone]
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_strand_recovery_stand_down.py::test_an_agent_without_lineage_starts[standalone] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_strand_recovery_stand_down.py::test_a_launch_that_knows_the_close_starts[attached]
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_strand_recovery_stand_down.py::test_a_launch_that_knows_the_close_starts[attached] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_strand_recovery_stand_down.py::test_a_launch_that_knows_the_close_starts[standalone]
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_strand_recovery_stand_down.py::test_a_launch_that_knows_the_close_starts[standalone] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_strand_recovery_stand_down.py::test_only_the_claim_sees_the_close[attached-2000-01-01T00:00:00Z]
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_strand_recovery_stand_down.py::test_only_the_claim_sees_the_close[attached-2000-01-01T00:00:00Z] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_strand_recovery_stand_down.py::test_only_the_claim_sees_the_close[attached-2999-01-01T00:00:00Z]
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_strand_recovery_stand_down.py::test_only_the_claim_sees_the_close[attached-2999-01-01T00:00:00Z] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_strand_recovery_stand_down.py::test_only_the_claim_sees_the_close[standalone-2000-01-01T00:00:00Z]
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_strand_recovery_stand_down.py::test_only_the_claim_sees_the_close[standalone-2000-01-01T00:00:00Z] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/ace/tui/command_line/test_panel_shell_pilot.py::test_grammar_ready_refreshes_open_empty_panel_without_a_keystroke
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/src/sase/legacy_xprompt_syntax.py:94: RuntimeWarning: coroutine '_recheck_grammar_key' was never awaited
    result = binding(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_strand_recovery_stand_down.py::test_only_the_claim_sees_the_close[standalone-2999-01-01T00:00:00Z]
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_strand_recovery_stand_down.py::test_only_the_claim_sees_the_close[standalone-2999-01-01T00:00:00Z] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_strand_recovery_stand_down.py::test_a_cancel_that_only_the_claim_sees_stops_the_run[attached]
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_strand_recovery_stand_down.py::test_a_cancel_that_only_the_claim_sees_stops_the_run[attached] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_strand_recovery_stand_down.py::test_a_cancel_that_only_the_claim_sees_stops_the_run[standalone]
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_strand_recovery_stand_down.py::test_a_cancel_that_only_the_claim_sees_stops_the_run[standalone] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_strand_recovery_stand_down.py::test_an_ordinary_queued_close_still_fails[attached]
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_strand_recovery_stand_down.py::test_an_ordinary_queued_close_still_fails[attached] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_strand_recovery_stand_down.py::test_an_ordinary_queued_close_still_fails[standalone]
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_strand_recovery_stand_down.py::test_an_ordinary_queued_close_still_fails[standalone] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_strand_recovery_stand_down.py::test_a_deliberate_closed_launch_still_attaches[attached]
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_strand_recovery_stand_down.py::test_a_deliberate_closed_launch_still_attaches[attached] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_strand_recovery_stand_down.py::test_a_deliberate_closed_launch_still_attaches[standalone]
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_strand_recovery_stand_down.py::test_a_deliberate_closed_launch_still_attaches[standalone] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/ace/tui/command_line/test_panel_shell_pilot.py::test_real_input_history_filters_prefix_and_resets_new_walk
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/unraisableexception.py:67: PytestUnraisableExceptionWarning: Exception ignored while finalizing coroutine <coroutine object _record_history_async.<locals>._record at 0x7f0dc9b64e80>: None
  
  Traceback (most recent call last):
    File "<string>", line 1, in <lambda>
  KeyError: '__import__'
  
  
    warnings.warn(pytest.PytestUnraisableExceptionWarning(msg))

tests/ace/tui/command_line/test_panel_shell_submit.py::test_tail_polling_never_touches_message_pump
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/tests/ace/tui/command_line/test_panel_shell_submit.py:175: DeprecationWarning: 'asyncio.iscoroutinefunction' is deprecated and slated for removal in Python 3.16; use inspect.iscoroutinefunction() instead
    assert asyncio.iscoroutinefunction(CommandLineTranscript._tail_loop)

tests/ace/tui/command_line/test_run_policies.py::test_foreground_submit_runs_in_terminal_and_records
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/json/decoder.py:361: RuntimeWarning: coroutine 'CommandLineScreenSubmissionMixin._record_local_history.<locals>._record' was never awaited
    obj, end = self.scan_once(s, idx)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/ace/tui/command_line/test_transcript_blocks_actions.py::test_p_opens_procs_with_focus_target
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/json/decoder.py:361: RuntimeWarning: coroutine 'CommandLineScreen._load_tail_worker' was never awaited
    obj, end = self.scan_once(s, idx)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/ace/tui/command_line/test_transcript_blocks_actions.py::test_y_and_Y_copy_output_and_command
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/textual/css/stylesheet.py:501: RuntimeWarning: coroutine 'CommandLineScreenSubmissionMixin._submit_worker' was never awaited
    for name in rules_map.keys() & node._selector_names
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/ace/tui/command_line/test_transcript_scroll.py::test_panel_opens_anchored_at_bottom
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/src/sase/config/loading.py:93: RuntimeWarning: coroutine 'CommandLineScreenSubmissionMixin._submit_worker' was never awaited
    payload = binding(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_macro_processor_workflow_execute.py::test_execute_workflow_flatten_preserves_caller_named_args
tests/test_macro_processor_workflow_execute.py::test_execute_workflow_flatten_explicit_named_args_override_caller
tests/test_macro_processor_workflow_execute.py::test_execute_workflow_flatten_preserves_wrapper_model_override
tests/test_macro_processor_workflow_execute.py::test_execute_workflow_passes_inherited_vcs_tag_without_context_leak
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/src/sase/macro/workflow_runner_execute.py:254: UserWarning: Standalone workflow '#split' is deprecated; use '#!split' instead.
    flattened = flatten_anonymous_workflow(workflow, project=project)

tests/test_macro_processor_workflow_flatten.py::test_flatten_anonymous_workflow_returns_workflow_for_pure_multistep
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/tests/test_macro_processor_workflow_flatten.py:114: UserWarning: Standalone workflow '#split' is deprecated; use '#!split' instead.
    result = flatten_anonymous_workflow(workflow)

tests/test_macro_processor_workflow_flatten.py::test_flatten_anonymous_workflow_slow_path_with_macro_and_workflow
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/src/sase/macro/workflow_runner_flatten.py:297: UserWarning: Standalone workflow '#batch_split' is deprecated; use '#!batch_split' instead.
    standalone = _find_standalone_workflow_ref(prompt_text, prompts)

tests/test_macro_processor_workflow_flatten.py::test_flatten_anonymous_workflow_slow_path_with_args
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/src/sase/macro/workflow_runner_flatten.py:297: UserWarning: Standalone workflow '#deploy' is deprecated; use '#!deploy' instead.
    standalone = _find_standalone_workflow_ref(prompt_text, prompts)

tests/test_macro_processor_workflow_flatten.py::test_flatten_anonymous_workflow_preserves_wrapper_model_directive
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/tests/test_macro_processor_workflow_flatten.py:421: UserWarning: Standalone workflow '#split' is deprecated; use '#!split' instead.
    result = flatten_anonymous_workflow(workflow)

tests/test_procs_supervisor.py::test_starter_exit_does_not_kill_a_released_proc
  <frozen os>:898: DeprecationWarning: This process (pid=3281134) is multi-threaded, use of fork() may lead to deadlocks in the child.

tests/test_notification_modal_tab_order.py::test_on_mount_highlights_first_visible_row_when_initial_is_hidden
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/src/sase/ace/tui/modals/notification_modal_snooze_status.py:136: RuntimeWarning: coroutine 'Timer._run_timer' was never awaited
    self._snooze_status_timer = None
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_queue_role_weight_turns.py::test_the_loop_admits_a_turn_before_its_provider_runs[admitted]
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_queue_role_weight_turns.py::test_the_loop_admits_a_turn_before_its_provider_runs[admitted] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_queue_role_weight_turns.py::test_the_loop_admits_a_turn_before_its_provider_runs[killed]
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_queue_role_weight_turns.py::test_the_loop_admits_a_turn_before_its_provider_runs[killed] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_queue_role_weight_turns.py::test_the_loop_admits_a_turn_before_its_provider_runs[canceled]
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_queue_role_weight_turns.py::test_the_loop_admits_a_turn_before_its_provider_runs[canceled] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/agents_sync/test_publication_job.py::test_sigkilled_publisher_leaves_request_active_and_releases_locks
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/multiprocessing/popen_fork.py:76: DeprecationWarning: This process (pid=3280422) is multi-threaded, use of fork() may lead to deadlocks in the child.
    self.pid = os.fork()

tests/test_reboot_helper.py::test_fork_and_exec_workers_lose_the_writer
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/tests/test_reboot_helper.py:236: DeprecationWarning: This process (pid=3281134) is multi-threaded, use of fork() may lead to deadlocks in the child.
    worker = os.fork()

tests/test_axe_run_agent_exec_retry.py::TestHandleWorkflowErrorContinuation::test_prepends_nudge_on_retry
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_exec_retry.py::TestHandleWorkflowErrorContinuation::test_prepends_nudge_on_retry changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_exec_retry.py::TestHandleWorkflowErrorContinuation::test_does_not_double_prepend_on_repeated_retries
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_exec_retry.py::TestHandleWorkflowErrorContinuation::test_does_not_double_prepend_on_repeated_retries changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_exec_retry.py::TestHandleWorkflowErrorContinuation::test_prepends_nudge_on_zero_wait_retry
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_exec_retry.py::TestHandleWorkflowErrorContinuation::test_prepends_nudge_on_zero_wait_retry changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_exec_retry.py::TestHandleWorkflowErrorNoNudge::test_no_nudge_leaves_prompt_untouched
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_exec_retry.py::TestHandleWorkflowErrorNoNudge::test_no_nudge_leaves_prompt_untouched changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_exec_retry.py::TestHandleWorkflowErrorCodexDefaults::test_codex_transient_default_retries_with_preserved_workspace
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_exec_retry.py::TestHandleWorkflowErrorCodexDefaults::test_codex_transient_default_retries_with_preserved_workspace changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_exec_retry.py::TestHandleWorkflowErrorHostFinalizer::test_genuine_provider_500_still_retries
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_exec_retry.py::TestHandleWorkflowErrorHostFinalizer::test_genuine_provider_500_still_retries changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_exec_retry.py::TestHandleWorkflowErrorPostPhaseTransition::test_retry_fires_for_coder_after_plan_approval
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_exec_retry.py::TestHandleWorkflowErrorPostPhaseTransition::test_retry_fires_for_coder_after_plan_approval changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_exec_retry_usage_limits.py::TestHandleWorkflowErrorUsageLimitPrecedence::test_transient_429_not_a_usage_limit_match_still_retries
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_exec_retry_usage_limits.py::TestHandleWorkflowErrorUsageLimitPrecedence::test_transient_429_not_a_usage_limit_match_still_retries changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_exec_retry_usage_limits.py::TestHandleWorkflowErrorUsageLimitPrecedence::test_fallback_allowed_to_different_non_disabled_provider
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_exec_retry_usage_limits.py::TestHandleWorkflowErrorUsageLimitPrecedence::test_fallback_allowed_to_different_non_disabled_provider changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_exec_retry_usage_limits.py::TestHandleWorkflowErrorUsageLimitPrecedence::test_fallback_allowed_when_fallback_provider_carries_soft_disable
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_exec_retry_usage_limits.py::TestHandleWorkflowErrorUsageLimitPrecedence::test_fallback_allowed_when_fallback_provider_carries_soft_disable changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_exec_retry_usage_limits.py::TestHandleWorkflowErrorUsageLimitPrecedence::test_known_codex_attempt_does_not_scan_quoted_claude_limit_prose
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_exec_retry_usage_limits.py::TestHandleWorkflowErrorUsageLimitPrecedence::test_known_codex_attempt_does_not_scan_quoted_claude_limit_prose changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_exec_retry_workspace.py::TestHandleWorkflowErrorPreserveWorkspace::test_preserve_workspace_skips_prepare_on_retry
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_exec_retry_workspace.py::TestHandleWorkflowErrorPreserveWorkspace::test_preserve_workspace_skips_prepare_on_retry changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_exec_retry_workspace.py::TestHandleWorkflowErrorPreserveWorkspace::test_preserve_workspace_skips_prepare_on_fallback
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_exec_retry_workspace.py::TestHandleWorkflowErrorPreserveWorkspace::test_preserve_workspace_skips_prepare_on_fallback changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_exec_retry_workspace.py::TestHandleWorkflowErrorPreserveWorkspace::test_default_preserve_workspace_false_still_calls_prepare
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_exec_retry_workspace.py::TestHandleWorkflowErrorPreserveWorkspace::test_default_preserve_workspace_false_still_calls_prepare changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_exec_retry_workspace.py::TestHandleWorkflowErrorGrokRetryDeadline::test_real_grok_defaults_retry_once_per_invocation_then_exhaust
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_exec_retry_workspace.py::TestHandleWorkflowErrorGrokRetryDeadline::test_real_grok_defaults_retry_once_per_invocation_then_exhaust changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_failed_fork_admission.py::TestFailedForkParentAdmission::test_runner_admits_and_claims_real_workspace_for_failed_fork_parent
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_failed_fork_admission.py::TestFailedForkParentAdmission::test_runner_admits_and_claims_real_workspace_for_failed_fork_parent changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_deferred_workspace_flow.py::TestDeferredWorkspaceFlow::test_runner_slot_only_deferred_wait_gates_then_claims_workspace[wait_info0-0-None]
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_runner_deferred_workspace_flow.py::TestDeferredWorkspaceFlow::test_runner_slot_only_deferred_wait_gates_then_claims_workspace[wait_info0-0-None] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_deferred_workspace_flow.py::TestDeferredWorkspaceFlow::test_runner_slot_only_deferred_wait_gates_then_claims_workspace[wait_info1-None-20]
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_runner_deferred_workspace_flow.py::TestDeferredWorkspaceFlow::test_runner_slot_only_deferred_wait_gates_then_claims_workspace[wait_info1-None-20] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_deferred_workspace_flow.py::TestDeferredWorkspaceFlow::test_deferred_wait_gates_before_claim_and_prepares_claimed_workspace[None]
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_runner_deferred_workspace_flow.py::TestDeferredWorkspaceFlow::test_deferred_wait_gates_before_claim_and_prepares_claimed_workspace[None] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_deferred_workspace_flow.py::TestDeferredWorkspaceFlow::test_deferred_wait_gates_before_claim_and_prepares_claimed_workspace[hostile ambient value]
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_runner_deferred_workspace_flow.py::TestDeferredWorkspaceFlow::test_deferred_wait_gates_before_claim_and_prepares_claimed_workspace[hostile ambient value] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_deferred_workspace_flow.py::TestDeferredWorkspaceFlow::test_incomplete_clan_fork_expands_after_wait_before_slot_and_claim
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_runner_deferred_workspace_flow.py::TestDeferredWorkspaceFlow::test_incomplete_clan_fork_expands_after_wait_before_slot_and_claim changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_deferred_workspace_flow.py::TestDeferredWorkspaceFlow::test_combined_wait_runs_dependencies_then_gate_then_claim
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_runner_deferred_workspace_flow.py::TestDeferredWorkspaceFlow::test_combined_wait_runs_dependencies_then_gate_then_claim changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_deferred_workspace_flow.py::TestDeferredWorkspaceFlow::test_home_mode_deferred_wait_keeps_directory_workspace
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_runner_deferred_workspace_flow.py::TestDeferredWorkspaceFlow::test_home_mode_deferred_wait_keeps_directory_workspace changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_deferred_workspace_outcomes.py::TestDeferredWorkspaceOutcomes::test_repeat_stop_exits_before_workspace_claim_and_run_loop
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_runner_deferred_workspace_outcomes.py::TestDeferredWorkspaceOutcomes::test_repeat_stop_exits_before_workspace_claim_and_run_loop changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_deferred_workspace_outcomes.py::TestDeferredWorkspaceOutcomes::test_deferred_workspace_without_extracted_wait_still_claims_real_workspace
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_runner_deferred_workspace_outcomes.py::TestDeferredWorkspaceOutcomes::test_deferred_workspace_without_extracted_wait_still_claims_real_workspace changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_deferred_workspace_outcomes.py::TestDeferredWorkspaceOutcomes::test_bead_claim_failure_writes_error_and_skips_model_execution
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_runner_deferred_workspace_outcomes.py::TestDeferredWorkspaceOutcomes::test_bead_claim_failure_writes_error_and_skips_model_execution changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_deferred_workspace_outcomes.py::TestDeferredWorkspaceOutcomes::test_bead_environment_mismatch_writes_error_and_skips_model_execution
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_runner_deferred_workspace_outcomes.py::TestDeferredWorkspaceOutcomes::test_bead_environment_mismatch_writes_error_and_skips_model_execution changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_deferred_workspace_outcomes.py::TestDeferredWorkspaceOutcomes::test_launch_without_bead_never_invokes_claim_helper
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_runner_deferred_workspace_outcomes.py::TestDeferredWorkspaceOutcomes::test_launch_without_bead_never_invokes_claim_helper changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_retry_loop.py::TestRetryLoop::test_no_retry_when_config_is_none
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_runner_retry_loop.py::TestRetryLoop::test_no_retry_when_config_is_none changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_retry_loop.py::TestRetryLoop::test_non_retryable_error_raises_immediately
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_runner_retry_loop.py::TestRetryLoop::test_non_retryable_error_raises_immediately changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_retry_loop.py::TestRetryLoop::test_retry_on_retryable_error
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_runner_retry_loop.py::TestRetryLoop::test_retry_on_retryable_error changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_retry_loop.py::TestRetryLoop::test_retry_state_written_during_wait
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_runner_retry_loop.py::TestRetryLoop::test_retry_state_written_during_wait changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_retry_loop.py::TestRetryLoop::test_retry_state_deleted_on_completion
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_runner_retry_loop.py::TestRetryLoop::test_retry_state_deleted_on_completion changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_retry_loop.py::TestRetryLoop::test_fallback_model_tried_after_max_retries
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_runner_retry_loop.py::TestRetryLoop::test_fallback_model_tried_after_max_retries changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_retry_loop.py::TestRetryLoop::test_was_killed_during_wait_aborts_retry
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_runner_retry_loop.py::TestRetryLoop::test_was_killed_during_wait_aborts_retry changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_retry_loop.py::TestRetryLoop::test_done_json_includes_retry_metadata
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_runner_retry_loop.py::TestRetryLoop::test_done_json_includes_retry_metadata changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_retry_loop.py::TestRetryLoop::test_no_retry_metadata_when_no_retries
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_runner_retry_loop.py::TestRetryLoop::test_no_retry_metadata_when_no_retries changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_retry_loop.py::TestRetryLoop::test_cross_provider_retry_uses_fallback_config
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_runner_retry_loop.py::TestRetryLoop::test_cross_provider_retry_uses_fallback_config changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_agent_is_admitted_before_workspace_preparation
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_agent_is_admitted_before_workspace_preparation changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_admitted_root_is_counted_when_workspace_preparation_fails
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_admitted_root_is_counted_when_workspace_preparation_fails changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_no_wait_runner_records_run_started_at_before_execution
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_no_wait_runner_records_run_started_at_before_execution changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/ace/tui/test_agent_archive_column_actions_interaction.py::test_J_and_K_switch_pulse_and_list_focus_without_moving_the_inbox
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/tests/ace/tui/_agent_archive_column_helpers.py:78: RuntimeWarning: coroutine 'AgentMetadataPagerMixin._open_agent_metadata_pager' was never awaited
    by_container.setdefault(row["container_key"], []).append(row)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_runner_persists_sdd_base_sha_before_execution
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_runner_persists_sdd_base_sha_before_execution changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/ace/tui/test_agent_archive_column_actions_list.py::test_scope_token_is_stripped_before_every_corpus_call
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/src/sase/ace/tui/util/pump_tasks.py:94: RuntimeWarning: coroutine 'open_archive_chooser.<locals>._hydrate_and_present' was never awaited
    registry_names = set()
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_runner_populates_multi_agent_prompt_file_from_env
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_runner_populates_multi_agent_prompt_file_from_env changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_error_after_slot_admission_records_run_started_at
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_error_after_slot_admission_records_run_started_at changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_linked_repo_prep_failure_stops_before_execution
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_linked_repo_prep_failure_stops_before_execution changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_killed_while_waiting_does_not_record_run_started_at
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_killed_while_waiting_does_not_record_run_started_at changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_runner_passes_recorded_run_started_at_to_runtime_formatter
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_runner_passes_recorded_run_started_at_to_runtime_formatter changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_system_exit_from_execution_writes_failure_marker_and_notifies
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_system_exit_from_execution_writes_failure_marker_and_notifies changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_home_mode_running_marker_cleanup_updates_artifact_index
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_home_mode_running_marker_cleanup_updates_artifact_index changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/ace/tui/test_agent_archive_controller_lookup.py::test_lookup_miss_clears_pending_and_publishes_missing
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/nodes.py:286: RuntimeWarning: coroutine '_run_archive_request' was never awaited
    def iter_parents(self) -> Iterator[Node]:
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/ace/tui/test_agent_archive_controller_prewarm.py::test_complete_idle_prewarms_once_and_idle_tick_skips_compile
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/threading.py:362: RuntimeWarning: coroutine '_run_archive_request' was never awaited
    waiter = _allocate_lock()
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_bead_cancel_boot.py::test_a_cancel_after_the_dispatch_stops_the_runner_at_boot
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_bead_cancel_boot.py::test_a_cancel_after_the_dispatch_stops_the_runner_at_boot changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_bead_cancel_boot.py::test_a_person_may_launch_on_a_canceled_bead_again
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_bead_cancel_boot.py::test_a_person_may_launch_on_a_canceled_bead_again changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_bead_cancel_boot.py::test_a_cancel_during_an_automatic_recovery_stops_it_at_boot
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_bead_cancel_boot.py::test_a_cancel_during_an_automatic_recovery_stops_it_at_boot changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_bead_cancel_boot.py::test_a_recovery_that_a_person_asks_for_runs_after_the_cancel
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_bead_cancel_boot.py::test_a_recovery_that_a_person_asks_for_runs_after_the_cancel changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_bead_cancel_runner.py::test_canceling_an_epic_wakes_none_of_its_waiting_agents
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_bead_cancel_runner.py::test_canceling_an_epic_wakes_none_of_its_waiting_agents changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_bead_cancel_runner.py::test_a_cancel_in_the_runner_queue_stops_the_start
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_bead_cancel_runner.py::test_a_cancel_in_the_runner_queue_stops_the_start changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_bead_cancel_runner.py::test_a_waiter_on_another_bead_still_starts
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_bead_cancel_runner.py::test_a_waiter_on_another_bead_still_starts changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_bead_cancel_runner.py::test_a_provider_error_is_not_retried[before the wait]
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_bead_cancel_runner.py::test_a_provider_error_is_not_retried[before the wait] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_bead_cancel_runner.py::test_a_provider_error_is_not_retried[during the wait]
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_bead_cancel_runner.py::test_a_provider_error_is_not_retried[during the wait] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_bead_cancel_runner.py::test_a_provider_error_is_not_retried[fallback]
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_bead_cancel_runner.py::test_a_provider_error_is_not_retried[fallback] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/axe/test_axe_chop_batch_store.py::test_stale_and_live_ownership
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/tests/axe/test_axe_chop_batch_store.py:220: DeprecationWarning: This process (pid=3280422) is multi-threaded, use of fork() may lead to deadlocks in the child.
    pid = os.fork()

tests/axe/test_run_agent_exec_attempts_integration.py::test_retry_branch_snapshots_failed_attempt
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/axe/test_run_agent_exec_attempts_integration.py::test_retry_branch_snapshots_failed_attempt changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/axe/test_run_agent_exec_attempts_integration.py::test_retry_branch_releases_attempt_continuation_pointers
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/axe/test_run_agent_exec_attempts_integration.py::test_retry_branch_releases_attempt_continuation_pointers changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/axe/test_run_agent_exec_attempts_integration.py::test_fallback_branch_releases_attempt_continuation_pointers
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/axe/test_run_agent_exec_attempts_integration.py::test_fallback_branch_releases_attempt_continuation_pointers changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/axe/test_run_agent_exec_attempts_integration.py::test_fallback_branch_snapshots_with_primary_model_marker
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/axe/test_run_agent_exec_attempts_integration.py::test_fallback_branch_snapshots_with_primary_model_marker changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_bead_stop_finish.py::test_a_killed_runner_says_whether_the_cancel_stopped_it[at work-True]
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_bead_stop_finish.py::test_a_killed_runner_says_whether_the_cancel_stopped_it[at work-True] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_bead_stop_finish.py::test_a_killed_runner_says_whether_the_cancel_stopped_it[at work-False]
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_bead_stop_finish.py::test_a_killed_runner_says_whether_the_cancel_stopped_it[at work-False] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_bead_stop_finish.py::test_a_killed_runner_says_whether_the_cancel_stopped_it[waiting to retry-True]
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_bead_stop_finish.py::test_a_killed_runner_says_whether_the_cancel_stopped_it[waiting to retry-True] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_bead_stop_finish.py::test_a_killed_runner_says_whether_the_cancel_stopped_it[waiting to retry-False]
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_bead_stop_finish.py::test_a_killed_runner_says_whether_the_cancel_stopped_it[waiting to retry-False] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_role_grant_lifecycle.py::test_the_loop_ends_a_grant_before_it_finalizes[False]
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_role_grant_lifecycle.py::test_the_loop_ends_a_grant_before_it_finalizes[False] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_role_grant_lifecycle.py::test_the_loop_ends_a_grant_before_it_finalizes[True]
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_role_grant_lifecycle.py::test_the_loop_ends_a_grant_before_it_finalizes[True] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/completion/test_zsh_smoke.py: 19 warnings
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/pty.py:66: DeprecationWarning: This process (pid=3280422) is multi-threaded, use of forkpty() may lead to deadlocks in the child.
    pid, fd = os.forkpty()

tests/sdd/test_artifact_link_event_acceptance_process_death.py::test_real_killed_publisher_process_leaves_no_corrupt_object_and_recovers
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/tests/sdd/test_artifact_link_event_acceptance_process_death.py:57: DeprecationWarning: This process (pid=3280664) is multi-threaded, use of fork() may lead to deadlocks in the child.
    child = os.fork()

tests/test_run_agent_runner_bootstrap_errors.py::test_preprocessing_failure_records_failed_done_and_finalizes
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_run_agent_runner_bootstrap_errors.py::test_preprocessing_failure_records_failed_done_and_finalizes changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_run_agent_runner_bootstrap_errors.py::test_refreshed_bootstrap_preserves_phase_launch_metadata
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_run_agent_runner_bootstrap_errors.py::test_refreshed_bootstrap_preserves_phase_launch_metadata changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_run_agent_runner_bootstrap_errors.py::test_user_kill_during_bootstrap_preserves_exit_and_skips_error_recording
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_run_agent_runner_bootstrap_errors.py::test_user_kill_during_bootstrap_preserves_exit_and_skips_error_recording changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_run_agent_runner_clan_summary_refresh.py::test_successful_post_preparation_summary_survives_later_metadata_write
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_run_agent_runner_clan_summary_refresh.py::test_successful_post_preparation_summary_survives_later_metadata_write changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_run_agent_runner_clan_summary_refresh.py::test_unsuccessful_post_preparation_summary_keeps_earlier_success
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_run_agent_runner_clan_summary_refresh.py::test_unsuccessful_post_preparation_summary_keeps_earlier_success changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_run_agent_runner_clan_summary_refresh.py::test_failed_task_refresh_keeps_the_card_when_the_record_is_unreadable
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_run_agent_runner_clan_summary_refresh.py::test_failed_task_refresh_keeps_the_card_when_the_record_is_unreadable changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/test_run_agent_runner_clan_summary_refresh.py::test_successful_refresh_upgrades_a_first_fallback_everywhere
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/test_run_agent_runner_clan_summary_refresh.py::test_successful_refresh_upgrades_a_first_fallback_everywhere changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/ace/tui/test_launchable_mru.py::test_launch_marks_pending_synchronously
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/src/sase/ace/tui/actions/agent_workflow/_launch_submit_helpers.py:161: RuntimeWarning: coroutine 'schedule_submit_time_vcs_replay.<locals>.record_off_thread' was never awaited
    task = spawn_pump_free_task(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/footprint/test_tui.py::test_bump_resets_cached_state_after_fork
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/tests/footprint/test_tui.py:110: DeprecationWarning: This process (pid=3281192) is multi-threaded, use of fork() may lead to deadlocks in the child.
    child = os.fork()

tests/history/test_continuation_replay_hydration_retry.py::test_retry_then_fork_replay_end_to_end
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1014: RuntimeWarning: tests/history/test_continuation_replay_hydration_retry.py::test_retry_then_fork_replay_end_to_end changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11' to '<deleted>'; restored it.
    next(it)

tests/ace/tui/test_dismissed_index_startup_sync.py::test_start_post_mount_background_loads_schedules_dismissed_sync_once
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/src/sase/ace/tui/actions/_launchable_mru.py:308: RuntimeWarning: coroutine 'Timer._run_timer' was never awaited
    log.debug("Launchable MRU tick not armed", exc_info=True)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
============================= slowest 20 durations =============================
178.98s call     tests/fakey/test_reboot_e2e.py::test_everybody_comes_back_in_their_place[shutdown]
138.08s call     tests/tool/test_nested_stage_recording.py::test_child_pytest_of_a_stageless_run_records_no_stage_rows
112.16s call     tests/fakey/test_reboot_command_e2e.py::test_a_planned_reboot_brings_everybody_back_once
103.10s call     tests/fakey/test_reboot_command_e2e.py::test_whoever_is_stopped_or_held_stays_down
87.29s call     tests/fakey/test_reboot_trouble_e2e.py::test_an_epic_from_an_older_sase_is_relaunched_once
82.76s call     tests/test_check_feature_flags_tool_run.py::test_main_static_on_repo_exits_zero
77.54s call     tests/history/test_continuation_replay_hydration_basic.py::test_hundred_handoff_from_final_monitor_result_grows_linearly
66.15s call     tests/test_contract_manifest.py::test_contract_manifest_matches_marker_selection
64.79s call     tests/fakey/test_reboot_trouble_e2e.py::test_a_job_that_dies_anywhere_starts_nobody_twice[next-boot]
62.96s call     tests/test_launch_request_staging.py::test_typed_plan_and_continuation_survive_adoption
60.19s call     tests/fakey/test_reboot_e2e.py::test_everybody_comes_back_in_their_place[power-cut]
60.09s call     tests/fakey/test_bead_change_e2e.py::test_a_change_during_a_prepared_completion_goes_to_an_agent_first
59.65s call     tests/fakey/test_reboot_pause_e2e.py::test_two_crashes_and_a_second_boot_do_not_replay_work
59.49s call     tests/fakey/test_reboot_trouble_e2e.py::test_a_job_that_dies_anywhere_starts_nobody_twice[next-tick]
57.82s call     tests/continuation/test_launch_local_capture_chain.py::test_twenty_launch_agent_monitor_cycles_keep_only_local_authored_text
55.67s call     tests/fakey/test_reboot_command_e2e.py::test_a_monitor_commit_ends_before_the_reboot
55.48s call     tests/fakey/test_reboot_pause_e2e.py::test_planned_pause_preserves_the_whole_workspace
54.82s call     tests/fakey/test_reboot_command_e2e.py::test_a_reboot_that_does_not_happen_continues_everybody[ignored]
54.78s call     tests/fakey/test_reboot_command_e2e.py::test_a_killed_command_is_undone_by_the_job[pause]
52.98s call     tests/fakey/test_reboot_e2e.py::test_a_cut_off_command_is_handed_over_once[shutdown]
=========================== short test summary info ============================
FAILED tests/test_run_agent_wait_resume.py::test_a_queue_edited_while_parked_comes_back_as_it_was
FAILED tests/test_runner_slots.py::test_multiplier_waiter_projects_resolved_admission_limit
FAILED tests/test_runner_slots.py::test_fraction_waiter_tracks_live_limit_without_rewriting_the_budget
FAILED tests/ace/tui/widgets/test_queue_capacity_multiplier_display.py::test_agent_row_renders_multiplier_badge
FAILED tests/ace/tui/widgets/test_queue_capacity_multiplier_display.py::test_queued_row_renders_multiplier_badge
FAILED tests/ace/tui/widgets/test_queue_capacity_multiplier_display.py::test_detail_header_shows_multiplier_budget_and_resolved_units
FAILED tests/ace/tui/widgets/test_queue_capacity_multiplier_display.py::test_queue_ladder_entry_badges_multiplier
FAILED tests/ace/tui/widgets/test_queue_capacity_multiplier_display.py::test_loaded_multiplier_renders_badge_and_header
FAILED tests/ace/tui/widgets/test_queue_capacity_multiplier_display.py::test_queue_ladder_entry_badges_implicit_multiplier
FAILED tests/ace/tui/widgets/test_queue_capacity_multiplier_display.py::test_waiting_digests_show_loaded_multiplier
FAILED tests/ace/tui/widgets/test_queue_capacity_multiplier_display.py::test_badge_stars_the_units_in_the_colour_of_the_number[0.6-32.0-c19.2*-#87AFD7]
FAILED tests/ace/tui/widgets/test_queue_capacity_multiplier_display.py::test_badge_stars_the_units_in_the_colour_of_the_number[0.3333333333333333-32.0-c10.67*-#87AFD7]
FAILED tests/ace/tui/widgets/test_queue_capacity_multiplier_display.py::test_badge_stars_the_units_in_the_colour_of_the_number[0.1-32.0-c3.2*-#87AFD7]
FAILED tests/ace/tui/widgets/test_queue_capacity_multiplier_display.py::test_badge_stars_the_units_in_the_colour_of_the_number[1.15-3.0-c3.45*-#FFD700]
FAILED tests/ace/tui/widgets/test_queue_lanes.py::test_header_converts_and_joins_multiplier_waiters[32.0-specs2-3 queued (1 c20, 2 c19)-3 queued (3 c*)]
FAILED tests/ace/tui/widgets/test_queue_lanes.py::test_header_converts_and_joins_multiplier_waiters[8.0-specs6-5 queued (1 c6, 1 c5, 2 c4, 1 c3)-5 queued (5 c*)]
FAILED tests/ace/tui/widgets/test_queue_lanes.py::test_header_converts_and_joins_multiplier_waiters[32.0-specs8-6 queued (3 c32, 1 c19, 2 c16)-6 queued (3 c32, 3 c*)]
FAILED tests/ace/tui/widgets/test_queue_lanes.py::test_header_gold_follows_displayed_whole_units[False]
FAILED tests/ace/tui/widgets/test_queue_lanes.py::test_header_gold_follows_displayed_whole_units[True]
FAILED tests/ace/tui/widgets/test_queue_lanes.py::test_folded_star_turns_blue_when_floored_multiplier_no_longer_exceeds_limit
FAILED tests/ace/tui/test_app_import_budget.py::test_tui_app_import_stays_under_startup_budget
FAILED tests/test_approve_options_modal_state.py::test_c_key_sets_and_submits_capacity[.6x-capacity1-0.6x (19.2 units now)-approve]
FAILED tests/test_approve_options_modal_state.py::test_c_key_sets_and_submits_capacity[.6x-capacity1-0.6x (19.2 units now)-tale]
FAILED tests/test_approve_options_modal_state.py::test_c_key_sets_and_submits_capacity[.6x-capacity1-0.6x (19.2 units now)-epic]
FAILED tests/test_approve_options_modal_state.py::test_c_key_sets_and_submits_capacity[.6x-capacity1-0.6x (19.2 units now)-legend]
FAILED tests/test_queue_directive.py::test_the_admission_limit_resolves_and_lifts_an_authored_budget[None-1.5-1.0-5.0-7.5]
FAILED tests/test_queue_directive.py::test_multiplier_units_are_the_rounded_product_or_unknown[0.6-32-19.2]
FAILED tests/test_queue_directive.py::test_multiplier_units_are_the_rounded_product_or_unknown[0.1-32-3.2]
FAILED tests/test_queue_directive.py::test_multiplier_units_are_the_rounded_product_or_unknown[1.15-3.0-3.45]
FAILED tests/test_queue_directive.py::test_multiplier_units_are_the_rounded_product_or_unknown[1.5-5.0-7.5]
FAILED tests/test_queue_directive.py::test_multiplier_units_are_the_rounded_product_or_unknown[0.3333333333333333-32-10.67]
FAILED tests/test_queue_directive.py::test_multiplier_units_are_the_rounded_product_or_unknown[0.05125-20-1.03]
FAILED tests/ace/tui/widgets/test_agent_display_hint_cache.py::test_a_share_that_rounds_the_same_still_replaces_the_cached_explanation
FAILED tests/ace/tui/widgets/test_agent_queue_field.py::test_the_field_explains_the_number_on_the_row[True-0.6-19.2-c19.2*-19.2* = 0.6x of the machine limit 32]
FAILED tests/ace/tui/widgets/test_agent_queue_field.py::test_the_field_explains_the_number_on_the_row[True-0.3333333333333333-10.67-c10.67*-10.67* = 1/3 of the machine limit 32]
FAILED tests/ace/tui/widgets/test_agent_queue_field.py::test_the_field_explains_the_number_on_the_row[True-0.1-4.0-c3.2*-3.2* = 0.1x of the machine limit 32 \xb7 raised to 4 to fit its weight]
FAILED tests/ace/tui/widgets/test_agent_queue_field.py::test_the_field_explains_the_number_on_the_row[False-0.6-19.2-c19.2*-19.2* = 0.6x of the machine limit 32]
FAILED tests/ace/tui/widgets/test_agent_queue_field.py::test_the_field_explains_the_number_on_the_row[False-0.3333333333333333-10.67-c10.67*-10.67* = 1/3 of the machine limit 32]
FAILED tests/ace/tui/widgets/test_agent_queue_field.py::test_the_field_explains_the_number_on_the_row[False-0.1-4.0-c3.2*-3.2* = 0.1x of the machine limit 32 \xb7 raised to 4 to fit its weight]
FAILED tests/ace/tui/widgets/test_agent_queue_field.py::test_a_finished_row_shows_only_what_it_was_launched_with[DONE]
FAILED tests/ace/tui/widgets/test_agent_queue_field.py::test_a_finished_row_shows_only_what_it_was_launched_with[FAILED]
FAILED tests/ace/tui/widgets/test_agent_queue_field.py::test_waiting_rows_show_only_settings_that_were_set[overrides0-own limit 19.2* = 0.6x of the machine limit 32]
FAILED tests/ace/tui/widgets/test_agent_queue_field.py::test_waiting_rows_show_only_settings_that_were_set[overrides2-needs 4 units \xb7 own limit 4, raised from 3.2* to fit its weight \xb7 3.2* = 0.1x of the machine limit 32]
FAILED tests/ace/tui/widgets/test_agent_queue_field.py::test_long_text_wraps_under_the_value_column[share-False-56]
FAILED tests/ace/tui/widgets/test_agent_queue_field.py::test_long_text_wraps_under_the_value_column[share-True-56]
FAILED tests/ace/tui/widgets/test_clan_queue_budget.py::test_the_card_explains_each_known_share_in_the_order_of_the_counts[budgets4-lines4]
FAILED tests/test_bead/test_work_queue_capacity.py::test_a_multiplier_above_every_weight_raises_nothing
FAILED tests/test_bead/test_work_queue_capacity.py::test_a_multiplier_reports_a_raise_without_writing_it[role]
FAILED tests/test_bead/test_work_queue_capacity.py::test_a_multiplier_reports_a_raise_without_writing_it[macro]
FAILED tests/test_bead/test_cli_work_epic_dry_run.py::test_work_dry_run_summarizes_a_multiplier_capacity
=== 50 failed, 75747 passed, 26 skipped, 208 warnings in 2240.04s (0:37:20) ====
error: recipe `test-scoped` failed on line 779 with exit code 1
error: recipe `check` failed on line 1067 with exit code 1
failed  exit=1  duration=3943280ms
unattrib  20m 43s
triage test (scoped): 23 NEW stopped
NEW test (scoped): FAILED tests/test_bead/test_work_queue_capacity.py::test_a_multiplier_above_every_weight_raises_nothing — recorded evidence; no owner
NEW test (scoped): FAILED tests/test_queue_directive.py::test_multiplier_units_are_the_rounded_product_or_unknown[0.6-32-19.2] — recorded evidence; no owner
NEW test (scoped): FAILED tests/test_run_agent_wait_resume.py::test_a_queue_edited_while_parked_comes_back_as_it_was — recorded evidence; no owner
NEW test (scoped): FAILED tests/ace/tui/widgets/test_queue_capacity_multiplier_display.py::test_agent_row_renders_multiplier_badge — recorded evidence; no owner
NEW test (scoped): FAILED tests/ace/tui/widgets/test_clan_queue_budget.py::test_the_card_explains_each_known_share_in_the_order_of_the_counts[budgets4-lines4] — recorded evidence; no owner
NEW test (scoped): FAILED tests/test_bead/test_cli_work_epic_dry_run.py::test_work_dry_run_summarizes_a_multiplier_capacity — recorded evidence; no owner
NEW test (scoped): FAILED tests/ace/tui/widgets/test_queue_capacity_multiplier_display.py::test_loaded_multiplier_renders_badge_and_header — recorded evidence; no owner
NEW test (scoped): FAILED tests/ace/tui/widgets/test_queue_lanes.py::test_folded_star_turns_blue_when_floored_multiplier_no_longer_exceeds_limit — recorded evidence; no owner
NEW test (scoped): FAILED tests/ace/tui/widgets/test_queue_lanes.py::test_header_gold_follows_displayed_whole_units[False] — recorded evidence; no owner
NEW test (scoped): FAILED tests/ace/tui/widgets/test_agent_queue_field.py::test_long_text_wraps_under_the_value_column[share-False-56] — recorded evidence; no owner
verdict: new_failures — 23 NEW; exit 1

