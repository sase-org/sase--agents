# Chat History - ace-run (research.7k.cld)

- **TIMESTAMP:** 2026-12-04 09:59:06 EST
- **MODEL:** claude/opus
- **AGENT:** research.7k.cld
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_sase_org__sase-multiprompt-261204_095100.md`

## Prompt

%id(cld, clan=research.7k)
%m:claude/opus@xhigh %q(1.5x, w=0.25)
#gh:gh_sase-org__sase 
You are researcher cld in a 5-researcher swarm.
The other researchers, `research.7k.cdx`, `research.7k.grk`, `research.7k.mus`, `research.7k.gem`, are independently investigating the same request and will write their own self-named reports ending in `__cdx.md` and `__grk.md` and `__mus.md` and `__gem.md`. Your report will end in `__cld.md`.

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
`__cld` suffix, i.e. `<stem>__cld.md` (double underscore before the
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

Context gathered: the task places "The Wait Directive" in the Prompt Macros section. Next I'm reading the neighboring zettel records and the `%wait` implementation in the sase codebase.

Reviewing prior claim-research for style, then the `%wait` implementation in sase.

Screenshot shows an epic-landing agent parked on `%w:sase-4q.1,…,sase-4q.4` plus a chain of waiting agents. Now reading the sase macros memory and docs for the current `%wait` semantics.

Checking how often `%wait` actually shows up in my launch history, to ground the claim in real usage.

Confirmed epics, `%repeat`, AXE chops, Telegram, and TUI fork actions all emit plain `%wait` lines. Checking the decisions roster and glossary for wait-related records.

Usage data is in: roughly 1 in 5 hand-typed prompts in Oct–Nov uses `%wait`, mostly `#plan … %w:research.XX.linker`. Next I'm checking git history to find when `%wait` first appeared.

I have enough to write. Checking the research checkout and filename.

Report written and registered. Now finalizing the turn.

My recommendation is to file the record under `macros` (📜 Prompt language (macros)), as the `^wait-record` task says, with this claim:

> In SASE, agents never wait on each other; their prompts do. One line like %w:planner parks a new agent, holding no model, workspace, or runner slot, until the work it names has succeeded, so I can type the next step the moment I think of it instead of babysitting the current one. Epics, research swarms, and %repeat chains are all built from that same line.

If you'd rather have one sentence: *One %wait line lets me queue the next agent before the current one finishes; the host parks it, holding no model, workspace, or runner slot, until the work it names has succeeded.*

**Why this framing:**
- **It doesn't repeat its neighbours.** *Agent Control Flow*, just above it, already says coordination belongs in the prompt; this record is the working example of that. It also avoids "deterministically", which two other claims in the section already use, and stays clear of *Agents Are Single-Turn*, *A Gate Never Blocks an Agent* and *Mayor vs Cockpit*. Those are about an agent that is already running; `%wait` is about one that hasn't started.
- **It matches how you actually use it.** I counted your typed prompts:
  - about 1 in 5 typed prompts in Oct–Nov (182 of 941) carries a `%wait`;
  - 91% of those are planning prompts, mostly `#plan %m:@xlarge %w:research.<id>.linker`, typed while the research is still running.
- **The facts check out against the current code:**
  - A wait only releases when the dependency succeeds. It never fails open, and a blocker that can't succeed triggers a "can never self-resolve" notification.
  - A waiting agent doesn't claim a workspace until its wait releases (since 2026-03-10) and doesn't take a runner slot until after its dependencies are met.
  - Epic phases, `%repeat`, the `#research_swarm` macro, background jobs, Telegram and the TUI's fork actions all write out plain `%wait` lines.
  - `%wait` arrived on 2026-02-21, a week after the sase repo's first commit.
- **No backticks in the claim.** Existing claims that use them show up as escaped literal backticks in the album index.

**Section:** I considered and rejected two others:
- **`turn`**, where *The Fork Macro* sits. Fork's claim is about continuing a session, while this one is about declaring a dependency in the prompt.
- **`automation` (⚙️ Services)**. The background job that resolves waits is how it's built, not the point a reader cares about.

The report also has four other claim options with verdicts, suggested frontmatter (slug `the_wait_directive`), and dated `## Notes` starters. Those cover the `20260616_115015.png` screenshot as proof (re-shoot it before Ready), the usage numbers, and the lesson from `runners=`/`priority=` moving out of `%wait` into `%queue`.

The report is saved and registered as an artifact (label `research:202612/wait_directive_zettel_claim__cld.md`), and its commit is declared for the host to make when this turn ends.

Files are in `sase/repos/research/202612`:
- wait_directive_zettel_claim__cld.md
