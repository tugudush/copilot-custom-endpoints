# Kimi (Moonshot) — VS Code Custom Endpoint Setup Guide

> **TL;DR — Recommended: Proxy (required).** Kimi K3.1 Pro and K3.2 Flash need the local proxy. Both are always-thinking and use `reasoning_effort` (not the `thinking` parameter) while the proxy enforces Kimi's fixed sampling constraints. Direct VS Code → Moonshot fails on both plain chat and tool turns — re-probed live on 2026-11-23, still true on VS Code 1.147 (see [Notes](#notes)).
>
> **🆕 Kimi K3.2 Flash** (released December 21, 2026) is Moonshot's first Flash-tier model — 1M context, native image + video input, always-thinking with five `reasoning_effort` levels (`low` / `medium` / `high` / `xhigh` / `max`, default `max`), and flat **$0.30 / $0.006 cached / $1.20** per 1M pricing. AA Intelligence Index **44** at `max` effort (v5.1.1) — level with K3.1 Pro's launch score — but very verbose at `max` (297K output tokens per AA task vs 81K for K3.1 Pro), so use `high` or lower for everyday work. Runs through the same local proxy; not yet wire-tested or validated in VS Code.
>
> **Kimi K3.1 Pro** (released October 23, 2026) remains the flagship — a 3T-class model with 1M context and AA Intelligence Index **46** (v5.0.2). Always-thinking with `reasoning_effort` `low` / `high` / `max` (default `max`). Open weights promised by November 4, 2026.
>
> **🆕 Alternative:** On the **Kimi Coding tier** (`kimi.com/code/console`), the [**Moonshot LM Provider**](https://marketplace.visualstudio.com/items?itemName=DenizhanDaklr.kimi-lm-provider) extension offers zero-proxy setup with reasoning visibility. **Not compatible with Pay-as-You-Go** keys from `platform.kimi.ai`. See [the extension comparison](../research/kimi-vscode-extension.md).

## At a Glance

| Field          | Value                                                                                          |
| -------------- | ---------------------------------------------------------------------------------------------- |
| Recommendation | **Proxy required** (local on `:3457`) — direct VS Code → Moonshot fails (re-probed 2026-11-23) |
| Billing        | **Pay-as-You-Go only** — no subscription                                                       |
| Vision         | ✅ Yes                                                                                         |
| Tool calling   | ✅ Yes                                                                                         |
| Context        | _see Models table_                                                                             |
| Max output     | _see Models table_                                                                             |
| Endpoint       | `https://api.moonshot.ai/v1/chat/completions`                                                  |
| Proxy endpoint | `http://127.0.0.1:3457/v1/chat/completions`                                                    |
| Auth           | `Authorization: Bearer $KIMI_API_KEY`                                                          |

> **Live-validated 2026-11-13** (VS Code 1.146, both harnesses): plain chat plus a multi-step tool loop returned HTTP 200 on both turns through the local proxy, and the follow-up request **replayed
> `reasoning_content` on the assistant tool-call message** — the first direct evidence of reasoning replay on a custom endpoint.
> `reasoning_effort: "high"` and `max_completion_tokens: 131072` reached Moonshot. Copilot sends 128 tools and Local sends 57; vision and long-context compaction were not tested. See [harness research § 9](../../research/vscode-1.146-copilot-harness.md#9-phase-3-live-provider-validation-2026-11-13).

### Models

| Model                     | Vision | Context | Max output      | Notes                                                                                                                                                       |
| ------------------------- | ------ | ------- | --------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `kimi-k3.1-pro`           | ✅ Yes | 1M      | 131072 (1M max) | **Flagship.** 3T class. Always-thinking, uses `reasoning_effort` (not `thinking`). AA Index **46** (v5.0.2).                                                |
| `kimi-k3.1-pro-highspeed` | ✅ Yes | 1M      | 131072          | 2–3× faster SKU of K3.1 Pro; same capabilities at a higher per-token price.                                                                                 |
| `kimi-k3.2-flash`         | ✅ Yes | 1M      | 131072 (1M max) | **Flash tier** (Dec 21, 2026). Text, image, and video input. Always-thinking, five effort levels. AA Index **44** at `max` (v5.1.1); very verbose at `max`. |

> This guide documents the K3.1 Pro and K3.2 Flash setups. Deprecated K2 ids (`kimi-k2-0905-preview`, `kimi-k2-turbo-preview`, `kimi-k2-thinking`, etc.) were discontinued May 25, 2026, and Moonshot plans to retire the remaining K2 series by the end of December 2026.

## Quick Start

1. **Start the proxy** — `npm run proxy:kimi` (or `npx copilot-custom-endpoint kimi` standalone).
2. **Edit `chatLanguageModels.json`** — add the Kimi block below (it declares both K3.1 Pro and K3.2 Flash).
3. **Set your Moonshot API key** via Command Palette → **Chat: Manage Language Models**.
4. **Configure the Utility Small Model** — Open Settings → search **"Chat: Utility Small Model"** → pick your fastest model (e.g., DeepSeek V4.1 Flash or MiMo V2.6 Flash). [Why?](../../README.md#4-configure-the-utility-small-model)
5. **Restart VS Code** and pick "Kimi K3.1 Pro" or "Kimi K3.2 Flash".

## Setup

### 1. VS Code configuration

| OS      | Path                                                              |
| ------- | ----------------------------------------------------------------- |
| Windows | `%APPDATA%\Code\User\chatLanguageModels.json`                     |
| macOS   | `~/Library/Application Support/Code/User/chatLanguageModels.json` |
| Linux   | `~/.config/Code/User/chatLanguageModels.json`                     |

```json
{
  "name": "Kimi",
  "vendor": "customendpoint",
  "apiKey": "${input:kimiApiKey}",
  "apiType": "chat-completions",
  "models": [
    {
      "id": "kimi-k3.1-pro",
      "name": "Kimi K3.1 Pro (Custom Endpoint)",
      "url": "http://127.0.0.1:3457/v1/chat/completions",
      "modelOptions": { "temperature": 1, "top_p": 0.95 },
      "supportsReasoningEffort": ["low", "high", "max"],
      "reasoningEffortFormat": "chat-completions",
      "thinking": true,
      "toolCalling": true,
      "vision": true,
      "streaming": true,
      "maxInputTokens": 917504,
      "maxOutputTokens": 131072
    },
    {
      "id": "kimi-k3.2-flash",
      "name": "Kimi K3.2 Flash (Custom Endpoint)",
      "url": "http://127.0.0.1:3457/v1/chat/completions",
      "modelOptions": { "temperature": 1, "top_p": 0.95 },
      "supportsReasoningEffort": ["low", "medium", "high", "xhigh", "max"],
      "reasoningEffortFormat": "chat-completions",
      "thinking": true,
      "toolCalling": true,
      "vision": true,
      "streaming": true,
      "maxInputTokens": 917504,
      "maxOutputTokens": 131072
    }
  ]
}
```

> **Context budget:** `917504 + 131072 = 1048576`, the K3.1 Pro / K3.2 Flash window (input and output combined). VS Code uses that sum as the model's total context, so only raise `maxInputTokens` by lowering `maxOutputTokens`.

> **K3.1 Pro note:** `requestBody` is **not forwarded** on VS Code 1.146 (measured on both harnesses), so `max_tokens` and a `reasoning_effort` entry in the config have no effect. `modelOptions` handles sampling, and the `supportsReasoningEffort` metadata above adds the **Thinking Effort** picker so you can lower effort without editing JSON. K3.1 Pro is always-thinking and very verbose (150M tokens generated on the AA Intelligence Index evaluation versus an 87M median); the API default for `max_completion_tokens` is 131072 and can go up to 1048576, but reasoning tokens inflate response size — monitor usage. Because this entry declares `thinking: true`, `maxOutputTokens` **is** forwarded as `max_completion_tokens` (measured: 131072 reached Moonshot), so lower that value to cap output; entries without the `thinking` metadata do not get this forwarding.

> **K3.2 Flash note:** same forwarding caveat — `requestBody` is dropped, `modelOptions` handles sampling, and `supportsReasoningEffort` adds the **Thinking Effort** picker. K3.2 Flash accepts five effort levels (`low` / `medium` / `high` / `xhigh` / `max`, default `max`); Moonshot recommends `low`–`high` for everyday work because `max` overthinks, and AA measured 297K output tokens per task at `max`. It is always-thinking and rejects the `thinking` parameter. The setup is documented from the [K3.2 Flash quickstart](https://platform.kimi.ai/docs/guide/kimi-k3-2-flash-quickstart) and has **not** yet been wire-tested through the proxy or validated in VS Code.

### 2. API key

Kimi is **Pay-as-You-Go only** — no subscription. A single Open Platform API key covers all models. Recharge at `platform.kimi.ai/console`.

1. Open the Command Palette (`Ctrl+Shift+P`).
2. Run **Chat: Manage Language Models**.
3. Find the **Kimi** group → **Update API Key**.
4. Paste your Moonshot / Kimi Platform API key.

> **`apiKey` must be non-empty** — the file's schema enforces `minLength: 1`, so `"apiKey": ""` shows _String is shorter than the minimum length of 1_. Use the `${input:...}` placeholder shown above and set it through the Language Models UI, which rewrites it to a `${input:chat.lm.secret.<id>}` keychain reference. Kimi Platform (formerly Moonshot) rebranded to `platform.kimi.ai` in 2026 — `api.moonshot.ai` still resolves and the proxy targets it unchanged.

## Local Proxy

The `proxy/kimi-proxy.mjs` is **required** for Kimi — K2/K3-family sampling constraints and tool-turn thinking behaviour cannot be satisfied by VS Code's direct path. **Re-probed 2026-11-23:** Moonshot still rejects VS Code's raw sampling (`temperature: 0.1` → 400), and `modelOptions: { "temperature": 1 }` alone is not enough — `top_p: 0.95` must be set too. The snippet above sets both as defense-in-depth, but the proxy stays the recommended (and live-validated) route because K2.x tool turns additionally need a per-turn `thinking: disabled` that no config field can express. See [Quick Start](#quick-start) for the launch command.

| Setting      | Value                                                 |
| ------------ | ----------------------------------------------------- |
| Script       | `proxy/kimi-proxy.mjs`                                |
| Listen URL   | `http://127.0.0.1:3457/v1/chat/completions`           |
| Health check | `curl http://127.0.0.1:3457/healthz`                  |
| Start        | `npm run proxy:kimi` (or `node proxy/kimi-proxy.mjs`) |
| Help         | `node proxy/kimi-proxy.mjs --help`                    |

### Environment variables

Set in `.env` at the repo root (the proxy `import 'dotenv/config'` automatically).

| Variable                                    | Default                                       | Purpose                                                 |
| ------------------------------------------- | --------------------------------------------- | ------------------------------------------------------- |
| `KIMI_PROXY_PORT`                           | `3457`                                        | Local listen port                                       |
| `KIMI_UPSTREAM_URL`                         | `https://api.moonshot.ai/v1/chat/completions` | Upstream Moonshot endpoint                              |
| `KIMI_PROXY_FORCE_TEMPERATURE`              | `1`                                           | Temperature for thinking-mode requests                  |
| `KIMI_PROXY_FORCE_NON_THINKING_TEMPERATURE` | `0.6`                                         | Temperature when thinking is disabled (tool requests)   |
| `KIMI_PROXY_FORCE_TOP_P`                    | `0.95`                                        | `top_p` forced into request body                        |
| `KIMI_PROXY_DISABLE_THINKING_WITH_TOOLS`    | `1`                                           | Force `thinking={"type":"disabled"}` when tools present |
| `KIMI_PROXY_LOG`                            | `debug_log/kimi-proxy.ndjson`                 | Redacted NDJSON log path                                |

### What the proxy does

- Forwards your `Authorization` header upstream.
- Rewrites plain-chat requests to `temperature: 1`, `top_p: 0.95`.
- For **K2.5 / K2.6**: rewrites tool-enabled requests to `thinking: { type: "disabled" }`, `temperature: 0.6`, `top_p: 0.95`. Tool activity means a `"tool"`-role message in history or a non-default `tool_choice`; a `tools` array alone, or `tool_choice: "none"`, is treated as plain chat.
- For **K3.1 Pro and K3.2 Flash**: keeps thinking enabled (always-thinking, uses `reasoning_effort`, not `thinking`); rewrites to `temperature: 1`, `top_p: 0.95`. Does **not** inject a `thinking` block — the K3 family rejects it. Every `kimi-k3*` slug is handled this way, including `kimi-k3.1-pro`, `kimi-k3.1-pro-highspeed`, and `kimi-k3.2-flash`.
- Preserves streaming responses (SSE).
- Writes redacted request summaries to `debug_log/kimi-proxy.ndjson`.

## Notes

- **Kimi K3.2 Flash** (released December 21, 2026) is Moonshot's first Flash-tier model, built for high-volume, latency-sensitive execution and paired with K3.1 Pro as an orchestrator: 1M context (`1,048,576`), native text + image + video input (video via `ms://<file-id>` file ids, same as K3.1 Pro). Always-thinking — chain-of-thought **cannot** be disabled (HTTP 400); `reasoning_effort` supports **five** levels: `low` / `medium` / `high` / `xhigh` / `max` (default `max`). Moonshot recommends `low`–`high` for everyday work because `max` overthinks; AA measured **297K output tokens per Intelligence Index task** at `max` versus 81K for K3.1 Pro. Do **not** send `thinking` — K3.2 Flash does not support it. `tool_choice` supports `auto`, `none`, and `required` (the quickstart uses `required` for the first tool turn). `max_completion_tokens` defaults to 131072 and can go up to 1048576. Sampling is fixed at `temperature=1`, `top_p=0.95`, `n=1`, zero penalties — the proxy's enforced `1` / `0.95` are the only accepted values. AA Intelligence Index **44** at `max` effort (v5.1.1; 41 `xhigh`, 39 `high`, 33 `medium`, 28 `low`). See the [K3.2 Flash quickstart](https://platform.kimi.ai/docs/guide/kimi-k3-2-flash-quickstart) and [model parameter reference](https://platform.kimi.ai/docs/api/models-overview).
- **Kimi K3.1 Pro** (released October 23, 2026) is the current flagship: 3T class, 1M context, with substantially larger post-training compute, open weights promised by November 4, 2026. Always-thinking — chain-of-thought **cannot** be disabled; tune depth with `reasoning_effort` (`low` / `high` / `max`, default `max`). Do **not** send the K2.x `thinking` parameter. `tool_choice` supports `auto`, `required`, and named tools. `max_completion_tokens` defaults to 131072 and can go up to 1048576. Sampling is fixed at `temperature=1`, `top_p=0.95`, `n=1`, `presence_penalty=0`, `frequency_penalty=0` — the proxy's enforced `1` / `0.95` are the only accepted values. Vision supports text + image plus video via `ms://<file-id>` URLs; public image URLs are rejected, so pass base64 or an uploaded file id. See the [K3.1 Pro quickstart](https://platform.kimi.ai/docs/guide/kimi-k3-1-pro-quickstart).
- **Kimi Platform rebranding:** the Kimi Platform (formerly Moonshot) rebranded to `platform.kimi.ai` in 2026 — `api.moonshot.ai` still resolves and the proxy targets it unchanged.
- **`tool_choice`:** K3.1 Pro and K3.2 Flash support `auto`, `required`, and named tools (K3.2 Flash also documents `none`). The proxy preserves the value and only enforces temperature/top_p.
- **K3.2 Flash validation status:** the setup above follows Moonshot's published parameters (API docs updated 2026-12-29) but has **not** been wire-tested through the proxy or verified in VS Code. The proxy needs no code change — its `kimi-k3` prefix already covers `kimi-k3.2-flash`.
- **Direct-path re-probe (2026-11-23):** five one-shot requests against the live `kimi-k3.1-pro` endpoint replaying VS Code's measured request shapes: raw sampling (`temperature: 0.1`, `top_p: 1`) → 400 `invalid temperature: only 1 is allowed` (same with a `tools` array); `modelOptions: { "temperature": 1 }` with `top_p: 1` → 400 `invalid top_p: only 0.95 is allowed`; proxy-equivalent sampling (`temperature: 1`, `top_p: 0.95`) → 200 on both a plain-chat and a tool-shaped turn. VS Code 1.147 (November 18, 2026) added no `requestBody`/`extraBody` passthrough — [microsoft/vscode#329215](https://github.com/microsoft/vscode/pull/329215) is still open — so nothing in the harness transition removes the need for the proxy. Revisit if `extra_body` support ships.
- **Do not send `thinking`:** K3.1 Pro rejects the legacy K2.x `thinking` parameter — use `reasoning_effort` at the top level of the request body instead.

## Troubleshooting

| Symptom                                                      | Likely cause                                         | Fix                                                           |
| ------------------------------------------------------------ | ---------------------------------------------------- | ------------------------------------------------------------- |
| "Connection refused" on chat                                 | Proxy not running                                    | `npm run proxy:kimi`                                          |
| `invalid temperature: only 1 is allowed`                     | Direct path without proxy                            | Use the proxy                                                 |
| `invalid top_p: only 0.95 is allowed`                        | Direct path, or `modelOptions` missing `top_p: 0.95` | Use the proxy (it forces both values)                         |
| `thinking is enabled but reasoning_content is missing`       | Tool turn with thinking on                           | Verify `KIMI_PROXY_DISABLE_THINKING_WITH_TOOLS=1`             |
| `unsupported parameter: thinking` with K3.1 Pro / K3.2 Flash | K3 models don't accept `thinking`                    | Use `reasoning_effort` instead; proxy detects the model       |
| Reasoning can't be turned off                                | K3.1 Pro / K3.2 Flash always think                   | Set `reasoning_effort` to `low` instead                       |
| Very long responses or slow turns on K3.2 Flash              | `reasoning_effort` left at the `max` default         | Pick `high`, `medium`, or `low` in the Thinking Effort picker |
| Model not in VS Code picker                                  | Config not reloaded                                  | Restart VS Code                                               |
| `tool_choice=required` rejected (K2.x)                       | Model limitation                                     | Use `auto` only for K2.x; K3.1 Pro supports `required`        |

## Pricing

For the cross-provider comparison, see [docs/pricing.md](../pricing.md). Moonshot direct platform rates:

| Model             | Input (cache miss) | Cached input | Output      |
| ----------------- | ------------------ | ------------ | ----------- |
| `kimi-k3.1-pro`   | $2.00 / 1M         | $0.20 / 1M   | $10.00 / 1M |
| `kimi-k3.2-flash` | $0.30 / 1M         | $0.006 / 1M  | $1.20 / 1M  |

> Both models use flat pricing (no tiering by context length), and caching is automatic for repeated prefixes — a 90% discount on cached input for K3.1 Pro and **98%** for K3.2 Flash. Cache writes are billed separately by TTL (5 minutes / 1 hour): for K3.2 Flash, $0.30 / 1M (5m) and $0.60 / 1M (1h) versus $0.30 uncached input. The `kimi-k3.1-pro-highspeed` SKU costs more than K3.1 Pro. Check the [official pricing table](https://platform.kimi.ai/docs/pricing/chat) for current write rates and the Highspeed rate.
>
> K3.2 Flash's $0.30 / $1.20 rates match DeepSeek V4.1 Flash's peak tier, but its verbosity at `max` effort cuts the real-world savings: AA measured 297K output tokens per task at `max`, so cost per finished task depends heavily on the effort level you pick.
