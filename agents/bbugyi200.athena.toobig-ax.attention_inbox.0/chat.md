# Chat History - ace-run (toobig-ax.attention_inbox.0)

- **TIMESTAMP:** 2026-11-30 08:33:32 EST
- **MODEL:** grok/grok-4.6
- **AGENT:** toobig-ax.attention_inbox.0

## Prompt

%auto
%id(attention_inbox.0, clan=toobig-ax)
%model:@medium
%queue(capacity=5)
#gh:gh_sase-org__sase Can you help me split the `src/sase/dispatch/attention_inbox.py` file into multiple files? Use your best
%wait:toobig-ax.remote_attention.0
judgment, but keep every resulting file at 500 lines of code or fewer.

Preserve behavior and the original module's public import path. A facade may re-export
public names, but never `_private` names. Never import a `_`-prefixed name across the
new modules. If more than one new module needs a helper, give it a public name inside an
already-private (`_`-prefixed) module; move a helper used by only one other module into
that module instead. Keep test monkeypatch targets working, or retarget the tests.

Before finishing, run `just _lint-symvision`, `just _lint-mypy`, and `just _lint-toobig`
individually. Fix every issue in a file the split touched, even if an earlier
`just check` stage is already red. Then run `sase tool run check`.

## Response

I'll split `attention_inbox.py` into modules of 500 lines or fewer while preserving public imports and behavior. First I'll read the file, its tests, and the lint/split conventions.

I'll pull the lint notes, the current module, and similar dispatch splits so the new layout matches project conventions.

I'll inspect the file's structure, similar splits, and the tests' monkeypatch targets next.

I'll split along inventory, policy, projection, and reconcile, keep the public facade, and retarget the monkeypatches those tests use.

The late sender import in reconcile is unnecessary; I'll fold it into the top-level imports.

I'll retarget the remaining monkeypatches with string paths so tests don't import the private reconcile module.

Formatting is clean. Next I’ll run the three required lints separately and fix anything they report.

Symvision, mypy, and toobig all passed. I'll run the inbox tests first, then `sase tool run check`.

The acceptance test still calls a helper that moved to `_remote_attention_notices`. I'll retarget that import in the file the split already touched.

Inbox tests passed. Next I’ll run `sase tool run check` for the full lint and scoped-test gate.

Split `src/sase/dispatch/attention_inbox.py` into focused modules, all under 500 lines, with the original public import path kept as a facade.

**Layout**
- `attention_inbox.py` (100) — public facade: constants, fetch, re-exports
- `_attention_inbox_shared.py` (94) — constants, types, shared helpers
- `_attention_inbox_inventory.py` (271) — inventory parse and inbox policy
- `_attention_inbox_project.py` (258) — notification projection and followed toasts
- `_attention_inbox_reconcile.py` (397) — durable-row reconcile

Shared helpers used by more than one module got public names in the private modules (`inventory_entries`, `inbox_policies`, `project_remote_attention_notification`, `InventoryEntry`, `stripped_string`, and so on). No `_`-prefixed names are imported across the new modules, and the facade does not re-export private names.

**Tests**
Monkeypatches for `_snapshot_local_bead_coverage`, `load_notifications`, and `reconcile_notification_rows` now target the modules that own those names. The acceptance test import for followed-toast helpers was retargeted to `_remote_attention_notices`.

**Verification**
- `just _lint-symvision` — pass
- `just _lint-mypy` — pass
- `just _lint-toobig` — pass
- `sase tool run check` — pass (`71b40027e5dac410438b576ec689b507`)
