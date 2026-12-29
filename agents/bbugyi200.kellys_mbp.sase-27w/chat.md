# Chat History - ace-run (sase-27w)

- **TIMESTAMP:** 2026-12-29 16:25:08 EST
- **MODEL:** claude/opus
- **AGENT:** sase-27w

## Prompt

#gh:gh_sase-org__sase
%id(sase-27w, bead=sase-27w)
%m:@xlarge
Can you complete the work for task bead sase-27w by running the `sase bead read sase-27w -r "Need the task scope"` command,
reviewing the command's output, doing the work, and then closing the bead by running the
`sase bead close sase-27w --note "<what you verified>"` command? If SASE says your bead changed, read it
before you continue.

If the host notice says the task bead was already closed when this run started, the run is attached to the closed
bead. Only the host notice tells you that; if `sase bead read` shows a closed bead and no host notice said so, you
copied the wrong ID — re-copy `sase-27w` from this prompt before concluding anything. Check whether the
earlier work landed before redoing anything. Only when the host notice said the bead was already closed and the
work is genuinely unfinished, run `sase bead open sase-27w` first; otherwise never run `sase bead open` on
your own bead, and view it with `sase bead read sase-27w -r "<why you need this bead>"` instead.
The `sase bead close` step is then a safe no-op or the real close.
Make sure your report is concise, easy to understand, and contains great visuals. 
First run `sase repo open research -r "Write this research report"` and use the path it prints as `<research checkout>`. Write this research to a new markdown file under `<research checkout>/$(date +%Y%m)/`.


After the write succeeds, register the report as a durable snapshot:

sase artifact create -p "<absolute-report-path>" -l "research:<repo-relative-report-path>"

Use the report's actual absolute path under the opened research checkout and its path relative to the research repo root
(for example
`research:202609/topic.md`),
including any subdirectory the steps above put it in. Do not derive the label from
the current month, the clock, or a guessed name.
Do not pass `--move`; the source stays in the research repo for later reorganization. If
registration itself fails, report that failure — do not report the research task as
fully complete. %q(1.5x,w=0.3)

## Response

I'll pull the governing decisions and glossary terms, and locate the `%queue` code at the same time.

The glossary read came back empty, so I'll retry it. I'll read the core docs and trace the session and queue code in the same pass.

Weight is already session-scoped, and capacity looks like it depends on the path. I'll trace each successor type in code to check.

The two key sites are `run_agent_directive_metadata_build.py` and `run_agent_helpers_artifacts.py`. I'll read both in full.

`queue_launch_prefix` reads capacity from the *monitor member's* metadata, so I need to know whether the monitor member ever receives capacity.

Next: the probe itself, using the real functions in a sandboxed `SASE_HOME`. In parallel I'll read the Rust claim-reuse rule and scan recorded agent metadata to see how often this matters.

Both figures read correctly on their own. Two last checks before writing: that `%q:1x` parses, since I want to offer it as the way back to the normal limit, and that my line references are exact.

`sase-11g` now has the new evidence. Writing the report.

One table row is imprecise: monitor follow-ups lose capacity because the record they read lacks it, not because of the prompt line itself. I'll fix that and register the snapshot.

The report is registered. Next, the answer goes on the Bob task; the bead can close only after that succeeds.

**Weight already covers a whole agent session; capacity doesn't.** Put `%q(w=0.3)` in the first prompt and every later turn keeps that weight. `%q(1.5x)` only decides when the first turn starts, and priority works the same way.

**When it matters:** capacity is lost only if the session gives up its slot, for example while a plan or question waits on you, or during a `-w 0` wait. The next turn then queues at the normal machine limit. Running SASE's own admission code showed this goes wrong both ways:

| Launched with | Follow-up turn today |
| --- | --- |
| `%q(1.5x, w=0.3)`, limit 1, others using 0.9 | Gets stuck in the queue, though `1.5x` would let it start |
| `%q:1` (run alone), limit 10, others using 3 | Starts next to other work |

**For now:** use `%auto` so an approved plan keeps its slot, or press `w` on a queued follow-up and set its capacity.

**Recommended design:** make capacity and priority inherit from the previous turn, as weight does, with no new syntax. A later `%q` or a `w` edit would win, and `%q:1x` would return to the normal limit. The catch is that a `%q:1` session would wait for an empty machine again after each approval.

**Existing bug:** the docs say monitor follow-ups already carry capacity and priority, but they don't. `sase-11g` already covers this kind of loss and is still open, so I added the evidence there. I haven't changed any SASE code.

I checked saved agent records on this Mac only, not your other machines, and didn't run a full live session.

The answer is on your Bob task and `sase-27w` is closed. The report, with two diagrams and the list of code changes, is registered and will be committed when this turn ends: `research:202612/session_wide_queue_capacity.md`.
