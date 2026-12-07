# Chat History - ace-run (1l0--plan)

- **TIMESTAMP:** 2026-12-07 07:32:58 EST
- **MODEL:** claude/opus
- **AGENT:** 1l0--plan

**Plan:** /home/bryan/.sase/plans/202612/evicted_linked_checkout_baseline.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/evicted_linked_checkout_baseline.md`

> # Stop Evicted Linked Checkouts From Failing The Commit Finalizer
> ## Problem
> Since the `sase-1wq.4` remote-baseline fail-closed change, which landed on 2026-12-06,
> two agents have failed in commit finalization even though they never touched the repo
> named in the error:
> - `1ky` (bob-cli) failed with
>   `remote baseline missing for managed checkout <ws>/sase/repos/linked/bob-plugins`.
> - `1ks` (tailnet) failed with the same error for `<ws>/sase/repos/linked/chezmoi`.
> The failure happens in four steps:
> 1. **The bootstrap baseline records a leftover clone.** The run-start baseline capture

*See full plan file for details.*

## Prompt

#gh:gh_sase-org__sase The `1ky` sase agent just failed. Is there something that we can/should fix here? If so, use your /sase_plan skill to plan the appropriate changes. Think hard about this. %m:@xlarge

## Response

Found 1ky's artifacts in the bob-cli project; reading its metadata and logs now.

I found a second agent, `1ks` (tailnet, yesterday), that failed the same way. Checking whether it has the same cause.

No existing bead tracks this yet. I'm checking the bead query worked, then I'll look at the tests the fix would touch.

Investigation is done; no Rust changes are needed. Writing the plan file now.

The plan is staged; checking whether this turn needs a final declaration.

Yes, there's a SASE bug to fix, and I've staged a plan for it: "Stop Evicted Linked Checkouts From Failing The Commit Finalizer". It's a small plan; no changes are needed in `sase-core`.

**What happened to `1ky`:** it finished its job. It wrote the summary of Dec 6 (43 words) to the daily note, then failed while finishing up, on a repo it never touched:

1. **A leftover clone got recorded.** When the run started, SASE recorded the repos in workspace #13. That included a `sase/repos/linked/bob-plugins` clone left over from an earlier run in the same workspace.
2. **Workspace setup deleted it, but the record stayed.** A moment later, workspace setup cleared out `sase/repos`, and nothing re-created `bob-plugins` because it isn't auto-cloned. The step after setup that should update the record skips that work for a normal fresh run, so the entry for the deleted clone stayed.
3. **The end-of-turn check treated it as a broken repo.** It looks for repos that have lost their git remote (`origin`). It counted the missing folder as one of SASE's managed linked checkouts and couldn't restore an `origin` for it. So it told the agent it had to commit `sibling:bob-plugins`, a repo with no changed files listed.
4. **The agent had no way out.** Declining the commit requires listing files, and the list was empty, so it had to declare a commit. The commit step then failed with "remote baseline missing", which would have happened whatever it declared.

The agent also misread the situation. It thought the problem was an unrelated uncommitted change in your main `bob-plugins` checkout (`scripts/obsidian-track-ui-e2e-ownership.cjs`, last edited Dec 6 at 08:28). That change is still sitting there uncommitted.

**This keeps happening.** `1ks` (tailnet, last night) failed the same way on `linked/chezmoi`. Both failures started after the "fail closed when a managed checkout has no remote baseline" change (`sase-1wq.4`) landed on Dec 6.

**The plan:**
- **Main fix:** after workspace setup, drop recorded repos under `sase/repos` that setup deleted. This also covers a second problem: if an agent later opened `bob-plugins` with `sase repo open`, the new clone would be ignored and the stale record would stand in for it.
- **Backstop:** a path with no git checkout is never treated as missing its remote, so a deleted clone can't turn into a commit the agent is forced to make.
- **What stays strict:** a real checkout whose remote can't be restored still fails, as the `sase-1wq.4` change intended. The test for that case must keep passing unchanged.
- **Tests:** new ones for both fixes, including a reproduction of the `1ky` failure.

**For you:** nothing from `1ky` was lost. Workspace #13 has no uncommitted changes and the daily-note summary was already written. Dismiss `1ky` in `sase tui` to free the workspace.
