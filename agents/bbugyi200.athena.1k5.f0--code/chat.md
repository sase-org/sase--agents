# Chat History - ace-run (1k5.f0--code)

- **TIMESTAMP:** 2026-12-05 13:29:03 EST
- **MODEL:** muse/muse-spark-1.3-contributor
- **AGENT:** 1k5.f0--code

# Monitor handoff

This agent delegated the remaining work to a monitor turn.
Monitor ID: qpsw5vxegk0z
Inspect with: sase monitor show qpsw5vxegk0z
Monitor turn: 1k5.f0--mon
Directory: /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10

Command:

```sh
sase tool run check
```

Reason:

Finish check join for unobserved_sidecar_cutover implementation

Next action:

The sase check run has finished. Read it with sase tool show RUN -l. If check passed, run plugin check: sase repo open sase-research-artifacts then sase tool run check there. Fix any failures, then submit via /sase_final with commit decisions for sase and sase-research-artifacts repos.


## Prompt

%model:@medium
#gh:gh_sase-org__sase @plan:202612/unobserved_sidecar_cutover.md

The above plan has been reviewed and approved. Implement it now.


## Response

Implemented the approved `202612/unobserved_sidecar_cutover.md` plan in both repos.

Sase repo changes:
- [cutover state](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/src/sase/sdd/_artifact_link_cutover_state.py): `inspect_artifact_link_cutover_markers` now skips roots that are not directories, records `unobserved_roles`, and passes only observed roots to the Rust reducer. All-absent stays `none`.
- [store core](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/src/sase/sdd/_artifact_link_store_core.py): imported-branch proof now requires an observed (cloned) root via `_observed_sidecar_root`.
- [row reads](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/src/sase/sdd/_artifact_link_store_rows.py): `load_artifact_rows` skips legacy reads from unobserved roots.
- [sidecar writes](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/src/sase/sdd/_artifact_link_store_sidecar.py): legacy `links/` writes to a missing clone now fail with `run sase repo open <role>` instead of creating directories.
- [outbox drain](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/src/sase/sdd/_artifact_link_outbox_drain.py) and [link health](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/src/sase/artifact_cli/_link_health_tables.py): unobserved roots are skipped, returning no rows/proof.
- [doctor](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/src/sase/doctor/checks_artifact_links.py): cutover check reports `unobserved_roles` and appends `(not cloned here: …)` on OK; straggler scan skips unobserved; fixed four parenthesized-string `next_steps` to one-item tuples.
- [diagnostics](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/src/sase/diagnostics/models.py): `DiagnosticCheck` wraps bare-string `details`/`next_steps` into one-item tuples.
- [import](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/src/sase/sdd/_artifact_link_import_apply.py): preview computes progress read-only and returns `already_imported=True` when complete. [CLI print](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/src/sase/artifact_cli/link_import.py) now prints `state: already imported; nothing to apply`. [Import plan](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/src/sase/sdd/_artifact_link_import_plan.py): missing marker roots raise `needs every document sidecar cloned`.

Plugin repo (`sase-research-artifacts`):
- `research_plan.md` step 8 now treats the link as optional lineage, drops it on any `links:`/link-store failure, names the report label in the body, and forbids `import-indexes` repair.
- `docs/macros.md` and `test_macro_loading.py` updated to pin the fallback.

Tests observed passing with `.venv/bin/python -m pytest` (10 passed):
- New [cutover_unobserved](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/tests/sdd/test_artifact_link_cutover_unobserved.py): imported-with-absent, present-without-marker stays incomplete, both-absent none, research-only row survives rebuild, inlet succeeds with unobserved research.
- Doctor unobserved-OK and next-steps serialization; import preview `already_imported` and not-cloned error; CLI already-imported print.

Full `sase tool run check` (run `6e4f6ee1ab5faf521577881fc3222b5d`) was still running after 8m30s, so I joined it to staged verify monitor `qpsw5v` with the plugin-check follow-up. Work is carried uncommitted into that successor; it will verify and commit:
- sase: `fix(artifact-links): treat uncloned sidecars as unobserved in cutover checks`
- sase-research-artifacts: `fix(research): never block a plan on its optional lineage link`
