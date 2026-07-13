Dependency Summary:
- One paragraph: the systems and infrastructure these interfaces depend on, and
  which are shared across interfaces.

External Systems:
- Table: system | role (source/target/lookup/log) | how reached (component type)
  | interface(s) using it | source reference. [FACT] each row.

Databases:
- Per database connection: type, host/database (redacted where sensitive), driver,
  port, and the tables/operations used. Quote representative SQL verbatim.
  Note connection-mode (repository vs built-in) and SSL settings if evidenced.

File Shares:
- Every file path used (context variable + resolved per-environment value),
  its role (inbound/outbound/temp/processed/failed), and format/encoding.
  UNC paths and local paths both listed.

APIs And Endpoints:
- Inbound REST endpoints (base path, operations, verbs) and outbound HTTP/REST
  calls (URL as built from context vars, method, headers). Keep URL structure;
  do not invent paths.

Authentication And Secrets:
- Per interface and per leg (inbound/outbound): auth mechanism and the credential
  variable/table involved. List every secret found with its storage state
  (encrypted `enc:` / cleartext / redacted). A cleartext secret is a finding —
  cross-reference it into 05_RISKS_AND_TECH_DEBT.

Environment Configuration (OTAP):
- Table of context variables that differ across Default/DEV/TST/ACC/PROD, with
  values (credentials by name only). Explicitly flag any per-environment
  inconsistency (e.g. a PROD value pointing at a test host) as [FACT] + a risk
  cross-reference.

Evidence Register:
- Table: Topic | Interface | Source (file, component/variable) | Confidence.
