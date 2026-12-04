# Chat History - ace-run (research.7q.cld)

- **TIMESTAMP:** 2026-12-04 16:51:48 EST
- **MODEL:** claude/opus
- **AGENT:** research.7q.cld
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_sase_org__sase-multiprompt-261204_162847.md`

## Prompt

%id(cld, clan=research.7q)
%m:claude/opus@xhigh %q(1.5x, w=0.25)
#gh:gh_sase-org__sase 
You are researcher cld in a 5-researcher swarm.
The other researchers, `research.7q.cdx`, `research.7q.grk`, `research.7q.mus`, `research.7q.gem`, are independently investigating the same request and will write their own self-named reports ending in `__cdx.md` and `__grk.md` and `__mus.md` and `__gem.md`. Your report will end in `__cld.md`.

Conduct your research independently and form your own conclusions. Do NOT attempt to
locate, open, read, or otherwise consult the other researcher's report from this swarm,
even if it becomes available before you finish. Do not obtain that peer's findings
indirectly through its chat transcript, summaries, or requests to the peer. You may
independently use the same external sources, shared input material, and unrelated prior
research. You may check filenames or file existence to avoid overwriting your own
output, but do not inspect the peer's report contents. If you encounter its filename,
leave the report alone. The lead researcher will read every report and synthesize their
findings after you have all finished.

I have no intention of keeping the July blog post. I did not tell anyone about it and I
doubt it had a single human reader (I didn't even fully read it). I want to prep sase.sh
for this upcoming blog post as best as possible so once I've filled out
~/bob/sase_blog_contents.md, the process of posting the blog post (to all mediums) is as
mechanical as possible. See the sase_blog_from_album_to_v1.md file in the research
sidecar repo for context.

Can you do some research with the goal of helping me decide the best way to implement
this? Also, critique this plan in general. Is this a good idea? Would you take a
different approach? Make any adjustments to the requirements that you think are
justified but clearly call these out. End your analysis with a recommended solution. 
First run `sase repo open research -r "Write this research report"` and use the path it prints as `<research checkout>`. Write this research to a new markdown file under `<research checkout>/202612/`.
Choose a descriptive filename stem yourself, but the filename MUST end with the
`__cld` suffix, i.e. `<stem>__cld.md` (double underscore before the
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

Reading the docs, obsidian, and decisions memory before digging into the sase.sh site and blog files.

Inspecting the sase.sh deploy workflow, docs tooling, and the vault's blog spine next.

Checking the docs checker's markdown-extension rules and the July post body, then the vault spine.

Now the vault spine and blog project notes.

Looking at the done-log for how the July post was published and any distribution tasks.

Checking bob's prose findings and the docs prose rules, then I'll look at distribution channels.

Site infrastructure mapped. Now researching the external channels (HN, Reddit, LinkedIn, X, dev.to/Medium) and Obsidian→MkDocs export tools.

Platform research done. Checking a zettel card's format and the vault image conventions so the exporter spec is accurate.

Checking the announce-bar partial and README for launch-post links.

Found several publish-day landmines (deploy check, PDF tooling, terminology tests). Testing whether the site builds with zero published posts, since that decides whether the July post can go now.

Build experiments confirm the fixes work. Checking whether the URL checker validates absolute sase.sh links inside docs pages.

GitHub surface checked (no topics, no custom OG image, Discussions off). One last look at the docs-writing contract's blog rules, then I'll write the report.

I have enough evidence. Loading the diagram conventions for one pipeline figure, then writing the report.

Re-rendering in my own unique directory to avoid mixing with other agents' scratch files.

Writing the report now.

Now registering the report as an artifact.

Registered. Now the final declaration.

The report is written and registered. I recommend going ahead with the plan, as long as the prep is one agent-run epic and doesn't eat your writing time.

**Report:** `research:202612/sase_sh_blog_publish_prep__cld.md` (artifact `explicit:9c598ad993a9a49b900b1cf2`). The host commits it to the research repo after this turn.

**Why prep now:** I found 12 things that would go wrong between "spine filled" and "post live." Five would fail CI or the deploy itself:
- **July slug is hardcoded in 9 places.** These include the deploy check (which requires exactly one post: the July one), the PDF handbook build, the URL contract and the blog index. Deleting the post without fixing these breaks the deploy.
- **The terminology tests scan all of `docs/`.** If the essay says "xprompts" (your notes plan a joke about the name), `just check` fails on the publish commit.

The other seven don't stop the build; the post just ships broken:
- **Footnotes aren't enabled**, so `[^1]` would show up as literal text.
- **No excerpt marker is required**, so the whole 5,000-word essay would appear on `/blog/`.
- **The analytics token is `""`.** No tracking runs, which is why you can't tell whether July had a reader.
- **Published posts get rewritten by agents.** The July post was agent-drafted and has had 41 commits since publication (renames, model catalogs).

I tested the fixes on a temporary copy of the site: it builds with zero posts once the July references are removed, and footnotes, author byline and a required excerpt all work. A post missing the excerpt marker now fails the build instead of shipping broken.

**Changes I'm suggesting to what you asked for:**
1. **Publish once, then share in order.** sase.sh is the only full-text home. Hacker News goes on day 0, LinkedIn and X/Bluesky the same day, Reddit on days 1–3, and an optional Medium import a week later. For HN, Reddit, LinkedIn and X, "mechanical" means copy you wrote ahead of time plus a checklist, not automation. Skip r/programming and r/opensource, which now restrict AI content.
2. **Delete the nine May drafts along with the July post.**
3. **Turn on analytics** by supplying the Cloudflare token.
4. **Freeze published essays.** Exempt them from the terminology tests and add a rule that agents don't rewrite them.
5. **Use GitHub Discussions polls** instead of `type:poll` issues.
6. **Drop the essay from the PDF handbook.**
7. **Prepare the GitHub repo**, since HN readers will click through: it has no topics and no custom preview image.

**Recommended setup:**
- **One prep epic run by agents, in four phases:** retire the old posts and remove the slug couplings, enable the blog features, write a deterministic importer with `just blog-preview`, `blog-publish` and `blog-verify-live`, then a test run on your real `sase_blog_contents.md`.
- **The vault note stays the only prose source.** The importer copies it into the repo with no model involved, so the published text matches what you wrote. It fails on any leftover TODO, wikilink or pseudo-footnote.
- **Previews are built in a temp directory and never written to the repo.** The repo is public and agent commits land automatically, so a draft written into `docs/` could go live.
- **Your time:** about 45 minutes for prep (reviewing the plan, supplying the token, a 15-minute cleanup of the note's syntax) and about 45 minutes of steps on publish day.

Open decisions for you:
- **Slug:** I suggest `why-i-built-sase`; it's only needed before the first publish.
- **May drafts:** delete them with the July post, or keep them as drafts.
- **Medium mirror** a week after launch: yes or no.
- **On-site comments:** I'd skip them for the first post.

I left out the pipeline diagram because it still didn't fit the PDF page after two revisions; the runbook in the report covers the same steps. I also accidentally overwrote one older scratch file, `/tmp/blogfig/figure.mmd`, in a temp directory I didn't create; it may have belonged to another agent.
