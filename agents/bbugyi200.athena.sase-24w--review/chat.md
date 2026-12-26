# Chat History - ace-run (sase-24w--review)

- **TIMESTAMP:** 2026-12-26 05:53:11 EST
- **MODEL:** claude/opus
- **AGENT:** sase-24w--review

**Plan:** /home/bryan/.sase/plans/202612/apollo_digest_errors.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/apollo_digest_errors.md`

> - **BEAD:** sase-24w
> # Fix the epic recovery and link backfill errors in apollo's digest
> Work for `sase-24w`. Yes, both causes in the digest are real defects and worth fixing.
> ## What is wrong
> The digest lists 58 `epic_liveness` errors and one `artifact_link_backfill` timeout.
> Both hosts ran `d8810836ff` when checked on 2026-12-26.
> **1. `epic_liveness` fails every minute because of a project rename.** Since 2026-12-25
> 07:44 EST the job has failed on both hosts. The rename of `tailnet` to `fleet`
> (`bob-cli-15w`) left `recovery/activation.json` in the `fleet--beads` repo naming the
> old project key. The core rejects that record, so neither `epic_liveness` nor

*See full plan file for details.*

## Prompt

%model:codex/gpt-6.3-astra
Review and then propose the implementation plan in `sase_plan_apollo_digest_errors.md`, at the root of this checkout. Another agent wrote it for task bead sase-24w and it already passes `sase plan validate`. Do not implement it and do not close the bead.

Background: Bryan asked whether the errors in one of apollo's scheduler digests (`~/.sase/axe/error_digests/digest_20261225_154005_c5db7433.txt` on apollo, readable with `ssh apollo`) can and should be fixed, and for a plan if so. Start with `sase bead read sase-24w -r "Need the task scope"`. Related beads: bob-cli-17l, bob-cli-16j, bob-cli-15w, sase-1vo.

Review it like this:

1. Read your `/sase_plan` skill first and follow its rules for memory reads, tiers, decisions and validation.
2. Check the plan's claims against the source, not against its wording. The ones that matter most:
   - `recovery_guard_from_env` in `src/sase/bead/recovery_submit.py`, its caller in `src/sase/bead/cli_work_entry.py`, and `resolve_operation_context_for_targets` in `src/sase/bead/operation_context.py`: a local store leaves the project key empty, so every recovery proc refuses its own launch.
   - `scrub_executor_ownership_env` in `src/sase/agent/env_hygiene.py`: whether scrubbing there covers every way a recovery launches an agent.
   - `run_project` in `src/sase/scripts/_artifact_link_backfill_jobs.py` and `reconcile_and_repair_artifact_links` in `src/sase/sdd/artifact_link_backfill.py`: whether the new time check, the in-flight marker and the skipped drain are right and cannot starve a project.
   - `src/sase/scripts/sase_chop_epic_liveness.py`, `_epic_liveness_state.py` and `_epic_rearm_notices.py`: whether the once-per-attempt notice works as described.
   - The one-field repair of `recovery/activation.json` in the fleet beads store, against `src/sase/bead/recovery.py` and sase-core `crates/sase_core/src/bead/recovery.rs`. Open sase-core with your `/sase_repo` skill.
   - The rollout steps, including the single launch that the `restart_w6` decision authorizes.
3. Stay read-only outside the plan file. On apollo and athena run only commands that change nothing. Never edit Bryan's Bob vault.
4. Edit the plan only where you have high confidence that the change makes it better: a wrong fact, a missing step, a real risk, a simpler correct approach, or an unclear sentence. Leave matters of taste alone. Making no change is a good outcome. Keep it a tale, keep it short and in plain words, and do not mention any workspace directory in it.
5. Use your `/sase_var` skill to set the output variable `grill_notes` to a JSON list of one-line strings, one per change, each saying what you changed and why. Set it to `[]` if you changed nothing. Do this before you propose.
6. Run `sase plan validate sase_plan_apollo_digest_errors.md` until it passes, then run `sase plan propose sase_plan_apollo_digest_errors.md`. When it reports Staged, finish through your `/sase_final` skill.

## Response

I’ll read `/sase_plan` first, then check the bead, digest, and source. I’ll keep edits to the plan and use `/sase_var` to record any changes before proposing it.

I’m using `/sase_memory_read` for the project’s planning rules and `/sase_repo` for the linked Rust source. I’ll use `/sase_final` after the proposal is staged.

Apollo’s digest confirms 58 fleet activation errors and one backfill timeout. I also verified that local routing drops the project key before the recovery guard runs. The backfill change needs a safeguard because a large time estimate can keep the same project waiting every hour.

I found a concrete correction in the retry schedule. SASE keeps finished procs by count, so the plan can’t promise a January 7 retry. I’ll also check how the rollout handles Bryan acting on the notice before the scheduled verification finishes.

Both hosts report no fleet zombies. Apollo still sees `bob-cli-w6` as eligible, while athena lacks the owner records to decide. I confirmed the Rust validator accepts the one-field repair and found that the commit helper can include other changed bead files, so I’ll add a clean-store check.

I traced both bead-work launch paths to the shared environment scrubber. The notice helper also checks dismissed entries, which matters if the job stops after posting and before saving its cursor. I’ll add that restart case and a test that a failed priority retry lets other projects and queued work proceed.

The plan now covers the gap between the guard’s view of the primary store and the launch plan built from the lease. If the lease shows phase work, zombie recovery must stop before cleanup. Re-arm keeps its separate behavior for waiters.

I checked the rollout against the `/sase_monitor` and `/sase_final` instructions. The plan now calls for an explicit commit before the monitor starts, then one guarded launch on apollo only if `restart_w6` is approved and the same attempt still needs it. I’ll record the changes and run the final validation.

Reviewed and revised `sase_plan_apollo_digest_errors.md`. The medium tale passed validation with **zero warnings** and was staged for approval.

The review corrected the retry timing, strengthened recovery and notice handling, and addressed backfill starvation and duplicate-launch risks. All 15 review notes are saved in `grill_notes`.

No implementation was performed. `sase-24w` remains open, and no agents were launched.
