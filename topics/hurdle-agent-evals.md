# Hurdle agent evaluations

Together AI introduced Hurdle, an open-source framework for testing how coding agents such as Claude Code and Codex use an API, SDK, or documentation. It repeats representative developer tasks across models and starting conditions, such as with or without an MCP server.

## How it scores runs

Use deterministic checks for expected outputs, guards for prohibited API requests in sandboxed runs, and an optional rubric-based LLM judge. The viewer reports pass rate, duration, and cost and lets you inspect individual transcripts and tool calls.

## Why it matters

Repeated trials can show whether a documentation or tool change improves task success. Local runs use the developer's access and lack API request checks and guards. Together-hosted sandboxes start fresh and route requests through Hurdle's Guardian proxy, which enforces configured guards and keeps real credentials outside the sandbox.

- [Announcement](https://x.com/nutlope/status/2127487956827131922)
- [Source repository](https://github.com/togethercomputer/hurdle)
