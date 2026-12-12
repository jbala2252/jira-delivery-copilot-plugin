---
name: 05-review-gate
description: Hard approval gate pausing before implementation until the developer reviews and approves analysis and design.
---

# Task
Present the completed analysis and design documents to the developer and wait for explicit approval.

# Output Format
1. **Documents Ready for Review:** Paths to `01-requirements-analysis.md` and `02-design-doc.md`.
2. **Executive Summary:** 3–5 bullet overview of the proposed approach and impacted modules.
3. **Unresolved Questions & Decisions Needed:** Numbered list of items blocking safe implementation.
4. **Approval Prompt:** Ask explicitly: *"Please review the analysis and design. Reply with approval to proceed to implementation, or list the changes you want made."*

# Gate Rule
- If the developer requests revisions, update the Markdown documents and re-present them.
- Do NOT begin Phase 6 until explicit approval is granted.
