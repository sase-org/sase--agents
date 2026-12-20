# Chat History - ace-run (chop.refresh_docs.sase.7_270419.1)

- **TIMESTAMP:** 2026-12-20 02:33:57 EST
- **MODEL:** agy/gemini-4-neon-high
- **AGENT:** chop.refresh_docs.sase.7_270419.1

## Prompt

#gh:sase-org/sase
%id(chop.refresh_docs.sase.7_270419.1, tribe=chop)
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

Refreshed the SASE documentation to reflect changes since the last refresh (`0eee8fb87b..HEAD`), keeping all edits strictly within `docs/` and honoring the documentation contract in [writing-docs.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/docs/contribute/writing-docs.md).

### Summary of Documentation Updates

- **Macros & task-bead dispatch**
  - [fields.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/docs/reference/macros/fields.md): Added the `task_dispatch` frontmatter reference (`prompt_input`, `bead_input`, `delivery_kind`, `output_stores`, `plan_arg`, `linker_args`) and core validation behavior; updated page description and regenerated [docs/README.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/docs/README.md) and [docs/llms.txt](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/docs/llms.txt).
  - [templating.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/docs/reference/macros/templating.md): Documented `{{ bead_id }}` and its availability in bead-bound runs and task `sase_block` drafts.
  - [bead-work.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/docs/reference/work-units/bead-work.md): Documented all three `sase bead work <task-id>` dispatch paths (`sase_block` single-worker and declared `task_dispatch` swarms, `mode=research` research swarms, and standard single-worker tasks), plus `tier: legend` multi-phase plan support and parent-bead restrictions.
- **Legend plan tier across Work Units, Notifications, and TUI**
  - [plans.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/docs/reference/work-units/plans.md), [cli-workflows.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/docs/reference/work-units/cli-workflows.md), [plan-cli.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/docs/reference/work-units/plan-cli.md), and [bead-tui.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/docs/reference/work-units/bead-tui.md): Added `tier: legend`, `--kind legend`, `sase plan search --kind legend`, `✵ legend` bead badge, and `LEGEND APPROVED` / `LEGEND CREATED` supervisor handoff behavior.
  - [agent-statuses.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/docs/reference/tui/agent-statuses.md), [agent-workflows.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/docs/reference/tui/agent-workflows.md), [agents-main-deck.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/docs/reference/tui/agents-main-deck.md), and [agents-tab-panels.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/docs/reference/tui/agents-tab-panels.md): Added `LEGEND`, `LEGEND APPROVED`, `LEGEND CREATED`, and `LEGEND FAILED` statuses (including resumable `PLAN COMMITTED` / `EPIC CREATED` / `LEGEND CREATED`), `✵ Legend Review` modal features, `R` research-overlay precedence over reset-all when `research:` is declared, `l` Legend custom approval and Epic/Legend capacity controls, non-auto-approvable legend policy, and `legend` effective tier in `SASE CONTEXT / PLAN`.
  - [notification-gates.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/docs/reference/automation/notification-gates.md), [notification-types.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/docs/reference/automation/notification-types.md), [notifications.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/docs/reference/automation/notifications.md), and [notifications-modal.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/docs/reference/tui/notifications-modal.md): Added `tier: legend` coverage on `epic_plan` (`EpicApproval`), `📜` / `[legend]` inbox styling, `Legend ready` toasts, and arrival bell behavior.
- **Providers, commit expectations, monitors, and mobile gateway**
  - [retry-and-fallback.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/docs/reference/providers/retry-and-fallback.md): Added Grok's `"max_tokens_truncation"`, `"response truncated by max_tokens"`, `'"retry_deadline"'`, and `"headless retry deadline"` provider-supplied retry patterns.
  - [models.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/docs/reference/providers/models.md): Updated Reasoning Effort to match `honoured_reasoning_effort` (unhonored config-derived defaults are dropped at launch selection instead of persisted in `agent_meta.json`, and follow-up readers/displays filter older metadata).
  - [commit-expectation.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/docs/reference/agents/commit-expectation.md): Clarified that planning launches (`#plan` and `large`/`xlarge` phases or tasks) are not stamped for commit expectations.
  - [monitor-operations.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/docs/reference/automation/monitor-operations.md): Noted that wait aggregates, stranded checks, and escalation checks honor live follow-up launch receipts.
  - [mobile-gateway-api.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/docs/contribute/mobile-gateway-api.md): Documented notification-bridge `schema_version` 6 and optional `expected_gate_id` / `expected_version` gate-identity guards (`gone_stale` on mismatch).

### Verification

- **Passed:** `just fmt-md-check`, `just fmt-docs-check`, `just docs-gen-check`, `just docs-lint` (0 errors; only the 3 pre-existing `contribute/` budget warnings), `just docs-check` (strict MkDocs build, 3,305 URLs checked, blog import fixture check), `just validate`, and `just validate-committed-plans`.
- **Pre-existing non-docs check failure (`sase tool run check`):** All formatting, generated-docs, ruff, mypy, feature-flag, pyscripts, test-waits, shared-utilities, eager-annotations, changelog, and terminology stages passed; `lint (symvision)` failed on pre-existing external-repo pragmas in [bead_binding.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/src/sase/agent/bead_binding.py) and [approved_launch.py](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/src/sase/bead/approved_launch.py) because the workspace's linked `sase-bob` checkout does not yet reference those symbols. No source or non-doc files were modified.

### Proposed Split & Follow-ups

- **Budget split candidate:** [agent-statuses.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/docs/reference/tui/agent-statuses.md) sits near the 6,000-word `reference/` ceiling (trimmed during this edit to stay within budget). Consider splitting **Agent Data Decks and Cards** and **Finalizers on the Agents Tab** into a dedicated `reference/tui/` page using `tools/docs_split`.
- **Guide/contract note:** `start/`, `guides/`, and `concepts/` were audited against current behavior with no broken steps found and were left untouched per contract.
