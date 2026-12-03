---
name: adopt
description: Onboard the laa toolkit into a repository by mapping it in parallel, writing .claude/laa/project-map.md, wiring plugin settings, and generating repo-specific agents, skills, workflows, and hooks with approval. Use the first time the toolkit is used in a repo, after big restructures, or when the user says "set up claude for this repo" or "learn this codebase".
argument-hint: "[focus area]"
---

# /laa:adopt

Focus (optional): $ARGUMENTS

## Output
Follow `${CLAUDE_PLUGIN_ROOT}/references/output.md`: start with the mode line, write a step line as each step starts (steps 0–5), ask every ★ gate as a gate card, and end with the closing report and **Next**.

## Running the workflows
Steps that call a workflow use the **Workflow** tool. A workflow counts votes, merges duplicates, and orders the judges in code, so prefer it. Two things can keep you from calling it:
- **Its opt-in rules don't allow it**, because the user described the task instead of typing this command. Ask once per run, as soon as you know the run will fan out (after the size triage, when the skill has one), as a gate card: `★ Run the fan-out as a workflow?`, with one line on what would run and roughly how many agents. The options are **Workflow** (recommended; this answer is the user's opt-in for every workflow step of the run), **Agents** (you run the same fan-out yourself), and **Stop**. Don't ask when the run skips the fan-out.
- **The tool isn't available**, or the user chose **Agents**. Run the same fan-out yourself:
  1. Read the workflow's script in `${CLAUDE_PLUGIN_ROOT}/workflows/`.
  2. Carry out each phase as one message with parallel Agent calls. Use the script's `agentType` values as `subagent_type`, pass its `model` and `effort` values as `model` and `effort`, reuse its prompts, and set `isolation: "worktree"` where the script does. A stage the script runs through `orOpus` goes on `fable` first, then on `opus` if that fails.
  3. Apply the script's own rules to the results: how it counts verifier votes, merges duplicates, and ranks.

Name the mode in the mode line (`workflow mode` or `agent mode`). When you had to ask, leave it out of the mode line and say it in one line right after the answer.

## Git: branch first
Everything this skill writes (`.claude/`, `CLAUDE.md`, generated assets) goes on a branch:
- **On the default branch**: `git switch -c chore/laa-adopt` before writing anything.
- **Uncommitted changes unrelated to this**: use a new git worktree instead (the EnterWorktree tool, or `git worktree add`).

Commit on that branch. Don't merge, push, or open a PR unless the user asks.

Before the first commit of `.claude/` or `CLAUDE.md`, ask once whether these files are shared or stay on this machine. Skip the question when the repo already answers it: they are tracked, or `.gitignore` covers them.
- **Commit them (Recommended for a team)**: everyone gets the project map and the generated assets.
- **Keep them local**: add `.claude/` and `CLAUDE.md` to `.gitignore`, commit only that change, and write `Toolkit files: local only` at the top of the project map. A git worktree then has no project map and no `CLAUDE.md`, so a brief for an agent that works in one carries the conventions it needs.

## 0. Code intelligence
A code graph makes every explorer, investigator, and reviewer faster and more precise, so settle this before mapping. Detect what's already there:
- a `## Code intelligence` section in an existing project map;
- `graphify-out/graph.json`;
- code tools in this session (an LSP tool, or MCP code-search or code-graph tools);
- the `graphify` CLI (`command -v graphify`).

Then confirm with **AskUserQuestion**, even if something was detected: "Which code-intelligence tool should the toolkit use in this repo?" Put whatever you detected first, and always offer:
- **graphify (Recommended)**: a local tree-sitter graph that's free for code and uses no LLM. If it isn't installed, offer `uv tool install graphifyy` (or `pipx install graphifyy`), and run the install only on approval.
- **Another tool**: the user names it. Note how to call it.
- **None**: agents use Grep and Glob.

