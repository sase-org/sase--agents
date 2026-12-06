- **AGENTS:**
  - [bbugyi200.athena.1kk](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1kk.md)
- **ARTIFACTS:**
  - [apollo_pdf_viewer.md](https://github.com/sase-org/sase--plans/blob/3cd9b17cff7fe880549e1382cca32ad083f145c4/202612/apollo_pdf_viewer.md)

%model:@medium #gh:gh_sase-org__sase [@plan:202612/apollo_pdf_viewer.md][1]

The above plan has been reviewed and approved. Implement it now.

%macros_enabled:false Reviewer decisions for this plan (final · reviewer via ACE):

- pane_failure_ux = hold (planner default: hold). Implement the "pane_failure_ux = hold"
  branch; ignore "pane_failure_ux = toast". Context: "When the viewer fails inside its
  tmux pane, should the pane stay open showing the error until a key is pressed?".
  Implement only the branches selected above. %macros_enabled:true

[1]:
  https://github.com/sase-org/sase--plans/blob/3cd9b17cff7fe880549e1382cca32ad083f145c4/202612/apollo_pdf_viewer.md
