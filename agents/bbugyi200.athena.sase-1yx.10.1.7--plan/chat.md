# Chat History - ace-run (sase-1yx.10.1.7--plan)

- **TIMESTAMP:** 2026-12-19 03:46:10 EST
- **MODEL:** agy/gemini-4-neon-high
- **AGENT:** sase-1yx.10.1.7--plan

**Plan:** /home/bryan/.sase/plans/202612/epic5_prove.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/epic5_prove.md`

> - **PARENT:** [202612/bob_loop_epic5_delight.md](202612/bob_loop_epic5_delight.md)
> # Epic 5 prove: wire alignment and cross-repo live gateway exit proofs
> This child epic executes Phase 7 (`prove`, bead `sase-1yx.10.1.7`) of Epic 5
> (`plan:202612/bob_loop_epic5_delight.md`, parent epic `sase-1yx.10.1`). Its land agent
> closes this child epic, which closes `sase-1yx.10.1.7` through delegated close with
> complete five-repo SHA and check evidence for Epic 5's `ROLLOUT MANIFEST`.
> ## Why this work splits into three phases
> Pre-planning contract inspection across all five repositories surfaced two real
> cross-repo integration defects that must land before the live five-repo exit proof suite
> can pass cleanly:

*See full plan file for details.*

## Prompt

%auto
#gh:gh_sase-org__sase
%id(7, clan=sase-1yx.10.1, bead=sase-1yx.10.1.7)
%model:@large
%w(sase-1yx.10.1.3,sase-1yx.10.1.4,sase-1yx.10.1.6, for_epic=false)
%w(bead=sase-1yx.10.1.3)
%w(bead=sase-1yx.10.1.4)
%w(bead=sase-1yx.10.1.6)
Can you complete the work for bead sase-1yx.10.1.7? The bead is already reserved for you and assigned to your agent
name: it was set to status=in_progress before you started reading this, either by the `sase bead work` launch
checkpoint or by the runtime promoting an ad-hoc wait-time claim. Do not set the status by hand. If the host
notice says the bead was already closed when this run started, the run is attached to the closed bead. Only the
host notice tells you that; if `sase bead read` shows a closed bead and no host notice said so, you copied the
wrong ID — re-copy `sase-1yx.10.1.7` from this prompt before concluding anything. Check
whether the earlier work landed before redoing anything. Only when the host notice said the bead was already
closed and the work is genuinely unfinished, run `sase bead open sase-1yx.10.1.7` first. Otherwise never run
`sase bead open` on your own bead: it demotes an `in_progress` bead back to `open`. To view a bead, run
`sase bead read sase-1yx.10.1.7 -r "<why you need this bead>"`. Read its
description and design file with `sase bead read sase-1yx.10.1.7 -r "Need the phase scope and design file"`, do the work, and close only this bead with
`sase bead close sase-1yx.10.1.7 --note "<what you verified>"`. Honor the epic's DECISIONS shown by
`sase bead read`; they are final, and only memory notes they authorize may be edited. Before closing, run
`sase bead epic-symbols sase-1yx.10.1.7`. If this phase still has `--epic-symbol` entries, resolve each symbol or
re-key the Justfile line to a still-open bead (the parent epic or a later phase). `sase bead close` refuses while
leftovers remain; they go stale the instant this phase closes and turn unrelated agents' `just check` red. Closing
an assigned phase bead is unaffected by the parent-close descendant guard. Do NOT close the parent epic or any ancestor plan bead. Any instruction in a phase
description or child plan to close an ancestor is preparation and evidence for that ancestor's land agent, not
authorization for a phase worker. Do not create beads yourself: record discovered follow-up work as a
`PROPOSED FOLLOW-UP:` entry via
`sase bead note sase-1yx.10.1.7 'PROPOSED FOLLOW-UP: <one-line summary — detail>'`; the epic's land agent triages
these into task beads. A check failure that reproduces identically on the clean base tree does not keep this bead
open: record it as a `PROPOSED FOLLOW-UP:` entry (citing any task bead that already tracks it) and close anyway;
nothing relaunches a phase left open. Before planning, check the phase's notes: if an earlier agent already
worked this phase and left it open with recorded remaining work, that remainder did not fit one agent, so author
a child epic whose phases each fit one coding agent and whose land agent closes this phase instead of another
single-agent tale unless one coder can clearly finish everything left.
Think this through thoroughly and create a plan using your `/sase_plan` skill. Choose and author the appropriate
tier, validate and revalidate until it passes, then submit it with `sase plan propose` (as the skill instructs)
before making any file changes.


## Response

Proposed and staged a 3-phase child epic plan ([sase_plan_epic5_prove.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_21/sase_plan_epic5_prove.md)) for phase bead `sase-1yx.10.1.7` (`prove`, Epic 5 `plan:202612/bob_loop_epic5_delight.md`).

### Pre-planning contract defects surfaced across the 5 repos

1. **`sase-core` (`crates/sase_core/src/notifications/mobile.rs`):** `user_question_identity_from_notification` resolves v3 `UserQuestion` gate bundles from `request_path` (`request.json`) for `gate_id`/`gate_version`, then reads questions only from legacy `response_dir/question_request.json` — omitting `payload.questions` inside v3 `UserQuestion` bundles.
2. **`bob-plugins` (`142o-agent-gateway-model.js`, `271m-plugin-agent-gateway.js`):** Six wire mismatches against `sase_gateway`'s `mobile_api_v1.json`:
   - `POST /api/v1/session/pair/finish` sends `{ pairing_id, pairing_code }` instead of `PairFinishRequestWire` (`schema_version: 1`, `pairing_id`, `code`, `device: { display_name, platform, app_version }`) and reads top-level `device_id`/`display_name` instead of `body.device.*`.
   - `GET /api/v1/notifications/{id}` reads `gate_id`, `gate_version`, `kind`, `branches`, and `questions` at top-level `body` instead of nested `body.action` (`MobileNotificationDetailResponseWire`).
   - `action.kind` uses snake_case kinds (`plan_approval`, `epic_approval`, `hitl`, `launch_approval`, `custom_gate`, `user_question`), whereas the classifier rejects anything except `"gate"`/`"question"`.
   - Agent Note `gate_id` carries `notification_id` (`action.identity.notification_id` / `notification.id`, the `{prefix}` path param), whereas `action.gate_id` carries `envelope.request_id` (`expected_gate_id` in POST).
   - `action.branches` is `GateBranchWire[]` (`{ options, submit }`) and `GateActionBody` / `QuestionActionBody` require snake_case `selected_option_ids` and `selected_option_id`/`selected_option_label`/`selected_option_index`/`global_note`.
   - `agentGatewayRequestJson` omits `throw: false` on Obsidian `requestUrl`, causing 401/404/409/410 responses to reject into `disconnected`.

### Staged child epic phases

1. **`core-question-items` (`small`, `sase-core`):** Extract v3 `UserQuestion` `payload.questions` from `request.json` (preserving legacy `question_request.json` fallback), add `sase_core` and `sase_gateway` route tests, and run `sase-core` guarded checks.
2. **`plugins-wire-alignment` (`medium`, `bob-plugins`, parallel with phase 1):** Align `bob-ledger-tools` pairing, detail parsing, action bodies, `notificationId` vs `gateId` handling, and `requestUrl` `throw: false` with `mobile_api_v1.json`; update `GW-*` tests; add a reusable Node cross-repo E2E driver (`scripts/e2e-epic5-gateway-driver.cjs`); rebuild and verify without `bob plugins sync`.
3. **`e2e-gateway-proofs` (`medium`, depends on phases 1 & 2):** Bump `sase/sase-core-revision.txt`, add `sase-bob`'s live `real_sase_gateway` E2E suite against real `sase_gateway`, real debug `bob-cli`, source `sase`, and built `bob-plugins` proving all six Epic 5 exit criteria (round-trips, five live safety cases, zero credential leaks, mobile fallback, status-bar/filtered-dash queues & zero collapse, inert defaults), verify all five repos, and record exact SHAs.

Validation passed (`0 warnings`), proposal staged (`staged_ref: 80fd4d3d-a9cc-41bf-98bf-a94e73bca721`), and `sase final context -f json` confirmed no finalizer declaration is required (`submission_required: false`, `unscanned_writes: []`).
