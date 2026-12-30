- **AGENTS:**
  - [bbugyi200.athena.chop.refresh_docs.sase.6_928613.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.chop.refresh_docs.sase.6_928613.1/README.md)

#gh:sase-org/sase %id(chop.refresh_docs.sase.6_928613.1, tribe=chop) %queue(capacity=20)
%queue(weight=4) Refresh the documentation for sase.

Review the current repository behavior and the changes since the last documentation
refresh. Update user-facing documentation so it is accurate, complete, and clear to
someone new to the project. You may only create, modify, or delete documentation files,
such as Markdown or other docs-tree content, READMEs, and doc-adjacent assets. You MUST
NOT create, modify, or delete source code, tests, build configuration, or any other
non-documentation file, even to fix a bug you are confident about.

When documentation and code disagree, document the actual current behavior; never change
the code to match the prose. If you identify a suspected code bug, describe it in your
final response so a human or separately scoped agent can pick it up (and you may also
note it in the commit message body), but do not fix it. Run the repository's
documentation checks when you change files.

Documentation-contract constraints. When the repository defines a documentation contract
(a docs map or a "writing docs" page), follow its page types, word budgets, and
change-to-docs routing; otherwise use your best judgment for that project's layout:

- Keep each page in its single mode: tutorials and guides direct, concepts explain,
  reference lists facts.
- Propose a split instead of growing an over-budget page.
- In tutorial, guide, and concept pages, fix broken steps only; do not expand them.
- Never move pages between sections or tabs.
- Report code/docs disagreements in your final response instead of writing docs prose
  about them.
