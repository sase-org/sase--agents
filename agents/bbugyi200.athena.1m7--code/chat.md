# Chat History - ace-run (1m7--code)

- **TIMESTAMP:** 2026-12-12 13:16:17 EST
- **MODEL:** claude/opus
- **AGENT:** 1m7--code

## Prompt

%model:@medium
#gh:gh_sase-org__sase @plan:202612/pytest_real_home_guard.md

The above plan has been reviewed and approved. Implement it now.


## Response

I'll start by reading the approved plan.

Next: start the venv check, open the two plugin repos, and look at callers of `sase_home()` that could interact.

The sandbox check should come before the account lookup, as the plan says, so a host with no passwd entry still works. I'll restructure for that.

Now a mutation check: without the guard, the reproductions must fail, writing only into the fake account.

`cp` is aliased to an interactive form, so that restore probably didn't happen. Checking.

Now I'll build a venv in each plugin checkout against this `sase` tree, reusing the core binding already built here.

Both pass, but telegram took 18 minutes. I need to know whether my change caused that.

The 18 minutes was a cold mypy run; the tests themselves took 51s both times. Now the docs.

Now the full check, with read-only inspection of the leaked live state alongside it.

The check's only failure is `test_committed_table_measured_count_has_not_drifted_too_far`, labelled KNOWN. I'll confirm that independently, and read the ledger helpers before touching live state.

Cleanup first. Each item's contents already matched the fake project, so move them into the rescue directory with a hard identity check on each.

`errors=0` on the first run after cleanup. Now confirm the reopened bead, remove the temporary plugin venvs, and close `sase-1xb`.

Tests can no longer reach the real `~/.sase`, and today's leaked `esc-republish` project is cleaned up. The first scheduled `agent_state_refresh` run after the cleanup reported `errors=0`. The host commits all three repos when this turn ends.

**The guard**
- `sase_home()` now raises while a test is running if it would return your real `~/.sase` or anything below it. The published test sandbox is exempt, and collection and normal `sase` use are unaffected.
- The one import-time bypass, `BGCMD_STATE_DIR`, is now a function.
- New tests reproduce today's leak (a probe file outside `tests/`) and the `--noconftest` form. With the guard removed, both fail.
- `docs/contribute/development.md` explains why a probe in `/tmp` gets no isolation.

**Plugins:** `sase-github` and `sase-telegram` each got one `SASE_HOME` fixture. Both pass against this tree with the guard active.

**Live cleanup**
- The leaked files are in `~/.sase/rescue/20261212-leaked-esc-republish/`, each checked before moving.
- The leaked ledger claim is removed, with a copy of the ledger kept there.
- The index rows are gone, and `esc-republish` no longer shows in `sase project list`.

**`just check` is red, but not from this change.** It ran the full suite: 64,917 tests passed and 1 failed, `test_committed_table_measured_count_has_not_drifted_too_far`. The repo now has 20% more test files than the table in `tests/shard_timings.json` was measured with. This change adds no test files, and another agent's run already hit the same failure.

A weekly job does refresh that table, but only by opening PRs, and five are sitting unmerged. **Merging PR #330 should turn the check green.** I added this to bead `sase-14r`, which had been closed.

I closed `sase-1xb` with verification notes. They record that the clearer error for a stale `sase_core_rs` was left out, as planned.

One small leak remains: the `sase-telegram` tests still append to your live `~/.sase/telegram/outbound_debug.log`, because that path doesn't go through `sase_home()`. I left it alone as outside the plan and did not file a bead.
