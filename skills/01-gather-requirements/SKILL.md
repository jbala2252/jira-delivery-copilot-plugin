---
name: 01-gather-requirements
description: Retrieve and normalize requirements from a Jira issue key, link, or pasted text.
---

# Task
Accept a Jira issue key or URL and retrieve the full requirement context.

# Steps
1. If no Jira key/link is provided, ask the developer for it.
2. Use the `jira` MCP server to fetch:
   - Summary, description, issue type, priority, labels, and status
   - Acceptance criteria
   - Comments and discussion threads
   - Linked issues (blocks, is blocked by, relates to, parent epic)
3. Preserve all source URLs and issue keys verbatim.
4. Clearly separate **Stated Requirements** from **Assumptions or Interpretations**.

# Fallback (Jira Unavailable)
If the Jira MCP server is unavailable or access is denied:
- State the exact access limitation transparently.
- Ask the developer to paste the Jira description, acceptance criteria, and relevant comments.
- Record `"Jira access unavailable — sourced from developer-pasted text"` in the analysis document.
