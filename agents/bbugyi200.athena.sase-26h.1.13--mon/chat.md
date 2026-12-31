# Chat History - ace-run (sase-26h.1.13--mon)

- **TIMESTAMP:** 2026-12-31 08:47:32 EST
- **MODEL:** agy/gemini-4-neon-xhigh
- **AGENT:** sase-26h.1.13--mon

## Prompt

sase monitor start --command 'just check' --reason 'Verify before host completion for sase-26h.1.13'

## Response

sase tool run bffeaa4dc7dbe0a332e9d8ce4d3f91e0
sase: waiting for a check slot (limit 2: 2 running, 3 ahead)
sase: waiting for a check slot (limit 2: 1 running, 3 ahead)
sase: waiting for a check slot (limit 2: 2 running, 2 ahead)
sase: waiting for a check slot (limit 2: 1 running, 2 ahead)
sase: waiting for a check slot (limit 2: 2 running, 1 ahead)
sase: waiting for a check slot (limit 2: 1 running, 1 ahead)
sase: waiting for a check slot (limit 2: 2 running, 0 ahead)
sase: check slot granted after 33m 6s
[setup] fast-forwarded /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18/sase/repos/linked/sase-core to origin/master
[validate_sase_core_rs_version] sase-core checkout is ahead of sase's compatibility window: source version 0.48.0 from /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18/sase/repos/linked/sase-core/Cargo.toml does not satisfy `sase`'s `sase-core-rs==0.47.4` dependency in pyproject.toml. No action is needed: editable installs build from the checkout regardless, and `tools/ratchet_core_pin` moves the published pin on the release branch at release time.
[core-source] linked sase-core source changed since the extension was built; flagging an extension rebuild.
[setup] Note: the sase-core checkout is ahead of the published sase-core-rs pin in pyproject.toml; dev installs build from /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18/sase/repos/linked/sase-core regardless. This is normal — the release-branch reconciler ratchets the published pin at release time, so no action is needed here.
[setup] Rebuilding sase_core_rs: linked sase-core source changed since the extension was built.
# Refuse a checkout whose HEAD lacks sase-core-revision.txt (the CI pin);
# the published-pin check below guards a different, older floor.
[validate_sase_core_rs_version] sase-core checkout is ahead of sase's compatibility window: source version 0.48.0 from /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18/sase/repos/linked/sase-core/Cargo.toml does not satisfy `sase`'s `sase-core-rs==0.47.4` dependency in pyproject.toml. No action is needed: editable installs build from the checkout regardless, and `tools/ratchet_core_pin` moves the published pin on the release branch at release time.
[rust-install] Note: the sase-core checkout is ahead of the published sase-core-rs pin in pyproject.toml; dev builds from /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18/sase/repos/linked/sase-core ignore it. This is normal — the release-branch reconciler ratchets the published pin at release time, so no action is needed here.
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
🐍 Found CPython 3.14 at /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18/.venv/bin/python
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
   Compiling serde_core v1.0.228
   Compiling memchr v2.8.0
   Compiling autocfg v1.5.0
   Compiling itoa v1.0.18
   Compiling once_cell v1.21.4
   Compiling crossbeam-utils v0.8.21
   Compiling pin-project-lite v0.2.17
   Compiling serde v1.0.228
   Compiling zmij v1.0.21
   Compiling bytes v1.11.1
   Compiling regex-syntax v0.8.10
   Compiling smallvec v1.15.1
   Compiling cc v1.2.61
   Compiling log v0.4.29
   Compiling siphasher v1.0.4
   Compiling num-traits v0.2.19
   Compiling aho-corasick v1.1.4
   Compiling version_check v0.9.5
   Compiling serde_json v1.0.149
   Compiling futures-core v0.3.32
   Compiling crossbeam-epoch v0.9.21
   Compiling crossbeam-deque v0.8.8
   Compiling equivalent v1.0.2
   Compiling hashbrown v0.17.0
   Compiling futures-sink v0.3.32
   Compiling errno v0.3.14
   Compiling getrandom v0.2.17
   Compiling target-lexicon v0.12.16
   Compiling stable_deref_trait v1.2.1
   Compiling socket2 v0.6.3
   Compiling psm v0.1.24
   Compiling phf_shared v0.11.3
   Compiling mio v1.2.0
   Compiling ppv-lite86 v0.2.21
   Compiling tracing-core v0.1.36
   Compiling typenum v1.20.0
   Compiling regex-automata v0.4.14
   Compiling signal-hook-registry v1.4.8
   Compiling futures-channel v0.3.32
   Compiling indexmap v2.14.0
   Compiling rand_core v0.6.4
   Compiling phf v0.11.3
   Compiling stacker v0.1.25
   Compiling ring v0.17.14
   Compiling ucd-trie v0.1.7
   Compiling tower-service v0.3.3
   Compiling regex v1.12.3
   Compiling pyo3-build-config v0.22.6
   Compiling rand_chacha v0.3.1
   Compiling slab v0.4.12
   Compiling futures-task v0.3.32
   Compiling iana-time-zone v0.1.65
   Compiling futures-io v0.3.32
   Compiling bitflags v2.11.1
   Compiling syn v2.0.117
   Compiling syn v3.0.9
   Compiling parse-zoneinfo v0.3.1
   Compiling pest v2.9.4
   Compiling rand v0.8.6
   Compiling chrono v0.4.44
   Compiling generic-array v0.14.7
   Compiling ahash v0.8.12
   Compiling bstr v1.13.1
   Compiling same-file v1.0.6
   Compiling litemap v0.8.2
   Compiling writeable v0.6.3
   Compiling untrusted v0.9.0
   Compiling synstructure v0.13.2
   Compiling phf_generator v0.11.3
   Compiling serde_derive v1.0.228
   Compiling tokio-macros v2.7.0
   Compiling zerovec-derive v0.11.3
   Compiling tracing-attributes v0.1.31
   Compiling displaydoc v0.2.5
   Compiling tokio v1.52.2
   Compiling futures-macro v0.3.32
   Compiling heck v0.5.0
   Compiling libm v0.2.16
   Compiling httparse v1.10.1
   Compiling pest_meta v2.9.4
   Compiling phf_codegen v0.11.3
   Compiling anstyle v1.0.14
   Compiling tracing v0.1.44
   Compiling zerofrom-derive v0.1.7
   Compiling yoke-derive v0.8.2
   Compiling globset v0.4.19
   Compiling futures-util v0.3.32
   Compiling walkdir v2.5.0
   Compiling zerofrom v0.1.7
   Compiling pest_generator v2.9.4
   Compiling http v1.4.0
   Compiling encoding_rs v0.8.35
   Compiling chrono-tz-build v0.3.0
   Compiling icu_normalizer_data v2.2.0
   Compiling yoke v0.8.2
   Compiling utf8_iter v1.0.4
   Compiling icu_properties_data v2.2.0
   Compiling tokio-util v0.7.18
   Compiling ignore v0.4.32
   Compiling pest_derive v2.9.4
   Compiling hybrid-array v0.4.16
   Compiling fnv v1.0.7
   Compiling http-body v1.0.1
   Compiling thiserror v2.0.18
   Compiling chrono-tz v0.9.0
   Compiling zerovec v0.11.6
   Compiling zerotrie v0.2.4
   Compiling parking_lot_core v0.9.12
   Compiling lazy_static v1.5.0
   Compiling httpdate v1.0.3
   Compiling deunicode v1.6.2
   Compiling tower-layer v0.3.3
   Compiling globwalk v0.9.1
   Compiling http v0.2.12
   Compiling hashbrown v0.14.5
   Compiling encoding_rs_io v0.1.8
   Compiling humansize v2.1.3
   Compiling tinystr v0.8.3
   Compiling potential_utf v0.1.5
   Compiling thiserror-impl v2.0.18
   Compiling vcpkg v0.2.15
   Compiling rayon-core v1.13.0
   Compiling clap_lex v1.1.1
   Compiling sync_wrapper v1.0.2
   Compiling thiserror v1.0.69
   Compiling pkg-config v0.3.33
   Compiling percent-encoding v2.3.2
   Compiling ryu v1.0.23
   Compiling slug v0.1.6
   Compiling cpufeatures v0.3.2
   Compiling scopeguard v1.2.0
   Compiling icu_locale_core v2.2.0
   Compiling unicode-segmentation v1.13.3
   Compiling ref-cast v1.0.27
   Compiling rustls v0.21.12
   Compiling getrandom v0.4.2
   Compiling icu_collections v2.2.0
   Compiling rustix v1.1.4
   Compiling either v1.19.0
   Compiling base64 v0.21.7
   Compiling libsqlite3-sys v0.30.1
   Compiling form_urlencoded v1.2.2
   Compiling clap_builder v4.6.7
   Compiling crypto-common v0.2.2
   Compiling block-buffer v0.12.3
   Compiling lock_api v0.4.14
   Compiling icu_provider v2.2.0
   Compiling crypto-common v0.1.7
   Compiling block-buffer v0.10.4
   Compiling json5 v0.4.1
   Compiling rustls-webpki v0.101.7
   Compiling sct v0.7.1
   Compiling clap_derive v4.6.7
   Compiling thiserror-impl v1.0.69
   Compiling ref-cast-impl v1.0.27
   Compiling serde_derive_internals v0.30.0
   Compiling unicode-width v0.2.2
   Compiling powerfmt v0.2.0
   Compiling num-conv v0.2.1
   Compiling try-lock v0.2.5
   Compiling linux-raw-sys v0.12.1
   Compiling icu_properties v2.2.0
   Compiling icu_normalizer v2.2.0
   Compiling const-oid v0.10.3
   Compiling rustversion v1.0.22
   Compiling time-core v0.1.8
   Compiling winnow v1.0.4
   Compiling annotate-snippets v0.12.18
   Compiling want v0.3.1
   Compiling deranged v0.5.8
   Compiling schemars_derive v1.2.3
   Compiling digest v0.10.7
   Compiling tera v1.20.1
   Compiling digest v0.11.3
   Compiling time-macros v0.2.27
   Compiling toml_parser v1.1.5+spec-1.1.0
   Compiling sase_workspace_hack v0.1.0 (/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18/sase/repos/linked/sase-core/crates/sase_workspace_hack)
   Compiling clap v4.6.7
   Compiling idna_adapter v1.2.2
   Compiling itertools v0.11.0
   Compiling tower v0.5.3
   Compiling h2 v0.3.27
   Compiling http-body v0.4.6
   Compiling colored v2.2.0
   Compiling http-body-util v0.1.3
   Compiling pyo3-macros-backend v0.22.6
   Compiling pyo3-ffi v0.22.6
   Compiling derive_arbitrary v1.5.0
   Compiling num-integer v0.1.46
   Compiling serde_spanned v1.1.2
   Compiling toml_datetime v0.7.5+spec-1.1.0
   Compiling granit-parser v3.1.1
   Compiling memmap2 v0.9.11
   Compiling socket2 v0.5.10
   Compiling grep-matcher v0.1.9
   Compiling fastrand v2.4.1
   Compiling atomic-waker v1.1.2
   Compiling tokei v15.0.0
   Compiling toml_writer v1.1.3+spec-1.1.0
   Compiling winnow v0.7.15
   Compiling nohash-hasher v0.2.0
   Compiling dyn-clone v1.0.20
   Compiling mime v0.3.17
   Compiling cpufeatures v0.2.17
   Compiling home v0.5.12
   Compiling sha2 v0.11.3
   Compiling tempfile v3.27.0
   Compiling grep-searcher v0.1.17
   Compiling hyper v0.14.32
   Compiling hyper v1.9.0
   Compiling num-bigint v0.4.6
   Compiling table_formatter v0.6.1
   Compiling time v0.3.47
   Compiling rayon v1.12.0
   Compiling serde-saphyr v3.1.0
   Compiling toml v0.9.12+spec-1.1.0
   Compiling schemars v1.2.3
   Compiling arbitrary v1.5.0
   Compiling etcetera v0.8.0
   Compiling idna v1.1.0
   Compiling clap-cargo v0.18.3
   Compiling tokio-rustls v0.24.1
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
   Compiling url v2.5.8
   Compiling axum-core v0.4.5
   Compiling unicode-normalization v0.1.25
   Compiling pem v3.0.6
   Compiling simple_asn1 v0.6.4
   Compiling serde_yaml v0.9.34+deprecated
   Compiling hyper-util v0.1.20
   Compiling sha1 v0.10.7
   Compiling sha2 v0.10.9
   Compiling rustls-pemfile v1.0.4
   Compiling sharded-slab v0.1.7
   Compiling matchers v0.2.0
   Compiling pyo3 v0.22.6
   Compiling async-stream-impl v0.3.6
   Compiling serde_path_to_error v0.1.20
   Compiling tracing-log v0.2.0
   Compiling fs2 v0.4.3
   Compiling thread_local v1.1.9
   Compiling nu-ansi-term v0.50.3
   Compiling matchit v0.7.3
   Compiling webpki-roots v0.25.4
   Compiling ipnet v2.12.0
   Compiling sync_wrapper v0.1.2
   Compiling snipstop-core v0.1.0 (https://github.com/bbugyi200/snipstop?rev=021c9fccb5f1d30163c4a0cae42efc8ddd72d4c5#021c9fcc)
   Compiling semver v1.0.28
   Compiling unicode-casefold v0.2.0
   Compiling jsonwebtoken v9.3.1
   Compiling async-stream v0.3.6
   Compiling pyo3-macros v0.22.6
   Compiling tracing-subscriber v0.3.23
   Compiling tower-http v0.5.2
   Compiling unindent v0.2.4
   Compiling indoc v2.0.7
   Compiling axum v0.7.9
   Compiling reqwest v0.11.27
   Compiling rusqlite v0.32.1
   Compiling sase_core v0.48.0 (/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18/sase/repos/linked/sase-core/crates/sase_core)
athena-rustc-queue: waiting for compile slot crate=sase_core elapsed=0s prio=normal reason=overlap-memory (20GiB available)
athena-rustc-queue: waiting for compile slot crate=sase_core elapsed=60s prio=normal reason=overlap-memory (17GiB available)
athena-rustc-queue: waiting for compile slot crate=sase_core elapsed=120s prio=normal reason=memory (13GiB available)
athena-rustc-queue: admitted crate=sase_core prio=normal waited=158.1s mem=23GiB overlap=no
   Compiling sase_gateway v0.48.0 (/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18/sase/repos/linked/sase-core/crates/sase_gateway)
athena-rustc-queue: waiting for compile slot crate=sase_gateway elapsed=0s prio=normal reason=overlap-memory (17GiB available)
athena-rustc-queue: waiting for compile slot crate=sase_gateway elapsed=60s prio=normal reason=overlap-memory (20GiB available)
athena-rustc-queue: waiting for compile slot crate=sase_gateway elapsed=120s prio=normal reason=overlap-memory (20GiB available)
athena-rustc-queue: waiting for compile slot crate=sase_gateway elapsed=180s prio=normal reason=overlap-memory (19GiB available)
athena-rustc-queue: waiting for compile slot crate=sase_gateway elapsed=240s prio=normal reason=overlap-memory (17GiB available)
athena-rustc-queue: admitted crate=sase_gateway prio=normal waited=296.1s mem=23GiB overlap=no
   Compiling sase_core_py v0.48.0 (/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18/sase/repos/linked/sase-core/crates/sase_core_py)
athena-rustc-queue: admitted crate=sase_core_rs prio=normal waited=0.0s mem=22GiB overlap=no
    Finished `release` profile [optimized] target(s) in 20m 27s
📦 Built wheel for abi3 Python ≥ 3.12 to /home/bryan/.sase/cache/sase-core-artifacts/.build-d33iz00y/sase_core_rs-0.48.0-cp312-abi3-manylinux_2_39_x86_64.whl
[rust-install] Installing cached sase_core_rs wheel from /home/bryan/.sase/cache/sase-core-artifacts/1e6abaed55ac9b7f13816ff79fcd169ecda43fffbaf30a5fce7d5baa3ca7f6db/sase_core_rs-0.48.0-cp312-abi3-manylinux_2_39_x86_64.whl.
Resolved 1 package in 5ms
Prepared 1 package in 235ms
Uninstalled 1 package in 2ms
Installed 1 package in 3ms
 - sase-core-rs==0.48.0 (from file:///home/bryan/.sase/cache/sase-core-artifacts/1eaccdc7d750c4944398bbf7833b01618598b41dfa385607ba2df2f42df9cc40/sase_core_rs-0.48.0-cp312-abi3-manylinux_2_39_x86_64.whl)
 + sase-core-rs==0.48.0 (from file:///home/bryan/.sase/cache/sase-core-artifacts/1e6abaed55ac9b7f13816ff79fcd169ecda43fffbaf30a5fce7d5baa3ca7f6db/sase_core_rs-0.48.0-cp312-abi3-manylinux_2_39_x86_64.whl)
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
   Compiling find-msvc-tools v0.1.9
   Compiling shlex v1.3.0
   Compiling regex-syntax v0.8.10
   Compiling serde v1.0.228
   Compiling zmij v1.0.21
   Compiling autocfg v1.5.0
   Compiling siphasher v1.0.4
   Compiling version_check v0.9.5
   Compiling crossbeam-epoch v0.9.21
   Compiling serde_json v1.0.149
   Compiling once_cell v1.21.4
   Compiling crossbeam-deque v0.8.8
   Compiling typenum v1.20.0
   Compiling aho-corasick v1.1.4
   Compiling num-traits v0.2.19
   Compiling cc v1.2.61
   Compiling phf_shared v0.11.3
   Compiling smallvec v1.15.1
   Compiling log v0.4.29
   Compiling getrandom v0.2.17
   Compiling iana-time-zone v0.1.65
   Compiling equivalent v1.0.2
   Compiling ppv-lite86 v0.2.21
   Compiling regex-automata v0.4.14
   Compiling psm v0.1.24
   Compiling stacker v0.1.25
   Compiling phf v0.11.3
   Compiling ucd-trie v0.1.7
   Compiling pin-project-lite v0.2.17
   Compiling hashbrown v0.17.0
   Compiling ahash v0.8.12
   Compiling chrono v0.4.44
   Compiling rand_core v0.6.4
   Compiling bitflags v2.11.1
   Compiling itoa v1.0.18
   Compiling regex v1.12.3
   Compiling generic-array v0.14.7
   Compiling indexmap v2.14.0
   Compiling bstr v1.13.1
   Compiling same-file v1.0.6
   Compiling libm v0.2.16
   Compiling futures-sink v0.3.32
   Compiling anstyle v1.0.14
   Compiling futures-core v0.3.32
   Compiling rand_chacha v0.3.1
   Compiling tracing-core v0.1.36
   Compiling pest v2.9.4
   Compiling errno v0.3.14
   Compiling walkdir v2.5.0
   Compiling parse-zoneinfo v0.3.1
   Compiling globset v0.4.19
   Compiling parking_lot_core v0.9.12
   Compiling hashbrown v0.14.5
   Compiling futures-channel v0.3.32
   Compiling rand v0.8.6
   Compiling signal-hook-registry v1.4.8
   Compiling pest_meta v2.9.4
   Compiling syn v2.0.117
   Compiling syn v3.0.9
   Compiling hybrid-array v0.4.16
   Compiling mio v1.2.0
   Compiling socket2 v0.6.3
   Compiling encoding_rs v0.8.35
   Compiling ignore v0.4.32
   Compiling bytes v1.11.1
   Compiling phf_generator v0.11.3
   Compiling lazy_static v1.5.0
   Compiling slab v0.4.12
   Compiling deunicode v1.6.2
   Compiling futures-task v0.3.32
   Compiling scopeguard v1.2.0
   Compiling futures-io v0.3.32
   Compiling humansize v2.1.3
   Compiling globwalk v0.9.1
   Compiling serde_derive v1.0.228
   Compiling pest_generator v2.9.4
   Compiling futures-macro v0.3.32
   Compiling tokio-macros v2.7.0
   Compiling phf_codegen v0.11.3
   Compiling tracing-attributes v0.1.31
   Compiling slug v0.1.6
   Compiling encoding_rs_io v0.1.8
   Compiling pkg-config v0.3.33
   Compiling rayon-core v1.13.0
   Compiling lock_api v0.4.14
   Compiling tokio v1.52.2
   Compiling heck v0.5.0
   Compiling futures-util v0.3.32
   Compiling tracing v0.1.44
   Compiling ref-cast v1.0.27
   Compiling thiserror v1.0.69
   Compiling cpufeatures v0.3.2
   Compiling getrandom v0.4.2
   Compiling percent-encoding v2.3.2
   Compiling rustix v1.1.4
   Compiling chrono-tz-build v0.3.0
   Compiling unicode-segmentation v1.13.3
   Compiling vcpkg v0.2.15
   Compiling pest_derive v2.9.4
   Compiling either v1.19.0
   Compiling clap_lex v1.1.1
   Compiling clap_derive v4.6.7
   Compiling ref-cast-impl v1.0.27
   Compiling serde_derive_internals v0.30.0
   Compiling thiserror-impl v1.0.69
   Compiling crypto-common v0.2.2
   Compiling json5 v0.4.1
   Compiling chrono-tz v0.9.0
   Compiling block-buffer v0.12.3
   Compiling crypto-common v0.1.7
   Compiling block-buffer v0.10.4
   Compiling unicode-width v0.2.2
   Compiling linux-raw-sys v0.12.1
   Compiling clap_builder v4.6.7
   Compiling libsqlite3-sys v0.30.1
   Compiling thiserror v2.0.18
   Compiling const-oid v0.10.3
   Compiling tower-layer v0.3.3
   Compiling tower-service v0.3.3
   Compiling sync_wrapper v1.0.2
   Compiling winnow v1.0.4
   Compiling schemars_derive v1.2.3
   Compiling digest v0.10.7
   Compiling annotate-snippets v0.12.18
   Compiling tera v1.20.1
   Compiling sase_workspace_hack v0.1.0 (/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18/sase/repos/linked/sase-core/crates/sase_workspace_hack)
   Compiling clap v4.6.7
   Compiling itertools v0.11.0
   Compiling tower v0.5.3
   Compiling digest v0.11.3
   Compiling tokio-util v0.7.18
   Compiling toml_parser v1.1.5+spec-1.1.0
   Compiling dashmap v6.1.0
   Compiling tokei v15.0.0
   Compiling derive_arbitrary v1.5.0
   Compiling thiserror-impl v2.0.18
   Compiling colored v2.2.0
   Compiling granit-parser v3.1.1
   Compiling serde_spanned v1.1.2
   Compiling toml_datetime v0.7.5+spec-1.1.0
   Compiling grep-matcher v0.1.9
   Compiling memmap2 v0.9.11
   Compiling fastrand v2.4.1
   Compiling httparse v1.10.1
   Compiling dyn-clone v1.0.20
   Compiling toml_writer v1.1.3+spec-1.1.0
   Compiling cpufeatures v0.2.17
   Compiling nohash-hasher v0.2.0
   Compiling winnow v0.7.15
   Compiling bitflags v1.3.2
   Compiling home v0.5.12
   Compiling base64 v0.21.7
   Compiling table_formatter v0.6.1
   Compiling grep-searcher v0.1.17
   Compiling schemars v1.2.3
   Compiling tempfile v3.27.0
   Compiling sha2 v0.11.3
   Compiling rayon v1.12.0
   Compiling arbitrary v1.5.0
   Compiling etcetera v0.8.0
   Compiling toml v0.9.12+spec-1.1.0
   Compiling fluent-uri v0.1.4
   Compiling clap-cargo v0.18.3
   Compiling parking_lot v0.12.5
   Compiling serde-saphyr v3.1.0
   Compiling serde_repr v0.1.20
   Compiling hashlink v0.9.1
   Compiling crossbeam-channel v0.5.17
   Compiling term_size v0.3.2
   Compiling unsafe-libyaml v0.2.11
   Compiling tinyvec v1.13.3
   Compiling fallible-iterator v0.3.0
   Compiling fallible-streaming-iterator v0.1.9
   Compiling ryu v1.0.23
   Compiling hex v0.4.3
   Compiling similar v3.3.0
   Compiling lsp-types v0.97.0
   Compiling sha1 v0.10.7
   Compiling sha2 v0.10.9
   Compiling futures v0.3.32
   Compiling sharded-slab v0.1.7
   Compiling serde_yaml v0.9.34+deprecated
   Compiling matchers v0.2.0
   Compiling tracing-log v0.2.0
   Compiling unicode-normalization v0.1.25
   Compiling fs2 v0.4.3
   Compiling thread_local v1.1.9
   Compiling snipstop-core v0.1.0 (https://github.com/bbugyi200/snipstop?rev=021c9fccb5f1d30163c4a0cae42efc8ddd72d4c5#021c9fcc)
   Compiling unicode-casefold v0.2.0
   Compiling nu-ansi-term v0.50.3
   Compiling semver v1.0.28
   Compiling tower-lsp-server v0.21.1
   Compiling tracing-subscriber v0.3.23
   Compiling rusqlite v0.32.1
   Compiling sase_core v0.48.0 (/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18/sase/repos/linked/sase-core/crates/sase_core)
athena-rustc-queue: waiting for compile slot crate=sase_core elapsed=0s prio=normal reason=earlier
athena-rustc-queue: waiting for compile slot crate=sase_core elapsed=60s prio=normal reason=priority
athena-rustc-queue: waiting for compile slot crate=sase_core elapsed=120s prio=normal reason=slot
athena-rustc-queue: update drain grace expired; admitting sase_core under ordinary rules
athena-rustc-queue: admitted crate=sase_core prio=normal waited=170.1s mem=40GiB overlap=yes
   Compiling sase_macro_lsp v0.48.0 (/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18/sase/repos/linked/sase-core/crates/sase_macro_lsp)
error: recipe `rust-lsp-install` was terminated on line 1591 by signal 15
error: recipe `rust-install` was terminated on line 1400 by signal 15
error: recipe `_setup` was terminated on line 174 by signal 15

