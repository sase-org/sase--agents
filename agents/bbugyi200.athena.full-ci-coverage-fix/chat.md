# Chat History - ace-run (full-ci-coverage-fix)

- **TIMESTAMP:** 2026-12-22 07:06:28 EST
- **MODEL:** codex/gpt-6.3-astra
- **AGENT:** full-ci-coverage-fix

## Prompt

#gh:gh_sase-org__sase
%i(full-ci-coverage-fix)
#commit
Fix the SASE Full CI Python 3.12 merge failure with one small commit on master.

Problem: the scheduled Full CI run https://github.com/sase-org/sase/actions/runs/50993684207 (head 449622735053) failed only the job "full / test (3.12)", step "Merge shard reports", with "shard 3: coverage database measured 30 file(s) outside src/sase". Every test passed.

Cause: `tests/test_check_rebase_imports.py::test_subprocess_count_does_not_scale_with_loaded_modules` builds a fake `sase` package (chain0 to chain29) in its tmp repo and imports it in-process. Coverage runs with `source_pkgs = ["sase"]`, so it records those tmp files. `tools/full_ci_shards` (added in 44d8f40fdc) refuses any measured file outside `src/sase`. The failure is deterministic: running that test file with coverage locally records the same 30 files.

Candidate fix, already tried with a temporary config: add `"*/pytest-of-*/**"` to `omit` under `[tool.coverage.run]` in `pyproject.toml`. The stray count drops from 30 to 0 and all 23 tests in the file pass. The fixtures in `tests/test_full_ci_shards.py` write their own coverage config, so the pattern should not reach them; confirm that. Choose a different fix if you find a better one.

Constraints:
- Keep the check in `tools/full_ci_shards` that refuses files outside `src/sase`. Do not weaken, skip or delete it, or the test above.
- Add a regression test that fails without the fix.
- First fetch origin/master and check that nobody has already fixed this. If it is fixed, report the commit and stop.
- Do not dispatch or rerun Full CI, and do not answer any gate.

Verify: run `tests/test_check_rebase_imports.py` with coverage and confirm that no measured file is outside `src/sase`, run `tests/test_full_ci_shards.py`, then run the checks that the lint_and_test memory note requires. Background is in the newest note on bead sase-21t.3 and on epic bob-cli-125.1.

## Response

I’ll fetch `origin/master` first and check for an existing fix. If the failure is still present, I’ll use the SASE memory and finalization skills to guide the checks and hand the change to the host for one commit.

`origin/master` is at `42156aee4c`, and the coverage configuration, import test, and shard check are unchanged since the failed run. I confirmed the shard fixtures use `--rcfile=/dev/null` for collection and write their own `pyproject.toml` for merging. I’m reproducing the leak locally before editing.

I reproduced all 30 stray files on Python 3.12.13 and 3.14.7. I’ll try setting coverage’s source to `src/sase`, which matches the shard command and also works with a custom pytest temp directory. I’ll compare the measured files before and after to check that the change keeps all real source files.

On Python 3.12, the new regression failed on `chain0.py` before the fix. Afterward, all 23 import tests and 65 shard tests passed under coverage. The unchanged shard validator rejected the old database and accepted the new one. All 6,846 files under `src/sase` had identical branch data across both runs.

The project’s test selector treats a `pyproject.toml` change as a reason to run the full local test suite during `just check`. I’ll use the SASE monitor skill for that longer verification. Full CI and the pending gate will stay untouched.

All 88 tests also passed together with two pytest workers on Python 3.14, with zero files measured outside `src/sase`. The SASE monitor skill classifies `check` as a short command, so I started it inline through `sase tool run check`. Formatting and Ruff have passed.

Mypy and the feature flag checks passed. The repository check is still running, with the local test suite scheduled after linting.

The Python script, test wait, shared utility, and terminology checks all passed. I rechecked the diff. Only `pyproject.toml` and `tests/test_full_ci_shards.py` have changed.

`just check` stopped at Symvision. It reports five missing references in the linked `sase-bob` checkout. I’ll use the SASE repository skill to check whether that checkout is current and verify the failure against the unmodified code before deciding what to do next.

Opening `sase-bob` supplied the missing checkout. Its current `main` contains all five references, and Symvision passed without any code changes. I’ll rerun `just check` with the checkout in place.

The rerun passed Symvision using the default settings, along with the remaining lint checks. It’s now past the point where the first run stopped.

SASE validation and committed-plan checks passed. The test selector confirmed that `just check` expanded to the full local suite. I’ll wait for its result.

The full local suite is 69% through, with 14 pytest workers running. The check hasn’t reported a final result yet.

The suite has reached 96%. I’ll check the final result and review the two-file diff once more before submitting the declaration.

`just check` finished with 68,950 passed, 21 skipped, and one timeout in a tool admission test. That test passed in 1.74 seconds on the unchanged tree, matching the flake tracked as `sase-1vw`. I’ll rerun the repository check to verify the full suite together.

All lint and validation stages passed again. The rerun includes all 6,331 test files selected by `just check`, with no changes to the test settings or source.

The rerun is at 62%. I’m waiting for the final pytest summary to confirm whether the timeout recurs under load.

`just check` passed on the unchanged tree, including the full local suite. I’ll check for any concurrent fix on `origin/master` and confirm the final declaration covers only the two intended files.

Fixed the coverage leak and submitted one commit declaration for `master`. The host finalizer accepted it.

Coverage now measures `src/sase` directly, avoiding reliance on pytest’s temporary directory naming. The merge guard and original import test remain unchanged.

- Regression test failed before the fix and passed afterward.
- Python 3.12 coverage recorded **0 stray files**, down from 30, with identical branch data for all 6,846 source files.
- All 23 import tests and 65 shard tests passed.
- `just check` passed on rerun after a known flaky test timed out once.

No Full CI run was dispatched or rerun, and no gate was answered.
