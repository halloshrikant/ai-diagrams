# CA-P6-ORCH — Pattern 6: Cross-agent orchestration

- Pattern ID: PAT-006
- Status: proposed (illustrative sample)
- Designer: Alex Morgan (dummy)
- Reviewer: Jordan Lee (dummy)
- Source file: cross-agent-orchestration.mmd
- Last reviewed: Not reviewed

## Purpose
Illustrates an external orchestrator coordinating multiple distinct external agents for a request; no DFCX component is part of this view.

## Components
| Exact label | One-line description |
|---|---|
| User | Submits a request to the external agent platform. |
| Cross-agent orchestrator | Coordinates work across distinct external agents. |
| HR agent (external) | External HR specialist; illustrative. |
| Legal agent (external) | External Legal specialist; illustrative. |
| Location Strategy agent (external) | External Location Strategy specialist; illustrative. |
| Response composer | Combines agent outputs into a response; illustrative. |
| User response | Returns the composed result to the user. |

## Flow
The orchestrator delegates to one or more distinct external agents and returns a composed response. The precise sequencing and parallelism are not specified.

## Notes and open questions
No DFCX shown. Verify whether agents run sequentially or in parallel, how conflicts are handled, and what context is shared.
