# Chat History - ace-run (sase-21z.7)

- **TIMESTAMP:** 2026-12-21 13:41:11 EST
- **MODEL:** muse/muse-spark-1.3-contributor
- **AGENT:** sase-21z.7

## Prompt

%auto
#gh:gh_sase-org__sase
%id(7, clan=sase-21z, bead=sase-21z.7)
%model:@medium
%w(sase-21z.6, for_epic=false)
%w(bead=sase-21z.6)
Can you complete the work for bead sase-21z.7? The bead is already reserved for you and assigned to your agent
name: it was set to status=in_progress before you started reading this, either by the `sase bead work` launch
checkpoint or by the runtime promoting an ad-hoc wait-time claim. Do not set the status by hand. If the host
notice says the bead was already closed when this run started, the run is attached to the closed bead. Only the
host notice tells you that; if `sase bead read` shows a closed bead and no host notice said so, you copied the
wrong ID — re-copy `sase-21z.7` from this prompt before concluding anything. Check
whether the earlier work landed before redoing anything. Only when the host notice said the bead was already
closed and the work is genuinely unfinished, run `sase bead open sase-21z.7` first. Otherwise never run
`sase bead open` on your own bead: it demotes an `in_progress` bead back to `open`. To view a bead, run
`sase bead read sase-21z.7 -r "<why you need this bead>"`. Read its
description and design file with `sase bead read sase-21z.7 -r "Need the phase scope and design file"`, do the work, and close only this bead with
`sase bead close sase-21z.7 --note "<what you verified>"`. Honor the epic's DECISIONS shown by
`sase bead read`; they are final, and only memory notes they authorize may be edited. Before closing, run
`sase bead epic-symbols sase-21z.7`. If this phase still has `--epic-symbol` entries, resolve each symbol or
re-key the Justfile line to a still-open bead (the parent epic or a later phase). `sase bead close` refuses while
leftovers remain; they go stale the instant this phase closes and turn unrelated agents' `just check` red. Closing
an assigned phase bead is unaffected by the parent-close descendant guard. Do NOT close the parent epic or any ancestor plan bead. Any instruction in a phase
description or child plan to close an ancestor is preparation and evidence for that ancestor's land agent, not
authorization for a phase worker. Do not create beads yourself: record discovered follow-up work as a
`PROPOSED FOLLOW-UP:` entry via
`sase bead note sase-21z.7 'PROPOSED FOLLOW-UP: <one-line summary — detail>'`; the epic's land agent triages
these into task beads. A check failure that reproduces identically on the clean base tree does not keep this bead
open: record it as a `PROPOSED FOLLOW-UP:` entry (citing any task bead that already tracks it) and close anyway;
nothing relaunches a phase left open. Before planning, check the phase's notes: if an earlier agent already
worked this phase and left it open with recorded remaining work, that remainder did not fit one agent, so author
a child epic whose phases each fit one coding agent and whose land agent closes this phase instead of another
single-agent tale unless one coder can clearly finish everything left.

## Response

Bead `sase-21z.7` is done and closed. All three self-heal sources now feed the existing exact-delta queue instead of being dropped:

- **Capacity drift** — `_observe_machine_capacity_drift` in [`_auto_refresh_capacity.py`](src/sase/ace/tui/actions/event_refresh/_auto_refresh_capacity.py) calls the new rate-limited enqueue (16 dirs max, 60 s minimum interval) once drift repeats, and the telemetry event carries a `delta_enqueued` count.
- **Pulse bridge** — the new [`_auto_refresh_self_heal.py`](src/sase/ace/tui/actions/event_refresh/_auto_refresh_self_heal.py) converts pulse-only token drift (previously an explicit skip) into a bounded delta of 32 in-memory candidates for the pulsed project, using the new `agents_pulse_bridge_projects` token helper. It runs at the top of the agent-surface refresh, in-memory only.
- **Notification dedup** — `request_notification_agents_refresh` in [`_notification_gate_refresh.py`](src/sase/ace/tui/actions/agents/_notification_gate_refresh.py) filters resolved chain dirs against the dirty queue plus scheduled and pending delta requests, so a burst member whose ancestors are already covered schedules nothing and skips the broad fallback.
- A shared `_enqueue_agent_artifact_delta_dirs` entry point in [`_artifact_delta.py`](src/sase/ace/tui/actions/event_refresh/_artifact_delta.py) keeps one dedup, generation, and overflow path; the watcher path delegates to it with identical behavior.

Verification: 9 new tests in [`test_agents_self_heal.py`](tests/ace/tui/test_agents_self_heal.py) pass, plus 203 neighboring refresh, notification, capacity, and watcher tests. Ruff, mypy, fmt, and toobig are clean. The full `sase tool run check` is blocked only by two gates outside this diff (a stale `sase-221.3` epic-symbol entry and a docs word-budget overrun), recorded as a `PROPOSED FOLLOW-UP` on the bead; no epic symbols remain for this phase.

Declaration accepted. Bead `sase-21z.7` closed with the self-heal delta-queue work committed.
