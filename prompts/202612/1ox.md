- **AGENTS:**
  - [bbugyi200.athena.1ox](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1ox.md)
- **ARTIFACTS:**
  - [carbon_xlarge_fallback.md](https://github.com/sase-org/sase--plans/blob/4ff640539c68638858a09bf07a06e4d6cb836403/202612/carbon_xlarge_fallback.md)

%model:@medium #gh:gh_sase-org__sase [@plan:202612/carbon_xlarge_fallback.md][1]

The above plan has been reviewed and approved. Implement it now.

%macros_enabled:false Reviewer decisions for this plan (final · reviewer via ACE):

- xlarge_shape = chain (planner default: pool). Implement the "xlarge_shape = chain"
  branch; ignore "xlarge_shape = pool", "xlarge_shape = carbon_first". Context: "Which
  @xlarge shape should make Gemini 4 Carbon its fallback?". Implement only the branches
  selected above. %macros_enabled:true

[1]:
  https://github.com/sase-org/sase--plans/blob/4ff640539c68638858a09bf07a06e4d6cb836403/202612/carbon_xlarge_fallback.md
