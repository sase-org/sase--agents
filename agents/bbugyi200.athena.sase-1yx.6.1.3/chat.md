# Chat History - ace-run (sase-1yx.6.1.3)

- **TIMESTAMP:** 2026-12-16 12:09:54 EST
- **MODEL:** muse/muse-spark-1.3-contributor
- **AGENT:** sase-1yx.6.1.3

## Prompt

#gh:gh_sase-org__sase
%id(3, clan=sase-1yx.6.1, bead=sase-1yx.6.1.3)
%model:@medium
%auto
Can you complete the work for bead sase-1yx.6.1.3? The bead is already reserved for you and assigned to your agent
name: it was set to status=in_progress before you started reading this, either by the `sase bead work` launch
checkpoint or by the runtime promoting an ad-hoc wait-time claim. Do not set the status by hand. If the host
notice says the bead was already closed when this run started, the run is attached to the closed bead. Only the
host notice tells you that; if `sase bead read` shows a closed bead and no host notice said so, you copied the
wrong ID — re-copy `sase-1yx.6.1.3` from this prompt before concluding anything. Check
whether the earlier work landed before redoing anything. Only when the host notice said the bead was already
closed and the work is genuinely unfinished, run `sase bead open sase-1yx.6.1.3` first. Otherwise never run
`sase bead open` on your own bead: it demotes an `in_progress` bead back to `open`. To view a bead, run
`sase bead read sase-1yx.6.1.3 -r "<why you need this bead>"`. Read its
description and design file with `sase bead read sase-1yx.6.1.3 -r "Need the phase scope and design file"`, do the work, and close only this bead with
`sase bead close sase-1yx.6.1.3 --note "<what you verified>"`. Honor the epic's DECISIONS shown by
`sase bead read`; they are final, and only memory notes they authorize may be edited. Before closing, run
`sase bead epic-symbols sase-1yx.6.1.3`. If this phase still has `--epic-symbol` entries, resolve each symbol or
re-key the Justfile line to a still-open bead (the parent epic or a later phase). `sase bead close` refuses while
leftovers remain; they go stale the instant this phase closes and turn unrelated agents' `just check` red. Closing
an assigned phase bead is unaffected by the parent-close descendant guard. Do NOT close the parent epic or any ancestor plan bead. Any instruction in a phase
description or child plan to close an ancestor is preparation and evidence for that ancestor's land agent, not
authorization for a phase worker. Do not create beads yourself: record discovered follow-up work as a
`PROPOSED FOLLOW-UP:` entry via
`sase bead note sase-1yx.6.1.3 'PROPOSED FOLLOW-UP: <one-line summary — detail>'`; the epic's land agent triages
these into task beads. A check failure that reproduces identically on the clean base tree does not keep this bead
open: record it as a `PROPOSED FOLLOW-UP:` entry (citing any task bead that already tracks it) and close anyway;
nothing relaunches a phase left open. Before planning, check the phase's notes: if an earlier agent already
worked this phase and left it open with recorded remaining work, that remainder did not fit one agent, so author
a child epic whose phases each fit one coding agent and whose land agent closes this phase instead of another
single-agent tale unless one coder can clearly finish everything left.

## Response

Done. Bead `sase-1yx.6.1.3` is complete.

Implemented the core-return contract in `sase-core`: `BeadReturnWire` with outcome/summary/verify plus evidence XOR `no_evidence` and provenance stamps, `IssueWire.return_record` serialized as `return`, immutable `close_requires_return` stamp set at create, `TaskTypeSpecWire.close.require_evidence` with digest and snapshot support, `record_bead_return` mutation with `ReturnRecorded` events and replay, `done`-close refusal with `close_requires_return` on plain/close-with-note/provenance/batch paths, delegated-parent withholding with an explanatory note, and `BeadActionRequestWire`/`FinalizerBeadDecisionWire` return facts enforced in `decide_close`.

Added Python binding `bead_record_return`, bumped the read-model reducer, and covered plain close, note/provenance, multi-target batch, force exemption, re-close idempotency, delegated withholding, and `decide_close` with Rust tests.

Verified with `sase tool run check` in `sase-core` (succeeded, exit 0, 20m). `sase bead epic-symbols` shows no leftovers. Closed the phase bead with verification note; final declaration submitted with `keep` since the linked repo can't close.
