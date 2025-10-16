# AGENT BRIEF · AI AGENTS WORKSPACE

This folder orchestrates agent collaboration.

## Structure
- `requests/` → Auto-generated prompts from `scripts/update-content.js`.
- Future agent playbooks should live in nested folders with their own `AGENTS.md` describing the workflow.

## Operating Rules
- Treat files in `requests/` as task tickets; clear them once actioned and note outcomes in commit messages.
- When adding a new agent automation, include:
  - Purpose & scope.
  - Trigger conditions.
  - Regeneration instructions.

> Decision 2025-10-15: The root README references this folder as the single source of truth for AI collaboration. Keep docs synchronized.
