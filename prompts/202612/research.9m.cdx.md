- **AGENTS:**
  - [bbugyi200.apollo.research.9m.cdx](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.research.9m.cdx/README.md)

%id(cdx, clan=research.9m) %m:codex/gpt-6.3-astra %q(1.5x, w=0.25) #gh:gh_sase-org__sase
You are researcher cdx in a 3-researcher swarm. The other researchers,
`research.9m.cld`, `research.9m.grk`, are independently investigating the same request
and will write their own self-named reports ending in `__cld.md` and `__grk.md`. Your
report will end in `__cdx.md`.

Conduct your research independently and form your own conclusions. Do NOT attempt to
locate, open, read, or otherwise consult the other researcher's report from this swarm,
even if it becomes available before you finish. Do not obtain that peer's findings
indirectly through its chat transcript, summaries, or requests to the peer. You may
independently use the same external sources, shared input material, and unrelated prior
research. You may check filenames or file existence to avoid overwriting your own
output, but do not inspect the peer's report contents. If you encounter its filename,
leave the report alone. The lead researcher will read every report and synthesize their
findings after you have all finished.

I'm thinking about migrating how I orchestrate agents from sase to paperclip (see the
https://paperclip.ing/ site and the corresponding GitHub repo). Can you do some research
to help me understand what that migration would look like? Also, what are the highest
value features of sase that would be difficult / impossible to migrate to paperclip
(i.e. What are the sase features I would miss the most)? #research(suffix=cdx)
