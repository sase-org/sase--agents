# Chat History - ace-run (1pf--plan)

- **TIMESTAMP:** 2026-12-21 07:32:18 EST
- **MODEL:** claude/opus
- **AGENT:** 1pf--plan

**Plan:** /home/bryan/.sase/plans/202612/promoted_root_agent_page_redirects.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/promoted_root_agent_page_redirects.md`

> # Redirect promoted session roots' `agents/<name>/` pages to their session
> ## Problem
> Agents that commit and then hand off (typical of `#research` agents that pipe to a
> reviewer) end up with a commit footer link that 404s. Live evidence (apollo agent `k5`,
> project `dev`):
> - Turn 1 ran as the solo agent `k5`, committed `b50a803` to the `research` sidecar.
>   `resolve_agent_commit_tag` (`src/sase/agents_sync/links.py`) projected the solo name,
>   so the footer reads
>   `SASE_AGENT=[bbugyi200.apollo.k5](…/dev--agents/blob/main/agents/bbugyi200.apollo.k5/README.md)`.
> - It then handed off (pipe). The handoff promoted the root

*See full plan file for details.*

## Prompt

#gh:gh_sase-org__sase Is this something we can/should fix? If so, use your /sase_plan skill to plan the appropriate changes. See the ^fix-agent-pub-issue task in the ~/bob/sase.md file for context. %m:@xlarge

## Response

Checking apollo directly for agent k5's commit/publication state.

Found k5: a `#research` agent with a handoff to a second agent. Reading its commit and finalizer results.

Both k5 commits were enqueued and later removed from apollo's outbox, so they look acknowledged. Next I'll check what actually landed in `dev--agents`.

Confirmed: 15 of the session roots in `dev--agents` have no `agents/<root>/` page. Now I'm checking how the other 51 got one.

The k5 session page shows **0 commits** for both members, even though each made a research-repo commit. That's a second gap. Checking whether commits to any non-primary repo ever get recorded.

I have the root cause and the fix shape. Loading the planning skill to write the plan.

Plan validates. Proposing it.

Plan staged. Before finishing, I'll record the out-of-scope gap (research-repo commits missing from agent pages) as a follow-up task.

No duplicate exists, so I'm filing the follow-up as a feature task bead.

Bead filed and temp files cleaned up. Finishing the turn through the final declaration.

Yes, we should fix this, and I've staged a plan for it.

**Nothing was actually unpublished.** Agent k5 (the one in your screenshot) is fully published in `dev--agents`:
- `agents/bbugyi200.apollo.k5--plan/`
- `agents/bbugyi200.apollo.k5--review/`
- `sessions/bbugyi200.apollo.k5.md`

What's broken is the link in its first commit's footer.

**Why it happens:**
1. k5 started as a solo agent. When it committed `b50a803` to the research repo, the footer linked to `agents/bbugyi200.apollo.k5/README.md`.
2. It then handed off to the reviewer. That turned k5 into a session: the first turn was renamed `k5--plan`, the reviewer became `k5--review`, and `k5` became the session name.
3. The publisher ran after the rename, so nothing was ever written at `agents/bbugyi200.apollo.k5/`. Commit footers can't be changed afterwards, so that link stays a 404.

Research agents hit this most because they usually commit and then hand off to a reviewer. Any agent that commits before a handoff has the same problem.

**How widespread it is in `dev--agents`:**
- **Dead links:** 15 sessions have nothing at `agents/<session>/`, so any footer that linked there before the handoff is dead.
- **Stale copies:** another 51 have an old copy of the page written before the handoff, which never updates (40 still say "waiting"). 46 of those are provably the same run as the renamed first turn.

**The plan** (`promoted_root_agent_page_redirects`, staged for your approval) copies something sase already does: every session gets a `families/<name>.md` redirect stub so old footer links keep working. The fix adds the same kind of redirect at `agents/<session>/README.md`:
- The redirect points to the session page and to the first turn's page.
- A real agent page at that path is never overwritten.
- The plan has one decision for you, defaulting to yes: should those 46 stale copies also become redirects, with their old files deleted?
- No sase-core changes are needed; I checked that the publication completion check (whether a queued publish counts as done) is unaffected.
- Existing pages get repaired on the next full `sase agent sync` from any machine running the new release. Athena alone can fix apollo's pages.

**A related gap, filed separately as `sase-21v`:** agent pages only list commits in the project's main repo. Both k5 members show "Commits: 0" even though each committed to the research repo; only 9 of 436 dev agents show any commit at all. Fixing that needs a change to the published commit format, so I kept it out of this plan.
