# Chat History - ace-run (sase-20w.3--esc_7821f207)

- **TIMESTAMP:** 2026-12-19 12:21:54 EST
- **MODEL:** agy/gemini-4-neon-xhigh
- **AGENT:** sase-20w.3--esc_7821f207

## Prompt

%model:agy/gemini-4-neon-xhigh #gh:gh_sase-org__sase %id(esc_7821f207, session=sase-20w.3, bead=sase-20w.3) 
%macros_enabled:false
# Previous Continuation

This fork uses versioned continuation replay. Blocks are stable, parent-first projections of exact continuation nodes; any historical source without recoverable node provenance is represented as an opaque legacy boundary.

- **Projection version:** `1`
- **Ordered nodes:** `1`

## Continuation Block `block:v1:286c9a0b8052e0d1ba50ac4eb3fd5b18`

- **Node:** `agent-delta:20261219084412:9decbba812b4d1cf`
- **Kind:** `agent_delta`
- **Parents:** (none)
- **Content:** `local:continuation/records/agent_delta/agent-delta:20261219084412:9decbba812b4d1cf.json`

### User

**Protected user instruction.** Carry this request unless an explicit attributed update supersedes it.

%auto
#gh:gh_sase-org__sase
%id(3, clan=sase-20w, bead=sase-20w.3)
%model:@medium
%w(sase-20w.2, for_epic=false)
%w(bead=sase-20w.2)
Can you complete the work for bead sase-20w.3? The bead is already reserved for you and assigned to your agent
name: it was set to status=in_progress before you started reading this, either by the `sase bead work` launch
checkpoint or by the runtime promoting an ad-hoc wait-time claim. Do not set the status by hand. If the host
notice says the bead was already closed when this run started, the run is attached to the closed bead. Only the
host notice tells you that; if `sase bead read` shows a closed bead and no host notice said so, you copied the
wrong ID — re-copy `sase-20w.3` from this prompt before concluding anything. Check
whether the earlier work landed before redoing anything. Only when the host notice said the bead was already
closed and the work is genuinely unfinished, run `sase bead open sase-20w.3` first. Otherwise never run
`sase bead open` on your own bead: it demotes an `in_progress` bead back to `open`. To view a bead, run
`sase bead read sase-20w.3 -r "<why you need this bead>"`. Read its
description and design file with `sase bead read sase-20w.3 -r "Need the phase scope and design file"`, do the work, and close only this bead with
`sase bead close sase-20w.3 --note "<what you verified>"`. Honor the epic's DECISIONS shown by
`sase bead read`; they are final, and only memory notes they authorize may be edited. Before closing, run
`sase bead epic-symbols sase-20w.3`. If this phase still has `--epic-symbol` entries, resolve each symbol or
re-key the Justfile line to a still-open bead (the parent epic or a later phase). `sase bead close` refuses while
leftovers remain; they go stale the instant this phase closes and turn unrelated agents' `just check` red. Closing
an assigned phase bead is unaffected by the parent-close descendant guard. Do NOT close the parent epic or any ancestor plan bead. Any instruction in a phase
description or child plan to close an ancestor is preparation and evidence for that ancestor's land agent, not
authorization for a phase worker. Do not create beads yourself: record discovered follow-up work as a
`PROPOSED FOLLOW-UP:` entry via
`sase bead note sase-20w.3 'PROPOSED FOLLOW-UP: <one-line summary — detail>'`; the epic's land agent triages
these into task beads. A check failure that reproduces identically on the clean base tree does not keep this bead
open: record it as a `PROPOSED FOLLOW-UP:` entry (citing any task bead that already tracks it) and close anyway;
nothing relaunches a phase left open. Before planning, check the phase's notes: if an earlier agent already
worked this phase and left it open with recorded remaining work, that remainder did not fit one agent, so author
a child epic whose phases each fit one coding agent and whose land agent closes this phase instead of another
single-agent tale unless one coder can clearly finish everything left.

### Assistant

Bridge work for `sase-20w.3` is complete and committed through the final declaration, though the bead itself stays open.

What I built in `sase-bob` is host-aware startup reconciliation. The admission adapter now exposes the exact launch proc's reconciled status (`active`, `finished`, `missing`, `unavailable`) with a fake-backed equivalent, and harvest keeps a submitted launch `Queued` while its proc is active or inside the 60-second reserve-to-ack grace period. That means no hold, notification, acknowledgement, or retry during normal startup. Finished procs without proof, missing evidence past the grace period, invalid timestamps, and unreadable stores all take the safe hold path with one deduplicated alert, and exit zero alone never counts as proof. Proof wins over proc state in the same pass, the reservation stays sticky, a 30-minute fallback stops a stale active proc from hiding failure forever, and legacy gate-backed launches are untouched. Previously proven rows keep progressing through mapping even when the journal shows a legacy release, and stale `held / launch unproven` notes on launched rows get repaired to `Running`, `Needs you`, or `Queued`. Grant-backed `Running` notes age into `Checking` instead of renewing a false heartbeat. I also updated `docs/dispatch.md` with the timing and the two evidence kinds.

Verification stayed green: 159 focused tests passed across `test_harvest.py`, `test_grant_harvest.py`, and the new adapter test, including 8 new tests covering the 95-second startup, the ack gap, lost acks, late proof, stale procs, and stale-note repair. Ruff check and format are clean, and `just _lint-symvision` passes. Two failures reproduce identically on the clean base (`test_core_evaluator_holds_a_blocked_waiting_grant` and `test_research_harvest_grant_proof_and_declined_via_tick`), so I recorded both as `PROPOSED FOLLOW-UP` entries rather than treating them as blockers.

