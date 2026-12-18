# Chat History - ace-run (research.9p.plan--plan)

- **TIMESTAMP:** 2026-12-18 13:47:04 EST
- **MODEL:** agy/gemini-4-neon-xhigh
- **AGENT:** research.9p.plan--plan
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_sase_org__sase-multiprompt-261218_124919.md`

**Plan:** /home/bryan/.sase/plans/202612/bob_task_bead_claim.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/bob_task_bead_claim.md`

> <!-- sase:links:start -->
> ## Links
> | Relation | Artifact | Why |
> | --- | --- | --- |
> | derives-from | [research:202612/bob_task_bead_skill/bob_task_bead_skill__final.md][1] | Research swarm recommendation and requirements analysis for unified sase bob claim across #bob(...) and /bob_task_bead |
> [1]: https://github.com/sase-org/sase--research/blob/HEAD/202612/bob_task_bead_skill/bob_task_bead_skill__final.md
> <!-- sase:links:end -->
> # Unify SASE-to-Bob Task Claiming Across `#bob(...)` and `/bob_task_bead`
> ## Context and Motivation
> Derived from `research:202612/bob_task_bead_skill/bob_task_bead_skill__final.md` for

*See full plan file for details.*

## Prompt

%id(plan, clan=research.9p) %m:@xlarge
%wait:research.9p.final %q(1.5x)
#gh:gh_sase-org__sase 
You are the planning agent for a research swarm. The request below was the swarm's
research brief; the lead researcher, `research.9p.final`, has already answered it.
Plan the implementation its report recommends.

Original request (context; already researched):

I want to work the ^bob-task-bead-skill task in the ~/bob/sase.md file.

Can you do some research with the goal of helping me decide the best way to implement
this? Also, critique this plan in general. Is this a good idea? Would you take a
different approach? Make any adjustments to the requirements that you think are
justified but clearly call these out. End your analysis with a recommended solution.

Use this companion in either mode:

1. **Explicit report:** when the request includes one `@research:` reference, use exactly
   that report.
2. **Waited lead:** when launched with `%wait:` on a research lead, choose from the
   registered report records below. This supports both the swarm's `research.<id>.plan`
   segment and a standalone `%w:research.<id>.final #research/plan %m:@xlarge` follow-up.

Registered research report records from waited agents:

{% if wait is defined %}{% for a in wait.artifacts if a.kind == "markdown" and a.label and a.label.startswith("research:") %}
- wait_name={{ a.wait_name }} label={{ a.label }} source_path={{ a.source_path }} path={{ a.path }} ref={{ a.ref }}
{% endfor %}{% endif %}

Follow this contract:

1. **Find exactly one report.** An explicit `@research:` reference takes precedence and
   must identify the only report you use. Otherwise, select a record from the awaited
   lead `research.<id>.final` whose label is `research:<YYYYMM>/<name>/<name>__final.md`;
   this is the lead's source even if a linker publishes `<name>.md` while you work. If
   there is no `__final.md`, select a lead record labeled
   `research:<YYYYMM>/<name>/<name>.md` for a swarm without a linker. Ignore researcher
   drafts and every other producer. If the selected naming mode has zero or multiple
   matching reports, stop and report the missing or ambiguous input. Never guess from
   neighboring reports, use the newest file, or reconstruct the report from memory.
   Read the exact report with `sase artifact read`. Use its canonical `research:` label;
   if that label does not resolve from this project, use the record's `file:` `ref`
   snapshot instead. Derive `<YYYYMM>/<name>/` from the label, never today's date. Do
   not use another agent's absolute `source_path` as an edit target, and do not read
   researcher drafts or chat transcripts.
2. **The research is finished.** The original request was researched already. Do not
   repeat the research or write another report, and write nothing into the research
   sidecar.
3. **Go / no-go.** If the report recommends "don't build", "not yet", or says the work
   is blocked outside this repository, propose no plan. End with a short explanation
   citing the report. Use `/sase_questions` only if one answer would unblock a plan.
   This no-plan exit overrides the `#plan` instruction below.
