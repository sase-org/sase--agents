# Chat History - ace-run (sase-1yx.2.1.6)

- **TIMESTAMP:** 2026-12-15 19:33:06 EST
- **MODEL:** claude/opus
- **AGENT:** sase-1yx.2.1.6

## Prompt

#gh:gh_sase-org__sase
%id(6, clan=sase-1yx.2.1, bead=sase-1yx.2.1.6)
%model:@small
%auto
Can you complete the work for bead sase-1yx.2.1.6? The bead is already reserved for you and assigned to your agent
name: it was set to status=in_progress before you started reading this, either by the `sase bead work` launch
checkpoint or by the runtime promoting an ad-hoc wait-time claim. Do not set the status by hand. If the host
notice says the bead was already closed when this run started, the run is attached to the closed bead. Only the
host notice tells you that; if `sase bead read` shows a closed bead and no host notice said so, you copied the
wrong ID — re-copy `sase-1yx.2.1.6` from this prompt before concluding anything. Check
whether the earlier work landed before redoing anything. Only when the host notice said the bead was already
closed and the work is genuinely unfinished, run `sase bead open sase-1yx.2.1.6` first. Otherwise never run
`sase bead open` on your own bead: it demotes an `in_progress` bead back to `open`. To view a bead, run
`sase bead read sase-1yx.2.1.6 -r "<why you need this bead>"`. Read its
description and design file with `sase bead read sase-1yx.2.1.6 -r "Need the phase scope and design file"`, do the work, and close only this bead with
`sase bead close sase-1yx.2.1.6 --note "<what you verified>"`. Honor the epic's DECISIONS shown by
`sase bead read`; they are final, and only memory notes they authorize may be edited. Before closing, run
`sase bead epic-symbols sase-1yx.2.1.6`. If this phase still has `--epic-symbol` entries, resolve each symbol or
re-key the Justfile line to a still-open bead (the parent epic or a later phase). `sase bead close` refuses while
leftovers remain; they go stale the instant this phase closes and turn unrelated agents' `just check` red. Closing
an assigned phase bead is unaffected by the parent-close descendant guard. Do NOT close the parent epic or any ancestor plan bead. Any instruction in a phase
description or child plan to close an ancestor is preparation and evidence for that ancestor's land agent, not
authorization for a phase worker. Do not create beads yourself: record discovered follow-up work as a
`PROPOSED FOLLOW-UP:` entry via
`sase bead note sase-1yx.2.1.6 'PROPOSED FOLLOW-UP: <one-line summary — detail>'`; the epic's land agent triages
these into task beads. A check failure that reproduces identically on the clean base tree does not keep this bead
open: record it as a `PROPOSED FOLLOW-UP:` entry (citing any task bead that already tracks it) and close anyway;
nothing relaunches a phase left open. Before planning, check the phase's notes: if an earlier agent already
worked this phase and left it open with recorded remaining work, that remainder did not fit one agent, so author
a child epic whose phases each fit one coding agent and whose land agent closes this phase instead of another
single-agent tale unless one coder can clearly finish everything left.

## Response

I'm reading the install planner (`tools/_sase_install_plan.py`) and its requirement model before I write the failing tests for git, URL, and path plugin sources.

I'm now checking `src/sase/mode_switch/plan.py`, which also calls `build_reinstall_set`, to see whether `sase update` rewrites plugin sources the same way.

I confirmed that `sase update` re-injects the receipt as-is, so it doesn't rewrite plugin sources. Next I'm checking how the plan UI renders the source and target of a kept `other` row.

Before writing the tests, I'm checking how the existing tests cover rendering and the post-install `allow_mixed` agreement check, so the new "other" target kind is covered in the same places:

Now the reproduction tests. They go in `tests/sase_install/test_plugin_policy.py`:

I need the project's venv and test procedure for this. Reading the lint/test memory note:

Now the dev-mode source policy itself:

That came out more convoluted than it needs to be. Simplifying:

Now the PyPI fallback in dev mode: an `other` source moving to PyPI must be `to-pypi` (consequential), not a silent `keep`/`upgrade`:

Next, the target description in the plan panel and the dev verify's `allow_mixed` check, both of which assumed a non-editable target is always PyPI:

Those diagnostics were already there; none come from my edits. Running the install suite:

