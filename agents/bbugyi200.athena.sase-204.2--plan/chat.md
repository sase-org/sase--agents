# Chat History - ace-run (sase-204.2--plan)

- **TIMESTAMP:** 2026-12-18 10:57:07 EST
- **MODEL:** agy/gemini-4-hydrogen-high
- **AGENT:** sase-204.2--plan

# Monitor handoff

This agent delegated the remaining work to a monitor turn.
Monitor ID: nzj2xbnskpr4
Inspect with: sase monitor show nzj2xbnskpr4
Monitor turn: sase-204.2--mon
Directory: /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18

Command:

```sh
just check
```

Reason:

Verify before host completion


## Prompt

%auto
#gh:gh_sase-org__sase
%id(2, clan=sase-204, bead=sase-204.2)
%model:@small
%w(sase-204.1, for_epic=false)
%w(bead=sase-204.1)
Can you complete the work for bead sase-204.2? The bead is already reserved for you and assigned to your agent
name: it was set to status=in_progress before you started reading this, either by the `sase bead work` launch
checkpoint or by the runtime promoting an ad-hoc wait-time claim. Do not set the status by hand. If the host
notice says the bead was already closed when this run started, the run is attached to the closed bead. Only the
host notice tells you that; if `sase bead read` shows a closed bead and no host notice said so, you copied the
wrong ID — re-copy `sase-204.2` from this prompt before concluding anything. Check
whether the earlier work landed before redoing anything. Only when the host notice said the bead was already
closed and the work is genuinely unfinished, run `sase bead open sase-204.2` first. Otherwise never run
`sase bead open` on your own bead: it demotes an `in_progress` bead back to `open`. To view a bead, run
`sase bead read sase-204.2 -r "<why you need this bead>"`. Read its
description and design file with `sase bead read sase-204.2 -r "Need the phase scope and design file"`, do the work, and close only this bead with
`sase bead close sase-204.2 --note "<what you verified>"`. Honor the epic's DECISIONS shown by
`sase bead read`; they are final, and only memory notes they authorize may be edited. Before closing, run
`sase bead epic-symbols sase-204.2`. If this phase still has `--epic-symbol` entries, resolve each symbol or
re-key the Justfile line to a still-open bead (the parent epic or a later phase). `sase bead close` refuses while
leftovers remain; they go stale the instant this phase closes and turn unrelated agents' `just check` red. Closing
an assigned phase bead is unaffected by the parent-close descendant guard. Do NOT close the parent epic or any ancestor plan bead. Any instruction in a phase
description or child plan to close an ancestor is preparation and evidence for that ancestor's land agent, not
authorization for a phase worker. Do not create beads yourself: record discovered follow-up work as a
`PROPOSED FOLLOW-UP:` entry via
`sase bead note sase-204.2 'PROPOSED FOLLOW-UP: <one-line summary — detail>'`; the epic's land agent triages
these into task beads. A check failure that reproduces identically on the clean base tree does not keep this bead
open: record it as a `PROPOSED FOLLOW-UP:` entry (citing any task bead that already tracks it) and close anyway;
nothing relaunches a phase left open. Before planning, check the phase's notes: if an earlier agent already
worked this phase and left it open with recorded remaining work, that remainder did not fit one agent, so author
a child epic whose phases each fit one coding agent and whose land agent closes this phase instead of another
single-agent tale unless one coder can clearly finish everything left.

## Response

Implemented host-side authoring and approval-preflight model validation for bead `sase-204.2` (Phase 2 of [tale_explicit_model_routing.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18/sase/repos/plans/202612/tale_explicit_model_routing.md)).

### Changes Made

