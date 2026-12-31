# PowerTokens client cookbook

This is a paste-ready configuration guide for pointing Cursor, Claude Code, OpenCode, and Cherry Studio at the PowerTokens API. It is a static cookbook only. There is no installer or one-click helper.

PowerTokens is an OpenAI-compatible API for Chinese models, plus Claude, GPT and Gemini. You can pay as you go with a credit card or PayPal, and you do not need a phone number to sign up. The same API key works across the tools in this guide. Most of them speak Chat Completions. Claude Code is the exception: it speaks the Anthropic Messages API, which PowerTokens also exposes natively.

## Shared values

| Item | Value |
| --- | --- |
| Sign up | [https://www.powertokens.ai](https://www.powertokens.ai?utm_source=github&utm_medium=readme&utm_campaign=cookbook) |
| API keys | [https://powertokens.ai/api-keys](https://powertokens.ai/api-keys?utm_source=github&utm_medium=readme&utm_campaign=cookbook) |
| Docs | [PowerTokens quickstart](https://docs.powertokens.ai/en/guides/powertokens-quickstart?utm_source=github&utm_medium=readme&utm_campaign=cookbook) |
| OpenAI-compatible base URL | `https://api.powertokens.ai/v1` |
| Claude Code base URL | `https://api.powertokens.ai` (do not add `/v1`; Claude Code appends `/v1/messages` itself) |
| Auth | `Authorization: Bearer $POWERTOKENS_API_KEY` |

Create an account, open the dashboard, and add Credits if your balance is empty. New-user bonus Credits are not always on, so do not assume a fresh account already has a balance. Then create a key and keep it out of git.

Need a key? [Create one](https://www.powertokens.ai/api-keys?utm_source=github&utm_medium=readme&utm_campaign=cookbook) · [Top up](https://www.powertokens.ai/billing?utm_source=github&utm_medium=readme&utm_campaign=cookbook).

```bash
export POWERTOKENS_API_KEY="your-key"
```

You can confirm the key against Chat Completions:

```bash
curl https://api.powertokens.ai/v1/chat/completions \
  -H "Authorization: Bearer $POWERTOKENS_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "glm-5.3",
    "messages": [{"role": "user", "content": "Reply with ok."}],
    "max_tokens": 32
  }'
```

`GET https://api.powertokens.ai/v1/models` lists the models available to your key. That endpoint requires authentication.

## Example model IDs

Use the exact IDs below. They are case-sensitive. This list was checked against PowerTokens public docs, model pages, and pricing on 17 November 2026, Asia/Shanghai. The catalog changes, so prefer `GET /v1/models` or the [models](https://powertokens.ai/models?utm_source=github&utm_medium=readme&utm_campaign=cookbook) and [pricing](https://powertokens.ai/pricing?utm_source=github&utm_medium=readme&utm_campaign=cookbook) pages when in doubt.

| Model ID | Notes |
| --- | --- |
| `glm-5.3` | Working example used in the Cursor, OpenCode, and Cherry Studio snippets. Documented for `POST /v1/chat/completions` and listed on the public models and pricing pages. |
| `MiniMax-M3` | Working example used in the Claude Code snippet. Also a solid Chat Completions choice. Documented in PowerTokens' own Claude Code and OpenCode guides. |
| `qwen3-max` | Documented for Chat Completions and Anthropic Messages in the official API docs. |
| `deepseek-v3-2-251201` | Documented DeepSeek Chat Completions and Messages ID. Use this exact ID in config; do not invent a shorter name. |
| `MiniMax-M3.1-Flash` | Documented and priced, including on the public pricing page. Thinking is always on; there is no off switch. Tune depth with `reasoning_effort` where the tool forwards that field. Optional, not the default in these snippets. |

For a broader endpoint matrix, see [Text model protocols and endpoints](https://docs.powertokens.ai/en/ecosystem-tools/text-model-protocols?utm_source=github&utm_medium=readme&utm_campaign=cookbook). That page can lag new model IDs; if a model has its own API reference, you can still use that ID.

## Contents

1. [Cursor](#1-cursor)
2. [Claude Code](#2-claude-code)
3. [OpenCode](#3-opencode)
4. [Cherry Studio](#4-cherry-studio)
5. [Shared troubleshooting](#shared-troubleshooting)
6. [Repository layout](#repository-layout)

---

## 1. Cursor

Cursor does not use a project config file for this. The official path is the Models settings UI, not `~/.cursor/mcp` and not a hand-edited JSON schema.

As of 17 November 2026, Cursor's [Bring your own API key](https://cursor.com/help/models-and-usage/api-keys) help page covers pasting an OpenAI, Anthropic, Google, Azure, or Bedrock key. It does not currently document an OpenAI-compatible base URL override. Cursor's own [enterprise privacy documentation](https://cursor.com/docs/enterprise/privacy-and-data-governance) still describes “a custom model reached via an OpenAI-compatible base URL override.” The steps below follow that UI, as reported in current Cursor forum threads. Menu labels can move between releases. If your build has no override field, Cursor cannot be pointed at PowerTokens.

### Where to click

1. Open **Cursor Settings** (`Cmd+Shift+J` on macOS, `Ctrl+Shift+J` elsewhere), then go to **Models**.
2. Under **API Keys**, paste your PowerTokens key into the **OpenAI API Key** field and turn on **Use OpenAI API Key**.
3. Turn on **Override OpenAI Base URL** and set it to the value below. Do not append `/chat/completions`; Cursor adds that path.
4. Use **Add model** (wording varies; it may also say **Add or search model**) and enter the exact PowerTokens model ID, for example `glm-5.3`.
5. Enable that model and select it in the Chat or Agent model picker. Turn off built-in OpenAI model names you do not need. While the override is on, those built-in names are also sent to PowerTokens and will fail.

### Values to paste

```text
OpenAI API Key:          $POWERTOKENS_API_KEY
Override OpenAI Base URL: https://api.powertokens.ai/v1
Custom model ID:          glm-5.3
```

The same ID field accepts `MiniMax-M3`, `qwen3-max`, or `deepseek-v3-2-251201`.

### What this covers

Custom keys apply to Chat and Agent requests for the models you add. Tab completion, Apply, Cloud Agents, and similar Cursor-hosted features stay on Cursor's own models. Cursor sends bring-your-own-key requests through its servers, so the base URL must be publicly reachable. Cursor's Zero Data Retention policy does not apply to requests made with your own key.

### Troubleshooting

- **401 / invalid key.** The key is missing, mistyped, or revoked. Cursor only uses the key after you enable **Use OpenAI API Key**. A missing or invalid PowerTokens key returns HTTP 401 with `token_invalid`.
- **404 / “can't find the resource.”** The base URL is wrong. Use `https://api.powertokens.ai/v1`. `https://api.powertokens.ai` is missing `/v1`. `https://api.powertokens.ai/v1/chat/completions` is too long because Cursor appends `/chat/completions`.
- **Model not found.** The ID must match the catalog exactly, including capital letters in `MiniMax-M3`. Adding the model in Settings is required; PowerTokens models do not appear automatically.
- **Built-in GPT models fail after the override is on.** That is expected. Disable those models or turn the override off when you want Cursor-hosted OpenAI models again.

A short copy of these values is in [`cursor/README.md`](cursor/README.md).

---

## 2. Claude Code

Claude Code does not speak OpenAI Chat Completions. It sends Anthropic Messages requests to `$ANTHROPIC_BASE_URL/v1/messages`. PowerTokens implements that endpoint, so you can point Claude Code at the gateway directly. You do not need a translation proxy.

There is no supported way to point Claude Code at `https://api.powertokens.ai/v1/chat/completions`. Official Anthropic docs for [connecting to an LLM gateway](https://code.claude.com/docs/en/llm-gateway-connect) and [environment variables](https://code.claude.com/docs/en/env-vars) use `ANTHROPIC_BASE_URL` plus a bearer token or API key. Provider-specific base URL variables on that page are for Bedrock and Google, not for an OpenAI-compatible gateway.

PowerTokens' own [Claude Code setup guide](https://docs.powertokens.ai/en/ecosystem-tools/claude-code?utm_source=github&utm_medium=readme&utm_campaign=cookbook) is the first-party companion to the steps below. That guide still uses `glm-5.2` as the documented default. The snippet here uses `MiniMax-M3`, which the same guide lists for complex coding-agent work and which is in today's public catalog.

### Which file to edit

Prefer the user-level file so the key does not land in a project repository:

- User: `~/.claude/settings.json`
- Project (shared): `.claude/settings.json`
- Project (local, usually gitignored): `.claude/settings.local.json`

You can also export the same variables in your shell for one session. Values in a settings `env` block are copied as written. The shell does not expand `$POWERTOKENS_API_KEY` or `~` inside that file, so paste the key itself, or keep the key in your shell environment and omit `ANTHROPIC_AUTH_TOKEN` from the file.

Use `ANTHROPIC_AUTH_TOKEN` so Claude Code sends `Authorization: Bearer …`. Do not set both `ANTHROPIC_AUTH_TOKEN` and `ANTHROPIC_API_KEY`. If a runtime only accepts `x-api-key`, use `ANTHROPIC_API_KEY` instead.

The base URL must be `https://api.powertokens.ai` with no `/v1`. Claude Code appends `/v1/messages`. If you set `https://api.powertokens.ai/v1`, requests go to `/v1/v1/messages` and fail.

### Snippet

```json
{
  "env": {
    "ANTHROPIC_BASE_URL": "https://api.powertokens.ai",
    "ANTHROPIC_AUTH_TOKEN": "$POWERTOKENS_API_KEY",
    "ANTHROPIC_MODEL": "MiniMax-M3",
    "ANTHROPIC_DEFAULT_HAIKU_MODEL": "MiniMax-M3",
    "ANTHROPIC_DEFAULT_SONNET_MODEL": "MiniMax-M3",
    "ANTHROPIC_DEFAULT_OPUS_MODEL": "MiniMax-M3",
    "CLAUDE_CODE_SUBAGENT_MODEL": "MiniMax-M3",
    "CLAUDE_CODE_ENABLE_GATEWAY_MODEL_DISCOVERY": "1"
  }
}
```

Replace `$POWERTOKENS_API_KEY` with your actual key before saving the file. This snippet uses `MiniMax-M3` for the main model and the Haiku, Sonnet, and Opus aliases, so every ID in the file is one that was checked against today's public catalog. The official PowerTokens Claude Code guide still uses `glm-5.2` as the default and `glm-5-turbo` for the Haiku slot. The same placeholder is left in [`claude-code/settings.json`](claude-code/settings.json) so you can copy the shape without committing a secret.

A shell-only equivalent:

```bash
export ANTHROPIC_BASE_URL="https://api.powertokens.ai"
export ANTHROPIC_AUTH_TOKEN="$POWERTOKENS_API_KEY"
export ANTHROPIC_MODEL="MiniMax-M3"
claude
```

### Verify

```bash
claude -p --model MiniMax-M3 "Reply exactly: ok"
```

Inside a session, `/status` should show the Anthropic base URL, and `/model` should let you select `MiniMax-M3` if you set it manually. Gateway model discovery can be useful, but Claude Code's discovery flow often expects IDs that contain `claude` or `anthropic`. PowerTokens IDs such as `MiniMax-M3` may not appear in the picker even when they work. Set `ANTHROPIC_MODEL` explicitly.

Some Claude Code features that depend on a claude.ai login or an Anthropic-issued key can behave differently behind a gateway, including parts of fast mode and in-product feedback. Coding over `/v1/messages` is the supported path.

### Troubleshooting

- **401 / invalid token.** The bearer token is missing or wrong. Confirm `ANTHROPIC_AUTH_TOKEN` is the PowerTokens key and that you did not leave the literal `$POWERTOKENS_API_KEY` string in `settings.json`.
- **404 or connection errors.** Check the base URL. `https://api.powertokens.ai/v1` is wrong for Claude Code. `https://api.powertokens.ai/v1/chat/completions` is the OpenAI path and will not work here.
- **Model not found, or the picker only shows Claude names.** Type the exact PowerTokens ID with `--model` or `ANTHROPIC_MODEL`. `MiniMax-M3` is not `minimax-m3`.
- **Login screen appears anyway.** For the first run, set `ANTHROPIC_AUTH_TOKEN` in your shell or in `~/.claude/settings.json`. A project-level `env` block may apply only after the trust prompt.

---

## 3. OpenCode

OpenCode takes a custom OpenAI-compatible provider in `opencode.json` or `opencode.jsonc`. The current official format, from the [Providers](https://opencode.ai/docs/providers/) and [Config](https://opencode.ai/docs/config/) docs on 17 November 2026, uses a `providers` map, a `package` field, and `settings.baseURL`.

Put the file in one of these locations:

- Project: `opencode.jsonc` or `.opencode/opencode.jsonc`
- User: `~/.config/opencode/opencode.jsonc`

OpenCode 2 still accepts the older V1 shape (`provider`, `npm`, `options`) and will normalize it. If you need a file that matches PowerTokens' current official guide, see [Older V1 format](#older-v1-format) below. New files should use the V2 format.

### Snippet

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "model": "powertokens/glm-5.3",
  "providers": {
    "powertokens": {
      "name": "PowerTokens",
      "env": ["POWERTOKENS_API_KEY"],
      "package": "@opencode/ai/providers/openai-compatible",
      "settings": {
        "baseURL": "https://api.powertokens.ai/v1"
      },
      "models": {
        "glm-5.3": {
          "name": "glm-5.3"
        },
        "MiniMax-M3": {
          "name": "MiniMax-M3"
        },
        "qwen3-max": {
          "name": "qwen3-max"
        },
        "deepseek-v3-2-251201": {
          "name": "deepseek-v3-2-251201"
        }
      }
    }
  }
}
```

A copy is in [`opencode/opencode.jsonc`](opencode/opencode.jsonc). Do not put the raw key in the file. Export `POWERTOKENS_API_KEY` in your environment, or run `/connect` in the OpenCode TUI and use the same provider ID (`powertokens`).

This path uses `POST /v1/chat/completions`. Only add text chat models. Do not add image, video, or speech models to this provider.

The official PowerTokens guide also documents a separate `@ai-sdk/anthropic` provider for `/v1/messages`. That path is optional and needs end-to-end testing on your OpenCode version. Prefer the OpenAI-compatible provider above.

### Verify

```bash
export POWERTOKENS_API_KEY="your-key"
opencode models powertokens
opencode run --model powertokens/glm-5.3 "Reply exactly: ok"
```

In the TUI, run `/models` and select `powertokens/glm-5.3`.

### Troubleshooting

- **401 / invalid token.** `POWERTOKENS_API_KEY` is unset in the same environment that launched OpenCode, or `/connect` saved a different provider ID than `powertokens`.
- **404 or provider errors.** `settings.baseURL` must be `https://api.powertokens.ai/v1`. Missing `/v1` or an extra `/chat/completions` will break the path the package appends.
- **Model not found.** Selectors are `provider/model` and are case-sensitive: `powertokens/glm-5.3` or `powertokens/MiniMax-M3`. A model must be listed under `providers.powertokens.models`.
- **Config seems ignored.** OpenCode merges several files. A project `.opencode/opencode.jsonc` overrides a same-directory `opencode.jsonc`. See the official config locations if two files disagree.

### Older V1 format

New files should use the V2 snippet above. OpenCode 2 still accepts the older V1 shape (`provider`, `npm`, `options`) and will normalize it. PowerTokens' own [opencode setup guide](https://docs.powertokens.ai/en/ecosystem-tools/opencode?utm_source=github&utm_medium=readme&utm_campaign=cookbook) still shows that V1 shape today. A copy is in [`opencode/opencode.v1.json`](opencode/opencode.v1.json).

```json
{
  "$schema": "https://opencode.ai/config.json",
  "model": "powertokens/glm-5.3",
  "provider": {
    "powertokens": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "powertokens",
      "options": {
        "baseURL": "https://api.powertokens.ai/v1",
        "apiKey": "{env:POWERTOKENS_API_KEY}"
      },
      "models": {
        "glm-5.3": {
          "name": "glm-5.3"
        },
        "MiniMax-M3": {
          "name": "MiniMax-M3"
        },
        "qwen3-max": {
          "name": "qwen3-max"
        },
        "deepseek-v3-2-251201": {
          "name": "deepseek-v3-2-251201"
        }
      }
    }
  }
}
```

Do not write the raw key into the file. Export `POWERTOKENS_API_KEY` first. The official PowerTokens guide may still show `glm-5.2` in this shape; the example here uses `glm-5.3` to match the rest of this cookbook.


---

## 4. Cherry Studio

Cherry Studio is configured in the app UI. Official desktop docs: [Custom AI Service Provider](https://cherryai.com/docs/en/pre-basic/providers/zi-ding-yi-fu-wu-shang/) and [Model Service Settings](https://cherryai.com/docs/en/pre-basic/settings/providers/).

### Where to click

1. Open **Settings** (gear icon), then **Model Provider** (some builds say **Model Services**).
2. Click **+ Add Provider** and give it a name such as `PowerTokens`.
3. Choose the OpenAI-compatible endpoint. In current desktop builds, **Endpoint settings** show OpenAI and Anthropic by default. Fill in the OpenAI Base URL. A preview of the final request path appears under the field; use that preview to confirm the path before saving.
4. Paste your API key and save.
5. Enable the provider with the switch in the upper-right corner. A disabled provider will not appear in the chat model list.
6. Click **Sync models** to fetch the catalog, or **+** to add a model ID by hand, for example `glm-5.3`.
7. Optionally click **Model Check** to test the last chat model in the list, then select `PowerTokens` / `glm-5.3` in a new chat.

### Values to paste

The API Host / OpenAI Base URL is the easy place to get a doubled or missing `/v1`. Official Cherry Studio rules:

- If the host does not end with `/` or `#`, Cherry Studio appends `/v1/chat/completions`.
- If the host ends with `/`, it appends only `chat/completions`.
- If the host ends with `#`, it uses the address as written and appends nothing.

Use one of these:

```text
Provider name:     PowerTokens
API type:          OpenAI-compatible
API key:           $POWERTOKENS_API_KEY
API Host (root):   https://api.powertokens.ai
```

`https://api.powertokens.ai` becomes `https://api.powertokens.ai/v1/chat/completions`, which is correct.

This also works, because of the trailing slash:

```text
API Host: https://api.powertokens.ai/v1/
```

Avoid `https://api.powertokens.ai/v1` with no trailing slash. Cherry Studio would append `/v1/chat/completions` and call `https://api.powertokens.ai/v1/v1/chat/completions`.

If you need to pin the full path yourself:

```text
API Host: https://api.powertokens.ai/v1/chat/completions#
```

Example model IDs to add: `glm-5.3`, `MiniMax-M3`, `qwen3-max`, `deepseek-v3-2-251201`.

A short copy of these rules is in [`cherry-studio/README.md`](cherry-studio/README.md).

### Troubleshooting

- **401 / Model Check fails.** The key is wrong, the provider is still disabled, or the model list still contains an ID the gateway does not recognize. Model Check uses the last chat model you added.
- **404 or a generic network error.** Inspect the endpoint preview. A missing or doubled `/v1` is the usual cause. Do not put `/chat/completions` on the host unless you also end the value with `#`.
- **Model missing from the chat picker.** Sync or add the exact ID, then enable the provider. Retrieved models only appear in the picker after you add them to the provider's model list.
- **Sync models fails, but chat might still work.** Model discovery and chat use different APIs. Add `glm-5.3` by hand and run Model Check on that ID.

---

## Shared troubleshooting

| Symptom | What to check |
| --- | --- |
| HTTP 401, `token_invalid` | No key, typo, or revoked key. On 17 November 2026, a missing or invalid key returned 401 on `/v1/models`, `/v1/chat/completions`, and `/v1/messages`. |
| 404 or “resource not found” | Base URL shape. OpenAI-compatible tools want `https://api.powertokens.ai/v1` and should not include `/chat/completions`. Claude Code wants `https://api.powertokens.ai` with no `/v1`. Cherry Studio follows the slash and `#` rules above. |
| Model not found | Use the exact catalog ID. `MiniMax-M3` is not `minimax-m3`. `glm-5.3` is not `GLM-5.3` in the `model` field. |
| Empty account errors | Create the key, then confirm the dashboard has Credits. Registration does not always include bonus Credits. |
| Wrong protocol | Cursor, OpenCode, and Cherry Studio should use Chat Completions. Claude Code should use Anthropic Messages. Mixing those paths is a common failure. |

Logs and usage for a given key are in the PowerTokens dashboard. If something still fails, include the request id from the error body when you write to `service@powertokens.ai` or ask in [Discord](https://discord.gg/JtgtRdhJVS).

---

## Repository layout

```text
README.md
cursor/README.md
claude-code/settings.json
opencode/opencode.jsonc
opencode/opencode.v1.json
cherry-studio/README.md
```

Keep secrets out of these files. Prefer `$POWERTOKENS_API_KEY` or OpenCode's `env` list.

Model IDs and each tool's config format change often enough that this guide should be re-checked against official docs before a public update.
