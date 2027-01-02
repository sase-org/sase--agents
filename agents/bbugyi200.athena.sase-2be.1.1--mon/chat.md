# Chat History - ace-run (sase-2be.1.1--mon)

- **TIMESTAMP:** 2027-01-01 22:24:29 EST
- **MODEL:** agy/gemini-4-neon-xhigh
- **AGENT:** sase-2be.1.1--mon

## Prompt

sase monitor start --command 'sase tool run check' --reason 'Verify sase-telegram lint and pytest after decoupling repeat_launcher for sase-2be.1.1'

## Response

Local commands in /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/sase/repos/linked/sase-telegram/sase.yml were skipped (no-acknowledgment); run `sase config trust allow /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/sase/repos/linked/sase-telegram` after review.
sase tool run d48bf103cd177bea04201e1fabba9143
sase: waiting for a check slot (limit 2: 2 running, 0 ahead)
sase: check slot granted after 14m 30s
Using CPython 3.14.7
Creating virtual environment at: .venv
Activate with: source .venv/bin/activate
Resolved 64 packages in 120ms
   Building sase-telegram @ file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/sase/repos/linked/sase-telegram
      Built sase-telegram @ file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/sase/repos/linked/sase-telegram
Prepared 1 package in 444ms
Installed 64 packages in 204ms
 + anyio==4.17.0
 + ast-serialize==0.13.1
 + attrs==26.2.0
 + bracex==3.4
 + certifi==2026.11.20
 + coverage==7.18.1
 + h11==0.16.0
 + httpcore==1.0.9
 + httpx==0.28.1
 + idna==3.22
 + iniconfig==2.3.1
 + jinja2==3.1.6
 + jsonschema==4.26.0
 + jsonschema-specifications==2025.9.1
 + librt==0.17.0
 + linkify-it-py==2.2.3
 + markdown-it-py==4.4.0
 + markupsafe==3.0.4
 + mdit-py-plugins==0.8.0
 + mdurl==0.1.2
 + mutagen==1.48.1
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
 + pytest-mock==3.17.0
 + python-telegram-bot==22.8
 + pyyaml==6.0.5
 + referencing==0.37.0
 + resvg-py==0.3.3
 + rich==15.0.0
 + rpds-py==2026.12.2
 + ruamel-yaml==0.19.1
 + ruff==0.17.8
 + sase==0.20.0 (from file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10)
 + sase-core-rs==0.47.4
 + sase-telegram==0.4.42 (from file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/sase/repos/linked/sase-telegram)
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
 + tree-sitter-yaml==0.8.0
 + typing-extensions==4.16.0
 + wcmatch==13.0.3
just _install-local-sase-core
Resolved 1 package in 90ms
Installed 1 package in 48ms
 + maturin==1.17.3
