- **AGENTS:**
  - [bbugyi200.athena.research.sase-255.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.sase-255.plan.md)
- **ARTIFACTS:**
  - [stats_project_confirmed_counts.md](https://github.com/sase-org/sase--plans/blob/593a7b5b0fac19125ad510143eae4361201d2d4e/202612/stats_project_confirmed_counts.md)

%model:@medium #gh:gh_sase-org__sase [@plan:202612/stats_project_confirmed_counts.md][1]

The above plan has been reviewed and approved. Implement it now.

%macros_enabled:false Reviewer decisions for this plan (final · reviewer via ACE):

- network_default = always (planner default: always). Implement the "network_default =
  always" branch; ignore "network_default = opt_in". Context: "Should a plain
  `sase stats project` contact every repo's origin on each run, including runs by
  agents?".
- tui_check = no (planner default: no). Implement the "tui_check = no" branch; ignore
  "tui_check = yes". Context: "Should the TUI Projects tab also check origin in the
  background when it opens?".
- disabled_projects = check_all (planner default: check_all). Implement the
  "disabled_projects = check_all" branch; ignore "disabled_projects = shown_only".
  Context: "Should the check cover disabled projects that have a clone, even when the
  report hides them?".
- no_origin = plain (planner default: plain). Implement the "no_origin = plain" branch;
  ignore "no_origin = marked". Context: "How should a repo with no `origin` remote be
  counted?".
- markdown_closing = yes (planner default: yes). Implement the "markdown_closing = yes"
  branch; ignore "markdown_closing = no". Context: "Should Markdown output repeat the
  status and runtime lines?". Implement only the branches selected above.
  %macros_enabled:true

[1]:
  https://github.com/sase-org/sase--plans/blob/593a7b5b0fac19125ad510143eae4361201d2d4e/202612/stats_project_confirmed_counts.md
