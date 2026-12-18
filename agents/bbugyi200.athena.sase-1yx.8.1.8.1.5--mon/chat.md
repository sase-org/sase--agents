# Chat History - ace-run (sase-1yx.8.1.8.1.5--mon)

- **TIMESTAMP:** 2026-12-18 04:19:51 EST
- **MODEL:** muse/muse-spark-1.3-contributor
- **AGENT:** sase-1yx.8.1.8.1.5--mon

## Prompt

sase monitor start --command 'S15=/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_15; SASEBOB=$S15/sase/repos/linked/sase-bob; BOBCLI=$S15/sase/repos/external/projects/bob-cli; cd $BOBCLI && cargo build --locked --bin bob && cd $SASEBOB && SASE_PYTHON_PATH=$S15 SASE_RUST_CORE_PATH=$S15/sase/repos/linked/sase-core just install-venv && uv pip install --python .venv/bin/python --no-deps $S15/sase/repos/linked/sase-research-artifacts && BOB_E2E_BIN=$BOBCLI/target/debug/bob SASE_PYTHON_PATH=$S15 SASE_RUST_CORE_PATH=$S15/sase/repos/linked/sase-core just e2e tests/e2e/test_real_sase_routes.py && sase tool run check' --reason 'Build source env and verify routes e2e proofs for bead sase-1yx.8.1.8.1.5'

## Response

