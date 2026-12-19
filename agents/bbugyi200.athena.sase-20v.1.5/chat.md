# Chat History - ace-run (sase-20v.1.5)

- **TIMESTAMP:** 2026-12-19 11:50:44 EST
- **MODEL:** muse/muse-spark-1.3-contributor
- **AGENT:** sase-20v.1.5

## Prompt

%auto
#gh:gh_sase-org__sase
%id(5, clan=sase-20v.1, bead=sase-20v.1.5)
%model:@medium
%w(sase-20v.1.3,sase-20v.1.4, for_epic=false)
%w(bead=sase-20v.1.3)
%w(bead=sase-20v.1.4)
Can you complete the work for bead sase-20v.1.5? The bead is already reserved for you and assigned to your agent
name: it was set to status=in_progress before you started reading this, either by the `sase bead work` launch
checkpoint or by the runtime promoting an ad-hoc wait-time claim. Do not set the status by hand. If the host
notice says the bead was already closed when this run started, the run is attached to the closed bead. Only the
host notice tells you that; if `sase bead read` shows a closed bead and no host notice said so, you copied the
wrong ID — re-copy `sase-20v.1.5` from this prompt before concluding anything. Check
whether the earlier work landed before redoing anything. Only when the host notice said the bead was already
closed and the work is genuinely unfinished, run `sase bead open sase-20v.1.5` first. Otherwise never run
`sase bead open` on your own bead: it demotes an `in_progress` bead back to `open`. To view a bead, run
`sase bead read sase-20v.1.5 -r "<why you need this bead>"`. Read its
description and design file with `sase bead read sase-20v.1.5 -r "Need the phase scope and design file"`, do the work, and close only this bead with
`sase bead close sase-20v.1.5 --note "<what you verified>"`. Honor the epic's DECISIONS shown by
`sase bead read`; they are final, and only memory notes they authorize may be edited. Before closing, run
`sase bead epic-symbols sase-20v.1.5`. If this phase still has `--epic-symbol` entries, resolve each symbol or
re-key the Justfile line to a still-open bead (the parent epic or a later phase). `sase bead close` refuses while
leftovers remain; they go stale the instant this phase closes and turn unrelated agents' `just check` red. Closing
an assigned phase bead is unaffected by the parent-close descendant guard. Do NOT close the parent epic or any ancestor plan bead. Any instruction in a phase
description or child plan to close an ancestor is preparation and evidence for that ancestor's land agent, not
authorization for a phase worker. Do not create beads yourself: record discovered follow-up work as a
`PROPOSED FOLLOW-UP:` entry via
`sase bead note sase-20v.1.5 'PROPOSED FOLLOW-UP: <one-line summary — detail>'`; the epic's land agent triages
these into task beads. A check failure that reproduces identically on the clean base tree does not keep this bead
open: record it as a `PROPOSED FOLLOW-UP:` entry (citing any task bead that already tracks it) and close anyway;
nothing relaunches a phase left open. Before planning, check the phase's notes: if an earlier agent already
worked this phase and left it open with recorded remaining work, that remainder did not fit one agent, so author
a child epic whose phases each fit one coding agent and whose land agent closes this phase instead of another
single-agent tale unless one coder can clearly finish everything left.

## Response

Done. Bead [sase-20v.1.5](https://github.com/sase-org/sase--beads/blob/main/pages/sase-20v/sase-20v.1.5.md) is closed.

I built the store phase in sase-bob so a frozen snapshot becomes one complete bead with its images: `BeadDraft`/`BeadRecord` now carry the generated initial note and attachment manifest with name/digest/size/audience recovery comparison, `draft_in_store` writes notes plus `initial_attachments` in a single mutation, `SaseDirectory.beads_store` resolves the destination beads store freshly, and a new `store.py` adapter prepares the whole set before any upload, uploads outside the lock with content-addressed reuse, and verifies bytes before any claim. Transient errors retry on the same reservation; permanent ones hold with a safe reason.

Verification: 19 new `test_store.py` tests and a create-with-manifest contract test pass, plus the existing non-contract suites (43 passed). Ruff is clean and the new code is mypy-clean. Three failures reproduce identically on the clean tree, so I recorded them as `PROPOSED FOLLOW-UP` entries and closed anyway: two research draft/reclaim tests with empty ledger unpacks, and one mode-visibility scan assertion. Dispatch wiring stays for phase 1.6.