One honest caveat: I couldn't close the bead. `sase bead close` refuses because `origin/master`'s Justfile still carries `--epic-symbol "sase-20w.3(launch_proc_status)"`, and only landing can clear it. The working tree re-keys that row to the still-open parent epic `sase-20w` and adds the `launch_proc_status` URI pragma, so nothing goes stale. The land agent should drop the re-keyed row at landing, when the pragma stands alone, and then close `sase-20w.3`.

---

%macros_enabled:true
# New Query

 Continue stranded phase `sase-20w.3`: `sase-20w.3` ended with cause `kept`. Re-read `sase bead read sase-20w.3` (notes included), finish the phase, and close it with `sase bead close`. If it must stay open, arm a monitor or gate before ending.

## Response

Phase `sase-20w.3` (`bridge`) is complete, verified against source `sase` and `sase-core`, closed via `sase bead close sase-20w.3`, and declared for commit through `/sase_final`.

### What was fixed and completed in `sase-bob`

- **Strict typing & proc-status normalization** ([sase_api.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_28/sase/repos/linked/sase-bob/src/bob_sase/sase_api.py)): Replaced the failing `type: ignore[return-value]` in `SaseAdmission.launch_proc_status` and `FakeAdmission.launch_proc_status` with `_normalize_proc_status` so `mypy --strict` passes with zero errors across all 40 source files.
- **Startup reconciliation & stale-note repair** ([harvest.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_28/sase/repos/linked/sase-bob/src/bob_sase/harvest.py)):
  - `unavailable` proc status (older host or unreadable store) and invalid, non-positive, or future `reserved_at` timestamps now take the safe hold path immediately instead of waiting inside a grace window or staying `Queued` under an active proc.
  - `_rechecked_proof` now re-reads the reservation (`launched`), bead, and agent (including research mode and generation checks) and passes the refreshed `(request, lookup, bead)` into `_map_note` in the same pass.
  - Previously proven launches progress through `_map_note` even when the journal shows a legacy `released` reservation or admission is unreachable, writing `running` or `needs_you` directly without an intermediate spurious `queued` update, clearing stale `held / launch unproven` notes to `queued` without claiming liveness when worker status is still pending, and allowing `running` observations to age into Checking with no false heartbeat and without ever writing Bob's terminal `unknown` state.
- **Real-binding incident replay & edge-case tests** ([test_grant_harvest.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_28/sase/repos/linked/sase-bob/tests/test_grant_harvest.py), [test_harvest.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_28/sase/repos/linked/sase-bob/tests/test_harvest.py), [test_sase_api.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_28/sase/repos/linked/sase-bob/tests/test_sase_api.py)):
  - Added end-to-end approved-plan replay against actual host bindings (`SaseAdmission` + `sase_core_rs` journal + `sase.procs` proc store + `SaseHostCompletion`/`host_completion_verdict` with live subprocesses lacking `running.json`) covering the 95-second startup, ledger reopen between submission and proof and between proof and a failed note write, pending plan gate followed by a live coder successor, approved child epic with a live phase, and aging into Checking without false Review.
  - Added real-binding coverage for lost ack across reopen with one deduplicated alert and late proof, exit-0 proc without proof vs. proof arriving between reads, immediate safe holds on `unavailable` status and invalid timestamps, direct `running` / `needs_you` / pending-`queued` stale-note repairs, and the real `launch_proc_status` proc-store contract.

### Verification

- **Tested SHAs**: `sase` at `ea0dfb157f`, `sase-core` at `98356c9e` (descendant of `2ac03224` and CI pin `2e0a4fa2`, built into `sase-bob/.venv` via `SASE_PYTHON_PATH` + `SASE_RUST_CORE_PATH`, `sase-core-rs 0.46.12`).
- **`sase-bob`**:
  - `ruff check`, `ruff format --check`, and `mypy --strict` (40 files): clean.
  - `tests/test_grant_harvest.py`: 44/44 passed (including `test_core_evaluator_holds_a_blocked_waiting_grant`).
  - `sase tool run check` (`39b9ceae2e078b4c7d82270dc56fba33`): **90.17% coverage** (met the 90.0% gate), 1143 passed, 73 skipped, 8 clean-base failures — 7 `KNOWN` research-mode tests already tracked by `sase-20u`, plus 1 clean-base failure `tests/test_sase_api.py::test_a_draft_with_attachments_creates_one_note_with_manifest` introduced by `sase-20v.1.5` (`c315f98`), both recorded as `PROPOSED FOLLOW-UP` notes on `sase-20w.3`.
- **`sase`** (clean tree; no changes required):
  - `sase bead epic-symbols sase-20w.3`: none remaining (`--epic-symbol "sase-20w(launch_proc_status)"` in [Justfile](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_28/Justfile#L635) is keyed to parent epic `sase-20w` for `sase-20w.land` to drop at landing alongside the URI pragma in [approved_launch.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_28/src/sase/bead/approved_launch.py#L270)).
  - `just _lint-symvision` against linked `sase-bob`: clean.
  - Host tests (`test_approved_launch_api.py`, `test_host_completion.py`, `test_axe_chop_bead_task_triage_admission.py`, `test_task_launch.py`): 97/97 passed.

### Bead & finalizer status

- Updated `sase-20w.3` notes (retracted the obsolete `test_core_evaluator_holds_a_blocked_waiting_grant` note, linked `sase-20u`, and recorded the clean-base `c315f98` attachment-draft failure) and closed `sase-20w.3`.
- Submitted the `/sase_final` commit declaration for `sibling:sase-bob` (`repo-8d40558f07d1`).
