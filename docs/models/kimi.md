# Kimi (Moonshot) — VS Code Custom Endpoint Setup Guide

> **TL;DR — Direct for K3.2 Flash (no proxy needed) on VS Code 1.151+.** On **VS Code 1.151.1** (re-verified 2026-12-31), entries with `"thinking": true` no longer send `temperature`, and Moonshot now accepts omitted `temperature`/`top_p` and tool follow-ups without `reasoning_content` — so **Kimi K3.2 Flash** works **directly** against `https://api.moonshot.ai/v1/chat/completions` with zero local servers. **K3.1 Pro** also works direct on 1.151.1 if `modelOptions.top_p` stays `0.95` (its `top_p` is still server-locked). The **local proxy is now optional** — only needed for K2.x tool-turn thinking suppression or custom rewrites.
>
> **Primary model: Kimi K3.2 Flash** (`kimi-k3.2-flash`, released December 21, 2026) — Moonshot's first Flash-tier model: 1M context, native image + video input, five `reasoning_effort` levels (`low` / `medium` / `high` / `xhigh` / `max`, server default `max`), and flat **$0.30 / $0.006 cached / $1.20** per 1M pricing. AA Intelligence Index **44** at `max` (v5.1.1) — but very verbose at `max` (297K output tokens per AA task vs 81K for K3.1 Pro), so use **`high` or `low`** for everyday work. **Live-validated in VS Code 1.151.1 on 2026-12-31** (chat + multi-step tool loop, HTTP 200, `reasoning_effort` forwarded).
>
> **Kimi K3.1 Pro** (released October 23, 2026) remains the flagship — 3T class, 1M context, AA Intelligence Index **46** (v5.0.2), `reasoning_effort` `low` / `high` / `max` (default `max`). Use it as the orchestrator for hard planning and review while K3.2 Flash handles execution.
>
> **Alternative extension:** On the **Kimi Coding tier** (`kimi.com/code/console`), the [**Moonshot LM Provider**](https://marketplace.visualstudio.com/items?itemName=DenizhanDaklr.kimi-lm-provider) extension offers zero-proxy setup with reasoning visibility. **Not compatible with Pay-as-You-Go** keys from `platform.kimi.ai`. See [the extension comparison](../research/kimi-vscode-extension.md).

## At a Glance

| Field          | Value                                                                                                                            |
| -------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| Recommendation | **Direct (no proxy)** for K3.2 Flash and K3.1 Pro on VS Code 1.151.1+; proxy optional (see [Local Proxy](#local-proxy-optional)) |
| Billing        | **Pay-as-You-Go only** — no subscription                                                                                         |
| Vision         | ✅ Yes (text + image; video via API `ms://<file-id>` or base64)                                                                  |
| Tool calling   | ✅ Yes                                                                                                                           |
| Context        | 1M (`1,048,576` input + output combined)                                                                                         |
| Max output     | 131072 default (`max_completion_tokens` up to 1,048,576)                                                                         |
| Endpoint       | `https://api.moonshot.ai/v1/chat/completions`                                                                                    |
| Proxy endpoint | `http://127.0.0.1:3457/v1/chat/completions` (optional)                                                                           |
| Auth           | `Authorization: Bearer $KIMI_API_KEY`                                                                                            |

> **Validation record (2026-12-31, VS Code 1.151.1):** K3.2 Flash ran live in VS Code agent chat through the local proxy on `:3457` — plain and tool-enabled turns returned HTTP 200 SSE with `reasoning_effort: "high"` and `max_completion_tokens: 131072` forwarded, and `temperature` was **absent** (`incomingTemperature: null`). Separately, the exact direct-path request shapes below were probed straight against `api.moonshot.ai` (plain chat, `tool_choice: "auto"` tool turns, follow-ups with and without `reasoning_content`, and sampling edge cases) and returned HTTP 200. The direct URL was not separately re-run through the VS Code picker UI. Vision and 1M-context compaction remain untested.

### Models

| Model                     | Vision | Context | Max output      | Direct on 1.151.1?            | Notes                                                                                                  |
| ------------------------- | ------ | ------- | --------------- | ----------------------------- | ------------------------------------------------------------------------------------------------------ |
| `kimi-k3.2-flash`         | ✅ Yes | 1M      | 131072 (1M max) | **Yes** (omit `modelOptions`) | **Primary.** Text, image, video. Five effort levels. `top_p` flexible; AA Index **44** at `max`.       |
| `kimi-k3.1-pro`           | ✅ Yes | 1M      | 131072 (1M max) | **Yes** (keep `top_p: 0.95`)  | **Flagship.** 3T class. Three effort levels (`low`/`high`/`max`); `top_p` locked at `0.95`. AA **46**. |
| `kimi-k3.1-pro-highspeed` | ✅ Yes | 1M      | 131072          | Same as K3.1 Pro              | 2–3× faster SKU of K3.1 Pro; same capabilities at a higher per-token price.                            |

> Deprecated K2 ids (`kimi-k2-0905-preview`, `kimi-k2-turbo-preview`, `kimi-k2-thinking`, etc.) were discontinued May 25, 2026, and Moonshot plans to retire the remaining K2 series by the end of December 2026. K2.5/K2.6 still benefit from the proxy on tool turns.

## Quick Start (Direct — No Proxy)

1. **Edit `chatLanguageModels.json`** — add the Kimi block below (K3.2 Flash primary, K3.1 Pro included). **No proxy needs to be running.**
2. **Set your Moonshot API key** via Command Palette → **Chat: Manage Language Models** (paste into **Kimi → Update API Key**).
3. **Keep Copilot's utility models** (with a GitHub Copilot token, VS Code uses them automatically). Only if you run BYOK without Copilot sign-in, set **Chat: Utility Model** / **Chat: Utility Small Model** to a non-Kimi model — the harness's BYOK utility path sends `temperature: 0.1`, which Moonshot rejects. [Why?](../../README.md#4-configure-the-utility-small-model)
4. **Restart VS Code** and pick **Kimi K3.2 Flash**. Open **Thinking Effort** and pick `high` (recommended) or `low` — avoid leaving it on `max` for routine tasks.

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
      "id": "kimi-k3.2-flash",
      "name": "Kimi K3.2 Flash",
      "url": "https://api.moonshot.ai/v1/chat/completions",
      "supportsReasoningEffort": ["low", "medium", "high", "xhigh", "max"],
      "reasoningEffortFormat": "chat-completions",
      "thinking": true,
      "toolCalling": true,
      "vision": true,
      "streaming": true,
      "maxInputTokens": 917504,
      "maxOutputTokens": 131072
    },
    {
      "id": "kimi-k3.1-pro",
      "name": "Kimi K3.1 Pro",
      "url": "https://api.moonshot.ai/v1/chat/completions",
      "modelOptions": { "top_p": 0.95 },
      "supportsReasoningEffort": ["low", "high", "max"],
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

> **Why no `modelOptions` on K3.2 Flash?** Three reasons on 1.151.1:
>
> 1. With `"thinking": true`, VS Code deletes `temperature` from the outgoing request anyway (confirmed in the bundled Copilot extension and in proxy logs), and Moonshot defaults omitted `temperature` to `1`.
> 2. K3.2 Flash no longer rejects other `top_p` values (live-probed: `top_p: 1` and `0.5` both return 200), so it needs no `top_p` override.
> 3. In VS Code 1.151.1's Copilot-harness bridge, **any `modelOptions` entry setting `temperature` or `top_p` opts the model out of native Agent Host BYOK** (`bridgeReason: "modelOptions"`) and keeps it on the Local-harness bridge. Omitting `modelOptions` on K3.2 Flash lets it use native Copilot-harness BYOK. (If you run it on the Local bridge, that works too — that's how the 2026-12-31 live test ran.)
>
> **Why `modelOptions: { "top_p": 0.95 }` on K3.1 Pro?** K3.1 Pro still returns `400 invalid top_p: only 0.95 is allowed` on other `top_p` values, and when `top_p` is omitted Moonshot defaults to `0.95`. Declaring `top_p: 0.95` explicitly also protects against per-turn option overrides; the trade-off is that it stays on the Local-harness bridge on the Copilot harness.

> **Context budget:** `917504 + 131072 = 1048576`, the K3.2 Flash / K3.1 Pro window (input and output combined). VS Code uses that sum as the model's total context, so only raise `maxInputTokens` by lowering `maxOutputTokens`. Lowering `maxOutputTokens` (e.g. to `65536`, raising `maxInputTokens` to `983040`) is also a good way to bound runaway output length.

> **Forwarding rules (still true on VS Code 1.151.1):**
>
> - `requestBody` is **not forwarded** — do not put `thinking`, `reasoning_effort`, or `max_tokens` in it ([microsoft/vscode#329215](https://github.com/microsoft/vscode/pull/329215) `extra_body` support is still open as of 2026-12-31). The VS Code `thinking: true` flag is **model metadata**: it tells VS Code to omit `temperature`, forward `maxOutputTokens` as `max_completion_tokens`, and return reasoning — it does **not** send a `thinking` field upstream.
> - `supportsReasoningEffort` + `reasoningEffortFormat: "chat-completions"` adds the **Thinking Effort** picker and sends the chosen level as top-level `reasoning_effort` (live-verified: `reasoning_effort: "high"` reached Moonshot). Levels not in the list are ignored.

### 2. API key

Kimi is **Pay-as-You-Go only** — no subscription. A single Open Platform API key covers all models. Recharge at `platform.kimi.ai/console` (minimum $1).

1. Open the Command Palette (`Ctrl+Shift+P`).
2. Run **Chat: Manage Language Models**.
3. Find the **Kimi** group → **Update API Key**.
4. Paste your Moonshot / Kimi Platform API key.

> **`apiKey` must be non-empty** — the file's schema enforces `minLength: 1`, so `"apiKey": ""` shows _String is shorter than the minimum length of 1_. Use the `${input:...}` placeholder shown above and set it through the Language Models UI, which rewrites it to a `${input:chat.lm.secret.<id>}` keychain reference. Kimi Platform (formerly Moonshot) rebranded to `platform.kimi.ai` in 2026 — `api.moonshot.ai` still resolves and remains the endpoint used here.

## Local Proxy (Optional)

On VS Code 1.151.1, `proxy/kimi-proxy.mjs` is **no longer required for K3.2 Flash or K3.1 Pro** — both work direct with the config above. Keep or start the proxy only if you:

- use legacy **K2.5 / K2.6** models on tool turns (where per-turn `thinking: disabled` is still needed and VS Code can't send it); or
- want a single fixed `temperature: 1` / `top_p: 0.95` envelope or redacted NDJSON request logs regardless of per-model settings.

Start it with `npm run proxy:kimi` (or `npx copilot-custom-endpoint kimi`), then change the model's `url` to `http://127.0.0.1:3457/v1/chat/completions` (adding `"modelOptions": { "top_p": 0.95 }` is harmless through the proxy).

| Setting      | Value                                                 |
| ------------ | ----------------------------------------------------- |
| Script       | `proxy/kimi-proxy.mjs`                                |
| Listen URL   | `http://127.0.0.1:3457/v1/chat/completions`           |
| Health check | `curl http://127.0.0.1:3457/healthz`                  |
| Start        | `npm run proxy:kimi` (or `node proxy/kimi-proxy.mjs`) |
| Help         | `node proxy/kimi-proxy.mjs --help`                    |

### Environment variables

Set in `.env` at the repo root (the proxy `import 'dotenv/config'` automatically).

| Variable                                    | Default                                       | Purpose                                                                  |
| ------------------------------------------- | --------------------------------------------- | ------------------------------------------------------------------------ |
| `KIMI_PROXY_PORT`                           | `3457`                                        | Local listen port                                                        |
| `KIMI_UPSTREAM_URL`                         | `https://api.moonshot.ai/v1/chat/completions` | Upstream Moonshot endpoint                                               |
| `KIMI_PROXY_FORCE_TEMPERATURE`              | `1`                                           | Temperature for thinking-mode requests                                   |
| `KIMI_PROXY_FORCE_NON_THINKING_TEMPERATURE` | `0.6`                                         | Temperature when thinking is disabled (K2 tool requests)                 |
| `KIMI_PROXY_FORCE_TOP_P`                    | `0.95`                                        | `top_p` forced into request body                                         |
| `KIMI_PROXY_DISABLE_THINKING_WITH_TOOLS`    | `1`                                           | Force `thinking={"type":"disabled"}` when tools present (K2.5/K2.6 only) |
| `KIMI_PROXY_LOG`                            | `debug_log/kimi-proxy.ndjson`                 | Redacted NDJSON log path                                                 |

### What the proxy does

- Forwards your `Authorization` header upstream.
- Rewrites plain-chat requests to `temperature: 1`, `top_p: 0.95`.
- For **K2.5 / K2.6**: rewrites tool-enabled requests to `thinking: { type: "disabled" }`, `temperature: 0.6`, `top_p: 0.95`. Tool activity means a `"tool"`-role message in history or a non-default `tool_choice`; a `tools` array alone, or `tool_choice: "none"`, is treated as plain chat.
- For **K3 models (`kimi-k3*`, including `kimi-k3.2-flash` and `kimi-k3.1-pro`)**: keeps thinking enabled, strips any `thinking` block, forwards `reasoning_effort`, and sets `temperature: 1` / `top_p: 0.95`. (Note: although Moonshot's server now accepts `thinking: disabled` on K3 models — see [Notes](#notes) — the proxy intentionally does not disable K3 thinking.)
- Preserves streaming responses (SSE).
- Writes redacted request summaries to `debug_log/kimi-proxy.ndjson`.

## Notes

- **Kimi K3.2 Flash** (released December 21, 2026): 1M context (`1,048,576`), native text + image + video input (base64 data URLs or `ms://<file-id>` file ids for video via Moonshot's Files API). `reasoning_effort` supports **five** levels: `low` / `medium` / `high` / `xhigh` / `max` (**server default `max`**). Moonshot recommends `low`–`high` for everyday work because `max` overthinks and the model tends to over-explain — specify desired output length/format in prompts when you want terse answers. AA Intelligence Index **44** at `max` (v5.1.1; 41 `xhigh`, 39 `high`, 33 `medium`, 28 `low`). `tool_choice` supports `auto`, `none`, `required` (and named tools). `max_completion_tokens` defaults to 131072 (max 1,048,576). See the [K3.2 Flash quickstart](https://platform.kimi.ai/docs/guide/kimi-k3-2-flash-quickstart).
- **Server behaviour is looser than the published parameter reference (probed 2026-12-31 on `api.moonshot.ai`):**
  - **Thinking can now be disabled server-side:** `thinking: {"type": "disabled"}` and `reasoning_effort: "none"` both return HTTP 200 with **0 reasoning tokens** on both `kimi-k3.2-flash` and `kimi-k3.1-pro` (contrary to docs' "always-thinking" claim). This is not exposed through VS Code's config because `requestBody` isn't forwarded and `none` isn't in `supportsReasoningEffort`; use `low` in the picker for minimal thinking.
  - **Tool follow-ups without `reasoning_content` are accepted:** 2026-12-31 probes of assistant tool-call history **without** `reasoning_content` returned HTTP 200 on both K3.2 Flash and K3.1 Pro (no `thinking is enabled but reasoning_content is missing` 400). Replaying `reasoning_content` still helps reasoning continuity; start a new chat when switching models or changing effort mid-thread to avoid mixing chains and invalidating prefix cache.
- **Sampling constraints (live-probed 2026-12-31):** `temperature` is fixed at `1` (or `0.6` when thinking is disabled) — `temperature: 0.1` or `0.7` still returns `400 invalid temperature: only 1 is allowed for this model`. Omitting `temperature` defaults to `1`. On **K3.2 Flash**, `top_p` is no longer locked (`top_p: 1` and `0.5` returned 200, omitted defaults to `0.95`); on **K3.1 Pro**, `top_p` is still strictly `0.95` (`top_p: 1` and `0.5` returned 400).
- **Kimi K3.1 Pro** (released October 23, 2026) is the current flagship: 3T class, 1M context, `reasoning_effort` `low` / `high` / `max` (default `max`). `tool_choice` supports `auto`, `none`, `required`, and named tools. Vision accepts base64 data URLs and `ms://<file-id>` URLs. AA Index **46** (v5.0.2). See the [K3.1 Pro quickstart](https://platform.kimi.ai/docs/guide/kimi-k3-1-pro-quickstart).
- **Kimi Platform rebranding:** Kimi Platform (formerly Moonshot) rebranded to `platform.kimi.ai` in 2026 — `api.moonshot.ai` still resolves and is used for inference.
- **Legacy direct-path history:** before VS Code 1.151, direct VS Code → Moonshot failed because VS Code sent `temperature: 0.1` (last confirmed on VS Code 1.147 on 2026-11-23). The 1.151 change that removes `temperature` for `thinking: true` entries plus Moonshot's relaxed `top_p` / reasoning-history checks on 2026-12-31 are what make direct viable now.

## Troubleshooting

| Symptom                                            | Likely cause                                                                               | Fix                                                                                                       |
| -------------------------------------------------- | ------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------- |
| `invalid temperature: only 1 is allowed`           | Request sent a non-1 temperature (entry missing `thinking: true`, or a utility-model call) | Add `"thinking": true` to the model entry; don't point utility models at Kimi (or use the proxy)          |
| `invalid top_p: only 0.95 is allowed` (K3.1 Pro)   | `top_p` overrode to something other than `0.95` on K3.1 Pro                                | Set `"modelOptions": { "top_p": 0.95 }` (or route through the proxy)                                      |
| Very long responses or slow turns on K3.2 Flash    | `reasoning_effort` at `max` (server default) or asking for open-ended output               | Pick `high` or `low` in the Thinking Effort picker; specify length/format in the prompt                   |
| Copilot-harness session shows model via "bridge"   | `modelOptions` has `temperature` or `top_p` (e.g. K3.1 Pro)                                | Expected on 1.151.1 — the Local bridge still works; omit `modelOptions` on K3.2 Flash for native bridging |
| Model not in VS Code picker                        | Config not reloaded, or key not set via Language Models UI                                 | Run **Chat: Manage Language Models** to set the key, then restart VS Code                                 |
| "Connection refused" on `:3457` (proxy `url` only) | Using a proxy `url` without the proxy running                                              | Either start `npm run proxy:kimi` or switch `url` to `https://api.moonshot.ai/v1/chat/completions`        |

## Pricing

For the cross-provider comparison, see [docs/pricing.md](../pricing.md). Moonshot direct platform rates:

| Model             | Input (cache miss) | Cached input | Output      |
| ----------------- | ------------------ | ------------ | ----------- |
| `kimi-k3.2-flash` | $0.30 / 1M         | $0.006 / 1M  | $1.20 / 1M  |
| `kimi-k3.1-pro`   | $2.00 / 1M         | $0.20 / 1M   | $10.00 / 1M |

> Both models use flat pricing (no tiering by context length), and caching is automatic for repeated prefixes (5-minute default TTL): cached input is **98% cheaper** on K3.2 Flash ($0.006 vs $0.30) and **90% cheaper** on K3.1 Pro ($0.20 vs $2.00). Cache writes are billed separately by TTL — for K3.2 Flash, $0.30 / 1M (5m) and $0.60 / 1M (1h); switching `reasoning_effort` mid-session invalidates prefix cache hits, so pick your effort level at the start of a conversation. The `kimi-k3.1-pro-highspeed` SKU costs more than K3.1 Pro. Check the [official pricing table](https://platform.kimi.ai/docs/pricing/chat) and [K3.2 Flash pricing page](https://www.kimi.ai/resources/kimi-k3-2-flash-pricing) for current rates.
>
> K3.2 Flash's $0.30 / $1.20 rates match DeepSeek V4.1 Flash's peak tier, but its verbosity at `max` effort cuts the real-world savings: AA measured 297K output tokens per task at `max` vs 139K at `high` and 65.8K at `low` — so `high` or `low` is where the cost advantage is biggest.
