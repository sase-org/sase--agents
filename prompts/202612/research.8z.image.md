- **AGENTS:**
  - [bbugyi200.apollo.research.8z.image](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.research.8z.image/README.md)

%id(image, clan=research.8z) %m:gpt-6-astra %wait:research.8z.final %q(1.5x, w=0.25)
#gh:gh_sase-org__sase #fork:research.8z.final #research/image

The lead researcher's registered report:

{% for a in wait.artifacts if a.kind == "markdown" and a.label and a.label.startswith("research:") %}

- wait_name={{ a.wait_name }} label={{ a.label }} source_path={{ a.source_path }}
  path={{ a.path }} ref={{ a.ref }} {% endfor %}

#research/diagrams
