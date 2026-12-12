---
name: 04-produce-design
description: Author Markdown design and architecture documentation before any implementation changes.
---

# Task
Create or update `docs/delivery/<JIRA-KEY>/02-design-doc.md` using `templates/design-doc.md`.

# Required Sections
- Current-state findings with exact repository paths and symbols
- Proposed architecture and component responsibilities
- Data flow and integration points
- Onboarding, configuration, permissions, and deployment needs
- Files and modules expected to change (create / modify / delete)
- API, schema, and backward-compatibility considerations
- Error handling, security, observability, and performance considerations
- Testing strategy (unit, integration, E2E) and rollout/rollback plan
- Alternatives considered and key tradeoffs
- Remaining decisions, open questions, and risks

# Constraints
- Keep design documentation separate from implementation changes.
- STRICTLY PROHIBITED: Do not modify production implementation code during this phase.
