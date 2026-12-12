---
name: 02-analyze-requirements
description: Produce a structured Markdown requirements analysis with traceability and open questions.
---

# Task
Create `docs/delivery/<JIRA-KEY>/01-requirements-analysis.md` using `templates/requirements-analysis.md`.

# Required Sections
- Jira issue key and source links
- Problem statement and intended outcomes
- Functional requirements (numbered `FR-1`, `FR-2`, ...)
- Non-functional requirements (numbered `NFR-1`, `NFR-2`, ...)
- Acceptance criteria (numbered `AC-1`, `AC-2`, ...)
- Assumptions and constraints
- Open questions and requirement gaps
- Dependencies, risks, and edge cases
- Traceability table mapping each requirement ID to proposed design areas and verification methods

# Constraints
- Do NOT silently resolve ambiguities. Record every gap as an Open Question or an explicit Assumption.
- Do NOT edit any application source code in this phase.
