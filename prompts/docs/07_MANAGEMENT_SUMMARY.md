Write for senior technical and business stakeholders. Concise, no marketing
language. This is the one document a manager reads on its own, so it must stand
alone while staying consistent with the detailed documents.

Overview:
- Two or three sentences: what was analysed, the interfaces in scope, and the
  method (static analysis of the Talend export, no runtime observation).

Key Insights:
- The handful of findings that matter for a rationalisation decision, in plain
  language: how each interface really works (delivery mechanism, direction),
  notable asymmetries between interfaces, and whether business logic lives in the
  integration or in the connected systems. Keep each insight traceable in spirit
  to the detailed docs.

Risks Worth Attention:
- The HIGH-severity risks summarised for a non-specialist, with impact stated
  plainly (e.g. "PROD configured to send to a test system"). Point to
  05_RISKS_AND_TECH_DEBT for detail. Do not give legal/compliance rulings;
  recommend validation with the relevant experts.

Confidence And Limitations:
- State what the documentation is based on (scanned code, no runtime observation),
  the confidence level overall, and the known limits (runtime metrics need
  TMC/AIS input; field-level mapping needs sample messages). Frame limits as
  bounded and closable, not as failures.

Recommended Next Actions:
- A short ordered list: the validation session, the sample-message request, the
  security remediations that stand regardless of platform choice, and the value/
  ownership decision the business must make. Reinforce that this is discovery for
  rationalisation, not a one-to-one rebuild mandate.
