# CA Architecture Diagrams

Architect-owned design sources and catalog for Colleague Assist. This repository includes **illustrative samples** based on the user's descriptions to validate the lookup workflow; they are not approved or verified production designs.

- `catalog/diagrams.yaml`: patterns, diagrams, owners/status, aliases, and exact file paths.
- `AGENTS.md`: exact selection and source integrity rules.
- `specs/diagram-record.md`: fixed sidecar format.
- `diagrams/colleague-assist/`: sample Mermaid and draw.io sources.

## Pattern index

- `PAT-006` — three distinct external-agent design views: steering agent, intent resolver, cross-agent orchestration. No DFCX is shown in Pattern 6.
- `PAT-005` — two DFCX agent-playbook views: DFCX calling an HR playbook within DFCX; DFCX calling an external AI-platform agent through deterministic, manually selected UI routing.

Use a diagram ID or unique view name to select one view. A pattern-only request is ambiguous because both patterns have multiple diagrams.
