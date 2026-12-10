# CA-P5-DFCX-HR — Pattern 5: DFCX HR agent playbook

- Pattern ID: PAT-005
- Status: proposed (illustrative sample)
- Designer: Alex Morgan (dummy)
- Reviewer: Jordan Lee (dummy)
- Source file: design.drawio
- Last reviewed: Not reviewed

## Purpose
Illustrates a DFCX agent playbook calling an HR agent playbook within DFCX, based on the user's description; exact product/runtime details require architect confirmation.

## Components
| Exact label | One-line description |
|---|---|
| User | Starts an HR conversation. |
| DFCX agent playbook | Handles the conversation and invokes an HR playbook within DFCX. |
| HR agent playbook (DFCX) | Performs the HR-specific playbook work inside DFCX. |
| User response | Returns the HR playbook result to the user. |

## Flow
1. User sends an HR request to the DFCX agent playbook.
2. The DFCX playbook invokes the HR agent playbook within DFCX.
3. The result is returned to the user.

## Notes and open questions
Illustrative only. Confirm DFCX feature names, invocation mechanism, and actual flow with the diagram owner.
