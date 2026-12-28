# DeepSeek V4.1 Flash — VS Code Custom Endpoint Setup Guide

> **TL;DR — Direct setup (no proxy).** DeepSeek's OpenAI-compatible Chat Completions endpoint is `https://api.deepseek.com/v1/chat/completions`. The `deepseek-flash` alias now serves **V4.1-Flash-1214**. A user reported a missing-reasoning error with thinking enabled; the [non-thinking workaround](#troubleshooting) has not yet been verified in VS Code.
>
> **Wire-validated 2026-11-14 on 1017**, not 1214, against the live DeepSeek API by replaying the request shapes VS Code 1.146 sends. These included a streamed 128-tool agent loop and a tool follow-up. The picker/UI pass was **not** repeated. DeepSeek now [documents](https://api-docs.deepseek.com/guides/thinking_mode/#tool-calls) reasoning-history replay as required with tools. See [harness research § 9](../research/vscode-1.146-copilot-harness.md#9-phase-3-live-provider-validation-2026-11-13) for general setup steps.
>
> **Billing:** Pay-as-you-go with peak/off-peak rates (see [pricing](#current-api-pricing)). There is also a [DeepSeek for Copilot Chat extension](https://marketplace.visualstudio.com/items?itemName=Vizards.deepseek-v4-for-copilot) route, which is the only way to get reasoning visibility and the `activate_*` tool-list preflight — see [the extension route](#alternative-the-deepseek-copilot-chat-extension).

## At a Glance

| Field            | Value                                                                          |
| ---------------- | ------------------------------------------------------------------------------ |
| Recommendation   | **Direct — no proxy**; 1214 tool-history error reported, workaround unverified |
| Vision           | ✅ Yes on `deepseek-flash`; ❌ on `deepseek-v4-pro` (text-only)                |
| Tool calling     | ✅ Yes — use `tool_choice: "auto"` (or omit it) while thinking is on           |
| Context          | 1,048,576                                                                      |
| Max output       | 393,216 (API cap); the config below declares 131,072                           |
| Supported config | `modelOptions` sampling + `supportsReasoningEffort` + `thinking: true`         |
| Endpoint         | `https://api.deepseek.com/v1/chat/completions`                                 |
| Auth             | `Authorization: Bearer $DEEPSEEK_API_KEY`                                      |

### Models

| Model             | Vision | Context   | Max output | Notes                                                                                                                       |
| ----------------- | ------ | --------- | ---------- | --------------------------------------------------------------------------------------------------------------------------- |
| `deepseek-flash`  | ✅     | 1,048,576 | 393,216    | Current Flash build (V4.1-Flash-1214) — thinking enabled by default, `reasoning_effort` `low`/`high`/`max` (default `high`) |
| `deepseek-v4-pro` | ❌     | 1,048,576 | 393,216    | Pro tier — **text-only**; accepts the image field but cannot see it, and answers as if no image was sent                    |

> `GET /v1/models` reports `context_window: 1048576`, `max_output_tokens: 393216`, and `effort.supported_levels: ["low","high","max"]` for both models. `deepseek-v4-pro` is not in the default block below; add it in the same shape if you need it.

## Quick Start

1. **Create an API key** at [platform.deepseek.com](https://platform.deepseek.com/api_keys).
2. **Edit `chatLanguageModels.json`** — add the DeepSeek block below.
3. **Set the API key** via Command Palette → **Chat: Manage Language Models** → **DeepSeek API** → **Update API Key**.
4. **Open that editor once** so the provider appears in the picker, then select **DeepSeek V4.1 Flash**.
5. **Re-pick the session target** for each new chat if you are on the Local harness.

## Setup

### 1. VS Code configuration

| OS      | Path                                                              |
| ------- | ----------------------------------------------------------------- |
| Windows | `%APPDATA%\Code\User\chatLanguageModels.json`                     |
| macOS   | `~/Library/Application Support/Code/User/chatLanguageModels.json` |
| Linux   | `~/.config/Code/User/chatLanguageModels.json`                     |

```json
{
  "name": "DeepSeek API",
  "vendor": "customendpoint",
  "apiKey": "${input:deepseekApiKey}",
  "apiType": "chat-completions",
  "models": [
    {
      "id": "deepseek-flash",
      "name": "DeepSeek V4.1 Flash",
      "url": "https://api.deepseek.com/v1/chat/completions",
      "toolCalling": true,
      "vision": true,
      "streaming": true,
      "maxInputTokens": 917504,
      "maxOutputTokens": 131072,
      "modelOptions": { "temperature": 1, "top_p": 0.95 },
      "supportsReasoningEffort": ["none", "low", "high", "max"],
      "reasoningEffortFormat": "chat-completions",
      "thinking": true
    }
  ]
}
```

> **Name the provider something other than `DeepSeek`.** If the DeepSeek Copilot extension is installed, an identical provider name hides your custom endpoint behind that extension's picker group. `DeepSeek API` avoids the collision.

> **Context budget:** `917504 + 131072 = 1048576`, the DeepSeek window (input and output combined). Only raise `maxInputTokens` by lowering `maxOutputTokens`.

> **Reasoning effort:** The list advertises `none` but does not select it. VS Code has rejected `none` in the provider-level `settings.deepseek-flash.reasoningEffort` field despite this list. See [Troubleshooting](#troubleshooting) before trying the unverified picker workaround.

> **`apiKey` must be non-empty** — the file's schema enforces `minLength: 1`, so `"apiKey": ""` shows _String is shorter than the minimum length of 1_. Use the `${input:...}` placeholder shown above and fill it through the UI (below), which rewrites it to a `${input:chat.lm.secret.<id>}` keychain reference.

### 2. API Key

1. Open the Command Palette (`Ctrl+Shift+P`).
2. Run **Chat: Manage Language Models**.
3. Find the **DeepSeek API** group → **Update API Key**.
4. Paste your DeepSeek API key.

## Notes

Unless otherwise noted, the measurements below are from **1017 on 2026-11-14** and are not validation of 1214. In particular, re-test streaming, tool loops, reasoning replay, and parallel calls before relying on them.

- **Use the documented model IDs `deepseek-flash` and `deepseek-v4-pro`.** The human-readable build label is not the API ID. DeepSeek also accepts two retired Flash aliases, but recommends `deepseek-flash` for 1214.
- **Use `tool_choice: "auto"` while thinking is on.** `required` and named-tool `tool_choice` returned **HTTP 400 `Thinking mode does not support this tool_choice`** on 1017; the [current API reference](https://api-docs.deepseek.com/api/create-chat-completion/) still documents this restriction. VS Code sends `auto` in this repo's captures. The API also supports `none`, which disables tool calling.
- **Thinking is on by default and can be turned off.** `GET /v1/models` advertises `low`/`high`/`max`; in practice `reasoning_effort` also accepts `medium`, `minimal`, and `xhigh` (clamped, not advertised), while `none` genuinely disables thinking and returns zero reasoning tokens. `thinking: {"type": "disabled"}` does the same. This differs from Kimi K2.7 (rejects `disabled`) and MiniMax M3.1 Flash (rejects `disabled`).
- **`reasoning_effort` measurably changes depth.** On a multi-step change-counting task, three runs each produced ≈1,463 reasoning tokens at `low`, ≈1,644 at `high`, and ≈3,253 at `max`. `low` also answered **wrong** (4 instead of 24) while `high`/`max` were correct — prefer `high` or `max` for coding and agent work.
- **Sampling:** on 1017, `temperature` accepted `0`, `1`, and `1.5`, `top_p` had to be in `(0, 1.0]`, and `n` had to be exactly `1`. The [current API docs](https://api-docs.deepseek.com/guides/thinking_mode/) say temperature has no effect in thinking mode; Flash's `top_p` is clamped to at least `0.95` in thinking mode and fixed at `1.0` otherwise. Presence and frequency penalties are deprecated and ineffective.
- **Output caps:** `max_tokens` valid range is `[1, 393216]`; `max_completion_tokens` is also accepted, and sending both together is fine. On 1.146 `maxOutputTokens` reaches the wire as `max_completion_tokens` only for `thinking: true` entries — which this block is.
- **Reasoning replay is a compatibility risk.** A 1017 tool-loop follow-up returned 200 with and without `reasoning_content` on the assistant tool-call message. However, the [current thinking-mode guide](https://api-docs.deepseek.com/guides/thinking_mode/#tool-calls) requires full replay of prior reasoning on requests carrying `tools` and warns of HTTP 400 otherwise. A user reported this error on 2026-12-29 using the direct `deepseek-flash` endpoint with high effort. No outbound request was captured, so the exact missing history and responsible component are unknown.
- **Streaming includes everything VS Code needs:** `reasoning_content` deltas, `tool_calls` deltas, `finish_reason`, and a usage chunk when `stream_options.include_usage` is set.
- **Vision accepts data URLs only in practice.** A base64 `data:image/png;…` URL was read correctly on `deepseek-flash` ("Red" for a solid red image); a public HTTPS image URL failed with `Failed to download image from …`. `deepseek-v4-pro` accepts the image field but is text-only and answers as if no image was sent.
- **Only four message roles exist:** `system`, `user`, `assistant`, `tool`. A `developer` role returns **HTTP 422** (`unknown variant 'developer'`). VS Code sends exactly the four supported roles, so this is a constraint for non-VS Code clients, not for the picker path.
- **Unknown top-level fields are ignored, not rejected** — the API is lenient about extra keys, which is why a dropped `requestBody` never breaks the request.
- **No proxy was needed for 1017 thinking control.** The five-turn agent loop worked with thinking on in the November test, and the effort level reaches the wire through `supportsReasoningEffort` + `reasoningEffortFormat: "chat-completions"`. Whether 1214 works with the same VS Code reasoning history needs revalidation.
- **Context caching is automatic** — `usage.prompt_cache_hit_tokens` / `prompt_cache_miss_tokens` and `usage.prompt_tokens_details.cached_tokens` report it.

## Current build

The current API model ID and build are:

| API model        | Current version          | Update                               | Context | Modality                   | Parameters                               |
| ---------------- | ------------------------ | ------------------------------------ | ------- | -------------------------- | ---------------------------------------- |
| `deepseek-flash` | DeepSeek-V4.1-Flash-1214 | December 14, 2026; current API build | 1M      | Text + image in / text out | Sparse MoE; 8B input / 16B output active |

The [DeepSeek API pricing page](https://api-docs.deepseek.com/quick_start/pricing) confirms that `deepseek-flash` now serves **DeepSeek-V4.1-Flash-1214** with unchanged API calls. Do not add the version suffix to the API request or the extension override.

DeepSeek's [December 14 release note](https://api-docs.deepseek.com/news/news261214/) reports improved agentic benchmarks and parallel tool calls at comparable output lengths. The [open weights](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214) are MIT-licensed. Computer use needs a compatible client, tools, and permissions; it is **not** enabled by this VS Code model configuration. See [DeepSeek's computer-use guide](https://api-docs.deepseek.com/guides/computer_use/). Parallel tool execution in this VS Code setup is also unverified.

## Alternative: the DeepSeek Copilot Chat extension

DeepSeek V4.1 Flash is also available through the extension-only provider. It appears in `chatLanguageModels.json` as `vendor: "deepseek"` (not `customendpoint`) and is configured through the extension's own settings block. The sections below document that route; [benchmarks](#benchmarks) and [pricing](#current-api-pricing) apply to both routes.

### Model ID overrides

The extension's `deepseek-copilot.modelIdOverrides` setting changes the upstream API model ID while keeping the normal DeepSeek entry in the Copilot model picker. The current official DeepSeek Chat Completions API accepts `deepseek-flash`, so map the extension's logical Flash entry to that canonical ID.

> **Warning:** Do **not** use the human-readable version label as a model ID. `DeepSeek-V4.1-Flash-1017` is a version string, not a valid `model` field; use `deepseek-flash`. Sending a version-suffixed ID to `https://api.deepseek.com` returns **HTTP 400** — measured 2026-11-14: `The supported API model names are deepseek-flash, deepseek-v4-pro, but you passed DeepSeek-V4.1-Flash-1017.`

Only add an override when the configured `deepseek-copilot.baseUrl` expects a different model name (e.g., a third-party proxy). The left-hand key is the extension's logical model key; it is not an arbitrary picker label. The right-hand value is sent verbatim as the provider's `model` field.

Select the **DeepSeek V4.1 Flash** entry in Copilot Chat after reloading the window. The picker may still display the family name without the build suffix; that is expected. The override is not a model registration or a way to add a new picker entry.

## Benchmarks

DeepSeek's [model card](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214) reports the following results; these are vendor runs, not independent AA scores:

| Benchmark                   |  1214 |  1017 |
| --------------------------- | ----: | ----: |
| Terminal-Bench 4.1          | 61.1% | 39.2% |
| Terminal-Bench Science 0.1  | 46.5% | 11.3% |
| SWE-sweep                   | 13.1% |  4.9% |
| OSWorld V2.1 offline subset | 83.3% | 74.9% |
| THU-ResearchMath            | 65.7% | 42.7% |

Coding-agent evaluations used the Claude Code harness; OSWorld used 82 offline tasks, and ResearchMath is a private 65-problem set. [Artificial Analysis](https://artificialanalysis.ai/models/deepseek-v4-1-flash) scores **1214 at 41** on its Intelligence Index v5.0.2 at `max` effort, versus [32 for 1017](https://artificialanalysis.ai/models/deepseek-v4-1-flash-1017) (read December 16). Its independent runs scored 53.0% on Terminal-Bench 4.1 and 30.5% on Science 0.1; see [benchmark comparisons](../benchmarks.md).

## Current API pricing

DeepSeek switched to peak/off-peak rates at **16:00 UTC on August 16, 2026**. Prices below are USD per 1M tokens. Peak hours are **01:00-04:00 and 06:00-10:00 UTC, Monday-Friday excluding Chinese public holidays**; all other hours, including weekends and those holidays, are off-peak.

| API model        | Cache hit                     | Cache miss                  | Output                      |
| ---------------- | ----------------------------- | --------------------------- | --------------------------- |
| `deepseek-flash` | $0.003 off-peak / $0.006 peak | $0.15 off-peak / $0.30 peak | $0.60 off-peak / $1.20 peak |

The 1214 build keeps these rates unchanged. See the [official Models & Pricing page](https://api-docs.deepseek.com/quick_start/pricing) for the live rates and concurrency limits.

## Tool-list stabilization — extension route (`experimental.stabilizeToolList`)

`deepseek-copilot.experimental.stabilizeToolList` (default `false`) gates an `activate_*` tool **preflight pass** that runs only on tool-calling (agent-mode / MCP) requests. Verified against extension `0.6.2` source: the flag is read in `out/provider/index.js` and only branches inside `out/provider/tools/flow.js` (`if (!stabilizeToolList) { … return }`).

- **When on**, the extension runs a tool-list stabilization / `activate_*` preflight that keeps the offered tool schema set stable across turns. This targets **HTTP 400 errors during agent/tool loops**, where a changing tool list confuses the model.
- **When off**, the preflight pass is skipped entirely.
- **Plain chat (no tools) never triggers the flag** — it is inert and has no effect (and no cost) on non-tool requests. It neither causes nor fixes plain-chat 400s such as the invalid model-ID case above.

Recommendation: leave it `true` if you use **agent mode or MCP tools** with DeepSeek V4.1 Flash; it is harmless to keep for plain-chat-only use, and safe to remove if you never invoke tools.

## Troubleshooting

### Custom endpoint

1. **Model missing from the picker** — open **Chat: Manage Language Models** once in the window, then re-check. If the DeepSeek extension is installed, make sure your provider block is not also named `DeepSeek`; rename it (`DeepSeek API`) to escape the extension's picker group.
2. **401 / 403** — set the key through **Chat: Manage Language Models → Update API Key**. A literal `apiKey` in `chatLanguageModels.json` is not sent; VS Code sends an empty `Bearer` token.
3. **400 listing the supported model names** — you used a version label such as `DeepSeek-V4.1-Flash-1214`. Use `deepseek-flash` or `deepseek-v4-pro`.
4. **400 `Thinking mode does not support this tool_choice`** — something is forcing `required` or a named tool. Keep `tool_choice` at `auto`, or disable thinking.
5. **`top_p` / `n` rejected** — `top_p` must be in `(0, 1.0]` and `n` must be exactly `1`.
6. **Image ignored** — use `deepseek-flash` (not the text-only `deepseek-v4-pro`) and attach a base64 data URL; public image URLs fail with `Failed to download image from …`.
7. **422 `unknown variant 'developer'`** — a non-VS Code client sent a `developer` role. Only `system`, `user`, `assistant`, and `tool` are accepted.
8. **400 `reasoning_content ... must be passed back to the API`** — DeepSeek requires previous assistant reasoning in requests carrying `tools`, even for previous assistant turns without tool calls. The error may appear inside a 502 retry message. As an **unverified workaround**, the config above advertises `none` for selection in a model effort picker; start a new chat and verify that the outgoing request actually contains `"reasoning_effort": "none"`. Disabling thinking may reduce answer quality. VS Code reported that `settings.deepseek-flash.reasoningEffort: "none"` was invalid (accepted values: `low`, `high`, `max`) even with `none` in the model's advertised list; omit that provider-level setting if this occurs. A picker selection or a Copilot-harness `thinkingLevel` of `none` is not proof that the wire value is sent. `thinking: true` is VS Code metadata, not a provider request-body toggle, and `requestBody` is dropped on VS Code 1.146. To retain thinking, the client must replay the required history; see the [provider guidance](https://api-docs.deepseek.com/guides/thinking_mode/#tool-calls).

### Extension route

1. Confirm the extension is installed and update it if the setting is not recognized. The setting is owned by `Vizards.deepseek-v4-for-copilot`.
2. Use the exact setting name and point the Flash entry at `deepseek-flash`:
   `deepseek-copilot.modelIdOverrides`.
3. Reload VS Code after changing the setting (`Developer: Reload Window`).
4. Verify the extension's `deepseek-copilot.baseUrl` points at the compatible provider or proxy. An override changes only the model ID; it does not change the endpoint, authentication, request format, or model capabilities.
5. For HTTP 400 errors during agent mode or MCP/tool use, enable the extension's tool-list compatibility option:
   `deepseek-copilot.experimental.stabilizeToolList: true` (see **Tool-list stabilization — extension route** above). This does **not** help plain-chat 400s — those are usually an invalid `model` ID (see the override warning above).
6. Enable the extension's diagnostic mode (`deepseek-copilot.debugMode: "verbose"`) or inspect its request dump to confirm the outbound request's `model` field. The canonical current Flash value should read `"model":"deepseek-flash"`. If a 400 persists with a valid model ID, the remaining cause is request-shape compatibility or authorization — capture the full request body via the dump and compare against the [Chat Completions schema](https://api-docs.deepseek.com/api/create-chat-completion).

The extension's published settings documentation is authoritative for these settings. Its default model-ID map may change between releases, so do not copy an old default blindly.
