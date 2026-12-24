# Chat History - ace-run (sase-24e.1.4)

- **TIMESTAMP:** 2026-12-24 02:36:10 EST
- **MODEL:** claude/opus
- **AGENT:** sase-24e.1.4

## Prompt

%auto
#gh:gh_sase-org__sase
%id(4, clan=sase-24e.1, bead=sase-24e.1.4)
%model:@small
%w(sase-24e.1.2, for_epic=false)
%w(bead=sase-24e.1.2)
Can you complete the work for bead sase-24e.1.4? The bead is already reserved for you and assigned to your agent
name: it was set to status=in_progress before you started reading this, either by the `sase bead work` launch
checkpoint or by the runtime promoting an ad-hoc wait-time claim. Do not set the status by hand. If the host
notice says the bead was already closed when this run started, the run is attached to the closed bead. Only the
host notice tells you that; if `sase bead read` shows a closed bead and no host notice said so, you copied the
wrong ID — re-copy `sase-24e.1.4` from this prompt before concluding anything. Check
whether the earlier work landed before redoing anything. Only when the host notice said the bead was already
closed and the work is genuinely unfinished, run `sase bead open sase-24e.1.4` first. Otherwise never run
`sase bead open` on your own bead: it demotes an `in_progress` bead back to `open`. To view a bead, run
`sase bead read sase-24e.1.4 -r "<why you need this bead>"`. Read its
description and design file with `sase bead read sase-24e.1.4 -r "Need the phase scope and design file"`, do the work, and close only this bead with
`sase bead close sase-24e.1.4 --note "<what you verified>"`. If SASE says your bead changed, read it before you
continue. Honor the epic's DECISIONS shown by `sase bead read`; they are final, and only memory notes they
authorize may be edited. Before closing, run
`sase bead epic-symbols sase-24e.1.4`. If this phase still has `--epic-symbol` entries, resolve each symbol or
re-key the Justfile line to a still-open bead (the parent epic or a later phase). `sase bead close` refuses while
leftovers remain; they go stale the instant this phase closes and turn unrelated agents' `just check` red. Closing
an assigned phase bead is unaffected by the parent-close descendant guard. Do NOT close the parent epic or any ancestor plan bead. Any instruction in a phase
description or child plan to close an ancestor is preparation and evidence for that ancestor's land agent, not
authorization for a phase worker. Do not create beads yourself: record discovered follow-up work as a
`PROPOSED FOLLOW-UP:` entry via
`sase bead note sase-24e.1.4 'PROPOSED FOLLOW-UP: <one-line summary — detail>'`; the epic's land agent triages
these into task beads. A check failure that reproduces identically on the clean base tree does not keep this bead
open: record it as a `PROPOSED FOLLOW-UP:` entry (citing any task bead that already tracks it) and close anyway;
nothing relaunches a phase left open. Before planning, check the phase's notes: if an earlier agent already
worked this phase and left it open with recorded remaining work, that remainder did not fit one agent, so author
a child epic whose phases each fit one coding agent and whose land agent closes this phase instead of another
single-agent tale unless one coder can clearly finish everything left.

## Response

I've read the design and the existing write guard. Next I'm looking at how each write path calls it, including `bob props update`, which skips it today.

The shared guard sees whole-file before and after text, so I'm adding the property check there and calling the same guard from `bob props update`, for dry runs and under the lock.

136 library tests and the docs gate pass. One case in my new CLI test hit `prop_verify_failed` before reaching the guard. The binary is already built, so I can find which one without recompiling.

The full gate and the docs gate both pass on the current base. I'll confirm the new tests really ran, remove my scratch files, and load the finalizer steps.

All 11,214 library tests passed in the gate, including my five new ones. I'm closing the bead with a note for the settings-row phase, then declaring the commit.

Agents can no longer add, change or remove `agent_instructions` through bob's shared writers or `bob props update`. The work is finished in `bob-cli` and I closed `sase-24e.1.4`; the host commits the change when this turn ends.

**What changed**
- **Shared guard:** if an agent is running, a write that touches the property in any note is refused. This includes values bob can't read and values set through a YAML alias.
- **`bob props update`:** it had no agent guard before. It now uses the shared one for dry runs and for the locked write.
- **Refusal:** it reuses `agent_request_refused`. The message is "agents cannot change `agent_instructions` — ask Bryan to edit it", and it never repeats the instructions.
- **Still allowed for agents:** moving, renaming or archiving a whole note with its instructions unchanged, and moving the property up or down within a note. Adding or removing an empty `agent_instructions:` key is also allowed, because an empty value gives agents no instructions.
- **Docs:** they now say this only stops bob's own commands. An agent editing the file directly is held back only by the rule against editing the vault.

**Checks:** `sase tool run check` and `just docs-check` both passed. One unrelated commit reached `bob-cli` master while the gate was running. It touches none of the same files, and I didn't rerun the gate on top of it.

**Existing bug, noted for the land agent:** `bob props update` can't replace a block list with `null` or with new YAML, for people as well as agents, on any property. This matters for the settings row and card editor, because the YAML stage is where an unreadable instructions list would be repaired. I recorded it on the bead as a proposed follow-up.
