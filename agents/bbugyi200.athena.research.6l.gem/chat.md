# Chat History - ace-run (research.6l.gem)

- **TIMESTAMP:** 2026-12-13 18:42:48 EST
- **MODEL:** agy/gemini-4-neon-xhigh
- **AGENT:** research.6l.gem
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_sase_org__sase-multiprompt-261213_182431.md`

## Prompt

%id(gem, clan=research.6l)
%m:agy/gemini-4-neon-xhigh %q(1.5x, w=0.25)
#gh:gh_sase-org__sase 
You are researcher gem in a 5-researcher swarm.
The other researchers, `research.6l.cdx`, `research.6l.cld`, `research.6l.grk`, `research.6l.mus`, are independently investigating the same request and will write their own self-named reports ending in `__cdx.md` and `__cld.md` and `__grk.md` and `__mus.md`. Your report will end in `__gem.md`.

Conduct your research independently and form your own conclusions. Do NOT attempt to
locate, open, read, or otherwise consult the other researcher's report from this swarm,
even if it becomes available before you finish. Do not obtain that peer's findings
indirectly through its chat transcript, summaries, or requests to the peer. You may
independently use the same external sources, shared input material, and unrelated prior
research. You may check filenames or file existence to avoid overwriting your own
output, but do not inspect the peer's report contents. If you encounter its filename,
leave the report alone. The lead researcher will read every report and synthesize their
findings after you have all finished.

I want to work the ^multiple-project-tags task in the ~/bob/sase.md file. I want you to lead the design on this one. Make sure you design this feature so it is intuitive, reliable, and (last but not least) beautiful!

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

I have completed the independent design and critique for `^multiple-project-tags` and written the full research report to [multiple_project_tags_and_model_directives__gem.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18/sase/repos/research/202612/multiple_project_tags_and_model_directives__gem.md) (registered as durable artifact `file:explicit:74b2319edbdf666513380e07` with label `research:202612/multiple_project_tags_and_model_directives__gem.md`).

### Verdict & Critique
**Build it — with six deliberate guardrails.** Even though June 2026 (`ac8f5d70`) removed multi-model directives to unify on `%{...}`, flat `+bob +sase` and `%m:opus %m:sonnet` shorthands solve a real ergonomic trap that `%{...}` creates: deleting one branch from `%{ +bob | +sase }` leaves `%{ +bob }`, which silently triggers a **with/without split** launching *two* agents (`+bob` and `#git:home`) instead of one. Flat shorthands are strictly monotonic, shell/Telegram-friendly, restore macro composition (`#m_opus #m_codex`), and look cleaner in the composer.

However, both a composer-only auto-wrap into `%{...}` and an expansion-time string rewrite (`+bob +sase` → `%{ #gh:... | #gh:... }`) are traps: the former preserves the single-branch `%{...}` footgun and skips CLI/Telegram/macros, while the latter corrupts `submitted_prompt.md`, `humanize_project_refs_in_prompt`, MRU/history filters, and still leaves `%m` unsolved.

### Justified Requirement Adjustments
1. **Header-only scoping + anchored typo propagation (critical safety guardrail):** Fan out multiple workspace targets *only* in the prompt's leading launch header (directives + targets before the first body token), propagate `is_anchored` across chained header targets so `+bob +ssae` fails fast (`Did you mean +sase?`), and reject stray body `+tags` alongside header targets so prose like `+sase compare with +bob` never silently spawns a second mutating agent.
2. **Fail fast on duplicates and `%{...}` mixes:** Reject `+sase +SASE`, `%m:opus %m:opus` (distinct efforts like `%m:opus@low %m:opus@high` remain valid), and mixing top-level targets with `%{...}` targets on the same axis.
3. **Repeated `%m:a %m:b` only — do not revive `%m(a, b)`:** Keeps `%model(...)` strictly single-positional for launch-scoped alias overrides (`%model(opus, medium=@large)`), allows a shared override-only `%m(medium=@large)` alongside `%m:opus %m:sonnet`, and fixes Rust's `directive_scan.rs` to parse `%model(...)` kwargs natively (deleting Python's `_has_model_keyword_args` workaround).
4. **Uniform workspace targets in the header:** Handle `+project` tags and `#<wf>:<ref>` Patch refs together (`+sase #gh:my_pr`) so `[PR]` rows in the `+` menu are appendable too.
5. **Smart `PROJECT_NAME` fan-out suffixes (`decisions:project-labels-never-keys`):** Auto-name agents `audit.bob`, `audit.sase`, and `audit.bob.cld` from `PROJECT_NAME` (never directory keys) across both `+bob +sase` and `%{ +bob | +sase }`.
6. **Symmetric Append keymap on both `+` and `=`/`==` menus:** Pair default **`Ctrl+F`** (Replace) with **`Ctrl+A`** (**Add / Append**, configurable to `Alt+F`) across `vcs_project`, `model_alias`, and `model_explicit`.

### Recommended Solution
- **Backend (`decisions:rust-core-required`):** Lower leading-header workspace targets (≥2) and repeated positional `%m` directives (≥2) into native axes inside `sase_core::agent_launch::fanout`, feeding the single existing `cartesian_product` + `EMPTY_ALT_SENTINEL` cleanup pipeline alongside `%{...}`. Update downstream touchpoints identified in the audit (`repeat_launcher`, `macro_swarm`, `direct_typed_launch`, MRU recording, `Ctrl+K` `prompt_history_project_filter`, and launch toasts).
- **Prompt Composer & Visual Polish:** Add `SelectionMode::Replace | Append` to `sase_core::project_tag::accept` and `sase_core::editor::model_alias_shortcut` so `Ctrl+A` appends after the last header target (or drops the trigger with a quiet hint if already targeted). Pair this with dim `✓` badges on already-selected menu rows, contextual subtitles (`[^F] replace  [^A] add` only when a target already exists), stray-tag/typo underlines + LSP diagnostics, and a live accent-colored fan-out summary (`Launch 4 agents — 2 projects × 2 models`) inside `PromptSubmitChoiceModal`.

See [multiple_project_tags_and_model_directives__gem.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_18/sase/repos/research/202612/multiple_project_tags_and_model_directives__gem.md) for the full specification, keymap trade-off matrix, edit-routing diagram, file-by-file impact map across `sase-core` and `sase`, and phased rollout plan.
