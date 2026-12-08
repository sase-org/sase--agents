- **AGENTS:**
  - [bbugyi200.athena.research.69.image](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.69.image/README.md)

%id(image, clan=research.69) %m:gpt-6-astra %wait:research.69.final %q(1.5x, w=0.25)
#gh:gh_sase-org__sase #fork:research.69.final #research/image

The lead researcher's registered report:

{% for a in wait.artifacts if a.kind == "markdown" and a.label and a.label.startswith("research:") %}

- wait_name={{ a.wait_name }} label={{ a.label }} source_path={{ a.source_path }}
  path={{ a.path }} ref={{ a.ref }} {% endfor %}

#research/diagrams
