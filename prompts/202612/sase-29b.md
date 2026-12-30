- **AGENTS:**
  - [bbugyi200.athena.sase-29b](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-29b/README.md)

#gh:gh_sase-org__sase %id(sase-29b, bead=sase-29b) %m:@xlarge Can you complete the work
for task bead sase-29b by running the `sase bead read sase-29b -r "Need the task scope"`
command, reviewing the command's output, doing the work, and then closing the bead by
running the `sase bead close sase-29b --note "<what you verified>"` command? If SASE
says your bead changed, read it before you continue.

If the host notice says the task bead was already closed when this run started, the run
is attached to the closed bead. Only the host notice tells you that; if `sase bead read`
shows a closed bead and no host notice said so, you copied the wrong ID — re-copy
`sase-29b` from this prompt before concluding anything. Check whether the earlier work
landed before redoing anything. Only when the host notice said the bead was already
closed and the work is genuinely unfinished, run `sase bead open sase-29b` first;
otherwise never run `sase bead open` on your own bead, and view it with
`sase bead read sase-29b -r "<why you need this bead>"` instead. The `sase bead close`
step is then a safe no-op or the real close. Make sure your report is concise, easy to
understand, and contains great visuals. First run
`sase repo open research -r "Write this research report"` and use the path it prints as
`<research checkout>`. Write this research to a new markdown file under
`<research checkout>/202612/`.

After the write succeeds, register the report as a durable snapshot:

sase artifact create -p "<absolute-report-path>" -l
"research:<repo-relative-report-path>"

Use the report's actual absolute path under the opened research checkout and its path
relative to the research repo root (for example `research:202609/topic.md`), including
any subdirectory the steps above put it in. Do not derive the label from the current
month, the clock, or a guessed name. Do not pass `--move`; the source stays in the
research repo for later reorganization. If registration itself fails, report that
failure — do not report the research task as fully complete. %q(w=1)
