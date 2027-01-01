# Chat History - ace-run (sase-2a0.1.land)

- **TIMESTAMP:** 2027-01-01 17:40:32 EST
- **MODEL:** claude/opus
- **AGENT:** sase-2a0.1.land

## Prompt

%auto
#gh:gh_sase-org__sase
%id(land, clan=sase-2a0.1, bead=sase-2a0.1)
%model:@large
%queue(capacity=0.75x)
%w(sase-2a0.1.1,sase-2a0.1.2,sase-2a0.1.3,sase-2a0.1.4, for_epic=false)
%w(bead=sase-2a0.1.1)
%w(bead=sase-2a0.1.2)
%w(bead=sase-2a0.1.3)
%w(bead=sase-2a0.1.4)
You are the land agent for epic bead sase-2a0.1: verify the epic is truly complete, integrate it with changes
that landed since it started, then close it out. If SASE says your bead changed, read it before you continue.

Do not run `just check-full` unless this prompt or the user explicitly tells you to. File-change verification is
`just check`. A `just check` pass with a `just check-full` failure is a test-infrastructure bug, not remaining
epic work.

1. Verify. Run `sase bead read sase-2a0.1 -r "Need the epic scope, children, and linked plan file"`, review the epic bead's own notes, then
   run `sase bead read <child-id> -r "Need the child scope and notes"` on every child and review every child note. Confirm each note was addressed, and confirm the work honored the epic's DECISIONS, and read the
   actual source code and the epic's commits (bead IDs appear in commit messages) to confirm the work previous
   agents reported complete really is. While reviewing child beads, collect every `PROPOSED FOLLOW-UP:` note entry.
   Also audit every `NO COMMIT (<kind>): <detail>` child note: confirm the phase truly needed no commit, and treat
   a `blocked`, `incomplete`, or `unexplained` one as unfinished epic work until you verify otherwise.

2. Integrate. Changes committed since this epic started could not integrate with this epic's feature while it was
   incomplete. Find them (e.g. `git log` since the first commit mentioning sase-2a0.1, excluding the epic's own
   commits; in a PR workflow also review commits on the base branch) and update anything that should now use what
   this epic added or that duplicates or conflicts with it. This integration is part of the epic's work.

3. Land. Unresolved issues caused by this epic remain epic work: plan and finish them before closing. For each
   genuinely distinct follow-up that is not caused by the epic, use `/sase_new_task` with details identifying the
   proposing bead; it will corroborate a duplicate, attach a causally related active-epic issue, or create a sized
   task as appropriate. Record every outcome, including why any proposal was declined, in your close note. Before
   closing, run `sase bead epic-symbols sase-2a0.1`. Every listed `--epic-symbol` entry is keyed to this epic
   or one of its phases and goes stale the instant that bead closes. For each entry, either resolve the symbol
   (wire it up, privatize it, add a non-test pragma, or delete it per the Symvision epic-whitelist policy) or,
   only when a still-open later bead still needs the exemption, re-key the Justfile line to that open bead. Do not
   leave that judgment for the next agent. `sase bead close` refuses while any of these entries remain. If `sase bead read sase-2a0.1` shows a linked `task` `parent_bead` with `close_requires_return` and `close_on_delegated_child`, record `sase bead return <parent-bead> -o done -s "<summary>" -v "<verify>" -e <evidence...>` (or `--no-evidence "<why>"` if non-artifact/non-commit) before closing `sase-2a0.1` so delegated parent close can roll up the task in the same step. Close the
   epic with `sase bead close sase-2a0.1 --note "<what you verified in steps 1-2>"`. After closing, run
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
any proposal was declined, with `sase bead note sase-2a0.1 "..."`. The tale's final step must be this epic's
closeout, written concretely so the coder needs no other context: resolve or re-key every
`sase bead epic-symbols sase-2a0.1` entry, then close the epic with
`sase bead close sase-2a0.1 --note "<verification>"`, run `just symvision`, and set `status: done` in the
epic's plan file (the PLAN path shown by `sase bead read`); when the epic has a `parent_bead`, handle that parent
as described in the final paragraph below, using the concrete parent ID. The step-3 rules still apply in the tale:
never use `--force` merely to make the close succeed, and never use `--force` to advance a successful nested
landing. For the child-epic path: Do not include this epic's close, symvision pass, or plan-file status update
as a child phase; the child epic's `parent_bead` link is the handoff that lets its land agent resume this
interrupted landing after the child lands.

