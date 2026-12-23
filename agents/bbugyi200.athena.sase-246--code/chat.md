# Chat History - ace-run (sase-246--code)

- **TIMESTAMP:** 2026-12-23 18:25:28 EST
- **MODEL:** claude/opus
- **AGENT:** sase-246--code

## Prompt

%model:@medium
#gh:gh_sase-org__sase
@plan:202612/research_swarm_task_card.md

The above plan has been reviewed and approved. Implement it now.

%macros_enabled:false
Reviewer decisions for this plan (final · reviewer via Telegram):
- description = line (planner default: line). Implement the "description = line" branch; ignore "description = full". Context: "Should the card also print a Description that only holds agent rules?".
Implement only the branches selected above.
%macros_enabled:true


## Response

I'll start by reading the approved plan.

Now the governing memory notes and the relevant source.

Now the runner callers, the tribe digest, the directive shorthand parser, and decisions. I'll also start the venv install in the same batch.

Good picture now. A few remaining lookups before writing: glyph/style sources, record shape, preserved-metadata flow, hint handling, and the real bead's data.

I have what I need. Starting with step 1, the shared section module, and the TUI modules that import from it.

Step 1 holds. Now the literal serializer, the attachment and task-type helpers, the shared fallback check, and the card script.

The card matches the approved layout against the real bead. Now step 4: the directive edit, compiler, and tribe digest.

Now the tests. I'll refresh the venv in parallel so the new entry point is registered.

zsh doesn't word-split `$P`, so nothing ran. Rerunning through a function, with the missing `DirectiveError` import added.

Now the visual golden, at a size that shows the whole card. I'll run the fixed budget test alongside it.

Everything passes and the header values are pinned fixtures. Final self-review of the diff and line counts before the full check.

Both golden checks are clean with no existing image changed. Now the required full check, with the registered entry point exercised against the real bead in the same call.

The check verdict is `no_new_failures`: 69,860 passed, and the 3 failures are labeled KNOWN (disk-footprint inventory, owner `sase-21i`). Now the bead return and the final declaration.

When a Bob task launches `#research_swarm`, the clan panel now shows the whole bead as a card. I ran the new script on the real bead `dev-1t`, and the output matches the layout you approved. That includes the single line for a Description that only holds agent rules ("21 lines of agent instructions, on the bead page").

**How it works**
- **Launch:** the swarm's clan now gets its summary from a new script, `sase_clan_summary_task <bead-id>`. Only the bead ID goes into the launch prompt, so text in a Bob note can't change the launch.
- **Custom summaries:** a macro that sets its own `summary_script=` keeps it.
- **Failed reads:** if a bead or plan can't be read later, the built-in task, epic and plan scripts no longer overwrite a good saved summary with a bare banner.
- **Long cards:** each part has a line limit, and the cut lines are counted. If the card is still too big, the footer lines, reports and notes go before the request is cut.
- **Tribe panel:** the index now shows the full task title as the headline, up to its 120-character limit.

**Checks**
- `sase tool run check` exited 1 with 69,860 tests passed and 3 failed. All 3 failures are in `test_disk_footprint_inventory.py`; triage marked them as already known, with `sase-21i` as the possible owner, and found no new failures.
- I added one screenshot of the new panel. It and the existing clan panel and BEAD section screenshots came out identical in two runs, one of them in UTC.
- I haven't launched a live swarm with the new code.

In the footer, a launch block with no spaces between its options can break mid-word when it wraps, because the text is shown exactly as stored.

To see it, update SASE, launch a Bob task with `#research_swarm`, and select its clan row. Swarms launched before the update keep their old summary. I recorded the return on `sase-246`; the host will commit the work and close the bead after this turn.

The staged tree is clean, and the only change beyond a straight replay is the helper move. Next I'll run the focused tests for both sides, then the required `check` gate.

The merge conflict in `main` is fixed, and the task-card change is on `origin/master` as `650e4e4a98`. The resume also closed bead `sase-246`. The checkout is clean, so no final declaration was needed.

**Conflict:** only `_agent_bead_section_value.py` conflicted. Our commit had moved the BEAD section drawing out of the TUI, while upstream had pulled its text wrapping into a shared helper. I kept both changes:
- **Shared helper:** it now lives in `src/sase/hanging_text.py`, and both the BEAD sections and the variable layout use it.
- **Startup size limit:** the two changes together put TUI startup 866 bytes over its import limit, though each was under it alone. The BEAD section code now loads the helper only when drawing, which brings startup back under the limit without raising it.

**Checks on the merged code:**
- **Lint, types and docs:** all 21 non-test stages of `just check` pass. I ran the stages in parallel rather than as one `just check` run.
- **Tests:** 69,909 passed and 3 failed. The failures are all in `test_disk_footprint_inventory.py`, also happen on upstream without our change, and are probably the issue tracked in `sase-21i`.
- **Snapshots:** all 90 affected screenshots match exactly.

**After the push:** the resume picked up one more upstream commit (`3c5f7d79d0`), so the full suite has not run on the exact commit that landed. On that commit, imports, type checking, the startup limit test and 242 related tests all pass.

**Bug found:** the automatic import check that runs after a rebase hit an error and let the push through unchecked. It fails when a commit moves a file that upstream has just added. I filed this as `sase-248`.