cd '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/sase/repos/linked/sase-core/crates/sase_core_py' && VIRTUAL_ENV='/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/sase/repos/linked/sase-telegram/.venv' PYO3_USE_ABI3_FORWARD_COMPATIBILITY=1 '/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/sase/repos/linked/sase-telegram/.venv/bin/maturin' develop --release
🍹 Building a mixed python/rust project
🐍 Found CPython 3.14 at /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/sase/repos/linked/sase-telegram/.venv/bin/python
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
   Compiling crossbeam-utils v0.8.21
   Compiling once_cell v1.21.4
   Compiling pin-project-lite v0.2.17
   Compiling serde v1.0.228
   Compiling bytes v1.11.1
   Compiling zmij v1.0.21
   Compiling regex-syntax v0.8.10
   Compiling log v0.4.29
   Compiling smallvec v1.15.1
   Compiling siphasher v1.0.4
   Compiling cc v1.2.61
   Compiling futures-core v0.3.32
   Compiling version_check v0.9.5
   Compiling aho-corasick v1.1.4
   Compiling serde_json v1.0.149
   Compiling getrandom v0.2.17
   Compiling num-traits v0.2.19
   Compiling crossbeam-epoch v0.9.21
   Compiling target-lexicon v0.12.16
   Compiling errno v0.3.14
   Compiling crossbeam-deque v0.8.8
   Compiling equivalent v1.0.2
   Compiling hashbrown v0.17.0
   Compiling futures-sink v0.3.32
   Compiling stable_deref_trait v1.2.1
   Compiling mio v1.2.0
   Compiling phf_shared v0.11.3
   Compiling ppv-lite86 v0.2.21
   Compiling psm v0.1.24
   Compiling socket2 v0.6.3
   Compiling tracing-core v0.1.36
   Compiling typenum v1.20.0
   Compiling rand_core v0.6.4
   Compiling signal-hook-registry v1.4.8
   Compiling futures-channel v0.3.32
   Compiling regex-automata v0.4.14
   Compiling indexmap v2.14.0
   Compiling phf v0.11.3
   Compiling stacker v0.1.25
   Compiling rand_chacha v0.3.1
   Compiling ring v0.17.14
   Compiling futures-task v0.3.32
   Compiling iana-time-zone v0.1.65
   Compiling regex v1.12.3
   Compiling futures-io v0.3.32
   Compiling ucd-trie v0.1.7
   Compiling rand v0.8.6
   Compiling tower-service v0.3.3
   Compiling slab v0.4.12
   Compiling pyo3-build-config v0.22.6
   Compiling syn v2.0.117
   Compiling syn v3.0.9
   Compiling chrono v0.4.44
   Compiling parse-zoneinfo v0.3.1
   Compiling pest v2.9.4
   Compiling bitflags v2.11.1
   Compiling phf_generator v0.11.3
   Compiling ahash v0.8.12
   Compiling generic-array v0.14.7
   Compiling bstr v1.13.1
   Compiling serde_derive v1.0.228
   Compiling synstructure v0.13.2
   Compiling tokio-macros v2.7.0
   Compiling zerovec-derive v0.11.3
   Compiling tracing-attributes v0.1.31
   Compiling displaydoc v0.2.5
   Compiling futures-macro v0.3.32
   Compiling phf_codegen v0.11.3
   Compiling tokio v1.52.2
   Compiling pest_meta v2.9.4
   Compiling futures-util v0.3.32
   Compiling httparse v1.10.1
   Compiling tracing v0.1.44
   Compiling anstyle v1.0.14
   Compiling same-file v1.0.6
   Compiling litemap v0.8.2
   Compiling chrono-tz-build v0.3.0
   Compiling heck v0.5.0
   Compiling writeable v0.6.3
   Compiling zerofrom-derive v0.1.7
   Compiling yoke-derive v0.8.2
   Compiling untrusted v0.9.0
   Compiling libm v0.2.16
   Compiling walkdir v2.5.0
   Compiling pest_generator v2.9.4
   Compiling zerofrom v0.1.7
   Compiling globset v0.4.19
   Compiling http v1.4.0
   Compiling encoding_rs v0.8.35
   Compiling icu_properties_data v2.2.0
   Compiling icu_normalizer_data v2.2.0
   Compiling chrono-tz v0.9.0
   Compiling utf8_iter v1.0.4
   Compiling yoke v0.8.2
   Compiling pest_derive v2.9.4
   Compiling tokio-util v0.7.18
   Compiling ignore v0.4.32
   Compiling http-body v1.0.1
   Compiling hybrid-array v0.4.16
   Compiling lazy_static v1.5.0
   Compiling deunicode v1.6.2
   Compiling httpdate v1.0.3
   Compiling tower-layer v0.3.3
   Compiling fnv v1.0.7
   Compiling thiserror v2.0.18
   Compiling parking_lot_core v0.9.12
   Compiling zerovec v0.11.6
   Compiling zerotrie v0.2.4
   Compiling hashbrown v0.14.5
   Compiling encoding_rs_io v0.1.8
   Compiling globwalk v0.9.1
   Compiling thiserror-impl v2.0.18
   Compiling pkg-config v0.3.33
   Compiling http v0.2.12
   Compiling percent-encoding v2.3.2
   Compiling humansize v2.1.3
   Compiling slug v0.1.6
   Compiling ryu v1.0.23
   Compiling cpufeatures v0.3.2
   Compiling scopeguard v1.2.0
   Compiling tinystr v0.8.3
   Compiling potential_utf v0.1.5
   Compiling unicode-segmentation v1.13.3
   Compiling ref-cast v1.0.27
   Compiling rustls v0.21.12
   Compiling getrandom v0.4.2
   Compiling rustix v1.1.4
   Compiling either v1.19.0
   Compiling base64 v0.21.7
   Compiling vcpkg v0.2.15
   Compiling rayon-core v1.13.0
   Compiling clap_lex v1.1.1
   Compiling sync_wrapper v1.0.2
   Compiling thiserror v1.0.69
   Compiling icu_collections v2.2.0
   Compiling lock_api v0.4.14
   Compiling form_urlencoded v1.2.2
   Compiling icu_locale_core v2.2.0
   Compiling rustls-webpki v0.101.7
   Compiling sct v0.7.1
   Compiling crypto-common v0.2.2
   Compiling block-buffer v0.12.3
   Compiling libsqlite3-sys v0.30.1
   Compiling block-buffer v0.10.4
   Compiling crypto-common v0.1.7
   Compiling json5 v0.4.1
   Compiling clap_builder v4.6.7
   Compiling clap_derive v4.6.7
   Compiling ref-cast-impl v1.0.27
   Compiling serde_derive_internals v0.30.0
   Compiling thiserror-impl v1.0.69
   Compiling try-lock v0.2.5
   Compiling linux-raw-sys v0.12.1
   Compiling icu_provider v2.2.0
   Compiling const-oid v0.10.3
   Compiling rustversion v1.0.22
   Compiling time-core v0.1.8
   Compiling winnow v1.0.4
   Compiling unicode-width v0.2.2
   Compiling powerfmt v0.2.0
   Compiling num-conv v0.2.1
   Compiling digest v0.10.7
   Compiling schemars_derive v1.2.3
   Compiling want v0.3.1
   Compiling clap v4.6.7
   Compiling icu_properties v2.2.0
   Compiling icu_normalizer v2.2.0
   Compiling digest v0.11.3
   Compiling annotate-snippets v0.12.18
   Compiling toml_parser v1.1.5+spec-1.1.0
   Compiling deranged v0.5.8
   Compiling time-macros v0.2.27
   Compiling tower v0.5.3
   Compiling itertools v0.11.0
   Compiling idna_adapter v1.2.2
   Compiling h2 v0.3.27
   Compiling http-body v0.4.6
   Compiling colored v2.2.0
   Compiling http-body-util v0.1.3
   Compiling pyo3-macros-backend v0.22.6
   Compiling pyo3-ffi v0.22.6
   Compiling derive_arbitrary v1.5.0
   Compiling serde_spanned v1.1.2
   Compiling toml_datetime v0.7.5+spec-1.1.0
   Compiling num-integer v0.1.46
   Compiling granit-parser v3.1.1
   Compiling socket2 v0.5.10
   Compiling memmap2 v0.9.11
   Compiling grep-matcher v0.1.9
   Compiling dyn-clone v1.0.20
   Compiling mime v0.3.17
   Compiling cpufeatures v0.2.17
   Compiling home v0.5.12
   Compiling fastrand v2.4.1
   Compiling toml_writer v1.1.3+spec-1.1.0
   Compiling atomic-waker v1.1.2
   Compiling winnow v0.7.15
   Compiling nohash-hasher v0.2.0
   Compiling grep-searcher v0.1.17
   Compiling schemars v1.2.3
   Compiling num-bigint v0.4.6
   Compiling sha2 v0.11.3
   Compiling etcetera v0.8.0
   Compiling hyper v0.14.32
   Compiling tempfile v3.27.0
   Compiling table_formatter v0.6.1
   Compiling arbitrary v1.5.0
   Compiling time v0.3.47
   Compiling hyper v1.9.0
   Compiling serde-saphyr v3.1.0
   Compiling rayon v1.12.0
   Compiling tera v1.20.1
   Compiling sase_workspace_hack v0.1.0 (/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/sase/repos/linked/sase-core/crates/sase_workspace_hack)
   Compiling toml v0.9.12+spec-1.1.0
   Compiling idna v1.1.0
   Compiling tokio-rustls v0.24.1
   Compiling clap-cargo v0.18.3
   Compiling parking_lot v0.12.5
   Compiling dashmap v6.1.0
   Compiling serde_urlencoded v0.7.1
   Compiling hashlink v0.9.1
   Compiling async-trait v0.1.89
   Compiling crossbeam-channel v0.5.17
   Compiling term_size v0.3.2
   Compiling memoffset v0.9.1
   Compiling hex v0.4.3
   Compiling similar v3.3.0
   Compiling fallible-iterator v0.3.0
   Compiling fallible-streaming-iterator v0.1.9
   Compiling tinyvec v1.13.3
   Compiling base64 v0.22.1
   Compiling unsafe-libyaml v0.2.11
   Compiling hyper-rustls v0.24.2
   Compiling url v2.5.8
   Compiling axum-core v0.4.5
   Compiling hyper-util v0.1.20
   Compiling simple_asn1 v0.6.4
   Compiling sha2 v0.10.9
   Compiling sha1 v0.10.7
   Compiling unicode-normalization v0.1.25
   Compiling rustls-pemfile v1.0.4
   Compiling pem v3.0.6
   Compiling serde_yaml v0.9.34+deprecated
   Compiling sharded-slab v0.1.7
   Compiling matchers v0.2.0
   Compiling tokei v15.0.0
   Compiling pyo3 v0.22.6
   Compiling async-stream-impl v0.3.6
   Compiling serde_path_to_error v0.1.20
   Compiling tracing-log v0.2.0
   Compiling fs2 v0.4.3
   Compiling thread_local v1.1.9
   Compiling sync_wrapper v0.1.2
   Compiling semver v1.0.28
   Compiling unicode-casefold v0.2.0
   Compiling nu-ansi-term v0.50.3
   Compiling matchit v0.7.3
   Compiling webpki-roots v0.25.4
   Compiling ipnet v2.12.0
   Compiling jsonwebtoken v9.3.1
   Compiling async-stream v0.3.6
   Compiling tower-http v0.5.2
   Compiling indoc v2.0.7
   Compiling axum v0.7.9
   Compiling tracing-subscriber v0.3.23
   Compiling unindent v0.2.4
   Compiling pyo3-macros v0.22.6
   Compiling reqwest v0.11.27
   Compiling snipstop-core v0.1.0 (https://github.com/bbugyi200/snipstop?rev=021c9fccb5f1d30163c4a0cae42efc8ddd72d4c5#021c9fcc)
   Compiling rusqlite v0.32.1
   Compiling sase_core v0.50.0 (/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/sase/repos/linked/sase-core/crates/sase_core)
athena-rustc-queue: admitted crate=sase_core prio=normal waited=0.0s mem=33GiB overlap=no
   Compiling sase_gateway v0.50.0 (/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/sase/repos/linked/sase-core/crates/sase_gateway)
athena-rustc-queue: waiting for compile slot crate=sase_gateway elapsed=0s prio=normal reason=earlier
athena-rustc-queue: waiting for compile slot crate=sase_gateway elapsed=60s prio=normal reason=slot
athena-rustc-queue: waiting for compile slot crate=sase_gateway elapsed=120s prio=normal reason=slot
athena-rustc-queue: waiting for compile slot crate=sase_gateway elapsed=180s prio=normal reason=slot
athena-rustc-queue: admitted crate=sase_gateway prio=normal waited=220.1s mem=28GiB overlap=yes
   Compiling sase_core_py v0.50.0 (/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/sase/repos/linked/sase-core/crates/sase_core_py)
athena-rustc-queue: admitted crate=sase_core_rs prio=normal waited=0.0s mem=32GiB overlap=yes
    Finished `release` profile [optimized] target(s) in 16m 36s
📦 Built wheel for abi3 Python ≥ 3.12 to /home/bryan/.cache/sase/tmp/agent-tmp/gh_sase-org__sase-ws10-270101_210740/.tmpWsZ6oB/sase_core_rs-0.50.0-cp312-abi3-linux_x86_64.whl
✏️ Setting installed package as editable
🛠 Installed sase-core-rs-0.50.0
.venv/bin/ruff check src/ tests/
All checks passed!
.venv/bin/mypy
Success: no issues found in 68 source files
.venv/bin/pytest 
============================= test session starts ==============================
platform linux -- Python 3.14.7, pytest-9.2.0, pluggy-1.7.0 -- /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/sase/repos/linked/sase-telegram/.venv/bin/python
cachedir: .pytest_cache
rootdir: /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/sase/repos/linked/sase-telegram
configfile: pyproject.toml
testpaths: tests
plugins: mock-3.17.0, cov-7.1.0, anyio-4.17.0, platformdirs-4.16.0
collecting ... collected 1446 items

tests/test_bead_format.py::test_plan_bead_with_children_and_plan PASSED  [  0%]
tests/test_bead_format.py::test_phase_bead_with_parent_blocks_description_notes PASSED [  0%]
tests/test_bead_format.py::test_depends_on_section PASSED                [  0%]
tests/test_bead_format.py::test_flag_section_formats_key_thresholds_and_due_state PASSED [  0%]
tests/test_bead_format.py::test_minimal_bead PASSED                      [  0%]
tests/test_bead_format.py::test_unknown_section_passes_through PASSED    [  0%]
tests/test_bead_format.py::test_unicode_status_icons_preserved PASSED    [  0%]
tests/test_bead_format.py::test_parent_without_title PASSED              [  0%]
tests/test_bead_format.py::test_indented_caps_line_stays_in_description PASSED [  0%]
tests/test_bead_format.py::test_children_phases_subsections PASSED       [  0%]
tests/test_bead_format.py::test_indented_phases_outside_children_stays_body_text PASSED [  0%]
tests/test_bead_format.py::test_unknown_section_keeps_blank_lines PASSED [  0%]
tests/test_bead_format.py::test_description_multiline_reflow PASSED      [  0%]
tests/test_bead_format.py::TestParseBeadListJson::test_typical_envelope PASSED [  0%]
tests/test_bead_format.py::TestParseBeadListJson::test_empty_results PASSED [  1%]
tests/test_bead_format.py::TestParseBeadListJson::test_malformed_non_dict_payload PASSED [  1%]
tests/test_bead_format.py::TestParseBeadListJson::test_record_missing_optional_keys PASSED [  1%]
tests/test_bead_format.py::TestParseBeadListJson::test_unknown_status_falls_back_to_default_icon PASSED [  1%]
tests/test_bead_format.py::TestParseBeadListJson::test_record_missing_id_skipped PASSED [  1%]
tests/test_callback_data.py::TestEncode::test_basic_encode PASSED        [  1%]
tests/test_callback_data.py::TestEncode::test_exceeds_64_bytes PASSED    [  1%]
tests/test_callback_data.py::TestEncode::test_exactly_64_bytes PASSED    [  1%]
tests/test_callback_data.py::TestDecode::test_basic_decode PASSED        [  1%]
tests/test_callback_data.py::TestDecode::test_invalid_format_too_few_parts PASSED [  1%]
tests/test_callback_data.py::TestDecode::test_choice_with_colons PASSED  [  1%]
tests/test_callback_data.py::TestRoundtrip::test_encode_decode_roundtrip PASSED [  1%]
tests/test_callback_data.py::TestRoundtrip::test_generated_server_key_roundtrips_within_telegram_limit PASSED [  1%]
tests/test_callback_data.py::TestRoundtrip::test_compact_gate_tokens_roundtrip_within_telegram_limit[c1234] PASSED [  1%]
tests/test_callback_data.py::TestRoundtrip::test_compact_gate_tokens_roundtrip_within_telegram_limit[x1234] PASSED [  2%]
tests/test_callback_data.py::TestRoundtrip::test_compact_gate_tokens_roundtrip_within_telegram_limit[s1234] PASSED [  2%]
tests/test_capacity_command.py::test_reserved_and_registered PASSED      [  2%]
tests/test_capacity_command.py::test_private_command_and_actual_refresh_button PASSED [  2%]
tests/test_capacity_command.py::test_group_name_and_configured_chat_fallback[] PASSED [  2%]
tests/test_capacity_command.py::test_group_name_and_configured_chat_fallback[athena] PASSED [  2%]
tests/test_capacity_command.py::test_group_name_and_configured_chat_fallback[unknown] PASSED [  2%]
tests/test_capacity_command.py::test_misplaced_machine_hint_before_scan[apollo-This is athena. Send <code>@apollo /capacity</code> for apollo.] PASSED [  2%]
tests/test_capacity_command.py::test_misplaced_machine_hint_before_scan[@SASE_APOLLO_bot-This is athena. Send <code>@apollo /capacity</code> for apollo.] PASSED [  2%]
tests/test_capacity_command.py::test_misplaced_machine_hint_before_scan[all-Send <code>@all /capacity</code> for every machine.] PASSED [  2%]
tests/test_capacity_command.py::test_misplaced_machine_hint_before_scan[@ALL-Send <code>@all /capacity</code> for every machine.] PASSED [  2%]
tests/test_capacity_command.py::test_command_leaves_exceptions_to_dispatcher PASSED [  2%]
tests/test_capacity_command.py::test_invalid_tap_stops_before_scan[tap0-Invalid capacity action] PASSED [  2%]
tests/test_capacity_command.py::test_invalid_tap_stops_before_scan[tap1-Couldn't find the capacity card] PASSED [  2%]
tests/test_capacity_command.py::test_invalid_tap_stops_before_scan[tap2-Couldn't find the capacity card] PASSED [  2%]
tests/test_capacity_command.py::test_failed_refresh_keeps_card PASSED    [  3%]
tests/test_capacity_command.py::test_resend_same_card_once_after_failed_edit[False] PASSED [  3%]
tests/test_capacity_command.py::test_resend_same_card_once_after_failed_edit[True] PASSED [  3%]
tests/test_capacity_format.py::test_busy_card PASSED                     [  3%]
tests/test_capacity_format.py::test_verdict_and_queue_detail[ok-\U0001f7e2] PASSED [  3%]
tests/test_capacity_format.py::test_verdict_and_queue_detail[tight-\U0001f7e1] PASSED [  3%]
tests/test_capacity_format.py::test_verdict_and_queue_detail[full-\U0001f7e0] PASSED [  3%]
tests/test_capacity_format.py::test_verdict_and_queue_detail[over-\U0001f534] PASSED [  3%]
tests/test_capacity_format.py::test_verdict_and_queue_detail[blocked-\u26d4] PASSED [  3%]
tests/test_capacity_format.py::test_verdict_and_queue_detail[unknown-\u26aa] PASSED [  3%]
tests/test_capacity_format.py::test_idle_and_missing_verdict PASSED      [  3%]
tests/test_capacity_format.py::test_over_budget_and_blocked_subtotal PASSED [  3%]
tests/test_capacity_format.py::test_unavailable_shows_totals_and_override_only PASSED [  3%]
tests/test_capacity_format.py::test_expiring_override_uses_local_time_and_reported_source PASSED [  3%]
tests/test_capacity_format.py::test_fractional_claim_zero_weight_and_riders PASSED [  4%]
tests/test_capacity_format.py::test_non_capacity_reasons_are_kept[ready] PASSED [  4%]
tests/test_capacity_format.py::test_non_capacity_reasons_are_kept[held] PASSED [  4%]
tests/test_capacity_format.py::test_non_capacity_reasons_are_kept[deferred] PASSED [  4%]
tests/test_capacity_format.py::test_non_capacity_reasons_are_kept[never_fits] PASSED [  4%]
tests/test_capacity_format.py::test_non_capacity_reasons_are_kept[other] PASSED [  4%]
tests/test_capacity_format.py::test_capacity_only_default_weight_and_budget_need_no_explanation PASSED [  4%]
tests/test_capacity_format.py::test_hold_after_capacity_even_off_screen_suppresses_explanation PASSED [  4%]
tests/test_capacity_format.py::test_display_names_and_single_line_html PASSED [  4%]
tests/test_capacity_format.py::test_large_lists_fit_with_complete_tags_and_counts PASSED [  4%]
tests/test_capacity_format.py::test_hiding_every_row_preserves_counts PASSED [  4%]
tests/test_capacity_format.py::test_summary_survives_huge_budget_breakdown_and_escaped_diagnostics PASSED [  4%]
tests/test_conftest_env.py::test_agent_environment_is_scrubbed PASSED    [  4%]
tests/test_credentials.py::TestGetBotToken::test_returns_token_from_env_before_other_sources PASSED [  4%]
tests/test_credentials.py::TestGetBotToken::test_returns_token_from_file_before_pass PASSED [  4%]
tests/test_credentials.py::TestGetBotToken::test_returns_token_from_pass PASSED [  5%]
tests/test_credentials.py::TestGetBotToken::test_caches_result PASSED    [  5%]
tests/test_credentials.py::TestGetBotToken::test_rejects_group_or_other_readable_token_file PASSED [  5%]
tests/test_credentials.py::TestGetBotToken::test_raises_actionable_error_when_every_source_fails PASSED [  5%]
tests/test_credentials.py::TestBotTokenNegativeCache::test_failure_is_not_rerun_within_the_window PASSED [  5%]
tests/test_credentials.py::TestBotTokenNegativeCache::test_token_from_pass_is_picked_up_after_the_window PASSED [  5%]
tests/test_credentials.py::TestBotTokenNegativeCache::test_env_token_is_used_immediately_despite_a_cached_failure PASSED [  5%]
tests/test_credentials.py::TestBotTokenNegativeCache::test_token_file_is_used_immediately_despite_a_cached_failure PASSED [  5%]
tests/test_credentials.py::TestBotTokenNegativeCache::test_unusable_cache_record_is_ignored[{broken] PASSED [  5%]
tests/test_credentials.py::TestBotTokenNegativeCache::test_unusable_cache_record_is_ignored[{"version": 99, "failed_at": 0, "pass_failures": ["x"]}] PASSED [  5%]
tests/test_credentials.py::TestBotTokenNegativeCache::test_unusable_cache_record_is_ignored[{"version": 1, "failed_at": "soon", "pass_failures": ["x"]}] PASSED [  5%]
tests/test_credentials.py::TestBotTokenNegativeCache::test_unusable_cache_record_is_ignored[{"version": 1, "failed_at": 0, "pass_failures": [1]}] PASSED [  5%]
tests/test_credentials.py::TestBotTokenNegativeCache::test_record_from_the_future_counts_as_expired PASSED [  5%]
tests/test_credentials.py::TestGetChatId::test_returns_env_var PASSED    [  5%]
tests/test_credentials.py::TestGetChatId::test_strips_surrounding_whitespace PASSED [  6%]
tests/test_credentials.py::TestGetChatId::test_raises_when_missing PASSED [  6%]
tests/test_credentials.py::TestGetChatId::test_raises_when_empty_or_whitespace PASSED [  6%]
tests/test_credentials.py::TestGetChatId::test_group_chat_replaces_the_private_chat PASSED [  6%]
tests/test_credentials.py::TestGetChatId::test_machine_outside_the_group_keeps_its_private_chat PASSED [  6%]
tests/test_credentials.py::TestGetChatId::test_broken_group_never_falls_back_to_the_private_chat PASSED [  6%]
tests/test_credentials.py::TestGetBotUsername::test_returns_env_var PASSED [  6%]
tests/test_credentials.py::TestGetBotUsername::test_strips_surrounding_whitespace PASSED [  6%]
tests/test_credentials.py::TestGetBotUsername::test_raises_when_missing PASSED [  6%]
tests/test_credentials.py::TestGetBotUsername::test_raises_when_empty_or_whitespace PASSED [  6%]
tests/test_custom_commands.py::test_load_custom_commands_normalizes_valid_config PASSED [  6%]
tests/test_custom_commands.py::test_load_custom_commands_skips_invalid_and_reserved_entries PASSED [  6%]
tests/test_custom_commands.py::test_load_custom_commands_degrades_on_config_failure PASSED [  6%]
tests/test_custom_commands.py::test_run_custom_command_passes_raw_args_env_and_temp_cwd PASSED [  6%]
tests/test_custom_commands.py::test_run_custom_command_captures_failure PASSED [  6%]
tests/test_custom_commands.py::test_run_custom_command_reports_timeout PASSED [  7%]
tests/test_custom_commands.py::test_run_custom_command_reports_missing_executable PASSED [  7%]
tests/test_custom_commands.py::test_parse_command_output_with_frontmatter PASSED [  7%]
tests/test_custom_commands.py::test_parse_command_output_without_frontmatter PASSED [  7%]
tests/test_custom_commands.py::test_parse_command_output_tolerates_malformed_frontmatter PASSED [  7%]
tests/test_custom_commands.py::test_parse_command_output_keeps_unclosed_frontmatter_as_body PASSED [  7%]
tests/test_custom_gates.py::test_custom_gate_renders_expanded_group_with_compact_callbacks_and_fallback PASSED [  7%]
tests/test_custom_gates.py::test_declared_snippets_survive_a_redraw_and_leave_decisions_alone PASSED [  7%]
tests/test_custom_gates.py::test_older_sase_shows_the_gate_without_copy_buttons PASSED [  7%]
tests/test_custom_gates.py::test_task_triage_outbound_renders_tracks_attaches_and_launches PASSED [  7%]
tests/test_custom_gates.py::test_task_triage_close_uses_required_feedback_flow PASSED [  7%]
tests/test_custom_gates.py::test_task_triage_launch_collects_optional_feedback PASSED [  7%]
tests/test_custom_gates.py::test_task_triage_launch_tap_still_resolves_without_feedback PASSED [  7%]
tests/test_custom_gates.py::test_optional_feedback_callback_submits_expanded_group_selection PASSED [  7%]
tests/test_custom_gates.py::test_disabled_feedback_branch_has_no_feedback_button PASSED [  8%]
tests/test_custom_gates.py::test_registry_declared_generic_forms_render_keyboards PASSED [  8%]
tests/test_custom_gates.py::test_registry_drives_resolution_guard_and_inbound_kind_lookup PASSED [  8%]
tests/test_custom_gates.py::test_gate_callback_acknowledges_before_durable_submission PASSED [  8%]
tests/test_custom_gates.py::test_gate_callback_submission_error_sends_chat_message_after_ack PASSED [  8%]
tests/test_custom_gates.py::test_sudo_approve_selection_is_rejected_before_submission PASSED [  8%]
tests/test_custom_gates.py::test_group_selection_matrix_executes_options_in_query_order[one] PASSED [  8%]
tests/test_custom_gates.py::test_group_selection_matrix_executes_options_in_query_order[defaults] PASSED [  8%]
tests/test_custom_gates.py::test_group_selection_matrix_executes_options_in_query_order[all] PASSED [  8%]
tests/test_custom_gates.py::test_required_feedback_uses_generic_two_step_text_flow PASSED [  8%]
tests/test_custom_gates.py::test_hitl_uses_the_same_renderer_and_executor PASSED [  8%]
tests/test_custom_gates.py::test_launch_approval_uses_the_same_singleton_renderer PASSED [  8%]
tests/test_custom_gates.py::test_epic_approval_uses_singleton_branch_row PASSED [  8%]
tests/test_custom_gates.py::test_epic_validator_failure_preserves_gate_and_attachment PASSED [  8%]
tests/test_custom_gates.py::test_epic_approval_outbound_sends_generic_keyboard PASSED [  8%]
tests/test_custom_gates.py::test_plan_approval_outbound_names_rendered_pdf_after_durable_proposal[tale] PASSED [  9%]
tests/test_custom_gates.py::test_plan_approval_outbound_names_rendered_pdf_after_durable_proposal[epic] PASSED [  9%]
tests/test_custom_gates.py::test_tale_plan_pins_five_control_layout_and_submits_selected_options PASSED [  9%]
tests/test_custom_gates.py::test_declared_input_step_flow_collects_values_in_order PASSED [  9%]
tests/test_custom_gates.py::test_and_group_members_receive_only_their_own_declared_inputs PASSED [  9%]
tests/test_custom_gates.py::test_invalid_answer_reprompts_same_field_and_leaves_gate_pending PASSED [  9%]
tests/test_custom_gates.py::test_skip_omits_optional_field_and_is_refused_on_required_field PASSED [  9%]
tests/test_custom_gates.py::test_repeatable_enum_accumulates_toggles_and_submits_on_done PASSED [  9%]
tests/test_custom_gates.py::test_cancel_clears_input_block_and_leaves_gate_answerable PASSED [  9%]
tests/test_custom_gates.py::test_secret_field_is_refused_with_pointed_message PASSED [  9%]
tests/test_custom_gates.py::test_gate_without_declared_inputs_still_submits_immediately PASSED [  9%]
tests/test_custom_gates.py::test_optional_feedback_with_inputs_collects_both_and_submits PASSED [  9%]
tests/test_degraded.py::TestClassifyFailure::test_known_outages[exc0-credential_unavailable] PASSED [  9%]
tests/test_degraded.py::TestClassifyFailure::test_known_outages[exc1-group_invalid] PASSED [  9%]
tests/test_degraded.py::TestClassifyFailure::test_known_outages[exc2-bot_mismatch] PASSED [ 10%]
tests/test_degraded.py::TestClassifyFailure::test_known_outages[exc3-network_degraded] PASSED [ 10%]
tests/test_degraded.py::TestClassifyFailure::test_known_outages[exc4-network_degraded] PASSED [ 10%]
tests/test_degraded.py::TestClassifyFailure::test_known_outages[exc5-network_degraded] PASSED [ 10%]
tests/test_degraded.py::TestClassifyFailure::test_everything_else_is_unexpected[exc0] PASSED [ 10%]
tests/test_degraded.py::TestClassifyFailure::test_everything_else_is_unexpected[exc1] PASSED [ 10%]
tests/test_degraded.py::TestClassifyFailure::test_everything_else_is_unexpected[exc2] PASSED [ 10%]
tests/test_degraded.py::TestClassifyFailure::test_everything_else_is_unexpected[exc3] PASSED [ 10%]
tests/test_degraded.py::TestClassifyFailure::test_everything_else_is_unexpected[exc4] PASSED [ 10%]
tests/test_degraded.py::TestDegradedTracker::test_many_credential_failures_raise_one_notice_and_bounded_logs PASSED [ 10%]
tests/test_degraded.py::TestDegradedTracker::test_state_file_records_state_entered_at_last_seen_and_count PASSED [ 10%]
tests/test_degraded.py::TestDegradedTracker::test_recovery_logs_once_and_settles_the_notice PASSED [ 10%]
tests/test_degraded.py::TestDegradedTracker::test_success_when_healthy_is_silent PASSED [ 10%]
tests/test_degraded.py::TestDegradedTracker::test_reentry_after_recovery_raises_a_fresh_notice PASSED [ 10%]
tests/test_degraded.py::TestDegradedTracker::test_changing_state_settles_the_old_notice_and_raises_a_new_one PASSED [ 10%]
tests/test_degraded.py::TestDegradedTracker::test_scoped_success_does_not_clear_other_states PASSED [ 11%]
tests/test_degraded.py::TestDegradedTracker::test_components_are_tracked_independently PASSED [ 11%]
tests/test_degraded.py::TestDegradedTracker::test_unreadable_state_counts_as_healthy PASSED [ 11%]
tests/test_degraded.py::TestDegradedTracker::test_notice_store_failure_is_logged_and_tracking_continues PASSED [ 11%]
tests/test_degraded.py::TestDegradedTracker::test_short_network_flap_raises_no_notice PASSED [ 11%]
tests/test_degraded.py::TestDegradedTracker::test_network_outage_past_grace_raises_one_notice_and_settles PASSED [ 11%]
tests/test_degraded.py::TestDegradedTracker::test_legacy_network_record_with_notice_id_is_already_raised PASSED [ 11%]
tests/test_degraded.py::TestDegradedTracker::test_a_different_setup_problem_gets_its_own_notice PASSED [ 11%]
tests/test_degraded.py::TestDegradedTracker::test_unknown_component_or_state_is_rejected PASSED [ 11%]
tests/test_degraded.py::TestStoreBackedNotices::test_raise_creates_a_deduped_telegram_notice PASSED [ 11%]
tests/test_degraded.py::TestStoreBackedNotices::test_both_components_share_one_setup_notice[group_invalid] PASSED [ 11%]
tests/test_degraded.py::TestStoreBackedNotices::test_both_components_share_one_setup_notice[bot_mismatch] PASSED [ 11%]
tests/test_degraded.py::TestStoreBackedNotices::test_raise_after_a_settled_episode_creates_a_new_row PASSED [ 11%]
tests/test_degraded.py::TestStoreBackedNotices::test_raise_reuses_a_still_open_row PASSED [ 11%]
tests/test_degraded.py::TestStoreBackedNotices::test_settle_adds_a_note_then_dismisses PASSED [ 12%]
tests/test_degraded.py::TestSkipOutboundDelivery::test_outbound_never_delivers_its_own_notice PASSED [ 12%]
tests/test_degraded.py::TestSkipOutboundDelivery::test_shared_setup_notice_is_never_delivered[outbound] PASSED [ 12%]
tests/test_degraded.py::TestSkipOutboundDelivery::test_shared_setup_notice_is_never_delivered[receiver] PASSED [ 12%]
tests/test_degraded.py::TestSkipOutboundDelivery::test_receiver_notice_is_delivered_until_settled PASSED [ 12%]
tests/test_degraded.py::TestSkipOutboundDelivery::test_other_notifications_are_delivered[notification0] PASSED [ 12%]
tests/test_degraded.py::TestSkipOutboundDelivery::test_other_notifications_are_delivered[notification1] PASSED [ 12%]
tests/test_degraded.py::TestSkipOutboundDelivery::test_other_notifications_are_delivered[notification2] PASSED [ 12%]
tests/test_degraded.py::TestSkipOutboundDelivery::test_other_notifications_are_delivered[notification3] PASSED [ 12%]
tests/test_degraded.py::test_format_duration[0-0s] PASSED                [ 12%]
tests/test_degraded.py::test_format_duration[45-45s] PASSED              [ 12%]
tests/test_degraded.py::test_format_duration[750-12m 30s] PASSED         [ 12%]
tests/test_degraded.py::test_format_duration[900-15m] PASSED             [ 12%]
tests/test_degraded.py::test_format_duration[10800-3h] PASSED            [ 12%]
tests/test_degraded.py::test_format_duration[11100-3h 05m] PASSED        [ 13%]
tests/test_degraded.py::test_format_duration[172800-2d] PASSED           [ 13%]
tests/test_degraded.py::test_format_duration[187200-2d 4h] PASSED        [ 13%]
tests/test_degraded.py::test_format_duration[-5-0s] PASSED               [ 13%]
tests/test_doctor.py::test_healthy_machine PASSED                                                                                                                                                                                                                                                    [ 13%]
tests/test_doctor.py::test_asks_about_its_own_bot_in_the_group PASSED                                                                                                                                                                                                                                [ 13%]
tests/test_doctor.py::test_fresh_machine PASSED                                                                                                                                                                                                                                                      [ 13%]
tests/test_doctor.py::test_another_bots_token[sase_athena2_bot] PASSED                                                                                                                                                                                                                               [ 13%]
tests/test_doctor.py::test_another_bots_token[someone_else_bot] PASSED                                                                                                                                                                                                                               [ 13%]
tests/test_doctor.py::test_bot_outside_the_group[failure0] PASSED                                                                                                                                                                                                                                    [ 13%]
tests/test_doctor.py::test_bot_outside_the_group[failure1] PASSED                                                                                                                                                                                                                                    [ 13%]
tests/test_doctor.py::test_bot_that_left_the_group[left] PASSED                                                                                                                                                                                                                                      [ 13%]
tests/test_doctor.py::test_bot_that_left_the_group[kicked] PASSED                                                                                                                                                                                                                                    [ 13%]
tests/test_doctor.py::test_privacy_mode_blinds_only_ordinary_members[member-1] PASSED                                                                                                                                                                                                                [ 13%]
tests/test_doctor.py::test_privacy_mode_blinds_only_ordinary_members[administrator-0] PASSED                                                                                                                                                                                                         [ 13%]
tests/test_doctor.py::test_failed_calls_never_print_the_token[failure0-get_me] PASSED                                                                                                                                                                                                                [ 14%]
tests/test_doctor.py::test_failed_calls_never_print_the_token[failure0-get_chat_member] PASSED                                                                                                                                                                                                       [ 14%]
tests/test_doctor.py::test_failed_calls_never_print_the_token[failure1-get_me] PASSED                                                                                                                                                                                                                [ 14%]
tests/test_doctor.py::test_failed_calls_never_print_the_token[failure1-get_chat_member] PASSED                                                                                                                                                                                                       [ 14%]
tests/test_doctor.py::test_missing_token_leaves_the_jobs_alone PASSED                                                                                                                                                                                                                                [ 14%]
tests/test_doctor.py::test_without_a_group_only_the_bot_is_checked PASSED                                                                                                                                                                                                                            [ 14%]
tests/test_doctor.py::test_broken_group_and_unreadable_state PASSED                                                                                                                                                                                                                                  [ 14%]
tests/test_doctor.py::TestCommand::test_is_declared_for_sase PASSED      [ 14%]
tests/test_doctor.py::TestCommand::test_bare_command_prints_help PASSED  [ 14%]
tests/test_doctor.py::TestCommand::test_doctor_help_says_what_it_does PASSED [ 14%]
tests/test_enabled.py::TestIsTelegramEnabled::test_path_points_under_home PASSED [ 14%]
tests/test_enabled.py::TestIsTelegramEnabled::test_false_when_absent PASSED [ 14%]
tests/test_enabled.py::TestIsTelegramEnabled::test_true_when_present PASSED [ 14%]
tests/test_enabled.py::TestInboundWrapperGate::test_disabled_returns_zero_and_is_quiet PASSED [ 14%]
tests/test_enabled.py::TestInboundWrapperGate::test_enabled_delegates_and_returns_value PASSED [ 15%]
tests/test_enabled.py::TestInboundWrapperGate::test_enabled_credential_error_prints_single_line PASSED [ 15%]
tests/test_enabled.py::TestOutboundWrapperGate::test_disabled_returns_zero_and_is_quiet PASSED [ 15%]
tests/test_enabled.py::TestOutboundWrapperGate::test_enabled_delegates_and_returns_value PASSED [ 15%]
tests/test_enabled.py::TestOutboundWrapperGate::test_enabled_credential_error_prints_single_line PASSED [ 15%]
tests/test_executables.py::test_resolve_console_script_prefers_interpreter_sibling PASSED [ 15%]
tests/test_executables.py::test_resolve_console_script_falls_back_to_path_lookup PASSED [ 15%]
tests/test_executables.py::test_resolve_console_script_keeps_bare_name_as_last_resort PASSED [ 15%]
tests/test_executables.py::test_default_receiver_argv_uses_canonical_executable PASSED [ 15%]
tests/test_executables.py::test_project_registers_canonical_and_legacy_console_scripts PASSED [ 15%]
tests/test_formatting.py::TestDisplayHumanizers::test_display_cl_names_in_text_also_humanizes_vcs_refs PASSED [ 15%]
tests/test_formatting.py::TestBuildForkCopyText::test_returns_none_without_agent_name PASSED [ 15%]
tests/test_formatting.py::TestBuildForkCopyText::test_builds_plain_fork_text PASSED [ 15%]
tests/test_formatting.py::TestBuildForkCopyText::test_uses_explicit_vcs_tag_and_cl_name PASSED [ 15%]
tests/test_formatting.py::TestBuildForkCopyText::test_prompt_tag_takes_precedence_over_explicit_tag PASSED [ 15%]
tests/test_formatting.py::TestBuildForkCopyText::test_tag_prompt_renders_tag_form PASSED [ 16%]
tests/test_formatting.py::TestEscapeMarkdownV2::test_escapes_all_special_chars PASSED [ 16%]
tests/test_formatting.py::TestEscapeMarkdownV2::test_plain_text_unchanged PASSED [ 16%]
tests/test_formatting.py::TestEscapeMarkdownV2::test_empty_string PASSED [ 16%]
tests/test_formatting.py::TestEscapeCodeEntity::test_escapes_backtick_and_backslash PASSED [ 16%]
tests/test_formatting.py::TestEscapeCodeEntity::test_plain_text_unchanged PASSED [ 16%]
tests/test_formatting.py::TestEscapeCodeEntity::test_preserves_other_special_chars PASSED [ 16%]
tests/test_formatting.py::TestConvertInline::test_bold PASSED            [ 16%]
tests/test_formatting.py::TestConvertInline::test_italic PASSED          [ 16%]
tests/test_formatting.py::TestConvertInline::test_inline_code PASSED     [ 16%]
tests/test_formatting.py::TestConvertInline::test_link PASSED            [ 16%]
tests/test_formatting.py::TestConvertInline::test_mixed_formatting PASSED [ 16%]
tests/test_formatting.py::TestConvertInline::test_plain_text_escaped PASSED [ 16%]
tests/test_formatting.py::TestConvertInline::test_bold_with_special_chars PASSED [ 16%]
tests/test_formatting.py::TestMarkdownToTelegramV2::test_headers PASSED  [ 17%]
tests/test_formatting.py::TestMarkdownToTelegramV2::test_bullet_list PASSED [ 17%]
tests/test_formatting.py::TestMarkdownToTelegramV2::test_numbered_list PASSED [ 17%]
tests/test_formatting.py::TestMarkdownToTelegramV2::test_code_block PASSED [ 17%]
tests/test_formatting.py::TestMarkdownToTelegramV2::test_code_block_escaping PASSED [ 17%]
tests/test_formatting.py::TestMarkdownToTelegramV2::test_horizontal_rule PASSED [ 17%]
tests/test_formatting.py::TestMarkdownToTelegramV2::test_table_as_code_block PASSED [ 17%]
tests/test_formatting.py::TestMarkdownToTelegramV2::test_yaml_frontmatter_stripped PASSED [ 17%]
tests/test_formatting.py::TestMarkdownToTelegramV2::test_bold_in_bullet PASSED [ 17%]
tests/test_formatting.py::TestMarkdownToTelegramV2::test_full_plan PASSED [ 17%]
tests/test_formatting.py::TestMarkdownToTelegramV2::test_empty_lines_preserved PASSED [ 17%]
tests/test_formatting.py::TestFormatPlanApproval::test_epic_heading_shows_plural_count_with_review_metadata PASSED [ 17%]
tests/test_formatting.py::TestFormatPlanApproval::test_epic_heading_uses_singular_phase PASSED [ 17%]
tests/test_formatting.py::TestFormatPlanApproval::test_epic_size_summary_omits_zero_buckets PASSED [ 17%]
tests/test_formatting.py::TestFormatPlanApproval::test_epic_size_summary_normalizes_legacy_sizes_to_small PASSED [ 17%]
tests/test_formatting.py::TestFormatPlanApproval::test_epic_heading_handles_empty_phase_sequence PASSED [ 18%]
tests/test_formatting.py::TestFormatPlanApproval::test_tale_heading_omits_phase_count PASSED [ 18%]
tests/test_formatting.py::TestFormatPlanApproval::test_epic_heading_omits_unverified_phase_counts PASSED [ 18%]
tests/test_formatting.py::TestFormatPlanApproval::test_invalid_epic_validation_keeps_raw_count_and_preview PASSED [ 18%]
tests/test_formatting.py::TestFormatPlanApproval::test_validator_failures_omit_sizes_without_weakening_preview PASSED [ 18%]
tests/test_formatting.py::TestFormatPlanApproval::test_verified_count_survives_property_rendering_fallback PASSED [ 18%]
tests/test_formatting.py::TestFormatPlanApproval::test_epic_v1_envelope_does_not_render_compatibility_choices PASSED [ 18%]
tests/test_formatting.py::TestFormatPlanApproval::test_epic_gate_with_unreadable_envelope_never_falls_back_to_legacy_choices PASSED [ 18%]
tests/test_formatting.py::TestFormatPlanApproval::test_short_tale_renders_exact_properties_card PASSED [ 18%]
tests/test_formatting.py::TestFormatPlanApproval::test_property_rich_epic_renders_nested_and_unknown_values PASSED [ 18%]
tests/test_formatting.py::TestFormatPlanApproval::test_large_properties_and_body_share_one_budget PASSED [ 18%]
tests/test_formatting.py::TestFormatPlanApproval::test_unusable_frontmatter_keeps_body_only_preview PASSED [ 18%]
tests/test_formatting.py::TestFormatPlanApproval::test_invalid_utf8_and_unreadable_plans_still_attach PASSED [ 18%]
tests/test_formatting.py::TestFormatPlanApproval::test_with_short_plan PASSED [ 18%]
tests/test_formatting.py::TestFormatPlanApproval::test_with_large_plan PASSED [ 19%]
tests/test_formatting.py::TestFormatPlanApproval::test_includes_runtime_before_notes_and_plan_body PASSED [ 19%]
tests/test_formatting.py::TestFormatPlanApproval::test_plan_with_code_blocks_no_triple_backticks_in_blockquote PASSED [ 19%]
tests/test_formatting.py::TestFormatPlanApproval::test_medium_plan_in_blockquote_no_truncation PASSED [ 19%]
tests/test_formatting.py::TestFormatPlanApproval::test_missing_plan_file PASSED [ 19%]
tests/test_formatting.py::TestFormatPlanApproval::test_humanizes_agent_name_in_header PASSED [ 19%]
tests/test_formatting.py::TestFormatLaunchApproval::test_with_preview_and_keyboard PASSED [ 19%]
tests/test_formatting.py::TestFormatLaunchApproval::test_missing_preview_file_still_attaches_path PASSED [ 19%]
tests/test_formatting.py::TestFormatHITL::test_format_and_keyboard PASSED [ 19%]
tests/test_formatting.py::TestFormatUserQuestion::test_with_options PASSED [ 19%]
tests/test_formatting.py::TestFormatUserQuestion::test_multi_question_numbering PASSED [ 19%]
tests/test_formatting.py::TestFormatUserQuestion::test_without_request_file PASSED [ 19%]
tests/test_formatting.py::TestQuestionRenderingHelpers::test_copy_buttons_are_added_after_answer_controls_and_packed_by_label PASSED [ 19%]
tests/test_formatting.py::TestQuestionRenderingHelpers::test_copy_text_boundary_and_copyable_prose_section PASSED [ 19%]
tests/test_formatting.py::TestQuestionRenderingHelpers::test_copyable_code_entity_escapes_backticks_and_backslashes PASSED [ 19%]
tests/test_formatting.py::TestQuestionRenderingHelpers::test_copy_metadata_is_ignored_when_facade_is_unavailable PASSED [ 20%]
tests/test_formatting.py::TestQuestionRenderingHelpers::test_multi_select_buttons_include_checks_and_submit PASSED [ 20%]
tests/test_formatting.py::TestQuestionRenderingHelpers::test_answered_question_escapes_summary_and_question PASSED [ 20%]
tests/test_formatting.py::TestQuestionRenderingHelpers::test_completion_summary_numbers_answers PASSED [ 20%]
tests/test_formatting.py::TestFormatWorkflowComplete::test_no_keyboard PASSED [ 20%]
tests/test_formatting.py::TestFormatWorkflowComplete::test_resolves_oversized_prompt_before_building_fork_action PASSED [ 20%]
tests/test_formatting.py::TestFormatWorkflowComplete::test_includes_agent_name PASSED [ 20%]
tests/test_formatting.py::TestFormatWorkflowComplete::test_includes_bead_display_and_fork_button PASSED [ 20%]
tests/test_formatting.py::TestFormatWorkflowComplete::test_humanizes_visible_text_and_copy_vcs_but_keeps_agent_ref_raw PASSED [ 20%]
tests/test_formatting.py::TestFormatWorkflowComplete::test_includes_runtime_without_changing_existing_fields PASSED [ 20%]
tests/test_formatting.py::TestFormatWorkflowComplete::test_renders_output_variables_sorted_and_escaped PASSED [ 20%]
tests/test_formatting.py::TestFormatWorkflowComplete::test_renders_multiline_output_variable_as_code_block PASSED [ 20%]
tests/test_formatting.py::TestFormatWorkflowComplete::test_renders_structured_output_variables_with_canonical_blocks PASSED [ 20%]
tests/test_formatting.py::TestFormatWorkflowComplete::test_structured_output_variable_truncates_at_line_boundary PASSED [ 20%]
tests/test_formatting.py::TestFormatWorkflowComplete::test_output_variables_appear_after_pr_and_before_prompt PASSED [ 21%]
tests/test_formatting.py::TestFormatWorkflowComplete::test_omits_output_variables_for_missing_or_malformed_json PASSED [ 21%]
tests/test_formatting.py::TestFormatWorkflowComplete::test_omits_output_variables_when_only_stop_is_present PASSED [ 21%]
tests/test_formatting.py::TestFormatWorkflowComplete::test_output_variable_empty_and_long_values PASSED [ 21%]
tests/test_formatting.py::TestFormatWorkflowComplete::test_output_variables_cap_displayed_count PASSED [ 21%]
tests/test_formatting.py::TestFormatWorkflowComplete::test_omits_bead_display_line_when_absent PASSED [ 21%]
tests/test_formatting.py::TestFormatWorkflowComplete::test_shows_provider_model_label PASSED [ 21%]
tests/test_formatting.py::TestFormatWorkflowComplete::test_diff_icon_when_diff_present PASSED [ 21%]
tests/test_formatting.py::TestFormatWorkflowComplete::test_no_diff_icon_without_diff PASSED [ 21%]
tests/test_formatting.py::TestFormatWorkflowComplete::test_fork_uses_cl_name_over_project PASSED [ 21%]
tests/test_formatting.py::TestFormatWorkflowComplete::test_fork_without_cl_name_uses_original_tag PASSED [ 21%]
tests/test_formatting.py::TestFormatWorkflowComplete::test_preserves_workflow_complete_media_attachments PASSED [ 21%]
tests/test_formatting.py::TestFormatWorkflowComplete::test_coalesces_motion_media_variants_at_the_groups_original_position PASSED [ 21%]
tests/test_formatting.py::TestFormatWorkflowComplete::test_retains_video_only_and_distinct_stem_media_in_order PASSED [ 21%]
tests/test_formatting.py::TestFormatWorkflowComplete::test_retains_same_stem_motion_media_in_different_directories PASSED [ 21%]
tests/test_formatting.py::TestFormatWorkflowComplete::test_retains_static_image_beside_preferred_same_stem_animation PASSED [ 22%]
tests/test_formatting.py::TestFormatWorkflowComplete::test_motion_media_priority_is_case_insensitive_and_deterministic PASSED [ 22%]
tests/test_formatting.py::TestFormatErrorDigest::test_with_digest_file PASSED [ 22%]
tests/test_formatting.py::TestFormatErrorDigest::test_missing_digest_file PASSED [ 22%]
tests/test_formatting.py::TestFormatImage::test_with_existing_image_file PASSED [ 22%]
tests/test_formatting.py::TestFormatImage::test_preserves_explicit_same_stem_motion_media_variants PASSED [ 22%]
tests/test_formatting.py::TestFormatGeneric::test_fallback_format PASSED [ 22%]
tests/test_formatting.py::TestCodeBlocksToInline::test_simple_code_block PASSED [ 22%]
tests/test_formatting.py::TestCodeBlocksToInline::test_code_block_without_language PASSED [ 22%]
tests/test_formatting.py::TestCodeBlocksToInline::test_no_code_blocks PASSED [ 22%]
tests/test_formatting.py::TestCodeBlocksToInline::test_multiple_code_blocks PASSED [ 22%]
tests/test_formatting.py::TestCodeBlocksToInline::test_blank_lines_in_code PASSED [ 22%]
tests/test_formatting.py::TestExpandableBlockquote::test_single_line PASSED [ 22%]
tests/test_formatting.py::TestExpandableBlockquote::test_multi_line PASSED [ 22%]
tests/test_formatting.py::TestExpandableBlockquote::test_empty_string PASSED [ 23%]
tests/test_formatting.py::TestExpandableBlockquote::test_code_block_at_end PASSED [ 23%]
tests/test_formatting.py::TestExpandableBlockquote::test_preserves_inner_formatting PASSED [ 23%]
tests/test_formatting.py::TestExpandableBlockquote::test_blank_lines_use_zwsp PASSED [ 23%]
tests/test_formatting.py::TestExpandableBlockquote::test_consecutive_blank_lines_collapsed PASSED [ 23%]
tests/test_formatting.py::TestExpandableBlockquote::test_leading_trailing_blanks_stripped PASSED [ 23%]
tests/test_formatting.py::TestExpandableBlockquote::test_content_with_sections_stays_single_blockquote PASSED [ 23%]
tests/test_formatting.py::TestFormatNotesText::test_short_notes_plain PASSED [ 23%]
tests/test_formatting.py::TestFormatNotesText::test_long_notes_in_blockquote PASSED [ 23%]
tests/test_formatting.py::TestFormatNotesText::test_very_long_notes_truncated_in_blockquote PASSED [ 23%]
tests/test_formatting.py::TestNoteTruncation::test_short_notes_not_truncated PASSED [ 23%]
tests/test_formatting.py::TestNoteTruncation::test_long_hitl_notes_truncated PASSED [ 23%]
tests/test_formatting.py::TestNoteTruncation::test_long_notes_use_expandable_blockquote PASSED [ 23%]
tests/test_formatting.py::TestNoteTruncation::test_long_generic_notes_truncated PASSED [ 23%]
tests/test_formatting.py::TestNoteTruncation::test_long_error_digest_notes_truncated PASSED [ 23%]
tests/test_gate_copy.py::test_copy_buttons_sit_below_unchanged_decisions PASSED [ 24%]
tests/test_gate_copy.py::test_button_and_code_block_split_at_256_characters PASSED [ 24%]
tests/test_gate_copy.py::test_long_value_with_backticks_and_backslashes_copies_exactly PASSED [ 24%]
tests/test_gate_copy.py::test_values_that_do_not_fit_are_dropped_whole_and_counted PASSED [ 24%]
tests/test_gate_copy.py::test_a_value_is_printed_up_to_the_exact_budget[0] PASSED [ 24%]
tests/test_gate_copy.py::test_a_value_is_printed_up_to_the_exact_budget[1] PASSED [ 24%]
tests/test_gate_copy.py::test_long_notes_still_leave_room_to_report_dropped_values[n] PASSED [ 24%]
tests/test_gate_copy.py::test_long_notes_still_leave_room_to_report_dropped_values[.] PASSED [ 24%]
tests/test_gate_copy.py::test_preview_shrinks_for_a_long_value_and_never_overflows PASSED [ 24%]
tests/test_gate_copy.py::test_gate_without_snippets_adds_nothing PASSED  [ 24%]
tests/test_gate_copy.py::TestDeclaredCopy::test_reads_the_stored_envelope PASSED [ 24%]
tests/test_gate_copy.py::TestDeclaredCopy::test_older_sase_has_no_snippets[ImportError] PASSED [ 24%]
tests/test_gate_copy.py::TestDeclaredCopy::test_older_sase_has_no_snippets[AttributeError] PASSED [ 24%]
tests/test_gate_copy.py::TestDeclaredCopy::test_a_failed_read_never_reaches_the_gate PASSED [ 24%]
tests/test_gate_copy.py::TestGateNotesCode::test_backtick_text_becomes_code[Run `sase run -x` now.-Run `sase run -x` now\\.] PASSED [ 25%]
tests/test_gate_copy.py::TestGateNotesCode::test_backtick_text_becomes_code[`a.b` and `c-d`-`a.b` and `c-d`] PASSED [ 25%]
tests/test_gate_copy.py::TestGateNotesCode::test_backtick_text_becomes_code[Use `C:\\tmp`-Use `C:\\\\tmp`] PASSED [ 25%]
tests/test_gate_copy.py::TestGateNotesCode::test_backtick_text_becomes_code[Show ``echo `id` `` first-Show `echo \\`id\\` ` first] PASSED [ 25%]
tests/test_gate_copy.py::TestGateNotesCode::test_backtick_text_becomes_code[Show `` `id` `` first-Show `\\`id\\`` first] PASSED [ 25%]
tests/test_gate_copy.py::TestGateNotesCode::test_backtick_text_becomes_code[An odd ` stays-An odd \\` stays] PASSED [ 25%]
tests/test_gate_copy.py::TestGateNotesCode::test_backtick_text_becomes_code[Odd ``a` stays-Odd \\`\\`a\\` stays] PASSED [ 25%]
tests/test_gate_copy.py::TestGateNotesCode::test_backtick_text_becomes_code[Split `over\nlines` stays-Split \\`over\nlines\\` stays] PASSED [ 25%]
tests/test_gate_copy.py::TestGateNotesCode::test_backtick_text_becomes_code[Blank ` ` stays-Blank \\` \\` stays] PASSED [ 25%]
tests/test_gate_copy.py::TestGateNotesCode::test_backtick_text_becomes_code[```bash\necho 1\n\necho `x`\n```-```\necho 1\n\necho \\`x\\`\n```] PASSED [ 25%]
tests/test_gate_copy.py::TestGateNotesCode::test_backtick_text_becomes_code[```bash\necho 1-\\`\\`\\`bash\necho 1] PASSED [ 25%]
tests/test_gate_copy.py::TestGateNotesCode::test_long_notes_keep_code_inside_one_quote PASSED [ 25%]
tests/test_gate_copy.py::TestGateNotesCode::test_a_span_cut_by_truncation_stays_plain PASSED [ 25%]
tests/test_gate_copy.py::TestGateNotesCode::test_patch_names_are_rewritten_only_outside_code PASSED [ 25%]
tests/test_gate_copy.py::TestGateNotesCode::test_every_gate_message_renders_code[CustomGate] PASSED [ 26%]
tests/test_gate_copy.py::TestGateNotesCode::test_every_gate_message_renders_code[HITL] PASSED [ 26%]
tests/test_gate_copy.py::TestGateNotesCode::test_every_gate_message_renders_code[LaunchApproval] PASSED [ 26%]
tests/test_gate_copy.py::TestGateNotesCode::test_every_gate_message_renders_code[PlanApproval] PASSED [ 26%]
tests/test_gate_copy.py::TestGateNotesCode::test_other_notifications_keep_literal_backticks PASSED [ 26%]
tests/test_gate_copy.py::TestGateNotesCode::test_fitted_notes_keep_code_and_stay_within_budget PASSED [ 26%]
tests/test_gate_flow.py::test_single_and_group_expands_with_query_order_defaults PASSED [ 26%]
tests/test_gate_flow.py::test_multiple_groups_start_collapsed_and_expansion_resets_defaults PASSED [ 26%]
tests/test_gate_flow.py::test_multiple_groups_render_collapsed_then_expand_only_the_activated_group PASSED [ 26%]
tests/test_gate_flow.py::test_optional_feedback_branches_gain_a_feedback_button PASSED [ 26%]
tests/test_gate_flow.py::test_expanded_group_feedback_button_tracks_the_current_selection PASSED [ 26%]
tests/test_gate_flow.py::test_malformed_progress_recovers_to_single_group_defaults[missing] PASSED [ 26%]
tests/test_gate_flow.py::test_malformed_progress_recovers_to_single_group_defaults[invalid-json] PASSED [ 26%]
tests/test_gate_flow.py::test_malformed_progress_recovers_to_single_group_defaults[wrong-shape] PASSED [ 26%]
tests/test_gate_flow.py::test_stale_selected_options_are_filtered_without_losing_metadata PASSED [ 26%]
tests/test_gate_flow.py::test_toggle_uses_global_option_token_and_preserves_query_order PASSED [ 27%]
tests/test_gate_flow.py::test_selection_feedback_contract_uses_strongest_mode PASSED [ 27%]
tests/test_gate_flow.py::test_input_block_round_trips_through_save_and_load PASSED [ 27%]
tests/test_gate_flow.py::test_malformed_input_block_resets_while_leaving_branch_selection_intact[bad-index] PASSED [ 27%]
tests/test_gate_flow.py::test_malformed_input_block_resets_while_leaving_branch_selection_intact[non-list-option-ids] PASSED [ 27%]
tests/test_gate_flow.py::test_malformed_input_block_resets_while_leaving_branch_selection_intact[undeclared-option-id] PASSED [ 27%]
tests/test_gate_inputs.py::test_pending_fields_dedupes_and_orders_across_options PASSED [ 27%]
tests/test_gate_inputs.py::test_pending_fields_raises_on_conflicting_redeclaration PASSED [ 27%]
tests/test_gate_inputs.py::test_unsupported_fields_picks_out_secret PASSED [ 27%]
tests/test_gate_inputs.py::test_input_token_round_trip[0-k] PASSED       [ 27%]
tests/test_gate_inputs.py::test_input_token_round_trip[1-d] PASSED       [ 27%]
tests/test_gate_inputs.py::test_input_token_round_trip[2-c] PASSED       [ 27%]
tests/test_gate_inputs.py::test_input_token_round_trip[3-v0] PASSED      [ 27%]
tests/test_gate_inputs.py::test_input_token_round_trip[12-v7] PASSED     [ 27%]
tests/test_gate_inputs.py::test_decode_input_token_returns_none_for_malformed[] PASSED [ 28%]
tests/test_gate_inputs.py::test_decode_input_token_returns_none_for_malformed[i] PASSED [ 28%]
tests/test_gate_inputs.py::test_decode_input_token_returns_none_for_malformed[ik] PASSED [ 28%]
tests/test_gate_inputs.py::test_decode_input_token_returns_none_for_malformed[i-1k] PASSED [ 28%]
tests/test_gate_inputs.py::test_decode_input_token_returns_none_for_malformed[i1] PASSED [ 28%]
tests/test_gate_inputs.py::test_decode_input_token_returns_none_for_malformed[i1x] PASSED [ 28%]
tests/test_gate_inputs.py::test_decode_input_token_returns_none_for_malformed[gate:i1k] PASSED [ 28%]
tests/test_gate_inputs.py::test_decode_input_token_returns_none_for_malformed[1k] PASSED [ 28%]
tests/test_gate_inputs.py::test_apply_text_answer_converts_each_scalar_type PASSED [ 28%]
tests/test_gate_inputs.py::test_apply_text_answer_raises_on_bad_int PASSED [ 28%]
tests/test_gate_inputs.py::test_apply_text_answer_splits_repeatable_field_dropping_blank_lines PASSED [ 28%]
tests/test_gate_inputs.py::test_apply_choice_sets_scalar_enum_value PASSED [ 28%]
tests/test_gate_inputs.py::test_apply_choice_toggles_repeatable_enum_off_in_declared_order PASSED [ 28%]
tests/test_gate_inputs.py::test_skip_step_leaves_id_absent PASSED        [ 28%]
tests/test_gate_inputs.py::test_submitted_option_inputs_distributes_declared_ids_only PASSED [ 28%]
tests/test_gate_inputs.py::test_begin_current_advance_walk_declared_fields PASSED [ 29%]
tests/test_gate_inputs.py::test_clear_input_resets_only_input_fields PASSED [ 29%]
tests/test_gate_turn_settlement.py::test_telegram_submits_a_turn_backed_gate PASSED [ 29%]
tests/test_gate_turn_settlement.py::test_telegram_submits_an_ordinary_gate_identically PASSED [ 29%]
tests/test_gate_turn_settlement.py::test_telegram_rejects_a_gate_already_answered PASSED [ 29%]
tests/test_group.py::TestLoadGroup::test_each_machine_gets_its_own_view PASSED [ 29%]
tests/test_group.py::TestLoadGroup::test_no_section_means_no_group[None] PASSED [ 29%]
tests/test_group.py::TestLoadGroup::test_no_section_means_no_group[telegram1] PASSED [ 29%]
tests/test_group.py::TestLoadGroup::test_no_section_means_no_group[telegram2] PASSED [ 29%]
tests/test_group.py::TestLoadGroup::test_unlisted_machine_has_no_group PASSED [ 29%]
tests/test_group.py::TestLoadGroup::test_unnamed_machine_with_a_group_is_refused PASSED [ 29%]
tests/test_group.py::TestLoadGroup::test_broken_section_is_refused[None-telegram.group is not a map] PASSED [ 29%]
tests/test_group.py::TestLoadGroup::test_broken_section_is_refused[section1-telegram.group is not a map] PASSED [ 29%]
tests/test_group.py::TestLoadGroup::test_broken_section_is_refused[section2-chat_id must be] PASSED [ 29%]
tests/test_group.py::TestLoadGroup::test_broken_section_is_refused[section3-chat_id must be a quoted] PASSED [ 30%]
tests/test_group.py::TestLoadGroup::test_broken_section_is_refused[section4-chat_id must be a quoted group] PASSED [ 30%]
tests/test_group.py::TestLoadGroup::test_broken_section_is_refused[section5-owner_id must be a quoted] PASSED [ 30%]
tests/test_group.py::TestLoadGroup::test_broken_section_is_refused[section6-owner_id must be] PASSED [ 30%]
tests/test_group.py::TestLoadGroup::test_broken_section_is_refused[section7-telegram.group has unknown keys: topic] PASSED [ 30%]
tests/test_group.py::TestLoadGroup::test_broken_section_is_refused[section8-must list at least one machine] PASSED [ 30%]
tests/test_group.py::TestLoadGroup::test_broken_section_is_refused[section9-must list at least one machine] PASSED [ 30%]
tests/test_group.py::TestLoadGroup::test_broken_section_is_refused[section10-default is 'zeus'] PASSED [ 30%]
tests/test_group.py::TestLoadGroup::test_broken_section_is_refused[section11-default is None] PASSED [ 30%]
tests/test_group.py::TestLoadGroup::test_broken_section_is_refused[section12-default is] PASSED [ 30%]
tests/test_group.py::TestLoadGroup::test_broken_section_is_refused[section13-machines.athena is not a map] PASSED [ 30%]
tests/test_group.py::TestLoadGroup::test_broken_section_is_refused[section14-athena.bot must be] PASSED [ 30%]
tests/test_group.py::TestLoadGroup::test_broken_section_is_refused[section15-without the @] PASSED [ 30%]
tests/test_group.py::TestLoadGroup::test_broken_section_is_refused[section16-unknown keys: x] PASSED [ 30%]
tests/test_group.py::TestLoadGroup::test_broken_section_is_refused[section17-invalid name 'Athena'] PASSED [ 30%]
tests/test_group.py::TestLoadGroup::test_broken_section_is_refused[section18-invalid name 7] PASSED [ 31%]
tests/test_group.py::TestLoadGroup::test_broken_section_is_refused[section19-reserved name 'all'] PASSED [ 31%]
tests/test_group.py::TestLoadGroup::test_broken_section_is_refused[section20-athena.host must be a name] PASSED [ 31%]
tests/test_group.py::TestLoadGroup::test_broken_section_is_refused[section21-athena.machine_name must be a name] PASSED [ 31%]
tests/test_group.py::TestLoadGroup::test_names_must_not_collide[apollo0-sase_athena2_bot] PASSED [ 31%]
tests/test_group.py::TestLoadGroup::test_names_must_not_collide[apollo1-athena] PASSED [ 31%]
tests/test_group.py::TestLoadGroup::test_names_must_not_collide[apollo2-None] PASSED [ 31%]
tests/test_group.py::TestLoadGroup::test_names_must_not_collide[apollo3-mercury] PASSED [ 31%]
tests/test_group.py::TestLoadGroup::test_a_telegram_section_that_is_not_a_map_is_refused PASSED [ 31%]
tests/test_group.py::TestLoadGroup::test_config_is_read_without_project_local_layers PASSED [ 31%]
tests/test_group.py::TestLoadGroup::test_unreadable_config_is_refused PASSED [ 31%]
tests/test_group.py::TestRoute::test_reply_to_a_bot_belongs_to_that_bots_machine[looks good-athena-False] PASSED [ 31%]
tests/test_group.py::TestRoute::test_reply_to_a_bot_belongs_to_that_bots_machine[looks good-athena-True] PASSED [ 31%]
tests/test_group.py::TestRoute::test_reply_to_a_bot_belongs_to_that_bots_machine[looks good-apollo-False] PASSED [ 31%]
tests/test_group.py::TestRoute::test_reply_to_a_bot_belongs_to_that_bots_machine[looks good-apollo-True] PASSED [ 32%]
tests/test_group.py::TestRoute::test_reply_to_a_bot_belongs_to_that_bots_machine[looks good-mac-False] PASSED [ 32%]
tests/test_group.py::TestRoute::test_reply_to_a_bot_belongs_to_that_bots_machine[looks good-mac-True] PASSED [ 32%]
tests/test_group.py::TestRoute::test_reply_to_a_bot_belongs_to_that_bots_machine[@athena please redo this-athena-False] PASSED [ 32%]
tests/test_group.py::TestRoute::test_reply_to_a_bot_belongs_to_that_bots_machine[@athena please redo this-athena-True] PASSED [ 32%]
tests/test_group.py::TestRoute::test_reply_to_a_bot_belongs_to_that_bots_machine[@athena please redo this-apollo-False] PASSED [ 32%]
tests/test_group.py::TestRoute::test_reply_to_a_bot_belongs_to_that_bots_machine[@athena please redo this-apollo-True] PASSED [ 32%]
tests/test_group.py::TestRoute::test_reply_to_a_bot_belongs_to_that_bots_machine[@athena please redo this-mac-False] PASSED [ 32%]
tests/test_group.py::TestRoute::test_reply_to_a_bot_belongs_to_that_bots_machine[@athena please redo this-mac-True] PASSED [ 32%]
tests/test_group.py::TestRoute::test_reply_to_a_bot_belongs_to_that_bots_machine[@apollo please redo this-athena-False] PASSED [ 32%]
tests/test_group.py::TestRoute::test_reply_to_a_bot_belongs_to_that_bots_machine[@apollo please redo this-athena-True] PASSED [ 32%]
tests/test_group.py::TestRoute::test_reply_to_a_bot_belongs_to_that_bots_machine[@apollo please redo this-apollo-False] PASSED [ 32%]
tests/test_group.py::TestRoute::test_reply_to_a_bot_belongs_to_that_bots_machine[@apollo please redo this-apollo-True] PASSED [ 32%]
tests/test_group.py::TestRoute::test_reply_to_a_bot_belongs_to_that_bots_machine[@apollo please redo this-mac-False] PASSED [ 32%]
tests/test_group.py::TestRoute::test_reply_to_a_bot_belongs_to_that_bots_machine[@apollo please redo this-mac-True] PASSED [ 32%]
tests/test_group.py::TestRoute::test_reply_to_a_bot_belongs_to_that_bots_machine[@all /list-athena-False] PASSED [ 33%]
tests/test_group.py::TestRoute::test_reply_to_a_bot_belongs_to_that_bots_machine[@all /list-athena-True] PASSED [ 33%]
tests/test_group.py::TestRoute::test_reply_to_a_bot_belongs_to_that_bots_machine[@all /list-apollo-False] PASSED [ 33%]
tests/test_group.py::TestRoute::test_reply_to_a_bot_belongs_to_that_bots_machine[@all /list-apollo-True] PASSED [ 33%]
tests/test_group.py::TestRoute::test_reply_to_a_bot_belongs_to_that_bots_machine[@all /list-mac-False] PASSED [ 33%]
tests/test_group.py::TestRoute::test_reply_to_a_bot_belongs_to_that_bots_machine[@all /list-mac-True] PASSED [ 33%]
tests/test_group.py::TestRoute::test_reply_to_a_bot_belongs_to_that_bots_machine[@apolo hi-athena-False] PASSED [ 33%]
tests/test_group.py::TestRoute::test_reply_to_a_bot_belongs_to_that_bots_machine[@apolo hi-athena-True] PASSED [ 33%]
tests/test_group.py::TestRoute::test_reply_to_a_bot_belongs_to_that_bots_machine[@apolo hi-apollo-False] PASSED [ 33%]
tests/test_group.py::TestRoute::test_reply_to_a_bot_belongs_to_that_bots_machine[@apolo hi-apollo-True] PASSED [ 33%]
tests/test_group.py::TestRoute::test_reply_to_a_bot_belongs_to_that_bots_machine[@apolo hi-mac-False] PASSED [ 33%]
tests/test_group.py::TestRoute::test_reply_to_a_bot_belongs_to_that_bots_machine[@apolo hi-mac-True] PASSED [ 33%]
tests/test_group.py::TestRoute::test_reply_to_a_bot_belongs_to_that_bots_machine[/list-athena-False] PASSED [ 33%]
tests/test_group.py::TestRoute::test_reply_to_a_bot_belongs_to_that_bots_machine[/list-athena-True] PASSED [ 33%]
tests/test_group.py::TestRoute::test_reply_to_a_bot_belongs_to_that_bots_machine[/list-apollo-False] PASSED [ 34%]
tests/test_group.py::TestRoute::test_reply_to_a_bot_belongs_to_that_bots_machine[/list-apollo-True] PASSED [ 34%]
tests/test_group.py::TestRoute::test_reply_to_a_bot_belongs_to_that_bots_machine[/list-mac-False] PASSED [ 34%]
tests/test_group.py::TestRoute::test_reply_to_a_bot_belongs_to_that_bots_machine[/list-mac-True] PASSED [ 34%]
tests/test_group.py::TestRoute::test_reply_to_a_bot_belongs_to_that_bots_machine[-athena-False] PASSED [ 34%]
tests/test_group.py::TestRoute::test_reply_to_a_bot_belongs_to_that_bots_machine[-athena-True] PASSED [ 34%]
tests/test_group.py::TestRoute::test_reply_to_a_bot_belongs_to_that_bots_machine[-apollo-False] PASSED [ 34%]
tests/test_group.py::TestRoute::test_reply_to_a_bot_belongs_to_that_bots_machine[-apollo-True] PASSED [ 34%]
tests/test_group.py::TestRoute::test_reply_to_a_bot_belongs_to_that_bots_machine[-mac-False] PASSED [ 34%]
tests/test_group.py::TestRoute::test_reply_to_a_bot_belongs_to_that_bots_machine[-mac-True] PASSED [ 34%]
tests/test_group.py::TestRoute::test_hidden_original_never_acts[hello] PASSED [ 34%]
tests/test_group.py::TestRoute::test_hidden_original_never_acts[@apollo hi] PASSED [ 34%]
tests/test_group.py::TestRoute::test_hidden_original_never_acts[@all /list] PASSED [ 34%]
tests/test_group.py::TestRoute::test_hidden_original_never_acts[@apolo hi] PASSED [ 34%]
tests/test_group.py::TestRoute::test_reply_to_anyone_else_is_an_ordinary_message[fix it-athena-fix it-None-False] PASSED [ 34%]
tests/test_group.py::TestRoute::test_reply_to_anyone_else_is_an_ordinary_message[fix it-athena-fix it-None-True] PASSED [ 35%]
tests/test_group.py::TestRoute::test_reply_to_anyone_else_is_an_ordinary_message[fix it-athena-fix it--False] PASSED [ 35%]
tests/test_group.py::TestRoute::test_reply_to_anyone_else_is_an_ordinary_message[fix it-athena-fix it--True] PASSED [ 35%]
tests/test_group.py::TestRoute::test_reply_to_anyone_else_is_an_ordinary_message[fix it-athena-fix it-bryan-False] PASSED [ 35%]
tests/test_group.py::TestRoute::test_reply_to_anyone_else_is_an_ordinary_message[fix it-athena-fix it-bryan-True] PASSED [ 35%]
tests/test_group.py::TestRoute::test_reply_to_anyone_else_is_an_ordinary_message[fix it-athena-fix it-some_other_bot-False] PASSED [ 35%]
tests/test_group.py::TestRoute::test_reply_to_anyone_else_is_an_ordinary_message[fix it-athena-fix it-some_other_bot-True] PASSED [ 35%]
tests/test_group.py::TestRoute::test_reply_to_anyone_else_is_an_ordinary_message[@apollo fix it-apollo-fix it-None-False] PASSED [ 35%]
tests/test_group.py::TestRoute::test_reply_to_anyone_else_is_an_ordinary_message[@apollo fix it-apollo-fix it-None-True] PASSED [ 35%]
tests/test_group.py::TestRoute::test_reply_to_anyone_else_is_an_ordinary_message[@apollo fix it-apollo-fix it--False] PASSED [ 35%]
tests/test_group.py::TestRoute::test_reply_to_anyone_else_is_an_ordinary_message[@apollo fix it-apollo-fix it--True] PASSED [ 35%]
tests/test_group.py::TestRoute::test_reply_to_anyone_else_is_an_ordinary_message[@apollo fix it-apollo-fix it-bryan-False] PASSED [ 35%]
tests/test_group.py::TestRoute::test_reply_to_anyone_else_is_an_ordinary_message[@apollo fix it-apollo-fix it-bryan-True] PASSED [ 35%]
tests/test_group.py::TestRoute::test_reply_to_anyone_else_is_an_ordinary_message[@apollo fix it-apollo-fix it-some_other_bot-False] PASSED [ 35%]
tests/test_group.py::TestRoute::test_reply_to_anyone_else_is_an_ordinary_message[@apollo fix it-apollo-fix it-some_other_bot-True] PASSED [ 36%]
tests/test_group.py::TestRoute::test_tag_picks_the_machine_and_is_removed[@{} +sase fix the flaky test-+sase fix the flaky test-athena] PASSED [ 36%]
tests/test_group.py::TestRoute::test_tag_picks_the_machine_and_is_removed[@{} +sase fix the flaky test-+sase fix the flaky test-apollo] PASSED [ 36%]
tests/test_group.py::TestRoute::test_tag_picks_the_machine_and_is_removed[@{} +sase fix the flaky test-+sase fix the flaky test-mac] PASSED [ 36%]
tests/test_group.py::TestRoute::test_tag_picks_the_machine_and_is_removed[@{}, fix it-fix it-athena] PASSED [ 36%]
tests/test_group.py::TestRoute::test_tag_picks_the_machine_and_is_removed[@{}, fix it-fix it-apollo] PASSED [ 36%]
tests/test_group.py::TestRoute::test_tag_picks_the_machine_and_is_removed[@{}, fix it-fix it-mac] PASSED [ 36%]
tests/test_group.py::TestRoute::test_tag_picks_the_machine_and_is_removed[@{}: fix it-fix it-athena] PASSED [ 36%]
tests/test_group.py::TestRoute::test_tag_picks_the_machine_and_is_removed[@{}: fix it-fix it-apollo] PASSED [ 36%]
tests/test_group.py::TestRoute::test_tag_picks_the_machine_and_is_removed[@{}: fix it-fix it-mac] PASSED [ 36%]
tests/test_group.py::TestRoute::test_tag_picks_the_machine_and_is_removed[@{}\n+sase fix it\nand this-+sase fix it\nand this-athena] PASSED [ 36%]
tests/test_group.py::TestRoute::test_tag_picks_the_machine_and_is_removed[@{}\n+sase fix it\nand this-+sase fix it\nand this-apollo] PASSED [ 36%]
tests/test_group.py::TestRoute::test_tag_picks_the_machine_and_is_removed[@{}\n+sase fix it\nand this-+sase fix it\nand this-mac] PASSED [ 36%]
tests/test_group.py::TestRoute::test_tag_picks_the_machine_and_is_removed[  @{}  fix it-fix it-athena] PASSED [ 36%]
tests/test_group.py::TestRoute::test_tag_picks_the_machine_and_is_removed[  @{}  fix it-fix it-apollo] PASSED [ 36%]
tests/test_group.py::TestRoute::test_tag_picks_the_machine_and_is_removed[  @{}  fix it-fix it-mac] PASSED [ 37%]
tests/test_group.py::TestRoute::test_tag_picks_the_machine_and_is_removed[@{} /list all-/list all-athena] PASSED [ 37%]
tests/test_group.py::TestRoute::test_tag_picks_the_machine_and_is_removed[@{} /list all-/list all-apollo] PASSED [ 37%]
tests/test_group.py::TestRoute::test_tag_picks_the_machine_and_is_removed[@{} /list all-/list all-mac] PASSED [ 37%]
tests/test_group.py::TestRoute::test_tag_picks_the_machine_and_is_removed[@{} read @plan:202612/x and @apollo-read @plan:202612/x and @apollo-athena] PASSED [ 37%]
tests/test_group.py::TestRoute::test_tag_picks_the_machine_and_is_removed[@{} read @plan:202612/x and @apollo-read @plan:202612/x and @apollo-apollo] PASSED [ 37%]
tests/test_group.py::TestRoute::test_tag_picks_the_machine_and_is_removed[@{} read @plan:202612/x and @apollo-read @plan:202612/x and @apollo-mac] PASSED [ 37%]
tests/test_group.py::TestRoute::test_tag_picks_the_machine_and_is_removed[@{} @mac hi-@mac hi-athena] PASSED [ 37%]
tests/test_group.py::TestRoute::test_tag_picks_the_machine_and_is_removed[@{} @mac hi-@mac hi-apollo] PASSED [ 37%]
tests/test_group.py::TestRoute::test_tag_picks_the_machine_and_is_removed[@{} @mac hi-@mac hi-mac] PASSED [ 37%]
tests/test_group.py::TestRoute::test_tag_picks_the_machine_and_is_removed[@{}--athena] PASSED [ 37%]
tests/test_group.py::TestRoute::test_tag_picks_the_machine_and_is_removed[@{}--apollo] PASSED [ 37%]
tests/test_group.py::TestRoute::test_tag_picks_the_machine_and_is_removed[@{}--mac] PASSED [ 37%]
tests/test_group.py::TestRoute::test_tag_picks_the_machine_and_is_removed[@{}: --athena] PASSED [ 37%]
tests/test_group.py::TestRoute::test_tag_picks_the_machine_and_is_removed[@{}: --apollo] PASSED [ 38%]
tests/test_group.py::TestRoute::test_tag_picks_the_machine_and_is_removed[@{}: --mac] PASSED [ 38%]
tests/test_group.py::TestRoute::test_command_addressed_to_a_bot[athena] PASSED [ 38%]
tests/test_group.py::TestRoute::test_command_addressed_to_a_bot[apollo] PASSED [ 38%]
tests/test_group.py::TestRoute::test_command_addressed_to_a_bot[mac] PASSED [ 38%]
tests/test_group.py::TestRoute::test_all_reaches_every_machine[@all /capacity-/capacity] PASSED [ 38%]
tests/test_group.py::TestRoute::test_all_reaches_every_machine[@all /list-/list] PASSED [ 38%]
tests/test_group.py::TestRoute::test_all_reaches_every_machine[@ALL: /usage claude-/usage claude] PASSED [ 38%]
tests/test_group.py::TestRoute::test_all_reaches_every_machine[@all /LIST all-/LIST all] PASSED [ 38%]
tests/test_group.py::TestRoute::test_all_refuses_everything_else_once[@all] PASSED [ 38%]
tests/test_group.py::TestRoute::test_all_refuses_everything_else_once[@all +sase fix it] PASSED [ 38%]
tests/test_group.py::TestRoute::test_all_refuses_everything_else_once[@all /kill x] PASSED [ 38%]
tests/test_group.py::TestRoute::test_all_refuses_everything_else_once[@all /listing] PASSED [ 38%]
tests/test_group.py::TestRoute::test_all_refuses_everything_else_once[@all list] PASSED [ 38%]
tests/test_group.py::TestRoute::test_all_refuses_a_caption PASSED        [ 39%]
tests/test_group.py::TestRoute::test_unknown_name_is_answered_by_the_default_only[@apolo hi-apolo] PASSED [ 39%]
tests/test_group.py::TestRoute::test_unknown_name_is_answered_by_the_default_only[@Apolo-Apolo] PASSED [ 39%]
tests/test_group.py::TestRoute::test_unknown_name_is_answered_by_the_default_only[@apolo: hi-apolo] PASSED [ 39%]
tests/test_group.py::TestRoute::test_unknown_name_is_answered_by_the_default_only[@kellys_mbp hi-kellys_mbp] PASSED [ 39%]
tests/test_group.py::TestRoute::test_unknown_name_is_answered_by_the_default_only[@kellys-macbook-pro hi-kellys-macbook-pro] PASSED [ 39%]
tests/test_group.py::TestRoute::test_unknown_name_is_answered_by_the_default_only[/list@some_other_bot-some_other_bot] PASSED [ 39%]
tests/test_group.py::TestRoute::test_anything_else_goes_to_the_default_unchanged[] PASSED [ 39%]
tests/test_group.py::TestRoute::test_anything_else_goes_to_the_default_unchanged[+sase fix the flaky test] PASSED [ 39%]
tests/test_group.py::TestRoute::test_anything_else_goes_to_the_default_unchanged[/list] PASSED [ 39%]
tests/test_group.py::TestRoute::test_anything_else_goes_to_the_default_unchanged[/show @tribe] PASSED [ 39%]
tests/test_group.py::TestRoute::test_anything_else_goes_to_the_default_unchanged[please ask @apollo] PASSED [ 39%]
tests/test_group.py::TestRoute::test_anything_else_goes_to_the_default_unchanged[@plan:202612/x.md do it] PASSED [ 39%]
tests/test_group.py::TestRoute::test_anything_else_goes_to_the_default_unchanged[@src/sase/main.py explain] PASSED [ 39%]
tests/test_group.py::TestRoute::test_anything_else_goes_to_the_default_unchanged[@README.md explain] PASSED [ 39%]
tests/test_group.py::TestRoute::test_anything_else_goes_to_the_default_unchanged[@apollo/notes.md explain] PASSED [ 40%]
tests/test_group.py::TestRoute::test_anything_else_goes_to_the_default_unchanged[@apollo's plan is wrong] PASSED [ 40%]
tests/test_group.py::TestRoute::test_anything_else_goes_to_the_default_unchanged[@apollo,mac hi] PASSED [ 40%]
tests/test_group.py::TestRoute::test_anything_else_goes_to_the_default_unchanged[@apollo:: hi] PASSED [ 40%]
tests/test_group.py::TestRoute::test_anything_else_goes_to_the_default_unchanged[@ apollo hi] PASSED [ 40%]
tests/test_group.py::TestRoute::test_anything_else_goes_to_the_default_unchanged[@@apollo hi] PASSED [ 40%]
tests/test_group.py::TestRoute::test_anything_else_goes_to_the_default_unchanged[`@apollo` hi] PASSED [ 40%]
tests/test_group.py::TestRoute::test_anything_else_goes_to_the_default_unchanged[bryan@apollo hi] PASSED [ 40%]
tests/test_group_e2e.py::TestWhoActs::test_one_message[fix it-launches0-replies0-eyes0] PASSED [ 40%]
tests/test_group_e2e.py::TestWhoActs::test_one_message[@apollo fix it-launches1-replies1-eyes1] PASSED [ 40%]
tests/test_group_e2e.py::TestWhoActs::test_one_message[@sase_mac_bot fix it-launches2-replies2-eyes2] PASSED [ 40%]
tests/test_group_e2e.py::TestWhoActs::test_one_message[/list-launches3-replies3-eyes3] PASSED [ 40%]
tests/test_group_e2e.py::TestWhoActs::test_one_message[@mac /list-launches4-replies4-eyes4] PASSED [ 40%]
tests/test_group_e2e.py::TestWhoActs::test_one_message[/list@sase_apollo_bot-launches5-replies5-eyes5] PASSED [ 40%]
tests/test_group_e2e.py::TestWhoActs::test_one_message[@all /list-launches6-replies6-eyes6] PASSED [ 41%]
tests/test_group_e2e.py::TestWhoActs::test_one_message[@all fix it-launches7-replies7-eyes7] PASSED [ 41%]
tests/test_group_e2e.py::TestWhoActs::test_one_message[@apolo fix it-launches8-replies8-eyes8] PASSED [ 41%]
tests/test_group_e2e.py::TestWhoActs::test_one_message[@mac-launches9-replies9-eyes9] PASSED [ 41%]
tests/test_group_e2e.py::TestWhoActs::test_one_message[/tasks-launches10-replies10-eyes10] PASSED [ 41%]
tests/test_group_e2e.py::TestWhoActs::test_photos[look-athena-1] PASSED  [ 41%]
tests/test_group_e2e.py::TestWhoActs::test_photos[look-athena-3] PASSED  [ 41%]
tests/test_group_e2e.py::TestWhoActs::test_photos[@apollo look-apollo-1] PASSED [ 41%]
tests/test_group_e2e.py::TestWhoActs::test_photos[@apollo look-apollo-3] PASSED [ 41%]
tests/test_group_e2e.py::TestWhoActs::test_a_launch_message_is_answered_by_its_own_machine PASSED [ 41%]
tests/test_group_e2e.py::TestLate::test_asks_and_launches_once PASSED    [ 41%]
tests/test_group_e2e.py::TestLate::test_discard_runs_nothing PASSED      [ 41%]
tests/test_group_e2e.py::TestLate::test_a_short_delay_is_not_late[0] PASSED [ 41%]
tests/test_group_e2e.py::TestLate::test_a_short_delay_is_not_late[14] PASSED [ 41%]
tests/test_group_e2e.py::TestLate::test_a_short_delay_is_not_late[15] PASSED [ 41%]
tests/test_group_e2e.py::TestLate::test_commands_that_change_something_ask[/kill reviewer-killed-arguments0] PASSED [ 42%]
tests/test_group_e2e.py::TestLate::test_commands_that_change_something_ask[/update-updated-arguments1] PASSED [ 42%]
tests/test_group_e2e.py::TestLate::test_commands_that_change_something_ask[/tasks today-ran-arguments2] PASSED [ 42%]
tests/test_group_e2e.py::TestLate::test_commands_that_change_something_ask[/tasks@sase_mac_bot today-ran-arguments3] PASSED [ 42%]
tests/test_group_e2e.py::TestLate::test_other_commands_do_not_ask[/list] PASSED [ 42%]
tests/test_group_e2e.py::TestLate::test_other_commands_do_not_ask[/update@sase_apollo_bot] PASSED [ 42%]
tests/test_group_e2e.py::TestLate::test_other_commands_do_not_ask[/start] PASSED [ 42%]
tests/test_group_e2e.py::TestLate::test_an_answer_to_a_prompt_is_never_late PASSED [ 42%]
tests/test_group_e2e.py::TestLate::test_photos_are_downloaded_only_when_they_launch[1] PASSED [ 42%]
tests/test_group_e2e.py::TestLate::test_photos_are_downloaded_only_when_they_launch[3] PASSED [ 42%]
tests/test_group_e2e.py::TestLate::test_a_message_delivered_twice_runs_once PASSED [ 42%]
tests/test_group_e2e.py::TestLate::test_each_late_message_has_its_own_question PASSED [ 42%]
tests/test_group_e2e.py::TestLate::test_a_failed_run_is_reported PASSED  [ 42%]
tests/test_group_e2e.py::TestLate::test_an_unsent_question_launches_nothing PASSED [ 42%]
tests/test_group_e2e.py::TestLate::test_nothing_to_ask_when_launches_are_off PASSED [ 43%]
tests/test_group_e2e.py::TestAsleep::test_athena_speaks_for_a_sleeping_machine[@mac fix it] PASSED [ 43%]
tests/test_group_e2e.py::TestAsleep::test_athena_speaks_for_a_sleeping_machine[@mac] PASSED [ 43%]
tests/test_group_e2e.py::TestAsleep::test_athena_speaks_for_a_sleeping_machine[/list@sase_mac_bot] PASSED [ 43%]
tests/test_group_e2e.py::TestAsleep::test_photos_get_one_notice[1] PASSED [ 43%]
tests/test_group_e2e.py::TestAsleep::test_photos_get_one_notice[3] PASSED [ 43%]
tests/test_group_e2e.py::TestAsleep::test_only_a_tag_for_that_machine_counts PASSED [ 43%]
tests/test_group_e2e.py::TestAsleep::test_a_machine_that_is_awake_answers_for_itself PASSED [ 43%]
tests/test_group_e2e.py::TestAsleep::test_a_failed_check_says_nothing[error0] PASSED [ 43%]
tests/test_group_e2e.py::TestAsleep::test_a_failed_check_says_nothing[error1] PASSED [ 43%]
tests/test_group_e2e.py::TestAsleep::test_a_failed_check_says_nothing[error2] PASSED [ 43%]
tests/test_group_inbound.py::TestText::test_exactly_one_machine_launches[update0-athena-fix it] PASSED [ 43%]
tests/test_group_inbound.py::TestText::test_exactly_one_machine_launches[update1-apollo-+sase fix it] PASSED [ 43%]
tests/test_group_inbound.py::TestText::test_exactly_one_machine_launches[update2-mac-fix it] PASSED [ 43%]
tests/test_group_inbound.py::TestText::test_exactly_one_machine_launches[update3-mac-fix it] PASSED [ 43%]
tests/test_group_inbound.py::TestText::test_exactly_one_machine_launches[update4-apollo-fix it] PASSED [ 44%]
tests/test_group_inbound.py::TestText::test_exactly_one_machine_launches[update5-apollo-@mac fix it] PASSED [ 44%]
tests/test_group_inbound.py::TestText::test_exactly_one_machine_launches[update6-apollo-fix it] PASSED [ 44%]
tests/test_group_inbound.py::TestText::test_hidden_original_is_left_to_the_bot_that_wrote_it PASSED [ 44%]
tests/test_group_inbound.py::TestText::test_tag_is_removed_after_code_markers_are_rebuilt PASSED [ 44%]
tests/test_group_inbound.py::TestText::test_commands[/list all-acting0] PASSED [ 44%]
tests/test_group_inbound.py::TestText::test_commands[@apollo /list all-acting1] PASSED [ 44%]
tests/test_group_inbound.py::TestText::test_commands[/list@sase_apollo_bot all-acting2] PASSED [ 44%]
tests/test_group_inbound.py::TestText::test_commands[@all /list all-acting3] PASSED [ 44%]
tests/test_group_inbound.py::TestText::test_capacity_even_when_late[update0-acting0] PASSED [ 44%]
tests/test_group_inbound.py::TestText::test_capacity_even_when_late[update1-acting1] PASSED [ 44%]
tests/test_group_inbound.py::TestText::test_capacity_even_when_late[update2-acting2] PASSED [ 44%]
tests/test_group_inbound.py::TestText::test_capacity_even_when_late[update3-acting3] PASSED [ 44%]
tests/test_group_inbound.py::TestText::test_capacity_even_when_late[update4-acting4] PASSED [ 44%]
tests/test_group_inbound.py::TestText::test_only_default_bot_explains_unsupported_all_command PASSED [ 45%]
tests/test_group_inbound.py::TestText::test_command_for_another_bot_never_runs_here[update0] PASSED [ 45%]
tests/test_group_inbound.py::TestText::test_command_for_another_bot_never_runs_here[update1] PASSED [ 45%]
tests/test_group_inbound.py::TestText::test_command_for_another_bot_never_runs_here[update2] PASSED [ 45%]
tests/test_group_inbound.py::TestText::test_own_bot_name_on_a_reply_is_honoured PASSED [ 45%]
tests/test_group_inbound.py::TestText::test_messages_without_work_get_one_line[@apolo hi-athena-expected0] PASSED [ 45%]
tests/test_group_inbound.py::TestText::test_messages_without_work_get_one_line[@all fix it-athena-expected1] PASSED [ 45%]
tests/test_group_inbound.py::TestText::test_messages_without_work_get_one_line[@all-athena-expected2] PASSED [ 45%]
tests/test_group_inbound.py::TestText::test_messages_without_work_get_one_line[@apollo-apollo-expected3] PASSED [ 45%]
tests/test_group_inbound.py::TestPrompts::test_feedback_that_starts_with_a_tag_stays_whole[@athena is wrong] PASSED [ 45%]
tests/test_group_inbound.py::TestPrompts::test_feedback_that_starts_with_a_tag_stays_whole[@apollo redo] PASSED [ 45%]
tests/test_group_inbound.py::TestPrompts::test_feedback_that_starts_with_a_tag_stays_whole[@apolo] PASSED [ 45%]
tests/test_group_inbound.py::TestPrompts::test_reply_to_a_finished_reply_box_launches_nothing[looks good] PASSED [ 45%]
tests/test_group_inbound.py::TestPrompts::test_reply_to_a_finished_reply_box_launches_nothing[@apollo looks good] PASSED [ 45%]
tests/test_group_inbound.py::TestPrompts::test_reply_to_a_finished_reply_box_launches_nothing[@apollo] PASSED [ 45%]
tests/test_group_inbound.py::TestPrompts::test_unreplied_text_never_answers_a_prompt[1] PASSED [ 46%]
tests/test_group_inbound.py::TestPrompts::test_unreplied_text_never_answers_a_prompt[2] PASSED [ 46%]
tests/test_group_inbound.py::TestWhoMayTalk::test_strangers_and_other_chats_are_ignored[update0] PASSED [ 46%]
tests/test_group_inbound.py::TestWhoMayTalk::test_strangers_and_other_chats_are_ignored[update1] PASSED [ 46%]
tests/test_group_inbound.py::TestWhoMayTalk::test_strangers_and_other_chats_are_ignored[update2] PASSED [ 46%]
tests/test_group_inbound.py::TestWhoMayTalk::test_strangers_and_other_chats_are_ignored[update3] PASSED [ 46%]
tests/test_group_inbound.py::TestWhoMayTalk::test_strangers_and_other_chats_are_ignored[update4] PASSED [ 46%]
tests/test_group_inbound.py::TestWhoMayTalk::test_strangers_and_other_chats_are_ignored[update5] PASSED [ 46%]
tests/test_group_inbound.py::TestWhoMayTalk::test_strangers_and_other_chats_are_ignored[update6] PASSED [ 46%]
tests/test_group_inbound.py::TestWhoMayTalk::test_strangers_and_other_chats_are_ignored[update7] PASSED [ 46%]
tests/test_group_inbound.py::TestWhoMayTalk::test_strangers_and_other_chats_are_ignored[update8] PASSED [ 46%]
tests/test_group_inbound.py::TestWhoMayTalk::test_strangers_and_other_chats_are_ignored[update9] PASSED [ 46%]
tests/test_group_inbound.py::TestWhoMayTalk::test_owner_taps_work_in_the_group_and_on_old_cards[-1001234567890] PASSED [ 46%]
tests/test_group_inbound.py::TestWhoMayTalk::test_owner_taps_work_in_the_group_and_on_old_cards[111222333] PASSED [ 46%]
tests/test_group_inbound.py::TestWhoMayTalk::test_messages_in_the_old_private_chat_point_to_the_group[update0-athena-None] PASSED [ 47%]
tests/test_group_inbound.py::TestWhoMayTalk::test_messages_in_the_old_private_chat_point_to_the_group[update0-apollo-@apollo] PASSED [ 47%]
tests/test_group_inbound.py::TestWhoMayTalk::test_messages_in_the_old_private_chat_point_to_the_group[update1-athena-None] PASSED [ 47%]
tests/test_group_inbound.py::TestWhoMayTalk::test_messages_in_the_old_private_chat_point_to_the_group[update1-apollo-@apollo] PASSED [ 47%]
tests/test_group_inbound.py::TestWhoMayTalk::test_messages_in_the_old_private_chat_point_to_the_group[update2-athena-None] PASSED [ 47%]
tests/test_group_inbound.py::TestWhoMayTalk::test_messages_in_the_old_private_chat_point_to_the_group[update2-apollo-@apollo] PASSED [ 47%]
tests/test_group_inbound.py::TestWhoMayTalk::test_messages_in_the_old_private_chat_point_to_the_group[update3-athena-None] PASSED [ 47%]
tests/test_group_inbound.py::TestWhoMayTalk::test_messages_in_the_old_private_chat_point_to_the_group[update3-apollo-@apollo] PASSED [ 47%]
tests/test_group_inbound.py::TestWhoMayTalk::test_messages_in_the_old_private_chat_point_to_the_group[update4-athena-None] PASSED [ 47%]
tests/test_group_inbound.py::TestWhoMayTalk::test_messages_in_the_old_private_chat_point_to_the_group[update4-apollo-@apollo] PASSED [ 47%]
tests/test_group_inbound.py::TestWhoMayTalk::test_broken_group_rejects_everything PASSED [ 47%]
tests/test_group_inbound.py::TestMedia::test_one_machine_downloads_and_launches[photo-None-athena-describe what you see] PASSED [ 47%]
tests/test_group_inbound.py::TestMedia::test_one_machine_downloads_and_launches[photo-compare these-athena-compare these] PASSED [ 47%]
tests/test_group_inbound.py::TestMedia::test_one_machine_downloads_and_launches[photo-@apollo compare these-apollo-\n\ncompare these\n\n] PASSED [ 47%]
tests/test_group_inbound.py::TestMedia::test_one_machine_downloads_and_launches[photo-@apollo-apollo-describe what you see] PASSED [ 47%]
tests/test_group_inbound.py::TestMedia::test_one_machine_downloads_and_launches[document-None-athena-describe what you see] PASSED [ 48%]
tests/test_group_inbound.py::TestMedia::test_one_machine_downloads_and_launches[document-compare these-athena-compare these] PASSED [ 48%]
tests/test_group_inbound.py::TestMedia::test_one_machine_downloads_and_launches[document-@apollo compare these-apollo-\n\ncompare these\n\n] PASSED [ 48%]
tests/test_group_inbound.py::TestMedia::test_one_machine_downloads_and_launches[document-@apollo-apollo-describe what you see] PASSED [ 48%]
tests/test_group_inbound.py::TestMedia::test_album_goes_to_one_machine_whichever_photo_has_the_caption[compare these-athena-0] PASSED [ 48%]
tests/test_group_inbound.py::TestMedia::test_album_goes_to_one_machine_whichever_photo_has_the_caption[compare these-athena-1] PASSED [ 48%]
tests/test_group_inbound.py::TestMedia::test_album_goes_to_one_machine_whichever_photo_has_the_caption[compare these-athena-2] PASSED [ 48%]
tests/test_group_inbound.py::TestMedia::test_album_goes_to_one_machine_whichever_photo_has_the_caption[@apollo compare these-apollo-0] PASSED [ 48%]
tests/test_group_inbound.py::TestMedia::test_album_goes_to_one_machine_whichever_photo_has_the_caption[@apollo compare these-apollo-1] PASSED [ 48%]
tests/test_group_inbound.py::TestMedia::test_album_goes_to_one_machine_whichever_photo_has_the_caption[@apollo compare these-apollo-2] PASSED [ 48%]
tests/test_group_inbound.py::TestMedia::test_album_that_replies_to_a_bot[False] PASSED [ 48%]
tests/test_group_inbound.py::TestMedia::test_album_that_replies_to_a_bot[True] PASSED [ 48%]
tests/test_group_inbound.py::TestMedia::test_refused_caption_is_explained_once[@apolo look-No machine is called-None] PASSED [ 48%]
tests/test_group_inbound.py::TestMedia::test_refused_caption_is_explained_once[@apolo look-No machine is called-album] PASSED [ 48%]
tests/test_group_inbound.py::TestMedia::test_refused_caption_is_explained_once[@all /list-go to every machine-None] PASSED [ 49%]
tests/test_group_inbound.py::TestMedia::test_refused_caption_is_explained_once[@all /list-go to every machine-album] PASSED [ 49%]
tests/test_group_inbound.py::TestErrors::test_only_the_acting_machine_reports_a_failure PASSED [ 49%]
tests/test_group_inbound.py::TestErrors::test_failure_before_the_decision_is_not_reported_by_everyone PASSED [ 49%]
tests/test_group_inbound.py::TestErrors::test_unsupported_messages_are_skipped_silently PASSED [ 49%]
tests/test_group_inbound.py::TestErrors::test_a_failed_answer_is_only_logged PASSED [ 49%]
tests/test_group_inbound.py::TestSeenReaction::test_reacts_with_eyes PASSED [ 49%]
tests/test_group_inbound.py::TestSeenReaction::test_slow_reaction_does_not_hold_up_the_message PASSED [ 49%]
tests/test_group_inbound.py::TestSeenReaction::test_failure_is_logged_once PASSED [ 49%]
tests/test_group_inbound.py::TestSeenReaction::test_no_thread_left_is_not_fatal PASSED [ 49%]
tests/test_group_inbound.py::TestSeenReaction::test_private_chat_never_reacts PASSED [ 49%]
tests/test_group_replies.py::TestReplyBox::test_feedback_opens_a_reply_box_under_the_card PASSED [ 49%]
tests/test_group_replies.py::TestReplyBox::test_a_reply_to_either_message_answers_and_settles_both[box] PASSED [ 49%]
tests/test_group_replies.py::TestReplyBox::test_a_reply_to_either_message_answers_and_settles_both[card] PASSED [ 49%]
tests/test_group_replies.py::TestReplyBox::test_an_answer_given_elsewhere_settles_both PASSED [ 50%]
tests/test_group_replies.py::TestReplyBox::test_a_failed_box_leaves_the_buttons_and_the_card PASSED [ 50%]
tests/test_group_replies.py::TestReplyBox::test_an_old_private_card_is_answered_in_the_group PASSED [ 50%]
tests/test_group_replies.py::TestReplyBox::test_input_prompts_keep_their_buttons_and_ask_for_a_reply PASSED [ 50%]
tests/test_group_replies.py::TestReplyBox::test_input_prompts_of_an_old_private_card_go_to_the_group PASSED [ 50%]
tests/test_group_replies.py::TestReplyBox::test_custom_answer_to_a_question[-1001234567890] PASSED [ 50%]
tests/test_group_replies.py::TestReplyBox::test_custom_answer_to_a_question[111222333] PASSED [ 50%]
tests/test_group_replies.py::test_the_private_chat_gets_no_reply_box PASSED [ 50%]
tests/test_group_replies.py::test_private_input_prompts_do_not_ask_for_a_reply PASSED [ 50%]
tests/test_group_replies.py::TestCopiedPrompts::test_a_copied_prompt_comes_back_to_the_same_machine PASSED [ 50%]
tests/test_group_replies.py::TestCopiedPrompts::test_launch_buttons[athena] PASSED [ 50%]
tests/test_group_replies.py::TestCopiedPrompts::test_launch_buttons[apollo] PASSED [ 50%]
tests/test_group_replies.py::TestCopiedPrompts::test_launch_buttons[None] PASSED [ 50%]
tests/test_group_replies.py::TestCopiedPrompts::test_completion_fork[athena] PASSED [ 50%]
tests/test_group_replies.py::TestCopiedPrompts::test_completion_fork[apollo] PASSED [ 50%]
tests/test_group_replies.py::TestCopiedPrompts::test_completion_fork[None] PASSED [ 51%]
tests/test_group_replies.py::TestCopiedPrompts::test_the_tag_counts_toward_the_button_limit[athena] PASSED [ 51%]
tests/test_group_replies.py::TestCopiedPrompts::test_the_tag_counts_toward_the_button_limit[apollo] PASSED [ 51%]
tests/test_group_replies.py::TestCopiedPrompts::test_the_tag_counts_toward_the_button_limit[None] PASSED [ 51%]
tests/test_group_replies.py::TestCopiedPrompts::test_a_stored_prompt_is_tagged_when_sent[athena] PASSED [ 51%]
tests/test_group_replies.py::TestCopiedPrompts::test_a_stored_prompt_is_tagged_when_sent[apollo] PASSED [ 51%]
tests/test_group_replies.py::TestCopiedPrompts::test_a_stored_prompt_is_tagged_when_sent[None] PASSED [ 51%]
tests/test_group_replies.py::TestCopiedPrompts::test_fork_command[athena] PASSED [ 51%]
tests/test_group_replies.py::TestCopiedPrompts::test_fork_command[apollo] PASSED [ 51%]
tests/test_group_replies.py::TestCopiedPrompts::test_fork_command[None] PASSED [ 51%]
tests/test_group_replies.py::TestCopiedPrompts::test_changes_command[athena] PASSED [ 51%]
tests/test_group_replies.py::TestCopiedPrompts::test_changes_command[apollo] PASSED [ 51%]
tests/test_group_replies.py::TestCopiedPrompts::test_changes_command[None] PASSED [ 51%]
tests/test_group_replies.py::TestCopiedPrompts::test_show_fork[athena] PASSED [ 51%]
tests/test_group_replies.py::TestCopiedPrompts::test_show_fork[apollo] PASSED [ 52%]
tests/test_group_replies.py::TestCopiedPrompts::test_show_fork[None] PASSED [ 52%]
tests/test_group_replies.py::TestCopiedPrompts::test_question_and_gate_snippets_stay_as_they_are[athena] PASSED [ 52%]
tests/test_group_replies.py::TestCopiedPrompts::test_question_and_gate_snippets_stay_as_they_are[apollo] PASSED [ 52%]
tests/test_group_replies.py::TestCopiedPrompts::test_question_and_gate_snippets_stay_as_they_are[None] PASSED [ 52%]
tests/test_inbound.py::TestOffsetPersistence::test_no_file_returns_none PASSED [ 52%]
tests/test_inbound.py::TestOffsetPersistence::test_save_and_load_roundtrip PASSED [ 52%]
tests/test_inbound.py::TestOffsetPersistence::test_overwrite PASSED      [ 52%]
tests/test_inbound.py::TestProcessTextMessage::test_with_gate_awaiting PASSED [ 52%]
tests/test_inbound.py::TestProcessTextMessage::test_with_question_awaiting PASSED [ 52%]
tests/test_inbound.py::TestProcessTextMessage::test_without_awaiting PASSED [ 52%]
tests/test_inbound.py::TestHandleTextMessageAgentLaunch::test_launches_agent_for_plain_text PASSED [ 52%]
tests/test_inbound.py::TestHandleTextMessageAgentLaunch::test_normalizes_vcs_at_ref_before_launch PASSED [ 52%]
tests/test_inbound.py::TestHandleTextMessageAgentLaunch::test_plain_text_launch_disabled_by_empty_env_value PASSED [ 52%]
tests/test_inbound.py::TestHandleTextMessageAgentLaunch::test_slash_command_dispatches_when_launches_disabled PASSED [ 52%]
tests/test_inbound.py::TestHandleTextMessageAgentLaunch::test_stale_gate_awaiting_does_not_consume_slash_command PASSED [ 53%]
tests/test_inbound.py::TestHandleTextMessageAgentLaunch::test_stale_gate_awaiting_clears_before_plain_text_launch PASSED [ 53%]
tests/test_inbound.py::TestHandleTextMessageAgentLaunch::test_reply_to_stale_gate_awaiting_sends_friendly_message PASSED [ 53%]
tests/test_inbound.py::TestHandleTextMessageAgentLaunch::test_slash_command_ignored PASSED [ 53%]
tests/test_inbound.py::TestHandleQuestionFlow::test_multi_question_callbacks_write_one_final_response PASSED [ 53%]
tests/test_inbound.py::TestHandleQuestionFlow::test_neutral_question_callback_uses_shared_executor PASSED [ 53%]
tests/test_inbound.py::TestHandleQuestionFlow::test_custom_text_advances_to_next_question PASSED [ 53%]
tests/test_inbound.py::TestHandleImageMessageLaunchDisabled::test_photo_returns_before_download_when_launches_disabled PASSED [ 53%]
tests/test_inbound.py::TestHandleImageMessageLaunchDisabled::test_document_image_returns_before_download_when_launches_disabled PASSED [ 53%]
tests/test_inbound.py::TestMediaGroupImages::test_grouped_photo_stages_without_immediate_launch PASSED [ 53%]
tests/test_inbound.py::TestMediaGroupImages::test_flush_ready_group_downloads_all_images_and_launches_once PASSED [ 53%]
tests/test_inbound.py::TestMediaGroupImages::test_grouped_document_filename_is_preserved_safely PASSED [ 53%]
tests/test_inbound.py::TestMediaGroupImages::test_launch_disabled_does_not_stage_grouped_images PASSED [ 53%]
tests/test_inbound.py::TestMediaGroupImages::test_download_failure_sends_one_error_and_does_not_launch PASSED [ 53%]
tests/test_inbound.py::TestChangesCommandDispatch::test_handle_command_dispatches_changes PASSED [ 54%]
tests/test_inbound.py::TestChangesCommandDispatch::test_changes_registered_as_slash_command PASSED [ 54%]
tests/test_inbound.py::TestForkCommandDispatch::test_handle_command_dispatches_fork PASSED [ 54%]
tests/test_inbound.py::TestForkCommandDispatch::test_legacy_command_is_not_dispatched PASSED [ 54%]
tests/test_inbound.py::TestForkCommandDispatch::test_fork_registered_as_slash_command PASSED [ 54%]
tests/test_inbound.py::TestBeadCommandDispatch::test_handle_command_dispatches_plural_beads_alias PASSED [ 54%]
tests/test_inbound.py::TestUpdateCommand::test_handle_command_dispatches_update PASSED [ 54%]
tests/test_inbound.py::TestUpdateCommand::test_install_is_not_handled PASSED [ 54%]
tests/test_inbound.py::TestUpdateCommand::test_update_registered_as_slash_command PASSED [ 54%]
tests/test_inbound.py::TestUpdateCommand::test_update_acknowledges_already_running PASSED [ 54%]
tests/test_inbound.py::TestUpdateCommand::test_update_acknowledges_launched_with_log PASSED [ 54%]
tests/test_inbound.py::TestUpdateCommand::test_update_launched_persists_completion_delivery_context PASSED [ 54%]
tests/test_inbound.py::TestUpdateCommand::test_update_completion_scan_sends_success_once PASSED [ 54%]
tests/test_inbound.py::TestUpdateCommand::test_update_completion_scan_prefers_failure_message PASSED [ 54%]
tests/test_inbound.py::TestUpdateCommand::test_update_completion_scan_falls_back_to_exit_code PASSED [ 54%]
tests/test_inbound.py::TestUpdateCommand::test_update_completion_scan_waits_for_missing_completion PASSED [ 55%]
tests/test_inbound.py::TestUpdateCommand::test_update_completion_scan_keeps_pending_on_send_failure PASSED [ 55%]
tests/test_inbound.py::TestUpdateCommand::test_command_fingerprint_change_forces_registration PASSED [ 55%]
tests/test_inbound.py::TestUpdateCommand::test_legacy_timestamp_cache_forces_registration PASSED [ 55%]
tests/test_inbound.py::TestUpdateCommand::test_only_the_default_machine_registers_commands_in_a_group PASSED [ 55%]
tests/test_inbound.py::TestUpdateCommand::test_failed_command_registration_does_not_write_cache[False-false] PASSED [ 55%]
tests/test_inbound.py::TestUpdateCommand::test_failed_command_registration_does_not_write_cache[False-exception] PASSED [ 55%]
tests/test_inbound.py::TestUpdateCommand::test_failed_command_registration_does_not_write_cache[True-false] PASSED [ 55%]
tests/test_inbound.py::TestUpdateCommand::test_failed_command_registration_does_not_write_cache[True-exception] PASSED [ 55%]
tests/test_inbound.py::TestGateAnswerCompletion::test_success_sends_completion_once PASSED [ 55%]
tests/test_inbound.py::TestGateAnswerCompletion::test_recorded_execution_error_sends_failure PASSED [ 55%]
tests/test_inbound.py::TestGateAnswerCompletion::test_ignores_error_recorded_before_this_submission PASSED [ 55%]
tests/test_inbound.py::TestGateAnswerCompletion::test_proc_failure_without_error_record_sends_generic_failure PASSED [ 55%]
tests/test_inbound.py::TestGateAnswerCompletion::test_still_running_proc_is_left_pending PASSED [ 55%]
tests/test_inbound.py::TestGateAnswerCompletion::test_send_failure_keeps_pending_for_retry PASSED [ 56%]
tests/test_inbound.py::TestGateKeyboardCleanupRetry::test_failed_edit_persists_a_retry_record PASSED [ 56%]
tests/test_inbound.py::TestGateKeyboardCleanupRetry::test_successful_edit_leaves_no_retry_record PASSED [ 56%]
tests/test_inbound.py::TestGateKeyboardCleanupRetry::test_retry_pass_clears_a_previously_failed_edit PASSED [ 56%]
tests/test_inbound.py::TestGateKeyboardCleanupRetry::test_retry_pass_keeps_a_still_failing_edit_pending PASSED [ 56%]
tests/test_inbound.py::TestProjectSpecPath::test_prefers_canonical_sase_extension PASSED [ 56%]
tests/test_inbound.py::TestProjectSpecPath::test_falls_back_to_legacy_gp_extension PASSED [ 56%]
tests/test_inbound.py::TestListPatchMacroTagsImport::test_delegates_to_canonical_patch_tags_module PASSED [ 56%]
tests/test_inbound.py::TestChangesCommand::test_changes_rejects_multiple_args PASSED [ 56%]
tests/test_inbound.py::TestChangesCommand::test_changes_empty_without_project PASSED [ 56%]
tests/test_inbound.py::TestChangesCommand::test_changes_project_filter_empty PASSED [ 56%]
tests/test_inbound.py::TestChangesCommand::test_changes_entries_use_copy_text_buttons PASSED [ 56%]
tests/test_inbound.py::TestChangesCommand::test_changes_humanizes_unfiltered_button_labels_and_copy_vcs_refs PASSED [ 56%]
tests/test_inbound.py::TestChangesCommand::test_changes_project_filter_uses_short_labels PASSED [ 56%]
tests/test_inbound.py::TestChangesCommand::test_changes_project_filter_humanizes_header_but_uses_raw_filter PASSED [ 56%]
tests/test_inbound.py::TestChangesCommand::test_changes_chunks_large_result_sets PASSED [ 57%]
tests/test_inbound.py::TestLaunchAgent::test_success_sends_confirmation PASSED [ 57%]
tests/test_inbound.py::TestLaunchAgent::test_success_sends_confirmation_without_default_llm_provider PASSED [ 57%]
tests/test_inbound.py::TestLaunchAgent::test_success_uses_explicit_model_label_without_default_llm_provider PASSED [ 57%]
tests/test_inbound.py::TestLaunchAgent::test_failure_sends_error PASSED  [ 57%]
tests/test_inbound.py::TestLaunchAgent::test_no_auto_name_prepended_when_no_name_directive PASSED [ 57%]
tests/test_inbound.py::TestLaunchAgent::test_no_auto_name_when_name_directive_present PASSED [ 57%]
tests/test_inbound.py::TestLaunchAgent::test_ordinary_launch_does_not_import_repeat_launcher PASSED [ 57%]
tests/test_inbound.py::TestLaunchAgent::test_directive_parse_failure_sends_error_without_launching[%edit List all open beads-%edit] PASSED [ 57%]
tests/test_inbound.py::TestLaunchAgent::test_directive_parse_failure_sends_error_without_launching[%model:opus %model:sonnet List all open beads-%model:opus] PASSED [ 57%]
tests/test_inbound.py::TestLaunchAgent::test_directive_parse_failure_sends_error_without_launching[First\n\n---\n%edit Second-%edit] PASSED [ 57%]
tests/test_inbound.py::TestLaunchAgent::test_retired_directive_parse_error_sends_message_without_launching PASSED [ 57%]
tests/test_inbound.py::TestLaunchAgent::test_multi_segment_prompt_with_per_segment_models_launches PASSED [ 57%]
tests/test_inbound.py::TestLaunchAgent::test_launch_uses_result_agent_name_without_polling_meta PASSED [ 57%]
tests/test_inbound.py::TestLaunchAgent::test_launch_humanizes_visible_agent_name_only PASSED [ 58%]
tests/test_inbound.py::TestLaunchAgent::test_launch_includes_wait_keyboard PASSED [ 58%]
tests/test_inbound.py::TestLaunchAgent::test_launch_fallback_reads_day_sharded_agent_meta PASSED [ 58%]
tests/test_inbound.py::TestLaunchAgent::test_launch_retry_button_replaces_existing_name_directive PASSED [ 58%]
tests/test_inbound.py::TestLaunchAgent::test_launch_retry_button_uses_callback_for_long_prompt PASSED [ 58%]
tests/test_inbound.py::TestLaunchAgent::test_launch_copy_buttons_humanize_vcs_tags PASSED [ 58%]
tests/test_inbound.py::TestLaunchAgent::test_launch_vcs_tag_uses_at_name_when_pr_present PASSED [ 58%]
tests/test_inbound.py::TestLaunchAgent::test_launch_vcs_tag_unchanged_without_pr PASSED [ 58%]
tests/test_inbound.py::TestLaunchAgent::test_multi_model_launches_via_canonical_pipeline PASSED [ 58%]
tests/test_inbound.py::TestLaunchAgent::test_multi_model_photo_records_project_context_once PASSED [ 58%]
tests/test_inbound.py::TestAwaitingFeedbackState::test_save_load_cycle PASSED [ 58%]
tests/test_inbound.py::TestAwaitingFeedbackState::test_clear_specific_key PASSED [ 58%]
tests/test_inbound.py::TestAwaitingFeedbackState::test_clear_all_when_no_file PASSED [ 58%]
tests/test_inbound.py::TestAwaitingFeedbackState::test_concurrent_entries_do_not_overwrite PASSED [ 58%]
tests/test_inbound.py::TestAwaitingFeedbackState::test_clear_one_leaves_others_intact PASSED [ 58%]
tests/test_inbound.py::TestAwaitingFeedbackState::test_clear_by_prefix_drops_every_matching_entry PASSED [ 59%]
tests/test_inbound.py::TestAwaitingFeedbackState::test_clear_by_prefix_without_a_match_keeps_everything PASSED [ 59%]
tests/test_inbound.py::TestAwaitingFeedbackState::test_load_without_key_returns_unique_entry PASSED [ 59%]
tests/test_inbound.py::TestAwaitingFeedbackState::test_load_without_key_returns_none_when_ambiguous PASSED [ 59%]
tests/test_inbound.py::TestAwaitingFeedbackState::test_legacy_single_entry_file_loads PASSED [ 59%]
tests/test_inbound.py::TestAwaitingFeedbackState::test_process_text_message_keyed_lookup PASSED [ 59%]
tests/test_inbound.py::TestAwaitingFeedbackState::test_process_text_message_ambiguous_returns_none PASSED [ 59%]
tests/test_inbound.py::TestBuildPhotoPrompt::test_with_caption PASSED    [ 59%]
tests/test_inbound.py::TestBuildPhotoPrompt::test_without_caption PASSED [ 59%]
tests/test_inbound.py::TestBuildPhotoPrompt::test_empty_string_caption PASSED [ 59%]
tests/test_inbound.py::TestBuildPhotoPrompt::test_multi_image_prompt_lists_all_paths PASSED [ 59%]
tests/test_inbound.py::TestBeadProjectContext::test_extract_project_from_prompt PASSED [ 59%]
tests/test_inbound.py::TestBeadProjectContext::test_extract_project_from_tag_prompt PASSED [ 59%]
tests/test_inbound.py::TestBeadProjectContext::test_records_project_context_for_tag_prompt PASSED [ 59%]
tests/test_inbound.py::TestBeadProjectContext::test_fork_wait_copy_text_uses_tag_form PASSED [ 60%]
tests/test_inbound.py::TestBeadProjectContext::test_extract_project_from_wrapped_image_prompt PASSED [ 60%]
tests/test_inbound.py::TestBeadProjectContext::test_records_project_context_for_chat PASSED [ 60%]
tests/test_inbound.py::TestBeadProjectContext::test_persisted_chat_context_beats_newer_pending_prompt PASSED [ 60%]
tests/test_inbound.py::TestBeadProjectContext::test_pending_prompt_resolution_is_chat_scoped PASSED [ 60%]
tests/test_inbound.py::TestBeadProjectContext::test_env_project_takes_precedence PASSED [ 60%]
tests/test_inbound.py::TestBeadProjectContext::test_resolves_project_from_pending_prompt PASSED [ 60%]
tests/test_inbound.py::TestBeadProjectContext::test_project_file_workspace_fallback PASSED [ 60%]
tests/test_inbound.py::TestBeadProjectContext::test_project_file_workspace_fallback_legacy_gp PASSED [ 60%]
tests/test_inbound.py::TestBeadProjectContext::test_run_bead_command_uses_resolved_cwd PASSED [ 60%]
tests/test_inbound.py::TestBeadProjectContext::test_run_bead_command_falls_back_without_context PASSED [ 60%]
tests/test_inbound.py::TestMakeImageFilename::test_format PASSED         [ 60%]
tests/test_inbound.py::TestMakeImageFilename::test_different_file_ids_produce_different_names PASSED [ 60%]
tests/test_inbound.py::TestReconstructCodeMarkers::test_no_entities_returns_unchanged PASSED [ 60%]
tests/test_inbound.py::TestReconstructCodeMarkers::test_none_entities_returns_unchanged PASSED [ 60%]
tests/test_inbound.py::TestReconstructCodeMarkers::test_single_code_entity PASSED [ 61%]
tests/test_inbound.py::TestReconstructCodeMarkers::test_multiple_code_entities PASSED [ 61%]
tests/test_inbound.py::TestReconstructCodeMarkers::test_pre_entity PASSED [ 61%]
tests/test_inbound.py::TestReconstructCodeMarkers::test_pre_entity_with_language PASSED [ 61%]
tests/test_inbound.py::TestReconstructCodeMarkers::test_mixed_code_and_pre PASSED [ 61%]
tests/test_inbound.py::TestReconstructCodeMarkers::test_non_code_entities_ignored PASSED [ 61%]
tests/test_inbound.py::TestNormalizeLaunchMacroAtRefs::test_normalizes_known_workspace_workflow_refs PASSED [ 61%]
tests/test_inbound.py::TestNormalizeLaunchMacroAtRefs::test_preserves_existing_canonical_forms PASSED [ 61%]
tests/test_inbound.py::TestNormalizeLaunchMacroAtRefs::test_does_not_rewrite_non_launch_text PASSED [ 61%]
tests/test_inbound.py::TestNormalizeLaunchMacroAtRefs::test_skips_inline_and_fenced_code PASSED [ 61%]
tests/test_inbound.py::TestHandlePhotoMessage::test_downloads_highest_res_and_launches_agent PASSED [ 61%]
tests/test_inbound.py::TestHandlePhotoMessage::test_normalizes_caption_before_wrapping_prompt PASSED [ 61%]
tests/test_inbound.py::TestHandlePhotoMessage::test_download_failure_sends_error PASSED [ 61%]
tests/test_inbound.py::TestHandleDocumentImage::test_normalizes_caption_before_wrapping_prompt PASSED [ 61%]
tests/test_inbound.py::TestSendKillResult::test_short_prompt_includes_redo_button PASSED [ 62%]
tests/test_inbound.py::TestSendKillResult::test_success_humanizes_visible_agent_name_only PASSED [ 62%]
tests/test_inbound.py::TestSendKillResult::test_long_prompt_uses_callback_redo_button PASSED [ 62%]
tests/test_inbound.py::TestSendKillResult::test_artifact_fallback_preserves_existing_name_directive PASSED [ 62%]
tests/test_inbound.py::TestHandleListCommand::test_empty_result PASSED   [ 62%]
tests/test_inbound.py::TestHandleListCommand::test_running_group_with_details_and_html_escaping PASSED [ 62%]
tests/test_inbound.py::TestHandleListCommand::test_project_detail_uses_display_project_name PASSED [ 62%]
tests/test_inbound.py::TestHandleListCommand::test_prompt_snippet_humanizes_vcs_refs PASSED [ 62%]
tests/test_inbound.py::TestHandleListCommand::test_multiple_statuses_use_bucket_order_and_preserve_agent_order PASSED [ 62%]
tests/test_inbound.py::TestHandleListCommand::test_list_queued_status_counts_and_group_order PASSED [ 62%]
tests/test_inbound.py::TestHandleListCommand::test_name_arg_renders_detail_with_buttons PASSED [ 62%]
tests/test_inbound.py::TestHandleListCommand::test_project_arg_filters_overview PASSED [ 62%]
tests/test_inbound.py::TestHandleListCommand::test_refresh_callback_edits_list_message PASSED [ 62%]
tests/test_inbound.py::TestHandleShowCommand::test_dispatches_show_with_message_context PASSED [ 62%]
tests/test_inbound.py::TestHandleShowCommand::test_show_is_registered_as_slash_command PASSED [ 63%]
tests/test_inbound.py::TestHandleShowCommand::test_bare_show_sends_kinship_index PASSED [ 63%]
tests/test_inbound.py::TestHandleShowCommand::test_agent_show_uses_enriched_detail_and_jump_buttons PASSED [ 63%]
tests/test_inbound.py::TestHandleShowCommand::test_clan_show_sends_group_view PASSED [ 63%]
tests/test_inbound.py::TestHandleShowCommand::test_open_callback_sends_fresh_message PASSED [ 63%]
tests/test_inbound.py::TestHandleShowCommand::test_refresh_callback_edits_single_chunk PASSED [ 63%]
tests/test_inbound.py::TestHandleShowCommand::test_expired_callback_is_answered PASSED [ 63%]
tests/test_inbound.py::TestHandleShowCommand::test_error_path_sends_friendly_failure PASSED [ 63%]
tests/test_inbound.py::TestHandleKillSelection::test_humanizes_visible_labels_and_persists_callback_key PASSED [ 63%]
tests/test_inbound.py::TestHandleKillSelection::test_long_agent_name_roundtrips_through_persisted_key PASSED [ 63%]
tests/test_inbound.py::TestHandleKillSelection::test_bad_button_is_skipped_without_aborting_selection PASSED [ 63%]
tests/test_inbound.py::TestHandleKillSelection::test_expired_selection_is_answered_without_killing PASSED [ 63%]
tests/test_inbound.py::TestHandleForkCommand::test_humanizes_visible_labels_and_copy_vcs_but_keeps_agent_ref_raw PASSED [ 63%]
tests/test_inbound.py::TestHandleRetryFromCallback::test_sends_prompt_as_message PASSED [ 63%]
tests/test_inbound.py::TestHandleRetryFromCallback::test_expired_retry_shows_unavailable PASSED [ 63%]
tests/test_inbound.py::TestMacrosCommand::test_macros_command_builds_and_sends_pdf PASSED [ 64%]
tests/test_inbound.py::TestMacrosCommand::test_macros_command_handles_pdf_engine_unavailable PASSED [ 64%]
tests/test_inbound.py::TestMacrosCommandDispatch::test_handle_command_dispatches_macros PASSED [ 64%]
tests/test_inbound.py::TestMacrosCommandDispatch::test_macros_registered_as_slash_command_without_listed_alias PASSED [ 64%]
tests/test_inbound.py::TestMacrosCommandDispatch::test_handle_command_dispatches_xprompts_alias PASSED [ 64%]
tests/test_inbound.py::TestGetAgentRetryPrompt::test_reads_legacy_raw_xprompt_when_no_raw_prompt PASSED [ 64%]
tests/test_inbound.py::TestGetAgentRetryPrompt::test_prefers_raw_prompt_over_legacy PASSED [ 64%]
tests/test_inbound.py::TestIterKnownProjectWorkspaces::test_builds_from_project_list_json_and_excludes_sibling PASSED [ 64%]
tests/test_inbound.py::TestIterKnownProjectWorkspaces::test_returns_failure_on_subprocess_failure PASSED [ 64%]
tests/test_inbound.py::TestIterKnownProjectWorkspaces::test_returns_failure_on_unparseable_json PASSED [ 64%]
tests/test_inbound.py::TestIterKnownProjectWorkspaces::test_returns_failure_on_missing_executable PASSED [ 64%]
tests/test_inbound.py::TestIterKnownProjectWorkspaces::test_returns_failure_on_non_list_json PASSED [ 64%]
tests/test_inbound.py::TestBeadCommand::test_missing_arg_shows_picker PASSED [ 64%]
tests/test_inbound.py::TestBeadCommand::test_missing_arg_project_override_uses_active_status_filters PASSED [ 64%]
tests/test_inbound.py::TestBeadCommand::test_missing_arg_lists_all_known_project_beads PASSED [ 65%]
tests/test_inbound.py::TestBeadCommand::test_duplicate_project_bead_labels_use_display_project_only PASSED [ 65%]
tests/test_inbound.py::TestBeadCommand::test_project_bead_errors_use_display_project_name PASSED [ 65%]
tests/test_inbound.py::TestBeadCommand::test_missing_arg_list_uses_resolved_bead_cwd PASSED [ 65%]
tests/test_inbound.py::TestBeadCommand::test_missing_arg_empty_list PASSED [ 65%]
tests/test_inbound.py::TestBeadCommand::test_missing_arg_project_discovery_failure_does_not_fallback['sase project list' exited 1: boom] PASSED [ 65%]
tests/test_inbound.py::TestBeadCommand::test_missing_arg_project_discovery_failure_does_not_fallback['sase project list' emitted unparseable JSON] PASSED [ 65%]
tests/test_inbound.py::TestBeadCommand::test_missing_arg_project_discovery_failure_does_not_fallback['sase project list' could not be started] PASSED [ 65%]
tests/test_inbound.py::TestBeadCommand::test_detail_project_discovery_failure_does_not_fallback PASSED [ 65%]
tests/test_inbound.py::TestBeadCommand::test_detail_uses_context_before_project_discovery PASSED [ 65%]
tests/test_inbound.py::TestBeadCommand::test_active_bead_list_args_request_json PASSED [ 65%]
tests/test_inbound.py::TestBeadCommand::test_project_bead_entries_collapses_traceback_to_one_line PASSED [ 65%]
tests/test_inbound.py::TestBeadCommand::test_show_bead_selection_zero_entries_one_error_sends_plain_message PASSED [ 65%]
tests/test_inbound.py::TestBeadCommand::test_missing_arg_subprocess_error PASSED [ 65%]
tests/test_inbound.py::TestBeadCommand::test_callback_invokes_bead_show PASSED [ 65%]
tests/test_inbound.py::TestBeadCommand::test_project_aware_callback_invokes_bead_show_in_project PASSED [ 66%]
tests/test_inbound.py::TestBeadCommand::test_success_renders_markdown PASSED [ 66%]
tests/test_inbound.py::TestBeadCommand::test_subprocess_error_forwards_stderr PASSED [ 66%]
tests/test_inbound.py::TestBeadCommand::test_strips_extra_whitespace_and_takes_first_token PASSED [ 66%]
tests/test_inbound.py::TestFindExternallyHandled::test_gate_response_detected PASSED [ 66%]
tests/test_inbound.py::TestFindExternallyHandled::test_gate_cancellation_detected PASSED [ 66%]
tests/test_inbound.py::TestFindExternallyHandled::test_removed_gate_request_detected PASSED [ 66%]
tests/test_inbound.py::TestFindExternallyHandled::test_question_response_detected PASSED [ 66%]
tests/test_inbound.py::TestFindExternallyHandled::test_non_actionable_and_malformed_entries_are_skipped PASSED [ 66%]
tests/test_inbound.py::TestFindSharedHandledTransports::test_already_handled_entry_returned PASSED [ 66%]
tests/test_inbound.py::TestFindSharedHandledTransports::test_available_entry_skipped PASSED [ 66%]
tests/test_inbound.py::TestFindSharedHandledTransports::test_stale_state_returned PASSED [ 66%]
tests/test_inbound.py::TestFindSharedHandledTransports::test_passed_deadline_returned PASSED [ 66%]
tests/test_inbound.py::TestFindSharedHandledTransports::test_legacy_transport_returned PASSED [ 66%]
tests/test_inbound.py::TestFindSharedHandledTransports::test_entry_without_telegram_transport_skipped PASSED [ 67%]
tests/test_inbound.py::TestFindSharedHandledTransports::test_record_missing_ids_skipped PASSED [ 67%]
tests/test_inbound.py::TestCustomCommandDispatch::test_dispatches_configured_command_with_raw_remainder PASSED [ 67%]
tests/test_inbound.py::TestCustomCommandDispatch::test_builtin_command_wins_over_custom_mapping PASSED [ 67%]
tests/test_inbound.py::TestCustomCommandDispatch::test_registration_puts_sorted_custom_commands_before_builtins PASSED [ 67%]
tests/test_inbound.py::TestCustomCommandDispatch::test_configured_first_order_invalidates_recent_old_fingerprint PASSED [ 67%]
tests/test_inbound.py::TestCustomCommandDelivery::test_message_output_is_formatted_and_sent PASSED [ 67%]
tests/test_inbound.py::TestCustomCommandDelivery::test_nonzero_exit_sends_bounded_expandable_stderr PASSED [ 67%]
tests/test_inbound.py::TestCustomCommandDelivery::test_timeout_reports_configured_duration PASSED [ 67%]
tests/test_inbound.py::TestCustomCommandDelivery::test_empty_stdout_reports_empty_result PASSED [ 67%]
tests/test_inbound.py::TestCustomCommandDelivery::test_pdf_conversion_failure_falls_back_to_markdown PASSED [ 67%]
tests/test_inbound.py::TestCustomCommandDelivery::test_pdf_output_uses_safe_filename_and_truncated_caption PASSED [ 67%]
tests/test_inbound_namespace.py::test_every_handler_file_is_in_inbound_modules PASSED [ 67%]
tests/test_inbound_namespace.py::test_no_name_is_bound_to_different_objects PASSED [ 67%]
tests/test_integration.py::TestOutboundIntegration::test_first_run_initializes_without_sending PASSED [ 67%]
tests/test_integration.py::TestOutboundIntegration::test_lock_held_outputs_skip_summary PASSED [ 68%]
tests/test_integration.py::TestOutboundIntegration::test_sends_notification PASSED [ 68%]
tests/test_integration.py::TestOutboundIntegration::test_saves_pending_action_for_plan_approval PASSED [ 68%]
tests/test_integration.py::TestOutboundIntegration::test_saves_pending_action_for_launch_approval PASSED [ 68%]
tests/test_integration.py::TestOutboundIntegration::test_registers_telegram_transport_in_shared_store PASSED [ 68%]
tests/test_integration.py::TestOutboundIntegration::test_advances_high_water_mark_per_notification PASSED [ 68%]
tests/test_integration.py::TestOutboundIntegration::test_failed_send_does_not_advance_high_water_mark PASSED [ 68%]
tests/test_integration.py::TestOutboundIntegration::test_dry_run_prints_without_sending PASSED [ 68%]
tests/test_integration.py::TestInboundIntegration::test_no_updates_exits_cleanly PASSED [ 68%]
tests/test_integration.py::TestInboundIntegration::test_custom_commands_load_once_and_dispatch PASSED [ 68%]
tests/test_integration.py::TestInboundIntegration::test_shared_store_handled_dismisses_keyboard PASSED [ 68%]
tests/test_integration.py::TestInboundIntegration::test_callback_on_already_handled_action_is_rejected PASSED [ 68%]
tests/test_integration.py::TestInboundIntegration::test_saves_offset_after_processing PASSED [ 68%]
tests/test_integration.py::TestInboundIntegration::test_photo_message_downloads_and_launches_agent PASSED [ 68%]
tests/test_integration.py::TestInboundIntegration::test_photo_album_stages_then_flushes_one_launch PASSED [ 69%]
tests/test_integration.py::TestInboundIntegration::test_foreign_chat_text_message_is_rejected_before_dispatch PASSED [ 69%]
tests/test_integration.py::TestInboundIntegration::test_foreign_chat_photo_message_is_rejected_before_dispatch PASSED [ 69%]
tests/test_integration.py::TestInboundIntegration::test_foreign_chat_document_image_is_rejected_before_dispatch PASSED [ 69%]
tests/test_integration.py::TestInboundIntegration::test_foreign_chat_callback_is_rejected_before_dispatch PASSED [ 69%]
tests/test_integration.py::TestInboundIntegration::test_own_chat_callback_from_a_different_sender_is_rejected PASSED [ 69%]
tests/test_integration.py::TestInboundIntegration::test_configured_chat_callback_reaches_the_handler PASSED [ 69%]
tests/test_integration.py::TestInboundChopTick::test_bare_invocation_never_polls_and_ensures_the_receiver PASSED [ 69%]
tests/test_integration.py::TestInboundChopTick::test_bare_invocation_propagates_credential_error_without_ensuring PASSED [ 69%]
tests/test_integration.py::TestReceiverLoop::test_offset_advances_per_update_past_a_poisoned_one PASSED [ 69%]
tests/test_integration.py::TestReceiverLoop::test_receiver_self_terminates_when_disabled PASSED [ 69%]
tests/test_integration.py::TestReceiverLoop::test_receiver_self_terminates_on_credential_loss PASSED [ 69%]
tests/test_integration.py::TestReceiverLoop::test_receiver_backs_off_and_retries_after_a_poll_failure PASSED [ 69%]
tests/test_integration.py::TestReceiverHousekeeping::test_receiver_registers_commands_before_first_poll PASSED [ 69%]
tests/test_integration.py::TestReceiverHousekeeping::test_receiver_delivers_gate_and_flushes_media PASSED [ 69%]
tests/test_integration.py::TestReceiverHousekeeping::test_receiver_runs_pre_before_poll_and_post_after PASSED [ 70%]
tests/test_integration.py::TestReceiverHousekeeping::test_receiver_housekeeping_failure_still_polls PASSED [ 70%]
tests/test_integration.py::TestReceiverHousekeeping::test_receiver_skips_housekeeping_when_locked PASSED [ 70%]
tests/test_integration.py::TestReceiverHousekeeping::test_receiver_uses_fast_poll_when_fresh PASSED [ 70%]
tests/test_integration.py::TestReceiverHousekeeping::test_receiver_uses_slow_poll_when_none_or_stale PASSED [ 70%]
tests/test_integration.py::TestReceiverHousekeeping::test_tick_and_once_run_cleanup_when_unlocked PASSED [ 70%]
tests/test_integration.py::TestReceiverHousekeeping::test_tick_and_once_skip_cleanup_when_locked PASSED [ 70%]
tests/test_integration.py::TestReceiverHousekeeping::test_once_leaves_real_registration_cache_untouched PASSED [ 70%]
tests/test_integration.py::TestReceiverRuntimeRefresh::test_unchanged_generation_keeps_polling PASSED [ 70%]
tests/test_integration.py::TestReceiverRuntimeRefresh::test_refresh_before_polling_skips_get_updates PASSED [ 70%]
tests/test_integration.py::TestReceiverRuntimeRefresh::test_refresh_after_fetch_does_not_advance_offset PASSED [ 70%]
tests/test_integration.py::TestReceiverRuntimeRefresh::test_refresh_uses_canonical_receiver_argv PASSED [ 70%]
tests/test_integration.py::TestReceiverRuntimeRefresh::test_exec_failure_exits_nonzero PASSED [ 70%]
tests/test_integration.py::TestReceiverRuntimeRefresh::test_unsettled_start_refreshes_without_polling PASSED [ 70%]
tests/test_integration.py::TestChatIdMissingFailClosed::test_unconfigured_chat_id_rejects_every_update_type_before_dispatch PASSED [ 71%]
tests/test_integration.py::TestChatIdMissingFailClosed::test_receiver_refuses_to_poll_without_chat_id_and_notifies_once PASSED [ 71%]
tests/test_integration.py::TestChatIdMissingFailClosed::test_chop_tick_without_chat_id_never_ensures_receiver PASSED [ 71%]
tests/test_integration.py::TestChatIdMissingFailClosed::test_once_without_chat_id_never_polls PASSED [ 71%]
tests/test_integration.py::TestChatIdMissingFailClosed::test_dispatch_failure_replies_once_and_advances_offset PASSED [ 71%]
tests/test_integration.py::TestChatIdMissingFailClosed::test_dispatch_failure_reply_send_error_is_swallowed PASSED [ 71%]
tests/test_justfile.py::test_local_sase_source_override_wins_over_default_candidates PASSED [ 71%]
tests/test_justfile.py::test_ci_dependency_checkout_is_used_when_local_sase_checkouts_are_absent PASSED [ 71%]
tests/test_justfile.py::test_local_sase_core_source_override_wins_over_default_candidates PASSED [ 71%]
tests/test_justfile.py::test_sibling_sase_core_checkout_is_the_default_for_local_development PASSED [ 71%]
tests/test_justfile.py::test_ci_dependency_sase_core_checkout_is_used_when_sibling_is_absent PASSED [ 71%]
tests/test_justfile.py::test_sibling_checkout_is_used_when_ci_checkout_is_absent PASSED [ 71%]
tests/test_justfile.py::test_linked_workspace_checkout_is_the_final_default PASSED [ 71%]
tests/test_justfile.py::test_linked_workspace_checkout_wins_over_ci_dependency_checkout PASSED [ 71%]
tests/test_justfile.py::test_install_dry_run_routes_sase_through_overrides PASSED [ 71%]
tests/test_justfile.py::test_install_alias_forwards_to_install_venv PASSED [ 72%]
tests/test_justfile.py::test_local_sase_core_install_dry_run_uses_maturin_develop PASSED [ 72%]
tests/test_justfile.py::test_setup_dry_run_overlays_local_sase PASSED    [ 72%]
tests/test_justfile.py::test_write_sase_overrides_writes_editable_source PASSED [ 72%]
tests/test_justfile.py::test_install_source_sase_dry_run_installs_sase_and_builds_core PASSED [ 72%]
tests/test_justfile.py::test_publish_install_smoke_uses_overrides_and_install_source_sase PASSED [ 72%]
tests/test_justfile.py::test_ci_pins_authenticated_just_setup PASSED     [ 72%]
tests/test_launch_model_label.py::test_concrete_directive_does_not_wait[%model:opus@high hi-opus@high] PASSED [ 72%]
tests/test_launch_model_label.py::test_concrete_directive_does_not_wait[%model:claude/opus@high hi-opus@high] PASSED [ 72%]
tests/test_launch_model_label.py::test_concrete_directive_does_not_wait[%model:opus %effort:low hi-opus@low] PASSED [ 72%]
tests/test_launch_model_label.py::test_concrete_directive_on_the_minimum_sase_version PASSED [ 72%]
tests/test_launch_model_label.py::test_alias_reads_the_run_record PASSED [ 72%]
tests/test_launch_model_label.py::test_alias_override_names_the_overriding_model PASSED [ 72%]
tests/test_launch_model_label.py::test_provisional_choice_waits_for_admission PASSED [ 72%]
tests/test_launch_model_label.py::test_timeout_only_trusts_a_stable_choice[selection0-opus@high] PASSED [ 73%]
tests/test_launch_model_label.py::test_timeout_only_trusts_a_stable_choice[selection1-Agent] PASSED [ 73%]
tests/test_launch_model_label.py::test_timeout_only_trusts_a_stable_choice[selection2-Agent] PASSED [ 73%]
tests/test_launch_model_label.py::test_timeout_on_a_provisional_record_is_not_trusted PASSED [ 73%]
tests/test_launch_model_label.py::test_unknown_artifacts_directory_skips_the_wait PASSED [ 73%]
tests/test_launch_model_label.py::test_failed_resolution_uses_only_an_explicit_model[%model:claude/opus@high hi-opus@high] PASSED [ 73%]
tests/test_launch_model_label.py::test_failed_resolution_uses_only_an_explicit_model[%model:opencode/anthropic/claude-sonnet-4-5 hi-anthropic/claude-sonnet-4-5] PASSED [ 73%]
tests/test_launch_model_label.py::test_failed_resolution_uses_only_an_explicit_model[%model:@large hi-Agent] PASSED [ 73%]
tests/test_launch_model_label.py::test_failed_resolution_uses_only_an_explicit_model[hi-Agent] PASSED [ 73%]
tests/test_launch_model_label.py::test_all_agents_and_both_lookups_share_one_deadline PASSED [ 73%]
tests/test_launch_model_label.py::test_each_fanout_slot_names_its_own_model PASSED [ 73%]
tests/test_launch_model_label.py::test_segments_do_not_borrow_each_others_model PASSED [ 73%]
tests/test_launch_model_label.py::test_lookup_failure_never_hides_the_message PASSED [ 73%]
tests/test_machine_status.py::test_reads_the_status[status0-True] PASSED [ 73%]
tests/test_machine_status.py::test_reads_the_status[status1-False] PASSED [ 73%]
tests/test_machine_status.py::test_reads_the_status[status2-False] PASSED [ 74%]
tests/test_machine_status.py::test_reads_the_status[status3-False] PASSED [ 74%]
tests/test_machine_status.py::test_reads_the_status[status4-False] PASSED [ 74%]
tests/test_machine_status.py::test_reads_the_status[status5-False] PASSED [ 74%]
tests/test_machine_status.py::test_reads_the_status[status6-False] PASSED [ 74%]
tests/test_machine_status.py::test_reads_the_status[status7-False] PASSED [ 74%]
tests/test_machine_status.py::test_the_display_name_does_not_count PASSED [ 74%]
tests/test_machine_status.py::test_waits_three_seconds_at_most PASSED    [ 74%]
tests/test_machine_status.py::test_a_failed_check_counts_as_unknown[outcome0] PASSED [ 74%]
tests/test_machine_status.py::test_a_failed_check_counts_as_unknown[outcome1] PASSED [ 74%]
tests/test_machine_status.py::test_a_failed_check_counts_as_unknown[outcome2] PASSED [ 74%]
tests/test_machine_status.py::test_a_failed_check_counts_as_unknown[outcome3] PASSED [ 74%]
tests/test_machine_status.py::test_a_failed_check_counts_as_unknown[outcome4] PASSED [ 74%]
tests/test_model_label.py::test_format_model_label[opus-high-claude-opus@high] PASSED [ 74%]
tests/test_model_label.py::test_format_model_label[opus-None-claude-opus] PASSED [ 75%]
tests/test_model_label.py::test_format_model_label[opus--None-opus] PASSED [ 75%]
tests/test_model_label.py::test_format_model_label[claude/opus-high-claude-opus@high] PASSED [ 75%]
tests/test_model_label.py::test_format_model_label[claude/opus-high-None-claude/opus@high] PASSED [ 75%]
tests/test_model_label.py::test_format_model_label[anthropic/claude-sonnet-4-5-high-opencode-anthropic/claude-sonnet-4-5@high] PASSED [ 75%]
tests/test_model_label.py::test_format_model_label[gemini-4-neon-xhigh-xhigh-agy-gemini-4-neon-xhigh] PASSED [ 75%]
tests/test_model_label.py::test_format_model_label[gemini-4-neon-xhigh-high-agy-gemini-4-neon-xhigh@high] PASSED [ 75%]
tests/test_model_label.py::test_format_model_label[opus@high-high-claude-opus@high] PASSED [ 75%]
tests/test_model_label.py::test_format_model_label[None-high-claude-None] PASSED [ 75%]
tests/test_model_label.py::test_format_model_label[-high-claude-None] PASSED [ 75%]
tests/test_model_label.py::test_titles[JumpToAgent-action_data0-\u2705 *opus@high Complete*] PASSED [ 75%]
tests/test_model_label.py::test_titles[JumpToAgent-action_data1-\u2705 *gpt\\-6\\.3\\-astra@xhigh Complete*] PASSED [ 75%]
tests/test_model_label.py::test_titles[JumpToAgent-action_data2-\u2705 *opus Complete*] PASSED [ 75%]
tests/test_model_label.py::test_titles[JumpToAgent-action_data3-\u2705 *Agent Complete*] PASSED [ 75%]
tests/test_model_label.py::test_titles[ViewErrorReport-action_data4-\u274c *opus@high Failed*] PASSED [ 76%]
tests/test_model_label.py::test_titles[ViewErrorReport-action_data5-\u274c *Agent Failed*] PASSED [ 76%]
tests/test_model_label.py::test_titles[JumpToAgent-action_data6-\u274c *opus@high Failed*] PASSED [ 76%]
tests/test_model_label.py::test_titles[PlanApproval-action_data7-\U0001f4cb *opus@high Plan Review*] PASSED [ 76%]
tests/test_model_label.py::test_titles[EpicApproval-action_data8-\U0001f4cb *gpt\\-6\\.3\\-astra@xhigh Epic Review*] PASSED [ 76%]
tests/test_model_label.py::test_titles[PlanApproval-action_data9-\U0001f4cb *Plan Review*] PASSED [ 76%]
tests/test_model_label.py::test_titles[EpicApproval-action_data10-\U0001f4cb *Epic Review*] PASSED [ 76%]
tests/test_model_label.py::test_failed_title_keeps_the_diff_icon PASSED  [ 76%]
tests/test_notification_payloads.py::test_large_completion_prompt_reaches_formatting_and_pending_reader PASSED [ 76%]
tests/test_notification_payloads.py::test_pending_prompt_reader_loads_prompt_path PASSED [ 76%]
tests/test_notification_payloads.py::test_pending_prompt_reader_resolves_legacy_sidecar PASSED [ 76%]
tests/test_outbound.py::TestGetUnsentNotifications::test_no_file_returns_empty_and_initializes PASSED [ 76%]
tests/test_outbound.py::TestGetUnsentNotifications::test_filters_correctly PASSED [ 76%]
tests/test_outbound.py::TestGetUnsentNotifications::test_filters_silent_notifications PASSED [ 76%]
tests/test_outbound.py::TestMarkSent::test_writes_timestamp PASSED       [ 76%]
tests/test_outbound.py::TestMarkSent::test_empty_list_noop PASSED        [ 77%]
tests/test_outbound.py::test_resurfaced_generation_and_equal_timestamp_ids_use_activity_cursor PASSED [ 77%]
tests/test_outbound.py::TestIsDiffFile::test_diff_extension PASSED       [ 77%]
tests/test_outbound.py::TestIsDiffFile::test_non_diff_extension PASSED   [ 77%]
tests/test_outbound.py::TestIsDiffFile::test_case_insensitive PASSED     [ 77%]
tests/test_outbound.py::TestDisplayFilenames::test_make_response_only_file_humanizes_chat_stem PASSED [ 77%]
tests/test_outbound.py::TestIsImageFile::test_known_extensions PASSED    [ 77%]
tests/test_outbound.py::TestIsImageFile::test_non_image_extension PASSED [ 77%]
tests/test_outbound.py::TestIsAnimationFile::test_gif_extension PASSED   [ 77%]
tests/test_outbound.py::TestIsAnimationFile::test_non_animation_extension PASSED [ 77%]
tests/test_outbound.py::TestIsVideoFile::test_known_extensions PASSED    [ 77%]
tests/test_outbound.py::TestIsVideoFile::test_case_insensitive PASSED    [ 77%]
tests/test_outbound.py::TestIsVideoFile::test_non_video_extension PASSED [ 77%]
tests/test_outbound.py::TestIsAudioFile::test_known_extensions PASSED    [ 77%]
tests/test_outbound.py::TestIsAudioFile::test_case_insensitive PASSED    [ 78%]
tests/test_outbound.py::TestIsAudioFile::test_non_audio_extension PASSED [ 78%]
tests/test_outbound.py::TestReadAudioMetadata::test_reads_id3_title_and_performer PASSED [ 78%]
tests/test_outbound.py::TestReadAudioMetadata::test_missing_file_returns_nones PASSED [ 78%]
tests/test_outbound.py::TestReadAudioMetadata::test_garbage_file_returns_nones PASSED [ 78%]
tests/test_outbound.py::TestReadAudioMetadata::test_size_limit_boundary PASSED [ 78%]
tests/test_outbound.py::TestIsPdfFile::test_pdf_extension PASSED         [ 78%]
tests/test_outbound.py::TestIsPdfFile::test_case_insensitive PASSED      [ 78%]
tests/test_outbound.py::TestIsPdfFile::test_non_pdf_extension PASSED     [ 78%]
tests/test_outbound.py::TestAppendDiffToMarkdown::test_appends_diff_content PASSED [ 78%]
tests/test_outbound.py::TestAppendDiffToMarkdown::test_skips_empty_diff PASSED [ 78%]
tests/test_outbound.py::TestAppendDiffToMarkdown::test_skips_nonexistent_diff PASSED [ 78%]
tests/test_outbound.py::TestPrependCommitMessageToMarkdown::test_appends_full_multiline_message PASSED [ 78%]
tests/test_outbound.py::TestPrependCommitMessageToMarkdown::test_uses_fence_longer_than_commit_message_backticks PASSED [ 78%]
tests/test_outbound.py::TestRunOutboundAttachments::test_workflow_complete_pdf_sends_document_without_conversion PASSED [ 78%]
tests/test_outbound.py::TestRunOutboundAttachments::test_plan_pdf_with_unusable_original_name_uses_generated_filename[missing] PASSED [ 79%]
tests/test_outbound.py::TestRunOutboundAttachments::test_plan_pdf_with_unusable_original_name_uses_generated_filename[empty] PASSED [ 79%]
tests/test_outbound.py::TestRunOutboundAttachments::test_plan_pdf_with_unusable_original_name_uses_generated_filename[blank] PASSED [ 79%]
tests/test_outbound.py::TestRunOutboundAttachments::test_plan_pdf_with_unusable_original_name_uses_generated_filename[root] PASSED [ 79%]
tests/test_outbound.py::TestRunOutboundAttachments::test_plan_pdf_with_unusable_original_name_uses_generated_filename[dot] PASSED [ 79%]
tests/test_outbound.py::TestRunOutboundAttachments::test_plan_pdf_with_unusable_original_name_uses_generated_filename[control-character] PASSED [ 79%]
tests/test_outbound.py::TestRunOutboundAttachments::test_workflow_complete_image_sends_photo_not_document PASSED [ 79%]
tests/test_outbound.py::TestRunOutboundAttachments::test_workflow_complete_gif_sends_animation_not_photo PASSED [ 79%]
tests/test_outbound.py::TestRunOutboundAttachments::test_workflow_complete_sends_one_animation_for_each_media_pair PASSED [ 79%]
tests/test_outbound.py::TestRunOutboundAttachments::test_workflow_complete_video_sends_video_not_document PASSED [ 79%]
tests/test_outbound.py::TestRunOutboundAttachments::test_workflow_complete_mp3_sends_audio_with_metadata PASSED [ 79%]
tests/test_outbound.py::TestRunOutboundAttachments::test_audio_failure_falls_back_to_document PASSED [ 79%]
tests/test_outbound.py::TestRunOutboundAttachments::test_oversize_audio_sends_note_not_upload PASSED [ 79%]
tests/test_outbound.py::TestRunOutboundAttachments::test_selected_media_failure_falls_back_to_document PASSED [ 79%]
tests/test_outbound.py::TestRunOutboundAttachments::test_mixed_chat_diff_pdf_and_image_sends_expected_attachments PASSED [ 80%]
tests/test_outbound.py::TestRunOutboundAttachments::test_unembedded_diff_uses_humanized_document_filename PASSED [ 80%]
tests/test_outbound.py::TestRunOutboundAttachments::test_chat_pdf_embeds_full_commit_message_before_conversion[False] PASSED [ 80%]
tests/test_outbound.py::TestRunOutboundAttachments::test_chat_pdf_embeds_full_commit_message_before_conversion[True] PASSED [ 80%]
tests/test_outbound.py::TestRunOutboundAttachments::test_dry_run_lists_pdf_attachment_without_research_section PASSED [ 80%]
tests/test_outbound.py::TestTelegramSuppression::test_remote_bead_attention_row_matches_beads_telegram_rule PASSED [ 80%]
tests/test_outbound.py::TestTelegramSuppression::test_quiet_remote_bead_refresh_does_not_advance_activity_cursor PASSED [ 80%]
tests/test_outbound.py::TestTelegramSuppression::test_bead_rows_suppressed_with_real_resolver PASSED [ 80%]
tests/test_outbound.py::TestTelegramSuppression::test_toast_only_rule_still_allows_telegram PASSED [ 80%]
tests/test_outbound.py::TestTelegramSuppression::test_all_suppressed_leaves_cursor_unchanged PASSED [ 80%]
tests/test_outbound.py::TestTelegramSuppression::test_evaluation_error_retains_cursor PASSED [ 80%]
tests/test_outbound.py::TestTelegramSuppression::test_quiet_decision_receipt_is_also_suppressed PASSED [ 80%]
tests/test_outbound.py::TestTelegramSuppression::test_suppressed_rows_do_not_reach_sends_or_pending_writes PASSED [ 80%]
tests/test_outbound.py::TestPartialDeliveryRecord::test_missing_record_starts_at_zero PASSED [ 80%]
tests/test_outbound.py::TestPartialDeliveryRecord::test_round_trip_resumes_matching_notification PASSED [ 80%]
tests/test_outbound.py::TestPartialDeliveryRecord::test_record_for_other_notification_is_ignored PASSED [ 81%]
tests/test_outbound.py::TestPartialDeliveryRecord::test_resurfaced_generation_starts_over PASSED [ 81%]
tests/test_outbound.py::TestPartialDeliveryRecord::test_changed_text_starts_over PASSED [ 81%]
tests/test_outbound.py::TestPartialDeliveryRecord::test_malformed_record_starts_at_zero[garbage] PASSED [ 81%]
tests/test_outbound.py::TestPartialDeliveryRecord::test_malformed_record_starts_at_zero[list] PASSED [ 81%]
tests/test_outbound.py::TestPartialDeliveryRecord::test_malformed_record_starts_at_zero[future-version] PASSED [ 81%]
tests/test_outbound.py::TestPartialDeliveryRecord::test_malformed_record_starts_at_zero[empty] PASSED [ 81%]
tests/test_outbound.py::TestPartialDeliveryRecord::test_clear_removes_record_and_tolerates_absence PASSED [ 81%]
tests/test_outbound.py::TestRunOutboundPartialDelivery::test_partial_delivery_resumes_at_first_undelivered_chunk PASSED [ 81%]
tests/test_outbound.py::TestRunOutboundPartialDelivery::test_resume_failure_keeps_advancing_the_record PASSED [ 81%]
tests/test_outbound.py::TestRunOutboundPartialDelivery::test_first_chunk_failure_writes_no_record PASSED [ 81%]
tests/test_outbound.py::TestRunOutboundPartialDelivery::test_changed_text_is_sent_again_from_the_start PASSED [ 81%]
tests/test_outbound.py::TestRunOutboundPartialDelivery::test_stale_record_for_another_notification_is_cleared PASSED [ 81%]
tests/test_outbound.py::TestRunOutboundDegradedState::test_repeated_credential_failures_notify_once_without_tracebacks PASSED [ 81%]
tests/test_outbound.py::TestRunOutboundDegradedState::test_missing_chat_id_is_tracked_and_exits_zero PASSED [ 82%]
tests/test_outbound.py::TestRunOutboundDegradedState::test_wrong_setup_sends_nothing[group] PASSED [ 82%]
tests/test_outbound.py::TestRunOutboundDegradedState::test_wrong_setup_sends_nothing[token] PASSED [ 82%]
tests/test_outbound.py::TestRunOutboundDegradedState::test_unanswered_token_check_sends_nothing PASSED [ 82%]
tests/test_outbound.py::TestRunOutboundDegradedState::test_timeouts_log_no_traceback_and_recovery_settles_the_notice PASSED [ 82%]
tests/test_outbound.py::TestRunOutboundDegradedState::test_unexpected_failure_keeps_its_traceback PASSED [ 82%]
tests/test_outbound.py::TestRunOutboundDegradedState::test_own_degraded_notice_is_never_delivered PASSED [ 82%]
tests/test_pdf_convert.py::test_md_to_pdf_delegates_to_core_renderer PASSED [ 82%]
tests/test_pdf_convert.py::test_md_to_pdf_routes_launch_preview_to_dedicated_renderer PASSED [ 82%]
tests/test_pdf_convert.py::test_md_to_pdf_returns_none_for_non_markdown PASSED [ 82%]
tests/test_pdf_convert.py::test_md_to_pdf_returns_none_when_core_renderer_fails PASSED [ 82%]
tests/test_pending_actions.py::TestPendingActions::test_add_and_get PASSED [ 82%]
tests/test_pending_actions.py::TestPendingActions::test_get_missing PASSED [ 82%]
tests/test_pending_actions.py::TestPendingActions::test_remove_existing PASSED [ 82%]
tests/test_pending_actions.py::TestPendingActions::test_remove_missing PASSED [ 82%]
tests/test_pending_actions.py::TestPendingActions::test_list_all PASSED  [ 83%]
tests/test_pending_actions.py::TestPendingActions::test_cleanup_stale PASSED [ 83%]
tests/test_plan_decisions.py::test_sheet_rendering_order_glyphs_and_bookkeeping PASSED [ 83%]
tests/test_plan_decisions.py::test_memory_provenance_and_escaping PASSED [ 83%]
tests/test_plan_decisions.py::test_maximum_sheet_budget_and_degrade PASSED [ 83%]
tests/test_plan_decisions.py::test_keyboard_rows_primary_reset_and_token_bytes PASSED [ 83%]
tests/test_plan_decisions.py::test_repeated_set_is_idempotent_and_validated PASSED [ 83%]
tests/test_plan_decisions.py::test_edits_have_no_side_effects_and_persist_across_restart PASSED [ 83%]
tests/test_plan_decisions.py::test_submit_merges_identical_vectors_and_revision_metadata PASSED [ 83%]
tests/test_plan_decisions.py::test_stale_callback_and_refresh PASSED     [ 83%]
tests/test_plan_decisions.py::test_feedback_carries_provisional_vector_and_revision PASSED [ 83%]
tests/test_plan_decisions.py::test_unreplied_text_with_multiple_prompts_does_not_launch PASSED [ 83%]
tests/test_plan_decisions.py::test_settle_receipt_and_launch_failed_text PASSED [ 83%]
tests/test_plan_decisions.py::test_quiet_receipt_filter_and_delivery PASSED [ 83%]
tests/test_plan_decisions.py::test_pdf_preprocessing_and_cleanup PASSED  [ 84%]
tests/test_plan_decisions.py::test_launch_passes_typed_origin PASSED     [ 84%]
tests/test_plan_decisions.py::test_missing_facade_and_generic_compatibility PASSED [ 84%]
tests/test_plan_decisions.py::test_approve_commit_reject_feedback_epic_vectors PASSED [ 84%]
tests/test_plan_decisions.py::test_refresh_recovers_stale_and_retryable PASSED [ 84%]
tests/test_plan_decisions.py::test_receipt_truthful_verdicts_and_surfaces PASSED [ 84%]
tests/test_plan_decisions.py::test_keyboard_layout_style_and_replay PASSED [ 84%]
tests/test_plan_decisions.py::test_sheet_budget_degrade_and_escapes PASSED [ 84%]
tests/test_plan_decisions.py::test_pdf_accepted_pending_and_callouts PASSED [ 84%]
tests/test_plan_decisions.py::test_receipt_headers_single_attribution_all_surfaces PASSED [ 84%]
tests/test_plan_decisions.py::test_submit_reject_approve_only_commit_only PASSED [ 84%]
tests/test_plan_decisions.py::test_deferred_stale_error_restores_refresh_and_keeps_draft PASSED [ 84%]
tests/test_plan_decisions.py::test_recorded_error_reports_message_and_stays_retryable PASSED [ 84%]
tests/test_plan_decisions.py::test_missing_proc_grace_interval_and_durable_retry PASSED [ 84%]
tests/test_plan_decisions.py::test_native_telegram_settlement_edits_once PASSED [ 84%]
tests/test_plan_decisions.py::test_external_settlement_surfaces_and_feedback_null_source PASSED [ 85%]
tests/test_plan_decisions.py::test_launch_failure_claim_only_for_recorded_coder_failure PASSED [ 85%]
tests/test_plan_decisions.py::test_open_choice_hides_copy_buttons_until_it_closes PASSED [ 85%]
tests/test_plan_decisions.py::test_keyboard_exact_rows_tokens_and_style PASSED [ 85%]
tests/test_plan_decisions.py::test_sheet_three_degradations_only PASSED  [ 85%]
tests/test_plan_decisions.py::test_pdf_accepted_values_callouts_and_cleanup PASSED [ 85%]
tests/test_plan_decisions.py::test_epic_primary_action_and_verdict PASSED [ 85%]
tests/test_question_cleanup.py::test_open_question_keeps_its_buttons_and_accepts_a_tap PASSED [ 85%]
tests/test_question_cleanup.py::test_external_resolution_dismisses_once[bundle files] PASSED [ 85%]
tests/test_question_cleanup.py::test_external_resolution_dismisses_once[shared store] PASSED [ 85%]
tests/test_question_cleanup.py::test_custom_keeps_only_copy_buttons_until_the_group_reply PASSED [ 85%]
tests/test_question_cleanup.py::test_custom_only_offers_copies_for_the_current_question PASSED [ 85%]
tests/test_question_cleanup.py::test_custom_without_eligible_copies_clears_keyboard PASSED [ 85%]
tests/test_question_cleanup.py::test_failed_reply_box_keeps_all_buttons PASSED [ 85%]
tests/test_question_flow.py::test_single_select_completes_single_question PASSED [ 86%]
tests/test_question_flow.py::test_multi_select_toggles_then_advances_and_completes PASSED [ 86%]
tests/test_question_flow.py::test_save_load_clear_progress_roundtrip PASSED [ 86%]
tests/test_question_flow.py::test_load_progress_initializes_from_request PASSED [ 86%]
tests/test_question_flow.py::test_load_question_request PASSED           [ 86%]
tests/test_question_flow.py::test_neutral_question_paths_project_payload_and_response PASSED [ 86%]
tests/test_question_flow.py::test_question_settlement[request.json-response.json] PASSED [ 86%]
tests/test_question_flow.py::test_question_settlement[question_request.json-question_response.json] PASSED [ 86%]
tests/test_rate_limit.py::TestRateLimit::test_allows_under_limit PASSED  [ 86%]
tests/test_rate_limit.py::TestRateLimit::test_blocks_over_limit PASSED   [ 86%]
tests/test_rate_limit.py::TestRateLimit::test_wait_time_zero_when_under_limit PASSED [ 86%]
tests/test_rate_limit.py::TestRateLimit::test_wait_time_positive_when_over_limit PASSED [ 86%]
tests/test_rate_limit.py::TestRateLimit::test_old_timestamps_pruned PASSED [ 86%]
tests/test_rate_limit.py::TestRateLimit::test_custom_config_via_env PASSED [ 86%]
tests/test_rate_limit.py::TestRateLimit::test_group_allows_eighteen_messages_a_minute PASSED [ 86%]
tests/test_rate_limit.py::TestRateLimit::test_env_wins_in_a_group PASSED [ 87%]
tests/test_rate_limit.py::TestRateLimit::test_broken_group_uses_the_stricter_limit PASSED [ 87%]
tests/test_receiver.py::TestReceiverIdentity::test_identity_includes_chat_id PASSED [ 87%]
tests/test_receiver.py::TestReceiverIdentity::test_identity_falls_back_when_chat_id_unresolvable PASSED [ 87%]
tests/test_receiver.py::TestEnsureReceiverRunning::test_service_host_owned_receiver_skips_legacy_submit PASSED [ 87%]
tests/test_receiver.py::TestEnsureReceiverRunning::test_service_config_error_preserves_legacy_rearm PASSED [ 87%]
tests/test_receiver.py::TestEnsureReceiverRunning::test_submits_a_deterministic_request PASSED [ 87%]
tests/test_receiver.py::TestEnsureReceiverRunning::test_two_calls_carry_the_same_fingerprint_and_concurrency_key PASSED [ 87%]
tests/test_receiver.py::TestEnsureReceiverRunning::test_recent_launch_failure_notifies_once_and_suppresses_rearm PASSED [ 87%]
tests/test_receiver.py::TestEnsureReceiverRunning::test_absent_or_healthy_newest_row_rearms[None] PASSED [ 87%]
tests/test_receiver.py::TestEnsureReceiverRunning::test_absent_or_healthy_newest_row_rearms[row1] PASSED [ 87%]
tests/test_receiver.py::TestEnsureReceiverRunning::test_absent_or_healthy_newest_row_rearms[row2] PASSED [ 87%]
tests/test_receiver.py::TestEnsureReceiverRunning::test_absent_or_healthy_newest_row_rearms[row3] PASSED [ 87%]
tests/test_receiver.py::TestEnsureReceiverRunning::test_old_launch_failure_rearms_after_backoff PASSED [ 87%]
tests/test_receiver.py::TestReceiverLaunchFailureNotifications::test_recent_launch_failure_creates_real_notification_during_backoff PASSED [ 88%]
tests/test_receiver.py::TestReceiverLaunchFailureNotifications::test_existing_notification_blocks_repeated_ticks_even_when_dismissed[False] PASSED [ 88%]
tests/test_receiver.py::TestReceiverLaunchFailureNotifications::test_existing_notification_blocks_repeated_ticks_even_when_dismissed[True] PASSED [ 88%]
tests/test_receiver.py::TestReceiverLaunchFailureNotifications::test_expired_launch_failure_notifies_and_rearms_with_real_store PASSED [ 88%]
tests/test_receiver.py::TestReceiverLaunchFailureNotifications::test_stale_empty_snapshot_race_plus_ones_existing_notification PASSED [ 88%]
tests/test_receiver.py::TestSingleOwnerReplay::test_second_ensure_call_replays_the_first PASSED [ 88%]
tests/test_receiver.py::TestSingleOwnerReplay::test_ensure_after_termination_launches_a_fresh_receiver PASSED [ 88%]
tests/test_receiver_degraded.py::test_credential_outage_across_restarts_notifies_once_and_keeps_exit_75 PASSED [ 88%]
tests/test_receiver_degraded.py::test_credential_recovery_logs_once_and_settles PASSED [ 88%]
tests/test_receiver_degraded.py::test_poll_timeouts_log_no_traceback_and_recover_on_the_next_poll PASSED [ 88%]
tests/test_receiver_degraded.py::test_poll_outage_past_grace_raises_one_notice_and_settles PASSED [ 88%]
tests/test_receiver_degraded.py::test_successful_token_lookup_does_not_clear_network_degraded PASSED [ 88%]
tests/test_receiver_degraded.py::test_unexpected_poll_failure_keeps_its_traceback PASSED [ 88%]
tests/test_receiver_degraded.py::test_transient_housekeeping_failure_is_one_line_and_not_a_state PASSED [ 88%]
tests/test_receiver_degraded.py::test_wrong_setup_never_polls_and_notifies_once_across_restarts[error0-group_invalid] PASSED [ 89%]
tests/test_receiver_degraded.py::test_wrong_setup_never_polls_and_notifies_once_across_restarts[error1-bot_mismatch] PASSED [ 89%]
tests/test_receiver_degraded.py::test_unanswered_token_check_waits_instead_of_polling PASSED [ 89%]
tests/test_receiver_degraded.py::test_short_lived_runs_check_the_token_before_anything_else[_run_once] PASSED [ 89%]
tests/test_receiver_degraded.py::test_short_lived_runs_check_the_token_before_anything_else[_run_chop_tick] PASSED [ 89%]
tests/test_receiver_exits.py::test_disabled_receiver_exits_zero_without_touching_credentials PASSED [ 89%]
tests/test_receiver_exits.py::test_missing_bot_token_exits_retryable_tempfail PASSED [ 89%]
tests/test_receiver_exits.py::test_missing_chat_id_keeps_config_exit_code PASSED [ 89%]
tests/test_receiver_runtime.py::test_unchanged_tree_keeps_the_same_generation PASSED [ 89%]
tests/test_receiver_runtime.py::test_host_plugin_and_native_changes_each_new_generation PASSED [ 89%]
tests/test_receiver_runtime.py::test_added_and_removed_runtime_files_change_generation PASSED [ 89%]
tests/test_receiver_runtime.py::test_executable_replacement_changes_generation PASSED [ 89%]
tests/test_receiver_runtime.py::test_cache_churn_does_not_change_generation PASSED [ 89%]
tests/test_receiver_runtime.py::test_wait_for_settled_skips_transient_scan_errors PASSED [ 89%]
tests/test_receiver_runtime.py::test_wait_for_settled_requires_two_matching_observations PASSED [ 89%]
tests/test_receiver_runtime.py::test_missing_runtime_file_is_a_generation_change PASSED [ 90%]
tests/test_receiver_runtime.py::test_missing_package_root_fails_the_scan PASSED [ 90%]
tests/test_receiver_runtime.py::test_wait_for_settled_times_out_after_permanent_scan_error PASSED [ 90%]
tests/test_receiver_runtime.py::test_wait_for_settled_times_out_when_generations_alternate PASSED [ 90%]
tests/test_receiver_runtime.py::test_wait_for_settled_error_resets_matching_observation PASSED [ 90%]
tests/test_release_dependency_floor.py::test_floor_check_caller_triggers_and_never_skips PASSED [ 90%]
tests/test_service_config.py::test_package_declares_sase_config_entry_point PASSED [ 90%]
tests/test_service_config.py::test_default_config_declares_disabled_service_receiver PASSED [ 90%]
tests/test_show_entities.py::test_forced_tribe_is_casefolded_and_bypasses_other_lookups PASSED [ 90%]
tests/test_show_entities.py::test_invalid_forced_tribe_raises_friendly_domain_error PASSED [ 90%]
tests/test_show_entities.py::test_exact_agent_wins_and_detects_also_a_tribe PASSED [ 90%]
tests/test_show_entities.py::test_exact_entry_fallback_resolves_clan_and_session_members_as_agents PASSED [ 90%]
tests/test_show_entities.py::test_clan_then_session_precedence PASSED    [ 90%]
tests/test_show_entities.py::test_bare_known_tribe_resolves_after_group_lookups PASSED [ 90%]
tests/test_show_entities.py::test_not_found_suggestions_cover_each_kind_and_are_limited PASSED [ 91%]
tests/test_show_entities.py::test_kinship_index_counts_unique_members_and_progress PASSED [ 91%]
tests/test_show_entities.py::test_clan_attribute_wiring_uses_member_metadata PASSED [ 91%]
tests/test_show_entities.py::test_default_agent_session_lookup_delegates_to_installed_sase PASSED [ 91%]
tests/test_show_entities.py::test_default_agent_session_lookup_raises_instead_of_silently_disabling PASSED [ 91%]
tests/test_show_entities.py::test_legacy_agent_family_entry_still_indexes_and_suggests PASSED [ 91%]
tests/test_show_format.py::test_detail_rows_prefers_patch_name_and_labels_patch PASSED [ 91%]
tests/test_show_format.py::test_detail_rows_accepts_legacy_changespec_name PASSED [ 91%]
tests/test_show_format.py::test_agent_view_escapes_html_and_includes_kinship_rows_and_jumps PASSED [ 91%]
tests/test_show_format.py::test_agent_view_renders_structured_outputs_inline PASSED [ 91%]
tests/test_show_format.py::test_clan_view_formats_summary_rollup_archived_member_and_complete_fork PASSED [ 91%]
tests/test_show_format.py::test_incomplete_large_clan_omits_fork_and_chunks_with_explicit_truncation PASSED [ 91%]
tests/test_show_format.py::test_session_view_marks_active_member_and_shows_activity_prompt_and_outcome PASSED [ 91%]
tests/test_show_format.py::test_tribe_view_groups_clans_sessions_and_standalone_agents PASSED [ 91%]
tests/test_show_format.py::test_index_and_not_found_views_produce_mobile_open_specs PASSED [ 91%]
tests/test_show_format.py::test_index_caps_buttons_and_states_the_truncation PASSED [ 92%]
tests/test_snooze_resurface_e2e.py::test_snoozed_before_first_delivery_is_delivered_once_after_resurfacing PASSED [ 92%]
tests/test_snooze_resurface_e2e.py::test_previously_delivered_row_crosses_the_migrated_cursor_once PASSED [ 92%]
tests/test_snooze_resurface_e2e.py::test_dismissed_and_unmuted_snoozes_never_produce_a_new_generation PASSED [ 92%]
tests/test_snooze_resurface_e2e.py::test_simultaneous_resurface_events_are_each_delivered_oldest_first PASSED [ 92%]
tests/test_telegram_client.py::TestSplitMessage::test_short_message_one_chunk PASSED [ 92%]
tests/test_telegram_client.py::TestSplitMessage::test_splits_on_newline PASSED [ 92%]
tests/test_telegram_client.py::TestSplitMessage::test_splits_on_space_when_no_newline PASSED [ 92%]
tests/test_telegram_client.py::TestSplitMessage::test_hard_split_when_no_break_point PASSED [ 92%]
tests/test_telegram_client.py::TestSplitMessage::test_respects_custom_limit PASSED [ 92%]
tests/test_telegram_client.py::TestSplitMessage::test_strips_leading_newlines_after_split PASSED [ 92%]
tests/test_telegram_client.py::TestWithRetry::test_retries_on_retry_after PASSED [ 92%]
tests/test_telegram_client.py::TestWithRetry::test_retries_on_timed_out PASSED [ 92%]
tests/test_telegram_client.py::TestWithRetry::test_retries_on_network_error PASSED [ 92%]
tests/test_telegram_client.py::TestWithRetry::test_does_not_retry_on_bad_request PASSED [ 93%]
tests/test_telegram_client.py::TestWithRetry::test_gives_up_after_max_retries PASSED [ 93%]
tests/test_telegram_client.py::TestWithRetry::test_retry_after_propagates_when_max_exceeded PASSED [ 93%]
tests/test_telegram_client.py::TestSendMessage::test_single_chunk_passes_all_kwargs PASSED [ 93%]
tests/test_telegram_client.py::TestSendMessage::test_long_message_splits_and_attaches_markup_only_to_last PASSED [ 93%]
tests/test_telegram_client.py::TestSendMessage::test_parse_mode_fallback_on_failure PASSED [ 93%]
tests/test_telegram_client.py::TestSendMessage::test_no_fallback_when_parse_mode_unset PASSED [ 93%]
tests/test_telegram_client.py::TestEntityParseFallback::test_entity_parse_errors_are_recognized[Can't parse entities: can't find end of the entity starting at byte offset 6] PASSED [ 93%]
tests/test_telegram_client.py::TestEntityParseFallback::test_entity_parse_errors_are_recognized[Can't parse entities: character '.' is reserved and must be escaped with the preceding '\\\\'] PASSED [ 93%]
tests/test_telegram_client.py::TestEntityParseFallback::test_entity_parse_errors_are_recognized[Can't parse message text: unsupported start tag "x" at byte offset 0] PASSED [ 93%]
tests/test_telegram_client.py::TestEntityParseFallback::test_other_errors_are_not_parse_errors[chat-not-found] PASSED [ 93%]
tests/test_telegram_client.py::TestEntityParseFallback::test_other_errors_are_not_parse_errors[too-long] PASSED [ 93%]
tests/test_telegram_client.py::TestEntityParseFallback::test_other_errors_are_not_parse_errors[timed-out] PASSED [ 93%]
tests/test_telegram_client.py::TestEntityParseFallback::test_other_errors_are_not_parse_errors[bad-gateway] PASSED [ 93%]
tests/test_telegram_client.py::TestEntityParseFallback::test_other_errors_are_not_parse_errors[retry-after] PASSED [ 93%]
tests/test_telegram_client.py::TestEntityParseFallback::test_non_parse_bad_request_does_not_fall_back PASSED [ 94%]
tests/test_telegram_client.py::TestEntityParseFallback::test_timed_out_retries_without_falling_back PASSED [ 94%]
tests/test_telegram_client.py::TestEntityParseFallback::test_timed_out_exhaustion_raises_timed_out PASSED [ 94%]
tests/test_telegram_client.py::TestEntityParseFallback::test_errors_propagate_unchanged_without_fallback[bad-gateway] PASSED [ 94%]
tests/test_telegram_client.py::TestEntityParseFallback::test_errors_propagate_unchanged_without_fallback[retry-after] PASSED [ 94%]
tests/test_telegram_client.py::TestEntityParseFallback::test_errors_propagate_unchanged_without_fallback[forbidden] PASSED [ 94%]
tests/test_telegram_client.py::TestEntityParseFallback::test_errors_propagate_unchanged_without_fallback[invalid-token] PASSED [ 94%]
tests/test_telegram_client.py::TestEntityParseFallback::test_credential_error_propagates_without_send_or_retry PASSED [ 94%]
tests/test_telegram_client.py::TestEntityParseFallback::test_fallback_is_sticky_across_retries PASSED [ 94%]
tests/test_telegram_client.py::TestPerChunkRetry::test_failed_chunk_is_retried_alone PASSED [ 94%]
tests/test_telegram_client.py::TestPerChunkRetry::test_exhausted_chunk_costs_at_most_four_sends PASSED [ 94%]
tests/test_telegram_client.py::TestPerChunkRetry::test_first_chunk_failure_reports_zero_delivered PASSED [ 94%]
tests/test_telegram_client.py::TestPerChunkRetry::test_start_chunk_resumes_at_first_undelivered_chunk PASSED [ 94%]
tests/test_telegram_client.py::TestPerChunkRetry::test_resumed_failure_reports_absolute_delivered_count PASSED [ 94%]
tests/test_telegram_client.py::TestPerChunkRetry::test_out_of_range_start_chunk_is_rejected[-1] PASSED [ 95%]
tests/test_telegram_client.py::TestPerChunkRetry::test_out_of_range_start_chunk_is_rejected[3] PASSED [ 95%]
tests/test_telegram_client.py::TestPerChunkRetry::test_delivered_chunks_is_none_for_foreign_errors PASSED [ 95%]
tests/test_telegram_client.py::TestEditMessageTextFallback::test_non_parse_bad_request_does_not_fall_back PASSED [ 95%]
tests/test_telegram_client.py::TestEditMessageTextFallback::test_timed_out_retries_without_falling_back PASSED [ 95%]
tests/test_telegram_client.py::TestEditMessageTextFallback::test_credential_error_propagates_without_edit PASSED [ 95%]
tests/test_telegram_client.py::TestEditMessageTextFallback::test_not_modified_after_plain_fallback_returns_true PASSED [ 95%]
tests/test_telegram_client.py::TestSendDocument::test_delegates_to_bot PASSED [ 95%]
tests/test_telegram_client.py::TestSendDocument::test_delegates_filename_to_bot PASSED [ 95%]
tests/test_telegram_client.py::TestSendPhoto::test_delegates_to_bot PASSED [ 95%]
tests/test_telegram_client.py::TestSendAnimation::test_delegates_to_bot PASSED [ 95%]
tests/test_telegram_client.py::TestSendVideo::test_delegates_to_bot PASSED [ 95%]
tests/test_telegram_client.py::TestSendAudio::test_delegates_to_bot_with_metadata PASSED [ 95%]
tests/test_telegram_client.py::TestSendAudio::test_defaults_to_no_metadata PASSED [ 95%]
tests/test_telegram_client.py::TestGetUpdates::test_delegates_to_bot PASSED [ 95%]
tests/test_telegram_client.py::TestAnswerCallbackQuery::test_delegates_to_bot PASSED [ 96%]
tests/test_telegram_client.py::TestEditMessageReplyMarkup::test_delegates_to_bot PASSED [ 96%]
tests/test_telegram_client.py::TestEditMessageReplyMarkup::test_can_clear_markup PASSED [ 96%]
tests/test_telegram_client.py::TestEditMessageText::test_delegates_to_bot PASSED [ 96%]
tests/test_telegram_client.py::TestEditMessageText::test_parse_mode_fallback_on_failure PASSED [ 96%]
tests/test_telegram_client.py::TestEditMessageText::test_not_modified_returns_true_without_retry PASSED [ 96%]
tests/test_telegram_client.py::TestSetMyCommands::test_registers_bot_commands PASSED [ 96%]
tests/test_telegram_client.py::TestSetMyCommands::test_empty_list PASSED [ 96%]
tests/test_telegram_client.py::TestSetMyCommands::test_delete_clears_the_menu PASSED [ 96%]
tests/test_telegram_client.py::TestGetMe::test_returns_the_bot_after_a_transient_error PASSED [ 96%]
tests/test_telegram_client.py::TestSetMessageReaction::test_sets_one_emoji PASSED [ 96%]
tests/test_telegram_client.py::TestSetMessageReaction::test_is_never_retried[error0] PASSED [ 96%]
tests/test_telegram_client.py::TestSetMessageReaction::test_is_never_retried[error1] PASSED [ 96%]
tests/test_telegram_client.py::TestDownloadFile::test_downloads_to_destination PASSED [ 96%]
tests/test_token_check.py::test_without_a_group_nothing_is_checked PASSED [ 97%]
tests/test_token_check.py::test_good_token_is_remembered_without_its_secret PASSED [ 97%]
tests/test_token_check.py::test_wrong_token_names_both_bots_and_is_never_remembered PASSED [ 97%]
tests/test_token_check.py::test_unlisted_bot_is_refused PASSED           [ 97%]
tests/test_token_check.py::test_new_token_or_new_config_is_checked_again[token] PASSED [ 97%]
tests/test_token_check.py::test_new_token_or_new_config_is_checked_again[config] PASSED [ 97%]
tests/test_token_check.py::test_unusable_record_is_replaced[] PASSED     [ 97%]
tests/test_token_check.py::test_unusable_record_is_replaced[{] PASSED    [ 97%]
tests/test_token_check.py::test_unusable_record_is_replaced[[]] PASSED   [ 97%]
tests/test_token_check.py::test_unusable_record_is_replaced[{"version": 0}] PASSED [ 97%]
tests/test_token_check.py::test_unwritable_record_does_not_stop_a_good_token PASSED [ 97%]
tests/test_token_check.py::test_an_unfinished_check_is_not_a_pass[error0] PASSED [ 97%]
tests/test_token_check.py::test_an_unfinished_check_is_not_a_pass[error1] PASSED [ 97%]
tests/test_token_check.py::test_privacy_mode_warns_once_and_keeps_going PASSED [ 97%]
tests/test_token_check.py::test_failed_privacy_notice_does_not_stop_telegram PASSED [ 97%]
tests/test_token_check.py::test_privacy_notice_says_how_to_fix_it PASSED [ 98%]
tests/test_usage_command.py::test_command_routing_dispatches_usage PASSED [ 98%]
tests/test_usage_command.py::test_usage_registered_before_update PASSED  [ 98%]
tests/test_usage_command.py::test_usage_is_reserved PASSED               [ 98%]
tests/test_usage_command.py::test_macros_and_retired_alias_are_reserved PASSED [ 98%]
tests/test_usage_command.py::test_unknown_filter_suggests_configured PASSED [ 98%]
tests/test_usage_command.py::test_import_error_fallback PASSED           [ 98%]
tests/test_usage_command.py::test_refresh_started_writes_record PASSED   [ 98%]
tests/test_usage_command.py::test_refresh_not_started_writes_no_record PASSED [ 98%]
tests/test_usage_command.py::test_busy_and_duplicate_taps PASSED         [ 98%]
tests/test_usage_command.py::test_tick_delivers_settled_and_skips_live PASSED [ 98%]
tests/test_usage_command.py::test_tick_timeout_shows_latest_data PASSED  [ 98%]
tests/test_usage_command.py::test_tick_edit_failure_retains_record PASSED [ 98%]
tests/test_usage_command.py::test_tick_deletes_expired_and_malformed PASSED [ 98%]
tests/test_usage_command.py::test_unrelated_import_error_is_not_unsupported PASSED [ 99%]
tests/test_usage_command.py::test_refresh_started_overflow_writes_record_without_busy_send PASSED [ 99%]
tests/test_usage_command.py::test_refresh_tap_store_error_edits_unreadable PASSED [ 99%]
tests/test_usage_command.py::test_settled_tick_store_error_edits_unreadable_and_deletes PASSED [ 99%]
tests/test_usage_format.py::test_healthy_multi_provider_golden_shape PASSED [ 99%]
tests/test_usage_format.py::test_attention_dots_cover_every_level PASSED [ 99%]
tests/test_usage_format.py::test_headline_levels_and_pluralization PASSED [ 99%]
tests/test_usage_format.py::test_stale_provider_header PASSED            [ 99%]
tests/test_usage_format.py::test_reset_formatting_variants PASSED        [ 99%]
tests/test_usage_format.py::test_label_derivation PASSED                 [ 99%]
tests/test_usage_format.py::test_bar_edge_cases PASSED                   [ 99%]
tests/test_usage_format.py::test_no_window_status_rows PASSED            [ 99%]
tests/test_usage_format.py::test_html_escaping_of_hostile_labels PASSED  [ 99%]
tests/test_usage_format.py::test_windows_keep_vendor_order PASSED        [ 99%]
tests/test_usage_format.py::test_headline_names_zero_percent_tightest PASSED [100%]

=============================== warnings summary ===============================
.venv/lib/python3.14/site-packages/telegram/error.py:243: 8 warnings
tests/test_telegram_client.py: 14 warnings
  /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/sase/repos/linked/sase-telegram/.venv/lib/python3.14/site-packages/telegram/error.py:243: PTBDeprecationWarning: Deprecated since version v22.2: In a future major version attribute `retry_after` will be of type `datetime.timedelta`. You can opt-in early by setting `PTB_TIMEDELTA=true` or ``PTB_TIMEDELTA=1`` as an environment variable.
    return get_timedelta_value(  # type: ignore[return-value]

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
================= 1446 passed, 22 warnings in 75.04s (0:01:15) =================
succeeded  exit=0  duration=1095479ms
triage unavailable: git show cfb9d3bbfbb9c98f4f01945521ace95e19f5a0a5:tests/reproducible_flake_baseline.txt failed: fatal: path 'tests/reproducible_flake_baseline.txt' does not exist in 'cfb9d3bbfbb9c98f4f01945521ace95e19f5a0a5'

