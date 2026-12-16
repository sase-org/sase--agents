# Chat History - ace-run (sase-1yx.2.1.3)

- **TIMESTAMP:** 2026-12-15 19:26:32 EST
- **MODEL:** claude/opus
- **AGENT:** sase-1yx.2.1.3

## Prompt

#gh:gh_sase-org__sase
%id(3, clan=sase-1yx.2.1, bead=sase-1yx.2.1.3)
%model:@medium
%auto
Can you complete the work for bead sase-1yx.2.1.3? The bead is already reserved for you and assigned to your agent
name: it was set to status=in_progress before you started reading this, either by the `sase bead work` launch
checkpoint or by the runtime promoting an ad-hoc wait-time claim. Do not set the status by hand. If the host
notice says the bead was already closed when this run started, the run is attached to the closed bead. Only the
host notice tells you that; if `sase bead read` shows a closed bead and no host notice said so, you copied the
wrong ID — re-copy `sase-1yx.2.1.3` from this prompt before concluding anything. Check
whether the earlier work landed before redoing anything. Only when the host notice said the bead was already
closed and the work is genuinely unfinished, run `sase bead open sase-1yx.2.1.3` first. Otherwise never run
`sase bead open` on your own bead: it demotes an `in_progress` bead back to `open`. To view a bead, run
`sase bead read sase-1yx.2.1.3 -r "<why you need this bead>"`. Read its
description and design file with `sase bead read sase-1yx.2.1.3 -r "Need the phase scope and design file"`, do the work, and close only this bead with
`sase bead close sase-1yx.2.1.3 --note "<what you verified>"`. Honor the epic's DECISIONS shown by
`sase bead read`; they are final, and only memory notes they authorize may be edited. Before closing, run
`sase bead epic-symbols sase-1yx.2.1.3`. If this phase still has `--epic-symbol` entries, resolve each symbol or
re-key the Justfile line to a still-open bead (the parent epic or a later phase). `sase bead close` refuses while
leftovers remain; they go stale the instant this phase closes and turn unrelated agents' `just check` red. Closing
an assigned phase bead is unaffected by the parent-close descendant guard. Do NOT close the parent epic or any ancestor plan bead. Any instruction in a phase
description or child plan to close an ancestor is preparation and evidence for that ancestor's land agent, not
authorization for a phase worker. Do not create beads yourself: record discovered follow-up work as a
`PROPOSED FOLLOW-UP:` entry via
`sase bead note sase-1yx.2.1.3 'PROPOSED FOLLOW-UP: <one-line summary — detail>'`; the epic's land agent triages
these into task beads. A check failure that reproduces identically on the clean base tree does not keep this bead
open: record it as a `PROPOSED FOLLOW-UP:` entry (citing any task bead that already tracks it) and close anyway;
nothing relaunches a phase left open. Before planning, check the phase's notes: if an earlier agent already
worked this phase and left it open with recorded remaining work, that remainder did not fit one agent, so author
a child epic whose phases each fit one coding agent and whose land agent closes this phase instead of another
single-agent tale unless one coder can clearly finish everything left.

## Response

No prior notes exist, so this is fresh work. Now I'll explore the gate-turn code.

I opened the linked sase-core repo and am reading the Rust gate-lifecycle policy, to decide whether this fix needs a sase-core change or stays in sase.

I'm writing the reproduction tests now: a turn-backed gate whose `cleanup` command exits 1, with and without a declared `branches.failed`.

Bug reproduced: reclaim reports `accepted_failed: 1` and launches nothing. Checking the direct CLI path the same way.

Both paths reproduce. Implementing the fix now, starting with the branch-declaration check and a revalidation hook on `settle_gate_turn`.

Now the policy helper and the settlement revalidation hook:

Now the core helper module:

Wiring it into reclaim (both `accepted_failed` and freshly recorded owner-lost failures), with a new `failed` counter:

Now the direct answer paths — `sase gate answer` (which ACE also uses) and the mobile action:

Moving the best-effort wrapper into `gate_turn/failed_branch.py` so the mobile path doesn't import from the CLI module:

Wired up. Running the new test module:

Now adding focused tests to the three files the plan names. Checking the `custom_gate_spec` fixture shape first:

