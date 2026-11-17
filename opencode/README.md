# OpenCode snippet

Place `opencode.jsonc` in your project root, in `.opencode/`, or at `~/.config/opencode/opencode.jsonc`.

Export `POWERTOKENS_API_KEY` in the environment. Do not write the raw key into this file.

```bash
export POWERTOKENS_API_KEY="your-key"
opencode run --model powertokens/glm-5.3 "Reply exactly: ok"
```

This is the current official V2 provider shape (`providers` / `package` / `settings`). See the root [README](../README.md#3-opencode) for locations, the older V1 format, and troubleshooting.
