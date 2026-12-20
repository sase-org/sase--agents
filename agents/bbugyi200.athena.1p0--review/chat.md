# Chat History - ace-run (1p0--review)

- **TIMESTAMP:** 2026-12-20 08:18:59 EST
- **MODEL:** claude/opus
- **AGENT:** 1p0--review

**Plan:** /home/bryan/.sase/plans/202612/main_deck_flicker.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/main_deck_flicker.md`

> - **BEAD:** sase-21q
> # Plan: Stop Main deck flicker on a running, already-shown agent
> ## Symptom
> The user's 6-second screen recording shows the Agents tab with a running session
> container selected (two turns, `--plan` done and `--review` running). Its Main deck
> panel is on the `PAGE BLOCKS` view with the Reply card active. About every 1.5 s the
> card body goes completely blank for 0.3–0.8 s. The block rail row
> (`0 --plan ✓ — 1 --review ▶ page 1/2`) disappears too, while the deck title chrome
> (`MAIN PAGE BLOCKS | Context | Reply 2/2`) stays. The content then redraws from the top.
> A `^D` half-page scroll the user made is undone on the next blink. No keys are pressed

*See full plan file for details.*

## Prompt

%model:codex/gpt-6.3-astra
You are reviewing an already-validated SASE tale plan before it is proposed.

User request: complete the work for the Bob task ^fix-main-deck-2 ("Fix main deck flicker!") in ~/bob/sase.md. The task is already claimed and attached to tracking bead sase-21q. Keep that bead open; do not claim it again. The planner (Claude Opus) investigated and wrote sase_plan_main_deck_flicker.md in this workspace root. It already passes `sase plan validate`.

Evidence summary: the task has a 6-second screen recording at ~/bob/vid/20261220_080231.mp4. It shows the Agents tab with a running session container selected (2 turns: --plan done, --review running). The Main deck panel is on the PAGE BLOCKS view with the Reply card active. About every 1.5 s the card body goes blank for 0.3-0.8 s: the block rail row is hidden, the deck title chrome stays. It then redraws from the top, which undoes a ^D half-page scroll. No navigation keys were pressed. The plan traces this to a header-only partial Main document repainting the same already-complete subject after projected-row hydration (commit 981597b3f1).

Your job:
1. Read the plan. Then independently verify its root-cause chain and each proposed change against the actual code; the plan cites the files. Read SASE memory as your agent instructions require (for example tui_perf.md and ace.md) before relying on TUI conventions.
2. Edit the plan ONLY for improvements you have high confidence in. Examples: a wrong claim, a missed caller or edge case, a guard that would break an existing behavior or test, or a clearly better test placement. Do not rewrite for style. If nothing meets that bar, leave the plan unchanged.
3. Do not modify any source or test files. Do not create beads.
4. If you edited the plan, rerun `sase plan validate sase_plan_main_deck_flicker.md` until it passes.
5. Propose it with `sase plan propose sase_plan_main_deck_flicker.md`. When that reports Staged, finish through your /sase_final skill and keep bead sase-21q open (bead_action keep). In your final reply, list what you changed in the plan and why, or state that it was unchanged.

## Response

I’ll read the plan first, then use the SASE memory and plan skills to check its diagnosis and proposed fix against the code and tests. I’ll limit edits to the plan and keep `sase-21q` open.

I confirmed that the immediate paint can send a Context-only document to a panel expecting Reply. I also found an edge case in the proposed guard. An Archive placeholder clears the current agent while leaving the old Main document stored, so matching the stored subject alone can mistake a return to the agent for a background refresh. I’ll check that transition and reproduce the repaint in a headless TUI.

I reproduced the flicker in a headless two-turn session. After hydration, the active card became empty, the rail disappeared, and the scroll offset fell from 19 to 0. In a second run, I simulated skipping the immediate paint. Enrichment still ran, and the offset stayed at 19 through both an identical refresh and a longer Reply. I’ll add that evidence and correct the plan’s test fixture, which currently points to a Reply with no blocks.

The same failure reproduced on page 1/2, where the reader was in the recording. I’ve added that case to the plan and corrected which refresh paths replace the selected row. I’ll revalidate, propose the plan, and use the SASE final skill to keep `sase-21q` open.

Reviewed and revised `sase_plan_main_deck_flicker.md`. **Validation passed with zero warnings, and the proposal is staged.**

Changes to the plan:

- Corrected the roster-refresh and hydration sequence.
- Strengthened the same-subject guard to preserve Archive transitions and attempt changes.
- Added headless reproduction evidence confirming the scroll reset and the proposed fix.
- Corrected the regression-test fixture and added explicit coverage for page 1/2, scroll retention, and live Reply growth.

No source or test files were modified. No beads were created. `sase-21q` remains open.
