# Sangram More

I design AI bots and agents, and I build open-source tools for AI coding agents.

**Focus:** AI agents, LLM tooling, developer tools, and machine learning.

## Flagship: repoweight

**[repoweight](https://github.com/metraflaxtech-png/repoweight)**: see how much your repo weighs in LLM tokens, what's wasting context, and how to fit it into any context window. One command gives you an interactive token treemap, a fit chart from 8K to 2M tokens, noise detection (lockfiles, minified and generated code, snapshots, fixtures), and ignore rules for Claude Code, Cursor, Aider and Gemini CLI. Zero dependencies.

```bash
uvx --from git+https://github.com/metraflaxtech-png/repoweight repoweight gh:vitejs/vite --open
```

<a href="https://metraflaxtech-png.github.io/repoweight/"><img src="https://raw.githubusercontent.com/metraflaxtech-png/repoweight/main/docs/assets/treemap.png" alt="repoweight token treemap of the vite repository" width="720"></a>

[Live demo](https://metraflaxtech-png.github.io/repoweight/) · [Good first issues](https://github.com/metraflaxtech-png/repoweight/labels/good%20first%20issue)

## Featured

**[agent-toolbelt](https://github.com/metraflaxtech-png/agent-toolbelt)** — Ready-to-use skills, rules, and prompts for AI coding agents, including Claude Code skills, Cursor rules, and AGENTS.md snippets.

**[prompttest](https://github.com/metraflaxtech-png/prompttest)** — A small CLI for regression-testing LLM prompts with YAML suites, assertions, and a mock provider so tests run in CI without API keys.

**[mcp-server-repo-context](https://github.com/metraflaxtech-png/mcp-server-repo-context)** — An MCP server that gives Claude Code, Cursor, and other AI coding agents token-budgeted repository context: tree, pack, search, and token estimates.

**[agents-md-sync](https://github.com/metraflaxtech-png/agents-md-sync)** — Keep AGENTS.md, CLAUDE.md, Cursor rules, and Copilot instructions in sync from one source file, with a linter and a CI check.

**[mcp-server-docs-search](https://github.com/metraflaxtech-png/mcp-server-docs-search)** — An MCP server that lets Claude Code, Cursor, and other AI agents search your local Markdown docs with BM25, returning the exact section and line numbers.

**[llm-tool-schema-lint](https://github.com/metraflaxtech-png/llm-tool-schema-lint)** — Lint LLM function-calling and MCP tool schemas (OpenAI, Anthropic, MCP) for missing descriptions, broken JSON Schema, and strict-mode problems.

**[mcp-server-git-history](https://github.com/metraflaxtech-png/mcp-server-git-history)** — An MCP server that gives Claude Code, Cursor, and other AI coding agents read-only git history: blame, line history, file history across renames, diffs, and churn.

**[mcp-server-test-runner](https://github.com/metraflaxtech-png/mcp-server-test-runner)** — An MCP server that lets Claude Code, Cursor, and other AI coding agents discover and run a project's tests (pytest, go test, cargo test, Jest, Vitest) and get structured results: failing test ids, file:line, and short error excerpts.

**[claude-code-hooks-starter](https://github.com/metraflaxtech-png/claude-code-hooks-starter)** — Tested Claude Code hooks you can install in one command: block edits to secret files, auto-format files after every Write/Edit, and run tests when Claude finishes so failures go straight back to it.

**[claude-code-subagents](https://github.com/metraflaxtech-png/claude-code-subagents)** — Ready-to-use Claude Code subagents for `.claude/agents/` (code-reviewer, test-writer, doc-updater, debugger, security-auditor), plus a linter that catches subagent front matter mistakes Claude Code skips or silently ignores.

**[llm-output-extract](https://github.com/metraflaxtech-png/llm-output-extract)** — Extract and validate structured output from LLM replies: pull JSON out of Markdown fences, prose, and XML/tool-call tags, repair trailing commas and cut-off JSON, and check the result against a JSON Schema.

Python · TypeScript · LLMs · Claude Code · Cursor

Contributions are welcome. If something here is useful, or you want to improve it, open an issue or a pull request.
