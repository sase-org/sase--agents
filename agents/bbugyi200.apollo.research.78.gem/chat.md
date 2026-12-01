# Chat History - ace-run (research.78.gem)

- **TIMESTAMP:** 2026-12-01 16:06:02 EST
- **MODEL:** agy/gemini-4-neon-xhigh
- **AGENT:** research.78.gem
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_sase_org__sase-multiprompt-261201_154958.md`

## Prompt

%id(gem, clan=research.78)
%m:agy/gemini-4-neon-xhigh %q(1.5x, w=0.25)
#gh:gh_sase-org__sase 
You are researcher gem in a 5-researcher swarm.
The other researchers, `research.78.cdx`, `research.78.cld`, `research.78.grk`, `research.78.mus`, are independently investigating the same request and will write their own self-named reports ending in `__cdx.md` and `__cld.md` and `__grk.md` and `__mus.md`. Your report will end in `__gem.md`.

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

Research is complete and written to [prompt_composer_placeholder_apply_without_submit__gem.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_16/sase/repos/research/202612/prompt_composer_placeholder_apply_without_submit__gem.md).

**Registered Artifact:**
- **ID / Ref:** `explicit:050bcb79323ebefd8944170a` (`file:explicit:050bcb79323ebefd8944170a`)
- **Label:** `research:202612/prompt_composer_placeholder_apply_without_submit__gem.md`
- **Stored snapshot:** [prompt_composer_placeholder_apply_without_submit__gem-2a00d06734b9.md](file:///home/bryan/.sase/artifacts/agents/gh_sase-org__sase/20261201155003/prompt_composer_placeholder_apply_without_submit__gem-2a00d06734b9.md)

---

### Summary of Findings & Recommendation

1. **Critique — Good goal, flawed if limited to launch-time modal only:**
   - Substituting partial raw `<placeholder>` values back into the Prompt Composer without launching is a strong fit for SASE's incremental stash/re-stash workflow, and `sase-core`'s `substitute_raw_placeholders` already supports single-pass partial substitution (**zero `sase-core` changes required**).
   - However, exposing it *only* inside the submit-triggered `InputCollectionModal` creates four problems:
     1. **Pretend-to-launch friction:** You must press `Enter` → confirm `PromptSubmitChoiceModal` → bypass any `ConfirmActionModal` ("Launch prompt with TODOs?") just to fill a placeholder.
     2. **Accidental-launch footgun:** If no live raw placeholders remain (already filled, backticked, or `collect_raw_placeholders: false`), pressing `Enter` → `Enter` immediately launches an agent.
     3. **Pre-existing single-pane (`g<enter>` / chooser `c`) pane-removal bug:** `_prompt_input_bar_submission_actions.py` removes the selected pane from `self._stack` *before* `InputCollectionModal` opens—so both `Esc` cancel and `Apply` lose the originating pane unless removal is deferred to `_accept_resolved_launch`.
     4. **Detached / bar-less launch origins:** `$EDITOR` return (`Ctrl+G g`), live-bar History submit, and bar-less launches call `_finish_agent_launch` when the mounted bar either doesn't exist or holds older text than `prompt`.

2. **Keymap Verdict:**
   - **Inside `InputCollectionModal`: `Ctrl+S`** (with explicit `Apply` button and `^s apply` hint). Auditing all 26 `ctrl+<a–z>` chords against `TextArea`, `VimTextArea`, `SingleLineVimTextArea`, `_PathField`, and terminal control-code aliases (`^H`/`^I`/`^J`/`^M`) eliminates **21 of 26** keys, leaving only `ctrl+s`, `ctrl+o`, and `ctrl+g` viable. `Ctrl+S` has the strongest mnemonic (**S**ubstitute / **S**ave to draft) and forms a natural `Ctrl+S` (apply) → inspect → `Ctrl+S` (stash) cadence; unambiguous `Apply` / `^s apply` labeling neutralizes overlap with "Submit" in `PromptSubmitChoiceModal`. **`Ctrl+O`** (matching `#@`'s "Edit Here") is the cleanest runner-up if you want zero double-tap overlap with `PromptInputBar`'s `Ctrl+S` stash binding.
   - **Direct composer entry: `g<` (NORMAL) / `Ctrl+G <` (INSERT & NORMAL).** Unclaimed in `_PROMPT_G_PREFIX_BINDINGS` and Vim `g`-motions, mirrors SASE's symbolic `g-` (panes) and `g=` (frontmatter) family, and only appears in the hint bar when the draft contains raw `<...>` tags.

3. **Recommended Solution (Dual-Entry Model + Key Adjustments):**
   - **Dual entry into `InputCollectionModal`:** `mode="launch"` adds `Ctrl+S` / `Apply` as a mid-launch bailout; `g<` / `Ctrl+G <` opens `mode="apply"` directly (no submit chooser, no TODO warning, zero launch risk, `Enter` on last field applies).
   - **Partial fill & safety rules:** Allow 1..*N* raw placeholder values even when `Launch` is disabled; block 0-value / `Ctrl+L`-only applies with a warning toast; scope `Apply` strictly to raw `<placeholder>` tags (never partially render or strip frontmatter `input:` Jinja).
   - **In-place per-pane writes:** Apply `substitute_raw_placeholders` per agent pane via `_replace_via_keyboard` (preserving Vim single-step `u` undo, cursor, multi-pane splits even if values contain `---`, frontmatter, bound macro targets, and auxiliary panes); defer single-pane `keep_bar` removal until `_accept_resolved_launch`; load detached/`$EDITOR`/bar-less applies into the Prompt Composer; record only newly replaced tags in the common-placeholder store.
   - **Phase 2 follow-ups (deferred):** `Ctrl+T` path/`@`-ref completion inside raw placeholder fields (directly aiding the filename-from-completed-agent workflow) and in-place placeholder fill directly from the Stash tab.
