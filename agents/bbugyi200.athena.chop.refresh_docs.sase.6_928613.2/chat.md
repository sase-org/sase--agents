# Chat History - ace-run (chop.refresh_docs.sase.6_928613.2)

- **TIMESTAMP:** 2026-12-30 18:43:15 EST
- **MODEL:** claude/opus
- **AGENT:** chop.refresh_docs.sase.6_928613.2

## Prompt

#gh:sase-org/sase
%id(chop.refresh_docs.sase.6_928613.2, tribe=chop)
%wait:chop.refresh_docs.sase.6_928613.1
%queue(capacity=20)
%queue(weight=4)
Inspect the documentation changes made by the update agent for sase.

Verify every changed description against the current system behavior rather than
assuming it is true. Improve clarity for a new user, especially where terminology or
workflow ordering could be misunderstood. You may only create, modify, or delete
documentation files, such as Markdown or other docs-tree content, READMEs, and
doc-adjacent assets. You MUST NOT create, modify, or delete source code, tests, build
configuration, or any other non-documentation file, even to fix a bug you are
confident about.

When documentation and code disagree, document the actual current behavior; never
change the code to match the prose. If you identify a suspected code bug, describe it
in your final response so a human or separately scoped agent can pick it up (and you
may also note it in the commit message body), but do not fix it. Run the repository's
documentation checks when you change files.

Documentation-contract constraints. When the repository defines a documentation
contract (a docs map or a "writing docs" page), follow its page types, word budgets,
and change-to-docs routing; otherwise use your best judgment for that project's
layout:

- Keep each page in its single mode: tutorials and guides direct, concepts explain,
  reference lists facts.
- Propose a split instead of growing an over-budget page.
- In tutorial, guide, and concept pages, fix broken steps only; do not expand them.
- Never move pages between sections or tabs.
- Report code/docs disagreements in your final response instead of writing docs prose
  about them.

## Response

Now the code behind each claim.

The multi-target stop, the rescue store and the not-set-up errors match the code so far. Next I'm checking the PLAN `Research` row, the gold badge, and the agent restart path.

`sase agent restart` releases the workspace claim in its stop step, before the wipe that saves work runs. That could make the new "saved as a snapshot" sentence false, so I'm tracing it.

The code suggests a snapshot is only made when the replaced turn still holds its workspace. I'll confirm that with a throwaway test outside the repo rather than rely on reading alone.

Confirmed for `sase agent restart`: its stop step frees the workspace first, so no snapshot is made. Now the live-turn case.

The live-turn run hung because my child process kept the output pipe open. I'll clean up that process, bound its lifetime, and run the other checks alongside it.

Confirmed: snapshots are saved only for a turn that still holds its workspace. A live turn frees its own workspace when stopped. A few remaining facts to check before editing.

Everything is verified, so I'm making the edits.

I checked every description the update agent changed in `bb05da26ba` (nine reference pages) against the code. One claim was wrong, and I corrected it. I also tightened wording across eight of the pages, and the commit is submitted.

**What was wrong:** the docs said that reusing an agent's name, including through `sase agent restart`, always saves its unfinished work as a snapshot. I tested this with throwaway tests, since deleted. A snapshot is saved only when a finished turn still holds its workspace.
- **Running turn:** it frees its workspace as it stops, so nothing is saved then.
- **`sase agent restart`:** it frees the workspace before the step that would save the work.
- **What happens to the files:** in both cases they stay in the old checkout until another launch prepares it and saves them. `agent-sessions.md` and `agents-tab-modes.md` now say this.

**Clearer wording:**
- When name reuse is refused, including for hijacked agents and agents paused for a reboot.
- What to run when a project isn't set up on this machine.
- Which badge turns gold.
- What the `Research` row shows.
- Which targets `sase bead work` skips after a partial launch.

**Checks:** `docs-check`, `docs-lint` and the Markdown format check pass. `sase tool run check` failed at the `symvision` lint, so its later stages, including tests, didn't run. The errors are about source references to the external `sase-bob` repo, and I changed only docs. The likely cause is the stale clone cache tracked in `sase-20b`, but I didn't confirm that.

**Suspected code bugs (not fixed):**
1. `execute_agent_restart` calls `kill_named_agent` or `dismiss_named_agent`, which release the workspace, even a pinned one, before the cleanup that saves work. A running turn stopped by name reuse skips the snapshot in a similar way. Commit `8c17c6782f` suggests the work was meant to be saved.
2. When work can't be saved but the workspace is freed anyway, only `sase bead work` prints the warning. Other relaunches drop it silently.
3. The `workspace-rescue` notification says to fetch a bundle and apply a patch. Snapshots contain a Git pack instead, so those instructions don't fit them.
