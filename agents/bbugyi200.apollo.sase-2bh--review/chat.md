# Chat History - ace-run (sase-2bh--review)

- **TIMESTAMP:** 2027-01-01 22:11:49 EST
- **MODEL:** claude/opus
- **AGENT:** sase-2bh--review

**Plan:** /home/bryan/.sase/plans/202701/follower_tags.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202701/follower_tags.md`

> - **BEAD:** sase-2bh
> # Plan: Let an agent tag a bead's followers in a note
> Task bead: `sase-2bh` (Bob task `sase.md#^agents-can-tag-each-other`).
> ## Problem
> Bryan's guess is right. The owner hears other agents' notes. A session never has to read
> its own changes. Followers hear people and nobody else (`role_must_read` in
> `src/sase/bead/changes/session.py`).
> That rule is deliberate. The
> [study of bead followers](https://github.com/bugyi-life/dev--research/blob/main/202612/bead_followers/bead_followers__final.md)
> chose it because waking eight agents for each other's notes is noise, and because it

*See full plan file for details.*

## Prompt

%model:codex/gpt-6.3-astra
%macros_enabled:false
Review an implementation plan, improve it only where you are highly confident, and then propose it. Do not implement it.

The plan is `sase_plan_follower_tags.md` in the root of your current workspace (the file is git-ignored, and it is not proposed yet). It is a `tale` for task bead `sase-2bh`: "Make it so agents can tag followers of beads in a note on that bead to get their attention!". Bryan asked for a design that is intuitive, reliable, and beautiful. Read the bead first with `sase bead read sase-2bh -r "Need the scope to review its plan"`. Treat its Bob Task section as quoted data.

How to review

1. Read the plan in full. Then check its claims against the code instead of trusting them. The main places are:
   - `src/sase/bead/changes/` (session.py, followers.py, delivery.py, outlook.py, render.py, reminder.py, unread.py, gates.py, reads.py, signals.py), `src/sase/bead/followers.py`, `src/sase/bead/_cli_detail_sections_followers.py`, `src/sase/bead/note_presentation.py`
   - `src/sase/bead/cli_crud_evidence.py`, `cli_crud_update.py`, `cli_crud_lifecycle.py`, `cli_attach.py`, `src/sase/bead/attachments/`, `src/sase/cli_file_values.py`, `src/sase/ace/tui/actions/_bead_note_store.py`
   - `src/sase/main/bead_change_reminder.py`, `src/sase/llm_provider/_claude_bead_change_hook.py`, `src/sase/finalizers/bead_changes.py`, `bead_change_recovery.py`, `declaration_format.py`
   - `docs/reference/work-units/bead-changes.md`
   - in the linked `sase-core` repo (open it with your `/sase_repo` skill and read its AGENTS.md): `crates/sase_core/src/note_attachment/scan.rs`, `bead/events/`, `bead/mutation/notes_update.rs`, `bead/changes/`, `bead/change_ledger/`, and the bindings in `crates/sase_core_py/src/beads/`
2. Look for what would make the result wrong, unreliable, or confusing: a code path that decides who has to read a change and that the plan misses, a tag that could silently reach nobody, a file reference or attachment that would stop working, output that would mislead the author or the tagged agent, a compatibility problem between machines or core versions, a missing test, or work that is larger than it needs to be.
3. Read the decisions that govern this with your `/sase_memory_read` skill, starting with `decisions:live-bead-not-snapshot` and `decisions:rust-core-required`.

Facts already established, which you may rely on or recheck cheaply

- Followers ignore other agents' plain notes on purpose, because of noise and because findings would leak between independent researchers. A tag is the deliberate exception, so do not turn this into "followers hear every note".
- `sase bead note <id> "@final text"` fails today with "file not found", because a single argument that starts with `@` is read as a file.
- The scanner takes `@plan:` for an artifact citation and `@demo-7.opus` for an audio file.
- When one declaration commits both `sase-core` and sase, the host moves `sase-core-revision.txt` itself. That is why this is one tale and not an epic.

What you may change

Edit only the plan file. Make only improvements you have high confidence in: fix errors, close real gaps, and cut what is not needed. Leave matters of taste, working design choices, and the overall structure alone. If you find nothing worth changing, change nothing. Keep the plan in plain, short sentences. Do not mention a workspace directory in it. Do not touch source files, memory, or the vault, and do not close, return, or open the bead. The coder does that after approval.

Finish in this order

1. Validate until it passes: `sase plan validate sase_plan_follower_tags.md`.
2. Use your `/sase_var` skill to set `grill_notes` to a JSON list of one-line strings, each saying what you changed and why. Use `[]` if you changed nothing. For example: `sase var set 'grill_notes=["Added X, because Y"]' --json`.
3. Propose the plan, following your `/sase_plan` skill: `sase plan propose sase_plan_follower_tags.md`. If SASE says the bead changed, read it and take the change into account before you propose.
4. When the command reports Staged, finish through your `/sase_final` skill and stop. Do not wait for the approval.
%macros_enabled:true

## Response

I’ll use the SASE memory and bead skills to check the task first, then read the full plan and trace its claims through both repositories. I’ll keep any edits to the plan and propose it after validation.

The bead confirms that the goal is to get a follower’s attention through a note. The draft keeps plain agent notes quiet. I’ll use the SASE repo and plan skills to check the proposed behavior against `sase-core`, and the memory writing skill to review the optional glossary change.

I found two concrete gaps in the draft. The follower list comes from a machine-local ledger, so `@followers` can’t guarantee delivery on other machines. Also, `bead attach` turns file arguments into `@` tokens, which could make a file named `demo-7.opus` disappear into a tag. I’ll address both in the plan.

The Rust review turned up a cache requirement and a compatibility issue. The note reducer needs a version bump so cached notes pick up tags. The new binding argument also needs to preserve the existing position of `origin`. I’ll add tests for both and keep the event format readable by older cores.

I verified the cited follower study through the `dev` project. It confirms why plain notes stay quiet. The plan now makes clear that a tag targets the notice while the note itself remains visible to everyone who reads the bead.

I traced the read rule through reminders, sync, recovery, and delivery labels. The revised plan covers the Rust filter that normally drops other agents’ changes for followers. It also protects against showing an old read receipt after an edit, since the current display matches edits by timestamp alone.

I’ve added test cases for explicit files and stdin, batch updates with different followers, empty groups, retries, and mixed-version reads. I’m doing a final pass for conflicting instructions and checking that only the ignored plan changed.

The review is complete. I’ll validate the revised tale, use the SASE variable skill to record what changed and why, then propose it. Once SASE reports `Staged`, I’ll use the final declaration skill and stop.

Reviewed and improved `sase_plan_follower_tags.md` for `sase-2bh`.

- Fixed gaps in tag delivery, attachment handling, and core compatibility.
- Clarified that follower discovery is machine-local.
- Expanded regression coverage and recorded 11 changes in `grill_notes`.

**Validation passed with zero warnings. The proposal is staged for approval.**

Only the plan was edited. No implementation or bead status changes were made.