sase tool run dc85e4d794d4fe9bfa16634d051b47ed
   Compiling proc-macro2 v1.0.106
   Compiling unicode-ident v1.0.24
   Compiling quote v1.0.45
   Compiling cfg-if v1.0.4
   Compiling siphasher v1.0.4
   Compiling typenum v1.20.1
   Compiling stable_deref_trait v1.2.1
   Compiling version_check v0.9.5
   Compiling libc v0.2.186
   Compiling smallvec v1.15.2
   Compiling fastrand v2.5.0
   Compiling memchr v2.8.1
   Compiling parking_lot_core v0.9.12
   Compiling bitflags v2.12.1
   Compiling new_debug_unreachable v1.0.6
   Compiling writeable v0.6.4
   Compiling litemap v0.8.3
   Compiling autocfg v1.5.1
   Compiling scopeguard v1.2.0
   Compiling shlex v2.0.1
   Compiling serde_core v1.0.228
   Compiling precomputed-hash v0.1.1
   Compiling allocator-api2 v0.2.21
   Compiling phf_shared v0.14.0
   Compiling equivalent v1.0.2
   Compiling foldhash v0.2.0
   Compiling generic-array v0.14.7
   Compiling lock_api v0.4.14
   Compiling utf8_iter v1.0.4
   Compiling crc32fast v1.5.0
   Compiling find-msvc-tools v0.1.9
   Compiling simd-adler32 v0.3.9
   Compiling icu_properties_data v2.3.0
   Compiling itoa v1.0.18
   Compiling num-traits v0.2.19
   Compiling icu_normalizer_data v2.3.0
   Compiling serde v1.0.228
   Compiling rand_core v0.10.1
   Compiling utf8parse v0.2.2
   Compiling log v0.4.30
   Compiling getrandom v0.4.2
   Compiling phf_generator v0.14.0
   Compiling cc v1.2.63
   Compiling adler2 v2.0.1
   Compiling hashbrown v0.17.1
   Compiling anstyle-query v1.1.5
   Compiling anstyle-parse v1.0.0
   Compiling cpufeatures v0.3.0
   Compiling tinyvec_macros v0.1.1
   Compiling miniz_oxide v0.8.9
   Compiling dtoa v1.0.11
   Compiling phf_codegen v0.14.0
   Compiling anstyle v1.0.14
   Compiling colorchoice v1.0.5
   Compiling is_terminal_polyfill v1.70.2
   Compiling tinyvec v1.11.0
   Compiling tendril v0.5.1
   Compiling hybrid-array v0.4.12
   Compiling dtoa-short v0.3.5
   Compiling zmij v1.0.21
   Compiling weezl v0.1.12
   Compiling clap_lex v1.1.0
   Compiling anstream v1.0.0
   Compiling unicode-width v0.2.3
   Compiling syn v3.0.6
   Compiling syn v2.0.117
   Compiling string_cache_codegen v0.11.2
   Compiling flate2 v1.1.9
   Compiling strsim v0.11.1
   Compiling rquickjs-sys v0.12.1
   Compiling cpufeatures v0.2.17
   Compiling thiserror v2.0.18
   Compiling parking_lot v0.12.5
   Compiling rustix v1.1.5
   Compiling unicode-normalization v0.1.25
   Compiling indexmap v2.14.0
   Compiling crypto-common v0.1.7
   Compiling block-padding v0.3.3
   Compiling block-buffer v0.10.4
   Compiling getopts v0.2.24
   Compiling clap_builder v4.6.7
   Compiling inout v0.1.4
   Compiling block-buffer v0.12.0
   Compiling crypto-common v0.2.2
   Compiling web_atoms v0.3.0
   Compiling string_cache v0.11.0
   Compiling digest v0.10.7
   Compiling chacha20 v0.10.2
   Compiling fdeflate v0.3.7
   Compiling aho-corasick v1.1.4
   Compiling cipher v0.4.4
   Compiling nom v8.0.0
   Compiling phf_shared v0.12.1
   Compiling servo_arc v0.5.0
   Compiling byteorder-lite v0.1.0
   Compiling zune-core v0.5.3
   Compiling regex-syntax v0.8.10
   Compiling color_quant v1.1.0
   Compiling pulldown-cmark v0.13.6
   Compiling bytecount v0.6.9
   Compiling serde_json v1.0.150
   Compiling iana-time-zone v0.1.65
   Compiling chrono-tz v0.10.4
   Compiling linux-raw-sys v0.12.1
   Compiling percent-encoding v2.3.2
   Compiling quick-error v2.0.1
   Compiling rustc-hash v2.1.3
   Compiling pxfm v0.1.30
   Compiling const-oid v0.10.2
   Compiling unicode-bidi v0.3.18
   Compiling unicode-properties v0.1.4
   Compiling zune-jpeg v0.5.15
   Compiling image-webp v0.2.4
   Compiling form_urlencoded v1.2.2
   Compiling gif v0.14.2
   Compiling digest v0.11.3
   Compiling phf v0.12.1
   Compiling ecb v0.1.2
   Compiling stringprep v0.1.5
   Compiling cbc v0.1.2
   Compiling aes v0.8.4
   Compiling png v0.18.1
   Compiling rand v0.10.1
   Compiling md-5 v0.10.6
   Compiling sha2 v0.10.9
   Compiling encoding_rs v0.8.35
   Compiling pulldown-cmark-escape v0.11.0
   Compiling unicase v2.10.0
   Compiling clap v4.6.7
   Compiling unsafe-libyaml v0.2.11
   Compiling ego-tree v0.11.1
   Compiling is_executable v1.0.6
   Compiling ttf-parser v0.25.1
   Compiling ryu v1.0.23
   Compiling bytemuck v1.25.2
   Compiling once_cell v1.21.4
   Compiling regex-automata v0.4.14
   Compiling rangemap v1.7.1
   Compiling phf_macros v0.14.0
   Compiling serde_derive v1.0.228
   Compiling derive_more-impl v2.1.1
   Compiling thiserror-impl v2.0.18
   Compiling nom_locate v5.0.0
   Compiling clap_complete v4.6.11
   Compiling synstructure v0.14.0
   Compiling zerovec-derive v0.11.6
   Compiling displaydoc v0.2.7
   Compiling cssparser-macros v0.7.1
   Compiling phf v0.14.0
   Compiling tempfile v3.27.0
   Compiling derive_more v2.1.1
   Compiling cssparser v0.38.0
   Compiling zerofrom-derive v0.1.8
   Compiling yoke-derive v0.8.4
   Compiling moxcms v0.8.1
   Compiling sha2 v0.11.0
   Compiling fs2 v0.4.3
   Compiling roxmltree v0.21.2
   Compiling hex v0.4.3
   Compiling glob v0.3.4
   Compiling base64 v0.22.1
   Compiling bob-obsidian-assets v0.1.0 (/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_15/sase/repos/external/projects/bob-cli/crates/bob-obsidian-assets)
   Compiling zerofrom v0.1.8
   Compiling similar v2.7.0
   Compiling selectors v0.41.0
   Compiling markup5ever v0.40.0
   Compiling yoke v0.8.3
   Compiling lopdf v0.40.0
   Compiling zerovec v0.11.8
   Compiling zerotrie v0.2.5
   Compiling html5ever v0.40.1
   Compiling regex v1.12.3
   Compiling chrono v0.4.44
   Compiling serde_yaml v0.9.34+deprecated
   Compiling tinystr v0.8.4
   Compiling potential_utf v0.1.6
   Compiling icu_collections v2.3.0
   Compiling icu_locale_core v2.3.0
   Compiling scraper v0.29.0
   Compiling icu_provider v2.3.1
   Compiling icu_properties v2.3.0
   Compiling icu_normalizer v2.3.0
   Compiling image v0.25.10
   Compiling idna_adapter v1.2.2
   Compiling idna v1.1.0
   Compiling url v2.5.8
   Compiling rquickjs-core v0.12.1
   Compiling rquickjs v0.12.1
   Compiling bob-obsidian v0.10.0 (/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_15/sase/repos/external/projects/bob-cli)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 2m 33s
