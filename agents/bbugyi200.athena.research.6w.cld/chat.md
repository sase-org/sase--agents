# Chat History - ace-run (research.6w.cld)

- **TIMESTAMP:** 2026-12-15 12:32:31 EST
- **MODEL:** claude/opus
- **AGENT:** research.6w.cld
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_sase_org__sase-multiprompt-261215_121823.md`

## Prompt

%id(cld, clan=research.6w)
%m:claude/opus@xhigh %q(1.5x, w=0.25)
#gh:gh_sase-org__sase 
You are researcher cld in a 5-researcher swarm.
The other researchers, `research.6w.cdx`, `research.6w.grk`, `research.6w.mus`, `research.6w.gem`, are independently investigating the same request and will write their own self-named reports ending in `__cdx.md` and `__grk.md` and `__mus.md` and `__gem.md`. Your report will end in `__cld.md`.

Conduct your research independently and form your own conclusions. Do NOT attempt to
locate, open, read, or otherwise consult the other researcher's report from this swarm,
even if it becomes available before you finish. Do not obtain that peer's findings
indirectly through its chat transcript, summaries, or requests to the peer. You may
independently use the same external sources, shared input material, and unrelated prior
research. You may check filenames or file existence to avoid overwriting your own
output, but do not inspect the peer's report contents. If you encounter its filename,
leave the report alone. The lead researcher will read every report and synthesize their
findings after you have all finished.

I want to work the ^coders-must-commit-or-var task in the ~/bob/sase.md file.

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

Status: writing a small scanner over the past ~6 weeks of agent artifacts to measure how often coder, phase, and task turns actually ended with no commit. That gives the report real numbers.

Status: research done. Writing the report to the research checkout now.

Registration succeeded. Now finishing the turn through `/sase_final`.

I've written the report and registered it as an artifact. My overall view: the goal is right, but I'd change how it's built. Instead of an agent-set `NO_COMMIT_REASON` variable, I'd use the finalizer, have the agent pick a reason from a fixed list, judge the whole agent session rather than each turn, and leave the frontmatter opt-out until last.

**What the data says.** I scanned every agent run from Nov 1 to Dec 15 (~2,400 coder, phase and land sessions) and grouped turns into sessions:
- **How often there's no commit:** 7.7% of coder sessions and 16.7% of epic-phase sessions ended cleanly with no code commit. Today they show a plain green `completed`, because the commit finalizer does nothing when the tree is clean.
- **Most of those are fine:** the work had already landed, a child epic was proposed, the phase was ops or measurement only, or the commits went to a repo SASE doesn't track (e.g. `1lg--code` committed to the Obsidian vault).
- **The real problems are a minority:**
  - `1ms.f0--code` stopped when its precondition check failed and made no changes.
  - `sase-1sl.4` left its bead open; its final reply says the finalizer required no submission.
  - `sase-1ra.11.1.1` handed off to a monitor that was stopped, so the turn that would have done the work never ran. A turn-end check can't see this case at all.

**Changes to the requirements I'm proposing:**
- **Where the reason goes:** the agent gives it in its final declaration, as a kind from a fixed list plus a short explanation. A one-liner, `sase final no-commit <kind> "<detail>"`, would make that cheap. The host then copies the accepted reason into a host-written `NO_COMMIT_REASON` variable, so you still see it in the TUI and Telegram. This works the same way as the existing typed commit deferrals.
- **Fixed reason kinds:** `already_done`, `no_change_needed`, `non_repository_work`, `delegated`, `blocked`, `incomplete`. Only the last two would be loud; without kinds, a badge on one phase in six becomes something you learn to ignore.
- **Judge the whole agent session, not each turn.** Commits can land in a later turn or after a monitor finishes, and a chain can die between turns.
- **Don't count bookkeeping commits.** Every phase that closes its bead makes a `chore(beads): close …` commit, which shouldn't count as committing.
- **Who's covered by default:** coders, epic-phase workers and task workers. Land agents are left out, since 38% of them legitimately don't commit.
- **Defer the frontmatter opt-out.** Planners could only have predicted about 2% of phase launches as "won't commit", and adding the field touches the plan format, the bead store and the epic launcher in sase-core. If you build it, use `expect_commit: false` and allow it on tales as well as epic phases.
- **Add a bead note.** The host writes the reason onto the agent's assigned bead, where land agents already look.

**Recommended design, in two layers:**
1. **Session status everywhere.** A sase-core function works out each session's commit status (committed, pending, explained, or unexplained) and the TUI badge, `sase agent show`, Telegram and notifications all use it. This catches crashes and dropped chains with no effort from the agent.
2. **A new trigger on the commit finalizer.** When the final turn of a session that should commit ends with a clean tree, `sase final context` asks for a typed reason. If the agent leaves it out, the existing single recovery turn handles it, and nothing is ever hard-failed. A `blocked` or `incomplete` reason completes the run but shows a warning badge and sends a notification.

The report also covers which files would change in sase and sase-core, a rollout order (session status and badge first), acceptance tests including the dropped-monitor case, and four open questions for you. The main ones are whether a missing reason should trigger a recovery turn or just a badge, and whether to notify on `blocked`/`incomplete`.

My session counts come from scanning artifact files across runs. The six-bucket breakdown is a rough keyword match, and on spot checks about half of the "blocked" bucket was really blocked.

- **Report:** `sase/repos/research/202612/coders_must_commit_or_explain__cld.md`
- **Artifact:** `research:202612/coders_must_commit_or_explain__cld.md` (ref `file:explicit:6135e3b06a9464fbd0007295`)

The report is committed to the research repo; that commit happens automatically after this turn ends.
