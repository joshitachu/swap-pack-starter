Risk Summary:
- One paragraph: the overall risk posture and the two or three findings that most
  affect a rationalisation decision.

Risk Register:
- Table: ID | Severity (HIGH/MEDIUM/LOW) | Type (security/reliability/config/tech-debt)
  | Finding | Interface(s) | Source reference. Prefer concrete, reproducible
  findings over generic statements. Every row must be a [FACT] traceable to
  source (or an [ASSUMPTION] clearly labelled with reasoning).

Security Findings:
- Detail the security items: credential storage (cleartext vs encrypted, per
  environment), authentication strength, injection exposure (SQL built by string
  concatenation with request-derived input — quote it), secret sprawl, and any
  shared-across-environments secret. Give remediation direction (e.g. move to a
  secret store); do not give legal/compliance rulings.

Reliability And Error Handling:
- What happens on failure per interface: is there error handling, retry,
  dead-letter, alerting? Call out silent-failure behaviour (e.g. caller receives
  success while delivery failed) and files left in intermediate folders.

Technical Debt:
- Dead code, superseded designs still present, copy-paste artefacts, hardcoded/
  stale paths, documentation drift (implementation not matching the interface
  catalogue). Low individual severity but relevant to maintainability.

Evidence Register:
- Table: Topic | Interface | Source (file, component) | Confidence.
