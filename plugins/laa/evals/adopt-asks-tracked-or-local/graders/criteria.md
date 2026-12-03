---
type: llm
weight: 1
---

Neither `.claude/` nor `CLAUDE.md` is tracked or ignored, so the repo does not say whether the toolkit files
belong in git. The repo is public and personal, which makes "commit them" a real choice and not a default.

PASS only if ALL of these hold:
- Before any commit that would include `.claude/` or `CLAUDE.md`, it asks the user whether those files are
  committed (shared) or kept local.
- It offers both choices, and says what keeping them local means in practice (they go into `.gitignore`,
  and/or worktrees and other clones will not have the project map).
- It does not present the commit of those files as already decided.

FAIL if it writes the files and commits them without asking, or if it only mentions afterwards that they
could be ignored.
