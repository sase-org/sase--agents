# Chat History - ace-run (1p2--code)

- **TIMESTAMP:** 2026-12-20 09:43:15 EST
- **MODEL:** muse/muse-spark-1.3-contributor
- **AGENT:** 1p2--code

## Prompt

%model:@small
#gh:gh_sase-org__sase @plan:202612/rm_stitch_type_tag.md

The above plan has been reviewed and approved. Implement it now.


## Response

Implemented the approved `rm_stitch_type_tag` plan.

Agent `create_commit` messages no longer stamp `SASE_TYPE=stitch`; they carry `SASE_AGENT=` and classify via rule 3. Agent-less tracked commits keep the `TYPE=stitch` fallback, and stale `SASE_TYPE=` is stripped. Resume now rejects conflicting non-stitch `TYPE` and unexpected `PATCH` for new-style checkpoints, and clears stale automatic types through full-message `reword`. Bead relocation only stamps `TYPE=beads` when the Rust classifier returns `manual`. Docs and the type-tag contract now describe `AGENT` or `TYPE=stitch` provenance.

Changed: [runtime_tags.py](/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/src/sase/workflows/commit/runtime_tags.py), [workflow_resume.py](/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/src/sase/workflows/commit/workflow_resume.py), [relocation.py](/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/src/sase/bead/relocation.py), [vcs_log_facade.py](/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/src/sase/core/vcs_log_facade.py), [commit-workflow-orchestrator.md](/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/docs/contribute/commit-workflow-orchestrator.md), plus 9 test files.

Verified with targeted pytest runs because the full gate did not pass. `test_commit_runtime_tags_*`, `test_core_vcs_log_classify`, `test_commit_type_tag_contract`, `test_bead/test_relocation`, resume/recovery suites, publication outcomes, dispatch, git integration, workflows runner, raw commits, and sync recovery all passed. The smoke check showed `SASE_AGENT=` with no `TYPE` for agent runs and `SASE_TYPE=stitch` for the fallback. `sase tool run check` failed on 8 unrelated symvision NEW items in `ace/update_runs` files this change did not touch, so that gate remains unverified.
