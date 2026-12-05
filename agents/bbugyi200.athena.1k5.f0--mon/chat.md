# Chat History - ace-run (1k5.f0--mon)

- **TIMESTAMP:** 2026-12-05 13:56:10 EST
- **MODEL:** muse/muse-spark-1.3-contributor
- **AGENT:** 1k5.f0--mon

## Prompt

sase monitor start --command 'sase tool run check' --reason 'Finish check join for unobserved_sidecar_cutover implementation'

## Response

sase tool run 6e4f6ee1ab5faf521577881fc3222b5d
[validate_sase_core_rs_version] sase-core checkout is ahead of sase's compatibility window: source version 0.46.2 from /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/sase/repos/linked/sase-core/Cargo.toml does not satisfy `sase`'s `sase-core-rs==0.44.2` dependency in pyproject.toml. No action is needed: editable installs build from the checkout regardless, and `tools/ratchet_core_pin` moves the published pin on the release branch at release time.
[validate_sase_core_rs] installed sase-core-rs distribution version 0.46.1 disagrees with the /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/sase/repos/linked/sase-core/Cargo.toml checkout version 0.46.2; the checkout moved and the extension was not rebuilt. Run `just install-venv`.
[core-source] linked sase-core source changed since the extension was built; flagging an extension rebuild.
[setup] Note: the sase-core checkout is ahead of the published sase-core-rs pin in pyproject.toml; dev installs build from /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/sase/repos/linked/sase-core regardless. This is normal — the release-branch reconciler ratchets the published pin at release time, so no action is needed here.
[setup] Rebuilding sase_core_rs: linked sase-core source changed since the extension was built.
[validate_sase_core_rs_version] sase-core checkout is ahead of sase's compatibility window: source version 0.46.2 from /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/sase/repos/linked/sase-core/Cargo.toml does not satisfy `sase`'s `sase-core-rs==0.44.2` dependency in pyproject.toml. No action is needed: editable installs build from the checkout regardless, and `tools/ratchet_core_pin` moves the published pin on the release branch at release time.
[rust-install] Note: the sase-core checkout is ahead of the published sase-core-rs pin in pyproject.toml; dev builds from /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/sase/repos/linked/sase-core ignore it. This is normal — the release-branch reconciler ratchets the published pin at release time, so no action is needed here.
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
🍹 Building a mixed python/rust project
🐍 Found CPython 3.14 at /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/bin/python
🔗 Found pyo3 bindings with abi3-py3.12 support
📡 Using build options features from pyproject.toml
   Compiling proc-macro2 v1.0.106
   Compiling unicode-ident v1.0.24
   Compiling quote v1.0.45
   Compiling libc v0.2.186
   Compiling cfg-if v1.0.4
   Compiling shlex v1.3.0
   Compiling find-msvc-tools v0.1.9
   Compiling zerocopy v0.8.48
   Compiling memchr v2.8.0
   Compiling serde_core v1.0.228
   Compiling autocfg v1.5.0
   Compiling itoa v1.0.18
   Compiling crossbeam-utils v0.8.21
   Compiling once_cell v1.21.4
   Compiling pin-project-lite v0.2.17
   Compiling regex-syntax v0.8.10
   Compiling bytes v1.11.1
   Compiling serde v1.0.228
   Compiling log v0.4.29
   Compiling siphasher v1.0.4
   Compiling zmij v1.0.21
   Compiling version_check v0.9.5
   Compiling cc v1.2.61
   Compiling futures-core v0.3.32
   Compiling num-traits v0.2.19
   Compiling smallvec v1.15.1
   Compiling crossbeam-epoch v0.9.21
   Compiling phf_shared v0.11.3
   Compiling serde_json v1.0.149
   Compiling futures-sink v0.3.32
   Compiling target-lexicon v0.12.16
   Compiling crossbeam-deque v0.8.8
   Compiling aho-corasick v1.1.4
   Compiling stable_deref_trait v1.2.1
   Compiling phf v0.11.3
   Compiling tracing-core v0.1.36
   Compiling futures-channel v0.3.32
   Compiling equivalent v1.0.2
   Compiling hashbrown v0.17.0
   Compiling psm v0.1.24
   Compiling stacker v0.1.25
   Compiling pyo3-build-config v0.22.6
   Compiling getrandom v0.2.17
   Compiling errno v0.3.14
   Compiling mio v1.2.0
   Compiling socket2 v0.6.3
   Compiling syn v2.0.117
   Compiling syn v3.0.9
   Compiling signal-hook-registry v1.4.8
   Compiling rand_core v0.6.4
   Compiling indexmap v2.14.0
   Compiling ring v0.17.14
   Compiling slab v0.4.12
   Compiling ucd-trie v0.1.7
   Compiling tower-service v0.3.3
   Compiling regex-automata v0.4.14
   Compiling futures-task v0.3.32
   Compiling iana-time-zone v0.1.65
   Compiling futures-io v0.3.32
   Compiling pest v2.9.4
   Compiling chrono v0.4.44
   Compiling bitflags v2.11.1
   Compiling bstr v1.13.1
   Compiling generic-array v0.14.7
   Compiling ahash v0.8.12
   Compiling heck v0.5.0
   Compiling httparse v1.10.1
   Compiling untrusted v0.9.0
   Compiling same-file v1.0.6
   Compiling libm v0.2.16
   Compiling litemap v0.8.2
   Compiling writeable v0.6.3
   Compiling walkdir v2.5.0
   Compiling http v1.4.0
   Compiling icu_normalizer_data v2.2.0
   Compiling typenum v1.20.0
   Compiling utf8_iter v1.0.4
   Compiling pest_meta v2.9.4
   Compiling icu_properties_data v2.2.0
   Compiling ppv-lite86 v0.2.21
   Compiling httpdate v1.0.3
   Compiling lazy_static v1.5.0
   Compiling rand_chacha v0.3.1
   Compiling tower-layer v0.3.3
   Compiling parking_lot_core v0.9.12
   Compiling serde_derive v1.0.228
   Compiling synstructure v0.13.2
   Compiling tokio-macros v2.7.0
   Compiling zerovec-derive v0.11.3
   Compiling tracing-attributes v0.1.31
   Compiling displaydoc v0.2.5
   Compiling futures-macro v0.3.32
   Compiling rand v0.8.6
   Compiling pest_generator v2.9.4
   Compiling regex v1.12.3
   Compiling globset v0.4.19
   Compiling http-body v1.0.1
   Compiling tokio v1.52.2
   Compiling futures-util v0.3.32
   Compiling zerofrom-derive v0.1.7
   Compiling yoke-derive v0.8.2
   Compiling tracing v0.1.44
   Compiling deunicode v1.6.2
   Compiling fnv v1.0.7
   Compiling hashbrown v0.14.5
   Compiling ignore v0.4.32
   Compiling parse-zoneinfo v0.3.1
   Compiling http v0.2.12
   Compiling humansize v2.1.3
   Compiling phf_generator v0.11.3
   Compiling zerofrom v0.1.7
   Compiling pest_derive v2.9.4
   Compiling slug v0.1.6
   Compiling phf_codegen v0.11.3
   Compiling encoding_rs v0.8.35
   Compiling vcpkg v0.2.15
   Compiling yoke v0.8.2
   Compiling anstyle v1.0.14
   Compiling either v1.19.0
   Compiling sync_wrapper v1.0.2
   Compiling chrono-tz-build v0.3.0
   Compiling zerovec v0.11.6
   Compiling zerotrie v0.2.4
   Compiling percent-encoding v2.3.2
   Compiling globwalk v0.9.1
   Compiling rustls v0.21.12
   Compiling pkg-config v0.3.33
   Compiling clap_lex v1.1.1
   Compiling chrono-tz v0.9.0
   Compiling rayon-core v1.13.0
   Compiling scopeguard v1.2.0
   Compiling thiserror v1.0.69
   Compiling ryu v1.0.23
   Compiling unicode-segmentation v1.13.3
   Compiling form_urlencoded v1.2.2
   Compiling clap_builder v4.6.7
   Compiling libsqlite3-sys v0.30.1
   Compiling lock_api v0.4.14
   Compiling tinystr v0.8.3
   Compiling potential_utf v0.1.5
   Compiling json5 v0.4.1
   Compiling crypto-common v0.1.7
   Compiling block-buffer v0.10.4
   Compiling thiserror-impl v1.0.69
   Compiling clap_derive v4.6.7
   Compiling icu_locale_core v2.2.0
   Compiling rustix v1.1.4
   Compiling icu_collections v2.2.0
   Compiling winnow v1.0.4
   Compiling thiserror v2.0.18
   Compiling try-lock v0.2.5
   Compiling powerfmt v0.2.0
   Compiling num-conv v0.2.1
   Compiling getrandom v0.4.2
   Compiling rustversion v1.0.22
   Compiling time-core v0.1.8
   Compiling want v0.3.1
   Compiling toml_parser v1.1.5+spec-1.1.0
   Compiling deranged v0.5.8
   Compiling encoding_rs_io v0.1.8
   Compiling time-macros v0.2.27
   Compiling digest v0.10.7
   Compiling http-body v0.4.6
   Compiling itertools v0.11.0
   Compiling icu_provider v2.2.0
   Compiling http-body-util v0.1.3
   Compiling thiserror-impl v2.0.18
   Compiling colored v2.2.0
   Compiling derive_arbitrary v1.5.0
   Compiling num-integer v0.1.46
   Compiling pyo3-ffi v0.22.6
   Compiling icu_properties v2.2.0
   Compiling tera v1.20.1
   Compiling icu_normalizer v2.2.0
   Compiling sase_workspace_hack v0.1.0 (/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/sase/repos/linked/sase-core/crates/sase_workspace_hack)
   Compiling pyo3-macros-backend v0.22.6
   Compiling rustls-webpki v0.101.7
   Compiling sct v0.7.1
   Compiling toml_datetime v0.7.5+spec-1.1.0
   Compiling serde_spanned v1.1.2
   Compiling memmap2 v0.9.11
   Compiling socket2 v0.5.10
   Compiling grep-matcher v0.1.9
   Compiling home v0.5.12
   Compiling clap v4.6.7
   Compiling mime v0.3.17
   Compiling toml_writer v1.1.3+spec-1.1.0
   Compiling atomic-waker v1.1.2
   Compiling winnow v0.7.15
   Compiling linux-raw-sys v0.12.1
   Compiling cpufeatures v0.2.17
   Compiling time v0.3.47
   Compiling clap-cargo v0.18.3
   Compiling etcetera v0.8.0
   Compiling grep-searcher v0.1.17
   Compiling idna_adapter v1.2.2
   Compiling table_formatter v0.6.1
   Compiling num-bigint v0.4.6
   Compiling rayon v1.12.0
   Compiling arbitrary v1.5.0
   Compiling idna v1.1.0
   Compiling tokio-util v0.7.18
   Compiling tower v0.5.3
   Compiling hyper v1.9.0
   Compiling tokei v15.0.0
   Compiling toml v0.9.12+spec-1.1.0
   Compiling h2 v0.3.27
   Compiling parking_lot v0.12.5
   Compiling dashmap v6.1.0
   Compiling serde_urlencoded v0.7.1
   Compiling hashlink v0.9.1
   Compiling async-trait v0.1.89
   Compiling crossbeam-channel v0.5.17
   Compiling term_size v0.3.2
   Compiling memoffset v0.9.1
   Compiling fastrand v2.4.1
   Compiling base64 v0.22.1
   Compiling tinyvec v1.13.3
   Compiling fallible-iterator v0.3.0
   Compiling base64 v0.21.7
   Compiling unsafe-libyaml v0.2.11
   Compiling fallible-streaming-iterator v0.1.9
   Compiling axum-core v0.4.5
   Compiling hyper-util v0.1.20
   Compiling simple_asn1 v0.6.4
   Compiling tempfile v3.27.0
   Compiling pem v3.0.6
   Compiling url v2.5.8
   Compiling matchers v0.2.0
   Compiling unicode-normalization v0.1.25
   Compiling rustls-pemfile v1.0.4
   Compiling sha2 v0.10.9
   Compiling sha1 v0.10.7
   Compiling async-stream-impl v0.3.6
   Compiling sharded-slab v0.1.7
   Compiling pyo3 v0.22.6
   Compiling serde_path_to_error v0.1.20
   Compiling tracing-log v0.2.0
   Compiling fs2 v0.4.3
   Compiling serde_yaml v0.9.34+deprecated
   Compiling thread_local v1.1.9
   Compiling webpki-roots v0.25.4
   Compiling sync_wrapper v0.1.2
   Compiling matchit v0.7.3
   Compiling unicode-casefold v0.2.0
   Compiling semver v1.0.28
   Compiling hex v0.4.3
   Compiling ipnet v2.12.0
   Compiling nu-ansi-term v0.50.3
   Compiling unicode-width v0.2.2
   Compiling async-stream v0.3.6
   Compiling jsonwebtoken v9.3.1
   Compiling tokio-rustls v0.24.1
   Compiling tower-http v0.5.2
   Compiling axum v0.7.9
   Compiling indoc v2.0.7
   Compiling unindent v0.2.4
   Compiling tracing-subscriber v0.3.23
   Compiling pyo3-macros v0.22.6
   Compiling hyper v0.14.32
   Compiling hyper-rustls v0.24.2
   Compiling reqwest v0.11.27
   Compiling rusqlite v0.32.1
   Compiling sase_core v0.46.2 (/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/sase/repos/linked/sase-core/crates/sase_core)
   Compiling sase_gateway v0.46.2 (/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/sase/repos/linked/sase-core/crates/sase_gateway)
   Compiling sase_core_py v0.46.2 (/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/sase/repos/linked/sase-core/crates/sase_core_py)
    Finished `release` profile [optimized] target(s) in 14m 25s
