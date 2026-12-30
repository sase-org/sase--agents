#gh:gh_sase-org__sase
%id(sase-292, bead=sase-292)
%m:@xlarge
Can you complete the work for task bead sase-292 by running the `sase bead read sase-292 -r "Need the task scope"` command,
reviewing the command's output, doing the work, and then closing the bead by running the
`sase bead close sase-292 --note "<what you verified>"` command? If SASE says your bead changed, read it
before you continue.

If the host notice says the task bead was already closed when this run started, the run is attached to the closed
bead. Only the host notice tells you that; if `sase bead read` shows a closed bead and no host notice said so, you
copied the wrong ID — re-copy `sase-292` from this prompt before concluding anything. Check whether the
earlier work landed before redoing anything. Only when the host notice said the bead was already closed and the
work is genuinely unfinished, run `sase bead open sase-292` first; otherwise never run `sase bead open` on
your own bead, and view it with `sase bead read sase-292 -r "<why you need this bead>"` instead.
The `sase bead close` step is then a safe no-op or the real close.
%q(0.6x) I want you to lead the design on this one. Make sure you design this feature so it is intuitive, reliable, and (last but not least) beautiful! Don't propose your plan yourself. Once it validates, use `/sase_handoff` to have it reviewed by `codex/gpt-6.3-astra`. The reviewer should make only improvements it has high confidence in, use `/sase_var` to set `grill_notes` to a JSON list of one-line strings saying what it changed and why (`[]` if nothing), and then propose the plan. Think this through thoroughly and create a plan using your `/sase_plan` skill. Choose and author the appropriate
tier, validate and revalidate until it passes, then submit it with `sase plan propose` (as the skill instructs)
before making any file changes.
