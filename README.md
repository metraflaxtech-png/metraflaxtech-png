# Sangram More

I build open-source tools for coding agents and LLM workflows.

## repoweight: see what changed in your repo's context

[repoweight](https://github.com/metraflaxtech-png/repoweight) compares two Git refs and shows which files and ignore rules changed the token count. In the Flask example, `uv.lock` accounts for 60,375 of the 60,899 estimated tokens added.

[Try the interactive report](https://metraflaxtech-png.github.io/repoweight/examples/context-diff.html) · [PyPI](https://pypi.org/project/repoweight/)

```bash
python -m pip install 'repoweight>=0.2.0'
repoweight diff --demo --html context-diff.html
```

[![Context Diff report on Flask](https://raw.githubusercontent.com/metraflaxtech-png/repoweight/v0.2.0/docs/assets/context-diff.svg)](https://metraflaxtech-png.github.io/repoweight/examples/context-diff.html)

## Featured

**[agent-toolbelt](https://github.com/metraflaxtech-png/agent-toolbelt)** — Reusable skills, rules, and prompts for coding agents.

**[prompttest](https://github.com/metraflaxtech-png/prompttest)** — A small CLI for regression-testing LLM prompts with YAML suites, assertions, and a mock provider so tests run in CI without API keys.

**[mcp-server-repo-context](https://github.com/metraflaxtech-png/mcp-server-repo-context)** — Get a repository tree, search files, and pack context within a token budget.

**[agents-md-sync](https://github.com/metraflaxtech-png/agents-md-sync)** — Keep agent instruction files in sync from one source, with a linter and CI check.

**[mcp-server-docs-search](https://github.com/metraflaxtech-png/mcp-server-docs-search)** — Search local Markdown docs with section and line numbers.

**[llm-tool-schema-lint](https://github.com/metraflaxtech-png/llm-tool-schema-lint)** — Lint LLM function-calling and MCP schemas for missing descriptions and invalid JSON Schema.

**[mcp-server-git-history](https://github.com/metraflaxtech-png/mcp-server-git-history)** — Read-only Git history for agents: blame, renames, diffs, and churn.

**[mcp-server-test-runner](https://github.com/metraflaxtech-png/mcp-server-test-runner)** — Run a project's tests and return failures with file, line, and short excerpts.

**[Coding-agent hooks starter](https://github.com/metraflaxtech-png/claude-code-hooks-starter)** — Tested hooks that guard secret files, format edits, and run tests after a coding session.

**[Subagent templates](https://github.com/metraflaxtech-png/claude-code-subagents)** — Templates for code review, tests, docs, and debugging, plus a front matter linter.

**[llm-output-extract](https://github.com/metraflaxtech-png/llm-output-extract)** — Extract and validate structured output from LLM replies: pull JSON out of Markdown fences, prose, and XML/tool-call tags, repair trailing commas and cut-off JSON, and check the result against a JSON Schema.

Python · TypeScript · LLMs

Contributions are welcome. If something here is useful, or you want to improve it, open an issue or a pull request.
