- **AGENTS:**
  - [bbugyi200.athena.sase-287](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-287.md)
- **ARTIFACTS:**
  - [telegram_model_effort_titles.md](https://github.com/sase-org/sase--plans/blob/2738e98834b1df5f5aba9a77a1e74d3f70cc21d1/202612/telegram_model_effort_titles.md)

%queue(capacity=5) %model:@medium #gh:gh_sase-org__sase
[@plan:202612/telegram_model_effort_titles.md][1]

The above plan has been reviewed and approved. Implement it now.

%macros_enabled:false Reviewer decisions for this plan (final · reviewer via ACE):

- hide_body_line = no (planner default: no). Implement the "hide_body_line = no" branch;
  ignore "hide_body_line = yes". Context: "Should Telegram drop the first body line that
  repeats the title with the old CLAUDE(opus) label?".
- failed_title = yes (planner default: yes). Implement the "failed_title = yes" branch;
  ignore "failed_title = no". Context: "Should a failed agent's title say Failed instead
  of Complete?".
- match_lists = yes (planner default: yes). Implement the "match_lists = yes" branch;
  ignore "match_lists = no". Context: "Should /list and /show also write opus@high
  instead of opus @ high?". Implement only the branches selected above.
  %macros_enabled:true

[1]:
  https://github.com/sase-org/sase--plans/blob/2738e98834b1df5f5aba9a77a1e74d3f70cc21d1/202612/telegram_model_effort_titles.md