Adding the reclaim-routing tests to `test_reclaim_dispositions.py`:

Now settlement-level tests in `test_settlement_followup.py`:

Adding the bundle-untouched contract test to `test_gate_execution_failure_outcomes.py`:

All 55 pass. Running the wider gate test suites for regressions:

636 passed. Checking the mobile action tests too:

A cross-surface conformance test is the cleanest way to cover the mobile path, so I'll add a failed-branch case alongside the existing shell-gate conformance test.

Passes. Confirming that this conformance test really covers the mobile hook by temporarily removing it:

The interactive `cp` alias blocked the restore; restoring the file with `\cp`:

Updating the `/sase_gate` skill source template (source only, no deploy, as the plan says):

Docs and skill source are updated. Now formatting, then the full `just check` through `sase tool run`:

The docs-contract lint failed: `notification-gates.md` is now 6,016 words against a 6,000 cap. Everything else passed. I'll tighten my additions so the page stays under budget.

The docs check passes. Re-running the format pass and the full `just check`:

The check run was killed by signal 15 after the docs build. Checking whether my outer timeout or something else stopped it:

The check was SIGTERM'd right as the scoped test stage started; the lint, docs, and validation stages had all passed. Re-running it with timing to see whether a sync budget is cutting it off:

`just check` passed (run `6e4a8ad7`, 13.6 min, every stage green). Confirming the scoped test lane picked up my new tests:

All 338 selected test files passed. The `core-floor-probe` JSON is an advisory that was already there before my change. Now the epic-symbol check and the bead notes:

Checking whether any memory note is now stale because of this change (I can't edit memory, only propose a correction):

No memory notes are affected. Closing the phase bead:

Bead closed. Finishing the turn through `/sase_final` so the work gets committed:

All 16 dirty paths are this turn's work. Submitting a commit declaration with `bead_action: close`:

Bead sase-1yx.2.1.3 is finished and closed. When a gate's accepted command fails and the gate declares `branches.failed`, the gate turn now settles as `failed` and launches that branch's follow-up exactly once. `just check` passed, and the commit lands after this turn ends.

**The bug:** I confirmed it before fixing anything. A gate declaring `branches.failed` whose command exits nonzero stayed `accepted_failed` and never launched a follow-up. That held both through reclaim and through `sase gate answer`.

**The fix:**
- **New helper:** the settle logic lives in `src/sase/gate_turn/failed_branch.py` and reuses `settle_gate_turn`, the path answered follow-ups already use.
- **Where it runs:** whichever comes first settles the gate:
  - the answering surface: `sase gate answer` (which ACE's answer procs use) or the mobile gate action;
  - the next reclaim pass, which also covers a process that crashed before settling and a dead owner that reclaim records as a failure.
- **Duplicate protection:** before settling, it re-checks under the gate's follow-up and acceptance locks. If another path already settled the gate, or a resume or different answer replaced the failure, nothing launches.
- **Unchanged behaviour:** gates without `branches.failed` still wait for a human to resume, restart, or cancel. The answering surface still reports the failure, and the gate keeps its single failure record and one failure notification.
- **No sase-core change:** the Rust lifecycle already reports `accepted_failed`, so no pin move was needed.
- **Timeout:** `branches.timeout` already launched on timeout. It now has a test.
- **Reclaim summary:** it has a new `failed` counter.

**Tests:** a new `tests/gate_turn/test_failed_branch.py` with 7 tests, plus additions to the three test files the plan named. A new cross-surface test covers CLI, ACE and mobile; it fails when the mobile hook is removed.

**Docs:** `docs/reference/automation/notification-gates.md` and the `/sase_gate` skill source now describe the failed branch. My first wording pushed that page 16 words over its 6,000-word limit, so I trimmed it. The skill was not deployed.

**Bead notes:** I recorded the repro, a hand-off note for the gate-kill-guard phase saying dev-f half b is fixed (with test names), and one proposed follow-up: redeploy the `sase_gate` skill once this epic lands.

**Residual race (in the hand-off note):** if a human starts a resume at the exact moment the failed branch is being taken, the resume command and the failed-branch follow-up can both run. A second follow-up still can't launch.
