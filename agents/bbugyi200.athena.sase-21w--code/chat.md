# Chat History - ace-run (sase-21w--code)

- **TIMESTAMP:** 2026-12-21 09:10:56 EST
- **MODEL:** muse/muse-spark-1.3-contributor
- **AGENT:** sase-21w--code

# Monitor handoff

This agent delegated the remaining work to a monitor turn.
Monitor ID: r435a44g4a0c
Inspect with: sase monitor show r435a44g4a0c
Monitor turn: sase-21w--mon
Directory: /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18

Command:

```sh
just rust-install
```

Reason:

Rebuild sase_core_rs with readopted decision

Next action:

Run focused Python tests for readopted monitor, then just check.


## Prompt

%model:@medium
#gh:gh_sase-org__sase
@plan:202612/readopted_monitor_waits.md

The above plan has been reviewed and approved. Implement it now.


## Response

Implemented the approved readopted-monitor plan in both repos, leaving verification to the staged rebuild follow-up.

Rust core (`sase-core`):
- New pure decision `crates/sase_core/src/staged_handoff/readopted_monitor.rs` with typed `ReadoptedMonitorRequestWire`/`DecisionWire`, reused stage validation and receipt authorization, canonical path checks, RFC3339 vs Unix chronology, raw terminal monitor checks, and response partial handling.
- Exported through `mod.rs` facade and bound as `evaluate_readopted_monitor_supersession` in `sase_core_py`, with `just fmt` clean and `cargo test -p sase_core readopted` (2 passed) plus `sase_core_py staged_handoff` (14 passed, including new round-trip).

Sase Python:
- Carried `finished_at` and raw monitor facts in `ArtifactCandidate` via `monitor_raw_facts_from_markers` and `finished_at_from_done`, handling flat and nested shapes.
- Shared adapter `src/sase/core/wait_dependency_resolution/_readopted.py` reads starter staged record, adopted receipt, and response through existing readers, pairs only plausible failed starters with local monitor children, and calls Rust; missing or malformed proof fails closed with fresh reads for late receipts.
- Session queries exclude only the proven starter in `_agent_session_members_after_shell_handoffs`, with pinned-root shortcut updated to suppress stale alerts.
- CLI classifier filters only the `AGENT_SESSION` aggregate, preserving original member outcomes and exact-turn, workflow, and clan semantics.
- Added `evaluate_readopted_monitor_supersession` to `src/sase/core/staged_handoff.py` and documented session vs exact-turn behavior under handoff recovery in `docs/reference/agents/agent-sessions.md`.
- New regression `tests/test_wait_dependency_readopted_monitor_supersession.py` covers release, failed root and non-root, disk and scan inputs, ready.json, late receipt refresh, blocked terminals, partial responses, and CLI session success with exact-turn failure.

The `just rust-install` monitor is staged, so this turn carries both dirty checkouts to its follow-up for rebuild and focused testing.
