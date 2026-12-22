---
name: prd-traceability
description: Use before finishing any Stoneloop change, and when asked what a change covers. Checks that every change names the docs/PRD.md rule it serves and that nothing outside the PRD slipped in.
---

# PRD traceability

Before you say a change is done:

1. **List the rules** the change serves, by ID (for example W5, W6). Each one must exist in `docs/PRD.md`.
2. **Check the tests**: each listed rule has at least one test whose name starts with its ID.
3. **Check for extras**: anything the change does that no rule asks for. Remove it, or stop and ask
   whether the PRD should change first. The non-goals in PRD section 3 are never added quietly.
4. **Commit message**: start with the IDs, then a short summary: `W5 W6: block overlaps, allow back to back`.
5. **Report**: rules covered, tests added, anything left open.

If the PRD and the code disagree, the PRD wins until Wilfried changes it.
