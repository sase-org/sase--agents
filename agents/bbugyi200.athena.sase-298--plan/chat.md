# Chat History - ace-run (sase-298--plan)

- **TIMESTAMP:** 2026-12-30 10:38:28 EST
- **MODEL:** claude/opus
- **AGENT:** sase-298--plan

**Plan:** /home/bryan/.sase/plans/202612/capacity_multiplier_cli.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/capacity_multiplier_cli.md`

> - **BEAD:** sase-298
> # Plan: Accept `<N>x` in `sase bead work --capacity`
> ## Problem
> `%q:0.6x` gives an agent 0.6 times the machine's `max_running_agents` limit. The CLI
> option for the same setting takes whole numbers only:
> ```text
> $ sase bead work <epic> -c 0.6x
> sase bead work: error: argument -c/--capacity: %queue(capacity=...) requires a positive integer.
> ```
> `sase bead work` is the only command with `-c/--capacity`. The Rust core already parses,

*See full plan file for details.*

## Prompt

#gh:gh_sase-org__sase
%id(sase-298, bead=sase-298)
%m:@xlarge
Can you complete the work for task bead sase-298 by running the `sase bead read sase-298 -r "Need the task scope"` command,
reviewing the command's output, doing the work, and then closing the bead by running the
`sase bead close sase-298 --note "<what you verified>"` command? If SASE says your bead changed, read it
before you continue.

If the host notice says the task bead was already closed when this run started, the run is attached to the closed
bead. Only the host notice tells you that; if `sase bead read` shows a closed bead and no host notice said so, you
copied the wrong ID — re-copy `sase-298` from this prompt before concluding anything. Check whether the
earlier work landed before redoing anything. Only when the host notice said the bead was already closed and the
work is genuinely unfinished, run `sase bead open sase-298` first; otherwise never run `sase bead open` on
your own bead, and view it with `sase bead read sase-298 -r "<why you need this bead>"` instead.
The `sase bead close` step is then a safe no-op or the real close.
%q(0.6x) Think this through thoroughly and create a plan using your `/sase_plan` skill. Choose and author the appropriate
tier, validate and revalidate until it passes, then submit it with `sase plan propose` (as the skill instructs)
before making any file changes.


## Response

I'll load the sizing guidance and decision roster, and find where `--capacity` lives.

`%queue(capacity=1.5x)` already works through the Rust contract, so `--capacity` just isn't plumbed for it. Next I'll trace every place the epic capacity value flows.

The Rust side needs no change: parsing, formatting and admission all already handle multipliers. Now the rest of the Python side.

Several related beads turned up, including an earlier percentage-syntax request. I'll read those before fixing the scope.

The approval dialog's capacity runs through a separate integer-only gate schema, so I'll keep that out of scope. A few last details to check before writing the plan.

I have what I need. One coder can do this as a single plan, so it's a `medium` tale.

I've written the plan for sase-298 and staged it for your approval. No code has changed, and the bead stays open until the approved plan is done.

**What you'd get:** `sase bead work <epic> -c 0.6x` gives every phase and the lander 0.6 times the machine's limit as their capacity. The Rust core already handles multipliers for `%q:0.6x`, so only the Python code behind the option needs work. It's planned as one medium-sized job.

- **It follows the limit:** prompts keep `0.6x` rather than a fixed number, so if the limit changes while an agent waits, its capacity changes too.
- **You can see the result:** the launch summary adds a line like `Capacity: 0.6x of this machine's limit (32) = 19.2 units now`. It also names any agent whose weight raises its capacity above that.
- **Whole numbers don't change:** `-c 3` behaves and prints exactly as it does now. In `--json` output, a multiplier gets its own `capacity_multiplier` key.
- **No percent form:** `150%` stays an error, with a message that explains the multiplier form.
- **Small fix included:** if a macro already sets a multiplier and you also pass `-c`, the error will name both values. Today it only says "Duplicate %queue capacity assignment".

**Not included:** the capacity field in the approval dialog would still take whole numbers only, even though it launches epics through this same option. It has its own integer-only checks and also sets capacity for tale coders, so the plan files it as a separate feature bead. If you want it in this change, say so in your plan feedback.

The plan shares one small helper with sase-292, which is in progress, and works whichever lands first.
