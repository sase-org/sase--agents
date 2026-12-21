# Chat History - ace-run (1pi)

- **TIMESTAMP:** 2026-12-21 15:09:05 EST
- **MODEL:** claude/opus
- **AGENT:** 1pi

## Prompt

#gh:gh_sase-org__sase How do we, if at all, ensure that sase agents read the sase memory for a sase
project (i.e. the instruction bundle that would have been used for that agent if it were
launched from that sase project) when they open that project using the /sase_repo skill?

Make sure your report is concise, easy to understand, and contains great visuals.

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

Opened the research checkout; now reading the decisions and the `sase repo open` code to trace how another project's memory gets to the agent.

Found the epic (sase-165) that added the AGENTS.md hint; reading its plan to get the reasoning behind it.

Checking old Claude transcripts to see whether Claude actually auto-loads an opened project's nested `CLAUDE.md`.

Confirmed `sase instructions render` works from inside an opened checkout. Now testing whether `sase memory read` resolves the opened project's notes or the host's.

Found that `sase memory read -p <project>` works from the host checkout. Next I'm checking edge cases (sase-bob has no root AGENTS.md) and how Codex and Gemini handle nested files.

Research is done. Loading the Mermaid diagram guidance before writing the report.

Writing three figures (open-time flow, layer coverage, memory-read gotcha) and rendering them to check fit.

Figure 1 reads cleanly but is just under the 75% fit floor; trimming two labels.

Figures all pass fit now. Checking a couple of source paths and line numbers before writing.

Writing the report into the research checkout.

Report written. Registering it as a durable artifact snapshot.

Artifact registered. Finishing the turn through `/sase_final`.

**Short answer:** nothing makes sure of it. We ask the agent to read the file, but nothing checks that it did. When an agent opens another SASE project, `sase repo open X` prints one line to stderr: "Read X/AGENTS.md before working in this repo". The `/sase_repo` skill says to read it "before editing". SASE never builds, delivers or checks X's instruction bundle.

The report is at `sase/repos/research/202612/opened_project_instruction_loading.md`. It has three Mermaid figures (each rendered and checked for page fit) and three tables. It's registered as artifact `research:202612/opened_project_instruction_loading.md` (ref `file:explicit:8b9e735deadd7c7b2d0d315d`), and the research-repo commit is declared.

**Key findings:**
- **`AGENTS.md` is the right file to point at.** The agent's own bundle already has the home, package and provider parts. X's committed `AGENTS.md` adds the one missing part: X's project memory. I measured this on `tailnet`: the bundle's extra content was only the home line, the home reference notes and the single-turn directive, all of which the agent already has.
- **Whether it gets loaded depends on the provider:**
  - **Claude:** sometimes loads the nested `CLAUDE.md` by itself. I found this in one past transcript, but it didn't happen in this session.
  - **Codex:** never loads it, because explicit delivery sets `project_doc_max_bytes=0`.
  - **Gemini:** skips the gitignored `sase/repos/` folder.
  - **Everything else:** gets only the hint.
- **Gap 1:** nothing records whether the file was read, and the "before editing" wording means a read-only look can skip it.
- **Gap 2:** reading X's reference notes fails from the host checkout. `sase memory read fleet_alerting.md` returns "memory file does not exist". `sase memory read -p tailnet …` works, but nothing tells the agent about `-p`.
- **Minor:** the hint says the file "is not loaded automatically", which is sometimes wrong for Claude.

**Recommendations, cheapest first:**
1. Make the hint name the project and show the `-p` read command.
2. Update the `sase_repo.md` and `sase_memory_read.md` skill sources: say "before reading or editing" and mention `-p`.
3. Only if transcripts show agents skipping the hint: add a logged read of a project's memory, which would let us count misses.

I'd rule out injecting X's bundle when the repo is opened. Each run gets its bundle exactly once, so a second one would break that rule and repeat the parts the agent already has.
