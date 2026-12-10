# CA-P5-EXT-MANUAL — Pattern 5: DFCX to manually selected external agent

- Pattern ID: PAT-005
- Status: proposed (illustrative sample)
- Designer: Alex Morgan (dummy)
- Reviewer: Jordan Lee (dummy)
- Source file: design.drawio
- Last reviewed: Not reviewed

## Purpose
Illustrates a DFCX agent playbook calling an agent on another AI platform after the user manually selects the target agent in the UI; the route is deterministic after selection.

## Components
| Exact label | One-line description |
|---|---|
| User | Selects the target agent in the UI and submits a request. |
| Agent selection UI | Presents available external agents for manual selection. |
| DFCX agent playbook | Receives the user request and selected agent, then initiates the external call. |
| External AI platform | Hosts the selected external agent; platform identity is unspecified. |
| Selected external agent | Receives the request through the deterministic route chosen by the user. |
| User response | Presents the returned result. |

## Flow
1. User selects an agent in the UI.
2. The DFCX playbook uses that selection to route to the matching external agent.
3. The external agent returns a result through the integration path.
4. The result is shown to the user.

## Notes and open questions
Illustrative only. Do not infer platform, protocol, authentication, agent catalog, or failure behavior. Confirm these with the architect.
