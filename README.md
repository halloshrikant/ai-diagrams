# Colleague Assist architecture diagrams

Architect-owned design sources, metadata, and catalog for Colleague Assist. Sample files are proposed/illustrative, not approved production architecture.

- `CLAUDE.md`: Claude Code source-specific selection and fidelity guidance. The user-facing workspace instructs Claude to fetch it through GitHub MCP; remote files are not automatically loaded.
- `catalog/diagrams.yaml`: pattern/view IDs, titles, status, owners, paths, and aliases.
- `specs/diagram-record.md`: fixed sidecar format.
- `diagrams/colleague-assist/`: sample Mermaid/draw.io sources.

Use an exact view ID/name when possible. Pattern 5 and Pattern 6 contain multiple views, so a pattern-only request requires clarification.
