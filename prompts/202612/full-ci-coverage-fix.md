- **AGENTS:**
  - [bbugyi200.athena.full-ci-coverage-fix](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.full-ci-coverage-fix/README.md)

#gh:gh_sase-org__sase %i(full-ci-coverage-fix) #commit Fix the SASE Full CI Python 3.12
merge failure with one small commit on master.

Problem: the scheduled Full CI run
https://github.com/sase-org/sase/actions/runs/50993684207 (head 449622735053) failed
only the job "full / test (3.12)", step "Merge shard reports", with "shard 3: coverage
database measured 30 file(s) outside src/sase". Every test passed.

Cause:
`tests/test_check_rebase_imports.py::test_subprocess_count_does_not_scale_with_loaded_modules`
builds a fake `sase` package (chain0 to chain29) in its tmp repo and imports it
in-process. Coverage runs with `source_pkgs = ["sase"]`, so it records those tmp files.
`tools/full_ci_shards` (added in 44d8f40fdc) refuses any measured file outside
`src/sase`. The failure is deterministic: running that test file with coverage locally
records the same 30 files.

Candidate fix, already tried with a temporary config: add `"*/pytest-of-*/**"` to `omit`
under `[tool.coverage.run]` in `pyproject.toml`. The stray count drops from 30 to 0 and
all 23 tests in the file pass. The fixtures in `tests/test_full_ci_shards.py` write
their own coverage config, so the pattern should not reach them; confirm that. Choose a
different fix if you find a better one.

Constraints:

- Keep the check in `tools/full_ci_shards` that refuses files outside `src/sase`. Do not
  weaken, skip or delete it, or the test above.
- Add a regression test that fails without the fix.
- First fetch origin/master and check that nobody has already fixed this. If it is
  fixed, report the commit and stop.
- Do not dispatch or rerun Full CI, and do not answer any gate.

Verify: run `tests/test_check_rebase_imports.py` with coverage and confirm that no
measured file is outside `src/sase`, run `tests/test_full_ci_shards.py`, then run the
checks that the lint_and_test memory note requires. Background is in the newest note on
bead sase-21t.3 and on epic bob-cli-125.1.
