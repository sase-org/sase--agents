- **AGENTS:**
  - [bbugyi200.athena.split-stats-views](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.split-stats-views.md)

#gh:gh_sase-org__sase %model:@small %i(split-stats-views) #commit

Split tests/ace/tui/visual/_ace_config_center_statistics_views.py below the 1000-line
toobig limit to unblock Master Gate for sase 0.19.1 release qualification
(sase-1zz.6.4.2).

Context:

- On origin/master (ce16d622e314a08198f23c8659d254dc5c85a551, after sase-203 closed),
  tests/ace/tui/visual/_ace_config_center_statistics_views.py is 1138 lines (hard limit:
  1000 in just _lint-toobig), failing Master Gate 50479047322 lint job 155757072253.
- Its only importer in the repository is
  tests/ace/tui/visual/_ace_config_center_statistics_helpers.py.
- If the file is already <= 1000 lines on current origin/master when you start, make no
  edits and exit cleanly.

Requirements:

1. Split tests/ace/tui/visual/_ace_config_center_statistics_views.py into smaller
   sibling private helper module(s) under tests/ace/tui/visual/ (for example moving
   _variant_payload, _usage_window, and _populated_usage_stats into
   tests/ace/tui/visual/_ace_config_center_statistics_usage.py) so every resulting file
   is well below 700 lines (strictly below 1000).
2. Follow symvision rules: never import a leading-underscore name across modules. Give
   any helper imported across private modules a public (non-underscore) name inside its
   private _-prefixed module, and update
   tests/ace/tui/visual/_ace_config_center_statistics_helpers.py and
   tests/ace/tui/visual/_ace_config_center_statistics_views.py accordingly.
3. Preserve all behavior, test collection, and PNG visual snapshots unchanged (do not
   alter any PNG goldens).
4. Verify before finalizing:
   - just fix
   - just _lint-symvision
   - just _lint-mypy
   - just toobig (must exit 0 with zero violations)
   - targeted statistics visual check (just test-visual -- tests/ace/tui/visual/ -k
     statistics)
   - sase tool run check (must pass)
5. Finish through /sase_final with a clean commit decision (e.g. refactor(tests): split
   _ace_config_center_statistics_views below toobig limit). Do not run raw git commit.
