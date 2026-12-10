# CA-P6-STEERING — Pattern 6: Steering agent design

- Pattern ID: PAT-006
- Status: proposed (illustrative sample)
- Designer: Alex Morgan (dummy)
- Reviewer: Jordan Lee (dummy)
- Source file: steering-agent.mmd
- Last reviewed: Not reviewed

## Purpose
Illustrates an external steering agent coordinating distinct external specialist agents; no DFCX component is part of this view.

## Components
| Exact label | One-line description |
|---|---|
| User | Submits a request to the external AI-agent platform. |
| Steering agent | Coordinates the request and delegates to a distinct specialist agent. |
| HR agent (external) | External specialist for HR requests. |
| Legal agent (external) | External specialist for Legal requests; illustrative. |
| Location Strategy agent (external) | External specialist for Location Strategy; illustrative. |
| Response | Returns the selected agent's result to the user. |

## Flow
The steering agent directs the request to one of the distinct external domain agents and returns its response. The selection mechanism is intentionally not specified in this view.

## Notes and open questions
No DFCX shown. All agents are separate external agents. Verify platform, selection rules, and agent availability with architect.
