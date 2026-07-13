This document is explicitly a hypothesis, not a confirmed data model. Its value
is a well-reasoned first interpretation with an honest confidence level.

Hypothesis:
- State the business object (or sub-object) these interfaces appear to move, and
  in which directions. One clear paragraph. Label it [ASSUMPTION].

Confidence And Reasoning:
- Give an overall confidence (HIGH/MEDIUM/LOW) and justify it. Be explicit about
  what the confidence rests on. If the payload is opaque (no field-level evidence),
  confidence cannot be HIGH — say why.

Supporting Evidence:
- The [FACT]s that support the hypothesis, each with a source reference: endpoint
  names, queue names, folder names, success markers, related objects that travel
  together. Naming and routing are evidence; label them as such.

Alternative Interpretations:
- Plausible alternative readings and what would distinguish them. Do not force a
  single answer where the evidence is thin.

What Would Raise Confidence:
- The specific artefacts that would move this to HIGH (typically: one sample
  message per type, confirmation of the target object in Maximo/the target system).

Validation Questions:
- Direct questions for business/architecture to confirm or correct the hypothesis
  and settle the object's scope boundary.
