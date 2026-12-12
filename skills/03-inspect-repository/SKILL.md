---
name: 03-inspect-repository
description: Inspect the target repository to gather architecture, conventions, and impact evidence.
---

# Task
Inspect the relevant GitHub repository or local workspace before designing the solution.

# Steps
1. Identify the repository name, default branch, and current working branch.
2. Inspect:
   - Project structure, build tooling, and contribution guidelines (`README.md`, `CONTRIBUTING.md`)
   - Coding conventions, layering patterns, error handling, and logging standards
   - Related features, shared utilities, and existing tests
   - Onboarding, configuration, permissions, secrets/env var names (names only, never values), and infrastructure files
3. Identify candidate files/modules likely to change and tests/docs/rollout work required.

# Constraints
- Cite exact file paths and symbol names for every finding.
- NEVER expose secrets or copy sensitive values into any document or chat output.
- If repository access is unavailable, request a local checkout or specific files and explicitly list what could not be verified.