📦 Built wheel for abi3 Python ≥ 3.12 to /home/bryan/.sase/cache/sase-core-artifacts/.build-271jbia0/sase_core_rs-0.46.2-cp312-abi3-manylinux_2_39_x86_64.whl
[rust-install] Installing cached sase_core_rs wheel from /home/bryan/.sase/cache/sase-core-artifacts/05dfff3c1ef9acd414ee7bff89e1197321bfc1cae8e307d9a8715363af1006e5/sase_core_rs-0.46.2-cp312-abi3-manylinux_2_39_x86_64.whl.
Resolved 1 package in 1ms
Prepared 1 package in 183ms
Uninstalled 1 package in 3ms
Installed 1 package in 3ms
 - sase-core-rs==0.46.1 (from file:///home/bryan/.sase/cache/sase-core-artifacts/4a4a78eb1198a5453fc1ded12481e4ee7d69da497d16cbe868cfb1fc418dc943/sase_core_rs-0.46.1-cp312-abi3-manylinux_2_39_x86_64.whl)
 + sase-core-rs==0.46.2 (from file:///home/bryan/.sase/cache/sase-core-artifacts/05dfff3c1ef9acd414ee7bff89e1197321bfc1cae8e307d9a8715363af1006e5/sase_core_rs-0.46.2-cp312-abi3-manylinux_2_39_x86_64.whl)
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
   Compiling crossbeam-utils v0.8.21
   Compiling serde_core v1.0.228
   Compiling shlex v1.3.0
   Compiling find-msvc-tools v0.1.9
   Compiling regex-syntax v0.8.10
   Compiling siphasher v1.0.4
   Compiling version_check v0.9.5
   Compiling autocfg v1.5.0
   Compiling serde v1.0.228
   Compiling zmij v1.0.21
   Compiling crossbeam-epoch v0.9.21
   Compiling once_cell v1.21.4
   Compiling serde_json v1.0.149
   Compiling crossbeam-deque v0.8.8
   Compiling phf_shared v0.11.3
   Compiling aho-corasick v1.1.4
   Compiling num-traits v0.2.19
   Compiling cc v1.2.61
   Compiling log v0.4.29
   Compiling getrandom v0.2.17
   Compiling ucd-trie v0.1.7
   Compiling iana-time-zone v0.1.65
   Compiling equivalent v1.0.2
   Compiling phf v0.11.3
   Compiling pin-project-lite v0.2.17
   Compiling hashbrown v0.17.0
   Compiling regex-automata v0.4.14
   Compiling psm v0.1.24
   Compiling ppv-lite86 v0.2.21
   Compiling stacker v0.1.25
   Compiling ahash v0.8.12
   Compiling itoa v1.0.18
   Compiling rand_core v0.6.4
   Compiling chrono v0.4.44
   Compiling smallvec v1.15.1
   Compiling bitflags v2.11.1
   Compiling bstr v1.13.1
   Compiling generic-array v0.14.7
   Compiling indexmap v2.14.0
   Compiling regex v1.12.3
   Compiling same-file v1.0.6
   Compiling futures-core v0.3.32
   Compiling libm v0.2.16
   Compiling rand_chacha v0.3.1
   Compiling futures-sink v0.3.32
   Compiling globset v0.4.19
   Compiling errno v0.3.14
   Compiling tracing-core v0.1.36
   Compiling parse-zoneinfo v0.3.1
   Compiling walkdir v2.5.0
   Compiling typenum v1.20.0
   Compiling parking_lot_core v0.9.12
   Compiling rand v0.8.6
   Compiling pest v2.9.4
   Compiling syn v2.0.117
   Compiling syn v3.0.9
   Compiling futures-channel v0.3.32
   Compiling signal-hook-registry v1.4.8
   Compiling hashbrown v0.14.5
   Compiling mio v1.2.0
   Compiling ignore v0.4.32
   Compiling phf_generator v0.11.3
   Compiling socket2 v0.6.3
   Compiling slab v0.4.12
   Compiling futures-task v0.3.32
   Compiling lazy_static v1.5.0
   Compiling futures-io v0.3.32
   Compiling bytes v1.11.1
   Compiling pest_meta v2.9.4
   Compiling serde_derive v1.0.228
   Compiling tokio-macros v2.7.0
   Compiling tracing-attributes v0.1.31
   Compiling phf_codegen v0.11.3
   Compiling futures-macro v0.3.32
   Compiling deunicode v1.6.2
   Compiling scopeguard v1.2.0
   Compiling humansize v2.1.3
   Compiling globwalk v0.9.1
   Compiling futures-util v0.3.32
   Compiling tracing v0.1.44
   Compiling tokio v1.52.2
   Compiling chrono-tz-build v0.3.0
   Compiling lock_api v0.4.14
   Compiling slug v0.1.6
   Compiling pest_generator v2.9.4
   Compiling pkg-config v0.3.33
   Compiling heck v0.5.0
   Compiling thiserror v1.0.69
   Compiling either v1.19.0
   Compiling vcpkg v0.2.15
   Compiling rayon-core v1.13.0
   Compiling percent-encoding v2.3.2
   Compiling unicode-segmentation v1.13.3
   Compiling anstyle v1.0.14
   Compiling chrono-tz v0.9.0
   Compiling clap_lex v1.1.1
   Compiling pest_derive v2.9.4
   Compiling clap_derive v4.6.7
   Compiling libsqlite3-sys v0.30.1
   Compiling crypto-common v0.1.7
   Compiling block-buffer v0.10.4
   Compiling thiserror-impl v1.0.69
   Compiling encoding_rs v0.8.35
   Compiling json5 v0.4.1
   Compiling getrandom v0.4.2
   Compiling rustix v1.1.4
   Compiling clap_builder v4.6.7
   Compiling tower-layer v0.3.3
   Compiling tower-service v0.3.3
   Compiling sync_wrapper v1.0.2
   Compiling winnow v1.0.4
   Compiling digest v0.10.7
   Compiling tokio-util v0.7.18
   Compiling dashmap v6.1.0
   Compiling encoding_rs_io v0.1.8
   Compiling itertools v0.11.0
   Compiling tera v1.20.1
   Compiling tower v0.5.3
   Compiling toml_parser v1.1.5+spec-1.1.0
   Compiling sase_workspace_hack v0.1.0 (/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/sase/repos/linked/sase-core/crates/sase_workspace_hack)
   Compiling clap v4.6.7
   Compiling colored v2.2.0
   Compiling derive_arbitrary v1.5.0
   Compiling serde_spanned v1.1.2
   Compiling toml_datetime v0.7.5+spec-1.1.0
   Compiling memmap2 v0.9.11
   Compiling grep-matcher v0.1.9
   Compiling httparse v1.10.1
   Compiling home v0.5.12
   Compiling linux-raw-sys v0.12.1
   Compiling cpufeatures v0.2.17
   Compiling toml_writer v1.1.3+spec-1.1.0
   Compiling winnow v0.7.15
   Compiling bitflags v1.3.2
   Compiling clap-cargo v0.18.3
   Compiling tokei v15.0.0
   Compiling table_formatter v0.6.1
   Compiling arbitrary v1.5.0
   Compiling rayon v1.12.0
   Compiling grep-searcher v0.1.17
   Compiling etcetera v0.8.0
   Compiling fluent-uri v0.1.4
   Compiling parking_lot v0.12.5
   Compiling hashlink v0.9.1
   Compiling toml v0.9.12+spec-1.1.0
   Compiling serde_repr v0.1.20
   Compiling term_size v0.3.2
   Compiling crossbeam-channel v0.5.17
   Compiling fallible-streaming-iterator v0.1.9
   Compiling unsafe-libyaml v0.2.11
   Compiling tinyvec v1.13.3
   Compiling ryu v1.0.23
   Compiling fastrand v2.4.1
   Compiling fallible-iterator v0.3.0
   Compiling sha1 v0.10.7
   Compiling sha2 v0.10.9
   Compiling lsp-types v0.97.0
   Compiling futures v0.3.32
   Compiling sharded-slab v0.1.7
   Compiling unicode-normalization v0.1.25
   Compiling matchers v0.2.0
   Compiling tracing-log v0.2.0
   Compiling tempfile v3.27.0
   Compiling serde_yaml v0.9.34+deprecated
   Compiling fs2 v0.4.3
   Compiling thread_local v1.1.9
   Compiling hex v0.4.3
   Compiling nu-ansi-term v0.50.3
   Compiling unicode-width v0.2.2
   Compiling semver v1.0.28
   Compiling unicode-casefold v0.2.0
   Compiling tracing-subscriber v0.3.23
   Compiling tower-lsp-server v0.21.1
   Compiling rusqlite v0.32.1
   Compiling sase_core v0.46.2 (/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/sase/repos/linked/sase-core/crates/sase_core)
   Compiling sase_macro_lsp v0.46.2 (/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/sase/repos/linked/sase-core/crates/sase_macro_lsp)
    Finished `dev-update` profile [optimized] target(s) in 3m 11s
[rust-lsp-install] Installing cached LSP binary from /home/bryan/.sase/cache/sase-core-artifacts/8db06b676f2cb25415602a3408dc7927ae90d9b2a999a7a456be86a67f17a43c/sase-macro-lsp.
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
[validate_sase_core_rs_version] sase-core checkout is ahead of sase's compatibility window: source version 0.46.2 from /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/sase/repos/linked/sase-core/Cargo.toml does not satisfy `sase`'s `sase-core-rs==0.44.2` dependency in pyproject.toml. No action is needed: editable installs build from the checkout regardless, and `tools/ratchet_core_pin` moves the published pin on the release branch at release time.
[setup] Note: the sase-core checkout is ahead of the published sase-core-rs pin in pyproject.toml; dev installs build from /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/sase/repos/linked/sase-core regardless. This is normal — the release-branch reconciler ratchets the published pin at release time, so no action is needed here.
.venv/bin/python tools/setup_required_plugins
[setup] Installing required plugin sase-github>=0.2.5.
[setup] Installing required plugin sase-research-artifacts from /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/sase/repos/linked/sase-research-artifacts.

┌───────────────────────────────────────────────────────┐
│                RUNNING: just test-scoped              │
└───────────────────────────────────────────────────────┘

---------- Running diff-scoped pytest selection... ----------
test selection escalated to the full suite (rules: core-identity-changed); 6041 test files in scope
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
14 workers [64383 items]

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
........................................................................ [  4%]
s....................................................................... [  4%]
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
....................................................s................... [ 11%]
........................................................................ [ 11%]
........................................................................ [ 11%]
........................................................................ [ 11%]
........................................................................ [ 11%]
..s..................................................................... [ 11%]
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
..F..................................................................... [ 14%]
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
...s.................................................................... [ 49%]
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
..............s......................................................... [ 51%]
........................................................................ [ 51%]
s.s..................................................................... [ 51%]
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
ssss.................................................................... [ 62%]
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
...................................................s.................... [ 68%]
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
............................................................s........... [ 81%]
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
........................................................................ [ 85%]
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
........................................................................ [ 91%]
........................................................................ [ 91%]
........................................................................ [ 91%]
........................................................................ [ 91%]
...........................................s............................ [ 92%]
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
........................................................................ [ 99%]
...............                                                          [100%]/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.14/site-packages/_pytest/unraisableexception.py:67: PytestUnraisableExceptionWarning: Exception ignored while calling GC callback <function gc_cumulative_time.<locals>.gc_callback at 0x7f70978f81a0>: None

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
__ test_finalizing_latch_suppresses_staged_pipe_then_continues_same_workspace __
[gw5] linux -- Python 3.14.7 /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/bin/python

tmp_path = PosixPath('/var/tmp/sase-02a72d87/pytest-of-bryan/pytest-1/popen-gw5/test_finalizing_latch_suppress0')
monkeypatch = <_pytest.monkeypatch.MonkeyPatch object at 0x7f27978db770>

    def test_finalizing_latch_suppresses_staged_pipe_then_continues_same_workspace(
        tmp_path: Path, monkeypatch: pytest.MonkeyPatch
    ) -> None:
        model_barrier = FakeyBarrier(
            started=tmp_path / "barriers" / "model.started",
            release=tmp_path / "barriers" / "model.release",
            timeout=LOAD_TOLERANT_TIMEOUT,
        )
        finalizer_barrier = FakeyBarrier(
            started=tmp_path / "barriers" / "finalizer.started",
            release=tmp_path / "barriers" / "finalizer.release",
            timeout=LOAD_TOLERANT_TIMEOUT,
        )
        harness = CanaryHarness(tmp_path, monkeypatch, finalizer_barrier=finalizer_barrier)
        launch: AgentLaunchResult | None = None
        try:
            launch = harness.spawn(
                _prompt(
                    directive="",
                    body="Hold while the canary stages a handoff.",
                    barrier=model_barrier,
                )
            )
            meta = harness.wait_meta(launch)
            agent_name = str(meta["name"])
            harness.wait_barrier(launch, model_barrier)
            staged = _stage_pipe(
                launch,
                monkeypatch,
                "SUPPRESSED PIPE PAYLOAD: preserve this text for recovery only.",
            )
    
            model_barrier.open()
            finalizer_barrier.wait_until_started()
            row = harness.row_for_launch(launch)
            decision, request = _request_latch(harness, agent_name, row)
            hijack_id = str(request["hijack_id"])
            initial_record = load_record(hijack_id)
            assert initial_record is not None, request
            target_key = str(initial_record["target_key"])
            record = find_active_record_by_target_key(target_key)
            assert record is not None and record["hijack_id"] == hijack_id
            assert record["state"] == "latched", record
            assert not (Path(launch.artifacts_dir) / "done.json").exists()
            claims_before_finalizer = get_claimed_workspaces(str(harness.project_file))
            assert any(
                claim.workspace_num == WORKSPACE_NUM
                and claim.pid == int(meta["pid"])
                and claim.artifacts_timestamp == Path(launch.artifacts_dir).name
                for claim in claims_before_finalizer
            ), claims_before_finalizer
            assert _workspace_successors(harness, launch) == []
    
            finalizer_barrier.open()
            done = harness.wait_done(launch)
            assert done.get("outcome") == "hijacked", done
            assert (
                _finalizer_complete_path(finalizer_barrier).read_text(encoding="utf-8")
                == "finalized\n"
            )
            finalizer_result = read_json(
                Path(launch.artifacts_dir) / "finalizer_result.json"
            )
            assert finalizer_result["status"] == "success", finalizer_result
    
            hijacked = harness.wait_status(launch, "HIJACKED")
            _wait_for_condition(
                lambda: (
                    (applied := load_record(hijack_id)) is not None
                    and applied["state"] == "held"
                ),
                LOAD_TOLERANT_TIMEOUT,
                f"hijack latch {hijack_id} to finish evidence publication",
            )
            held = load_record(hijack_id)
            assert held is not None and held["state"] == "held", {
                "record": held,
                "meta": meta,
                "claims": get_claimed_workspaces(str(harness.project_file)),
                "project_file": Path(harness.project_file).read_text(encoding="utf-8"),
                "claim_ledger": read_ledger_records(
                    project_file=str(harness.project_file), workspace_num=WORKSPACE_NUM
                ),
            }
            assert held["boundary"] == "staged_adoption", held
            assert held["suppressed_followup"] == {
                "kind": "pipe",
                "ref": str(Path(launch.artifacts_dir) / STAGED_HANDOFF_FILENAME),
            }
            staged_path = Path(str(held["suppressed_followup"]["ref"]))
            retained = read_json(staged_path)
            assert retained["staged_id"] == staged["staged_id"]
            assert retained["payload"]["prompt"] == (
                "SUPPRESSED PIPE PAYLOAD: preserve this text for recovery only."
            )
            claim = _pinned_claim(harness)
            assert claim.pinned or "PINNED" in claim.suffix_fields
            assert hijacked.workspace_num == WORKSPACE_NUM
            assert _workspace_successors(harness, launch) == []
    
            model_barrier.open()
            code = _recover_continue(harness, agent_name)
>           assert code == 0, (
                   ^^^^^^^^^
                f"recover continue failed: {harness.last_recover!r}\n"
                + harness.diagnostics(launch)
            )
E           AssertionError: recover continue failed: (2, '{\n  "action": "continue",\n  "actions": null,\n  "default_action": null,\n  "error": {\n    "code": "unresolvable_successor",\n    "message": "Could not reserve the recovery successor identity: Agent original session member \'0--0\' already exists. Use %i(@, session=0) to allocate the next free suffix."\n  },\n  "header": null,\n  "hijack_id": "hijack-0-51067e10c705",\n  "message": "Could not reserve the recovery successor identity: Agent original session member \'0--0\' already exists. Use %i(@, session=0) to allocate the next free suffix.",\n  "mode": "recovery",\n  "model_changed": null,\n  "name": "0",\n  "ok": false,\n  "plan": null,\n  "prompt_supplied": null,\n  "result": {\n    "admission_request_id": null,\n    "detail": {\n      "code": "unresolvable_successor"\n    },\n    "kind": "refused",\n    "launch_identity": null,\n    "successor": null\n  },\n  "revision": null,\n  "schema_version": 1,\n  "state": null,\n  "target": null\n}\n', '')
E           pid=2079956 alive=True
E           output:
E           Starting agent run
E           Patch: hijack-canary-ea0dc1c7
E           Workspace: /var/tmp/sase-02a72d87/pytest-of-bryan/pytest-1/popen-gw5/home-mvfei8qb/.local/state/sase/workspaces/primary-72e09c48/primary_3
E           Workflow: ace(run)-261205_134348
E           
E           === Prompt ===
E           %model:fakey-large
E           Hold while the canary stages a handoff.
E           
E           ```fakey
E           steps:
E           - signal: /var/tmp/sase-02a72d87/pytest-of-bryan/pytest-1/popen-gw5/test_finalizing_latch_suppress0/barriers/model.started
E           - wait_for:
E               path: /var/tmp/sase-02a72d87/pytest-of-bryan/pytest-1/popen-gw5/test_finalizing_latch_suppress0/barriers/model.release
E               timeout: 60.0
E           reply: canary recovered
E           ```
E           
E           ==============
E           
E           ╭────── 🤖 Workflow-Tmp_261205_134351-Main [Fakey-Large] Agent - Prompt ───────╮
E           │                                                                              │
E           │  Hold while the canary stages a handoff.                                     │
E           │                                                                              │
E           │  ```fakey                                                                    │
E           │  steps:                                                                      │
E           │  - signal:                                                                   │
E           │  /var/tmp/sase-02a72d87/pytest-of-bryan/pytest-1/popen-gw5/test_finalizing_  │
E           │  latch_suppress0/barriers/model.started                                      │
E           │  - wait_for:                                                                 │
E           │      path:                                                                   │
E           │  /var/tmp/sase-02a72d87/pytest-of-bryan/pytest-1/popen-gw5/test_finalizing_  │
E           │  latch_suppress0/barriers/model.release                                      │
E           │      timeout: 60.0                                                           │
E           │  reply: canary recovered                                                     │
E           │  ```                                                                         │
E           │                                                                              │
E           │                                                                              │
E           ╰──────────────────────────────────────────────────────────────────────────────╯
E           canary recovered
E           
E           ✅ Waiting for Fakey completed in 00:00/home/bryan/bin/bam: line 3: /var/tmp/sase-02a72d87/pytest-of-bryan/pytest-1/popen-gw5/home-mvfei8qb/lib/bugyi.sh: No such file or directory
E           
E           Chat history saved to: /var/tmp/sase-02a72d87/pytest-of-bryan/pytest-1/popen-gw5/test_finalizing_latch_suppress0/sase-home/chats/202612/hijack_canary_ea0dc1c7-ace_run-0-261205_134348.md
E           Done marker written to: /var/tmp/sase-02a72d87/pytest-of-bryan/pytest-1/popen-gw5/test_finalizing_latch_suppress0/sase-home/projects/hijack-canary-ea0dc1c7/artifacts/ace-run/202612/05/20261205134348/done.json (outcome: hijacked)
E           
E           Agent completed with status: FAILED
E           Duration: 4s
E           Workspace #3 held (hijacked) — recover the agent in ace to release it
E           
E           === AGENT_RUN_COMPLETE ===
E           Status: FAILED
E           Duration: 4s
E           
E           meta:
E           {
E             "pid": 2079956,
E             "process_identity": "c6f4da33-e141-4ba0-b204-257c7ad8512c:44609681",
E             "workspace_dir": "/var/tmp/sase-02a72d87/pytest-of-bryan/pytest-1/popen-gw5/home-mvfei8qb/.local/state/sase/workspaces/primary-72e09c48/primary_3",
E             "workspace_num": 3,
E             "output_path": "/var/tmp/sase-02a72d87/pytest-of-bryan/pytest-1/popen-gw5/test_finalizing_latch_suppress0/sase-home/workflows/202612/hijack-canary-ea0dc1c7_ace-run-261205_134348.txt",
E             "name": "0",
E             "queue_weight": 1.0,
E             "queue_weight_explicit": false,
E             "model": "fakey-large",
E             "llm_provider": "fakey",
E             "model_alias_origin": "none",
E             "vcs_provider": "Git (bare)",
E             "autonomy": {
E               "schema_version": 1,
E               "profile": "manual",
E               "selection": "manual",
E               "policy": {
E                 "gates": {
E                   "plan": "ask",
E                   "epic": "ask",
E                   "question": "ask"
E                 },
E                 "on_ask": "park"
E               },
E               "overrides": {},
E               "source": "prompt",
E               "revision": 1,
E               "digest": "c901a80c96319b4ff3a6c0b8df9b9fc60e67b4d4175a32e60153ec91c0ef8c07",
E               "updated_at": "2026-12-05T18:43:50Z",
E               "updated_by": {
E                 "kind": "host",
E                 "surface": "launch",
E                 "principal": "host"
E               }
E             },
E             "runner_capabilities": [
E               "hijack"
E             ],
E             "code_identity": {
E               "schema_version": 1,
E               "captured_at": "2026-12-05T18:43:49.961207+00:00",
E               "roots": [
E                 {
E                   "name": "sase",
E                   "role": "host",
E                   "version": "0.19.0",
E                   "commit": "05cb9970cff43782b557c3c6381e401bf8ab212a",
E                   "source_root": "/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10",
E                   "install_type": "editable"
E                 },
E                 {
E                   "name": "sase-core-rs",
E                   "role": "core",
E                   "version": "0.46.2",
E                   "commit": null,
E                   "source_root": null,
E                   "install_type": "wheel"
E                 },
E                 {
E                   "name": "sase-github",
E                   "role": "plugin",
E                   "version": "0.2.25",
E                   "commit": null,
E                   "source_root": null,
E                   "install_type": "wheel"
E                 },
E                 {
E                   "name": "sase-research-artifacts",
E                   "role": "plugin",
E                   "version": "0.3.1",
E                   "commit": "e58ed97e033eeee9a0861c289b56f26ff9251a43",
E                   "source_root": "/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/sase/repos/linked/sase-research-artifacts",
E                   "install_type": "editable"
E                 }
E               ]
E             },
E             "booted_at": "2026-12-05T18:43:49.961183+00:00",
E             "launch_scratch_key": "hijack-canary-ea0dc1c7-ws3-261205_134348",
E             "prompt_origin": "generated",
E             "prompt_source_surface": "unknown",
E             "patch_name": "hijack-canary-ea0dc1c7",
E             "changespec_name": "hijack-canary-ea0dc1c7",
E             "cl_name": "hijack-canary-ea0dc1c7",
E             "launch_submitted_at": "2026-12-05T18:43:48.756411Z",
E             "runner_claim_owner_key": "20261205134348",
E             "run_started_at": "2026-12-05T18:43:50.896500+00:00",
E             "lifecycle_phase": "finalizing",
E             "lifecycle_phase_at": "2026-12-05T18:43:54.621163+00:00",
E             "lifecycle_phases": [
E               {
E                 "phase": "booting",
E                 "at": "2026-12-05T18:43:50.586219+00:00"
E               },
E               {
E                 "phase": "waiting",
E                 "at": "2026-12-05T18:43:50.819811+00:00"
E               },
E               {
E                 "phase": "provider_running",
E                 "at": "2026-12-05T18:43:51.443716+00:00"
E               },
E               {
E                 "phase": "provider_running",
E                 "at": "2026-12-05T18:43:52.399823+00:00"
E               },
E               {
E                 "phase": "provider_done",
E                 "at": "2026-12-05T18:43:53.215893+00:00"
E               },
E               {
E                 "phase": "finalizing",
E                 "at": "2026-12-05T18:43:53.270201+00:00"
E               },
E               {
E                 "phase": "finalizing",
E                 "at": "2026-12-05T18:43:54.621163+00:00"
E               }
E             ],
E             "runner_slot_wait_s": 0.07679486274719238,
E             "workspace_head": "b23d2a626a91bb47fcb9e11108c54100475ddeaa",
E             "instruction_snapshot": [],
E             "continuation_workspace_ref": "local:continuation/workspace_facts.json",
E             "continuation_workspace_facts_path": "/var/tmp/sase-02a72d87/pytest-of-bryan/pytest-1/popen-gw5/test_finalizing_latch_suppress0/sase-home/projects/hijack-canary-ea0dc1c7/artifacts/ace-run/202612/05/20261205134348/continuation/workspace_facts.json",
E             "continuation_prepared_prompt_ref": "local:continuation/prepared_prompt.json",
E             "continuation_prepared_prompt_path": "/var/tmp/sase-02a72d87/pytest-of-bryan/pytest-1/popen-gw5/test_finalizing_latch_suppress0/sase-home/projects/hijack-canary-ea0dc1c7/artifacts/ace-run/202612/05/20261205134348/continuation/prepared_prompt.json",
E             "continuation_materialized_prompt_ref": "local:continuation/text/b9c47953dc1c008bfd17556bd9696aa2162aea97abeb1364fbed045e665009a5.txt",
E             "finalizers": {
E               "plan_digest": "b6f342c32d9cde07c7ce4709e4208c28557e94e299981223235362deaa2b263b",
E               "selected": [
E                 "canary-barrier"
E               ],
E               "raw_operations": []
E             },
E             "finalizer_status": {
E               "schema_version": 1,
E               "phase": "settled",
E               "reason": null,
E               "status": "success",
E               "plan_digest": "b6f342c32d9cde07c7ce4709e4208c28557e94e299981223235362deaa2b263b",
E               "run_id": "1d742a39a75640f7a85834116f0b1eda",
E               "started_at": 1796496233.3078907,
E               "updated_at": 1796496234.1756942,
E               "runner": {
E                 "pid": 2079956,
E                 "identity": "c6f4da33-e141-4ba0-b204-257c7ad8512c:44609681"
E               },
E               "instances": [
E                 {
E                   "id": "canary-barrier",
E                   "status": "success",
E                   "attempt": 1,
E                   "max_attempts": 1,
E                   "op": "/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/bin/python -c from pathlib import Path\nimport time\n",
E                   "step": null,
E                   "started_at": 1796496233.885482,
E                   "finished_at": 1796496233.9953253,
E                   "headline": null,
E                   "warnings": 0,
E                   "reason": null
E                 }
E               ],
E               "instance_count": 1
E             },
E             "exec_llm_provider": "fakey",
E             "instructions": {
E               "schema_version": 1,
E               "count": 1,
E               "latest": {
E                 "seq": 0,
E                 "provider": "fakey",
E                 "purpose": "ordinary",
E                 "sha256": "080389f1bf3687a1b756ea81268bb92cf08120cbd55412c203ff01cf79380291",
E                 "common_digest": "d6159eb3e2f8c0ae6179fee4d0d7ce64db6be93879ab12cfd20317a0729b28fd",
E                 "manifest": "instructions/00-fakey.json",
E                 "delivery_status": "inherits_native"
E               }
E             },
E             "stopped_at": "2026-12-05T18:43:54.713724+00:00"
E           }
E           done:
E           {
E             "artifacts_timestamp": "20261205134348",
E             "changespec_name": "hijack-canary-ea0dc1c7",
E             "cl_name": "hijack-canary-ea0dc1c7",
E             "exec_llm_provider": "fakey",
E             "finished_at": 1796496234.653237,
E             "llm_provider": "fakey",
E             "model": "fakey-large",
E             "name": "0",
E             "outcome": "hijacked",
E             "output_path": "/var/tmp/sase-02a72d87/pytest-of-bryan/pytest-1/popen-gw5/test_finalizing_latch_suppress0/sase-home/workflows/202612/hijack-canary-ea0dc1c7_ace-run-261205_134348.txt",
E             "patch_name": "hijack-canary-ea0dc1c7",
E             "project_file": "/var/tmp/sase-02a72d87/pytest-of-bryan/pytest-1/popen-gw5/test_finalizing_latch_suppress0/sase-home/projects/hijack-canary-ea0dc1c7/hijack-canary-ea0dc1c7.sase",
E             "recovery": {
E               "boundary": null,
E               "boundary_outcome": null,
E               "hijack_id": "hijack-0-51067e10c705",
E               "kind": "hijack",
E               "state": "applied",
E               "suppressed_followup": null
E             },
E             "response_path": "/var/tmp/sase-02a72d87/pytest-of-bryan/pytest-1/popen-gw5/test_finalizing_latch_suppress0/sase-home/chats/202612/hijack_canary_ea0dc1c7-ace_run-0-261205_134348.md",
E             "timestamp": "261205_134348",
E             "vcs_provider": "Git (bare)",
E             "workspace_dir": "/var/tmp/sase-02a72d87/pytest-of-bryan/pytest-1/popen-gw5/home-mvfei8qb/.local/state/sase/workspaces/primary-72e09c48/primary_3",
E             "workspace_num": 3
E           }
E           === all artifact dirs ===
E           /var/tmp/sase-02a72d87/pytest-of-bryan/pytest-1/popen-gw5/test_finalizing_latch_suppress0/sase-home/projects/hijack-canary-ea0dc1c7/artifacts/ace-run/202612/05/20261205134348: ['.ace_refresh_pulse', '.sase_handoff.lock', '.sase_handoff_adopted.json', '.sase_handoff_response.json', '.sase_handoff_staged.json', 'agent_meta.json', 'continuation', 'continuation_prompt_measurements.jsonl', 'done.json', 'final_context.json', 'final_context_host.json', 'final_declaration.lock', 'finalizer_baseline.json', 'finalizer_baseline.json.lock', 'finalizer_plan.authority.json', 'finalizer_plan.json', 'finalizer_plan.lock', 'finalizer_result.json', 'finalizer_result.lock', 'finalizers', 'instructions', 'live_reply.md', 'live_reply_timestamps.jsonl', 'prompt_step_main.json', 'raw_prompt.md', 'sase.md', 'submitted_prompt.md', 'workflow-tmp_261205_134351-main_prompt.md', 'workflow_state.json']
E           -- agent_meta.json --
E           nning",
E                 "at": "2026-12-05T18:43:51.443716+00:00"
E               },
E               {
E                 "phase": "provider_running",
E                 "at": "2026-12-05T18:43:52.399823+00:00"
E               },
E               {
E                 "phase": "provider_done",
E                 "at": "2026-12-05T18:43:53.215893+00:00"
E               },
E               {
E                 "phase": "finalizing",
E                 "at": "2026-12-05T18:43:53.270201+00:00"
E               },
E               {
E                 "phase": "finalizing",
E                 "at": "2026-12-05T18:43:54.621163+00:00"
E               }
E             ],
E             "runner_slot_wait_s": 0.07679486274719238,
E             "workspace_head": "b23d2a626a91bb47fcb9e11108c54100475ddeaa",
E             "instruction_snapshot": [],
E             "continuation_workspace_ref": "local:continuation/workspace_facts.json",
E             "continuation_workspace_facts_path": "/var/tmp/sase-02a72d87/pytest-of-bryan/pytest-1/popen-gw5/test_finalizing_latch_suppress0/sase-home/projects/hijack-canary-ea0dc1c7/artifacts/ace-run/202612/05/20261205134348/continuation/workspace_facts.json",
E             "continuation_prepared_prompt_ref": "local:continuation/prepared_prompt.json",
E             "continuation_prepared_prompt_path": "/var/tmp/sase-02a72d87/pytest-of-bryan/pytest-1/popen-gw5/test_finalizing_latch_suppress0/sase-home/projects/hijack-canary-ea0dc1c7/artifacts/ace-run/202612/05/20261205134348/continuation/prepared_prompt.json",
E             "continuation_materialized_prompt_ref": "local:continuation/text/b9c47953dc1c008bfd17556bd9696aa2162aea97abeb1364fbed045e665009a5.txt",
E             "finalizers": {
E               "plan_digest": "b6f342c32d9cde07c7ce4709e4208c28557e94e299981223235362deaa2b263b",
E               "selected": [
E                 "canary-barrier"
E               ],
E               "raw_operations": []
E             },
E             "finalizer_status": {
E               "schema_version": 1,
E               "phase": "settled",
E               "reason": null,
E               "status": "success",
E               "plan_digest": "b6f342c32d9cde07c7ce4709e4208c28557e94e299981223235362deaa2b263b",
E               "run_id": "1d742a39a75640f7a85834116f0b1eda",
E               "started_at": 1796496233.3078907,
E               "updated_at": 1796496234.1756942,
E               "runner": {
E                 "pid": 2079956,
E                 "identity": "c6f4da33-e141-4ba0-b204-257c7ad8512c:44609681"
E               },
E               "instances": [
E                 {
E                   "id": "canary-barrier",
E                   "status": "success",
E                   "attempt": 1,
E                   "max_attempts": 1,
E                   "op": "/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/bin/python -c from pathlib import Path\nimport time\n",
E                   "step": null,
E                   "started_at": 1796496233.885482,
E                   "finished_at": 1796496233.9953253,
E                   "headline": null,
E                   "warnings": 0,
E                   "reason": null
E                 }
E               ],
E               "instance_count": 1
E             },
E             "exec_llm_provider": "fakey",
E             "instructions": {
E               "schema_version": 1,
E               "count": 1,
E               "latest": {
E                 "seq": 0,
E                 "provider": "fakey",
E                 "purpose": "ordinary",
E                 "sha256": "080389f1bf3687a1b756ea81268bb92cf08120cbd55412c203ff01cf79380291",
E                 "common_digest": "d6159eb3e2f8c0ae6179fee4d0d7ce64db6be93879ab12cfd20317a0729b28fd",
E                 "manifest": "instructions/00-fakey.json",
E                 "delivery_status": "inherits_native"
E               }
E             },
E             "stopped_at": "2026-12-05T18:43:54.713724+00:00"
E           }
E           -- done.json --
E           {
E             "artifacts_timestamp": "20261205134348",
E             "changespec_name": "hijack-canary-ea0dc1c7",
E             "cl_name": "hijack-canary-ea0dc1c7",
E             "exec_llm_provider": "fakey",
E             "finished_at": 1796496234.653237,
E             "llm_provider": "fakey",
E             "model": "fakey-large",
E             "name": "0",
E             "outcome": "hijacked",
E             "output_path": "/var/tmp/sase-02a72d87/pytest-of-bryan/pytest-1/popen-gw5/test_finalizing_latch_suppress0/sase-home/workflows/202612/hijack-canary-ea0dc1c7_ace-run-261205_134348.txt",
E             "patch_name": "hijack-canary-ea0dc1c7",
E             "project_file": "/var/tmp/sase-02a72d87/pytest-of-bryan/pytest-1/popen-gw5/test_finalizing_latch_suppress0/sase-home/projects/hijack-canary-ea0dc1c7/hijack-canary-ea0dc1c7.sase",
E             "recovery": {
E               "boundary": null,
E               "boundary_outcome": null,
E               "hijack_id": "hijack-0-51067e10c705",
E               "kind": "hijack",
E               "state": "applied",
E               "suppressed_followup": null
E             },
E             "response_path": "/var/tmp/sase-02a72d87/pytest-of-bryan/pytest-1/popen-gw5/test_finalizing_latch_suppress0/sase-home/chats/202612/hijack_canary_ea0dc1c7-ace_run-0-261205_134348.md",
E             "timestamp": "261205_134348",
E             "vcs_provider": "Git (bare)",
E             "workspace_dir": "/var/tmp/sase-02a72d87/pytest-of-bryan/pytest-1/popen-gw5/home-mvfei8qb/.local/state/sase/workspaces/primary-72e09c48/primary_3",
E             "workspace_num": 3
E           }

