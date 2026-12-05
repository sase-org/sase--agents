# Chat History - ace-run (1k5--plan)

- **TIMESTAMP:** 2026-12-05 08:22:39 EST
- **MODEL:** claude/opus
- **AGENT:** 1k5--plan

**Plan:** /home/bryan/.sase/plans/202612/research_swarm_plan_companion.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/research_swarm_plan_companion.md`

> <!-- sase:links:start -->
> ## Links
> | Relation | Artifact | Why |
> | --- | --- | --- |
> | derives-from | [research:202612/research_swarm_plan_companion/research_swarm_plan_companion__final.md][1] | Implements the consolidated plan-companion recommendation (A1-A11) |
> [1]: https://github.com/sase-org/sase--research/blob/main/202612/research_swarm_plan_companion/research_swarm_plan_companion__final.md
> <!-- sase:links:end -->
> # Plan: `research.<id>.plan` companion and `plan=true` for `#research_swarm`
> ## Goal
> Automate the hand-typed follow-up planner the user launches after most research swarms

*See full plan file for details.*

## Prompt

#gh:gh_sase-org__sase I want to add `research.<id>.plan` agent and `plan=true` to `#research_swarm`. See
the ^plans-in-research-swarms task in the ~/bob/sase.md file for context.

Can you help me implement this? Review the research_swarm_plan_companion__final.md file
in the research sidecar repo for context and inspiration before planning. I agree with
all of the requirements recommended in that research file (except for any sase memory
file changes, which should only be implemented if I approve them or explicitly asked for
them in this prompt), but keep in mind that you are responsible for planning and
splitting up this work appropriately.

Think this through thoroughly and create a plan using your `/sase_plan` skill. Choose and author the appropriate
tier, validate and revalidate until it passes, then submit it with `sase plan propose` (as the skill instructs)
before making any file changes.
 %m:@xlarge

## Response

Now the research file in the sidecar repo.

Still gathering context: I've read the task and example clips, and I'm now locating the research file in the research sidecar.

Found the research report; reading it in full now before exploring the plugin code.

Report read. Now opening the `sase-research-artifacts` plugin to verify the load-bearing claims against the code.

Verifying the plugin's test harness and the sase-side claims (queue-weight inheritance, link inlet, `#plan` built-in) before writing the plan.

Checking `%q` directive semantics to decide the planner's queue line precisely.

Checking whether any sase-repo docs describe the swarm topology (would need updating), then writing the plan.

Exploration done — every load-bearing claim in the report checks out. Writing the plan now: a single `medium` tale in the `sase-research-artifacts` plugin.

Validation passes. One last check on whether `test-wheel` is a guarded recipe, so the verification instruction is accurate.

`test-wheel` isn't guarded, so the bypass in the plan is unnecessary — fixing that line.

Revalidated. Proposing the plan.

The proposal is staged. Finishing through `/sase_final`.

I wrote the plan and submitted it for your review. It's a single-agent plan (tale, size `medium`), and it passed validation. Nothing gets implemented until you approve it at the plan gate. I haven't changed any repository files.

**Scope:** all the work is in the `sase-research-artifacts` plugin. Nothing changes in sase or sase-core, because this is macro composition rather than shared backend logic. It's one coherent change across overlapping files, so splitting it into an epic would only add coordination overhead.

**What the plan builds (the report's A1–A11):**
- **New inputs:** `plan` (default `false`) and `plan_model` (default `@xlarge`, not tied to `lead_model`) on `#research_swarm`.
- **New agent, `research.<id>.plan`:** it waits only on `.final`, never forks, and never turns on the linker, image or audio agents. No other agent waits on it.
- **Its own queue line, `_plan_queue`:** it keeps the swarm's capacity and priority but drops the `w=0.25` weight. I confirmed in sase that weight is passed on to gate turns and re-runs, while capacity isn't, so a planner at 0.25 would hand that weight to its follow-up plan gate and coding session.
- **Lead registration fix:** the lead now registers its report when the linker or the planner runs. The "do not create `<name>.md`" rule stays linker-only. The plan explicitly avoids the trap where widening the existing block would tell a lead both to create and not to create the file.
- **New `#research/plan` macro:** it holds the report's planner rules: find exactly one report, an honest "don't build" exit, open questions become plan decisions, memory changes default to no, a `derives-from` link back to the report, and it ends with `#plan`.
- **Tests:** `plan=false` must produce exactly the same prompts as today, and a full fan-out must produce 10 agents in a fixed order.
- **Docs and config:** README, `docs/macros.md`, `docs/configuration.md`, and the `research` tribe and `researchers` bucket descriptions.

**Where I departed from the report:**
- **`#research/plan` includes its own list of the awaited agents' registered reports.** So `%w:research.<id>.final #research/plan` also works on its own, as a one-line version of your manual follow-up. You can type it before the report's name exists, as you did in your example.
- **`CHANGELOG.md` isn't hand-edited,** because release-please generates it.

**Two decisions for you at approval, both defaulting to yes:**
- `lead_verdict_nudge`: with `plan=true`, the lead gets one sentence asking it to state a clear build / don't-build / not-yet verdict and give every open question a recommended default. This was the report's optional A11.
- `plugin_agents_md`: add `#research/plan`, and the already-missing `#research/audio`, to the plugin's `AGENTS.md` macro list. That file is hand-written; it isn't a SASE memory note. No SASE memory files are touched.

**Left out on purpose:** `plan_prompt`, `plan_auto`, a sase floor bump (that needs a plugin release first), the existing research-lineage bug bead `sase-15r`, and a test run on a real swarm after release, which is listed as a manual check for you.

The plan itself carries a `derives-from` link to the research report, the same lineage the new planner will add to its own plans.
