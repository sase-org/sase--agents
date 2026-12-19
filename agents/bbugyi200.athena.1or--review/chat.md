# Chat History - ace-run (1or--review)

- **TIMESTAMP:** 2026-12-19 13:04:36 EST
- **MODEL:** agy/gemini-4-neon-xhigh
- **AGENT:** 1or--review

**Plan:** /home/bryan/.sase/plans/202612/apollo_rustc_priority.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/apollo_rustc_priority.md`

> # Prioritize User-Initiated SASE Updates in `apollo-rustc-wrapper`
> ## Problem and scope
> The Bob task `^fix-apollo-rustc` asks for user-initiated SASE updates to take priority
> because pending agent launches wait for the update. The 2026-12-19 screenshot
> `img/20261219_115609.png` shows the comprehensive update running
> `just rust-dev-install-uv-tool` and reporting `waiting for compile slot` on `sase_core`
> through 1,740 seconds. Earlier investigation on Apollo found 12–37 minute rebuild steps,
> including contention with a release build lasting over seven minutes at about 2.8 GiB
> RSS with over 20 GiB available. That observation motivates the overlap choice. It does
> not establish a peak memory bound on this 31.3 GiB host with no swap and earlyoom

*See full plan file for details.*

## Prompt

%model:codex/gpt-6.3-astra
#fork:1or
Review the validated implementation plan in sase_plan_apollo_rustc_priority.md for the ^fix-apollo-rustc task in ~/bob/sase.md (screenshot at ~/bob/img/20261219_115609.png).

Verify the plan against the relevant source files in this repo and the linked chezmoi repo (open with `sase repo open chezmoi -r "Review apollo-rustc-wrapper plan"`), focusing on concurrency/locking correctness (waiter ticket GC, high.lock vs compile.lock ordering, FD inheritance, code-swap-v2.lock drain gate, mixed-version bootstrap safety, low-memory yielding), SASE priority signaling (dev_update, mode_switch, sase_install, Justfile, prebuild_producer), test coverage, and rollout notes.

Edit sase_plan_apollo_rustc_priority.md if and only if you identify improvements you have high confidence in. Do not modify tracked repository files; this is a planning turn. If you edit the plan, revalidate with `sase plan validate sase_plan_apollo_rustc_priority.md` until it passes cleanly (ensuring no workspace directory paths appear in the plan).

Once your review and any high-confidence edits pass validation, propose the plan with `sase plan propose sase_plan_apollo_rustc_priority.md` (per `/sase_plan`) and finish the turn through `/sase_final`.

## Response

I’ll use the SASE memory, repository, and planning skills to check the plan against both checkouts and the original task. I’ll keep any edits confined to the plan, validate it, then propose it and finish through `/sase_final`.

I’ll use `/bob_query` to check the task wording. The plan’s drain gate deserves a close look because it could block an update’s own compiler if the wrapper misidentifies the caller.

I found a missing build path. `just install-dev` runs a pre-swap `maturin build` or `cargo check` before taking the writer lock. The draft only marks the later rebuild high priority. I’ll add the earlier path and tests for both commands.

The screenshot confirms a 1,740-second wait for the `sase_core` compile slot. I also found a deadlock risk in the draft. A compiler that inherits an agent marker or a lower-priority override could wait on the same update that’s waiting for it. I’ll separate priority from the drain gate and add a bounded fallback for uncertain cases.

I verified the locking approach with a small Linux process test. A directory lock can serialize ticket publication and admission, and the compiler can inherit its slot while probe and ticket descriptors close on `exec`. I’ll use those results to tighten the lock order and the tests for leaked descriptors.

I’ve kept the reviewer’s choice between strict serialization and allowing one overlap with at least 20 GiB available. The revised plan also calls for testing both exit orders and deploying with an idle queue, since already-running wrappers won’t know about the new locks.

The revised plan passed validation with zero warnings. I checked that it contains no workspace paths and that tracked files are unchanged in all three checkouts. I’ll submit it for approval now.

SASE confirmed the proposal is staged. The final context check is still running. I’ll wait for it to finish so I can verify whether SASE requires a declaration.

Reviewed, improved, and proposed [sase_plan_apollo_rustc_priority.md](sase_plan_apollo_rustc_priority.md) for approval.

The revisions address lock ordering, ticket cleanup, descriptor inheritance, drain-gate deadlocks, missing pre-swap priority signaling, and mixed-version rollout safety.

**One decision remains for approval:** allow one overlapping compile when at least 20 GiB is available (recommended), or retain strict serialization.

Validation passed with zero warnings. No tracked files changed. `/sase_final` confirmed that no declaration was required.
