# Chat History - ace-run (1nu--plan)

- **TIMESTAMP:** 2026-12-17 13:00:19 EST
- **MODEL:** agy/gemini-4-neon-xhigh
- **AGENT:** 1nu--plan

**Plan:** /home/bryan/.sase/plans/202612/fix_stranded_agent_escalations.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/fix_stranded_agent_escalations.md`

> # Fix Stranded Agent Escalations
> ## Problem
> Stranded-work escalations fail immediately before invoking the model whenever the
> stranded bead is `in_progress` — which is the common case for stranded epic phases, epic
> land beads, and task beads.
> Observed production failure on an escalated epic phase (`bob-cli-109.6.1.3`):
> ```text
> RuntimeError: Failed to claim bead 'bob-cli-109.6.1.3' for agent 'escalation-8496cbbc-f125-4ba4-8fe6-0f4a8420ee84': bead 'bob-cli-109.6.1.3' is already in_progress and assigned to 'bob-cli-109.6.1.3'
> ```
> ### Root Cause

*See full plan file for details.*

## Prompt

#gh:gh_sase-org__sase Can you help me complete the work associated with the ^fix-stranded-agent task in
the ~/bob/sase.md file? Think this through thoroughly and create a plan using your `/sase_plan` skill. Choose and author the appropriate
tier, validate and revalidate until it passes, then submit it with `sase plan propose` (as the skill instructs)
before making any file changes.
 %m:@xlarge

## Response

Investigated `^fix-stranded-agent` from [sase.md](file:///home/bryan/bob/sase.md#L109-L110) and staged a validated `tale` (`size: medium`) implementation plan via `sase plan propose` without making source edits.

### Root Cause
1. **Unconditional `in_progress` bead-claim rejection**: [strand_escalation_launch.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_15/src/sase/agent/strand_escalation_launch.py) launches `%id(escalation-<incident_id>, bead=<leaf_id>)`, which differs from the stranded bead's existing `in_progress` assignee (`<session_root>`). At launch promotion, [run_agent_runner_bead.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_15/src/sase/axe/run_agent_runner_bead.py#L90-L97) rejects any non-force-reuse launch whose `agent_name` differs from `current_issue.assignee`.
2. **Same failure in TUI Continue**: [_stranded_resolve_actions.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_15/src/sase/ace/tui/actions/_stranded_resolve_actions.py#L206-L268) / [stranded_resolve.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_15/src/sase/ace/tui/models/stranded_resolve.py#L111-L132) emit `%id(bead=<leaf_id>) #fork:<last_turn>` (auto-named `<last_turn>.f0`), hitting the same guard.
3. **Orphaned placement & workspace-fallback gaps**: Standalone `escalation-<id>` launches fall out of the stranded bead's session, clan, and `@epic` tab into `@default`. In addition, [launch_executor_workspace.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_15/src/sase/agent/launch_executor_workspace.py#L32-L82) ignores `os.environ` when `extra_env` is non-`None` and raises on quarantined pinned slots before its pool-relocation loop, while [_launch.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_15/src/sase/main/query_handler/_launch.py) does not forward `SASE_AGENT_PINNED_WORKSPACE_FALLBACK` past `scrub_agent_identity_env`.
4. **Rust backend boundary**: No `sase-core` edits are required; claim reassignment, incident transitions, stranded-work session matching, `--<role>` validation, and `target=turn` already support this fix.

### Proposed Plan
- **Plan**: [sase_plan_fix_stranded_agent_escalations.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_15/sase_plan_fix_stranded_agent_escalations.md) (`tier: tale`, `size: medium`, validated with 0 warnings, staged ref `dc677966-93e4-415f-8cb2-a63629d03aad`).
- **Embedded Plan Decision (`placement`)**:
  - `session` *(default)*: Attach strand escalations as `<session>--esc_<short>` inside the bead's session, clan, and tab with `#fork(<last_turn>, target=turn)` and `SASE_AGENT_PINNED_WORKSPACE_FALLBACK=pool`, retaining `bead.assignee` via same-session ownership and falling back to standalone ledger-verified takeover only when no local session is attachable.
  - `standalone`: Keep launching separate `escalation-<incident-id>` forks using ledger-verified bead takeover while preserving the predecessor's `%tab` and patch `vcs_ref`.
- **Both branches** include same-session bead retention, ledger-verified takeover for standalone strand escalations, pinned-workspace pool-fallback fixes, and fixing TUI Stranded Resolve → Continue to attach to local sessions.
