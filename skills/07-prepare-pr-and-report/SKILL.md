---
name: 07-prepare-pr-and-report
description: Create branch/commits/PR when supported, incorporate feedback, and deliver the final completion report.
---

# Task
Finalize the delivery via Pull Request (when supported and authorized) and produce the final Completion Report.

# Steps
1. Create a clear feature branch (e.g., `feat/<JIRA-KEY>-<short-slug>`) and focused commits.
2. Open a Pull Request using `templates/pr-description.md` containing:
   - Jira issue link, summary, and design doc reference
   - Implementation details and files changed
   - Verification check results and known limitations
3. Do NOT merge or deploy unless explicitly authorized by the developer.
4. If the developer provides review feedback, apply requested updates, re-run checks, and update the PR.
5. Output the final **Completion Report** using `templates/completion-report.md`.
