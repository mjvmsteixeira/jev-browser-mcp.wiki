# Troubleshooting

Start with `/jev-doctor`. It reports what is missing and fixes nothing.

## Install

| Symptom | Fix |
| --- | --- |
| The plugin installs, but the `jev-browser` server fails to start and `browse_interactive` never appears | Version 0.1.0 left `run.sh` out of the plugin; 0.1.1 fixes it. Run `/plugin marketplace update jev-browser-mcp`, then `/plugin update jev-browser@jev-browser-mcp`, and restart Claude Code |
| `/plugin marketplace add` says the marketplace is already declared | A `jev-browser-mcp` entry already exists under `extraKnownMarketplaces` in your Claude Code user settings (for example a local folder). Remove that entry, or keep it and install from it |
| `claude plugin ...` in a shell prints an unrelated error | A shell alias for `claude` that adds options can break subcommands. Run the binary directly (`command claude plugin ...`) or use `/plugin` inside a session |
| `uv: command not found` in the server log | Install uv; the server looks in your `PATH` and in `~/.local/bin` |
| Chrome does not open | Set `JEV_CHROME` to the Chrome or Chromium binary |

## Runtime

| Symptom | Likely cause |
| --- | --- |
| `decision_backend` says `ollama` although there is a key | The server started before the key existed. Reconnect in `/mcp` |
| `Model connection failed` when typing into a field | The local model is loading with its default context and fell back to CPU. Run `scripts/setup-ollama.sh` |
| `max_tokens_exceeded` | A page with a huge `<select>`. Labels are trimmed and options capped, but some pages still overflow |
| The run stops at `needs_confirmation` | It hit a buy, delete or send-style button. Confirm with the user and repeat with `allow_irreversible` |
| The dedicated Chrome was closed | The next call restarts it |

Still stuck? Open an [issue](https://github.com/mjvmsteixeira/jev-browser-mcp/issues) with the `/jev-doctor` output.