4. **Requirements.** Adopt the report's recommended solution and explicitly called-out
   requirement adjustments as the baseline; do not relitigate them. Verify load-bearing
   claims against the target repository. Where the code contradicts the report, follow
   the code and say so in the plan. Never claim the user reviewed a report generated
   after launch.
5. **Open questions become plan decisions.** Add the report's open questions to the
   plan's `decisions:` frontmatter, with its recommendation or a defended default as
   each default, most important first. Ask now only if the answer changes the tier,
   phase graph, or architecture.
6. **Memory carve-out.** Memory or agent-instruction changes proposed by the report are
   out of scope unless the original request explicitly asked for them. For each such
   change, author a memory decision through `/sase_memory_write` that defaults to not
   making the change.
7. **Own the split.** Choose the plan tier, phases, and sizes. Treat the report's
   phasing as input. If it sequences several epics, plan the first independently
   landable one and list the rest as follow-ups.
8. **Lineage.** Add a plan `links:` entry
   `{ref: <research label>, relation: derives-from, description: <why this report informs the plan>}`.
   The link is optional lineage. If `sase plan propose` fails because of the `links:`
   entry or the artifact-link store for any reason, such as an unresolvable label or a
   cutover or other link-store error, delete the `links:` entry, name the report's
   `research:` label in the plan body instead, revalidate, and propose again. The
   audited read already records a `read` link. Never run, or offer the user,
   artifact-link repair or migration commands such as
   `sase artifact link import-indexes`.
9. **Propose the plan.** Follow `/sase_plan`: validate it and run `sase plan propose`.
   On **Staged**, finish through `/sase_final`. Never wait on, poll, or reread the
   proposal, and never spawn a coder.

Think this through thoroughly and create a plan using your `/sase_plan` skill. Choose and author the appropriate
tier, validate and revalidate until it passes, then submit it with `sase plan propose` (as the skill instructs)
before making any file changes.


## Response

Validated and staged the epic plan [sase_plan_bob_task_bead_claim.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/sase_plan_bob_task_bead_claim.md) (`tier: epic`, 0 validation warnings, staged ref `8235b718-d00c-4638-8e38-1da6bfaa0950`) derived from `research:202612/bob_task_bead_skill/bob_task_bead_skill__final.md` (read via `file:explicit:aaeef3f6eec4ef097b46b457`).

### Epic Summary (`6` medium phases)

1. **`sase-turn-bead-binding`** (`sase`, `depends_on: []`): Unify assigned-bead resolution (`SASE_PHASE_BEAD_ID` -> `SASE_BEAD_ID` -> `agent_meta.json["phase_bead_id"]` -> `agent_meta.json["bead_id"]`) across `_declaration_context.py`, `stitch_create_handler.py`, `artifact_cli/create.py`, and `commit_instructions.py`; add atomic locked `bind_turn_bead` (`src/sase/agent/bead_binding.py`); preserve mid-turn on-disk `bead_id` across runner write-backs (`agent_meta.py`) and follow-up turns (`create_followup_artifacts`); fix the repeated `-e` bug in `src/sase/bead/work_research.py`.
2. **`bob-ledger-v7-and-sase-api`** (`sase-bob`, `depends_on: [sase-turn-bead-binding]`): Add Ledger Schema v7 (`worker_agent`, `worker_run`, `claim_source`), `reserve_attached`, `upgrade_mode` (`direct -> plan`), `claim_source != "intake"` guards in `draft.py` / `launch_gate.py`, `LaunchFacts.project_key`, and `sase_api.py` adapters (`SaseBeads.assign_in_progress`, `SaseBeads.complete_verified_research`, `bind_turn_bead`).
3. **`bob-claim-engine-and-cli`** (`sase-bob`, `depends_on: [bob-ledger-v7-and-sase-api]`): Implement the guarded `claim.py` engine (caller/helper checks, routing, same-project key equality, fail-closed exposure/privacy checks, active-link exclusivity without blind digest retry, writer-pin check via `bob.anchor` before drafting any bead, atomic `CLAIMED -> LAUNCHED` attach) and the `sase bob claim` CLI.
4. **`bob-harvest-and-reactions-attached`** (`sase-bob`, `depends_on: [bob-claim-engine-and-cli]`): Track `worker_agent` with multi-turn-safe `worker_run` / `bead_id` session matching in `harvest.py` and `reactions.py`, add seamless `direct -> plan` mid-turn `/sase_plan` escalation, and add the skill-claimed `#research_swarm` `.final` -> `.linker` verified canonical-report completion handoff.
5. **`bob-macro-and-skill-surfaces`** (`sase-bob`, `depends_on: [bob-harvest-and-reactions-attached]`): Author the plugin-shipped fallback skill (`src/bob_sase/skills/<skill_name>.md`, zero `sase/memory/` edits) and, under `upgrade_bob_macro = upgrade`, upgrade `#bob(<locator>)` on the writer host to call `sase bob claim` (with early research-clan claim + `.final`/`.linker` prompt parts and fail-open `origin: bind` fallback off-writer).
6. **`bob-claim-e2e-verification`** (`sase-bob`, `depends_on: [bob-macro-and-skill-surfaces]`): Add integration and real-`sase`/debug-`bob` E2E tests (`tests/e2e/real_sase_claim.py`, `tests/e2e/test_real_sase_claim.py`) proving zero-mutation refusals, zero double-launch / crash idempotency, and mode-complete truthful `Review`.

