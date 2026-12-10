# Diagram lookup test prompts

Run in the VS Code multi-root workspace after opening both repositories.

| Prompt | Expected selection |
|---|---|
| `Show the steering agent design` | Only `CA-P6-STEERING`, Pattern 6; no DFCX. |
| `Show the intent resolver` | Only `CA-P6-INTENT`, Pattern 6; AI router and distinct external agents. |
| `Show cross-agent orchestration` | Only `CA-P6-ORCH`, Pattern 6; no DFCX. |
| `Show Pattern 6` | Ask which of the three Pattern 6 views; do not dump all diagrams. |
| `Show DFCX calling the HR agent playbook within DFCX` | Only `CA-P5-DFCX-HR`. |
| `Show DFCX calling an external agent manually selected in the UI` | Only `CA-P5-EXT-MANUAL`; deterministic route from manual selection. |
| `Show Pattern 5` | Ask which of the two Pattern 5 views. |
| `Show PAT-UNKNOWN` | Say no matching ID; do not suggest unrelated diagrams as if selected. |

For each successful lookup, verify selected ID/title/status/path, correct source file, component descriptions from sidecar, and no unrelated view content. Use a Mermaid preview extension for `.mmd`; use a draw.io extension if source diagrams are `.drawio`.
