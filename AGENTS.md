# Agent instructions — ai-diagrams

This repository owns diagram sources and catalog metadata. Read `catalog/diagrams.yaml` before handling a diagram request.

## Selection
- Pattern IDs (`PAT-005`, `PAT-006`) and diagram IDs are unique. A pattern can contain multiple views.
- Resolve exact diagram ID first; otherwise match a unique view title or alias.
- If the user asks only for Pattern 5 or Pattern 6, ask which view and show only the brief view-name choices. Never return every full diagram when a single view is requested.
- State selected pattern ID/name, diagram ID/title/status/designer/reviewer/file before explanation.
- Read only the selected source and its adjacent `README.md`.

## Accuracy
- Current sample files are illustrative, proposed, and based on user-provided descriptions. Do not present them as approved CA architecture.
- Do not introduce DFCX in Pattern 6. Pattern 6 represents distinct external agents on an AI platform, with steering/intent resolution/orchestration views.
- Pattern 5 view 1 is DFCX calling the HR agent playbook within DFCX. Pattern 5 view 2 is a DFCX agent playbook calling an external AI-platform agent with deterministic routing by manual UI agent selection.
- Component one-liners must come from the sidecar. Do not infer technical details from names or Mermaid/XML.
- Do not edit diagram sources or change status unless explicitly requested by the owner.
