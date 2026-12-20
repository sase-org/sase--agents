# Chat History - ace-run (1ox--plan)

- **TIMESTAMP:** 2026-12-20 07:41:19 EST
- **MODEL:** claude/opus
- **AGENT:** 1ox--plan

**Plan:** /home/bryan/.sase/plans/202612/carbon_xlarge_fallback.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/carbon_xlarge_fallback.md`

> # Make Gemini 4 Carbon The `@xlarge` Fallback
> ## Goal
> Take Gemini out of the primary rotation of the shipped `@xlarge` size alias and make
> `agy/gemini-4-carbon-high` its fallback. Carbon then serves `@xlarge` work only when the
> Claude and Codex members cannot. This is the Bob task `sase:carbon-fallback` ("Make
> Carbon the fallback model for the `@xlarge` model alias!"). It supersedes the canceled
> `sase:disable-gemini` ("Disable Gemini and make Carbon fallback.").
> ## Current State (verified while planning)
> - The shipped aliases are defined only in `src/sase/llm_provider/models.yml` (`aliases:`
>   section). User config (`~/.config/sase/sase.yml`) does not override

*See full plan file for details.*

## Prompt

#gh:gh_sase-org__sase Can you help me complete the work associated with the ^carbon-fallback task in the ~/bob/sase.md file? Think this through thoroughly and create a plan using your `/sase_plan` skill. Choose and author the appropriate
tier, validate and revalidate until it passes, then submit it with `sase plan propose` (as the skill instructs)
before making any file changes.
 %m:@xlarge

## Response

Status: I found the task (make Gemini 4 Carbon the fallback for `@xlarge`, not a pool member) and I'm reading the alias config and tests before I write the plan.

Checking which `@xlarge` shapes pass the model-policy checker, using in-memory manifests only (no file changes).

Still in exploration: confirmed both candidate shapes need a forced `@large` Neon rung fix. Now checking how the escalation rung classification and hijack Switch read `@xlarge` candidates.

Exploration nearly done. Last checks: other prose describing the Neon/Astra routing, and the remaining tests that pin the `@large`/`@xlarge` members.

I have what I need for the plan. One more step first: the user assigned a specific anchored Bob task, so I'll check the `bob_claim` skill's instructions for how to track it.

The claim engine rejected the phrasing as an invalid locator, so I'm retrying with the canonical `note:id` form.

Writing the plan file now.

Validation flagged missing `title`/`goal` and choice labels that are too long. Getting the full diagnostic list:

Validation passes. Proposing the plan:

Staged. Finishing the turn through `/sase_final`.

I've written a tale plan for `^carbon-fallback` and submitted it with `sase plan propose`; it's staged for your review. I made no file changes.

**What's actually in `@xlarge` now.** You were close but not quite right: the Gemini model in the main pool is **Neon**, not Carbon. The shipped value is `(claude/opus@xhigh | agy/gemini-4-neon-xhigh) || codex/gpt-6.3-astra@xhigh`, and no shipped size alias uses Carbon today. Your own config doesn't override this.

**Carbon can only be a fallback anyway.** It has no `-xhigh` version, and the alias rules require a model's first main-pool appearance to run at `xhigh`. So it can only serve as a backup, which is the role you want for it.

**The one choice for you** (embedded in the plan for review):
- **`pool` (default):** `(claude/opus@xhigh | codex/gpt-6.3-astra@xhigh) || agy/gemini-4-carbon-high`. Opus and Astra share `@xlarge` work and Carbon is the single fallback. The catch is that the rules then force `@large`'s Astra down from `@xhigh` to `@high`.
- **`chain`:** Opus, then Astra, then Carbon, tried in order. Opus takes all `@xlarge` work while available, and `@large` keeps Astra at `@xhigh`.
- **`carbon_first`:** Opus, then Carbon, then Astra. Carbon is the first fallback.

**Side effect in every option:** once Neon leaves `@xlarge`, the same rule makes `@large` use `agy/gemini-4-neon-xhigh` instead of `-neon-high`. Before writing the plan, I checked all three options against the alias rule checker in memory, with no file changes, and each passed with no violations.

**Other effects and scope:**
- **Escalation:** agents running Neon at `xhigh` will now count as `@large`. Questions and stranded work, which require `@xlarge`, will escalate them. Carbon still counts as top-tier.
- **Plan scope:** the alias file `src/sase/llm_provider/models.yml`, about eight test files that pin the old aliases, and four docs pages.
- **Coder verification:** the plan has the coder run the model-policy check and `sase tool run check`.

**Bob tracking failed.** `sase bob claim` returned `conflict` ("task changed concurrently while claiming") and left no tracking bead. That's probably because I claimed seconds after you created the task. Per the skill's rules I didn't retry, so the plan isn't linked to a Bob bead. You can re-claim the task once it has settled if you want that tracking.