Using CPython 3.14.7
Creating virtual environment at: .venv
Activate with: source .venv/bin/activate
Resolved 56 packages in 90ms
   Building sase-bob @ file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_15/sase/repos/linked/sase-bob
      Built sase-bob @ file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_15/sase/repos/linked/sase-bob
Prepared 1 package in 308ms
Installed 56 packages in 85ms
 + ast-serialize==0.13.1
 + attrs==26.1.0
 + bracex==3.3
 + coverage==7.18.0
 + iniconfig==2.3.1
 + jinja2==3.1.6
 + jsonschema==4.26.0
 + jsonschema-specifications==2025.9.1
 + librt==0.17.0
 + linkify-it-py==2.2.2
 + markdown-it-py==4.4.0
 + markupsafe==3.0.4
 + mdit-py-plugins==0.8.0
 + mdurl==0.1.2
 + mypy==2.5.0
 + mypy-extensions==1.2.0
 + packaging==26.4
 + pathspec==1.1.1
 + pillow==13.0.0
 + platformdirs==4.16.0
 + pluggy==1.7.0
 + pygments==2.19.2
 + pyinstrument==5.1.4
 + pytest==9.2.0
 + pytest-cov==7.1.0
 + pyyaml==6.0.5
 + referencing==0.37.0
 + resvg-py==0.3.3
 + rich==15.0.0
 + rpds-py==2026.9.1
 + ruamel-yaml==0.19.1
 + ruff==0.17.8
 + sase==0.19.0 (from file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_15)
 + sase-bob==0.1.0 (from file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_15/sase/repos/linked/sase-bob)
 + sase-core-rs==0.44.2
 + schedule==1.2.2
 + textual==8.2.8
 + tree-sitter==0.27.0
 + tree-sitter-bash==0.25.1
 + tree-sitter-css==0.25.0
 + tree-sitter-go==0.25.0
 + tree-sitter-html==0.23.2
 + tree-sitter-java==0.23.5
 + tree-sitter-javascript==0.25.0
 + tree-sitter-json==0.24.8
 + tree-sitter-markdown==0.5.4
 + tree-sitter-python==0.25.0
 + tree-sitter-regex==0.25.0
 + tree-sitter-rust==0.24.2
 + tree-sitter-sql==0.3.13
 + tree-sitter-toml==0.7.0
 + tree-sitter-xml==0.7.0
 + tree-sitter-yaml==0.7.2
 + types-pyyaml==6.0.12.20261217
 + typing-extensions==4.16.0
 + wcmatch==13.0.1
Resolved 44 packages in 5ms
   Building sase @ file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_15
      Built sase @ file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_15
Prepared 1 package in 521ms
Uninstalled 1 package in 3ms
Installed 1 package in 5ms
 ~ sase==0.19.0 (from file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_15)
Resolved 1 package in 65ms
Installed 1 package in 9ms
 + maturin==1.16.0
