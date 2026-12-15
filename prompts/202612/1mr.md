- **AGENTS:**
  - [bbugyi200.athena.1mr](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1mr.md)
- **ARTIFACTS:**
  - [astra_6_3.md](https://github.com/sase-org/sase--plans/blob/412eecd64bed02808ef1a2acca766b03e2a52026/202612/astra_6_3.md)

%model:@medium #gh:gh_sase-org__sase [@plan:202612/astra_6_3.md][1]

The above plan has been reviewed and approved. Implement it now.

%macros_enabled:false Reviewer decisions for this plan (final · reviewer via Telegram):

- size_aliases = both (planner default: both). Implement the "size_aliases = both"
  branch; ignore "size_aliases = xlarge_only". Context: "Should @large, @xlarge, and the
  bare `codex` default run Codex on GPT-6.3-Astra?".
- astra_alias = move (planner default: move). Implement the "astra_alias = move" branch;
  ignore "astra_alias = keep". Context: "Should the `astra` short alias move to
  gpt-6.3-astra?".
- research_defaults = all (planner default: all). Implement the "research_defaults =
  all" branch; ignore "research_defaults = codex_only", "research_defaults = none".
  Context: "Should the research-swarm plugin's Codex defaults move to GPT-6.3-Astra?".
- sol_alias = rename (planner default: rename). Implement the "sol_alias = rename"
  branch; ignore "sol_alias = update", "sol_alias = delete". Context: "Should the
  chezmoi `sol_or_grok` custom alias be renamed `astra_or_grok` as its Codex member
  moves to gpt-6.3-astra?". Implement only the branches selected above.
  %macros_enabled:true

[1]:
  https://github.com/sase-org/sase--plans/blob/412eecd64bed02808ef1a2acca766b03e2a52026/202612/astra_6_3.md
