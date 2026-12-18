# Chat History - ace-run (sase-208.1)

- **TIMESTAMP:** 2026-12-18 11:15:36 EST
- **MODEL:** agy/gemini-4-hydrogen-xhigh
- **AGENT:** sase-208.1

## Prompt

#gh:gh_sase-org__sase
%id(sase-208.1, bead=sase-208.1)
%clan(sase-208, tribe=epic, summary_script=sase_clan_summary_epic)
%model:@medium
%auto
Can you complete the work for bead sase-208.1? The bead is already reserved for you and assigned to your agent
name: it was set to status=in_progress before you started reading this, either by the `sase bead work` launch
checkpoint or by the runtime promoting an ad-hoc wait-time claim. Do not set the status by hand. If the host
notice says the bead was already closed when this run started, the run is attached to the closed bead. Only the
host notice tells you that; if `sase bead read` shows a closed bead and no host notice said so, you copied the
wrong ID — re-copy `sase-208.1` from this prompt before concluding anything. Check
whether the earlier work landed before redoing anything. Only when the host notice said the bead was already
closed and the work is genuinely unfinished, run `sase bead open sase-208.1` first. Otherwise never run
`sase bead open` on your own bead: it demotes an `in_progress` bead back to `open`. To view a bead, run
`sase bead read sase-208.1 -r "<why you need this bead>"`. Read its
description and design file with `sase bead read sase-208.1 -r "Need the phase scope and design file"`, do the work, and close only this bead with
`sase bead close sase-208.1 --note "<what you verified>"`. Honor the epic's DECISIONS shown by
`sase bead read`; they are final, and only memory notes they authorize may be edited. Before closing, run
`sase bead epic-symbols sase-208.1`. If this phase still has `--epic-symbol` entries, resolve each symbol or
re-key the Justfile line to a still-open bead (the parent epic or a later phase). `sase bead close` refuses while
leftovers remain; they go stale the instant this phase closes and turn unrelated agents' `just check` red. Closing
an assigned phase bead is unaffected by the parent-close descendant guard. Do NOT close the parent epic or any ancestor plan bead. Any instruction in a phase
description or child plan to close an ancestor is preparation and evidence for that ancestor's land agent, not
authorization for a phase worker. Do not create beads yourself: record discovered follow-up work as a
`PROPOSED FOLLOW-UP:` entry via
`sase bead note sase-208.1 'PROPOSED FOLLOW-UP: <one-line summary — detail>'`; the epic's land agent triages
these into task beads. A check failure that reproduces identically on the clean base tree does not keep this bead
open: record it as a `PROPOSED FOLLOW-UP:` entry (citing any task bead that already tracks it) and close anyway;
nothing relaunches a phase left open. Before planning, check the phase's notes: if an earlier agent already
worked this phase and left it open with recorded remaining work, that remainder did not fit one agent, so author
a child epic whose phases each fit one coding agent and whose land agent closes this phase instead of another
single-agent tale unless one coder can clearly finish everything left.

## Response

Completed phase bead `sase-208.1` (`core-plan-schema`) in the linked `sase-core` checkout and closed `sase-208.1`.

### Changes Implemented (in `sase-core`)
- **Validation & schema** ([validate.rs](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/sase/repos/linked/sase-core/crates/sase_core/src/plan/validate.rs)):
  - Added `PlanTier::Legend` (`"legend"`), `is_multi_phase()`, `LEGEND_FIELDS`, and additive `ValidatedPlanWire.research` (preserving `PLAN_WIRE_SCHEMA_VERSION`).
  - Updated `plan_frontmatter_schema` so `"tier"` documents `"tale | epic | legend"`, and added `plan_frontmatter_schema("legend")` requiring `research` and `phases` (`>= 2` `xlarge` phases and required `phases[].description`), while excluding `size` and `expect_commit`.
  - Enforced `research-inert-field` warnings on `tale`/`epic`, `legend-inert-field` errors on `size`/`expect_commit` for `legend`, `legend-too-few-xlarge-phases` (`>= 2` `xlarge` phases), `legend-phase-description-missing` (error in `authoring`/`archived`, warning in `launch`), and `research_locators = refs_and_paths` Layer-1 validation (`research:*` / non-disallowed artifact refs excluding `plan`/`chop`/`tool`/`bead`/`stitch`/`patch`/`goal`/`agent`/`chat`/`bug` and unsupported fragments, plus safe relative repo paths rejecting `/`, `~/`, `..`, and `http(s)://` URLs via `research-url-not-allowed`).
  - Updated [resolver.rs](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/sase/repos/linked/sase-core/crates/sase_core/src/plan/decisions/resolver.rs) test helper `validated(...)` for the new `research` field.
