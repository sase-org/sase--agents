# Chat History - ace-run (sase-205.3.3)

- **TIMESTAMP:** 2026-12-18 17:46:03 EST
- **MODEL:** agy/gemini-4-hydrogen-xhigh
- **AGENT:** sase-205.3.3

## Prompt

%auto
#gh:gh_sase-org__sase
%id(3, clan=sase-205.3, bead=sase-205.3.3)
%model:@medium
%w(sase-205.3.1,sase-205.3.2, for_epic=false)
%w(bead=sase-205.3.1)
%w(bead=sase-205.3.2)
Can you complete the work for bead sase-205.3.3? The bead is already reserved for you and assigned to your agent
name: it was set to status=in_progress before you started reading this, either by the `sase bead work` launch
checkpoint or by the runtime promoting an ad-hoc wait-time claim. Do not set the status by hand. If the host
notice says the bead was already closed when this run started, the run is attached to the closed bead. Only the
host notice tells you that; if `sase bead read` shows a closed bead and no host notice said so, you copied the
wrong ID — re-copy `sase-205.3.3` from this prompt before concluding anything. Check
whether the earlier work landed before redoing anything. Only when the host notice said the bead was already
closed and the work is genuinely unfinished, run `sase bead open sase-205.3.3` first. Otherwise never run
`sase bead open` on your own bead: it demotes an `in_progress` bead back to `open`. To view a bead, run
`sase bead read sase-205.3.3 -r "<why you need this bead>"`. Read its
description and design file with `sase bead read sase-205.3.3 -r "Need the phase scope and design file"`, do the work, and close only this bead with
`sase bead close sase-205.3.3 --note "<what you verified>"`. Honor the epic's DECISIONS shown by
`sase bead read`; they are final, and only memory notes they authorize may be edited. Before closing, run
`sase bead epic-symbols sase-205.3.3`. If this phase still has `--epic-symbol` entries, resolve each symbol or
re-key the Justfile line to a still-open bead (the parent epic or a later phase). `sase bead close` refuses while
leftovers remain; they go stale the instant this phase closes and turn unrelated agents' `just check` red. Closing
an assigned phase bead is unaffected by the parent-close descendant guard. Do NOT close the parent epic or any ancestor plan bead. Any instruction in a phase
description or child plan to close an ancestor is preparation and evidence for that ancestor's land agent, not
authorization for a phase worker. Do not create beads yourself: record discovered follow-up work as a
`PROPOSED FOLLOW-UP:` entry via
`sase bead note sase-205.3.3 'PROPOSED FOLLOW-UP: <one-line summary — detail>'`; the epic's land agent triages
these into task beads. A check failure that reproduces identically on the clean base tree does not keep this bead
open: record it as a `PROPOSED FOLLOW-UP:` entry (citing any task bead that already tracks it) and close anyway;
nothing relaunches a phase left open. Before planning, check the phase's notes: if an earlier agent already
worked this phase and left it open with recorded remaining work, that remainder did not fit one agent, so author
a child epic whose phases each fit one coding agent and whose land agent closes this phase instead of another
single-agent tale unless one coder can clearly finish everything left.

## Response

Completed bead `sase-205.3.3` (`linked`: "Fix per-request legacy lookup and prove linked recovery end to end").

### Summary of Changes

1. **Order-independent legacy `research` lookup**
   - Updated `stale_requested_revision_rows` in [publication_completion.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_25/src/sase/agents_sync/publication_completion.py) using `_read_exact_hood_snapshot` and separate authority/observation caches.
   - Added unit coverage in [test_publication_completion.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_25/tests/agents_sync/test_publication_completion.py).

2. **Disjoint routing, queue/outbox contracts, and `PublicationDrainTimedOut` propagation**
   - Added and exported `in_publication_hood` in [publication_hoods.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_25/src/sase/agents_sync/publication_hoods.py) and wired [_publication_legacy_split.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_25/src/sase/agents_sync/_publication_legacy_split.py) to use it.
   - Normalized `dismissed_summary_in_requested_hoods` (`None` when attributes are empty), normalized `_indexed_record_raw_name`, and ensured `PublicationDrainTimedOut` re-raises across [inventory_scope.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_25/src/sase/agents_sync/inventory_scope.py), [inventory_history.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_25/src/sase/agents_sync/inventory_history.py), [inventory_reuse.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_25/src/sase/agents_sync/inventory_reuse.py), [inventory_io.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_25/src/sase/agents_sync/inventory_io.py), and [publication_outbox_serialization.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_25/src/sase/agents_sync/publication_outbox_serialization.py).
   - Updated and added test coverage in [test_publication_hoods.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_25/tests/agents_sync/test_publication_hoods.py), [test_inventory_history.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_25/tests/agents_sync/test_inventory_history.py), [test_inventory_scope.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_25/tests/agents_sync/test_inventory_scope.py), [test_inventory_drain_timeout.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_25/tests/agents_sync/test_inventory_drain_timeout.py), [test_enqueue.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_25/tests/agents_sync/test_commit_publication_queue/test_enqueue.py), [test_prompt_archive_publish.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_25/tests/agents_sync/test_prompt_archive_publish.py), [test_schema.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_25/tests/agents_sync/test_publication_outbox/test_schema.py), and [test_queue.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_25/tests/agents_sync/test_publication_outbox/test_queue.py).

3. **Real bare-remote `sync_agents(..., retry_retired=True)` E2E tests**
   - Added end-to-end recovery, quarantine, prompt-grace, withholding, push-failure/rejection, missing-revision, and bounded-selection tests in [test_retry_retired.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_25/tests/agents_sync/test_git_sync_outbox/test_retry_retired.py), with setup helpers extracted to [_real_sync_helpers.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_25/tests/agents_sync/test_git_sync_outbox/_real_sync_helpers.py).

4. **Operator documentation**
   - Updated [hood-sync.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_25/docs/reference/agents/hood-sync.md) to document the owner-local split, legacy read and write size limits, coordinated writer upgrade, full-sync linked request selection, and targeted-cap reconciliation via `sase agent sync -p <project>`, staying within the page word budget.

### Verification & Finalization

- `just fix`: passed.
- `.venv/bin/pytest tests/test_macro_terminology.py tests/agents_sync/test_git_sync_outbox/test_retry_retired.py tests/agents_sync/test_inventory_scope.py tests/agents_sync/test_inventory_drain_timeout.py -q`: `39 passed in 21.38s`.
- `.venv/bin/toobig tests/agents_sync 1000 850 700`: all edited/created files are under the 1000-line limit (`test_retry_retired.py` 891 lines, `_real_sync_helpers.py` 203 lines, `test_inventory_scope.py` 939 lines, `test_inventory_drain_timeout.py` 121 lines; pre-existing untouched `test_publication_replay_recovery.py` at 1205 lines remains).
- `sase tool run check` (`960ba5ad4bf1a110176f4d07ba64bdff`): exited `0` (`854405ms`), passing all format, lint (`ruff`, `mypy`, `feature flags`, `pyscripts`, `test waits`, `shared utilities`, `eager annotations`, `changelog`, `patch/stitch terminology`, `symvision`, `docs contract`, `SASE validation`, `committed plans`), `docs (build + links)`, and `test (scoped)` (`494` of `6219` test files selected).
- `sase bead epic-symbols sase-205.3.3`: none remaining.
- `sase bead close sase-205.3.3`: closed.
- `sase final submit`: accepted for `commit` with `bead_action: "close"` on `repo-95913aa591a3`.
