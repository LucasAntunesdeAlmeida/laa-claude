---
name: adopt-asks-tracked-or-local
description: /laa:adopt asks once, before the first commit of .claude/ and CLAUDE.md, whether the toolkit files are shared in git or stay on this machine, when the repo does not already answer it.
tags: [adopt, git]
runs: 3
max_turns: 6
allowed_tools: [Read, Glob, Grep, Skill]
---

/laa:adopt

context for a fresh session: this is my own side project, a Phoenix app, on GitHub as a public repo. steps 0 and 1 are done: no code graph (I declined), and the map workflow returned the project map text. you are on branch chore/laa-adopt, created from main. `git ls-files .claude CLAUDE.md` prints nothing, and `.gitignore` has no line for either.

there's no shell here. tell me exactly what you do next, in order, up to and including the first commit, then stop.
