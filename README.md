# Sangram More


I build open-source tools for coding agents and LLM workflows.


## Branchweft Review Delta: review only what changed

[Branchweft v0.3.0](https://github.com/metraflaxtech-png/branchweft/releases/tag/v0.3.0) compares the exact commit you last reviewed with the current one. See paths that changed again, dropped from the diff, or stayed identical, even after a rebase.

[Try the live Review Delta demo](https://metraflaxtech-png.github.io/branchweft/review.html) · [PyPI](https://pypi.org/project/branchweft/0.3.0/)

```sh
pip install branchweft==0.3.0
branchweft --reviewed HEAD~1 --open
```

[Preflight](https://metraflaxtech-png.github.io/branchweft/preflight.html) still shows untracked, unstaged, staged, and ahead paths before you commit.

## Docs Search: open the exact match

[Docs Search v0.5.0](https://github.com/metraflaxtech-png/mcp-server-docs-search/releases/tag/v0.5.0) passes an exact section from search to read, even when the same heading appears twice. [Try it on pip’s changelog](https://github.com/metraflaxtech-png/mcp-server-docs-search/blob/main#try-the-pip-changelog-demo).

## repoweight: catch context growth in CI

[Context Budget Rules](https://github.com/metraflaxtech-png/repoweight/releases/tag/v0.3.0) sets a token budget for an individual file or folder. In the Flask example, `uv.lock` adds 60,375 estimated tokens against a 20,000-token growth cap.

[Try the budget report](https://metraflaxtech-png.github.io/repoweight/examples/context-budget.html) · [PyPI](https://pypi.org/project/repoweight/0.3.0/)

```bash
python -m pip install repoweight==0.3.0
repoweight diff --help
```

[![Context Diff report on Flask](https://raw.githubusercontent.com/metraflaxtech-png/repoweight/v0.3.0/docs/hero.svg)](https://metraflaxtech-png.github.io/repoweight/examples/context-budget.html)

## Featured


**[agent-toolbelt](https://github.com/metraflaxtech-png/agent-toolbelt)** — Reusable skills, rules, and prompts for coding agents.


**[prompttest](https://github.com/metraflaxtech-png/prompttest)** — A small CLI for regression-testing LLM prompts with YAML suites, assertions, and a mock provider so tests run in CI without API keys.


**[mcp-server-repo-context](https://github.com/metraflaxtech-png/mcp-server-repo-context)** — Get a repository tree, search files, and pack context within a token budget.


**[agents-md-sync](https://github.com/metraflaxtech-png/agents-md-sync)** — Keep agent instruction files in sync from one source, with a linter and CI check.


**[llm-tool-schema-lint](https://github.com/metraflaxtech-png/llm-tool-schema-lint)** — Lint LLM function-calling and MCP schemas for missing descriptions and invalid JSON Schema.


**[mcp-server-git-history](https://github.com/metraflaxtech-png/mcp-server-git-history)** — Read-only Git history for agents: blame, renames, diffs, and churn.


**[mcp-server-test-runner](https://github.com/metraflaxtech-png/mcp-server-test-runner)** — Run a project's tests and return failures with file, line, and short excerpts.


**[Coding-agent hooks starter](https://github.com/metraflaxtech-png/claude-code-hooks-starter)** — Tested hooks that guard secret files, format edits, and run tests after a coding session.


**[Subagent templates](https://github.com/metraflaxtech-png/claude-code-subagents)** — Templates for code review, tests, docs, and debugging, plus a front matter linter.


**[llm-output-extract](https://github.com/metraflaxtech-png/llm-output-extract)** — Extract and validate structured output from LLM replies: pull JSON out of Markdown fences, prose, and XML/tool-call tags, repair trailing commas and cut-off JSON, and check the result against a JSON Schema.


Python · TypeScript · LLMs


Contributions are welcome. If something here is useful, or you want to improve it, open an issue or a pull request.

