# Claude Code snippet

Copy `settings.json` to `~/.claude/settings.json`, or merge the `env` block into an existing file.

Replace the literal `$POWERTOKENS_API_KEY` string with your key. Claude Code does not expand shell variables inside `settings.json`.

The base URL is `https://api.powertokens.ai` with no `/v1`. Claude Code appends `/v1/messages`.

Example model ID in this snippet: `MiniMax-M3`.

See the root [README](../README.md#2-claude-code) for why this is an Anthropic Messages path, not Chat Completions.