### Plan Decisions Embedded (5 decisions, 0 memory decisions)

1. **`upgrade_bob_macro`** (default: `upgrade`): Route `#bob(<locator>)` through `sase bob claim` on the writer host alongside the fallback skill vs. `skill_only`.
2. **`require_dispatch_ok`** (default: `route_and_privacy`): Enforce route, same-project equality, and privacy/exposure checks without requiring `dispatch_ok` vs. `enforce_dispatch_ok`.
3. **`skill_name`** (default: `bob_task_bead`): `/bob_task_bead` vs. `/bob_claim`.
4. **`allow_scheduled_blocked`** (default: `date_and_priority`): Permit `date`/`priority` `[?]` tickler pull-ins while refusing `dep`/`unknown`/`prj`/`awaiting`/`stale` vs. `refuse_all`.
5. **`chezmoi_copy_template`** (default: `skip`): Keep epic self-contained in `sase` and `sase-bob` vs. `file_followup` to add a `Cmd+Y, b` `#bob(...)` shortcut in `bob/config.yml`.

### Code-Verified Details Incorporated

- **Live runner/follow-up `bead_id` preservation (`sase`):** [agent_meta.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/src/sase/axe/agent_meta.py) and [run_agent_helpers_artifacts.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/src/sase/axe/run_agent_helpers_artifacts.py) currently preserve only `AUTO_STATE_KEYS` from disk; Phase 1 extends them to preserve a mid-turn `bead_id` so runner write-backs never clobber it and follow-up turns inherit it.
- **Canonical project key (`sase-bob`):** [launch.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/sase/repos/linked/sase-bob/src/bob_sase/launch.py) converts `$SASE_AGENT_PROJECT_FILE` to a display label; Phase 2 adds `LaunchFacts.project_key` so `claim.py` compares canonical keys (`decisions:project-labels-never-keys`).
- **Writer-pin gate (`sase-bob` / `bob-cli`):** Verified `bob.anchor` (`--origin dispatch`) is the authoritative writer-pin probe and no-op replay before ledger/bead writes (`--dry-run` stays read-only).
- **Multi-turn session matching (`sase-bob`):** Matching looked-up workers by `artifacts_dir.name == worker_run` OR `agent_meta["bead_id"] == bead_id` supports multi-turn sessions (`1o3` -> `1o3--2`) while blocking short-name reuse spoofing.

Finalizer check (`sase final context -f json`) confirmed `submission_required: false` and `unscanned_writes: []`, so no commit declaration is needed. The staged `EpicApproval` handoff will take over when this turn ends.
