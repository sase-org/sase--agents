# Chat History - ace-run (1kk--plan)

- **TIMESTAMP:** 2026-12-06 09:19:49 EST
- **MODEL:** claude/opus
- **AGENT:** 1kk--plan

**Plan:** /home/bryan/.sase/plans/202612/apollo_pdf_viewer.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/apollo_pdf_viewer.md`

> # Fix PDF/Markdown artifact viewing on apollo and stop viewer failures from vanishing
> ## Root cause (diagnosed)
> The screencast shows Enter on an agent's Markdown report artifact in the Agents tab on
> apollo. The TUI toasts `Opening artifact viewer…` and then
> `tmux could not set title for pane %35: can't find pane: %35`, and no viewer appears.
> 1. **Environment (the actual cause):** apollo (Ubuntu 24.04) does not have
>    `poppler-utils`, so `pdftoppm` is missing. `dpkg -l poppler-utils` shows `un`, and
>    athena has it as `/usr/bin/pdftoppm`. Both the `markdown` and `pdf` view modes need
>    `pdftoppm` (`validate_artifact_file_viewer_dependencies` in
>    `src/sase/ace/tui/graphics/_viewer_render.py`). Running the pane command by hand on

*See full plan file for details.*

## Prompt

#gh:gh_sase-org__sase Why am I unable to view PDF artifacts on my apollo machine? See the
~/tmp/screencasts/20261206_091108.mp4 screencast for context. Can you help me diagnose
the root cause of this issue and fix it?

Think this through thoroughly and create a plan using your `/sase_plan` skill. Choose and author the appropriate
tier, validate and revalidate until it passes, then submit it with `sase plan propose` (as the skill instructs)
before making any file changes.
 %m:@xlarge

## Response

I'm opening the chezmoi repo to see how system packages get installed on apollo and athena, so the plan can fix this for good instead of with a one-off install.

Confirmed that Markdown-to-PDF rendering (pandoc + wkhtmltopdf) works on apollo, so `pdftoppm` is the only missing piece. Writing the plan now.

The plan passes validation. Submitting it now.

PDF and Markdown artifacts don't open on apollo because `pdftoppm` (from the `poppler-utils` package) isn't installed there. The TUI then hides that cause behind an unrelated tmux error. I've submitted a fix plan for your approval; nothing has been changed yet.

**What happens when you press Enter:**
- The TUI opens the viewer in a new tmux pane. The viewer turns Markdown into a PDF, then needs `pdftoppm` to turn the PDF into page images. Real `.pdf` artifacts need it too.
- Running the viewer by hand on apollo prints `pdftoppm executable not found` and exits. `dpkg` confirms `poppler-utils` isn't installed on apollo; athena has it at `/usr/bin/pdftoppm`.
- The rest works on apollo: I rendered that report to a 124 KB PDF there with pandoc and wkhtmltopdf, and `kitten` is installed.

**Why you saw "tmux could not set title for pane %35":** the viewer exits immediately, so its pane closes before anyone can read the real message. The TUI was still trying to title that pane (`%35`) and only reported that this failed.

**The plan (one agent, medium size):**
1. **Check tools before opening a pane.** If `pdftoppm` or another required tool is missing, show a toast like `Cannot open artifact: pdftoppm executable not found (install poppler-utils / brew install poppler)` instead of opening a pane that dies.
2. **Keep failures visible.** If the viewer fails after the pane opens, the pane stays open showing the error until you press a key.
3. **Handle a pane that closes on its own.** Don't keep tracking it, don't leave the agent list collapsed, undo the pane-border styling, and show one clear "closed before it finished opening" message instead of the tmux error.
4. **Tests and docs** for each of these.
5. **Install `poppler-utils` on apollo** as the last step, through a sudo request you review. The agent after that checks that `pdftoppm` works and that the Markdown report renders to pages on apollo.

Step 5 alone is enough to get viewing working on apollo again. The code changes reach apollo the next time you run `sase update` there.

**Your decision when approving:** what should happen when the viewer fails after its pane opens.
- **Default:** keep the pane open with the error until you press a key. This is the simplest option and has no timing problems.
- **Alternative:** close the pane and show the error as a TUI toast. This needs the viewer to pass the error back to the TUI, which adds moving parts and possible ordering problems.

Unrelated: `sase doctor` on apollo also reports that `fzf` isn't on its `PATH`. That breaks prompt pickers there; it isn't part of this plan.
