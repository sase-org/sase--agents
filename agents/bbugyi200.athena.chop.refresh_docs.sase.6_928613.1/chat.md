# Chat History - ace-run (chop.refresh_docs.sase.6_928613.1)

- **TIMESTAMP:** 2026-12-30 17:44:33 EST
- **MODEL:** claude/opus
- **AGENT:** chop.refresh_docs.sase.6_928613.1

## Prompt

#gh:sase-org/sase
%id(chop.refresh_docs.sase.6_928613.1, tribe=chop)
%queue(capacity=20)
%queue(weight=4)
Refresh the documentation for sase.

Review the current repository behavior and the changes since the last documentation
refresh. Update user-facing documentation so it is accurate, complete, and clear to
someone new to the project. You may only create, modify, or delete documentation
files, such as Markdown or other docs-tree content, READMEs, and doc-adjacent assets.
You MUST NOT create, modify, or delete source code, tests, build configuration, or any
other non-documentation file, even to fix a bug you are confident about.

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

I'll start with the docs contract, the relevant memories, and the last refresh point.

The commits since the last refresh mostly shipped with their own docs. I'm now looking for gaps: pages that describe the changed behavior but weren't updated, and claims that don't match the code.

Now the edits.

Symvision passes once the `sase-bob` checkout is present, so all 23 stages are green. Submitting the declaration.

I refreshed the docs for the ten commits since the last refresh this morning. Most of them already shipped with accurate docs, so I corrected the pages they missed: nine reference pages, with no code changes and no pages moved.

**What changed**
- **Forced name reuse:** replacing an agent under the same name now saves its unfinished work as a snapshot, frees its workspace and notifies you. This was only documented for `sase bead work`.
  - The agent sessions page now explains it, including when SASE refuses and that snapshots are deleted after 30 days.
  - The pages on agent restarts and held workspaces link there, and the notification list names it as a cause of `workspace-rescue`.
- **Projects not set up:** the memory and artifact pages say that `-p` with a configured project missing from this machine fails and names the `sase project add` command to run.
- **PLAN lane:** the new `Research` row is described.
- **`sase bead work` with several targets:** if a launch leaves agents out, later targets are not launched.
- **Capacity badge:** I fixed a sentence about when it turns gold, because a recent insertion had made it unclear.

**Checks**
- All 23 stages of `just check` pass, including the strict docs build, the link check and 1,297 selected tests. I ran the stages side by side instead of through `sase tool run check`, so there is no single recorded `check` run.
- The unused-symbol check (symvision) failed at first because the linked `sase-bob` checkout was missing in this workspace. It passed once I opened that repo.

**For follow-up**
- I found no code bugs and no unresolved conflicts between code and docs.
- Three contributor pages were already over their 8,000-word budget and could be split: `development.md`, `perf-runbook.md` and `rust-backend.md`.

The commit is declared, and SASE will create it now that this turn is ending.
