# Chat History - ace-run (1n4--plan)

- **TIMESTAMP:** 2026-12-15 13:50:26 EST
- **MODEL:** claude/opus
- **AGENT:** 1n4--plan

**Plan:** /home/bryan/.sase/plans/202612/seed_bead_pages_at_birth.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/seed_bead_pages_at_birth.md`

> # Publish bead pages when a bead is born, not only on tagged code commits
> ## Problem
> The epic clan summary in the TUI shows
> `Page: https://github.com/<org>/<project>--beads/blob/main/pages/<root>/README.md` for
> an epic as soon as the epic exists, and GitHub returns 404 (observed for `bob-cli-z1`).
> The same dead link shows up in `sase bead show` / `sase bead pages url`, plan-header
> `BEAD` bullets, agent pages, and `@bead:` refs.
> ### Root cause
> - Page addresses are lexical (`src/sase/bead_pages/paths.py`). Every link surface
>   derives the URL from the bead ID. The TUI path goes

*See full plan file for details.*

## Prompt

#gh:gh_sase-org__sase Is this something we can/should fix? If so, use your /sase_plan skill to plan the appropriate changes. See the ^fix-missing-beads-pages task in the ~/bob/sase.md file for context. %m:@xlarge

## Response

Still digging: the TUI's epic "Page:" link points at a GitHub path that 404s. I'm tracing how the URL gets built and how bead pages are published to the `--beads` sidecar repo.

The gap is wider than one epic: most bob-cli bead lineages have no published page. I'm quantifying that now, then I'll check how sase's own sidecar compares.

Root cause is clear. Now finding a cheap, shared place to seed pages when beads are born; there are several bead-store commit paths.

Research is done. Next I'll write the plan with the `/sase_plan` skill.

The plan is written and validation flagged 7 errors. I'm fixing them now.

Yes, this is worth fixing. The missing bob-cli-z1 page is one case of a gap across all projects, not a one-off glitch. I've written a plan (tale, medium size) and proposed it; it's waiting for your approval.

**Why the link 404s:** bead pages are only written when a code commit carries a `SASE_BEAD=` footer, or when someone runs `sase bead pages refresh --write` by hand. But the TUI "Page:" link, `sase bead show`, plan headers and `@bead:` refs build the URL from the bead ID alone. They show it as soon as the bead exists. Approving the plan created bob-cli-z1 in a commit that only touched `config.json` and `events/`, so the epic has no page until its first phase lands a tagged commit. Beads that never get a tagged commit, which is most filed tasks, never get a page at all:

| Sidecar | Lineages with no page |
|---|---|
| `sase--beads` | 1,602 of 2,540 |
| `bob-cli--beads` | 855 of 1,252 |

**Why we can't just render on every bead change:** a dry-run refresh of one 10-bead epic took 40–50 s.
- About 35 s goes to scanning the whole store for each page's linked agents and commits.
- About 1.1 s per page goes to working out link URLs for all ~13k references in the store, when the page only shows its own few. That makes a full refresh grow with the square of the store size, so a backfill on today's code would take hours.

**The plan:**
1. **Fix the per-page cost:** only work out URLs for the links each page actually shows, with byte-identical output.
2. **Create a basic page when a bead is born:** when beads are created (epic approval, `sase bead create`, the external-issue mirror, and similar), write a page for any new bead in the same commit. These skip the expensive store scan, never overwrite an existing page, and never make the bead change fail. Today's full re-render on tagged commits and `refresh` still replaces them with the complete page.
3. **Docs:** update `docs/reference/work-units/bead-pages.md`.
4. **Backfill (one decision for you, default `everywhere`):** the coding agent refreshes sase's beads sidecar using its own build with the fix, then asks for your approval to run the same refresh for bob-cli and each other project with a beads sidecar. The other choices are sase only, or skip.

Pages for tasks that are closed or noted without a tagged commit will still show stale status. Fixing that needs the store scan to be scoped to one lineage, so the plan lists it as a follow-up rather than part of this change.
