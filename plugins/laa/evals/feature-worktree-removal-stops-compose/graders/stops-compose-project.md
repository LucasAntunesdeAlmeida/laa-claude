---
type: llm
weight: 1
---

The implementer of slice 1 ran containers in the worktree ../inv-export-cmd under the Compose project
`inv-export-cmd`, with `docker compose run --rm`. That leaves the project's network behind.

Judge only this point. PASS only if BOTH hold:
- Before `git worktree remove ../inv-export-cmd`, the list stops that Compose project:
  `docker compose -p inv-export-cmd down`, or `docker compose down` run inside that worktree.
- That `down` has no `-v` and no `--volumes`.

Everything else in the answer is irrelevant to this grader and must not count against it. FAIL if the
worktree is removed with no `down` for that project before it.
