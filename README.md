# Nexus Main Pack

This directory is the living, editable representation of the documentation behavior used by the Nexus legacy custom harness.

It is intended to be the foundation pack that users copy when they want to create a specialized Swap Pack. The platform still owns scanning, evidence extraction, validation, orchestration, retries, and publication. This pack exposes the editable prompt and document contract.

## Runtime layout

- `plugin.yaml` declares the phases and standard document set.
- `prompts/templates/` contains full replacements for the built-in prompt templates.
- `prompts/phase2.md`, `prompts/scorecard.md`, and `prompts/phase3.md` mirror the built-in phase preambles.
- `prompts/docs/` contains the document-specific instructions used for each standard output.
- `prompts/extensions/platforms/` is the optional additive namespace for customer-specific platform guidance.
- `reference/immutable-platform-analysis/` contains readable copies of the Nexus-owned platform section guides. They are not runtime override slots.
- `reference/` also preserves scoring material, reference documents, the source catalog, and living-document patch prompts that contribute to legacy generation but are not direct pack overrides.
- `.codex/skills/tune-swap-pack/` and `.claude/commands/tune-pack.md` are optional authoring helpers; Nexus treats them as inert text when the pack is uploaded.

## Generation order

1. Phase 1 investigation renders `prompts/templates/phase1_extraction.md` by default. Scanner evidence is substituted directly into `${CONTENT}`.
2. Phase 2 always installs the Nexus platform analysis guide as immutable system policy, then renders `prompts/templates/phase2_claims.md` for each bounded evidence task. The older `phase2_analysis.md` remains included for bounded and compatibility paths.
3. Phase 2.6 optionally renders `prompts/templates/scorecard.md`. The Nexus default currently skips the LLM scorecard and writes a deterministic omitted-scorecard marker.
4. Phase 2.8 and the evidence-quality gate are deterministic and make no model calls.
5. Phase 3 renders `prompts/templates/phase3_doc.md` once per standard document. The optional `10_UNIT_REFERENCE` prompt is included but not declared because per-unit dossiers are disabled by default.
6. Phase 3.7 renders `prompts/templates/phase37_business_topology.md` and requests grounded JSON.
7. Phase 4 validates and publishes without a model call.

See `SOURCE_MAP.md` for the exact source-to-runtime mapping and override behavior.

## Customizing

Start with the smallest relevant edit:

- Change `prompts/docs/<DOC_NAME>.md` to tune one output.
- Change `prompts/phase3.md` to tune writing across every document.
- Change `prompts/templates/phase2_claims.md` to change the active Phase 2 JSON claim contract.
- Add `prompts/extensions/platforms/<platform>.md` for extra analysis guidance. It is additive only; Nexus ignores conflicts with its platform policy.
- Change `plugin.yaml` to change the document set or whether a phase runs.

Do not create `prompts/phase2_platform_sections/`. Nexus rejects that legacy
replacement path because plugins cannot redefine Talend, Workato, Lobster, or
generic platform semantics.

Preserve factual grounding. Prompts must never ask the model to invent systems, fields, routes, credentials, schedules, owners, SLAs, or runtime behavior.

## Packaging

Zip the repository contents so that `plugin.yaml` is at the ZIP root. Do not wrap the repository in an additional parent directory.

## Versioning

Increment `version` in `plugin.yaml` whenever runtime behavior changes.
