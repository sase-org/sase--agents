#gh:gh_sase-org__sase
%id(sase-29a, bead=sase-29a)
%m:@xlarge
Can you complete the work for task bead sase-29a by running the `sase bead read sase-29a -r "Need the task scope"` command,
reviewing the command's output, doing the work, and then closing the bead by running the
`sase bead close sase-29a --note "<what you verified>"` command? If SASE says your bead changed, read it
before you continue.

If the host notice says the task bead was already closed when this run started, the run is attached to the closed
bead. Only the host notice tells you that; if `sase bead read` shows a closed bead and no host notice said so, you
copied the wrong ID — re-copy `sase-29a` from this prompt before concluding anything. Check whether the
earlier work landed before redoing anything. Only when the host notice said the bead was already closed and the
work is genuinely unfinished, run `sase bead open sase-29a` first; otherwise never run `sase bead open` on
your own bead, and view it with `sase bead read sase-29a -r "<why you need this bead>"` instead.
The `sase bead close` step is then a safe no-op or the real close.
%q(16) Make sure that we properly convert the `<N>x` (percentage) capacity syntax to its corresponding integer when collecting these counts. Is this something we can/should fix? If so, use your /sase_plan skill to plan the appropriate changes. Don't propose your plan yourself. Once it validates, use `/sase_handoff` to have it reviewed by `codex/gpt-6.3-astra`. The reviewer should make only improvements it has high confidence in, use `/sase_var` to set `grill_notes` to a JSON list of one-line strings saying what it changed and why (`[]` if nothing), and then propose the plan.