After the current epic closes, inspect the linked `parent_bead` from `sase bead read sase-2a0.1 -r "Need the parent link"`. If there is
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

I'll split slow checks into independent parts and run them side by side from here. Next I'm reading the plan, the commits and the drift together.

Reading the three big diffs while the epic's own test files run in independent groups.

The 33 fixture errors didn't reproduce when that file ran alone, so I need their cause. I'm splitting that check by file, alongside the sase-core review and the dry run with this checkout's own CLI.

The repo ships a `fakey` provider, so a real planner-to-coder session may be possible in an isolated home. Looking at the sanctioned harnesses for it, and starting the follow-up triage.

Only Markdown formatting failed, on my own edit. I'll fix that and restart the check while I read up on `fakey` for the live session.

I need the venv's Python for that tool. Also, `sase-2at` has just landed on the same Queue field, so I'll fast-forward to integrate with it and then measure.

Both fixes are clear. The role-line lookup belongs in `_queue_budget.py`, which the row mark, clan badge and Queue field already share. That also lets me drop the field's separate fallback.

That edge is gone: 11,336,206 bytes, 30,743 under the cap, so master's red guard goes green. Now the shared role-line lookup.

9,485 Agents tests, the import guard and 17 snapshots pass. One typing fix, then the full check on the final tree, with a second live run beside it against the merged code.

The live run holds on the merged code too. The check outlived my one-hour cap, so I'm checking whether it's still going before I restart anything.

It's still running: 34 minutes into the full suite on my tree. I'll join that run, and meanwhile record the triage and remove the temp files I made.

All three directories are my own live-run homes, so I'll delete exactly those. Then I'll identify my check run and join it.

`8a67a4b9` is mine. I'll wait for it, and get the remaining parent closeout inputs in parallel.

The check passed in full: every lint gate and the whole test suite. Closing out in the required order: the parent's return first, then the epic.

The epic closed, and the parent Bob task rolled up with it. What's left is the two beads this work resolves, the plan status and the symvision check.

Epic `sase-2a0.1` is complete and closed, and its parent Bob task `sase-2a0` closed with it. The full check passed: every lint gate and the whole test suite. The host commits my landing changes after this turn.

**What I verified**
- All four phases do what the plan asked, and only the branches you chose were built.
- Every row of the plan's first table behaves as written.
- I ran a real planner-to-coder session with the fake test provider in an isolated home, with a machine limit of 4 and the line `%q(0.5x, p=20, role=worker)`. The coder queued at `0.5x` and priority 20 even though 3 units were free, and started once the other agent finished.
- I did not launch a real epic under a role line. Tests and dry runs cover that path.

**What I fixed while landing**
- **Row mark:** `sase-2at` landed during this work and adds limits like `c24*` to agent rows, but it skipped limits that come from a role line. A running coder's row now shows them too, for example `▰4 c16*`.
- **TUI startup:** the second phase had added most of the code that pushed the TUI import guard over its cap on master. That code now loads only when used, so the guard passes again.
- **Docs:** two pages didn't list `role=` among the keywords that complete on `%queue`.

**Beads**
- **Closed as fixed:** `sase-25u` (a cleared queue limit came back) and `sase-29j` (the import guard).
- **Filed:** both bugs are older than this epic.
  - `sase-2b5`: a cleared priority comes back on the next queue poll.
  - `sase-2b6`: a typo beside `capacity=` gets a misleading "renamed" error.
- **Added evidence to:** `sase-20b` and `sase-28q`.
- **Declined:** one proposed follow-up, because the second phase had already fixed it.

**Known limit:** if you clear a queued coder's limit, a full `sase agent restart` of that coder brings the role line's limit back.

To try it, launch `%q(0.5x, role=worker) #plan` and look for the `worker turns:` line on the Agents tab.
