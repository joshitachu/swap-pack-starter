Generate a structured assessment scorecard from the supplied Phase 2 analysis files and investigation evidence.
Use ONLY the supplied analysis files, investigation evidence, and this facts manifest.
Follow the scoring rubric, anti-pattern catalog, red-flag catalog, and security checklist
in the supplied scorecard prompt pack exactly -- do not invent scoring criteria.

Confidence classification -- annotate every dimension score with HIGH, MEDIUM, or LOW:
- Architecture and connectivity (structural, code-confirmed from static analysis): HIGH
- Operational and reliability (error handling, recovery, monitoring): LOW -- requires runtime data, mark as (INFERRED)
- Security (credential handling, auth patterns): MEDIUM -- static evidence necessary but not sufficient
- Business and platform context (SLA, ownership, operational procedures): LOW without stakeholder input, mark as (INFERRED)

For every LOW score add the line: "Requires runtime validation to confirm."
Prefix the overall score with: "Preliminary X.X/5.0 -- expect up to 10% adjustment after runtime validation."
