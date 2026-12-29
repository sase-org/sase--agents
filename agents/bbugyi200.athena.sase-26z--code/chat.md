# Chat History - ace-run (sase-26z--code)

- **TIMESTAMP:** 2026-12-29 10:37:41 EST
- **MODEL:** claude/opus
- **AGENT:** sase-26z--code

## Prompt

%model:@medium
#gh:gh_sase-org__sase
@plan:202612/literal_handoff_prompts.md

The above plan has been reviewed and approved. Implement it now.

%macros_enabled:false
Reviewer decisions for this plan (final · reviewer via ACE):
- live_option = no (planner default: no). Implement the "live_option = no" branch; ignore "live_option = yes". Context: "Should `sase pipe` also get a `--live` option that still expands macros and directives?".
- record = no. Do not edit decisions. Context: "Should a new decision record say that pipe text is literal by default?".
No other memory note may be edited.
Implement only the branches selected above.
%macros_enabled:true


## Response

I'll split slow commands into independent parallel parts from here on. Next I'm reading the notes and the relevant code.

I've read the plan and the code it touches. Next I'm probing how unfinished fences and leading syntax parse, then I'll write the changes.

Both core checks behave as planned. Next: skills, docs and the remaining tests.

Those two failures are the expected `endswith` assertions on the old prompt shape. I'll check how fakey records prompts and how embedded workflows run, then write the e2e tests.

The mutation run reproduces the original failure, so the regression tests are real. The restore hit an interactive `cp` alias, so I'm restoring step 1 explicitly before anything else.

Lint fails on pragmas about the external `sase-bob` checkout, in files I didn't touch. I'll check whether that checkout is stale before treating it as unrelated.

That hit my one-hour limit, so I'll find out which stage was stuck before rerunning anything.

Good thing I checked: this one isn't load. It's a fixed cap on source bytes, exceeded by 2,525. Next I need to know how much of that is my change.

My scripted import landed badly in `test_run_agent_exec_pipe.py`, so I'll fix that first, then follow the task-bead policy for the red budget gate.

All 6,382 tests passed, yet the stage exited 1. That could be the known temp-dir leak guard (`sase-275`), so I'll confirm from the log. I'll also look up the epic behind `dbf9868f53`.

The return's verify text ran over the 240-character limit, so I'll shorten it, close the bead and declare the commit.

An agent can now mention `+roost` in a hand-off prompt without breaking or redirecting the next agent. The agent that failed was `bob-cli-19x`, not `sase-26y`; relaunch it by hand if you still want it.

`sase tool run check` still exits 1. Every lint gate and all 6,382 selected tests passed, but the test stage fails on two leftover `release-cut-*` temp directories. That bug was already filed as `sase-275`, and I added this run as evidence. The commit is declared, and SASE makes it after this turn ends.

**What changed**
- **Hand-offs:** `sase pipe` text and escalation reasons reach the next agent exactly as written. Only SASE's own model and fork lines still have an effect.
- **Early refusal:** `sase pipe` refuses a prompt that opens with a project tag, known macro or directive, while the author can still fix it. This includes mistyped tags such as `+ssae`.
- **Launch requests:** an agent's request is refused if a workspace ref comes after prose, as in `Review how +bob-cli does it`. You can still launch prompts like that yourself.
- **Skills, help and docs:** these now describe the new rules. I also corrected `monitors.md`, which wrongly said `%auto` in `--next` text could narrow autonomy.

With the fix temporarily removed, the new end-to-end tests failed, and the two-mention case gave the original "Multiple VCS-tagged workflows" error.

As you decided, I added no `--live` option and no decision record.

**Also failing on master:** the test that caps how much code the TUI loads at startup was already over its limit. My change adds nothing to it. Most of the growth comes from `dbf9868f53`, so I left a note on its epic, `sase-260.1`.

**After this lands:** run `sase skill init --force` from a clean, merged tree so agents get the updated hand-off and run skills.

The only textual difference on the HEAD side is its new last sentence, so I'll keep the incoming paragraph and add that sentence.

That file is the only one both sides touched. Upstream did change how projects are offered and resolved, so I'll check that this change's tag code still fits, then run the required gate.

All 6501 tests passed. The stage failed because the temp-leak guard found two new `release-cut-*` entries, so I need to find out what created them.

The conflict in `main` is repaired: the rebase is finished and `sase stitch create --resume` succeeded. The commit is `7ede03f5c4` (`feat(pipe): deliver hand-off prompts as literal text`). The working tree is clean and level with `origin/master`. SASE has no repositories left to commit, so no final declaration was needed.

**The required check did not pass cleanly.** `sase tool run check` exited 1, although every lint, docs, mypy and validation stage passed, along with all 6501 selected tests.

- **Cause:** the temp-leak guard found two `release-cut-*` directories left behind by the release tool's tests.
- **Why I continued:** this is the open bug `sase-275`, already reproduced on clean master. This change doesn't touch the release tool or its tests, and I didn't bypass the guard.

**Conflict:** only `docs/reference/macros/reference-syntax.md` conflicted, and it was the only file both sides had changed. I kept this change's rewritten paragraph on project tags and added upstream's new sentence about rereading your config before showing a tag error.

**Warning during resume:** the after-rebase import check couldn't import `sase.ace.tui.modals.custom_gate_modal` (`Can't open orphan path`). It treated this as an infrastructure error and let the commit through. That module and this change's main modules import fine in the checkout.
