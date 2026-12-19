# Chat History - ace-run (sase-20v.1.4)

- **TIMESTAMP:** 2026-12-19 10:32:00 EST
- **MODEL:** grok/grok-4.6
- **AGENT:** sase-20v.1.4

## Prompt

%auto
#gh:gh_sase-org__sase
%id(4, clan=sase-20v.1, bead=sase-20v.1.4)
%model:@medium
%w(sase-20v.1.1, for_epic=false)
%w(bead=sase-20v.1.1)
Can you complete the work for bead sase-20v.1.4? The bead is already reserved for you and assigned to your agent
name: it was set to status=in_progress before you started reading this, either by the `sase bead work` launch
checkpoint or by the runtime promoting an ad-hoc wait-time claim. Do not set the status by hand. If the host
notice says the bead was already closed when this run started, the run is attached to the closed bead. Only the
host notice tells you that; if `sase bead read` shows a closed bead and no host notice said so, you copied the
wrong ID — re-copy `sase-20v.1.4` from this prompt before concluding anything. Check
whether the earlier work landed before redoing anything. Only when the host notice said the bead was already
closed and the work is genuinely unfinished, run `sase bead open sase-20v.1.4` first. Otherwise never run
`sase bead open` on your own bead: it demotes an `in_progress` bead back to `open`. To view a bead, run
`sase bead read sase-20v.1.4 -r "<why you need this bead>"`. Read its
description and design file with `sase bead read sase-20v.1.4 -r "Need the phase scope and design file"`, do the work, and close only this bead with
`sase bead close sase-20v.1.4 --note "<what you verified>"`. Honor the epic's DECISIONS shown by
`sase bead read`; they are final, and only memory notes they authorize may be edited. Before closing, run
`sase bead epic-symbols sase-20v.1.4`. If this phase still has `--epic-symbol` entries, resolve each symbol or
re-key the Justfile line to a still-open bead (the parent epic or a later phase). `sase bead close` refuses while
leftovers remain; they go stale the instant this phase closes and turn unrelated agents' `just check` red. Closing
an assigned phase bead is unaffected by the parent-close descendant guard. Do NOT close the parent epic or any ancestor plan bead. Any instruction in a phase
description or child plan to close an ancestor is preparation and evidence for that ancestor's land agent, not
authorization for a phase worker. Do not create beads yourself: record discovered follow-up work as a
`PROPOSED FOLLOW-UP:` entry via
`sase bead note sase-20v.1.4 'PROPOSED FOLLOW-UP: <one-line summary — detail>'`; the epic's land agent triages
these into task beads. A check failure that reproduces identically on the clean base tree does not keep this bead
open: record it as a `PROPOSED FOLLOW-UP:` entry (citing any task bead that already tracks it) and close anyway;
nothing relaunches a phase left open. Before planning, check the phase's notes: if an earlier agent already
worked this phase and left it open with recorded remaining work, that remainder did not fit one agent, so author
a child epic whose phases each fit one coding agent and whose land agent closes this phase instead of another
single-agent tale unless one coder can clearly finish everything left.

## Response

I'll start by reading the phase bead, its design file, and the skills this work depends on.

I'll pull the bead, its design, and the memory notes that govern this phase.

The bead is in progress. Next I’ll load the full description, design file, and parent epic so I can see what already landed.

The snapshot phase lives in sase-bob. I’ll open that repo and check whether any of this work already landed.

sase-bob is open. I’ll read its agent instructions and inspect the snapshot-related code next.

I'll inspect the export-phase image API, `BeadDraft`, and the current draft tests so the snapshot work can match those contracts.

I’ll implement the typed image client and the shared snapshot projection next, leaving Drafter’s live path on the current no-note default.

The client is in place. Next I’ll add the shared snapshot projection in `draft.py`.

I'll pick up the snapshot work from the last turn: confirm what's already in the tree, then run checks and close only `sase-20v.1.4`.

I'll read the required memory notes and reopen sase-bob so I can inspect the in-progress snapshot work.

The bead is still in progress. Next I’ll inspect the snapshot implementation and the rest of the phase description.

The projection is in place. I’ll review the remaining client, models, and tests next, then run the check.

I’ll keep generated labels from being stripped when a vault basename collides, then add the missing coverage tests.

The fixture PNG hash checks out. Next I’ll format, then run the sase-bob check.

The venv pulled PyPI sase, so I’ll reinstall it from this workspace and the linked sase-core checkout.

Research tests need a source-built `sase-core-rs`. I’ll reinstall the sase-bob venv from this workspace and the linked core.

The research tests still fail after the source core rebuild. I’ll check whether they already fail on the clean base tree.

The snapshot work is complete in sase-bob. I’ll submit the commit declaration next.

Closed **sase-20v.1.4**. sase-bob now has a typed image client and a shared note/image snapshot for first drafts and redos.

The live Drafter path still quotes only the title and open requirements. Pass `projection=` from `prepare_bead_projection` to include notes and image labels. Dispatch (phase 6) is what wires that in.

**What landed in sase-bob**
- `BobClient.request_image` plus `RequestImage` / `ImagePosition`, with identity, digest, index, bounds, and payload redaction
- `prepare_bead_projection` / `load_task_images`: notes in source order inside the existing quote fence, `image-N.png` labels, content-addressed manifest, `@attachment:` initial note
- Old Bob still drafts text-only tasks; image tasks fail closed with `BobImageUnavailableError`
- Fixture tests for nested, signed, repeated, long, and >12 notes, images, links, and fail-closed export

**Checks**
Lint, mypy, and 90% coverage passed. `sase tool run check` still fails the same seven `research_swarm_unavailable` unit tests as clean main; that is already **sase-20u**, recorded as a `PROPOSED FOLLOW-UP` on this phase.

Parent epic **sase-20v.1** is still open for the land agent.
