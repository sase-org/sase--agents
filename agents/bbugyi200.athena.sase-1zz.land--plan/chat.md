# Chat History - ace-run (sase-1zz.land--plan)

- **TIMESTAMP:** 2026-12-18 20:56:18 EST
- **MODEL:** agy/gemini-4-neon-xhigh
- **AGENT:** sase-1zz.land--plan

**Plan:** /home/bryan/.sase/plans/202612/finish_sase_0_19_1_release.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/finish_sase_0_19_1_release.md`

> - **PARENT:** [202612/publish_next_sase_release.md](202612/publish_next_sase_release.md)
> # Finish `release.yml` Gaps, Cut `sase-core`, and Publish `sase` `0.19.1` to PyPI
> ## Governing Decisions
> This child epic of `sase-1zz` obeys the following SASE architectural decisions:
> - `decisions:ci-two-speed-split` — Master pushes run `Master Gate`, while exhaustive
>   `ci.yml` runs on schedule as `Full CI` and inside `release.yml`'s `qualify-ci` against
>   the published `sase-core-rs`.
> - `decisions:check-full-is-explicit` — Agents default to `sase tool run check` and never
>   run `just check-full` unless explicitly instructed.
> - `decisions:guarded-recipes` — Agents invoke `sase tool run check`, never raw

*See full plan file for details.*

## Prompt

%auto
#gh:gh_sase-org__sase
%id(land, clan=sase-1zz, bead=sase-1zz)
%model:@xlarge
%w(sase-1zz.1,sase-1zz.2,sase-1zz.3,sase-1zz.4,sase-1zz.5, for_epic=false)
%w(bead=sase-1zz.1)
%w(bead=sase-1zz.2)
%w(bead=sase-1zz.3)
%w(bead=sase-1zz.4)
%w(bead=sase-1zz.5)
You are the land agent for epic bead sase-1zz: verify the epic is truly complete, integrate it with changes
that landed since it started, then close it out.

Do not run `just check-full` unless this prompt or the user explicitly tells you to. File-change verification is
`just check`. A `just check` pass with a `just check-full` failure is a test-infrastructure bug, not remaining
epic work.

1. Verify. Run `sase bead read sase-1zz -r "Need the epic scope, children, and linked plan file"`, review the epic bead's own notes, then
   run `sase bead read <child-id> -r "Need the child scope and notes"` on every child and review every child note. Confirm each note was addressed, and confirm the work honored the epic's DECISIONS, and read the
   actual source code and the epic's commits (bead IDs appear in commit messages) to confirm the work previous
   agents reported complete really is. While reviewing child beads, collect every `PROPOSED FOLLOW-UP:` note entry.
   Also audit every `NO COMMIT (<kind>): <detail>` child note: confirm the phase truly needed no commit, and treat
   a `blocked`, `incomplete`, or `unexplained` one as unfinished epic work until you verify otherwise.

2. Integrate. Changes committed since this epic started could not integrate with this epic's feature while it was
   incomplete. Find them (e.g. `git log` since the first commit mentioning sase-1zz, excluding the epic's own
   commits; in a PR workflow also review commits on the base branch) and update anything that should now use what
   this epic added or that duplicates or conflicts with it. This integration is part of the epic's work.

3. Land. Unresolved issues caused by this epic remain epic work: plan and finish them before closing. For each
   genuinely distinct follow-up that is not caused by the epic, use `/sase_new_task` with details identifying the
   proposing bead; it will corroborate a duplicate, attach a causally related active-epic issue, or create a sized
   task as appropriate. Record every outcome, including why any proposal was declined, in your close note. Before
   closing, run `sase bead epic-symbols sase-1zz`. Every listed `--epic-symbol` entry is keyed to this epic
   or one of its phases and goes stale the instant that bead closes. For each entry, either resolve the symbol
   (wire it up, privatize it, add a non-test pragma, or delete it per the Symvision epic-whitelist policy) or,
   only when a still-open later bead still needs the exemption, re-key the Justfile line to that open bead. Do not
   leave that judgment for the next agent. `sase bead close` refuses while any of these entries remain. If `sase bead read sase-1zz` shows a linked `task` `parent_bead` with `close_requires_return` and `close_on_delegated_child`, record `sase bead return <parent-bead> -o done -s "<summary>" -v "<verify>" -e <evidence...>` (or `--no-evidence "<why>"` if non-artifact/non-commit) before closing `sase-1zz` so delegated parent close can roll up the task in the same step. Close the
   epic with `sase bead close sase-1zz --note "<what you verified in steps 1-2>"`. After closing, run
   `just symvision` if available to confirm the whitelist is clean. Finally, set `status: done` in the frontmatter
   of the epic's plan file (the PLAN path shown by `sase bead read`). If the close is rejected because leftover
   `--epic-symbol` entries remain, finish that cleanup and close again. If the close is rejected because named
   phases were never completed: finish or reopen them, or record the outcome deliberately with
   `--force --reason ... --resolution canceled|superseded`. Never force merely to make the command succeed, and
   never use `--force` to advance a successful nested landing.

If steps 1-2 uncover remaining work, use your /sase_plan skill to plan it and complete the skill's tier-aware
validate/revalidate/propose loop. Plan only the remaining work. Prefer `tier: tale`: choose a tale whenever one
coding agent can finish the remaining work directly (`xsmall`, `small`, or `medium` per the SASE size guidance).
Author a child `epic` only when the remaining work genuinely needs multiple agents or phases, or is too large
(`large`/`xlarge`) for one agent to implement directly. A tale has no land agent of its own and nothing resumes
this landing after its coder finishes, so a lander-authored tale must finish the landing itself. The tale's
closeout must never wait for, or be ordered after, a step that needs this work's own commit (its SHA, push, or
CI result): closing the epic in the same turn as the final code is the normal landing. After proposing, finish
through `/sase_final` so this lander's integration edits commit before the host adopts the proposal. Before
proposing the tale, finish the step-3 follow-up triage yourself: for each genuinely distinct follow-up that is not caused by
the epic, use `/sase_new_task` with details identifying the proposing bead, and record every outcome, including why
any proposal was declined, with `sase bead note sase-1zz "..."`. The tale's final step must be this epic's
closeout, written concretely so the coder needs no other context: resolve or re-key every
`sase bead epic-symbols sase-1zz` entry, then close the epic with
`sase bead close sase-1zz --note "<verification>"`, run `just symvision`, and set `status: done` in the
epic's plan file (the PLAN path shown by `sase bead read`); when the epic has a `parent_bead`, handle that parent
as described in the final paragraph below, using the concrete parent ID. The step-3 rules still apply in the tale:
never use `--force` merely to make the close succeed, and never use `--force` to advance a successful nested
landing. For the child-epic path: Do not include this epic's close, symvision pass, or plan-file status update
as a child phase; the child epic's `parent_bead` link is the handoff that lets its land agent resume this
interrupted landing after the child lands.

After the current epic closes, inspect the linked `parent_bead` from `sase bead read sase-1zz -r "Need the parent link"`. If there is
no parent bead, finish normally. If the parent is a phase bead, verify this child plan completed the work required
by that phase, close only that parent phase normally with `sase bead close <parent-bead> --note "<what you
verified>"`, and leave the containing epic to its already-waiting land agent. If the parent is a task bead,
check whether it was already closed automatically by delegated parent close or still remains open (for example,
when delegated rollup was withheld until its return is recorded or it did not set `close_on_delegated_child`): verify
this child plan completed the work required by that task, record `sase bead return <parent-bead> -o done -s "<summary>" -v "<verify>" -e <evidence...>`
if `close_requires_return` is true and no return is recorded yet, and close `<parent-bead>` normally with
`sase bead close <parent-bead> --note "<what you verified>"`. If the parent is a plan bead, review
the parent's previous landing note, all descendants and notes, linked plan file, and post-child drift; rerun
descendant and linked-plan readiness checks before closing it. When the parent plan is still complete, retire any leftover `--epic-symbol`
entries first (`sase bead epic-symbols <parent-bead>`), close it normally with
`sase bead close <parent-bead> --note "<what you rechecked>"`, confirm with `just
symvision`, mark its linked plan file done, and then repeat through directly parented plan ancestors
while each remains fully complete. Stop at the first incomplete or ambiguous parent, record a note on that parent describing the blocker,
and report it in your final response.

