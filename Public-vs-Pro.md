# Public vs Pro

**jev-browser-mcp** is free and MIT-licensed. **Jev Browser Pro** is a paid package built on it, for one job the free
plugin does not do: regression-testing your own web app before every merge. It bundles the browser server, so it works
on its own; you don't need both.

| | Free plugin | Pro |
| --- | --- | --- |
| `browse_interactive`: domain allowlist, stop before irreversible clicks, `DONE` re-check, budgets | Yes | Yes, bundled server |
| QA flows: user journeys in TOML, each step checked by your own rules | No | Yes |
| Flow runner for the agent, the shell and CI (exit code 0/1, Markdown and JSON reports) | No | Yes |
| Demo site and example flow | No | Yes |
| Install | `/plugin install` | A zip from Agensi, set up by hand from its `SETUP.md` |
| Licence | MIT | Pro content proprietary; bundled server MIT |
| Price | Free | One-time purchase, $15 |

- To let Claude Code fill forms and click through sites while you work, the free plugin is enough.
- To check that a journey on your app still works after each change, without writing selectors, get Pro.

Get it on Agensi:
[Jev Browser Pro](https://agensi.io/skills/jev-browser-pro-qa-flows-run-by-a-guarded-browser-agent).
More detail and an example flow:
[PRO.md](https://github.com/mjvmsteixeira/jev-browser-mcp/blob/main/PRO.md)
([português](https://github.com/mjvmsteixeira/jev-browser-mcp/blob/main/PRO.pt.md)).
