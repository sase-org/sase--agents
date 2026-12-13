# Chat History - ace-run (research.6l.cld)

- **TIMESTAMP:** 2026-12-13 18:40:10 EST
- **MODEL:** claude/opus
- **AGENT:** research.6l.cld
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_sase_org__sase-multiprompt-261213_182431.md`

## Prompt

%id(cld, clan=research.6l)
%m:claude/opus@xhigh %q(1.5x, w=0.25)
#gh:gh_sase-org__sase 
You are researcher cld in a 5-researcher swarm.
The other researchers, `research.6l.cdx`, `research.6l.grk`, `research.6l.mus`, `research.6l.gem`, are independently investigating the same request and will write their own self-named reports ending in `__cdx.md` and `__grk.md` and `__mus.md` and `__gem.md`. Your report will end in `__cld.md`.

Conduct your research independently and form your own conclusions. Do NOT attempt to
locate, open, read, or otherwise consult the other researcher's report from this swarm,
even if it becomes available before you finish. Do not obtain that peer's findings
indirectly through its chat transcript, summaries, or requests to the peer. You may
independently use the same external sources, shared input material, and unrelated prior
research. You may check filenames or file existence to avoid overwriting your own
output, but do not inspect the peer's report contents. If you encounter its filename,
leave the report alone. The lead researcher will read every report and synthesize their
findings after you have all finished.

I want to work the ^multiple-project-tags task in the ~/bob/sase.md file. I want you to lead the design on this one. Make sure you design this feature so it is intuitive, reliable, and (last but not least) beautiful!

Can you do some research with the goal of helping me decide the best way to implement
this? Also, critique this plan in general. Is this a good idea? Would you take a
different approach? Make any adjustments to the requirements that you think are
justified but clearly call these out. End your analysis with a recommended solution. 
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

I'll start with the task itself and the required setup.

The one-target rule, the composer's accept path and the docs are covered. Next I'm reading the Rust core for tags, model shortcuts and alternation.

Next are the original plans behind project tags and the multi-model removal, read through audited artifact reads, followed by tests against the real launch planner.

Main findings so far: named branches with tags fall back to `home`, and swarm tails lose a fanned-out project. Now checking the remaining consumers: history, MRU, the TUI guard and the LSP.

Every caller of canonicalization is now classified by launch stage. Next: outside prior art on multi-select conventions and on what naming several repos means in other agent tools.

Fan-out is rare in stored history. I'll check the stronger signal too: the same prompt body launched separately in different projects, which is the demand this feature would serve.

I have what I need. Pinning exact line references, then writing the report.

Checking my own report turned up claims to correct or verify: the relaunch count, the cost example, the history attribution and the tag-removal claim.

The probe corrected one claim: history records *no* project for the tight alternation, rather than the wrong one. Fixing that, the relaunch count and the cost example.

The report is final. Registering it, and filing the one existing bug that silently sends agents to the wrong project; no existing bead covers it.

My report on multiple project tags is written and registered. I recommend building `+bob +sase` for project tags, but not bringing back repeated `%m`. Nothing is implemented, and I only ran read-only probes against the launch planner.

**Recommended design**
- **Meaning:** project tags side by side at the start of a prompt run the whole prompt once in each project. Tags anywhere else stay an error, so `+sase port the retry logic from +bob-cli` never launches two agents.
- **Keys:** `Ctrl+F` still switches to exactly one project. `Alt+F` in the same menu adds the highlighted project.
- **Display:** agents are named after their project, such as `audit.sase`. The submit chooser shows the real agent count; today it always says "one agent" for a single prompt.

**Where I'd change your plan**
- **It can't be a plain shorthand for `%{ +bob | +sase }`.** With a macro swarm, that alternation gives only the first agent a project and sends the rest to `home` with no warning. This happens today, so I filed it as `sase-1xv`.
- **A typo in the group must be an error.** Today `+bob-cli +ssae do x` passes validation and would launch only bob-cli.
- **Leave `%m` syntax alone.** You removed repeated `%m` in June as "confusing and unnecessary", and that still holds. Instead, `Alt+F` in the model menus can write the alternation for you.

**Is it worth it?** Yes, as a small feature. Since October you launched the same prompt in two projects about once a week, and some of those look like corrections. I'd build the launch rule and composer keys, then see whether you use them before doing more.

**Questions for you**
1. Should `+a +b` mean one agent per project? It can also be read as one agent working across both projects. I assumed one per project, and that is hard to change later.
2. Is `Alt+F` the right key? It needs a Mac terminal that sends Option as Alt, so try it there first.

The report is `202612/multiple_project_tags__cld.md` in the research repo, registered as `file:explicit:7866e92eef372949221fdaac`. The host commits it after this turn.

Outside sources, read as search summaries only: [Vibe Kanban](https://www.vibekanban.com/docs/workspaces/multi-repo-sessions), [Claude Code #35362](https://github.com/anthropics/claude-code/issues/35362), [BFIT handbook](https://handreichungen.bfit-bund.de/accessible-uie/1.0/mehrfach_auswahlliste.html), [W3C listbox pattern](https://w3.org/WAI/ARIA/apg/patterns/listbox), [fzf README](https://github.com/junegunn/fzf/blob/1833670fb91dfa17047af320ce7f015e0d500ba6/README.md).
