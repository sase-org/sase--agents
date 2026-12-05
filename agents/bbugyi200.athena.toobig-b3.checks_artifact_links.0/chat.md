# Chat History - ace-run (toobig-b3.checks_artifact_links.0)

- **TIMESTAMP:** 2026-12-05 16:03:45 EST
- **MODEL:** codex/gpt-6-luna
- **AGENT:** toobig-b3.checks_artifact_links.0

## Prompt

%id:toobig-b3.checks_artifact_links.0
%clan(toobig-b3, tribe=chop, summary=[[[bold #D75FFF]◆ TOOBIG SPLIT · 1 FILE[/bold #D75FFF]
[bold #87D7FF]MISSION[/bold #87D7FF]
[dim #D7D7FF]Decompose oversized Python modules into focused, reviewable units[/dim #D7D7FF]
[dim #D7D7FF]without changing behavior.[/dim #D7D7FF]

[bold #87D7FF]TARGETS[/bold #87D7FF]
[#87D7FF]• 711  src/sase/doctor/checks_artifact_links.py[/#87D7FF]

[dim #A8A8A8]2 scan roots · limits 1,000 / 850 / 700 lines · sequential queue[/dim #A8A8A8]]])
%model:@medium
%auto
%queue(capacity=5)
#gh:gh_sase-org__sase Can you help me split the `src/sase/doctor/checks_artifact_links.py` file into multiple files? Use your best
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

I’ll inspect the module and its tests first, then split it around coherent responsibilities while preserving the existing import path and monkeypatch seams. I’ll also read the required lint guidance and run each requested lint command separately before `sase tool run check`.

The file has three natural areas: aggregate link integrity, cutover-marker checks, and primary/sidecar link-dirt inspection and repair. The existing tests patch private resolver names through the old module, so I’m mapping those patch points before deciding the facade/test changes.

The implementation is now divided into a shared resolver module plus aggregate, cutover, and sidecar repair modules, with the original module acting as a public facade. I caught and fixed two extraction details before verification: the sidecar records need their dataclass decorators, and the resolver alias must avoid shadowing the local project-key value.

Symvision found one issue: the sidecar dirt collector is only consumed inside its implementation and the tests, so it should remain private. I’m restoring its private name while keeping the tests aimed directly at the new implementation module, then I’ll rerun Symvision before moving to mypy.

The three requested standalone gates now pass: Symvision, mypy, and toobig. Each implementation file is well below 500 lines. I’m starting the requested `sase tool run check` now; it will also exercise the retargeted doctor tests.

The wrapped check has cleared formatting, mypy, and feature-flag lint so far; it is still running through the remaining checks and scoped tests.

The check has also passed Symvision and documentation contract lint. I’m waiting for the remaining verification stage and its final result.

Whole-repo lint and SASE validation have passed. The check is still in its test stage and has not reported any failures.

The scoped test lane is taking longer than the lint stages but remains active. I’m keeping the same check run open so its recorded result is complete.

The check uncovered three stale aggregate monkeypatch strings in the tests: they still named `project_key`, while the implementation now exposes the imported helper locally as `resolve_project_key`. I’ve retargeted those strings and am rerunning the wrapped check to confirm the complete lane is green.

The rerun is clean through mypy, feature flags, and Python script lint so far. `git diff --check` is also clean, and all five module files remain under 500 lines.

The rerun has passed Symvision and SASE validation. It is entering the scoped test lane again; the earlier run’s only failures were the monkeypatch paths now fixed.

The second scoped test run is still active without new failure output. I’m waiting for the named ToolRun to settle rather than treating the earlier run’s red result as final.

The rerun passed: `sase tool run check` reports the scoped test lane succeeded. I’m doing the final workspace and line-count review, then I’ll submit the required SASE final declaration.

Split the artifact-link doctor checks into aggregate, cutover, shared resolver, and sidecar repair modules. The original [checks_artifact_links.py](/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/src/sase/doctor/checks_artifact_links.py) remains the public import facade; every resulting file is under 500 lines. Tests now patch the implementation modules directly.

All requested checks passed: `just _lint-symvision`, `just _lint-mypy`, `just _lint-toobig`, and `sase tool run check`. `git diff --check` was clean.
