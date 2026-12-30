# Chat History - ace-run (sase-27k.1.7)

- **TIMESTAMP:** 2026-12-30 01:48:23 EST
- **MODEL:** agy/gemini-4-neon-xhigh
- **AGENT:** sase-27k.1.7

## Prompt

%auto
#gh:gh_sase-org__sase
%id(7, clan=sase-27k.1, bead=sase-27k.1.7)
%model:@medium
%w(sase-27k.1.6, for_epic=false)
%w(bead=sase-27k.1.6)
Can you complete the work for bead sase-27k.1.7? The bead is already reserved for you and assigned to your agent
name: it was set to status=in_progress before you started reading this, either by the `sase bead work` launch
checkpoint or by the runtime promoting an ad-hoc wait-time claim. Do not set the status by hand. If the host
notice says the bead was already closed when this run started, the run is attached to the closed bead. Only the
host notice tells you that; if `sase bead read` shows a closed bead and no host notice said so, you copied the
wrong ID — re-copy `sase-27k.1.7` from this prompt before concluding anything. Check
whether the earlier work landed before redoing anything. Only when the host notice said the bead was already
closed and the work is genuinely unfinished, run `sase bead open sase-27k.1.7` first. Otherwise never run
`sase bead open` on your own bead: it demotes an `in_progress` bead back to `open`. To view a bead, run
`sase bead read sase-27k.1.7 -r "<why you need this bead>"`. Read its
description and design file with `sase bead read sase-27k.1.7 -r "Need the phase scope and design file"`, do the work, and close only this bead with
`sase bead close sase-27k.1.7 --note "<what you verified>"`. If SASE says your bead changed, read it before you
continue. Honor the epic's DECISIONS shown by `sase bead read`; they are final, and only memory notes they
authorize may be edited. Before closing, run
`sase bead epic-symbols sase-27k.1.7`. If this phase still has `--epic-symbol` entries, resolve each symbol or
re-key the Justfile line to a still-open bead (the parent epic or a later phase). `sase bead close` refuses while
leftovers remain; they go stale the instant this phase closes and turn unrelated agents' `just check` red. Closing
an assigned phase bead is unaffected by the parent-close descendant guard. Do NOT close the parent epic or any ancestor plan bead. Any instruction in a phase
description or child plan to close an ancestor is preparation and evidence for that ancestor's land agent, not
authorization for a phase worker. Do not create beads yourself: record discovered follow-up work as a
`PROPOSED FOLLOW-UP:` entry via
`sase bead note sase-27k.1.7 'PROPOSED FOLLOW-UP: <one-line summary — detail>'`; the epic's land agent triages
these into task beads. A check failure that reproduces identically on the clean base tree does not keep this bead
open: record it as a `PROPOSED FOLLOW-UP:` entry (citing any task bead that already tracks it) and close anyway;
nothing relaunches a phase left open. Before planning, check the phase's notes: if an earlier agent already
worked this phase and left it open with recorded remaining work, that remainder did not fit one agent, so author
a child epic whose phases each fit one coding agent and whose land agent closes this phase instead of another
single-agent tale unless one coder can clearly finish everything left.

## Response

Completed phase bead `sase-27k.1.7` ("Print another project's rules through an audited, trimmed view") per `plan:202612/cross_project_memory_reads.md` (implementing `view_name = agents_md` and `full_view = no`).

### Changes

- **Trimmed & raw `AGENTS.md` view resolution and rendering:**
  - Added [agents_view.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_24/src/sase/memory/agents_view.py) (`resolve_agents_view`, `ResolvedAgentsView`, `AGENTS_VIEW_CANONICAL_PATH`) built from `collect_memory_root_units` and target-checkout-only helpers. Omits generated SASE notes (`generated_memory_note_relative_paths`) and standard builtin task types by origin (counting `sase.md` as authored when the project configures a `sase_template` override), falls back to raw `AGENTS.md` unchanged for repos without `sase/memory/`, and records git blob OIDs for `AGENTS.md` plus every printed core note and web descriptor.
  - Added [agents_view_render.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_24/src/sase/memory/agents_view_render.py) (`agents_view_markdown`, `agents_view_json_payload`, `agents_view_renderable`) rendering in required order (project/checkout + left-out line, Linked Repositories, Core Memory, Reference Memory index, Memory Webs, Custom Task Types) with `-p <target>` on every printed command when foreign.
  - Extracted `apply_project_task_type_items` in [_project_config.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_24/src/sase/task_types/_project_config.py) so target `bead.task_types` apply without leaking reader cwd/home config layers.
  - Parameterized `render_on_demand_roster_pointer` and `render_web_projection_body` in [roster.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_24/src/sase/memory/web/roster.py) with `commands: MemoryCommands`.
- **Selector, batching, audit logging, reports, history, CLI, and docs:**
  - Added `AgentsViewSelector` (`AGENTS.md`) and batching support across [selector_models.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_24/src/sase/memory/selector_models.py), [selector_postprocess.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_24/src/sase/memory/selector_postprocess.py), [selector.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_24/src/sase/memory/selector.py), [selector_web.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_24/src/sase/memory/selector_web.py), [selector_render.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_24/src/sase/memory/selector_render.py), and [cli_show.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_24/src/sase/memory/cli_show.py). `sase memory read` refuses your own project's `AGENTS.md` ("already in your instructions") while `sase memory show` works.
  - Updated [_read_log_events.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_24/src/sase/memory/_read_log_events.py) and [cli_read.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_24/src/sase/memory/cli_read.py) so single `AGENTS.md` reads log `kind: "note"`, `canonical_path: "AGENTS.md"`, `blob_oid`, and `included_blob_oids` for `AGENTS.md` and every printed note.
  - Updated [memory_read_report.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_24/src/sase/memory/memory_read_report.py) and [cli_history_selectors.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_24/src/sase/memory/history/cli_history_selectors.py) for foreign `AGENTS.md` report replay and history translation.
  - Updated CLI help in [parser_memory.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_24/src/sase/main/parser_memory.py) and regenerated [memory.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_24/docs/reference/cli/memory.md) via `just fix`.
- **Tests:**
  - Added [test_memory_agents_view.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_24/tests/memory/test_memory_agents_view.py) covering the full fixture project (ordering, zero reader/home leakage, pasting and running all 6 printed `-p` commands, opened vs registered checkout), `sase_template` override, raw repo without `sase/memory/`, own-project `read` refusal / `show` success, selector batching and deduplication, audit rows + blob OIDs + Rust target query + MEMORY lane + report replay + history translation, JSON/Rich output, and running inside another checkout.

### Verification & Closure

- `sase tool run check` (`75bc0a4e8eeb2aa478c1de7c1c0ed247`, `MUTATED: false`): all 21 lint/format/validation/docs stages and 13,640 tests passed. The only 6 failures (`test_axe_standing_store.py`, `test_bead_note_interrupt.py`, `test_epic_launch_collision_chain.py`) reproduced the pre-existing `GIT_EDITOR=false` `git rebase --continue` bug tracked by `sase-200`; rerunning all 36 tests across those files with `GIT_EDITOR=true` passed 36/36. Recorded a `PROPOSED FOLLOW-UP:` note citing `sase-200` on `sase-27k.1.7`.
- `just _lint-toobig` passed, and live views checked cleanly (`bob-cli`: 8,538 B vs ~14.6 KB raw; `fleet`: 1,556 B).
- Verified `sase bead epic-symbols sase-27k.1.7` reported no entries, closed only `sase-27k.1.7`, and submitted the `/sase_final` commit declaration with `bead_action: "close"` for `repo-d66162f3a2e8`.
