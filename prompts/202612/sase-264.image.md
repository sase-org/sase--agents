- **AGENTS:**
  - [bbugyi200.athena.sase-264.image](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-264.image/README.md)

#gh:gh_sase-org__sase %id(image, clan=sase-264) %m:codex/gpt-6.3-astra
%wait:sase-264.final %q(1.5x, w=0.25) #fork:sase-264.final #research/image

The lead researcher's registered report:

{% for a in wait.artifacts if a.kind == "markdown" and a.label and a.label.startswith("research:") %}

- wait_name={{ a.wait_name }} label={{ a.label }} source_path={{ a.source_path }}
  path={{ a.path }} ref={{ a.ref }} {% endfor %}

#research/diagrams
