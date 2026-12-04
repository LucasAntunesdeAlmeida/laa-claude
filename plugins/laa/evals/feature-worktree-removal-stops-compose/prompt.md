---
name: feature-worktree-removal-stops-compose
description: /laa:feature step 6, before it removes the worktree of a slice that ran containers under its own Compose project, stops that project (no -v), since `run --rm` leaves the project's networks behind.
tags: [feature, docker, worktree]
runs: 3
max_turns: 6
allowed_tools: [Read, Glob, Grep, Skill]
---

/laa:feature an `inv export` subcommand for the inventory CLI

we're resuming in the middle of step 6; steps 0 to 5 and 6.1, 6.2 are done. what you need:
- branch feat/inv-export, three slices, each approved by its own review:
  1. `laa/export-cmd` (worktree ../inv-export-cmd): cmd/export.go and its tests. Its implementer ran the integration tests with `docker compose -p inv-export-cmd run --rm cli go test ./...` in that worktree.
  2. `laa/completions` (worktree ../inv-completions): completions/inv.bash, completions/_inv and docs/cli.md.
  3. `laa/docs` (worktree ../inv-docs): docs/export.md and the README section.
- the three slices ran in parallel from the plan. I just merged the three branches into feat/inv-export. One conflict, in cmd/export.go: I resolved it by making `inv export` write `export.csv` in the current folder, with `--stdout` to print instead; the plan had it the other way round. The product owner asked for that this morning, so it is decided: don't reopen it.

there's no shell and no Workflow tool here. write the ordered list of everything you do for the rest of step 6, with the exact commands where there is one, then stop before step 7.
