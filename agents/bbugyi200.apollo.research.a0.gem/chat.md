# Chat History - ace-run (research.a0.gem)

- **TIMESTAMP:** 2026-12-21 15:07:57 EST
- **MODEL:** agy/gemini-4-neon-xhigh
- **AGENT:** research.a0.gem
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_sase_org__sase-multiprompt-261221_144844.md`

## Prompt

%id(gem, clan=research.a0)
%m:agy/gemini-4-neon-xhigh %q(1.5x, w=0.25)
#gh:gh_sase-org__sase 
You are researcher gem in a 4-researcher swarm.
The other researchers, `research.a0.cdx`, `research.a0.cld`, `research.a0.grk`, are independently investigating the same request and will write their own self-named reports ending in `__cdx.md` and `__cld.md` and `__grk.md`. Your report will end in `__gem.md`.

Conduct your research independently and form your own conclusions. Do NOT attempt to
locate, open, read, or otherwise consult the other researcher's report from this swarm,
even if it becomes available before you finish. Do not obtain that peer's findings
indirectly through its chat transcript, summaries, or requests to the peer. You may
independently use the same external sources, shared input material, and unrelated prior
research. You may check filenames or file existence to avoid overwriting your own
output, but do not inspect the peer's report contents. If you encounter its filename,
leave the report alone. The lead researcher will read every report and synthesize their
findings after you have all finished.

I want to work the ^bob-bead-task-field task in the ~/bob/sase_bob.md file. I want you to lead the design on this one. Make sure you design this feature so it is intuitive, reliable, and (last but not least) beautiful!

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

I have completed independent research on `^bob-bead-task-field` (from [sase_bob.md](file:///home/bryan/bob/sase_bob.md) and its attached screenshot [20261221_142029.png](file:///home/bryan/bob/img/20261221_142029.png)) and written the full design and critique report to:

- **Report:** [bob_bead_task_field_design__gem.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_13/sase/repos/research/202612/bob_bead_task_field_design__gem.md) (`research:202612/bob_bead_task_field_design__gem.md`)
- **Registered artifact:** `file:explicit:9488b402024d2aa253c090e7` (`id: explicit:9488b402024d2aa253c090e7`, stored at [bob_bead_task_field_design__gem-3316818a11ba.md](file:///home/bryan/.sase/artifacts/agents/gh_sase-org__sase/20261221144848/bob_bead_task_field_design__gem-3316818a11ba.md))

### Summary of Findings & Recommendation

- **Verdict:** **Yes — this is strongly the right direction.** Today `bob` task beads conflate static vault safety rules, the Obsidian task mirror, mode delivery instructions, return CLI syntax, and redo feedback inside a single unstructured `description` string, which the TUI `BEAD` lane then flattens into one wall of text via `normalize_bead_text()`.
- **Recommended architecture:** Instead of adding a Bob-specific column to `IssueWire`, hardcoding `if task_type == "bob"` across SASE, or forcing the task into `body_template` (which always renders *below* `description`, breaks on empty optional fields for historical beads, and cannot compute dynamic backtick fences), add an additive **`"section"` field role + `quoted_data: bool` + `render_task_type_sections()`** in `sase-core` (per `decisions:rust-core-required`). Declare an optional `bob_task` (`required: false`, `role: ["data", "section"]`, `quoted_data: true`, `label: "Bob Task"`) field in `sase-bob` storing the sanitized `MirrorRender.text` verbatim, and strip the task snapshot and `QUOTE_LEAD_IN` from `description`.
- **Key justified adjustments called out in the report:**
  1. **Fold multi-line `Description` in TUI `DIGEST` mode + preserve newlines:** Merely removing the 3-line task from `description` still leaves ~15 lines of boilerplate in the screenshot panel until `^sase-begin` migrates return/vault instructions to a beginner/finalizer. Preserving newlines, rendering **`Bob Task`** first inside a continuous `#D7AFFF` left-accent rail (with line-1 title deduplication and a 12-line `DIGEST` cap), folding `Description` to `▸ 12 lines (zz to show)`, hoisting redo `Requested changes` to the top of `description`, and omitting blank `Description` makes the glance view immediately crisp without breaking remote workers today.
  2. **Split human vs. agent framing cleanly:** Human surfaces (`sase bead show`, TUI, Bead Pages, Preview Modal) render `bob_task` unfenced and cleanly tinted; `sase bead read` (already distinguished by `audited_reason is not None`) adds the data-quoting notice and a dynamically sized `backtick_fence()`.
  3. **Close four hidden reliability gaps:** index `task_type_fields` in `sase-core`'s `bead/search.rs` (+ SQLite `read_model`), scan `bob_task` in `sase-bob`'s `harvest._privacy_leak()`, expose `task_type` / `task_type_fields` / `task_type_sections` on `MobileBeadDetailWire` (`host_bridge.rs`), and fix multi-line formatting in `_degraded_unknown_block()` for hosts without `sase-bob` installed.
  4. **Fix compact completion summaries (`format_agent_bead_display_for_name`)** so notifications stop opening with `"This task lives in Bryan's Bob vault..."` instead of the task title.
- **Rollout order:** Land strictly across `sase-core` → `sase` (ratcheted pin + all 9 UX surfaces) → `sase-bob` (spec, draft, harvest privacy check, legacy-tolerant adoption).

### Decisions to Confirm Before Planning
1. **Field key & label:** `bob_task` / `"Bob Task"` (fits inside the TUI `BEAD` lane's existing 11-char label column with zero layout shift) vs. `obsidian_task` / `"Obsidian Task"` (explicitly names Obsidian; widens the label column by 2 cells).
2. **Default `Description` folding in TUI `DIGEST` mode:** Fold multi-line `Description` by default when a promoted section is present (`zz` expands).
3. **Optional `mirror.py` polish:** Suppress the redundant top-level `**Notes**` drawer line directly under `Notes:` (changes `mirror_digest` for new drafts) or defer to a separate fix.
