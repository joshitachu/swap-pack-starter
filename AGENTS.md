# AGENTS.md - Nexus Main Pack

This directory is the canonical editable foundation for Nexus legacy documentation generation.

## Rules

- Keep `plugin.yaml` valid and uploadable.
- Preserve evidence grounding and explicit uncertainty.
- Never add customer source, credentials, secrets, tokens, private URLs, or generated customer documents.
- Treat `prompts/templates/` as full low-level prompt replacements.
- Treat `prompts/docs/` as document-specific instructions.
- Treat Nexus platform analysis as immutable. Never create `prompts/phase2_platform_sections/`; use `prompts/extensions/platforms/<platform>.md` only for additive guidance.
- Keep `reference/` synchronized with the corresponding Nexus source when updating the baseline.
- Increment the manifest version when runtime prompt behavior changes.

## Validation

Before publishing:

1. Parse `plugin.yaml` with the Nexus `PluginPackManifest` schema.
2. Verify every declared document has a matching prompt in `prompts/docs/`.
3. Verify every `${SLOT}` in copied templates is supplied by the Nexus renderer.
4. Review the Git diff for customer data or secrets.
