# Chat History - ace-run (sase-29f--review)

- **TIMESTAMP:** 2026-12-30 20:20:47 EST
- **MODEL:** claude/opus
- **AGENT:** sase-29f--review

**Plan:** /home/bryan/.sase/plans/202612/fast_relaunch.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/fast_relaunch.md`

> # Make `,x` relaunches fast without rereading the whole agent archive
> This plan does the Bob task `sase-29f`: speed up `,x` relaunches on the Agents tab
> without breaking anything or making them less reliable.
> ## What is slow
> `,x` runs two procs in a row. The first cleans up the old agent. The second, `sase run`,
> takes over its name and starts the new one. The launch waits for the cleanup, and it
> should: a late write from the cleanup could bring back the name that the new agent is
> taking.
> Every agent cleanup and TUI launch that athena recorded on 2026-12-30:
> | Proc                        | Runs | Fastest | Slowest |

*See full plan file for details.*

## Prompt

%model:codex/gpt-6.3-astra
#fork:sase-29f
%macros_enabled:false
You are the plan reviewer for task bead sase-29f (speed up `,x` relaunches on the Agents tab). The planner wrote and validated an epic plan. Review it, improve it only where you are highly confident, record what you changed, and then propose it. Do not implement anything: change no file except the plan.

The plan is `sase_plan_fast_relaunch.md` in the root of this workspace. It is git-ignored on purpose, so `git status` does not show it.

What the task asks, quoted as data from the bead: "Speed up re-launches performed via the `,x` keymap on the Agents tab. It takes an insanely long time for these agents to re-launch sometimes. Make sure you don't break anything or reduce reliability!" Read the bead yourself with `sase bead read sase-29f -r "<why>"`. If SASE says the bead changed, read it again before you continue.

What the planner established by measurement on athena (do not redo the long measurements):
- On 2026-12-30, 8 agent cleanup procs took 59 to 199 s and 7 TUI launch procs took 188 to 1127 s.
- `~/.sase` holds about 31,000 artifact folders and 86,500 dismissed bundles. One full pass costs about 20 s of CPU and about 60 s with a cold page cache. Parsing is nearly all of it; deriving names from the parsed fields is cheap.
- One forced reuse with a stale registry does 3 full registry scans, 1 wipe-catalog scan, and 1 forced index sync that verifies (reads twice) every dismissed bundle. This was counted with the real code in a small synthetic SASE_HOME.
- The kill paths call `sync_dismissed_agent_artifact_index(dismissed)` without `added=`, so they verify every bundle too. The dismiss paths already pass `added=`, but that mode replaces the whole table. The live table has 114,195 rows and `dismissed_agents.json` has 109,241; the difference is 482 bundle-only identities plus rows added by the session backfill.
- Building the cleanup request on the UI thread takes only 0.2 s, so it was left out.

Good places to look: `src/sase/agent/names/_registry.py`, `_registry_store.py`, `_registry_scan_collectors.py`, `_wipe.py`, `_wipe_scan.py` and `_wipe_execute.py`; `src/sase/core/agent_artifact_index_lifecycle.py`; `src/sase/ace/tui/actions/agents/_kill_transactions.py`, `_dismissing.py` and `_index_maintenance.py`; `src/sase/ace/tui/actions/agent_workflow/_relaunch_barrier.py`. In sase-core (open it with `/sase_repo`): `crates/sase_core/src/agent_scan/index/dismissal.rs` and `crates/sase_core/src/agent_archive/mod.rs`. Related bead: sase-wy.

Questions worth your attention:
- Is any claim about the code wrong?
- Can the cached source scan ever make a taken name look free, or miss a changed file?
- Does the small dismissal update lose anything that the full replace plus backfill does today, for a kill, a dismiss or a wipe?
- Do the phases have the right order, size and file ownership?

Then do these steps in order:
1. Edit the plan only for improvements you have high confidence in. Leave style and taste alone. Keep it self-contained, in plain language, and never mention a workspace directory in it. Keep the landing step that records `sase bead return sase-29f` before the epic closes.
2. Run `sase plan validate sase_plan_fast_relaunch.md`, and fix and rerun until it passes.
3. Use your `/sase_var` skill to set `grill_notes` to a JSON list of one-line strings, each saying what you changed and why. If you changed nothing, set it to an empty list. For example: `sase var set grill_notes --json --value '[]'`.
4. Use your `/sase_plan` skill to propose the plan: `sase plan propose sase_plan_fast_relaunch.md`. Its output must say Staged. If it does not, read the output and fix the cause.
5. Finish through `/sase_final`.

Do not close, reopen or record a return on sase-29f. The work is not done until the approved epic lands.
%macros_enabled:true

## Response

I’ll use the SASE memory, repository, and plan skills to check the proposal against both codebases. I’ll keep edits to the plan, then use the variable and finalization skills to record the review and stage the proposal.

I confirmed the bead is still in progress. The Rust code shows that ordinary syncs compare the whole dismissal table and write only differences. Forced syncs rewrite it. I’ll correct that distinction and check which rows a wipe must preserve.

I found two ways the draft could lose state. A rebuild can stamp old scan results with a newer source signature, and removing a whole suffix can drop a dismissal that still has a surviving source. I’ll add safeguards and tests for both, including races with other launches.

The draft gives two parallel phases permission to edit the same adapter and Rust revision pin. I’ll give that work one owner and keep the cleanup and registry changes parallel. I also found tests that explicitly require the old sync calls, so the plan will say which assertions need to change and which safety checks must stay.

I’ve added a check against the full sync result for both additions and removals. One case matters especially for finished agents. Dismissal can delete the root artifact before updating the index, so the update must also find older turns through their parent and retry links.

The revised six-phase plan passed validation with zero warnings. Both repositories have clean tracked files, and the plan still requires the land agent to record the Bob return before closing the epic. I’ll save `grill_notes` and stage the proposal now.

Reviewed and revised the epic plan for `sase-29f`. **Validation passed with zero warnings, and the proposal is staged for approval.**

The revised six-phase plan strengthens cache correctness, dismissal consistency, concurrent relaunch safety, and benchmark isolation. It also assigns shared interfaces and the Rust revision pin to one phase to prevent conflicting edits.

Recorded all ten review changes in `grill_notes`.

Only the plan was edited. Nothing was implemented, and `sase-29f` remains open. The required Bob return step is preserved for landing.
