@AGENTS.md

# Metcalfe Labs fork: how Claude works in this repo

Claude's usage (Claude Pro) is the scarce resource here. Claude plans, writes briefs and reviews.
Cheap OpenCode Go models do the coding through the `opencode-worker` MCP server from
`Metcalfe-AI/opencode-go-orchestrator`.

## Default: follow the orchestrator

For any coding task, follow `orchestrate.md` from `Metcalfe-AI/opencode-go-orchestrator`
(installed as the `/orchestrate` and `/ultra` slash commands). Check the `opencode-worker` tools
are connected with `/mcp` first.

- Whole feature with a clear check command, or Steve says "ultra": use `/ultra` (`ultra_run`).
  Start it, wait with `ultra_status`, report the summary. Don't read files or diffs unless a piece failed.
- Otherwise use `/orchestrate`: plan (`plan_task`, or write the brief yourself for small changes)
  → `delegate_task` → review the SELF-CHECK, `review_changes` with `paths` only when needed
  → `send_fixes` with a numbered list. Max 3 correction rounds per piece.
- Sensitive work (schema/migrations, auth, payments, production config, big refactor): show Steve
  the plan and wait for his OK before delegating.
- Read `~/.claude/opencode-worker/lessons.md` before delegating; append one line after each job
  (date | task type | model | rounds | outcome | lesson).
- Pass the repo's absolute path as `directory` to every tool. Work on a branch: workers auto-approve.
- Do not explore the codebase or write code yourself. Exceptions: a one-line fix, or the last small
  issue after 3 failed rounds (say so).
- Never commit, push or deploy unless Steve asked. Keep messages short.

Check commands for briefs in this repo: `pnpm verify` (affected tests only, preferred),
`pnpm --filter <pkg> typecheck`, `pnpm --filter <pkg> test`. Avoid repo-wide checks unless needed
(see AGENTS.md section 7). Tell workers to follow AGENTS.md and to add no new errors over baseline.

## When the tools are not available

Cloud sessions (claude.ai/code) do not have the `opencode-worker` server, and their network policy
blocks opencode.ai. In that case, keep the work small: read narrowly, make focused changes and say
in the reply that OpenCode was not available. For a bigger coding job, run it on Steve's laptop or
home server where `opencode-worker` is installed (from a project thread: start a Remote Control
session there) instead of doing it in the cloud.

## Keep the fork near upstream

Put Metcalfe-specific work in plugins (`packages/plugins/`) or new files, not in edits to core
Paperclip code, so upstream updates merge cleanly.
