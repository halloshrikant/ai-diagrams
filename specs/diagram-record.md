# Fixed diagram sidecar format

Create a `README.md` beside every diagram source. Keep fields in this order:

```markdown
# <DIAGRAM-ID> — <title>

- Pattern ID: <PATTERN-ID>
- Status: draft | proposed | approved | superseded
- Designer: <name/team>
- Reviewer: <name/team>
- Source file: <filename>
- Last reviewed: YYYY-MM-DD or Not reviewed

## Purpose
<Verified, concise description. Mark samples illustrative.>

## Components
| Exact label | One-line description |
|---|---|

## Flow
<Ordered flow supported by diagram.>

## Notes and open questions
<Unknowns and constraints.>
```

Catalog is canonical for IDs, status, designer, and reviewer. Keep sidecar metadata consistent. Validate every catalog `file` path and `pattern` reference. Do not invent source architecture to fill a template.
