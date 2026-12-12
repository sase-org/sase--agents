# Chat History - ace-run (sase-1xe.2)

- **TIMESTAMP:** 2026-12-12 13:35:22 EST
- **MODEL:** claude/opus
- **AGENT:** sase-1xe.2

## Prompt

%auto
#gh:gh_sase-org__sase
%id(2, clan=sase-1xe, bead=sase-1xe.2)
%model:@medium
%w(sase-1xe.1, for_epic=false)
%w(bead=sase-1xe.1)
Can you complete the work for bead sase-1xe.2? The bead is already reserved for you and assigned to your agent
name: it was set to status=in_progress before you started reading this, either by the `sase bead work` launch
checkpoint or by the runtime promoting an ad-hoc wait-time claim. Do not set the status by hand. If the host
notice says the bead was already closed when this run started, the run is attached to the closed bead. Only the
host notice tells you that; if `sase bead read` shows a closed bead and no host notice said so, you copied the
wrong ID — re-copy `sase-1xe.2` from this prompt before concluding anything. Check
whether the earlier work landed before redoing anything. Only when the host notice said the bead was already
closed and the work is genuinely unfinished, run `sase bead open sase-1xe.2` first. Otherwise never run
`sase bead open` on your own bead: it demotes an `in_progress` bead back to `open`. To view a bead, run
`sase bead read sase-1xe.2 -r "<why you need this bead>"`. Read its
description and design file with `sase bead read sase-1xe.2 -r "Need the phase scope and design file"`, do the work, and close only this bead with
`sase bead close sase-1xe.2 --note "<what you verified>"`. Honor the epic's DECISIONS shown by
`sase bead read`; they are final, and only memory notes they authorize may be edited. Before closing, run
`sase bead epic-symbols sase-1xe.2`. If this phase still has `--epic-symbol` entries, resolve each symbol or
re-key the Justfile line to a still-open bead (the parent epic or a later phase). `sase bead close` refuses while
leftovers remain; they go stale the instant this phase closes and turn unrelated agents' `just check` red. Closing
an assigned phase bead is unaffected by the parent-close descendant guard. Do NOT close the parent epic or any ancestor plan bead. Any instruction in a phase
description or child plan to close an ancestor is preparation and evidence for that ancestor's land agent, not
authorization for a phase worker. Do not create beads yourself: record discovered follow-up work as a
`PROPOSED FOLLOW-UP:` entry via
`sase bead note sase-1xe.2 'PROPOSED FOLLOW-UP: <one-line summary — detail>'`; the epic's land agent triages
these into task beads. A check failure that reproduces identically on the clean base tree does not keep this bead
open: record it as a `PROPOSED FOLLOW-UP:` entry (citing any task bead that already tracks it) and close anyway;
nothing relaunches a phase left open. Before planning, check the phase's notes: if an earlier agent already
worked this phase and left it open with recorded remaining work, that remainder did not fit one agent, so author
a child epic whose phases each fit one coding agent and whose land agent closes this phase instead of another
single-agent tale unless one coder can clearly finish everything left.

## Response

I've read the phase scope and the current install recipe. Next I'm checking how `maturin develop` lays out the extension, so I can stage the build and rename it into place.

Before changing anything I'll set up this workspace's venv and reproduce the defect with the current recipe. That run uses a throwaway venv and this workspace's own sase-core checkout.

The venv is ready. Now I'll reproduce the real defect with the unmodified recipe: importers looping while it reinstalls into a throwaway venv.

The defect reproduces reliably: 228 SIGBUS exits across three reinstalls. Next I'll look at what a staged `maturin build` produces, and whether it leaves the checkout alone.

The staged build is byte-identical to the `develop` output and doesn't touch the checkout. Next I'm checking test-lane conventions and the rest of the prebuild code before writing the fix.

The tests fail on the unfixed recipe with the symptoms seen in the field (`-7`, missing module). Now the fix, starting with the shared stdlib-only swap helpers.

Everything passes. Now the docs and the Justfile-lint re-export list.

Lint, mypy, and symvision are clean. Now the full gate; a Justfile change escalates it to the whole suite, so this will take a while.

That failure is mine: my new helper polls with a fixed sleep, which this repo bans in tests. I'll replace the poll with a condition variable.

The full gate passed, including the escalated full suite. I'll take a last look at the final code and confirm the suite summary before closing out.

The implementation is final and no epic symbols remain. Now I'll record the resolution and follow-ups on the bead, then close the phase.

`just rust-dev-install` now swaps the rebuilt `sase_core_rs` extension in atomically, so a process importing it mid-install loads either the whole old or the whole new version. `sase-1xe.2` is closed, and `sase tool run check` passed, including the full test suite.

**The fix.** `rust-dev-install` and the source-build fallback in `rust-install` no longer run `maturin develop`. They use a new script, `tools/dev_install_sase_core_rs`, which builds to a staging directory and renames the finished extension into place. It shares the copy-and-rename code with the prebuilt-artifact path. A failed build leaves the old extension and freshness stamp untouched.

I tested with the real 66 MB extension in throwaway virtualenvs while six processes imported it in a loop:

| Case | Imports | Failures |
| --- | --- | --- |
| Old recipe, 3 installs | 4,048 | 228 SIGBUS crashes |
| New recipe, 6 installs | 8,005 | 0 |
| New recipe replacing a regular wheel | 18,633 | 0 |

The new regression tests failed on the old recipe with the same crashes and pass now. I did not touch your production uv-tool install, so the fix takes effect there at the next update that rebuilds the Rust extension.

**Remaining limitation.** If a process starts while `sase_core_rs` is installed as a regular wheel and hasn't imported it yet, it can still miss the module when the venv switches to the editable install.

Two other install paths still have the same problem. I recorded both as proposed follow-ups on the bead:
- **Cached-wheel installs:** this path in `rust-install` had 148 import errors in 1,483 imports during repeated reinstalls, with no crashes.
- **Editable installs of the core crate through uv:** these still crash importers, with 98 SIGBUS exits over three installs. `sase update` doesn't use this path on athena; I didn't check other machines.
