# Chat History - ace-run (research.78.cld)

- **TIMESTAMP:** 2026-12-01 16:01:51 EST
- **MODEL:** claude/opus
- **AGENT:** research.78.cld
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_sase_org__sase-multiprompt-261201_154958.md`

## Prompt

%id(cld, clan=research.78)
%m:claude/opus@xhigh %q(1.5x, w=0.25)
#gh:gh_sase-org__sase 
You are researcher cld in a 5-researcher swarm.
The other researchers, `research.78.cdx`, `research.78.grk`, `research.78.mus`, `research.78.gem`, are independently investigating the same request and will write their own self-named reports ending in `__cdx.md` and `__grk.md` and `__mus.md` and `__gem.md`. Your report will end in `__cld.md`.

Conduct your research independently and form your own conclusions. Do NOT attempt to
locate, open, read, or otherwise consult the other researcher's report from this swarm,
even if it becomes available before you finish. Do not obtain that peer's findings
indirectly through its chat transcript, summaries, or requests to the peer. You may
independently use the same external sources, shared input material, and unrelated prior
research. You may check filenames or file existence to avoid overwriting your own
output, but do not inspect the peer's report contents. If you encounter its filename,
leave the report alone. The lead researcher will read every report and synthesize their
findings after you have all finished.

I want to add a new `<ctrl+s>` keymap (it doesn't need to be `<ctrl+s>`--think hard
about what the most intuitive keymap is for this) that I can use when the prompt
composer prompts me for placeholder values (e.g. `<foo>` is treated as a placeholder in
the composer) that uses the value(s) that I have provided to replace the placeholders
without submitting the prompt (i.e. launching any agents). This would be useful, for
example, when I need to re-stash the prompt but now have the placeholder value I need
for one or more of the prompt's placeholders (sometimes I use placeholders for filenames
that are going to be decided by agents that are still running, for example, and when one
of them completes and I notice I replace the placeholder with the appropriate value
manually currently).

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

Reading SASE memory/glossary notes on the composer before digging into the placeholder code.

Now the launch-time collection path and the modal.

Mapping the composer's `g`-prefix keymap and vim text objects next, to see which keys are free and whether a composer-side entry point fits.

Next: tracing how a multi-pane stack reaches the Prompt Inputs modal, and how stash/restore and the Stash tab work, since write-back depends on both.

Reading the user-facing docs for raw placeholder inputs and the stash/pin workflow.

Checking whether SASE's cross-agent output variables could auto-fill such placeholders — this matters for the "different approach" critique.

Confirmed `ctrl+s` is unclaimed inside the Prompt Inputs fields (Textual 8.0.1 TextArea + vim layer). Checking the typed input form and a couple of remaining details.

I have what I need. Collecting exact line references before writing the report.

Writing the report now.

Registering the report as a durable artifact.

Report written and registered. Finishing through the SASE finalizer.

The idea is good, but I'd change where you reach it from. As proposed, the only way in is to start a launch: Enter opens the submit chooser, then the Prompt Inputs panel, then the new key. I'd make filling a command you can run straight from the composer, and keep the key inside the panel as a shortcut. The report is at `202612/prompt_placeholder_fill_without_launch__cld.md` in the research repo, and it's registered as artifact `research:202612/prompt_placeholder_fill_without_launch__cld.md`.

**Recommended keymaps**
- **`Ctrl+S` inside the Prompt Inputs panel:** write the typed values into the draft, launch nothing, and return to the composer.
  - Nothing else in the panel uses it. The text fields don't, and the vim layer doesn't. The only other `ctrl+s` binding is the app-wide node-rail toggle, which the panel's binding would override.
  - Across sase's other dialogs it already means "save without running", and in the composer it means "stash, don't launch". So `Ctrl+S` then `Ctrl+S` becomes "fill, then stash".
  - One inconsistency: the submit chooser uses `Ctrl+S` for "Submit all". It's harmless here, because a prompt with placeholders always stops at the Prompt Inputs panel before launching. Any mix-up ends without a launch.
- **`g<` / `Ctrl+G <` in the composer:** opens the same panel in "fill" mode, where Enter fills and never launches. `<` is the placeholder character and is free in the composer's `g` keymap. I ruled out `gi`, `gp` and `gF`; they clash with vim keys you already know or with existing composer keys.
- **Later: `<` on the Stash tab:** fill a stashed row in place, without restoring it. It would reuse the same rewrite call that `gS` already uses for pinned rows. This is the only option that updates the stashed prompt in one step, and it avoids a trap: restoring a pinned row and pressing `Ctrl+S` leaves a duplicate.

**Changes to the requirements**
- **Partial fill:** a filled field replaces every occurrence of that tag, and an empty field leaves its tag alone. Today the panel won't confirm until every placeholder is filled or marked literal.
- **`<placeholders>` only:** filling never touches frontmatter-declared `input:` values. Applying those renders the whole prompt as a template and deletes the `input:` block, which would wreck a draft.
- **Where values go:** into every agent pane, never snippet or mini-macro panes or the frontmatter. Each changed pane is one undo step, and the cursor stays put.
- **No auto-stash:** filling never launches, never writes history, and doesn't stash for you. Stashing stays a separate keypress so you can check the result first.

**Existing bug:** after `g<enter>` on one pane of a multi-pane prompt, the pane is removed from the composer *before* the Prompt Inputs panel opens. If you then press Esc, nothing puts it back, so its text appears to be lost. I traced this through the code and an existing test; I didn't reproduce it in a live session. The new in-panel `Ctrl+S` would hit the same path, so either fix this first or turn the key off on that path for the first version.

**A different approach for your main use case:** for filenames that a still-running agent will produce, you may not need to stash at all. Launch the dependent prompt now with `%wait:<producer>` and reference `{{ agents["<producer>"].plan_file }}`, `.artifacts[0].path`, or any value the producer sets with `sase var set`. That needs the producer to have a stable name and publish the value, and you give up reviewing the prompt before it launches. I haven't checked that `%wait` on a separately launched agent fills in `agents[...]` the same way the same-prompt examples in the docs do. The fill feature still covers any value you decide yourself.

None of this needs changes to sase-core: the placeholder parsing and replacement already run there, and the in-place edit can reuse the composer's existing format command. The report has the full keymap comparison, an implementation sketch and a test list.
