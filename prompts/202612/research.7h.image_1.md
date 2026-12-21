- **AGENTS:**
  - [bbugyi200.athena.research.7h.image](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.7h.image/README.md)

%id(image, clan=research.7h) %m:codex/gpt-6.3-astra %wait:research.7h.final %q(1.5x,
w=0.25) #gh:gh_sase-org__sase #fork:research.7h.final #research/image

The lead researcher's registered report:

{% for a in wait.artifacts if a.kind == "markdown" and a.label and a.label.startswith("research:") %}

- wait_name={{ a.wait_name }} label={{ a.label }} source_path={{ a.source_path }}
  path={{ a.path }} ref={{ a.ref }} {% endfor %}

#research/diagrams
