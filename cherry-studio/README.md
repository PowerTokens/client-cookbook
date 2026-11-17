# Cherry Studio values

Configure this in **Settings → Model Provider → + Add Provider**. There is no project config file for the standard UI path.

```text
Provider name:  PowerTokens
API type:       OpenAI-compatible
API key:        $POWERTOKENS_API_KEY
API Host:       https://api.powertokens.ai
Model ID:       glm-5.3
```

`https://api.powertokens.ai` is the safe root form. Cherry Studio appends `/v1/chat/completions`.

Also valid: `https://api.powertokens.ai/v1/` (trailing slash) or `https://api.powertokens.ai/v1/chat/completions#` (exact path).

Do not use `https://api.powertokens.ai/v1` without a trailing slash. That becomes `/v1/v1/chat/completions`.

Enable the provider after saving, then add `glm-5.3` with **Sync models** or **+**.

See the root [README](../README.md#4-cherry-studio) for the official host rules and troubleshooting.
