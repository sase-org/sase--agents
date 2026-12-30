# Chat History - ace-run (sase-27u--plan)

- **TIMESTAMP:** 2026-12-29 23:51:58 EST
- **MODEL:** claude/opus
- **AGENT:** sase-27u--plan

**Plan:** /home/bryan/.sase/plans/202612/queue_machine_limit_pair.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/queue_machine_limit_pair.md`

> - **BEAD:** sase-27u
> # Plan: Show queued agents on the machine limit as the first capacity pair
> ## Problem
> The Agents header splits the queued count by explicit capacity:
> `8 queued (1 c7, 3 c6, 2 c5)`. Those pairs add up to 6. The other two agents set no
> capacity of their own, so they wait on the machine limit of 8, and the header never says
> so. The reader has to subtract to find them.
> ## What the user will see
> The first pair counts the agents waiting on the machine limit. On the screenshot's
> queue:

*See full plan file for details.*

## Prompt

#gh:gh_sase-org__sase
%id(sase-27u, bead=sase-27u)
%m:@xlarge
Can you complete the work for task bead sase-27u by running the `sase bead read sase-27u -r "Need the task scope"` command,
reviewing the command's output, doing the work, and then closing the bead by running the
`sase bead close sase-27u --note "<what you verified>"` command? If SASE says your bead changed, read it
before you continue.

If the host notice says the task bead was already closed when this run started, the run is attached to the closed
bead. Only the host notice tells you that; if `sase bead read` shows a closed bead and no host notice said so, you
copied the wrong ID — re-copy `sase-27u` from this prompt before concluding anything. Check whether the
earlier work landed before redoing anything. Only when the host notice said the bead was already closed and the
work is genuinely unfinished, run `sase bead open sase-27u` first; otherwise never run `sase bead open` on
your own bead, and view it with `sase bead read sase-27u -r "<why you need this bead>"` instead.
The `sase bead close` step is then a safe no-op or the real close.
%q:6 Think this through thoroughly and create a plan using your `/sase_plan` skill. Choose and author the appropriate
tier, validate and revalidate until it passes, then submit it with `sase plan propose` (as the skill instructs)
before making any file changes.


## Response

I've found the code that draws the header's queued count. Now I'm checking the earlier plan, how the row fits narrow widths, and where the configured limit comes from, so I can write the plan.

The remaining question is whether default waiters really are admitted at the machine limit, including the recent "lifted launch budgets" change.

Everything checks out, so I'm writing the plan.

The plan for `sase-27u` is ready for your approval. I haven't changed any code, and the bead stays open until the work is done.

**What changes:** when the header breaks the queued count down by capacity, the first pair will count the agents with no capacity of their own. Your screenshot's queue would read `8 queued (2 c8, 1 c7, 3 c6, 2 c5)`, so the pairs now add up to the total. If nobody set a capacity, or everybody did, the header stays as it is today.

**Choices to check when you review:**
- **Which number it shows:** the limit in effect now, the same one as `cap 8/8`. During a temporary override, it shows the override.
- **Agents that set `%q:8` themselves:** they are counted in the same `c8` pair, because `2 c8, 1 c8` would look like a bug.
- **Order:** the machine pair is always first, even if someone set a higher capacity such as `c9`.
- **Narrow terminals:** the short form becomes `(1 c8, 8 c*)`. It is about 6 cells wider than now, so on a very narrow row the breakdown disappears slightly sooner. The queued total always stays.
- **Capacity inspector and cap chip tooltip:** these keep the word `default`, so you can still tell those agents from ones that set `c8` themselves.

It's a small, display-only change with no `sase-core` work. The plan also covers tests, updated screenshots and two docs pages.
