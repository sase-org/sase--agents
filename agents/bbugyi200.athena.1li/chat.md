# Chat History - ace-run (1li)

- **TIMESTAMP:** 2026-12-09 10:34:20 EST
- **MODEL:** claude/opus
- **AGENT:** 1li

## Prompt

#gh:gh_sase-org__sase Do we currently allow decisions memory strands to be modified directly for this
project (sase) but not the bob-cli project? Make sure your report is concise, easy to
understand, and contains great visuals. 
First run `sase repo open research -r "Write this research report"` and use the path it prints as `<research checkout>`. Write this research to a new markdown file under `<research checkout>/202612/`.


After the write succeeds, register the report as a durable snapshot:

sase artifact create -p "<absolute-report-path>" -l "research:<repo-relative-report-path>"

Use the report's actual absolute path under the opened research checkout and its path relative to the research repo root
(for example
`research:202609/topic.md`),
including any subdirectory the steps above put it in. Do not derive the label from
the current month, the clock, or a guessed name.
Do not pass `--move`; the source stays in the research repo for later reorganization. If
registration itself fails, report that failure — do not report the research task as
fully complete. %m:@xlarge %q(1.5x,w=0.3)

## Response

Searching the code and project configs for any rule that protects `decisions` strands from direct edits.

Both projects' `decisions.md` descriptors state the same "immutable once accepted" rule. Now checking bob-cli's gotchas and any enforcement code.

Confirmed: no code blocks body edits in either project (supersession checks are warnings only). Now measuring how each repo has actually treated accepted records in practice.

Evidence is in. Checking the research repo's report conventions, then loading the diagram skill before I write.

Now drafting and rendering the figure.

Revising: the second question should ask whether the edit is just the supersession mark, and the failure path should say plainly that nothing detects an in-place body edit.

No Rust check exists either (those hits are unrelated). One more number: the edit-type breakdown since Nov 1 for both repos.

Data is complete. Writing the report.

Checking one claim in the sources (the global hook list) before registering the report.

Registering the report as a durable artifact.

Registered. Finishing the turn through `/sase_final`.

**No, there's no difference.** sase and bob-cli follow the same rule: an accepted decision record shouldn't be edited in place, in either project. Nothing enforces that rule in either one.

- **Same written rule.** Both `sase/memory/decisions.md` files contain the same sentence: a record is immutable once accepted. If the decision changes, you write a new record. The only in-place edit allowed on the old record is a supersession mark (`metadata.status`, `superseded_by`, and a back-link).
- **Same permission gate.** One global `/sase_memory_write` skill decides who may write memory at all, and it has no per-project branches. A write needs the user's prompt, an accepted plan memory decision, or a bead.
- **Nothing blocks a direct edit.** No check, in this repo or in sase-core, compares a record's body before and after an edit. The commit guard and the memory validator only warn, and they treat both projects the same way. Neither project's `sase.yml` or Claude hooks has a memory-edit rule.
- **In practice it's the reverse of what you expected.** Edits to existing records since Nov 1:

  | | Supersession marks (allowed) | Other in-place edits (against the rule) |
  |---|---:|---:|
  | sase | 5 | 1 |
  | bob-cli | 30 | 36 |

  sase's one exception rewrote a record in the same epic that created it. bob-cli's include corrections and updated evidence written straight into accepted records.

The report has a decision-routing figure (rendered and checked for page fit), a layer-by-layer table and the edit-count charts. It also explains that making the two projects differ would need a new check, and under the Rust core boundary that check would belong in sase-core.

- **Report:** `sase/repos/research/202612/decisions_strand_edits_sase_vs_bob_cli/decisions_strand_edits_sase_vs_bob_cli.md`, with `figure.mmd`, `.svg` and `.png` next to it.
- **Artifact:** registered as `research:202612/decisions_strand_edits_sase_vs_bob_cli/decisions_strand_edits_sase_vs_bob_cli.md`, ref `file:explicit:f6b551c7336d039d664a29d7`.
- **Commit:** the research repo commit is declared and will be made by the host after this turn ends.