/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/tests/fakey/_agent_hijack_canary_scenarios.py:331: AssertionError
----------------------------- Captured stdout call -----------------------------
⏏ hijack latched for 0 · applies after staged adoption · next: sase agent hijack -c 0 to cancel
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

tests/ace/tui/test_agent_archive_controller_lookup.py::test_overlapping_idle_rebuilds_coalesce_to_one_in_flight
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/src/sase/ace/query/scope_token.py:151: RuntimeWarning: coroutine '_run_archive_request' was never awaited
    for index, (event, depth) in enumerate(zip(events, depths, strict=True)):
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/ace/tui/test_agent_archive_controller_prewarm.py::test_complete_idle_prewarms_once_and_idle_tick_skips_compile
  <string>:8: RuntimeWarning: coroutine '_run_archive_request' was never awaited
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
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/tests/sdd/test_artifact_link_event_acceptance_process_death.py:57: DeprecationWarning: This process (pid=2038248) is multi-threaded, use of fork() may lead to deadlocks in the child.
    child = os.fork()

tests/test_procs_supervisor.py::test_starter_exit_does_not_kill_a_released_proc
  <frozen os>:898: DeprecationWarning: This process (pid=2038275) is multi-threaded, use of fork() may lead to deadlocks in the child.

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

tests/ace/tui/command_line/test_panel_shell_pilot.py::test_grammar_ready_refreshes_open_empty_panel_without_a_keystroke
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/src/sase/config/loading.py:92: RuntimeWarning: coroutine '_recheck_grammar_key' was never awaited
    payload = binding(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_axe_runner_workspace_reclone.py::TestRecreateEndToEnd::test_forced_verify_failure_recreates_then_launch_prep_succeeds
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:924: RuntimeWarning: tests/test_axe_runner_workspace_reclone.py::TestRecreateEndToEnd::test_forced_verify_failure_recreates_then_launch_prep_succeeds changed the process working directory from '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10' to '<deleted>'; restored it.
    next(it)

tests/ace/tui/command_line/test_panel_shell_pilot.py::test_real_input_history_filters_prefix_and_resets_new_walk
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.14/site-packages/_pytest/unraisableexception.py:67: PytestUnraisableExceptionWarning: Exception ignored while finalizing coroutine <coroutine object _record_history_async.<locals>._record at 0x7f8f052655a0>: None
  
  Traceback (most recent call last):
    File "<string>", line 1, in <lambda>
  KeyError: '__import__'
  
  
    warnings.warn(pytest.PytestUnraisableExceptionWarning(msg))

tests/ace/tui/command_line/test_panel_shell_submit.py::test_tail_polling_never_touches_message_pump
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/tests/ace/tui/command_line/test_panel_shell_submit.py:175: DeprecationWarning: 'asyncio.iscoroutinefunction' is deprecated and slated for removal in Python 3.16; use inspect.iscoroutinefunction() instead
    assert asyncio.iscoroutinefunction(CommandLineTranscript._tail_loop)

tests/footprint/test_tui.py::test_bump_resets_cached_state_after_fork
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/tests/footprint/test_tui.py:110: DeprecationWarning: This process (pid=2038242) is multi-threaded, use of fork() may lead to deadlocks in the child.
    child = os.fork()

tests/ace/tui/command_line/test_run_policies.py::test_foreground_submit_runs_in_terminal_and_records
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/json/decoder.py:361: RuntimeWarning: coroutine 'CommandLineScreenSubmissionMixin._record_local_history.<locals>._record' was never awaited
    obj, end = self.scan_once(s, idx)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/ace/tui/command_line/test_transcript_blocks_actions.py::test_v_opens_pager_for_selected_block
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/lib/python3.14/site-packages/_pytest/unraisableexception.py:67: PytestUnraisableExceptionWarning: Exception ignored while finalizing coroutine <coroutine object CommandLineScreenSubmissionMixin._submit_worker at 0x7f8efb9a6750>: None
  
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

tests/agents_sync/test_publication_job.py::test_sigkilled_publisher_leaves_request_active_and_releases_locks
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/multiprocessing/popen_fork.py:76: DeprecationWarning: This process (pid=2038239) is multi-threaded, use of fork() may lead to deadlocks in the child.
    self.pid = os.fork()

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
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/multiprocessing/popen_fork.py:76: DeprecationWarning: This process (pid=2038275) is multi-threaded, use of fork() may lead to deadlocks in the child.
    self.pid = os.fork()

tests/completion/test_zsh_smoke.py: 19 warnings
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/pty.py:66: DeprecationWarning: This process (pid=2038254) is multi-threaded, use of forkpty() may lead to deadlocks in the child.
    pid, fd = os.forkpty()

tests/ace/tui/test_dismissed_index_startup_sync.py::test_start_post_mount_background_loads_schedules_dismissed_sync_once
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/src/sase/ace/tui/actions/_launchable_mru.py:308: RuntimeWarning: coroutine 'Timer._run_timer' was never awaited
    log.debug("Launchable MRU tick not armed", exc_info=True)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/axe/test_axe_chop_batch_store.py::test_stale_and_live_ownership
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/tests/axe/test_axe_chop_batch_store.py:220: DeprecationWarning: This process (pid=2038239) is multi-threaded, use of fork() may lead to deadlocks in the child.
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
62.47s call     tests/test_launch_request_staging.py::test_typed_plan_and_continuation_survive_adoption
61.13s call     tests/test_contract_manifest.py::test_contract_manifest_matches_marker_selection
45.57s call     tests/history/test_continuation_replay_hydration_basic.py::test_hundred_handoff_from_final_monitor_result_grows_linearly
45.32s call     tests/continuation/test_launch_local_capture_chain.py::test_twenty_launch_agent_monitor_cycles_keep_only_local_authored_text
33.59s call     tests/monitor/test_monitor_start_ack.py::test_startup_sigterm_settles_stopped_without_running_command
32.40s call     tests/monitor/test_monitor_start_stage_adopt.py::test_session_member_staged_join_reserves_env_starter_identity
29.91s call     tests/test_agent_artifact_directory_operation_audit.py::test_artifact_directory_operation_sites_are_reviewed
28.92s call     tests/pager/test_rendered_link_contract.py::test_kitchen_follow_copy_edit_and_media_for_each_supported_action
24.23s call     tests/tool/test_nested_stage_recording.py::test_child_pytest_of_a_stageless_run_records_no_stage_rows
23.40s call     tests/ace/tui/test_refresh_warmup_gc.py::test_auto_refresh_merge_live_hints_and_warmup_release_obsolete_payloads
23.05s call     tests/ace/tui/modals/test_deck_picker_modal.py::test_deck_picker_lowercase_picks_this_panel_capital_picks_other
21.10s call     tests/test_ace_testing.py::test_ace_page_real_startup_update_status_is_hermetic
21.10s call     tests/test_ace_testing.py::test_ace_page_real_startup_preserves_caller_update_status_fake
20.32s call     tests/test_check_feature_flags_tool_run.py::test_main_static_on_repo_exits_zero
20.22s call     tests/test_project_display_presentation_audit.py::test_display_fallback_exemptions_name_existing_sites_and_rationales
19.97s call     tests/test_check_feature_flags_tool_run.py::test_static_main_ignores_exploding_bd_command
19.80s call     tests/test_project_display_presentation_audit.py::test_project_display_name_fallback_lives_only_in_chokepoint
19.38s call     tests/test_axe_error_groups.py::test_loud_signature_cannot_evict_rare_ones
18.65s call     tests/ace/tui/test_plugins_browser_pane_uninstall.py::test_plugins_pane_uninstall_no_change_refreshes_without_restart
18.50s call     tests/fakey/test_agent_hijack_canary.py::test_monitor_hijack_continue_same_workspace
=========================== short test summary info ============================
FAILED tests/fakey/test_agent_hijack_canary.py::test_finalizing_latch_suppresses_staged_pipe_then_continues_same_workspace
==== 1 failed, 64368 passed, 15 skipped, 164 warnings in 816.00s (0:13:35) =====
error: recipe `test-scoped` failed on line 732 with exit code 1
error: recipe `check` failed on line 1013 with exit code 1
failed/1  2209645ms
triage test (scoped): 1 NEW
NEW test (scoped): FAILED tests/fakey/test_agent_hijack_canary.py::test_finalizing_latch_suppresses_staged_pipe_then_continues_same_workspace — recorded evidence; no owner
sase tool show 6e4f6ee1ab5faf521577881fc3222b5d -l
verdict: new_failures — 1 NEW; exit 1

