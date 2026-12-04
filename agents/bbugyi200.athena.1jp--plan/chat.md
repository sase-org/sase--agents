# Chat History - ace-run (1jp--plan)

- **TIMESTAMP:** 2026-12-03 17:43:09 EST
- **MODEL:** claude/opus
- **AGENT:** 1jp--plan

**Plan:** /home/bryan/.sase/plans/202612/sdd_sidecar_rebase_race.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/sdd_sidecar_rebase_race.md`

> # Serialize Stitch Rebases With SDD Integration and Reattach Clean Detached Sidecars
> ## Problem
> The axe error digest reported one `sdd-sidecar/workspace_sdd_clone_recovery` failure:
> ```
> SDD repository …/bob-cli_10/sase/repos/plans is not safe to write: detached HEAD. …
> machine-managed recovery failed: automatic recovery refuses a detached HEAD
> ```
> The investigation reconstructed the incident (2026-12-03, bob-cli workspace 10, plans
> sidecar) from `~/.sase/logs/tui_git_ops.jsonl`, the bead-sync log under
> `~/.sase/bead_push_logs/`, and the quarantined clone at

*See full plan file for details.*

## Prompt

#gh:gh_sase-org__sase Is this something we can/should fix? If so, use your /sase_plan skill to plan the appropriate changes. See the ~/.sase/axe/error_digests/digest_20261203_172914_6ea4aa1c.txt file for context. %m:@xlarge

## Response

Quick status: I've read the digest and the recovery code. The plans clone was in detached HEAD at 16:54 and got re-cloned at 16:56. Next I'm working out what left it detached and what re-cloned it.

Still tracing it. I'm checking the bead-sync worker's own log to see which process held `index.lock` and detached HEAD.

Still on root cause. I'm checking the agent transcript for the bob-cli run that was using workspace 10 when HEAD detached, to see whether it ran git directly in the plans sidecar.

`src/sase/sdd/referenced_by_refresh.py:174` runs `git pull --rebase` in an SDD sidecar. That's a strong candidate. Reading it:

That path also holds the store write lock. So the next question is whether the store write lock really excludes concurrent writers. Reading `_git_contention`:

Mechanism confirmed. Now I'm finding which agent session in bob-cli_10 ran a competing git command around 21:53 UTC (16:53 local).

The old clone was quarantined at 16:56:27 (`~/.sase/rescue/202612/20261203T215627Z-ws10-plans-1519e74d/`). Checking what it holds:

I have the root cause and enough code context. Loading the planning skill:

Quarantine already sends a rescue notification, so I'll leave that path alone. One more check: whether the SDD recovery or locking logic lives in the Rust core, which would change where the fix goes.

Writing the plan:

The plan passes validation. Submitting it for review:

Yes, this is worth fixing. The digest error is a symptom of a real race that also stranded four plan commits for bob-cli. I've submitted a plan for review.

**What happened (bob-cli workspace 10, plans sidecar, 16:53 on Dec 3)**
- A host `sase stitch create` commit (`docs(plans): mark gap_notes_follow_their_stretch done`) had its push rejected because upstream had moved. It then ran `git rebase --autostash origin/main` in `_git_commit_sync.py` without taking the SDD store write lock.
- At the same moment, a bead-sync worker holding that lock ran its own `git rebase @{upstream}`. The worker's rebase failed on `index.lock` and git deleted the shared `.git/rebase-merge/` state, which the other rebase was also using.
- The stitch rebase therefore finished with HEAD detached at `origin/main`, with no rebase markers, and `main` still holding four unpushed commits.
- Machine-managed recovery refuses any detached HEAD, which produced the digest error. At 16:56 the next workspace claim quarantined the clone and re-cloned it.

I reproduced the race locally with git 2.47.3. Two concurrent rebases left exactly this state in 13 of 60 trials. The quarantined clone's reflog (`rebase (start): checkout origin/main`) confirms the stitch path was the second rebase.

**Impact:** upstream `bob-cli--plans` still shows `status: wip` for `gap_notes_follow_their_stretch.md` and `gap_note_follow_finish.md`. The `done` commits exist only in `~/.sase/rescue/202612/20261203T215627Z-ws10-plans-1519e74d/quarantined-clone`.

**The plan (`tale`, `medium`)**
1. **Root-cause fix:** the stitch commit/push path takes the SDD store write lock around its local git changes (commit, rebase, continue/abort). The lock is not held across fetch or push. If the lock can't be acquired, the step fails and the commit stays local, rather than going ahead unlocked.
2. **Safer recovery:** machine-managed recovery reattaches a clean detached HEAD to its branch, but only when HEAD's commit is already on that branch or its upstream. It then retries normal integration. Detached HEADs carrying commits that exist nowhere else are still refused.
3. **Cleanup:** cherry-pick the four quarantined commits onto `bob-cli--plans` and push. This step stops and reports if anything conflicts.

It also adds tests for both code changes.

**Decisions for you in the review:**
- **Republish the stranded commits:** default yes. This pushes to `bob-cli--plans`.
- **Which repos the lock covers:** default every git repo. The alternative is SDD stores only.
