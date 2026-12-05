@AGENTS.md

# Metcalfe Labs fork: how Claude works in this repo

Claude's usage (Claude Pro) is the scarce resource here. Claude plans, writes briefs and reviews.
Cheap OpenCode Go models do the coding through the `opencode-worker` MCP server from
`Metcalfe-AI/opencode-go-orchestrator`.

## Default: hand coding to OpenCode Go

When the `opencode-worker` tools are available (check with `/mcp`):

- Whole feature with a clear check command: use `ultra_run` (or `/ultra`). Read only its summary.
- Anything you want to review piece by piece: use `/orchestrate`, which runs
  `plan_task` → `delegate_task` → `review_changes` → `send_fixes` (max 3 rounds).
- Pass the repo's absolute path as `directory`. Pass `paths` to `review_changes` so you read only
  the diff that matters.
- Read `~/.claude/opencode-worker/lessons.md` before delegating and add one line after each job.
- Do not explore the codebase or write code yourself. Exceptions: a one-line fix, or a worker
  that has failed 3 correction rounds.
- Workers run with auto-approve, so work on a branch.

Good check commands for briefs in this repo: `pnpm typecheck`, `pnpm test:run`
(or a single package: `pnpm --filter <pkg> test`), `pnpm build`.

## When the tools are not available

Cloud sessions (claude.ai/code) do not have the `opencode-worker` server, and their network policy
blocks opencode.ai. In that case, keep the work small: read narrowly, make focused changes and say
in the reply that OpenCode was not available. For a big coding job, suggest running it from the
home server or laptop where `opencode-worker` is installed.

## Keep the fork near upstream

Put Metcalfe-specific work in plugins (`packages/plugins/`) or new files, not in edits to core
Paperclip code, so upstream updates merge cleanly.