- **Discovery & search** ([read.rs](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/sase/repos/linked/sase-core/crates/sase_core/src/plan/read.rs), [search.rs](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/sase/repos/linked/sase-core/crates/sase_core/src/plan/search.rs), [wire.rs](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/sase/repos/linked/sase-core/crates/sase_core/src/plan/wire.rs)):
  - Updated `plan_kind_from_tier` to recognize `"legend"` so `read_plans` and `search_plans(..., kinds=Some(&["legend"]))` classify and filter legend plans cleanly.
  - Updated `PlanWire` doc comment in [wire.rs](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/sase/repos/linked/sase-core/crates/sase_core/src/plan/wire.rs).
- **Tests** ([validate.rs](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/sase/repos/linked/sase-core/crates/sase_core/src/plan/validate.rs), [read.rs](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/sase/repos/linked/sase-core/crates/sase_core/src/plan/read.rs), [search.rs](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/sase/repos/linked/sase-core/crates/sase_core/src/plan/search.rs), [plan_validate_parity.rs](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/sase/repos/linked/sase-core/crates/sase_core/tests/integration/plan_validate_parity.rs), [tests.rs](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/sase/repos/linked/sase-core/crates/sase_core_py/src/plans/tests.rs)):
  - Added Rust unit, integration parity, and PyO3 round-trip tests covering legend validation, `research:` rules, phase rules, schema output, and plan search/discovery.

### Verification (after final edit)
- Targeted checks in `sase-core`:
  - `just fmt && just test -p sase_core plan::` — **293 passed, 0 failed**.
  - `just test -p sase_core --test integration plan_validate_parity` — **3 passed, 0 failed** (419 filtered out).
  - `just test -p sase_core_py plans::` — **14 passed, 0 failed** (476 filtered out).
- Full `sase-core` check gate:
  - `sase tool run check` (`ToolRun 47d2b737072aa291ae8073bc402cc89b`, exited `0` in `24m 24s`): `fmt-check`, `features`, `clippy`, workspace tests across all workspace crates (e.g. `sase_core` lib 6727 passed / 5 ignored and integration 422 passed, `sase_core_py` 488 passed / 2 ignored, `sase_gateway` 263 passed, `sase_macro_lsp` 244 + 24 + 1 + 1 passed, doc-tests passed), and `script-test` (`Ran 140 tests in 0.367s`, `OK`).

### Bead, Follow-Up & Finalizer
- `sase bead epic-symbols sase-208.1`: `No --epic-symbol entries for sase-208.1.`
- Recorded a `PROPOSED FOLLOW-UP:` note on `sase-208.1` for `_minimal_plan_example` in [plan_validate_render.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_23/src/sase/main/plan_validate_render.py#L112-L120), which only filters `"[]" not in field.name` and therefore emits dotted `decisions.<id>.ask` / `decisions.<id>.default` subfields at top level.
- Closed only `sase-208.1` via `sase bead close sase-208.1 --note "..."`.
- Submitted SASE final declaration (`sase final submit -`) committing `sibling:sase-core` (`repo-b72066117a97`, `"feat(plan): add PlanTier::Legend validation and plan discovery"`).
