# Chat History - ace-run (chop.refresh_docs.sase.5_674123.1)

- **TIMESTAMP:** 2026-12-30 10:42:36 EST
- **MODEL:** claude/opus
- **AGENT:** chop.refresh_docs.sase.5_674123.1

## Prompt

#gh:sase-org/sase
%id(chop.refresh_docs.sase.5_674123.1, tribe=chop)
%queue(capacity=20)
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

The venv install ran out the 15 minutes, so I'll find out what it was stuck on before I rerun it. The docs lint and the code reading don't depend on it, so they go in the same batch.

The pages updated with each feature hold up so far. The likelier problem is older pages that these changes made stale, so I'll search for those claims.

Those searches are void: zsh didn't split `$X`, and the `cd` carried over between calls. I'll rerun them from a small script with fixed paths.

I've confirmed several stale spots. Before editing I'll read the deciding code for each, and check the areas I haven't covered yet: takeover, notifications, standing-run weights, service, and TUI.

Formatting only the changed files. I'll also run `_setup` once by itself, because it can refresh the core checkout and the parallel stages shouldn't race on that.

Now I'll run every `check` stage in four parallel groups. That covers the same gates as the serial recipe, and with 64 cores and a load of about 11 there's room for it.

That case passes alone as well, and nothing of mine is still running. Submitting the declaration.

I reviewed the 88 commits since the last docs refresh (28 December) and corrected 14 pages. Most features had already shipped with their docs, so the work was mainly fixing older pages those changes had made wrong. Only documentation files changed; no pages were added or moved, and the host commits them after this turn.

**What I corrected**
- **Disabled projects:** six pages said typing a `#` project ref always re-enables a disabled project. If the project is in your `projects` config, the launch is refused instead.
- **Adding projects:** `sase project add` also accepts a configured project's name, and `sase project list --state not-set-up` shows the ones missing on a machine.
- **Artifacts from other projects:** the artifact pages now explain `-p`, where documents are looked up, and that these reads are audited but add no link.
- **Queue weights:** three pages gave `1.0` as the default without mentioning role weights for coders, epic phase agents and landers.
- **Taking over a bead:** if the agent holding it is hijacked or paused by a restart, the advice is now to continue it or give it up, not stop it.
- **Memory and doctor:** the docs now cover reading another project's core notes, and the `project.configured` check.

**Checks**
- The docs lint, formatting, generated-docs check, strict site build and link check all pass. So do the other lint gates, the 94 selected contract test files and 174 test files that mention the docs.
- **Failing: `just validate`.** The committed `sase/artifact_relations.json` doesn't match this workspace's `sase-core`, which is one commit ahead of the pin. That commit (`9c5844c2`) adds `bead` as a recommended source kind. The file will need `sase memory init` when the pin moves.
- **Not finished: one full test run.** The first test run expanded to the whole suite and hit my 30-minute limit at about 99%, with two failures it didn't name. The three likeliest tests from the last-failed list pass on their own, so these may be flaky, but I couldn't confirm which two failed.

I ran the stages of `just check` separately in parallel, not through `sase tool run check`, so there is no recorded run for it.

**For follow-up**
- I found no code bugs.
- Sharing one `projects` list across machines could use its own guide; today it is only covered in the reference.
- Three contributor pages were already over their word budget and should be split: `development.md`, `perf-runbook.md` and `rust-backend.md`.
