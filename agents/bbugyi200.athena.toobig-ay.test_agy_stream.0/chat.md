# Chat History - ace-run (toobig-ay.test_agy_stream.0)

- **TIMESTAMP:** 2026-12-01 23:07:19 EST
- **MODEL:** muse/muse-spark-1.3-contributor
- **AGENT:** toobig-ay.test_agy_stream.0

## Prompt

%auto
%id(test_agy_stream.0, clan=toobig-ay)
%model:@medium
%queue(capacity=5)
#gh:gh_sase-org__sase Can you help me split the `tests/llm_provider/test_agy_stream.py` file into multiple files? Use your best
%wait:toobig-ay.agy.0
judgment, but keep every resulting file at 500 lines of code or fewer.

Preserve behavior and the original module's public import path. A facade may re-export
public names, but never `_private` names. Never import a `_`-prefixed name across the
new modules. If more than one new module needs a helper, give it a public name inside an
already-private (`_`-prefixed) module; move a helper used by only one other module into
that module instead. Keep test monkeypatch targets working, or retarget the tests.

Before finishing, run `just _lint-symvision`, `just _lint-mypy`, and `just _lint-toobig`
individually. Fix every issue in a file the split touched, even if an earlier
`just check` stage is already red. Then run `sase tool run check`.

## Response

Done. The 932-line `test_agy_stream.py` is now a 114-line facade over three focused modules, each ≤500 lines.

- [test_agy_stream.py](/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/tests/llm_provider/test_agy_stream.py) (114 lines): facade re-exporting the 26 `test_*` functions plus the original module's public src/stdlib names via `__all__`; no `_private` names.
- [_agy_stream_event_tests.py](/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/tests/llm_provider/_agy_stream_event_tests.py) (425 lines): init/delta/tool-row/result-mapping/salvage/robustness tests.
- [_agy_stream_usage_tests.py](/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/tests/llm_provider/_agy_stream_usage_tests.py) (207 lines): step/result usage accounting, continuation accumulation, retry/usage-limit failure.
- [_agy_stream_provider_tests.py](/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/tests/llm_provider/_agy_stream_provider_tests.py) (349 lines): progress, normalization, version gating, argv, fixtures, live acceptance.
- [_agy_stream_helpers.py](/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/tests/llm_provider/_agy_stream_helpers.py) (134 lines): helpers renamed to public (`run_stream_lines`, `step_usage`, …) with backward-compatible `_` aliases; new modules import only public names.

Details: test bodies are byte-identical to the original (verified by diff); the `_split_multibyte` helper moved into the event module that solely uses it; each module carries its own local autouse `_agy_version` cache fixture; all monkeypatch string targets are unchanged. Split files are collected only through the facade in directory runs (no double-collection).

Verification: 26/26 tests pass, and `just _lint-symvision`, `just _lint-mypy`, `just _lint-toobig`, and `sase tool run check` all succeed (the single toobig note concerns a pre-existing untouched file).

Declared commit for the `test_agy_stream` split; host will commit after this turn.
