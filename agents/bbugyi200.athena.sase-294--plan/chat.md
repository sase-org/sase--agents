# Chat History - ace-run (sase-294--plan)

- **TIMESTAMP:** 2026-12-30 09:10:56 EST
- **MODEL:** claude/opus
- **AGENT:** sase-294--plan

**Plan:** /home/bryan/.sase/plans/202612/routine_agent_weight.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/routine_agent_weight.md`

> - **BEAD:** sase-294
> # Plan: Weigh toobig_split and refresh_docs agents like coders
> Task bead: `sase-294`.
> ## What changes for you
> Both routines run on athena only. Their agents claim 1 unit today, although they run
> `just check` like a coder does. Afterwards each prompt starts like this:
> ```text
> %queue(capacity=20)     <- from wait_runners, unchanged
> %queue(weight=4)        <- new
> ```

*See full plan file for details.*

## Prompt

#gh:gh_sase-org__sase
%id(sase-294, bead=sase-294)
%m:@xlarge
Can you complete the work for task bead sase-294 by running the `sase bead read sase-294 -r "Need the task scope"` command,
reviewing the command's output, doing the work, and then closing the bead by running the
`sase bead close sase-294 --note "<what you verified>"` command? If SASE says your bead changed, read it
before you continue.

If the host notice says the task bead was already closed when this run started, the run is attached to the closed
bead. Only the host notice tells you that; if `sase bead read` shows a closed bead and no host notice said so, you
copied the wrong ID — re-copy `sase-294` from this prompt before concluding anything. Check whether the
earlier work landed before redoing anything. Only when the host notice said the bead was already closed and the
work is genuinely unfinished, run `sase bead open sase-294` first; otherwise never run `sase bead open` on
your own bead, and view it with `sase bead read sase-294 -r "<why you need this bead>"` instead.
The `sase bead close` step is then a safe no-op or the real close.
Think this through thoroughly and create a plan using your `/sase_plan` skill. Choose and author the appropriate
tier, validate and revalidate until it passes, then submit it with `sase plan propose` (as the skill instructs)
before making any file changes.


## Response

I'll run the lookups in parallel from here: the job definitions, the live weights config, the epic's status, and the related memories.

The `cd` carried over into the other commands, so those lookups missed. I'm rerunning them with absolute paths.

Everything I need is settled except three small details: how `sase.jobs` mirrors `sase.chops`, which docs list the SDK helpers, and whether `sase update` moves the `bugyi-chops` checkout.

Research is done, so I'm writing the plan now.

Validation passes. One fix before proposing: the dry-run check has to use the checkout's own scripts, because the installed job script would still be the old code.

I've written the plan for `sase-294` and submitted it for your approval. Nothing has been changed yet, and the bead stays open until the approved work is done.

**What you get:** every agent launched by `toobig_split` and `refresh_docs` will have `%queue(weight=4)` in its prompt, next to the existing `%queue(capacity=20)`. They will then start only when at most 16 units are in use (four coders), which matches how they behaved before the 4x switch. Today they weigh 1 and start with up to 19 units in use.

**Where the 4 comes from:** the jobs read your existing coder weight (`queue.role_weights.coder`, currently 4) instead of a fixed number, so they follow it if you change it later. I chose this for two reasons:
- **Other users:** `refresh_docs` ships with sase, and a fixed 4 would be wrong for anyone who hasn't set role weights.
- **Safer rollout:** a new routine setting would break the scheduler config on any machine with an older core.

**What changes, by repo:**
- **sase:** a small helper that adds the weight line, used by `refresh_docs`, plus tests and docs.
- **bugyi-chops:** `toobig_split` uses the same helper, and adds no weight if the installed sase doesn't have it.
- **chezmoi:** one comment in `sase.yml` that would otherwise become wrong.

I ran sample prompts for both jobs through the installed parser, and each came out with capacity 20 and weight 4.

**After it lands:** run `sase update`, then `git pull` in your `bugyi-chops` checkout, because `sase update` doesn't touch that one. You don't need to restart the scheduler. Agents already running keep a weight of 1.