🍹 Building a mixed python/rust project
🐍 Found CPython 3.14 at /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_15/sase/repos/linked/sase-bob/.venv/bin/python
🔗 Found pyo3 bindings with abi3-py3.12 support
📡 Using build options features from pyproject.toml
   Compiling proc-macro2 v1.0.106
   Compiling quote v1.0.45
   Compiling unicode-ident v1.0.24
   Compiling libc v0.2.186
   Compiling cfg-if v1.0.4
   Compiling find-msvc-tools v0.1.9
   Compiling shlex v1.3.0
   Compiling zerocopy v0.8.48
   Compiling memchr v2.8.0
   Compiling serde_core v1.0.228
   Compiling autocfg v1.5.0
   Compiling itoa v1.0.18
   Compiling crossbeam-utils v0.8.21
   Compiling once_cell v1.21.4
   Compiling pin-project-lite v0.2.17
   Compiling bytes v1.11.1
   Compiling regex-syntax v0.8.10
   Compiling log v0.4.29
   Compiling serde v1.0.228
   Compiling siphasher v1.0.4
   Compiling futures-core v0.3.32
   Compiling zmij v1.0.21
   Compiling num-traits v0.2.19
   Compiling version_check v0.9.5
   Compiling cc v1.2.61
   Compiling crossbeam-epoch v0.9.21
   Compiling smallvec v1.15.1
   Compiling serde_json v1.0.149
   Compiling crossbeam-deque v0.8.8
   Compiling aho-corasick v1.1.4
   Compiling target-lexicon v0.12.16
   Compiling phf_shared v0.11.3
   Compiling stable_deref_trait v1.2.1
   Compiling futures-sink v0.3.32
   Compiling tracing-core v0.1.36
   Compiling equivalent v1.0.2
   Compiling hashbrown v0.17.0
   Compiling phf v0.11.3
   Compiling errno v0.3.14
   Compiling getrandom v0.2.17
   Compiling mio v1.2.0
   Compiling psm v0.1.24
   Compiling socket2 v0.6.3
   Compiling stacker v0.1.25
   Compiling futures-channel v0.3.32
   Compiling pyo3-build-config v0.22.6
   Compiling signal-hook-registry v1.4.8
   Compiling indexmap v2.14.0
   Compiling regex-automata v0.4.14
   Compiling ring v0.17.14
   Compiling syn v2.0.117
   Compiling syn v3.0.9
   Compiling futures-io v0.3.32
   Compiling rand_core v0.6.4
   Compiling slab v0.4.12
   Compiling ucd-trie v0.1.7
   Compiling tower-service v0.3.3
   Compiling futures-task v0.3.32
   Compiling iana-time-zone v0.1.65
   Compiling pest v2.9.4
   Compiling chrono v0.4.44
   Compiling bitflags v2.11.1
   Compiling ahash v0.8.12
   Compiling generic-array v0.14.7
   Compiling bstr v1.13.1
   Compiling ppv-lite86 v0.2.21
   Compiling litemap v0.8.2
   Compiling writeable v0.6.3
   Compiling httparse v1.10.1
   Compiling untrusted v0.9.0
   Compiling heck v0.5.0
   Compiling same-file v1.0.6
   Compiling libm v0.2.16
   Compiling rand_chacha v0.3.1
   Compiling http v1.4.0
   Compiling icu_normalizer_data v2.2.0
   Compiling walkdir v2.5.0
   Compiling typenum v1.20.0
   Compiling utf8_iter v1.0.4
   Compiling icu_properties_data v2.2.0
   Compiling rand v0.8.6
   Compiling pest_meta v2.9.4
   Compiling regex v1.12.3
   Compiling globset v0.4.19
   Compiling deunicode v1.6.2
   Compiling serde_derive v1.0.228
   Compiling synstructure v0.13.2
   Compiling tokio-macros v2.7.0
   Compiling parse-zoneinfo v0.3.1
   Compiling tracing-attributes v0.1.31
   Compiling zerovec-derive v0.11.3
   Compiling displaydoc v0.2.5
   Compiling phf_generator v0.11.3
   Compiling futures-macro v0.3.32
   Compiling http-body v1.0.1
   Compiling tokio v1.52.2
   Compiling pest_generator v2.9.4
   Compiling ignore v0.4.32
   Compiling phf_codegen v0.11.3
   Compiling zerofrom-derive v0.1.7
   Compiling yoke-derive v0.8.2
   Compiling tracing v0.1.44
   Compiling futures-util v0.3.32
   Compiling fnv v1.0.7
   Compiling httpdate v1.0.3
   Compiling zerofrom v0.1.7
   Compiling chrono-tz-build v0.3.0
   Compiling lazy_static v1.5.0
   Compiling tower-layer v0.3.3
   Compiling parking_lot_core v0.9.12
   Compiling pest_derive v2.9.4
   Compiling http v0.2.12
   Compiling humansize v2.1.3
   Compiling slug v0.1.6
   Compiling hashbrown v0.14.5
   Compiling yoke v0.8.2
   Compiling chrono-tz v0.9.0
   Compiling globwalk v0.9.1
   Compiling encoding_rs v0.8.35
   Compiling zerovec v0.11.6
   Compiling zerotrie v0.2.4
   Compiling scopeguard v1.2.0
   Compiling thiserror v1.0.69
   Compiling ryu v1.0.23
   Compiling percent-encoding v2.3.2
   Compiling unicode-segmentation v1.13.3
   Compiling vcpkg v0.2.15
   Compiling anstyle v1.0.14
   Compiling either v1.19.0
   Compiling sync_wrapper v1.0.2
   Compiling rustls v0.21.12
   Compiling pkg-config v0.3.33
   Compiling clap_lex v1.1.1
   Compiling rayon-core v1.13.0
   Compiling tinystr v0.8.3
   Compiling potential_utf v0.1.5
   Compiling lock_api v0.4.14
   Compiling form_urlencoded v1.2.2
   Compiling json5 v0.4.1
   Compiling crypto-common v0.1.7
   Compiling block-buffer v0.10.4
   Compiling clap_builder v4.6.7
   Compiling libsqlite3-sys v0.30.1
   Compiling thiserror-impl v1.0.69
   Compiling icu_collections v2.2.0
   Compiling clap_derive v4.6.7
   Compiling icu_locale_core v2.2.0
   Compiling time-core v0.1.8
   Compiling rustix v1.1.4
   Compiling winnow v1.0.4
   Compiling thiserror v2.0.18
   Compiling try-lock v0.2.5
   Compiling powerfmt v0.2.0
   Compiling num-conv v0.2.1
   Compiling getrandom v0.4.2
   Compiling rustversion v1.0.22
   Compiling want v0.3.1
   Compiling encoding_rs_io v0.1.8
   Compiling deranged v0.5.8
   Compiling toml_parser v1.1.5+spec-1.1.0
   Compiling time-macros v0.2.27
   Compiling tera v1.20.1
   Compiling sase_workspace_hack v0.1.0 (/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_15/sase/repos/linked/sase-core/crates/sase_workspace_hack)
   Compiling digest v0.10.7
   Compiling tokio-util v0.7.18
   Compiling tower v0.5.3
   Compiling icu_provider v2.2.0
   Compiling itertools v0.11.0
   Compiling sct v0.7.1
   Compiling rustls-webpki v0.101.7
   Compiling http-body v0.4.6
   Compiling colored v2.2.0
   Compiling http-body-util v0.1.3
   Compiling thiserror-impl v2.0.18
   Compiling derive_arbitrary v1.5.0
   Compiling clap v4.6.7
   Compiling icu_properties v2.2.0
   Compiling icu_normalizer v2.2.0
   Compiling num-integer v0.1.46
   Compiling pyo3-macros-backend v0.22.6
   Compiling pyo3-ffi v0.22.6
   Compiling serde_spanned v1.1.2
   Compiling toml_datetime v0.7.5+spec-1.1.0
   Compiling h2 v0.3.27
   Compiling socket2 v0.5.10
   Compiling memmap2 v0.9.11
   Compiling grep-matcher v0.1.9
   Compiling winnow v0.7.15
   Compiling linux-raw-sys v0.12.1
   Compiling cpufeatures v0.2.17
   Compiling home v0.5.12
   Compiling mime v0.3.17
   Compiling tokei v15.0.0
   Compiling toml_writer v1.1.3+spec-1.1.0
   Compiling atomic-waker v1.1.2
   Compiling grep-searcher v0.1.17
   Compiling etcetera v0.8.0
   Compiling idna_adapter v1.2.2
   Compiling num-bigint v0.4.6
   Compiling table_formatter v0.6.1
   Compiling time v0.3.47
   Compiling rayon v1.12.0
   Compiling hyper v1.9.0
   Compiling idna v1.1.0
   Compiling clap-cargo v0.18.3
   Compiling arbitrary v1.5.0
   Compiling toml v0.9.12+spec-1.1.0
   Compiling parking_lot v0.12.5
   Compiling dashmap v6.1.0
   Compiling serde_urlencoded v0.7.1
   Compiling hashlink v0.9.1
   Compiling async-trait v0.1.89
   Compiling crossbeam-channel v0.5.17
   Compiling term_size v0.3.2
   Compiling memoffset v0.9.1
   Compiling unsafe-libyaml v0.2.11
   Compiling fallible-streaming-iterator v0.1.9
   Compiling fastrand v2.4.1
   Compiling base64 v0.22.1
   Compiling tinyvec v1.13.3
   Compiling fallible-iterator v0.3.0
   Compiling base64 v0.21.7
   Compiling simple_asn1 v0.6.4
   Compiling axum-core v0.4.5
   Compiling tokio-rustls v0.24.1
   Compiling url v2.5.8
   Compiling tempfile v3.27.0
   Compiling hyper-util v0.1.20
   Compiling pem v3.0.6
   Compiling hyper v0.14.32
   Compiling unicode-normalization v0.1.25
   Compiling rustls-pemfile v1.0.4
   Compiling sha1 v0.10.7
   Compiling serde_yaml v0.9.34+deprecated
   Compiling sha2 v0.10.9
   Compiling matchers v0.2.0
   Compiling sharded-slab v0.1.7
   Compiling async-stream-impl v0.3.6
   Compiling pyo3 v0.22.6
   Compiling serde_path_to_error v0.1.20
   Compiling tracing-log v0.2.0
   Compiling fs2 v0.4.3
   Compiling thread_local v1.1.9
   Compiling ipnet v2.12.0
   Compiling nu-ansi-term v0.50.3
   Compiling unicode-width v0.2.2
   Compiling webpki-roots v0.25.4
   Compiling matchit v0.7.3
   Compiling unicode-casefold v0.2.0
   Compiling semver v1.0.28
   Compiling sync_wrapper v0.1.2
   Compiling hex v0.4.3
   Compiling async-stream v0.3.6
   Compiling jsonwebtoken v9.3.1
   Compiling tracing-subscriber v0.3.23
   Compiling pyo3-macros v0.22.6
   Compiling tower-http v0.5.2
   Compiling indoc v2.0.7
   Compiling unindent v0.2.4
   Compiling axum v0.7.9
   Compiling hyper-rustls v0.24.2
   Compiling reqwest v0.11.27
   Compiling rusqlite v0.32.1
   Compiling sase_core v0.46.9 (/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_15/sase/repos/linked/sase-core/crates/sase_core)
   Compiling sase_gateway v0.46.9 (/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_15/sase/repos/linked/sase-core/crates/sase_gateway)
   Compiling sase_core_py v0.46.9 (/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_15/sase/repos/linked/sase-core/crates/sase_core_py)
    Finished `release` profile [optimized] target(s) in 14m 49s
