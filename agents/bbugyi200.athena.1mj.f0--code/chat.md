# Chat History - ace-run (1mj.f0--code)

- **TIMESTAMP:** 2026-12-14 08:35:47 EST
- **MODEL:** claude/opus
- **AGENT:** 1mj.f0--code

## Prompt

%model:@medium
#gh:gh_sase-org__sase @plan:202612/fix_agent_launched_swarms.md

The above plan has been reviewed and approved. Implement it now.


## Response

I've read the plan and traced both launch routes. Next I'm checking the directive scanner, the typed-plan wire and the existing tests, and then I'll write the routing rule.

The working directory moved into sase-core, so I'm going back to the sase checkout.

Zombies already count as exited, so that's fine. Next I'm checking who creates the artifacts directory and who else reads unit receipts.

The routing, freezing, authorship and settlement changes are written. Next I'll run the related tests, then update them and add the new ones.

All pass on the first run, so I want proof they can fail. I'll disable each behavior in turn and confirm the matching test breaks.

Each one is caught, including the command-execution hole. Now the existing tests that assume a typed plan, plus the settlement tests.

The limit is well above this file's size, so the tests can stay there. I'll fix the parametrization, which put a live PID in the test ID.

Formatting is done. I'm tightening one doc claim that wasn't accurate for `%if` prompts and rewrapping two paragraphs, then running the full check.

The full check passes. One last read of the source diff.

`%hold(pending)` fails the whole launch when nothing is waiting. That's an existing bug, separate from this plan, with no matching report. I'll check the active epics and then file it.

A swarm requested by an agent now starts every member as soon as you approve it, just like one you launch yourself. `sase tool run check` passes; after that run I only rewrapped one docs paragraph, and the docs checks still pass.

**What changed**
- **Routing:** approved requests use the ordinary launcher unless the expanded prompt has `%if`, `%proc`, `%hold`, `%dispatch`, `%wait(proc=...)` or `%wait(unit=...)`. A wait cycle or a bad `target=` still fails when the agent makes the request. A fan-out combined with `%dispatch`, `%wait(proc=...)` or `%wait(unit=...)` is refused.
- **Launching what you reviewed:** the request stores its expanded segments, so editing a swarm macro before you approve changes nothing. Ordinary macros such as `#review` still expand at launch, as in your own launches.
- **Dead agents:** typed admission no longer waits forever on a named agent that died before recording its name. Last night's crashed lead fits this case: it left no name and no result.
- **Docs and tests:** I updated the four pages in the plan, plus two others that had become wrong. The regression test approves a four-agent swarm with only the process spawn stubbed. It checks the shared clan, the waits, and the message the requester gets back.

**A security gap the plan missed:** the ordinary launcher expands macros in your process when you approve. An agent's `#foo($(cmd))` would have run `cmd` on your machine, and approved fan-outs have had that gap since last night. Approval now treats the prompt as agent-written, so the command never runs; a test covers it.

**New bug filed:** `%hold(pending)` fails the whole launch when no agent is waiting or queued. It predates this work and is filed as `sase-1y0`. I also noted on `sase-1xy` what this fix covers for swarms that must stay on admission.

`^fix-agent-launched-research` is still open for you to close once a real agent-launched swarm shows every member.
