# Chat History - ace-run (1p6--plan)

- **TIMESTAMP:** 2026-12-20 10:25:53 EST
- **MODEL:** claude/opus
- **AGENT:** 1p6--plan

**Plan:** /home/bryan/.sase/plans/202612/fix_research_swarm_summaries.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/fix_research_swarm_summaries.md`

> # Restore research swarm clan summaries
> ## Problem
> A `#research_swarm` clan now shows a **RESEARCH SWARM** summary card with nothing under
> it (Bob task `^fix-research-swarm-summaries`, screenshot of clan `research.9v`). The
> card used to show the research prompt.
> **Root cause (confirmed):** sase-research-artifacts commit `4108508`
> (`feat(research-swarm): render bead-bound identities and delivery`, landed 2026-12-19
> 20:32 for phase `dev-z.1.1.8`) changed the lead's `%clan` directive in
> `src/sase_research_artifacts/xprompts/research_swarm.md`:
> ```diff

*See full plan file for details.*

## Prompt

#gh:gh_sase-org__sase Can you help me complete the work associated with the
^fix-research-swarm-summaries task in the ~/bob/sase.md file? Think this through thoroughly and create a plan using your `/sase_plan` skill. Choose and author the appropriate
tier, validate and revalidate until it passes, then submit it with `sase plan propose` (as the skill instructs)
before making any file changes.
 %m:@xlarge

## Response

I'm looking for the code that draws the empty "RESEARCH SWARM" box in the clan summary panel.

Opening the sase-research-artifacts repo, where the `@research` macro and its summary script likely live.

Comparing with how sase's own `work_research.py` builds the research summary safely.

Still investigating: checking how the TUI splits a summary into a kicker and a body, since the screenshot box looks like that card layout.

Editable installs, so the fix takes effect once the primary checkouts are updated; no release needed. Next I'll check whether a prompt containing `]]` would break the `%clan` summary argument.

Root cause and fix path are clear. Reading the macros memory note before writing the plan, since the fix touches a macro template and `%clan` directives.

I have the full picture. Writing the plan now.

Before validating, I'll check that the proposed Jinja expression renders and parses correctly inside the real template.

The expression renders and parses correctly, including the `]])` edge case. Validating the plan.

Validation passes. One wording fix: the bead title also appears inside the brief, so the host test should assert there's no fenced brief or framing text in the summary, not "no brief text".

I found the cause and proposed a fix plan; nothing has been changed yet. The plan is staged and will start once you approve it.

**Cause:** commit `4108508` in sase-research-artifacts, from last night (Dec 19, 20:32), broke the summaries. It was part of the bead-bound research swarm work (phase `dev-z.1.1.8`) and changed the lead's clan summary in `research_swarm.md`:

- **Before:** `[bold]RESEARCH PROMPT:[/bold] {{ prompt }}`
- **After:** `[bold]RESEARCH SWARM[/bold]`

That's why your screenshot shows the heading with nothing under it. The epic plan said to keep the quoted task text out of the summary, but only for bead-bound launches, where `prompt` is the host's fenced task description. The implementer also removed it from the ordinary `#research_swarm(...)` launch, and added tests asserting the prompt stays out. Nothing in sase or the TUI changed; they display whatever summary the template produces.

**The fix (tale, size medium):**
1. **sase-research-artifacts:** put `RESEARCH PROMPT: <prompt>` back in the ordinary-launch summary and reverse those tests.
   - The prompt gets the same `[[`→`[ [` / `]]`→`] ]` cleanup sase already uses for research summaries, because a prompt containing `]])` silently cut the summary short even before the regression.
   - I rendered the edited template against a tricky multi-line prompt and the full prompt came through.
2. **Bead-bound launches:** these currently show `RESEARCH TASK <id>:` with nothing after the colon. One decision for you at approval, `bead_title`:
   - **`append`** (default): sase adds the task's title as a second summary line. This matches what `sase bead work` already shows for research tasks.
   - **`id_only`**: just drop the dangling colon, and only the plugin changes.

Both packages are installed editable, so you won't need a release or reinstall; the fix applies once your main checkouts pull the commits.
