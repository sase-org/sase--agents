- **AGENTS:**
  - [bbugyi200.athena.research.sase-25r.image](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.sase-25r.image/README.md)

#gh:gh_sase-org__sase %id(image, clan=research.sase-25r) %m:codex/gpt-6.3-astra
%wait:research.sase-25r.final %q(1.5x, w=0.25) #fork:research.sase-25r.final
#research/image

The lead researcher's registered report:

{% for a in wait.artifacts if a.kind == "markdown" and a.label and a.label.startswith("research:") %}

- wait_name={{ a.wait_name }} label={{ a.label }} source_path={{ a.source_path }}
  path={{ a.path }} ref={{ a.ref }} {% endfor %}

#research/diagrams
