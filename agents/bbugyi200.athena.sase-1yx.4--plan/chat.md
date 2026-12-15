# Chat History - ace-run (sase-1yx.4--plan)

- **TIMESTAMP:** 2026-12-15 16:19:51 EST
- **MODEL:** claude/opus
- **AGENT:** sase-1yx.4--plan

**Plan:** /home/bryan/.sase/plans/202612/bob_loop_epic2_dispatch.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/bob_loop_epic2_dispatch.md`

> - **PARENT:** [202612/bob_loop_umbrella.md](202612/bob_loop_umbrella.md)
> # Bob loop epic 2 · `#agent` dispatch
> This epic is the child of phase `sase-1yx.4` of the umbrella epic `sase-1yx`
> (`plan:202612/bob_loop_umbrella.md`). Closing this epic closes `sase-1yx.4`
> automatically. The umbrella's `rollout-2` phase (`sase-1yx.5`) installs and enables what
> this epic lands, using the `ROLLOUT MANIFEST` this epic's land agent writes.
> ## What Bryan gets (after rollout-2, not before)
> 1. He tags an open task in a dispatchable project with `#agent` (typed, or captured with
>    `%o:agent`).
> 2. Within about two minutes (device sync excluded), the tag has become

*See full plan file for details.*

## Prompt

%auto
#gh:gh_sase-org__sase
%id(4, clan=sase-1yx, bead=sase-1yx.4)
%model:@xlarge
%w(sase-1yx.1, for_epic=false)
%w(bead=sase-1yx.1)
Can you complete the work for bead sase-1yx.4? The bead is already reserved for you and assigned to your agent
name: it was set to status=in_progress before you started reading this, either by the `sase bead work` launch
checkpoint or by the runtime promoting an ad-hoc wait-time claim. Do not set the status by hand. If the host
notice says the bead was already closed when this run started, the run is attached to the closed bead. Only the
host notice tells you that; if `sase bead read` shows a closed bead and no host notice said so, you copied the
wrong ID — re-copy `sase-1yx.4` from this prompt before concluding anything. Check
whether the earlier work landed before redoing anything. Only when the host notice said the bead was already
closed and the work is genuinely unfinished, run `sase bead open sase-1yx.4` first. Otherwise never run
`sase bead open` on your own bead: it demotes an `in_progress` bead back to `open`. To view a bead, run
`sase bead read sase-1yx.4 -r "<why you need this bead>"`. Read its
description and design file with `sase bead read sase-1yx.4 -r "Need the phase scope and design file"`, do the work, and close only this bead with
`sase bead close sase-1yx.4 --note "<what you verified>"`. Honor the epic's DECISIONS shown by
`sase bead read`; they are final, and only memory notes they authorize may be edited. Before closing, run
`sase bead epic-symbols sase-1yx.4`. If this phase still has `--epic-symbol` entries, resolve each symbol or
re-key the Justfile line to a still-open bead (the parent epic or a later phase). `sase bead close` refuses while
leftovers remain; they go stale the instant this phase closes and turn unrelated agents' `just check` red. Closing
an assigned phase bead is unaffected by the parent-close descendant guard. Do NOT close the parent epic or any ancestor plan bead. Any instruction in a phase
description or child plan to close an ancestor is preparation and evidence for that ancestor's land agent, not
authorization for a phase worker. Do not create beads yourself: record discovered follow-up work as a
`PROPOSED FOLLOW-UP:` entry via
`sase bead note sase-1yx.4 'PROPOSED FOLLOW-UP: <one-line summary — detail>'`; the epic's land agent triages
these into task beads. A check failure that reproduces identically on the clean base tree does not keep this bead
open: record it as a `PROPOSED FOLLOW-UP:` entry (citing any task bead that already tracks it) and close anyway;
nothing relaunches a phase left open. Before planning, check the phase's notes: if an earlier agent already
worked this phase and left it open with recorded remaining work, that remainder did not fit one agent, so author
a child epic whose phases each fit one coding agent and whose land agent closes this phase instead of another
single-agent tale unless one coder can clearly finish everything left.
Think this through thoroughly and create a plan using your `/sase_plan` skill. Choose and author the appropriate
tier, validate and revalidate until it passes, then submit it with `sase plan propose` (as the skill instructs)
before making any file changes.


