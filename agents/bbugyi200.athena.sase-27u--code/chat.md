# Chat History - ace-run (sase-27u--code)

- **TIMESTAMP:** 2026-12-30 06:35:15 EST
- **MODEL:** agy/gemini-4-neon-xhigh
- **AGENT:** sase-27u--code

## Prompt

%queue(capacity=5)
%model:@small
#gh:gh_sase-org__sase
@plan:202612/queue_machine_limit_pair.md

The above plan has been reviewed and approved. Implement it now.


## Response

Implemented `plan:202612/queue_machine_limit_pair.md` (`bead:sase-27u`), verified it, recorded the bead return and verification note, and submitted the `/sase_final` commit declaration with `bead_action: "close"`.

### Summary of Changes

- **Queue lane model** ([_capacity_queue_lanes.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18/src/sase/core/runner_slots/_capacity_queue_lanes.py)): Added `limit: float | None = None` to `CapacityQueueLane`, populated with the positive finite `effective_limit` on the default lane (`label is None`) and `None` on explicit lanes or non-positive/non-finite limits so `AgentInfoPanel.update_state` redraws when the machine limit changes.
- **Agents header breakdown** ([_queue_lanes.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18/src/sase/ace/tui/widgets/_queue_lanes.py)): Added `_header_queue_lanes` to prepend `<N> c<C>` using `format_capacity_value(default_limit, minimum_decimal=False)` whenever default-capacity waiters exist and the machine limit is known, merging any explicit lane matching `<C>`, never styling it gold, and never pooling it into `c*`. Removed the unused `include_default` parameter from `append_queue_lanes` and updated its callers in [agent_load_indicator.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18/src/sase/ace/tui/widgets/agent_load_indicator.py) and [capacity_inspector_options.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18/src/sase/ace/tui/modals/capacity_inspector_options.py), keeping the cap chip tooltip and Capacity Inspector unchanged (`N default`).
- **Docs**: Updated [agents-tab-grouping.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18/docs/reference/tui/agents-tab-grouping.md) and [agent-row-glyphs.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18/docs/reference/tui/agent-row-glyphs.md).
- **Tests & Visual Snapshots**: Updated unit, row, parity, and visual snapshot tests in [test_capacity_queue_lanes.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18/tests/test_capacity_queue_lanes.py), [test_capacity_snapshot_parity.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18/tests/test_capacity_snapshot_parity.py), [test_queue_lanes.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18/tests/ace/tui/widgets/test_queue_lanes.py), [test_queue_lanes_row.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18/tests/ace/tui/test_queue_lanes_row.py), [test_ace_png_snapshots_agents.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18/tests/ace/tui/visual/test_ace_png_snapshots_agents.py), [test_ace_png_snapshots_agents_clans.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18/tests/ace/tui/visual/test_ace_png_snapshots_agents_clans.py), and [test_ace_png_snapshots_launch_context_bar.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18/tests/ace/tui/visual/test_ace_png_snapshots_launch_context_bar.py), and regenerated the 6 affected PNG goldens:
  - [agents_queued_clan_counts_120x40.png](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18/tests/ace/tui/visual/snapshots/png/agents_queued_clan_counts_120x40.png)
  - [agents_runner_slot_queue_window_120x40.png](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18/tests/ace/tui/visual/snapshots/png/agents_runner_slot_queue_window_120x40.png)
  - [agents_runner_slot_waits_120x40.png](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18/tests/ace/tui/visual/snapshots/png/agents_runner_slot_waits_120x40.png)
  - [agents_runner_slot_waits_by_status_120x40.png](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18/tests/ace/tui/visual/snapshots/png/agents_runner_slot_waits_by_status_120x40.png)
  - [launch_context_bar_queue_lanes_180x40.png](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18/tests/ace/tui/visual/snapshots/png/launch_context_bar_queue_lanes_180x40.png)
  - [launch_context_bar_queue_lanes_folded_120x40.png](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18/tests/ace/tui/visual/snapshots/png/launch_context_bar_queue_lanes_folded_120x40.png)

### Verification

- **Targeted tests**: All passed (`test_capacity_queue_lanes.py`: 14, `test_capacity_snapshot_parity.py`: 10, `test_queue_lanes.py`: 34, `test_queue_lanes_row.py`: 17, `test_capacity_inspector_render.py`: 14).
- **Visual snapshots**: Inspected all 6 updated PNGs (pixel diffs confined strictly to header status row `y=92..115`; capacity inspector goldens unchanged). `just fix-tui-screenshots --check` passed clean twice (`15/15 unchanged`, local TZ and `TZ=UTC`).
- **Full check (`sase tool run check`, run `a278f102108dda756af3b7650b6e8dd3`)**: All 21 formatting, lint, mypy, symvision, SASE validation, and docs stages passed. `test (scoped)` had 3 failures in `tests/test_bead/` (`test_an_agent_gets_no_reply`, `test_an_agent_the_persons_clone_has_not_heard_of_is_found[offered]`, `test_an_agent_is_not_offered_the_interrupt`), all caused by pre-existing `bead:sase-200` (`GIT_EDITOR=false` in the Antigravity environment breaking `git rebase --continue`); all 3 passed (`3 passed in 12.60s`) when re-run with `GIT_EDITOR=true`, and corroboration was added via `sase bead +1 sase-200`.
- **Live TUI check**: Captured a live Agents-tab screenshot against `sase agent load -j` (`occupied: 6/8`, 2 explicit `c5` waiters, 0 default-capacity waiters), which rendered `2 queued (2 c5)` next to `cap 6/8`. Because the live queue did not mix default and explicit waiters, mixed-queue rendering verification relies on the updated visual snapshots (also noted on `sase-27u`).
