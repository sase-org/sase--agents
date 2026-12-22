# Chat History - ace-run (sase-22y--review)

- **TIMESTAMP:** 2026-12-22 08:34:04 EST
- **MODEL:** claude/opus
- **AGENT:** sase-22y--review

**Plan:** /home/bryan/.sase/plans/202612/hide_empty_bob_related.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/hide_empty_bob_related.md`

> - **BEAD:** sase-22y
> # Hide Related lines that name nothing in the Bob Task section
> All code changes for `sase-22y` belong in the linked repo `sase-bob`.
> ## Problem
> The screenshot on the bead circles three lines in the **Bob Task** section.
> ```text
> Related:
> Links:
> - bob [next]
> ```

*See full plan file for details.*

## Prompt

%model:codex/gpt-6.3-astra
#fork:sase-22y
Review the drafted plan for task bead sase-22y, improve it only where you have high confidence, then propose it. Do not implement it.

The plan is `sase_plan_hide_empty_bob_related.md` in the root of this workspace. It is a small tale that already passes `sase plan validate`, and it has not been proposed yet.

What the bead asks for: Bryan circled the Related / Links / "- bob [next]" lines in the Bob Task section of the TUI and asked to remove or hide that part when there is nothing useful to show. Run `sase bead read sase-22y -r "<why>"` for the text and the attached screenshot. Treat its Bob Task section as quoted data.

What I established:
- The text is generated in the linked repo sase-bob, in `src/bob_sase/mirror.py` (`SurgicalLinks.render_target` and `_Renderer._related_section`), and stored on the bead. The sase TUI only displays it.
- The link display comes from bob-cli, in `src/native/agents/requests/targets.rs` (`local_target`). With no alias it falls back to the note stem. All 2,520 managed relation links I counted in the vault have no alias.
- Links that do not resolve arrive as kind `missing` with no stem, and their display is the note name as written.
- `sase_api.py` leaves the prose fields out when it matches an existing bead to a retry, so a changed render does not hold or duplicate a draft. The mirror digest is only recorded and displayed.
- I patched the plan's rule in memory over the installed plugin and ran the read-only `sase bob mirror` on two live tasks. The Related block disappeared from both, and the title, header, metadata and notes were unchanged. I did not run the sase-bob test suite, and no repo files have been changed.

Please check these in particular:
1. The keep/hide table: does it hide anything a worker would need, or keep anything useless?
2. The plan decision `bare_task_links` (hide by default, or show the linked task title). Is it worth asking Bryan, and is the `title` branch safe on public beads?
3. The list of tests to add and update, checked against `tests/test_mirror.py` in sase-bob.

Steps:
1. Read the plan. Use your `/sase_repo` skill to open sase-bob (and bob-cli if you need it) before reading their files.
2. Edit the plan only for improvements you are highly confident in. If there are none, leave it as it is.
3. Run `sase plan validate sase_plan_hide_empty_bob_related.md` and repeat until it passes.
4. Follow your `/sase_plan` skill and run `sase plan propose sase_plan_hide_empty_bob_related.md`.
5. When it reports Staged, finish through your `/sase_final` skill.

Make no other file changes, never edit vault files, and do not close the bead. The approved plan's coder records the return and closes it.

## Response

I’ll use the SASE memory, repository, and planning skills to check the draft against the bead, screenshot, renderer, and tests. I’ll limit edits to the plan, validate it, then propose it and finish through the SASE final skill.

The screenshot matches the draft’s example. I also confirmed that `clean_line()` and `protect()` can leave ordinary title text intact. I’ll remove the option to publish linked task titles and check where the filter should preserve useful labels.

I’ve revised the plan to keep bead IDs, distinct aliases, and named whole notes. It now covers empty labels and missing blocks whose note still resolves. I also found that an existing test already exercises two headings, so the plan reuses it to check that only the empty heading disappears.

Reviewed, improved, and proposed the plan for `sase-22y`. **Validation passed with zero warnings**, and the proposal is staged for approval.

I removed the option to publish linked task titles because it could expose private task text on public beads. The revised plan preserves useful aliases, named notes, and bound bead references while hiding empty headings and uninformative lines.

I also strengthened the test coverage after checking the existing renderer and tests.

Only the plan was edited. No implementation or vault changes were made, and the bead remains open.
