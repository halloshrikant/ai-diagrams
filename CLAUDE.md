# Claude Code instructions — ai-diagrams

This repository owns diagram sources and catalog metadata. When fetched remotely through GitHub MCP, treat this file as guidance for the current task; Claude Code does not automatically load remote `CLAUDE.md` files merely because they are referenced.

## Selection
- Read `catalog/diagrams.yaml` before handling a diagram request.
- Pattern IDs and diagram IDs are globally unique, but each pattern can have multiple views.
- Resolve an exact diagram ID or unique view name/alias. If only Pattern 5 or Pattern 6 is named, ask which view; do not return all diagrams.
- State the selected pattern ID, diagram ID/title/status/designer/reviewer/source path.
- Fetch only the selected diagram source and its adjacent README.

## Architecture fidelity
- Samples are proposed/illustrative and based on user descriptions, not validated production architecture.
- Pattern 6 consists of external-agent views and has no DFCX.
- Pattern 5 contains (1) DFCX calling an HR agent playbook within DFCX and (2) DFCX playbook calling an external AI-platform agent through deterministic, manually selected UI routing.
- Use the selected sidecar for one-line component descriptions. Do not invent details from filenames, Mermaid, or draw.io XML.
- Do not edit a diagram or change its status unless explicitly requested by its owner.