## Response

Reading the epic's sibling phases (prep's close note, any discovered issues) before planning.

Now loading the planning skill.

Re-verifying live contracts before planning (rule 5). Opening the fenced repos.

Spawning four parallel read-only explorers to verify the live contracts in bob-cli, sase-bob, bob-plugins, and the sase APIs the bridge must call.

Child epic proposed from this phase becomes `sase-1yx.4.1`, and closing it cascades to close this phase. Quickly verifying a few API names I'll cite in the plan.

I have enough verified facts. Now writing the child epic plan.

Plan validates. Tightening three spots before proposing: the auto-trip causes need runtime-detectable definitions, and the restored-tag rule needs to cover a line that lost its block ID.

Validation passes. Proposing the child epic.

Staged. Checking the working tree before declaring.

I've proposed loop epic 2 (`#agent` dispatch) as a 12-phase child epic under `sase-1yx.4`, and the proposal is staged. Once approved, which happens automatically under `child_plans = auto`, it becomes `sase-1yx.4.1`. Closing that child epic will close `sase-1yx.4` through the phase cascade, so I left this bead open and didn't run `sase bead close` or `epic-symbols`. This turn changed and committed no repository files, as the umbrella's rule 11 intends for planner turns.

**What the code showed (rule 5).** I re-checked epic 1's handover against the current code, and several pieces dispatch needs don't exist yet:
- **bob-cli:** there is no `agents.writer` pin, no request ID, and no occurrence or note-revision field. No verb can write `claimed`, `queued`, `held` or `needs_you`. There is no `bob agents refuse`.
- **sase-bob:** `scan` has no live mode. Routing never detects an ambiguous match and treats an unknown store as public.
- **sase (no changes, but this shapes the bridge):** creating a bead from Python skips the `agent_creatable: false` check, so the bridge has to validate fields itself. A routine can create a custom gate, but can't use a gate's failed or timeout branches.
- **Already partly done:** a recent bob-plugins commit fixed most of dev-g. Only task-status-cycler still leaks agent links into its text.

**The phases.**

| Repo | Phases |
| --- | --- |
| bob-cli | `bob-anchor` (writer pin, twin-safe anchor, an intent digest that refusal rows can't move, fault points), `bob-guard` (dev-a), `bob-claim` (claim mode, adoption, reserved states, true run facts for dev-c), `bob-refuse` |
| sase-bob | `bridge-ledger`, `bridge-intake` (the default-off routine), `bridge-draft`, `launch-gate`, `harvest` |
| bob-plugins | `chip-states` (also dev-d and dev-g), `agent-card` |
| cross-repo | `crash-suite` (large): the 12 crash cases, the privacy sentinels and the 2-minute timing check, run against a real bob build |

Every other phase is medium.

**How it stays off until rollout-2.**
- **sase-bob:** the routine is disabled, intake is off and `dispatch_ok` is empty.
- **bob-cli:** an unset `agents.writer` refuses every dispatch write.
- **bob-plugins:** new chip labels and the card only appear for fields that dispatch writes, so a routine `bob plugins sync` by another agent changes nothing Bryan sees today. The plan tells bob-plugins workers not to run that sync, which overrides that repo's `AGENTS.md`.
- **sase and sase-core:** no changes. If a phase finds it needs one, it records a follow-up for epic 3 instead.

**The land agent's job.** It copies every `DEV-CLOSE:` and `PROPOSED FOLLOW-UP:` note onto `sase-1yx.4`. It writes the chezmoi enablement as an exact diff inside the `ROLLOUT MANIFEST` note, without committing it. Rollout-2 reads that manifest.

I didn't read any dev-store bead, because the dev rename (tailnet-34.2) is still in progress. Phases record `DEV-CLOSE:` notes for the umbrella's land agent to act on.
