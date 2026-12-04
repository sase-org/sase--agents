# Chat History - ace-run (research.7k.mus)

- **TIMESTAMP:** 2026-12-04 09:58:41 EST
- **MODEL:** muse/muse-spark-1.3-contributor
- **AGENT:** research.7k.mus
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_sase_org__sase-multiprompt-261204_095100.md`

## Prompt

%id(mus, clan=research.7k)
%m:muse/muse-spark-1.3-contributor@xhigh %q(1.5x, w=0.25)
#gh:gh_sase-org__sase 
You are researcher mus in a 5-researcher swarm.
The other researchers, `research.7k.cdx`, `research.7k.cld`, `research.7k.grk`, `research.7k.gem`, are independently investigating the same request and will write their own self-named reports ending in `__cdx.md` and `__cld.md` and `__grk.md` and `__gem.md`. Your report will end in `__mus.md`.

Conduct your research independently and form your own conclusions. Do NOT attempt to
locate, open, read, or otherwise consult the other researcher's report from this swarm,
even if it becomes available before you finish. Do not obtain that peer's findings
indirectly through its chat transcript, summaries, or requests to the peer. You may
independently use the same external sources, shared input material, and unrelated prior
research. You may check filenames or file existence to avoid overwriting your own
output, but do not inspect the peer's report contents. If you encounter its filename,
leave the report alone. The lead researcher will read every report and synthesize their
findings after you have all finished.

Can you do some research with the goal of helping me think of the best possible claim
(one or two sentences--or three or four--use your best judgement) and section for this
new ~/bob/sase_blog_zettel/ record note that I am planning on adding? See the
^wait-record task in the ~/bob/sase_blog.md file and the bob-cli project's "record note"
glossary memory web strand for context.

End your analysis with a recommended claim and section for this new record note. 
First run `sase repo open research -r "Write this research report"` and use the path it prints as `<research checkout>`. Write this research to a new markdown file under `<research checkout>/202612/`.
Choose a descriptive filename stem yourself, but the filename MUST end with the
`__mus` suffix, i.e. `<stem>__mus.md` (double underscore before the
suffix). Create the report without overwrite: if the exact file already exists, pick a
different stem instead of replacing it.


After the write succeeds, register the report as a durable snapshot:

sase artifact create -p "<absolute-report-path>" -l "research:<repo-relative-report-path>"

Use the report's actual absolute path under the opened research checkout and its path relative to the research repo root
(for example
`research:202609/topic__a.md`),
including any subdirectory the steps above put it in. Do not derive the label from
the current month, the clock, or a guessed name.
Do not pass `--move`; the source stays in the research repo for later reorganization. If
registration itself fails, report that failure — do not report the research task as
fully complete.

## Response

Research complete.

Report: [wait_directive_record__mus.md](/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_15/sase/repos/research/202612/wait_directive_record__mus.md). Snapshot registered as `explicit:d197255f2770dad99668c4d1` (`research:202612/wait_directive_record__mus.md`).

Recommended section is `macros` (📜 Prompt language (macros)). Recommended title is `The Wait Directive`, stem `the_wait_directive`.

Recommended claim:

> Agent dependencies belong in the prompt, not in the model's judgment: `%wait:<name>` parks the launch as WAITING until the named agent completes successfully — no live model turn, no runner slot burned — and the directive is stripped before the model ever sees it. Bare `%wait` means "after the previous agent", and the same syntax composes time floors, bead closures, hood snapshots, and epic-follow.

Final declaration submitted for `sdd:research`.
