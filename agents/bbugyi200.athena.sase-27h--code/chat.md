# Chat History - ace-run (sase-27h--code)

- **TIMESTAMP:** 2026-12-29 13:10:47 EST
- **MODEL:** agy/gemini-4-neon-xhigh
- **AGENT:** sase-27h--code

# Monitor handoff

This agent delegated the remaining work to a monitor turn.
Monitor ID: 31fymt3wva2s
Inspect with: sase monitor show 31fymt3wva2s
Monitor turn: sase-27h--mon
Directory: /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_17

Command:

```sh
sase tool run check
```

Reason:

Verify frozen-release dev version label changes with sase tool run check before completing sase-27h

Next action:

Inspect the sase tool run check result. If it passed (or if every failing item is KNOWN or FLAKY with no NEW/UNKNOWN failures from our changes — note that uncloned sase-bob symvision URI pragmas are pre-existing master-red/workspace items), finish bead sase-27h per plan:202612/dev_version_label_frozen_release.md: (1) run `sase bead return sase-27h -o done -s 'Dev version labels now count from the frozen release that master declares' -v 'On an updated dev checkout with tags fetched, run sase version -j. The sase display_version starts with the declared release (0.20.0 or newer). The TUI title matches.' -n 'The host commits this change after the turn ends'`, (2) run `sase bead close sase-27h --note "<summary of verification>"` (do NOT close sase-27g; SASE closes it automatically), and (3) submit /sase_final with a commit decision (bead_action: "close") for main: "fix(version): count dev labels from frozen release tags". If any NEW/UNKNOWN failure is ours, fix it, run `just fix`, and re-verify with `sase tool run check` (do NOT run `just check-full`).


## Prompt

%model:@small
#gh:gh_sase-org__sase
@plan:202612/dev_version_label_frozen_release.md

The above plan has been reviewed and approved. Implement it now.


## Response

Implemented the approved plan (`plan:202612/dev_version_label_frozen_release.md`) for bead `sase-27h` (fixing `sase-27g`) and staged `sase tool run check` via a verify monitor to complete final verification and close out the bead.

### Changes Made

- **[`_utils.py`](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_17/src/sase/version/_utils.py)** & **[`latest.py`](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_17/src/sase/plugins/latest.py)**: Moved `is_newer` (including its lazy `packaging` import) into `sase.version._utils` and re-exported it from `sase.plugins.latest`.
- **[`_sources.py`](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_17/src/sase/version/_sources.py)**: Split `[project].version` lookup into `_python_project_version` and added `python_source_version_from_toml` so file-based and git-based readers share the same logic.
- **[`_git.py`](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_17/src/sase/version/_git.py)**: Extracted `_resolve_release_tag`, `_declared_release_tag`, and `_commit_distance`. When probing a ref, if `[project].version` committed in root `pyproject.toml` at `<ref>` yields a valid `v<version>` tag newer than the nearest merged tag (or when no merged tag exists) and `git rev-list --count refs/tags/v<version>..<ref> --` returns a positive count, that local tag and distance are used; otherwise it silently falls back to the nearest merged tag (keeping distance `None` if counting from it fails).
- **[`diagnostics.md`](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_17/docs/reference/diagnostics.md)** & **[`release-train.md`](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_17/docs/contribute/release-train.md)**: Documented frozen-release tag precedence for `sase version` and noted in step 5 ("Copy back") when the dev version label moves to the new release.
- **[`test_version_git_release_tags.py`](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_17/tests/test_version_git_release_tags.py)** & **[`test_git_helpers.py`](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_17/tests/dev_update/test_git_helpers.py)**: Added real-git frozen-release test coverage (copy-back, `mode_switch.plan.compare_versions`, ref vs. working tree, release branch before/at tag, missing tag with same-named branch, newer merged tag, first frozen release with no merged tag, unusable/undecodable `pyproject.toml`) plus fake-runner unit tests for equal-version skip, candidate count timeout fallback, and failed merged-tag count (`+unknown`).

### Verification & Handoff

- **Targeted tests**: `.venv/bin/pytest tests/test_version_git_release_tags.py tests/test_version_inventory_*.py tests/dev_update tests/mode_switch tests/test_plugin_latest.py` — **369 passed**.
- **Live version check**: `.venv/bin/sase version -j` reported `display_version: "0.20.0+73.g095228b07.dirty"`, `git.tag: "v0.20.0"`, and `git.distance: 73`, matching `git rev-list --count v0.20.0..HEAD` (`73`).
- **Formatting & fast lint/docs gates**: `just fix`, `ruff check`, `mypy` (all 6 touched Python files), `just fmt-py-check`, `just fmt-docs-check`, `just docs-lint`, `just docs-check` (MkDocs strict build, 3311 URL checks, blog fixture check), `just _lint-shared-utilities`, `just _lint-eager-annotations`, and `just _lint-patch-stitch-terminology` all passed.
- **Full `sase tool run check`**: Staged verify monitor `31fymt3wva2s` (tool run `b8d1a5ed93a7593c6269f82b168f18be`) carrying the dirty working tree uncommitted via `/sase_final` (`omitted_submission_default: carry`) so the follow-up agent finishes `sase bead return sase-27h`, closes `sase-27h`, and submits the final commit declaration once `sase tool run check` completes.
