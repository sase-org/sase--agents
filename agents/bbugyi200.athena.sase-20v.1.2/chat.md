# Chat History - ace-run (sase-20v.1.2)

- **TIMESTAMP:** 2026-12-19 09:38:42 EST
- **MODEL:** muse/muse-spark-1.3-contributor
- **AGENT:** sase-20v.1.2

## Prompt

#gh:gh_sase-org__sase
%id(2, clan=sase-20v.1, bead=sase-20v.1.2)
%model:@medium
%auto
Can you complete the work for bead sase-20v.1.2? The bead is already reserved for you and assigned to your agent
name: it was set to status=in_progress before you started reading this, either by the `sase bead work` launch
checkpoint or by the runtime promoting an ad-hoc wait-time claim. Do not set the status by hand. If the host
notice says the bead was already closed when this run started, the run is attached to the closed bead. Only the
host notice tells you that; if `sase bead read` shows a closed bead and no host notice said so, you copied the
wrong ID — re-copy `sase-20v.1.2` from this prompt before concluding anything. Check
whether the earlier work landed before redoing anything. Only when the host notice said the bead was already
closed and the work is genuinely unfinished, run `sase bead open sase-20v.1.2` first. Otherwise never run
`sase bead open` on your own bead: it demotes an `in_progress` bead back to `open`. To view a bead, run
`sase bead read sase-20v.1.2 -r "<why you need this bead>"`. Read its
description and design file with `sase bead read sase-20v.1.2 -r "Need the phase scope and design file"`, do the work, and close only this bead with
`sase bead close sase-20v.1.2 --note "<what you verified>"`. Honor the epic's DECISIONS shown by
`sase bead read`; they are final, and only memory notes they authorize may be edited. Before closing, run
`sase bead epic-symbols sase-20v.1.2`. If this phase still has `--epic-symbol` entries, resolve each symbol or
re-key the Justfile line to a still-open bead (the parent epic or a later phase). `sase bead close` refuses while
leftovers remain; they go stale the instant this phase closes and turn unrelated agents' `just check` red. Closing
an assigned phase bead is unaffected by the parent-close descendant guard. Do NOT close the parent epic or any ancestor plan bead. Any instruction in a phase
description or child plan to close an ancestor is preparation and evidence for that ancestor's land agent, not
authorization for a phase worker. Do not create beads yourself: record discovered follow-up work as a
`PROPOSED FOLLOW-UP:` entry via
`sase bead note sase-20v.1.2 'PROPOSED FOLLOW-UP: <one-line summary — detail>'`; the epic's land agent triages
these into task beads. A check failure that reproduces identically on the clean base tree does not keep this bead
open: record it as a `PROPOSED FOLLOW-UP:` entry (citing any task bead that already tracks it) and close anyway;
nothing relaunches a phase left open. Before planning, check the phase's notes: if an earlier agent already
worked this phase and left it open with recorded remaining work, that remainder did not fit one agent, so author
a child epic whose phases each fit one coding agent and whose land agent closes this phase instead of another
single-agent tale unless one coder can clearly finish everything left.

## Response

Done. Phase `sase-20v.1.2` is implemented in sase-core and closed.

What landed:
- Create mutations now accept an optional `initial_attachments` manifest, validated before persistence and carried through the `NoteAppended` event and returned note in one commit. Empty and legacy cases behave as before.
- Added a narrow trusted-host task-image import decision: only a host caller with owner authorization, a known writer, a verified image probe, and a clean read can publish. Agents, unknown destinations, sensitive paths, scan hits, and over-cap public bytes all refuse, and private targets stay private.
- Exposed `bead_create_supports_initial_attachments` so Python can detect the capability before writing.

Verification: `sase_core` (6718) and `sase_core_py` (496) suites pass, including the new replay, validation, and allow/deny tests. The full gate stays red on 13 `sase_gateway` federation-worker tests that fail identically on the clean base tree, so I recorded that as a follow-up and closed anyway.