📦 Built wheel for abi3 Python ≥ 3.12 to /home/bryan/.cache/sase/tmp/agent-tmp/gh_sase-org__sase-ws0-261217_215943/.tmpy3WhiI/sase_core_rs-0.46.9-cp312-abi3-linux_x86_64.whl
✏️ Setting installed package as editable
🛠 Installed sase-core-rs-0.46.9
Resolved 1 package in 1ms
   Building sase @ file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_15
      Built sase @ file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_15
Prepared 1 package in 629ms
Uninstalled 1 package in 3ms
Installed 1 package in 6ms
 ~ sase==0.19.0 (from file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_15)
Resolved 1 package in 2ms
   Building sase-research-artifacts @ file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_15/sase/repos/linked/sase-research-artifacts
      Built sase-research-artifacts @ file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_15/sase/repos/linked/sase-research-artifacts
Prepared 1 package in 311ms
Installed 1 package in 2ms
 + sase-research-artifacts==0.3.1 (from file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_15/sase/repos/linked/sase-research-artifacts)
just e2e needs BOB_E2E_BIN set to an absolute debug bob executable.
Build it from the bob-cli checkout (debug profile, so fault points exist):
  cargo build --locked --bin bob
  BOB_E2E_BIN="$(pwd)/target/debug/bob" just e2e
(run `just e2e` from the sase-bob checkout). It never falls back to PATH.
error: recipe `e2e` failed on line 103 with exit code 2
failed  exit=2  duration=1047417ms

