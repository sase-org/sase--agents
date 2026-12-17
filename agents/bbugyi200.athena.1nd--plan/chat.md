# Chat History - ace-run (1nd--plan)

- **TIMESTAMP:** 2026-12-16 19:36:21 EST
- **MODEL:** claude/opus
- **AGENT:** 1nd--plan

**Plan:** /home/bryan/.sase/plans/202612/fix_stranded_below_xlarge.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/fix_stranded_below_xlarge.md`

> # Fix: below-`@xlarge` turns must never strand a bead unescalated
> ## Goal
> A bead must never stay stranded for a human because of an agent turn below the strand
> floor (`escalation.floors.strand`, default `@xlarge`), unless a stated exception
> applies. Today a plan→code session can strand a bead after an `@medium` coder, and SASE
> skips both automatic recovery and the manual **Escalate** action with
> `at_or_above_floor`, because it judges the planner instead of the coder.
> ## Root cause (verified on `sase-1zk.8`, 2026-12-16)
> 1. When a session chain ends, `finalize_loop` writes the final member's done marker to
>    the session root's artifact dir too (`_root_done_marker` in

*See full plan file for details.*

## Prompt

#gh:gh_sase-org__sase Can you help me complete the work associated with the ^fix-stranded-lt-xlarge task in the ~/bob/sase.md file? Think this through thoroughly and create a plan using your `/sase_plan` skill. Choose and author the appropriate
tier, validate and revalidate until it passes, then submit it with `sase plan propose` (as the skill instructs)
before making any file changes.
 %m:@xlarge

## Response

I'm reading the task and its linked research. Next I'll load the planning skill and look into the stranded-work classifier code.

I'm tracing how the root planner record inherits the coder's finish time. Next I'll open sase-core to read the stranded-work classifier and eligibility code.

Now the sase-core side.

Root cause confirmed in code: the planner record inherits the coder's finish time, and the tie-break picks `--plan` over `--code`. Now I'm checking the live config and the manual Escalate path.

Checking the actual sase-1zk.8 artifact records to confirm member names and copied timestamps.

I'll load the memory-write skill now, because the task asks the plan to add a decision record.

I've confirmed the fix belongs in sase-core's member ordering plus Python's duplicated selector. Now I'm checking whether the root's start time stays stable, since the new tie-break depends on it.

I have the full picture. Last checks: whether any memory notes mention the config default, then I'll write the plan.

Design is settled. I'm reading the lint/test memory so the plan names the right verification commands, then I'll write it.

Writing the tale plan now.

Fixing the validation errors: adding title/goal, shortening labels, and converting the memory decisions to `memory:` toggles.

Merging the two memory decisions into one web-scoped decision, since the new record and the supersession mark are a single atomic change.

Validation passes. The one remaining warning is only because the new decision strand doesn't exist yet, and the `decisions` web selector covers it. Final revalidation, then propose:

The plan is staged. Finishing the turn through `/sase_final`.

I wrote the plan for `^fix-stranded-lt-xlarge` and submitted it with `sase plan propose`; it's staged for your approval. I haven't changed any code or memory files. It's a medium-size tale (one agent) that updates sase-core and sase together.

**Root cause (confirmed in code).** At the end of the `sase-1zk.8` session, SASE copies the coder's done marker into the planner's record. That gives both records the same finish time. sase-core then breaks the tie by name, and `--plan` sorts after `--code`, so the planner counts as the last turn. The planner ran a model that ranks `@xlarge`, so both the automatic recovery and the manual **Escalate** button return `at_or_above_floor`. Python repeats the same tie-break when it picks whose `keep`/`close` decision to read, so it read the planner's and reported `unclosed` instead of `kept`.

**What the plan does:**
- **sase-core:** one shared ordering rule. When two turns finish at the same time, the one that started later wins, and the name only matters after that. The session's root record always starts before its successors, so it can never outrank the turn it copied. This also fixes records already on disk. Tests are named after the invariant.
- **sase:** Python stops choosing the "newest" turn itself. It attaches each turn's own `keep`/`close` decision and lets Rust decide which one counts. One test runs the whole path using the real `_root_done_marker` helper, plus cases for the automatic and manual escalation paths.
- **Config:** a review choice, defaulting to `flip`, that makes stranded-bead recovery (`escalation.strand_chop_enabled`) on by default, so the invariant holds without editing config. Athena and apollo already have it turned on.
- **Decision memory** (your "update / add decisions memories" item): a new record, `decisions:below-floor-strands-escalate`. It states the invariant, how the last turn is picked, and the exceptions that still reach you (for example pinned models and crashes). `decisions:escalation-floors` gets marked partly superseded, since its "may receive one recovery attempt" clause is now stronger.

**Things to know:**
- The fix only reaches the running host after a reinstall. The coder will propose `just install` through a gate rather than run it.
- After the reinstall, beads stranded since recovery was turned on that were wrongly skipped will escalate on their own, at most one per minute.
- `sase-1zk.8` itself already has an escalation agent that started at 19:22 today.
- Validation passes with one warning: the new decision record doesn't exist yet, so the validator can't tie it to the memory decision. The decision covers the whole `decisions` collection, so it is covered.