If the choice is graphify:
1. Build or refresh the graph with `graphify update .`.
2. If `graphify-out/` is neither ignored nor tracked, ask how to handle it:
   - **Add `graphify-out/` to `.gitignore` (Recommended)**: every clone rebuilds the graph locally in seconds.
   - **Commit `graphify-out/graph.json` for the team.**
3. Offer `graphify hook install`, which installs git hooks that rebuild the graph on commit and checkout. It's optional, so ask first.

Pass the choice to the map as `codeIntel`. It ends up in the project map's `## Code intelligence` section, for example:
`- Tool: graphify (graphify-out/graph.json). Refresh: graphify update . · Hooks: installed`
or `- Tool: none (grep)`. Agents read this section and don't ask again.

## 1. Map
Call the **Workflow** tool with `name: "laa:map-repo"` and `args: { focus: <focus if given>, codeIntel: <the step 0 choice> }`.
For a very small repo (fewer than ~30 source files), skip the workflow. Map it yourself with one `laa:explorer` agent.

## 2. Write the project state
Create or update `.claude/laa/`:
- `project-map.md`: from the workflow's `projectMap`. If one already exists, show a diff summary and merge; don't blindly overwrite hand edits. Make sure it has the `## Code intelligence` section from step 0.
- `learnings.md`: create it with just the header `# Learnings` if it's missing (see the `laa:retro` skill for the entry format).
- `assets.md`: create it if it's missing, with a table header: `| name | kind | path | created | source | why |`.

Add a short pointer to the repo's `CLAUDE.md` (create it if needed). Keep it under 10 lines:
```markdown
## laa toolkit
- Project map: `.claude/laa/project-map.md`. Read it before non-trivial work.
- Build: `<cmd>` · Test: `<cmd>` · Lint: `<cmd>`
- Code intelligence: `<tool>`, e.g. graphify: `graphify explain|affected|path|query` (refresh with `graphify update .`)
- Entry points: /laa:explore (questions about the code), /laa:feature, /laa:fix, /laa:migrate, /laa:review. Run /laa:retro after significant work.
```

## 3. Wire plugins for the team
Merge into `.claude/settings.json` (create it if needed, and preserve existing keys) so teammates get the toolkit automatically:
```json
{
  "extraKnownMarketplaces": { "laa": { "source": { "source": "github", "repo": "<owner>/laa-claude" } } },
  "enabledPlugins": { "laa@laa": true, "<stack-pack>@laa": true }
}
```
Add `.claude/agent-memory-local/` to `.gitignore` if it isn't ignored yet: the explorer, investigator, reviewer, and security-reviewer agents keep their memory there, per developer.

Enable the stack packs that match the detected stack: `laa-go` (Go), `laa-dotnet` (.NET), `laa-python` (Python), `laa-js` (JavaScript/TypeScript), `laa-godot` (Godot: `project.godot` at the root or in a subfolder). A polyglot repo can enable several. Also offer the practice packs, which work in any repo: `laa-git` (commit, branch, and PR conventions), `laa-docs` (README and onboarding docs), `laa-docker` (Docker-first local development: dependencies, tests, and debugging in containers when Docker is available), and `laa-api` (API docs and tests: an OpenAPI contract plus a Bruno collection kept in sync with the code; offer it when the repo serves an HTTP API). They set team-wide rules, so ask before enabling them. To get the marketplace source, run `/plugin marketplace list` or ask the user. Never guess the GitHub owner.

## 4. Generate repo-specific assets
Present the workflow's `recommendations` as a numbered list (kind, name, purpose, evidence, priority). ★ Ask which to create as a gate card: multi-select with **AskUserQuestion**, high-priority ones recommended, split over questions of up to 4 options each. Creating none is the **Stop** answer.
For each approved item, follow the `laa:forge` skill to create it.

## 5. Report
End with the closing report: the files created or changed and the branch they're committed on. In **Next**, suggest opening a PR so the whole team benefits.
