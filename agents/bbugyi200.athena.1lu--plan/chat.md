# Chat History - ace-run (1lu--plan)

- **TIMESTAMP:** 2026-12-10 07:10:52 EST
- **MODEL:** claude/opus
- **AGENT:** 1lu--plan

**Plan:** /home/bryan/.sase/plans/202612/empty_final_declaration_breaks_prepared_completion.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/empty_final_declaration_breaks_prepared_completion.md`

> # Make an empty final declaration mean "no declaration"
> ## Problem
> `bob-cli-we.3` on apollo did its work correctly. It was still marked FAILED, its
> workspace was held, and its verification monitor never started. The cause is a SASE host
> bug in the prepared-monitor completion path.
> The final turn (`bob-cli-we.3--1`, Grok 4.6) did what the protocol asks:
> 1. `sase final prepare <wrapper>` sealed a commit-and-close intent for the main repo.
> 2. `sase monitor start -p verify -f <intent-ref> -- just check` reported **Staged**.
> 3. The refreshed `sase final context -f json` showed `submission_required: false` and
>    `prepared_coverage.eligible: true` covering `repo-cd3614b82d03` (the main checkout).

*See full plan file for details.*

## Prompt

#gh:gh_sase-org__sase The `bob-cli-we.3` sase agent on my apollo machine failed last night. Is there something that we can/should fix here? If so, use your /sase_plan skill to plan the appropriate changes. Think hard about this. %m:@xlarge

## Response

Investigating the failed agent on apollo — first loading the tailnet note to reach that machine.

Found a fresh `bob-cli-we.3` artifact dir on apollo (created just now); reading its metadata and looking for the original failed run.

The current `bob-cli-we.3` on apollo is a relaunch from a few minutes ago (11:59 UTC). Next I'm looking for the original run that failed overnight, via the workflow logs, notifications, and the bead.

The original run's log appears to be `ace-run-261209_154015.txt` (last written 02:54 UTC). Reading it now.

Found the real failure: the follow-up turn `bob-cli-we.3--1` (03:31 UTC) died with `commit declaration is stale; missing decision(s): repo-cd3614b82d03`. Reading that turn's full log.

The original artifact dirs were moved into `~/.sase/revival_inputs/` when the agent was relaunched this morning. Reading the preserved finalizer state there.

Now looking at the sase source for the error, and at apollo's finalizer logs from around 03:31 UTC.

I need the finalizer context and submission files from the failed turn, but its artifacts dir is gone. Checking the dismissed-agent bundles and other places they may have been archived.

The deleted artifact dirs weren't moved to trash. Checking apollo's sase logs for what removed them and what relaunched the agent.

Grok kept its session history. Extracting the shell commands from the failed turn's chat history.

Confirmed: at step [107] the agent submitted a manifest with `"payloads": []`. Reading the tool outputs from steps [98]–[107] to see what the context told it.

Evidence is complete. Checking for existing beads or recent commits in this area before planning.

Root cause found. Quick check that the relaunched `bob-cli-we.3` (started 11:59 UTC) can see the stranded scoped-menu work, then I'll write the plan.

Several host paths treat whether `final_submission.json` exists as a signal: staged-handoff admission, staged settlement, and the provider subprocess watcher. Checking what each concludes from it.

I have everything I need for the plan. Writing it now.

Fixing the four validation errors (missing title and goal, over-long decision label and why) and making the decision callout a real blockquote.

The plan passes validation. Proposing it.

I found the cause. `bob-cli-we.3` itself did nothing wrong; it was failed by a sase bug in the finalizer, and I've proposed a fix plan.

**What happened** (logs and Grok's session history on apollo):
1. The first turn built the scoped album/notebook/prose menus and handed `just check` to a monitor. That check failed (exit 101) on 16 tests outside this phase.
2. The follow-up turn, `bob-cli-we.3--1` at 03:31 UTC, found those tests were already fixed on `origin/master`. It fast-forwarded onto master and the focused tests passed. It then sealed a commit-and-close intent with `sase final prepare` and staged `just check` with `sase monitor start -f <ref>`. That is the correct protocol.
3. The refreshed context said `submission_required: false`, because the staged monitor commits the work once the check passes. But the context's template still included a commit payload.
4. Grok submitted that template and the core validator refused it ("not required by context"). It then submitted `{"payloads": []}`, and the host accepted it.
5. After the turn, the commit finalizer loaded that empty declaration and failed: `commit declaration is stale; missing decision(s): repo-cd3614b82d03`. That ID is the main bob-cli checkout. The verification monitor never started, workspace #10 was held, and the run was marked FAILED.

**The bug:** if the agent had submitted nothing, the existing "no declaration" path would have succeeded. A submitted-but-empty declaration is a state none of the readers handle:
- the commit finalizer (`commit_execution.py`) only checks prepared-monitor coverage when the declaration is missing entirely;
- host carry synthesis is skipped whenever a submission file exists;
- staged settlement only proves coverage when no submission exists.

Carry-mode handoffs (e.g. a staged questions handoff) can hit the same failure.

**The plan** (`sase_plan_empty_final_declaration_breaks_prepared_completion.md`, medium-sized single-agent plan; no change to the Rust validator in `sase-core`):
1. **Root fix:** an empty declaration in a turn that needs none is a no-op. No submission file is written, and any earlier one is cleared, so it behaves exactly like not submitting.
2. **Fallback:** the commit finalizer treats a missing commit payload the same as a missing declaration. This covers old artifacts and extra finalizer plugins, and replaces the misleading "stale" error.
3. **Template:** with a staged prepared monitor, the template no longer offers a commit payload the validator would reject. The context also says outright "do not declare; the monitor commits on green".
4. **Messages:** the submit and refusal messages tell the agent to end its turn. The `sase_final` skill and `docs/reference/automation/monitors.md` get matching guidance.

There's one decision for you at approval, `empty_submit`. The default is "no-op, exit 0"; the alternative is "refuse with guidance". It's staged for your review.

**Not a sase bug:** the first red `just check` was the workspace lagging behind fixes that other agents landed on master at about the same time.

**`bob-cli-we.3` itself:** it was relaunched on Opus at 11:59 UTC in the same workspace #10. Its scoped-menu changes are back in the working tree, and the original changes were also saved to `~/.sase/rescue` on apollo. That run should be able to finish the bead without any action from you.
