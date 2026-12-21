# Chat History - ace-run (research.a0.cld)

- **TIMESTAMP:** 2026-12-21 15:07:45 EST
- **MODEL:** claude/opus
- **AGENT:** research.a0.cld
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_sase_org__sase-multiprompt-261221_144844.md`

## Prompt

%id(cld, clan=research.a0)
%m:claude/opus@xhigh %q(1.5x, w=0.25)
#gh:gh_sase-org__sase 
You are researcher cld in a 4-researcher swarm.
The other researchers, `research.a0.cdx`, `research.a0.grk`, `research.a0.gem`, are independently investigating the same request and will write their own self-named reports ending in `__cdx.md` and `__grk.md` and `__gem.md`. Your report will end in `__cld.md`.

Conduct your research independently and form your own conclusions. Do NOT attempt to
locate, open, read, or otherwise consult the other researcher's report from this swarm,
even if it becomes available before you finish. Do not obtain that peer's findings
indirectly through its chat transcript, summaries, or requests to the peer. You may
independently use the same external sources, shared input material, and unrelated prior
research. You may check filenames or file existence to avoid overwriting your own
output, but do not inspect the peer's report contents. If you encounter its filename,
leave the report alone. The lead researcher will read every report and synthesize their
findings after you have all finished.

I want to work the ^bob-bead-task-field task in the ~/bob/sase_bob.md file. I want you to lead the design on this one. Make sure you design this feature so it is intuitive, reliable, and (last but not least) beautiful!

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

I'm reading the sase-bob code that writes bob bead descriptions (`draft.py`, `prompt.py`, `mirror.py`) so I can see how the Obsidian task gets put into them.

Next I'm working out how the TUI's BEAD panel shows a bead (`BeadSummary`). I'm also listing the other places bob beads appear, like the beads tab, `sase bead show`, the mobile gateway, and nvim.

Checking what a human and an agent see for a real bob bead (`sase-223`):

I'm checking which sase-bob paths write or parse the bead description: claim, redo, harvest, and the mirror-digest checks. Moving the task text out of the description must not break any of them.

The Obsidian Agent Card shows the agent note, not the bead, so the vault side needs no change. Now I'm listing every sase surface that displays a bead description.

Measured on six real bob beads, the task is only 7–30% of the description; the rest is boilerplate. Next I'm loading the diagram guidance and then writing the report.

The figure fits now (84.8%) and reads well. Next I'm writing the report.

Writing the report:

Fixing three claims I couldn't fully verify (line number, store visibility, editor immutability):

Registering the report as a durable artifact:

The report is written and registered as an artifact (`file:explicit:1687678c9419cdb30e73ba03`), and the host commits it to the research repo after this turn.

**Is it a good idea?** Yes, and the problem is bigger than the screenshot suggests. I measured six live bob beads: your task is only 7–30% of the description, and the rest is fixed vault rules, delivery steps and return-contract text. The Agents tab then makes it worse by squashing the whole description onto one line.

**Where I'd change the plan:** just adding a new task-type field would make things worse, for two reasons:
- **Hidden on most surfaces:** typed fields don't appear on most bead surfaces. The existing `sase_block` field proves it: it's stored on every bob bead that has a sase block and shown nowhere.
- **Wrong order where they do appear:** the screens that do show typed fields put them after the description, so the task would land below the boilerplate again. The Agents tab doesn't show them at all.

**Recommended solution:**
- **The field:** store the task in a new read-only `bob_task` field on bob beads. It holds the same cleaned task text that `sase bob mirror` prints today.
- **One generic display rule in sase-core:** a field can be marked as a "section". Every bead screen then shows those fields as labelled blocks *above* the description: `sase bead read`, the Agents tab, the Beads tab, the preview modal, bead pages and the mobile payload. sase never needs to know about "bob".
- **Description:** keeps only the worker instructions, plus a pointer to the new section and a fallback to read the field from JSON if it isn't shown.
- **Rollout:** three phases (sase-core → sase screens → sase-bob). sase-bob only writes the new layout when the installed sase can show it, so no agent ever gets a bead whose task it can't see.

**Changes to your requirements, called out in the report:**
- **Cleaned text, not raw Obsidian markdown.** Raw markdown would leak wikilinks, inline fields and private note names into bead stores that can be public, and sase-bob's privacy check is built to hold exactly that.
- **Redo feedback moves too,** into its own field shown as "Feedback", since it's also your words.
- **The task's sase block becomes visible** as a "SASE Block" section; today it's stored but shown nowhere.
- **Two silent regressions get fixed with it:** search doesn't look inside typed fields, and sase-bob's privacy scan only checks the description. Both must cover the new fields.
- **The Agents tab stops squashing newlines,** and its Description row can be folded.
- **"All UX surfaces" means the nine places that show bead text.** The Obsidian Agent Card and Telegram need no changes. I couldn't check sase-nvim because it isn't checked out on apollo.
- **No migration:** existing bob beads keep their current descriptions.

**Alternatives I rejected:**
- **Showing the field through the existing display template:** it puts the task after the boilerplate.
- **Moving the task into the description and the instructions into a field instead:** cheaper, but it contradicts your request and leaves your words editable.
- **A new built-in bead field for all bead types:** a big schema change with only one user.

The report includes mockups for each screen, a before/after diagram and acceptance checks. It ends with three questions for you:
1. Should the description start folded in the Agents tab whenever a bead has these sections?
2. Should the label be "Bob Task" or "Obsidian Task"?
3. Do you want a size limit on the task field?

Files are in `sase/repos/research/202612/`:
- bob_bead_task_field_design__cld.md
