# Chat History - ace-run (sase-260--review)

- **TIMESTAMP:** 2026-12-27 15:29:59 EST
- **MODEL:** claude/opus
- **AGENT:** sase-260--review

**Plan:** /home/bryan/.sase/plans/202612/configured_projects.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/configured_projects.md`

> # Plan: Configured projects that set themselves up on first launch
> This plan delivers Bob task `sase-260`. Launching an agent with `+foo` sets `foo` up
> when it is configured but missing on this machine.
> ## What the user gets
> The user names projects once, in the SASE config that chezmoi puts on every machine:
> ```yaml
> projects:
>   actstat: gh:bbugyi200/actstat
>   fleet:
>     repo: gh:bbugyi200/fleet

*See full plan file for details.*

## Prompt

%model:codex/gpt-6.3-astra
#fork:sase-260
Review the epic plan in sase_plan_configured_projects.md at the root of this workspace, then propose it. It is the plan for task bead sase-260 (run: sase bead read sase-260 -r "Need the task scope"). The plan already passes validation and has not been proposed yet. You are its only reviewer and you propose it.

What the user asked for: SASE projects should be configurable, so that launching an agent with a plus-sign project tag sets that project up automatically when it is configured but missing on this machine. All of this machine's SASE projects should also be added to the SASE config in the chezmoi repo. The user wants the design to be intuitive, reliable, and beautiful, and asked the planner to lead it.

How to review:
1. Read the plan, then check its claims against the source. The places that matter most:
   - src/sase/project_tags/ (catalog.py, tags.py)
   - src/sase/project_onboarding/ (planning.py, _apply_run.py, _apply_effects.py, _apply_locks.py)
   - src/sase/agent/ (launch_cwd_agents.py, launch_cwd_guards.py, direct_typed_launch.py, launch_cwd_bead_work.py, launch_request_planning.py)
   - src/sase/ace/tui/actions/agent_workflow/_ref_resolution.py
   - src/sase/config/ (layers.py, loading.py)
   - crates/sase_core/src/project_onboarding/ and crates/sase_core/src/project_tag/ in the linked sase-core repo (open it with the sase_repo skill)
2. Look for wrong claims, launch paths that would skip setup, races, unclear or missing requirements for the phase agents, wrong phase order or sizes, and anything that can be cut.
3. Make only improvements you have high confidence in, by editing the plan file. Leave everything else alone. Do not change any other file and do not start implementing.

Facts the planner established, so you need not rediscover them:
- The onboarding engine behind "sase project add" already clones, registers, names, and resumes. The plan reuses it.
- When a workspace ref does not resolve at launch, resolve_ref_from_prompt returns None and the launch silently falls back to the home project. That is why setup must finish before anything spawns.
- The two disabled projects on this machine, tailnet-old and bob-sase, point at repositories that GitHub has renamed to fleet and sase-bob. Both of their checkouts are gone. The plan makes listing them a reviewer decision that defaults to leaving them out.
- The chezmoi repository is public.
- "sase project list --json" is read by sase-bob as the list of enabled projects, so its default output must not change.
- Two glossary decisions cannot be separate, because the validator treats both strands as one note.

When you finish:
1. Run "sase plan validate sase_plan_configured_projects.md" until it passes.
2. Use your /sase_var skill to set grill_notes to a JSON list of one-line strings saying what you changed and why. Use an empty JSON list if you changed nothing.
3. Propose the plan with "sase plan propose sase_plan_configured_projects.md", following your /sase_plan skill, and finish through /sase_final.

Do not close sase-260 and do not record a return on it. The plan's landing section covers both.

## Response

I’ll use `/sase_plan` and `/sase_memory_read` to check the plan and bead, then `/sase_repo` to verify the Rust side. I’ll keep edits to the plan file and only make changes I can support from the source.

The bead confirms both goals, including the chezmoi rollout. The plan also proposes two glossary corrections, so I’ll check `/sase_memory_write` for the approval rules and leave the glossary itself untouched.

I found two places where the draft’s guarantees could fail. `sase run` can turn `+fleet` into a `#gh:` ref before the proposed check runs, and both onboarding and launch helpers can re-enable a disabled project. I’ll tighten the plan around those paths and check how approval previews handle them.

I confirmed that `setup: off` alone doesn’t guarantee a read-only remote. The bare Git provider can still initialize a repository and push during checkout. I’ll give safe onboarding its own phase, with tests that check for those effects and for races between simultaneous launches.

I also found that GitHub’s storage key omits the host, and a taken key can get a numeric suffix. I’ve updated the matching rules to check the repository identity and use onboarding’s key allocation. I’m now tightening the handoff from read-only previews to approved launches.

I verified the inventory against athena’s 14 enabled projects and two disabled records. I’ve also moved the chezmoi update to the landing step, so it runs after the host commits the config. I’ll check the revised phase instructions together before validating.

The review is complete. The revised plan separates safe onboarding from launch handling and requires every configured local workspace to resolve before the first agent starts. I’ll validate it, save the review notes with `/sase_var`, then propose it and finish through `/sase_final`.

Reviewed and proposed the revised **seven-phase epic** for `sase-260`. Validation passed with zero warnings, and the proposal is staged for approval.

The review strengthened repository matching, concurrent setup safety, launch coverage, approval checks, and rollout verification. I saved nine review notes in `grill_notes`.

Two decisions remain for approval, with these recommended defaults:

- Include the 14 enabled projects and omit the two retired duplicates.
- Update both affected glossary entries.

Only the plan was edited. No implementation began, and `sase-260` remains open without a recorded return.
