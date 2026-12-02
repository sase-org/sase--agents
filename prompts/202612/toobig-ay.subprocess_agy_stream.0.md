- **AGENTS:**
  - [bbugyi200.athena.toobig-ay.subprocess_agy_stream.0](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-ay.subprocess_agy_stream.0/README.md)

%id:toobig-ay.subprocess_agy_stream.0 %clan(toobig-ay, tribe=chop, summary=[[[bold
#D75FFF]◆ TOOBIG SPLIT · 4 FILES[/bold #D75FFF] [bold #87D7FF]MISSION[/bold #87D7FF]
[dim #D7D7FF]Decompose oversized Python modules into focused, reviewable units[/dim
#D7D7FF] [dim #D7D7FF]without changing behavior.[/dim #D7D7FF]

[bold #87D7FF]TARGETS[/bold #87D7FF] [#87D7FF]• 788
src/sase/llm_provider/_subprocess_agy_stream.py[/#87D7FF] [#87D7FF]• 738
tests/llm_provider/test_agy_stream.py[/#87D7FF] [#87D7FF]• 736
src/sase/llm_provider/_tool_call_agy.py[/#87D7FF] [#87D7FF]• 713
src/sase/llm_provider/agy.py[/#87D7FF]

[dim #A8A8A8]2 scan roots · limits 1,000 / 850 / 700 lines · sequential queue[/dim
#A8A8A8]]]) %model:@medium %auto %queue(capacity=5) #gh:gh_sase-org__sase Can you help
me split the `src/sase/llm_provider/_subprocess_agy_stream.py` file into multiple files?
Use your best judgment, but keep every resulting file at 500 lines of code or fewer.

Preserve behavior and the original module's public import path. A facade may re-export
public names, but never `_private` names. Never import a `_`-prefixed name across the
new modules. If more than one new module needs a helper, give it a public name inside an
already-private (`_`-prefixed) module; move a helper used by only one other module into
that module instead. Keep test monkeypatch targets working, or retarget the tests.

Before finishing, run `just _lint-symvision`, `just _lint-mypy`, and `just _lint-toobig`
individually. Fix every issue in a file the split touched, even if an earlier
`just check` stage is already red. Then run `sase tool run check`.