All 186 install tests pass. Now covering the other two changes: a render/JSON test for the new `other` target, and a dev-verify test showing that a kept git plugin's mixed receipt agrees.

Now the dev-verify test, modeled on the existing mixed-mode PyPI one:

The verify test fails without the `allow_mixed` change, so it guards it. The render test failed though; let me look at why:

The panel caps its width at 100 and truncates the long tmp path. I'll pass `home=tmp_path` so the path shortens to `~/durable/sase-nvim`:

All 188 pass. Here's the rendered panel at the normal 80 columns:

The panel reads well. Next are the docs. First the docs-writing memory note, then I'll find pages that state the plugin source policy:

`INSTALL.md` is the only place that states the policy. I'll update its table row and add a short paragraph on the dev-mode source rule:

Checking nothing pins the old help text, then running the full set of affected tests plus ruff on the changed tools files:

Lint is clean. Reviewing the planner diff before the full check:

The diff looks right. Running the repo's `just check` through `sase tool run` (this can take a while on the shared host):

`sase tool run check` hit my 1-hour timeout. Before rerunning I'll check what stage it was stuck in:

My run (workspace 23) is still listed as running even though the wrapper was killed. Looking at its details:

The check is still running: `just check` has been alive for an hour and is in the test stage under heavy host load (load average ~28). Here's the top of its record, to see which stages finished:

Every lint and format stage passed; only the scoped test stage is still going. I'll wait on that run rather than start a second one:

The test stage finished: 66,322 passed and 2 failed. I'll rerun just those two on my tree and on the clean base tree (stashed) to see whether either comes from my change:

Both pass on rerun with the tree unchanged, which makes them flakes. Pulling their failure reasons from the run log so I can record them properly:

Ruff reports 14 `tools/` files that would be reformatted. Checking that none of them are mine:

The 14 files are identical on the clean base tree, so none are mine. Checking the exact CLI name for the mode-switch path so my note cites it correctly:

Recording the phase notes: the before/after repro evidence, the twin check, and the follow-ups.

Now the `DEV-CLOSE` note on the rails phase bead, as the plan asks:

The bead is closed. Now finishing the turn through `/sase_final`:

I've finished sase-1yx.2.1.6: `just install-dev` now keeps a plugin's git, URL or local-path source instead of rewriting it. I closed the bead, and the host commits the work after this turn ends. `just check` passed every lint and format stage. Its tests had 66,322 passes and 2 failures, both known flakes that pass when rerun.

**What was wrong:** in dev mode, a plugin installed from git, a URL or a non-editable local path was handled in one of two ways:
- If a checkout of it sat next to the sase checkout, the plan switched the plugin to that checkout.
- Otherwise it was rewritten to a plain PyPI requirement, while the plan still labelled the row "keep".

I wrote tests for a receipt holding all three kinds of plugin. Four failed before the fix and pass after it.

**What changed:**
- **Planner** (`tools/_sase_install_plan.py`): in dev mode these plugins now keep their source, shown as "kept source" in the plan.
- **Missing or temporary paths:** a local path that no longer exists, or that sits inside an agent's temporary workspace, can't be reinstalled from. It's replaced the same way an editable plugin would be, with a warning. That goes slightly beyond the plan's "never retarget", but keeping the path would just make the install fail.
- **Honest labels:** a plugin that does move from git, a URL or a path to PyPI is now labelled as a PyPI move, not "keep".
- **Unchanged:** `just install` (PyPI mode) and the existing rules for editable and missing plugins behave as before.
- **Supporting fixes:** the plan display shows the kept source. The check after install no longer fails when the result mixes kept sources with editable ones; a new test fails without that change. `INSTALL.md` and the `--keep-plugin-sources` help text describe the new rule.
- **`sase update`:** it already reinstalls plugins exactly as recorded, so it needed no change. `sase update --to dev` moves only plugins it knows a repository for into editable checkouts, which is that command's purpose.

**Notes recorded:**
- **`DEV-CLOSE: dev-e`** with the test names, on sase-1yx.2.
- **A proposed follow-up** on my bead: `--with git+https://…` for a plugin not already installed still turns into a plain PyPI requirement, in both install modes.
- **The two flakes**, cited against the beads that already track them: the admission timing test (`sase-1vw`) and the native wheel-swap test (`sase-1xu`).
