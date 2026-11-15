# Installation

Runs on macOS and Linux. Not on Windows.

## 1. Requirements

| | Needed for |
| --- | --- |
| [Claude Code](https://claude.com/claude-code) | Hosts the plugin |
| [uv](https://docs.astral.sh/uv/) | Starts the Python server and installs its dependencies on first use |
| Google Chrome or Chromium | The dedicated browser the agent drives (set `JEV_CHROME` if it is somewhere unusual) |
| [Ollama](https://ollama.com/download) | Writes the text typed into fields; also decides the steps when there is no TypeSafe key |
| TypeSafe API key (optional) | Faster, more reliable decisions. From console.typesafe.ai/keys |

## 2. Install the plugin

Inside a Claude Code session:

```
/plugin marketplace add mjvmsteixeira/jev-browser-mcp
/plugin install jev-browser@jev-browser-mcp
```

Or from a shell:

```bash
claude plugin marketplace add mjvmsteixeira/jev-browser-mcp
claude plugin install jev-browser@jev-browser-mcp
```

This installs the `jev-browser` MCP server, the `web-routing` skill and the `/jev-doctor` command. Restart Claude
Code (or reconnect in `/mcp`) afterwards. The first call takes longer: uv installs the Python dependencies then.

## 3. Create the local text model

Once per machine, from a clone of the repository:

```bash
git clone https://github.com/mjvmsteixeira/jev-browser-mcp && cd jev-browser-mcp
scripts/setup-ollama.sh
```

It creates `jev-agent` (about 19 GB to download the first time), the model that writes field text. On a smaller
machine, `gemma3:4b` (3.4 GB) is the best small model we measured, but it is weaker against prompt injection:

```bash
ollama pull gemma3:4b
```

Then start Claude Code with `TEXT_MODEL=gemma3:4b` in its environment.

## 4. Optional: the TypeSafe key

Without a key, decisions run on Ollama and no page text leaves your machine, but it is much slower and less reliable.
For the fast backend, set `TYPESAFE_API_KEY` in the environment Claude Code starts with. If Claude Code was already
running, reconnect the server in `/mcp`.

## 5. Check

Run `/jev-doctor` in Claude Code. It reports uv, the dedicated Chrome, the local model, the key, the resulting
backend and how old the running server is. It changes nothing.

## Uninstall

```
/plugin uninstall jev-browser@jev-browser-mcp
/plugin marketplace remove jev-browser-mcp
```

The dedicated Chrome profile lives in `~/.jev-browser/chrome-profile`; delete it if you want it gone.
