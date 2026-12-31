# Chat History - ace-run (sase-2a6--plan)

- **TIMESTAMP:** 2026-12-31 11:40:45 EST
- **MODEL:** claude/opus
- **AGENT:** sase-2a6--plan

**Plan:** /home/bryan/.sase/plans/202612/routine_capacity_share.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/routine_capacity_share.md`

> - **BEAD:** sase-2a6
> # Let a routine's queue budget be a share of the machine limit
> Work for bead `sase-2a6`.
> ## What Bryan gets
> Both routines on athena get `wait_runners: 0.5x` in place of `wait_runners: 20`. Their
> agents then queue with `%queue(capacity=0.5x)`, which follows athena's limit whenever it
> changes.
> | athena's limit | Budget today | Budget with `0.5x` |
> | -------------- | ------------ | ------------------ |
> | 32 (now)       | 20 units     | 16 units           |

*See full plan file for details.*

## Prompt

#gh:gh_sase-org__sase
%id(sase-2a6, bead=sase-2a6)
%m:@xlarge
Can you complete the work for task bead sase-2a6 by running the `sase bead read sase-2a6 -r "Need the task scope"` command,
reviewing the command's output, doing the work, and then closing the bead by running the
`sase bead close sase-2a6 --note "<what you verified>"` command? If SASE says your bead changed, read it
before you continue.

If the host notice says the task bead was already closed when this run started, the run is attached to the closed
bead. Only the host notice tells you that; if `sase bead read` shows a closed bead and no host notice said so, you
copied the wrong ID — re-copy `sase-2a6` from this prompt before concluding anything. Check whether the
earlier work landed before redoing anything. Only when the host notice said the bead was already closed and the
work is genuinely unfinished, run `sase bead open sase-2a6` first; otherwise never run `sase bead open` on
your own bead, and view it with `sase bead read sase-2a6 -r "<why you need this bead>"` instead.
The `sase bead close` step is then a safe no-op or the real close.
Think this through thoroughly and create a plan using your `/sase_plan` skill. Choose and author the appropriate
tier, validate and revalidate until it passes, then submit it with `sase plan propose` (as the skill instructs)
before making any file changes.


## Response

The `20` is `wait_runners: 20` on two athena routines in the chezmoi config. Next I'm checking whether that key can take `0.5x` or if SASE needs a change first.

`wait_runners` only takes an integer today, so SASE has to change before the config can. Reading the Rust validators and Python path next.

`roles.<key>.capacity` already accepts `0.75x`, so there's a precedent to follow. I'm checking how it validates, and how a live `0.5x` would reach the athena scheduler.

This run is on apollo, but the routines run on athena, so rollout order matters. If an old core rejects `0.5x`, the whole athena scheduler config could fail to load. Checking that now.

I have what I need. The launch path already turns a `0.5x` value into `%queue(capacity=0.5x)`; only the config layer blocks it. Writing the plan now.

The plan for `sase-2a6` is written, validated and staged for your approval. I haven't changed any code or config yet, and the bead stays open.

**The setting:** the `20` is `wait_runners: 20` on two athena routines, `run_every` (which contains `toobig_split`) and `refresh_docs`. SASE only accepts whole numbers there today, so it needs a small change before `0.5x` will work.

**What changes for you:** at athena's current limit of 32, the budget goes from 20 units to 16, and it follows the limit if you change it. These agents weigh 4 units, so one starts when at most 12 other units are running, down from 16.

**Why it lands in steps:** SASE rejects its whole scheduler config if one value is invalid. If athena got `0.5x` before the new SASE, its scheduler would fail to load that config at its next restart. The plan runs in this order:

1. **SASE change:** let `wait_runners` take `0.5x` or `1/2` in `sase-core` and `sase`, including the routine editor and docs.
2. **Update athena:** run `sase update` there, behind a separate gate for you to approve.
3. **Switch the routines:** set both to `0.5x` in chezmoi, then apply it on athena and restart the scheduler. Approving the plan also approves this step.
4. **Verify and close:** check the live routines and preview both jobs on athena, then record the return and close the bead.

If you decline the `sase update` gate, the SASE change still lands and the routines stay at 20.
