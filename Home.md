# jev-browser-mcp

A browser agent for Claude Code, as one guarded MCP tool: `browse_interactive`. It opens a dedicated Chrome and does
the clicking for tasks where the information only exists after interacting with a page: forms, filters,
autocomplete, date pickers and single-page apps.

Every run has a mandatory domain allowlist and stops before buy, delete, send or book-style clicks. A claim of
`DONE` is checked again against the final page.

## Pages

- [[Installation]]: plugin install, the local model, the optional TypeSafe key.
- [[Troubleshooting]]: install errors and runtime symptoms.
- [[Public vs Pro|Public-vs-Pro]]: what this free plugin includes and what the paid Jev Browser Pro skill adds.

The full reference (parameters, results, benchmarks, limits) is in the
[README](https://github.com/mjvmsteixeira/jev-browser-mcp#readme)
([português](https://github.com/mjvmsteixeira/jev-browser-mcp/blob/main/README.pt.md)).
