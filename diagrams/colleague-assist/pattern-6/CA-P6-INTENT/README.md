# CA-P6-INTENT — Pattern 6: Intent resolver

- Pattern ID: PAT-006
- Status: proposed (illustrative sample)
- Designer: Alex Morgan (dummy)
- Reviewer: Jordan Lee (dummy)
- Source file: intent-resolver.mmd
- Last reviewed: Not reviewed

## Purpose
Illustrates an AI router identifying request intent and directing it to a distinct external domain agent; no DFCX component is part of this view.

## Components
| Exact label | One-line description |
|---|---|
| User | Submits a natural-language request. |
| AI intent resolver/router | Identifies the intent and chooses a destination agent. |
| HR agent (external) | Distinct external agent for HR intent. |
| Legal agent (external) | Distinct external agent for Legal intent; illustrative. |
| Location Strategy agent (external) | Distinct external agent for Location Strategy intent; illustrative. |
| Clarification path | Requests more information when intent cannot be resolved; illustrative. |
| Response | Returns the selected agent's result. |

## Flow
The AI router identifies intent, routes to a distinct external agent, and returns its response; unresolved intent follows a clarification path.

## Notes and open questions
No DFCX shown. Routing confidence, fallback policy, model, platform, and data handling are not specified.