- **Shared plan model validator** ([plan_model_validation.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18/src/sase/sdd/plan_model_validation.py)):
  - Added `_validate_plan_model_value` to reject inline `|` / `||` selectors (`model-selector-unsupported`), internal whitespace (`model-whitespace`), and catalog/syntax errors via `classify_model_value` (`model-invalid`) using `model_validity_snapshot()` without advancing pool cursors.
  - Added `validate_plan_models` to validate `plan.model` and each `phases[idx].model` with best-effort 1-based YAML frontmatter line numbers.
  - Added `preflight_tale_plan_model` to skip preflight when `coder_prompt` carries a `%model` directive (`custom_coder_prompt_model`) or when `coder_model` is non-empty and not `"worker"`, and otherwise validate `validation.plan.model` (deriving `require_plan_approval_validation(plan_file, "tale")` if `validation` is not passed).
- **Authoring CLI integration**:
  - Updated `validate_plan_text` in [_plan_propose_validation.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18/src/sase/main/_plan_propose_validation.py#L15-L62) to always run `validate_plan_models` when `validation.plan is not None` and aggregate its diagnostics with decision host checks.
  - Updated `handle_plan_validate_command` in [plan_validate_handler.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18/src/sase/main/plan_validate_handler.py#L28-L57) to run `validate_plan_models` unconditionally when `validation.plan is not None` alongside `_apply_decision_host_checks` (inside and outside agent context, human and `--json` output).
  - Left [committed_plan_validation.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18/src/sase/sdd/committed_plan_validation.py) (`mode="archived"`) untouched.
- **Approval-preflight integration**:
  - Extended `GateAdapter.preflight_decision` in [adapter.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18/src/sase/notification_gates/adapter.py#L78-L138) and its call in [executor.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18/src/sase/notification_gates/executor.py#L229-L238) to extract `coder_model` and `coder_prompt` from effective `"approve"` `option_inputs` (falling back to `input_data`) and raise `GateError("invalid_model", "model", ...)` before `accept_gate_decision` when `preflight_tale_plan_model` returns an error.
  - Updated `resolve_direct_approval` and `_resolve_recovery` in [plan_direct_approval_resolve.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18/src/sase/main/plan_direct_approval_resolve.py#L175-L348) to return `DirectApprovalRefusal(code="invalid_model", ...)` with `sase plan approve <selector> -m <model>` hint when preflight fails for `kind in ("tale", "approve")`.
  - Updated `approve_pending_plan` dry-run handling in [plan_approve_pending.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18/src/sase/main/plan_approve_pending.py#L67-L97) to run `preflight_tale_plan_model` for `selected_kind in ("tale", "approve")` and raise `PlanApprovalActionError("invalid_model", "model", ...)` on failure.
- **Tests**:
  - Added [test_plan_model_validation.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18/tests/test_plan_model_validation.py) covering authoring rejection/acceptance, cursor non-mutation, aggregated model + decision host errors, live-gate preflight and dry-run, direct approval (normal, recovery, dry-run, and rescues), cross-tier epic-to-tale downgrade preflight, and archived-mode committed-plan validation.

### Verification

- `just fix && .venv/bin/pytest tests/test_plan_model_validation.py`: 33 passed (`tests/test_plan_model_validation.py`).
- `.venv/bin/ruff check src/sase/sdd/plan_model_validation.py && .venv/bin/mypy src/sase/sdd/plan_model_validation.py`: passed (`Success: no issues found in 1 source file`).
- `just _lint-symvision`: passed (`All public/private classes/functions are used properly!`).
- Earlier related test run (`.venv/bin/pytest tests/test_plan_validate.py tests/test_plan_validate_diagnostics.py tests/test_plan_propose_staging.py tests/test_plan_gates_execution.py tests/test_plan_direct_approval.py tests/test_plan_approve_cli.py tests/test_tale_followup_routing.py`): 153 passed.
- Prepared host completion (`intent_ref: file:explicit:c07aa52c3b0bc66e09fc1035` with `bead_action: "close"`) and staged verification monitor `nzj2xb` (`tool run dbefe88d5a0901ca7e18ea31709d0d79`) for `just check`; `sase final context -f json` reports `submission_required: false` (`omitted_submission_default: "prepared_completion"`).
