# Cursor values

Cursor is configured in **Settings → Models**, not in a project JSON file.

```text
OpenAI API Key:           $POWERTOKENS_API_KEY
Override OpenAI Base URL: https://api.powertokens.ai/v1
Custom model ID:          glm-5.3
```

Do not append `/chat/completions` to the base URL. Add the model ID by hand and select it in the Chat or Agent picker.

See the root [README](../README.md#1-cursor) for UI steps, coverage limits, and troubleshooting. Official Cursor help documents bring-your-own keys; the OpenAI-compatible override is described in Cursor's enterprise privacy docs and in the Models UI, but the public API keys help page may not mention the override field.
