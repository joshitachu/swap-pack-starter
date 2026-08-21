SPECIFIC REQUIREMENTS:
- This is a compact per-unit reference dossier (target roughly 80 tight lines).
- Copy the PROTECTED SCANNER FACTS table from the evidence bundle verbatim into
  the "Protected Scanner Facts" section as a two-column table (fact | value).
  Never recompute, round, or restate these values differently.
- "Component Inventory and Implemented Behavior": one line per component with
  its decisive behavior; quote verbatim code/tMap/SQL for the components that
  implement logic, in fenced code blocks. Include the connection flow as a
  single arrow chain from the COMPONENT CONNECTIONS table.
- "Context Variables": per-environment table with provenance exactly as given
  in the evidence bundle (job-embedded vs shared group, DIVERGES flags).
  Reproduce redaction markers as-is; never reconstruct redacted values.
- "Evidence Discrepancies": list places where evidence sources disagree
  (documented config vs code wiring, embedded vs shared context). If none,
  state that no discrepancy was observed in the frozen scan.
- "Runtime Unknowns": state explicitly what static evidence cannot prove
  (schedules, volumes, success rates). Static evidence is not runtime proof.
