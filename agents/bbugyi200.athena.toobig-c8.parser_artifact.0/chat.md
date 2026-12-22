# Chat History - ace-run (toobig-c8.parser_artifact.0)

- **TIMESTAMP:** 2026-12-22 17:05:52 EST
- **MODEL:** claude/opus
- **AGENT:** toobig-c8.parser_artifact.0

## Prompt

%id:toobig-c8.parser_artifact.0
%clan(toobig-c8, tribe=chop, summary=[[[bold #D75FFF]◆ TOOBIG SPLIT · 1 OF 40 FILES[/bold #D75FFF]
[bold #87D7FF]MISSION[/bold #87D7FF]
[dim #D7D7FF]Decompose oversized Python modules into focused, reviewable units[/dim #D7D7FF]
[dim #D7D7FF]without changing behavior.[/dim #D7D7FF]

[bold #87D7FF]TARGETS[/bold #87D7FF]
[#87D7FF]• 746  src/sase/scripts/sase_chop_epic_rearm.py cooled[/#87D7FF]
[#87D7FF]• 744  src/sase/main/parser_artifact.py[/#87D7FF]
[#87D7FF]• 738  src/sase/macro/sase_block.py[/#87D7FF]
[#87D7FF]• 733  src/sase/agents_sync/_publication_replay_recovery_apply.py[/#87D7FF]
[#87D7FF]• 731  src/sase/axe/run_agent_exec_plan_accept.py[/#87D7FF]
[#87D7FF]• 722  src/sase/main/repo_handler_common.py[/#87D7FF]
[#87D7FF]• 719  src/sase/core/wait_dependency_resolution/_index_candidate_queries.py[/#87D7FF]
[#87D7FF]• 714  src/sase/bead/_sync_git.py[/#87D7FF]
[#87D7FF]• 713  src/sase/llm_provider/usage/_facade.py[/#87D7FF]
[#87D7FF]• 709  src/sase/snippet/catalog.py[/#87D7FF]
[dim #A8A8A8]…and 30 more[/dim #A8A8A8]

[dim #A8A8A8]2 scan roots · limits 1,000 / 850 / 700 · floor 700 · worst-first[/dim #A8A8A8]]])
%model:@medium
%auto
%queue(capacity=5)
#gh:gh_sase-org__sase Can you help me split the `src/sase/main/parser_artifact.py` file into multiple files? Use your best
judgment, but keep every resulting file at 500 lines of code or fewer.

Preserve behavior and the original module's public import path. A facade may re-export
public names, but never `_private` names. Never import a `_`-prefixed name across the
new modules. If more than one new module needs a helper, give it a public name inside an
already-private (`_`-prefixed) module; move a helper used by only one other module into
that module instead. Keep test monkeypatch targets working, or retarget the tests. When
a helper is used by only one production module, keep its name `_`-prefixed even if tests
use it: update those tests to exercise the behavior through the owning module or
retarget their import/monkeypatch instead of preserving a public alias for the test.

Before finishing, run `just _lint-symvision`, `just _lint-mypy`, and `just _lint-toobig`
individually. If `_lint-symvision` reports that the linked `sase-bob` checkout is
missing, open it with `sase repo open sase-bob` and rerun the lint. Fix every issue in a
file the split touched, even if an earlier `just check` stage is already red. Then run
`sase tool run check`.

## Response

The footprint catalog resolves through the registry, so it still points at `register_artifact_parser`. I'll dump the whole parser tree before splitting so I can compare it afterwards.

`sase tool run check` passed at every stage. Now I'll get the finalizer context.

I split `src/sase/main/parser_artifact.py` (744 lines) into five files, the largest 344 lines. `register_artifact_parser` still imports from the original path, and no tests needed changing. The commit is submitted; the host makes it when this turn ends.

| File | Lines | Contents |
|---|---|---|
| `parser_artifact.py` | 97 | the `sase artifact` group parser, which registers every subcommand in the original order |
| `parser_artifact_query.py` | 294 | `list`, `open`, `pane`, `path`, `read`, `resolve`, `show` |
| `parser_artifact_retention.py` | 344 | `prune`, `prune-runs`, `reclaim`, `trash` |
| `parser_artifact_store.py` | 160 | `create`, `doctor`, `stats` |
| `_parser_artifact_shared.py` | 21 | `positive_int`, used by both the query and retention modules |

`_positive_float` is only used by `resolve`, so it stays private in the query module.

**One visible change:** argparse puts the converter's function name in its error for non-numeric input. For example, `sase artifact read … -n abc` now says `invalid positive_int value` instead of `invalid _positive_int value`. This follows from your rule that shared helpers get public names, and nothing in the source, tests or docs relies on the old wording.

**Checks:**
- **Parser comparison:** a full dump of the parser tree (help text, options, defaults and order) is byte-identical before and after.
- **Lints:** `_lint-mypy` and `_lint-toobig` passed. `_lint-symvision` failed at first because the `sase-bob` checkout was missing, and passed once I opened it.
- **Full check:** `sase tool run check` passed at every stage, including the scoped tests.
