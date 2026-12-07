# Chat History - ace-run (chop.refresh_docs.sase.6_796462.1)

- **TIMESTAMP:** 2026-12-07 03:39:05 EST
- **MODEL:** codex/gpt-6-astra
- **AGENT:** chop.refresh_docs.sase.6_796462.1

## Prompt

#gh:sase-org/sase
%id(chop.refresh_docs.sase.6_796462.1, tribe=chop)
%queue(capacity=1)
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

I’m using the SASE memory and finalization skills to review the documentation contract and recent changes, then update the affected docs and run the required checks.


The last broad refresh was November 27–28. Since then, changes have touched wait targets, workspace repair, monitor recovery, prompt inputs, and fleet notifications. I’m checking what’s already documented so this refresh stays focused and within the page budgets.


Most prompt-input and notification changes already have reference coverage. I found gaps around checkout repair, recovery successors that are slow to confirm startup, and wait annotations in the raw prompt view. I’ll add those details and check the newer statistics and model displays.


The reference edits are drafted. They cover required history preservation, missing remote baselines, recovery startup states, wait annotations, and commit pace. The generated references are already current. The docs linter reports three existing oversized contributor pages; I’m leaving them untouched and will recommend splits.


Verification is running. Formatting, generated-reference checks, and the initial lint stages have passed. I also confirmed an older disagreement: the launch-directive page calls `%model` multi-value, but the parser accepts one model and requires `%{...}` for fan-out. I’ll report that explicitly, as your contract requests.


All ten edited pages remain within their word budgets. The broader check has passed through formatting, type checking, feature flags, and terminology; the docs build is still pending. The `%model` probe confirmed that `:opus,sonnet` becomes one literal model name, while `(opus, sonnet)` is rejected with a fan-out hint.


The lint stages and repository validation have passed. The strict docs build and link checks are now running. The edits also explain the blog importer’s local preview and publish commands; I left the existing oversized contributor pages unchanged.


The docs contract, strict site build, URL checks, and blog import fixture all passed. Only the final scoped test stage is still running.


The full `sase tool run check` passed, including the scoped tests. I’m confirming that only the ten documentation files changed, then submitting the SASE finalizer declaration.


Refreshed 10 documentation pages covering workspace repair, recovery, monitor behavior, TUI waits, statistics, model effort, and blog publishing. Only Markdown changed; no pages moved.

`sase tool run check` passed, including documentation checks, strict build, URL checks, import fixture, and scoped tests.

Reported separately:

- Existing `%model` prose claims multiple values; current parsing accepts one literal model and rejects multiple parenthesized models.
- Development, performance, and Rust-backend contributor pages already exceed their budgets. Recommend splitting them; they remain unchanged.

SASE finalizer declaration accepted.
