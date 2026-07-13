Deep technical reference behind the filled template. Exhaustive and verbatim,
grouped per interface. Source references `(job_file, component)` throughout.

tRunJob Call Graph:
- Per interface, the invocation tree as an indented list: the entry-point job and
  every tRunJob child (and their children), with versions.

Per-Job Component Breakdown:
- For EACH job in scope, a subsection: job name, version, type (DI job / ESB
  route), component count. Then every component in execution order (follow the
  connection wiring) with its type, unique name, connection reference, and its
  meaningful parameters verbatim (SQL, endpoints, file paths, conditions,
  expressions, write modes). Follow each job with a connections table
  (From | Connector | To) so the flow is traceable.

SQL Inventory:
- One table across all jobs: Job | Component | Parameter | SQL (verbatim). Include
  every query; do not summarise.

Mapping And Transformation Inventory:
- Every tMap/mapper: inputs, outputs, and each column -> expression entry verbatim.
  State plainly where a job has no mapper.

OTAP Context Variables:
- Per referenced context group, a table: Variable | Type | Default | DEV | TST |
  ACC | PROD. Credentials shown as redaction markers (redacted / enc:), never in
  clear. Flag per-environment inconsistencies.

Note: this appendix is generated from the same scanner evidence as the template;
where the evidence bundle is bounded, state what was not fully enumerated rather
than implying completeness.
