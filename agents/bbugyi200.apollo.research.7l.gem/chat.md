# Chat History - ace-run (research.7l.gem)

- **TIMESTAMP:** 2026-12-04 10:07:30 EST
- **MODEL:** agy/gemini-4-neon-xhigh
- **AGENT:** research.7l.gem
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_sase_org__sase-multiprompt-261204_095426.md`

## Prompt

%id(gem, clan=research.7l)
%m:agy/gemini-4-neon-xhigh %q(1.5x, w=0.25)
#gh:gh_sase-org__sase 
You are researcher gem in a 5-researcher swarm.
The other researchers, `research.7l.cdx`, `research.7l.cld`, `research.7l.grk`, `research.7l.mus`, are independently investigating the same request and will write their own self-named reports ending in `__cdx.md` and `__cld.md` and `__grk.md` and `__mus.md`. Your report will end in `__gem.md`.

Conduct your research independently and form your own conclusions. Do NOT attempt to
locate, open, read, or otherwise consult the other researcher's report from this swarm,
even if it becomes available before you finish. Do not obtain that peer's findings
indirectly through its chat transcript, summaries, or requests to the peer. You may
independently use the same external sources, shared input material, and unrelated prior
research. You may check filenames or file existence to avoid overwriting your own
output, but do not inspect the peer's report contents. If you encounter its filename,
leave the report alone. The lead researcher will read every report and synthesize their
findings after you have all finished.

Can you do some research with the goal of helping me think of the best possible claim
(one or two sentences--or three or four--use your best judgement) and section for this
new ~/bob/sase_blog_zettel/ record note that I am planning on adding? See the
^agent-hijack-record task in the ~/bob/sase_blog.md file and the bob-cli project's "record note"
glossary memory web strand for context.

End your analysis with a recommended claim and section for this new record note. 
First run `sase repo open research -r "Write this research report"` and use the path it prints as `<research checkout>`. Write this research to a new markdown file under `<research checkout>/202612/`.
Choose a descriptive filename stem yourself, but the filename MUST end with the
`__gem` suffix, i.e. `<stem>__gem.md` (double underscore before the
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

### Recommended `section` and `claim`

- **Recommended `section`:** `turn` (`🔁 Turn < Session < Clan < Tribe`)
- **Recommended `claim`** (3 sentences · 420 chars · 74 words):

> Agent hijacking separates stopping an agent from giving up its work. Unlike a kill, SASE stops the session's occupying turn (or latches at the next safe boundary if it is finalizing) while holding its workspace, uncommitted diff, and waiters. Then I decide once: launch the next turn in that same workspace — on the same model, a stronger one, a competing provider, or with a nudge — or snapshot the work and start over.

---

### Key findings

1. **Why `turn` beats `the_agent_cli`:**
   - Your Dec 4 task (`^agent-hijack-record` in [sase_blog.md](file:///home/bryan/bob/sase_blog.md#L44)) points to `turn`, while your Dec 4 highlight comment in [sase_blog_zettel_album_additions.md](file:///home/bryan/bob/ref/chat/sase_blog_zettel_album_additions.md#L175-L179) asks `the_agent_clis? This might be ready now.`
   - Architecturally, hijack is SASE's turn/session control plane — not a CLI wrapper capability (`the_agent_cli` covers installs/updates, usage limits, deterministic auto-retry, and model-agnosticism). Hijack never pauses or resumes a provider CLI process; it resolves the session's occupying turn (agent turn, running monitor, or claim-holding waiter), latches across unsafe boundaries (finalizers, staged handoffs, executing gates), pins workspace custody and `%wait`ers, and spawns the next turn in the same session via `#fork`.
   - Outline order seals it: in [sase_blog_zettel.md](file:///home/bryan/bob/sase_blog_zettel.md#L27-L45), `the_agent_cli` appears *before* `turn`, so putting hijack there forces forward-references to turns, sessions, finalizers, and `#fork`. In `turn`, model alias pools (`macros`) and multiple CLIs (`the_agent_cli`) are already established, and hijack sits directly alongside `Agents Are Single-Turn`, `Finalizers`, `The Fork Macro`, `Turn, Session, Clan, Tribe`, `Implemented Before the Codex App`, and `Multi-provider Swarms`.

2. **Why this `claim` fits the `bob-cli` record-note contract:**
   - Plain single-line text with no backticks, quotes, keybindings, or volatile counts, so it renders cleanly across YAML, the `[!records]` index (`index_facets: [status, claim]`), [sase_blog_zettel.base](file:///home/bryan/bob/sase_blog_zettel.base), and generated Album Track `[!quote] Claim` callouts.
   - Opens with a standalone 11-word thesis because `Agent Hijack` sorts alphabetically *first* in `turn` (ahead of `Agents Are Single-Turn`).
   - Preserves `decisions:single-turn-agents` ("launch the next turn in that same workspace" — never "resume"), covers the safe-boundary latch, captures all keep-work modes (Continue, Escalate, Switch to a competing provider, Instruct) plus snapshot-verified release, and avoids overclaiming unshipped remote/bulk/home-mode hijacks.
   - Tighter 2-sentence (343 chars), 1-sentence (257 chars), and interactive-CLI-contrast (486 chars) alternatives plus paste-ready `bob capture` notes are included in the report.

3. **Hygiene to reconcile before drafting:**
   - [delete_stuff.md](file:///home/bryan/bob/sase_blog_zettel/delete_stuff.md#L6) (`section: future`) still says `"I should probably delete a bunch of features like agent hijacking before implementing anything new."` Reconcile that contradiction (or lean into hijack's ~31.3k non-test source lines / ~58.6k lines with tests across `sase` and `sase-core` as the honest complexity trade-off in `## Notes`).
   - Close/verify `^fix-agent-hijacking` in [sase.md](file:///home/bryan/bob/sase.md#L221) before promoting the zettel from `🌱 Seed` to `✅ Ready`.

---

### Report & Artifact Registration

- **Report file:** [agent_hijack_zettel_claim_and_section__gem.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_21/sase/repos/research/202612/agent_hijack_zettel_claim_and_section__gem.md)
- **Artifact ID:** `explicit:23d91cb545b39545ec06a9bd` (`file:explicit:23d91cb545b39545ec06a9bd`)
- **Label:** `research:202612/agent_hijack_zettel_claim_and_section__gem.md`
- **Stored snapshot:** [agent_hijack_zettel_claim_and_section__gem-2471cdbd5f80.md](file:///home/bryan/.sase/artifacts/agents/gh_sase-org__sase/20261204095431/agent_hijack_zettel_claim_and_section__gem-2471cdbd5f80.md)
