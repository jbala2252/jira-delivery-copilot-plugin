# Jira-to-PR Delivery Copilot Plugin Framework

A gated GitHub Copilot plugin framework that guides developers from a Jira requirement through requirements analysis, repository inspection, design approval, implementation, verification, and Pull Request delivery.

## Workflow Phases
1. **Gather Requirements** (`skills/01-gather-requirements`) — Fetches Jira details or falls back cleanly to pasted requirements.
2. **Analyze & Document** (`skills/02-analyze-requirements`) — Produces `01-requirements-analysis.md` with traceability and open questions.
3. **Inspect Repository** (`skills/03-inspect-repository`) — Maps existing architecture, conventions, and candidate files without exposing secrets.
4. **Produce Design** (`skills/04-produce-design`) — Authors `02-design-doc.md` before any production code is touched.
5. **Developer Review Gate** (`skills/05-review-gate`) — Hard pause for explicit developer approval.
6. **Implement & Verify** (`skills/06-implement-and-verify`) — Applies approved changes, adds tests/docs, and reports exact check results.
7. **PR & Completion Report** (`skills/07-prepare-pr-and-report`) — Opens PR (when authorized), incorporates feedback, and outputs the final report.

## Setup
1. Extract into your workspace (e.g., `C:\Users\bala_\Projects\wrkspc\jira-delivery-copilot-plugin`).
2. Configure environment variables for `.mcp.json` (`ATLASSIAN_SITE_NAME`, `ATLASSIAN_USER_EMAIL`, `ATLASSIAN_API_TOKEN`, `GITHUB_PERSONAL_ACCESS_TOKEN`).
3. Start a workflow in Copilot Chat:
   `@jira-delivery Start delivery workflow for PROJ-1234`