## Response

Landing verification for epic `sase-1zz` uncovered remaining epic work — `sase-1zz.5` closed `canceled` (so `sase` `0.19.1` is still unpublished on PyPI) and `sase-1zz.3` omitted three spec items — so I triaged all follow-ups via `/sase_new_task`, recorded the audit on `sase-1zz`, and proposed a validated child epic (`parent_bead: sase-1zz`) to finish shipping `sase` `0.19.1` and resume closeout.

### 1. Verification & Integration Audit (Steps 1–2)

- **Phases 1–4 closed `done` and verified on `origin/master`:**
  - `sase-1zz.1` (`steward-core-fix`): `sase-core` commit `fbd166f6` ([policy.rs](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_12/sase/repos/linked/sase-core/crates/sase_core/src/release_steward/policy.rs), 4 unit tests) intact with no later conflicts.
  - `sase-1zz.2` (`ci-fixes`): `sase` commit `d611a69e` intact across all 7 items ([textual_cycle_guards.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_12/src/sase/ace/tui/util/textual_cycle_guards.py), [dev_install_sase_core_rs](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_12/tools/dev_install_sase_core_rs), tests, and 29 Statistics PNGs).
  - `sase-1zz.3` (`train-and-steward-fixes`): `sase` commit `a5e4b812` landed `stash` directory upload fix, `exercise`/`confirm-install` `contents: write`, `publish` `stash` gating, paginated draft lookup in [_release_watch_actions.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_12/tools/_release_watch_actions.py), and `merge_commit_sha` handling in [_release_watch_facts.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_12/tools/_release_watch_facts.py). **Omitted spec items caught in code review:**
    1. [release.yml](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_12/.github/workflows/release.yml#L1094-L1122) job `publish` does not emit `has_uploads` from `Copy only the planned uploads` or guard `pypa/gh-action-pypi-publish@release/v1` for an empty `resume` upload directory.
    2. [release.yml](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_12/.github/workflows/release.yml#L331-L335) job `stash` passes `candidate/dist/*` without explicitly asserting 1 `.whl` and 1 `.tar.gz` before upload.
    3. No Python end-to-end steward decision test exercises `retained_asset_missing=True` -> `abandon_candidate` through `sase_core_rs`.
  - `sase-1zz.4` (`core-release-and-rehearse`): Landed 4 additional fixes (`1b0e21d8c8`, `473691b10a`, `27fb4546e3`, `5854e7dcd1`), published `sase-core-rs==0.46.9` (5 unyanked dists verified on PyPI), abandoned `[ABANDONED] v0.19.0` (verified on GitHub with `candidate-gen1-abandoned-run50198187582-attempt1.json`), cleared `install-smoke` (scheduled run `50311151983` also green), and passed `release.yml` rehearsal `50231485257`.
- **Phase 5 (`sase-1zz.5`, `publish-and-verify`) closed `canceled`:**
  - Reached `releasable` on PR `#327` (`105ee465`) and staged merge gate `custom-5e15854f`, but after `sase-core` advanced past `0.46.9` its cut `50314169496` hit `sase-1vv` (`core_cut_red`, `CORE_LAG` at `941b4303`), and active epic `sase-209` pushed `relaunch_hold.py` to 1192 lines (breaking Master Gate `lint`). `sase` latest on PyPI remains `0.18.1` (`0.19.1` HTTP 404); PR `#327` remains open (`e9c82da5`); `sase-core` PR `#358` (`v0.46.10`) is open with all checks green and `sase-core` master CI (`c362cb16`) is green.
- **Post-start commits, decisions, epic symbols, and unrelated PRs:**
  - Audited all commits since `sase-1zz` started in `sase` (44 commits through `23b70bcb1c`) and `sase-core` (12 commits through `c362cb16`): no conflicts with or regressions of `sase-1zz` fixes.
  - Both epic DECISIONS (`core_cut = dispatch`, `merge_approval = gate`) were honored; zero `NO COMMIT` child notes; `sase bead epic-symbols sase-1zz` is empty.
  - Unrelated open PRs (`#300`, `#301`, `#319`, `#320`, `#323`, `#326`, `#328`, `#330`) were left untouched.

### 2. Follow-Up Triage (`/sase_new_task`)

All five `PROPOSED FOLLOW-UP:` entries were triaged and logged in `sase-1zz` note #1:

- **`sase-1zz.4` #1** (`sase run` / `sase agent wait -a` startup race) → Created ready `large` `task(bug)` **`sase-20j`** (`related` link to `sase-1wo`).
- **`sase-1zz.4` #2** (29 drifted advisory `visual-test` PNGs) → Split by root cause:
  - **`+1` on `sase-1ye`** for the 20 Agents-tab and question-panel PNGs.
  - **`+1` on `sase-1f9`** for intermittent `history_past-frame_dark_60x30`.
  - Created ready `large` `task(ci)` **`sase-20k`** (`related` link to `sase-1ye`) for the 8 deterministic `models_panel_*` / `prompt_model_*` PNG mismatches reproduced locally on clean `origin/master` (`85f9a31599`).
- **`sase-1zz.4` #3 + `sase-1zz.5` #5** (`test_matrix_closed_epic_via_links_panel` flake) → **`+1` on `sase-1zf`**.
- **`sase-1zz.5` #8** (`core_cut_red` / restore core release and refresh `#327`) → **`+1` on `sase-1vv`** for the underlying `sase-core` timing flake; declined a separate task for cutting core / refreshing `#327` / publishing `0.19.1` because that is remaining `sase-1zz` epic work owned by the proposed child epic.
- **`sase-1zz.5` #9** (`src/sase/bead/relaunch_hold.py` 1192 lines `toobig` violation) → Recorded **`DISCOVERED ISSUE:` on active epic `sase-209`** (causal owner via `83cb978037` / `65fd0273c7`); no standalone task bead created.

### 3. Remaining Work Proposal & Finalization

- Authored, validated (0 errors, 0 warnings), and staged child epic [sase_plan_finish_sase_0_19_1_release.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_12/sase_plan_finish_sase_0_19_1_release.md) (`parent_bead: sase-1zz`, `staged_ref: 1e15c39e-d127-4fc8-88a7-f7bbe83b42cc`) with three phases:
  1. `release-yml-and-lint-readiness` (`small`): land the omitted `release.yml` `publish` empty-upload guard, explicit `stash` wheel/sdist checks, Python steward `abandon_candidate` E2E test, and `toobig` readiness check (deferring `relaunch_hold.py` while `sase-209` is active).
  2. `core-cut-and-rehearse` (`medium`, `expect_commit: false`): verify green `sase` Master Gate and `sase-core` CI, dispatch `sase-core` `release-plz.yml` (`core_cut = dispatch`), refresh PR `#327`, and pass a fresh `rehearse`-mode `release.yml`.
  3. `publish-and-verify` (`medium`, `expect_commit: false`): confirm `releasable`, gate-merge PR `#327` (`merge_approval = gate`), monitor `release_watch --until-released` to PyPI confirmation, verify digests/provenance/clean install, register evidence artifacts, and notify `sase-1n6.11.4` and `sase-1s7`.
- Checked `sase final context -f json`: `submission_required: false`, `unscanned_writes: []`, and `handoff.kind: "plan"` staged for host adoption.
