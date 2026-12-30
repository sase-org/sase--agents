# Chat History - ace-run (sase-27v--code)

- **TIMESTAMP:** 2026-12-30 05:29:58 EST
- **MODEL:** agy/gemini-4-neon-xhigh
- **AGENT:** sase-27v--code

# Monitor handoff

This agent delegated the remaining work to a monitor turn.
Monitor ID: hhmnhj17zf82
Inspect with: sase monitor show hhmnhj17zf82
Monitor turn: sase-27v--mon
Directory: /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10

Command:

```sh
just check
```

Reason:

Verify release_cut unlanded-change check before host completion


## Prompt

%queue(capacity=5)
%model:@small
#gh:gh_sase-org__sase
@plan:202612/release_cut_unlanded_changes.md

The above plan has been reviewed and approved. Implement it now.


## Response

I added the Git helpers in `tools/_release_cut_git.py`, wired `_unlanded_problems` into `build_candidate` in `tools/_release_cut_facts.py`, added the test cases to `tests/test_release_cut.py`, and updated `docs/contribute/release-train.md`. Next, I will run the release-cut test suites and check the helper against the real repository refs.
All targeted tests (`tests/test_release_cut.py` with 34 passing, `tests/test_release_cut_finish.py` with 13 passing), real-ref checks against `v0.20.0` and the release PR head, and all lint, formatting, symvision, validation, and docs checks passed. Next, I will record the bead return on `sase-27v`, prepare host completion, and hand `just check` to a verification monitor.
Implemented the approved plan (`plan:202612/release_cut_unlanded_changes.md`) for bead `sase-27v` (`sase-27o`).

### Changes

- **[_release_cut_git.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/tools/_release_cut_git.py#L181-L263):**
  - Added `Repo.own_files(commit)` using `git show --format= --name-only --no-renames --remerge-diff -z` with NUL splitting and `os.fsdecode` so exact filenames (including trailing spaces and both sides of renames) are preserved.
  - Extracted `Repo._pick_tree(onto, commit)` from `Repo.pick` and added `Repo.is_clean_pick(commit, parent, master, path)`, checking ancestry-verified `(cherry picked from commit <sha>)` hints first and falling back to `git rev-list --full-history --no-merges <parent>..<master> -- :(literal)<path>` with exact whole-tree comparison.
- **[_release_cut_facts.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/tools/_release_cut_facts.py#L179-L273):**
  - Wired `_unlanded_problems(repo, sha, master)` into `build_candidate` over `git rev-list --reverse --parents <master>..<sha>`.
  - Blocks merges with three or more parents (unverifiable by `--remerge-diff`), allows commits changing only `VERSION_FILES` (including clean two-parent merges), verifies one-parent non-version commits via `is_clean_pick`, and reports offending commits with short SHA, subject, non-version paths, and `--pick` guidance.
- **[test_release_cut.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/tests/test_release_cut.py#L338-L559):**
  - Added contract tests covering branch-only repairs (`plan`, `freeze`, and `tag` refusals), plain release PR heads, repairs on `master` (with and without cherry-pick footers), different string values with matching patch IDs, exact allowlist paths (`"CHANGELOG.md "`), clean picks with different patch IDs, spoofed/amended cherry-pick footers, and two-parent/three-parent merges.
- **[release-train.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/docs/contribute/release-train.md#L83-L88):**
  - Documented the unlanded-change and 3+-parent merge refusal rules under "What blocks a release".

### Verification & Completion

- Ran `.venv/bin/pytest tests/test_release_cut.py` (34 passed) and `.venv/bin/pytest tests/test_release_cut_finish.py` (13 passed).
- Verified `_unlanded_problems` returns `[]` against fetched `origin/master` for both the open release PR head (`c35debfe05`) and `v0.20.0` (`777a4833fd`), and ran `.venv/bin/python tools/release_cut plan` (reporting only the unrelated `uv.lock` / `CORE_LAG` blockers from `sase-274`).
- Ran `just fix`, ruff formatting/linting on `tools/`, `just _lint-symvision` (after refreshing stale linked `sase-bob` via `sase repo open`), `just docs-lint`, `just docs-check`, `just validate`, and `just validate-committed-plans` — all green.
- Recorded the `done` return on `sase-27v` referencing `plan:202612/release_cut_unlanded_changes.md`, prepared host completion (`file:explicit:7263546056ceba8cf6da8de5`, `bead_action: "close"`), and staged the verification monitor (`hhmnhj`, tool run `6ed6a674f2929bfa658fd795e239d467`) to run `just check` and finalize commit + bead closure on pass.
