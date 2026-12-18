# Chat History - ace-run (research.78.gem)

- **TIMESTAMP:** 2026-12-18 09:12:43 EST
- **MODEL:** agy/gemini-4-neon-xhigh
- **AGENT:** research.78.gem
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_sase_org__sase-multiprompt-261218_085256.md`

## Prompt

%id(gem, clan=research.78)
%m:agy/gemini-4-neon-xhigh %q(1.5x, w=0.25)
#gh:gh_sase-org__sase 
You are researcher gem in a 3-researcher swarm.
The other researchers, `research.78.cdx`, `research.78.grk`, are independently investigating the same request and will write their own self-named reports ending in `__cdx.md` and `__grk.md`. Your report will end in `__gem.md`.

Conduct your research independently and form your own conclusions. Do NOT attempt to
locate, open, read, or otherwise consult the other researcher's report from this swarm,
even if it becomes available before you finish. Do not obtain that peer's findings
indirectly through its chat transcript, summaries, or requests to the peer. You may
independently use the same external sources, shared input material, and unrelated prior
research. You may check filenames or file existence to avoid overwriting your own
output, but do not inspect the peer's report contents. If you encounter its filename,
leave the report alone. The lead researcher will read every report and synthesize their
findings after you have all finished.

I want to work the ^legend-tier task in the ~/bob/sase.md file. I want you to lead the design on this one. Make sure you design this feature so it is intuitive, reliable, and (last but not least) beautiful!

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

Research complete. The full design, critique, corpus audit, Mermaid architecture diagrams, and phased implementation plan are written to:

- **Report:** [legend_plan_tier_design__gem.md](file:///home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_24/sase/repos/research/202612/legend_plan_tier_design__gem.md)
- **Registered artifact:** `file:explicit:63a8c39f8238c790454a2f6e` (label: `research:202612/legend_plan_tier_design__gem.md`)

---

### Summary & Verdict

**Verdict: Build `legend` — with tight structural guardrails, zero breaking bead-store changes, and a shared gate transport.**

An empirical audit of all **5,971 committed SASE plans** (`4,614` tales, `1,357` epics) confirms multi-epic upfront planning is real, not speculative: **69 epics (5.1%)** spawned ≥ 2 child epics, and four flagship programs (`sase-m9`, `sase-1tz`, `sase-1rq`, and canonical example `sase-1yx`) were authored upfront with **3–5 `xlarge` phases** each, while the two plans with only 1 `xlarge` phase (`sase-m6`, `sase-1le`) were ordinary epics with a single deferred item.

### Recommended Architecture

1. **Bead model (`IssueType.PLAN` + `BeadTier.EPIC` — no new bead type or tier):** `BeadTierWire` in `sase-core` is a closed serde enum (`Plan | Epic`) without `#[serde(other)]`; adding `BeadTierWire::Legend` would break deserialization on older hosts (`mac`, `apollo`). Reusing `BeadTier.EPIC` keeps all ~28 epic bead-engine checks intact while caching `plan_tier` on `BeadPlanLink` (via existing `cached_plan_tier`) and reading linked plan tier in `sase bead read` gives full visual parity everywhere.
2. **Shared gate transport + dedicated human-only autonomy:** Reuse `EpicApproval` / `epic_plan` with `payload.authored_tier: "legend"` and `action_data.plan_tier: "legend"` so `sase-telegram`, `sase_gateway`, and `sase-bob` keep working immediately with zero lockstep breakage, while `service_evaluation.py` routes legends to a new `"legend_plan"` autonomy kind in `PRIVILEGED_KINDS` (always `ask`, zero change to `canonical_policy_json` digests) and `escalation.floors.legend_plan` defaults to `"@xlarge"`.
3. **100% plugin-independent `research:` field + automatic `derives-from` links:** `sase-core` validates portable syntax only (string or non-empty list of unique strings, normalized to `ValidatedPlanWire.research: Vec<String>`, keeping `PLAN_WIRE_SCHEMA_VERSION = 3`). Host checks dynamically resolve registered artifact-ref kinds via pluggy (`research:` when `sase-research-artifacts` is installed, `file:` / workspace paths otherwise), enforce an anti-self-creation check at propose time, auto-derive `derives-from` links, and surface `RESEARCH` in `sase bead read` for child phases.
4. **Visual identity (verified collision-free):** Accent **`#FF8700`** (mythic orange, completing Tale `#FFD75F` → Epic `#AF87FF` → Legend `#FF8700`), 1-cell glyph **`✵`** (U+2735), notification icon **`📜`** (`[legend]`, pairing with `📝` `[plan]` and `🗺️` `[epic]`), and agent states `LEGEND` / `LEGEND APPROVED` / `LEGEND CREATED` / `LEGEND FAILED`.

### Explicitly Called-Out Requirement Adjustments

- **A1 — Enforce `>= 2` `xlarge` phases as a validator error** (authoring/archived modes; warning in launch mode) to prevent LLM tier inflation and match the empirical split in the corpus.
- **A2 — Upgrade `phases[].description` to required on legends** (the primary scope contract handed to child-epic planners); defer speculative extra fields (`repos`, `tracks`, `out_of_scope`, `child_autonomy`) under `decisions:corpus-before-mechanism`.
- **A3 — Allow `research` as a string or non-empty list of unique strings**, rejecting leading `@`, placeholders (`TBD`), and files created in the same turn.
- **A4 — Require human approval in autonomy (`legend_plan` in `PRIVILEGED_KINDS`) and enforce `escalation.floors.legend_plan: "@xlarge"`.**
- **A5 — Prohibit nested legends** at `sase plan propose` when the active bead is a `phase` or `plan` bead (allow top-level or `task` parent only).
- **A6 — Two-layer `research:` validation + independent plugin follow-up:** Update `sase-research-artifacts`'s `#research/plan` rule 7 in its own repo so it stops forcing multi-epic research reports into single-epic plans.

### Open Decisions for Implementation Planning

1. **Allow `http(s)://` URLs in `research:`?** *(Recommended: Yes, with strict host verification on artifact refs and local paths.)*
2. **Anti-self-creation check as a hard error or prompt-only rule?** *(Recommended: Hard error at `sase plan propose`.)*
3. **Include `R` quick-preview for `research:` inside `PlanApprovalModal` in v1?** *(Recommended: Yes, reusing `PreviewPanelModal`.)*
