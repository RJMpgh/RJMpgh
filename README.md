# RJ Marler

Independent researcher and founder. I build black-box methods for auditing
how AI systems behave, using only their outputs: no weights, no activations,
no privileged access.

## Vector Tongue: Model Change Assurance

**Know what your AI changed before your users do.**

[Vector Tongue](https://github.com/RJMpgh/vector-tongue) answers four
questions every time a model, provider, prompt, or policy changes:

1. What changed?
2. Where did it change?
3. Does it matter?
4. Can I ship?

It compares observable model behavior in a fixed external embedding space,
tests whether the behavioral mapping between two systems generalizes to
held-out prompts against declared baselines and negative controls, grades
the evidence, and returns an explicit release-gate verdict with a
machine-readable audit record.

**Why now:** from December 2, 2027, the EU AI Act's high-risk obligations
apply to AI that recruits, screens, ranks, and evaluates people, and they
require exactly this kind of dated, reproducible evidence that a system
still behaves as documented after the model underneath it changes. New
York City's Local Law 144 has required annual bias audits of automated
employment decision tools since 2023. The full timeline and sources are in
[WHY 2027](https://github.com/RJMpgh/vector-tongue/blob/main/docs/WHY_2027.md).

**Founding pilot:** a Model Migration Audit on your own model change:
current vs candidate comparison, behavioral regression and high-risk prompt
map, evidence-graded release gate, executive report. $1,500 for each of the
first three pilots. Details in
[FOUNDING_PILOT.md](https://github.com/RJMpgh/vector-tongue/blob/main/docs/FOUNDING_PILOT.md).

## Method: Output-Only Analysis

My working rule: test model behavior from prompts, outputs, and permitted
metadata only, and never promote an interpretation to an observation.
Claims live on an explicit ladder, and anything not measured is labeled
not measured. Vector Tongue's own claims and limitations are public:
[CLAIMS_AND_LIMITATIONS.md](https://github.com/RJMpgh/vector-tongue/blob/main/docs/CLAIMS_AND_LIMITATIONS.md).

## Also here

- [synthetic-interoception-lab](https://github.com/RJMpgh/synthetic-interoception-lab):
  experimental work translating hardware telemetry into affect-like control
  states and measurable AI behavioral adaptations.

## Provenance

Vector Tongue was publicly disclosed on **August 5, 2025** to establish
dated authorship and prior art. The original disclosure, the predictive
drift formulation, and the priority record are preserved in the repo:
[ORIGINAL_DISCLOSURE.md](https://github.com/RJMpgh/vector-tongue/blob/main/docs/ORIGINAL_DISCLOSURE.md)
and
[PRIORITY_AND_PROVENANCE.md](https://github.com/RJMpgh/vector-tongue/blob/main/docs/PRIORITY_AND_PROVENANCE.md).
Attribution required. Contact before commercial use.

## Contact

rjmarler8@gmail.com. Collaboration, citations, and founding pilot
inquiries welcome.
